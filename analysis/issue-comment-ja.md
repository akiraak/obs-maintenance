# Issue #12919 へのコメント案（日本語訳）

原文: [issue-comment.md](issue-comment.md)

---

WebSocket で OBS を自動制御するプロジェクトでまさにこの問題に遭遇しました。Claude Code を使ってソースコードを調査した結果、関連する2つの問題を発見し、それぞれ最小限の修正を用意しました。PR を提出する前にフィードバックをいただけると助かります。

## 修正の概要

| | レイヤー | ファイル | 変更数 | 内容 |
|---|---------|---------|--------|------|
| 問題1 | libobs | `obs-source.c` | 2箇所 (+5行, 条件変更1行) | remove 時にソース名を即時解放 |
| 問題2 | frontend | `AudioMixer.cpp` | 3箇所 (+6行) | `obs_source_removed()` ガード追加 |

2ファイル、計5箇所の変更です。すべて既存 API (`obs_context_data_remove_name`, `obs_source_removed`) を使った修正のみです。

これらの変更を適用して OBS 32.1.0 を Windows でソースビルドし、インストール済み OBS 32.0.4 の `obs.dll` と `obs64.exe` を差し替えて動作確認済みです（ソース名の即時再利用が可能になり、音声ミキサーのゴーストエントリも発生しなくなることを確認）。

## 問題1: remove 時にソース名が解放されない (libobs)

`obs_source_remove()` が呼ばれた時（WebSocket の `RemoveInput` がトリガー）、ソースの名前は `public_sources` ハッシュテーブルから**削除されません**。`removed` フラグが設定されるだけです:

```c
// libobs/obs-source.c — obs_source_remove()
if (!source->removed) {
    obs_source_t *s = obs_source_get_ref(source);
    if (s) {
        s->removed = true;
        obs_source_dosignal(s, "source_remove", "remove");
        if (source->canvas)
            obs_canvas_remove_source(s);
        obs_source_release(s);
    }
}
```

名前がハッシュテーブルから削除されるのは、参照カウントがゼロになった時に呼ばれる `obs_source_destroy()` の中です。参照がまだ残っている場合（例: シーンアイテムのクリーンアップ中）、名前は登録されたままとなり、同じ名前で新しいソースを作成しようとすると失敗します。

**キャンバスソースにはこの問題がありません**。`obs_canvas_remove_source()` が `obs_source_remove()` 内ですでに呼ばれており、名前が即座に削除されるためです。

### 修正案 (`obs-source.c` の2箇所)

**変更1: `obs_source_remove()` — 名前の即時解放**

```diff
             if (source->canvas)
                 obs_canvas_remove_source(s);
+
+            /* Remove name from public sources immediately so
+             * the name can be reused even while references to
+             * this source still exist. */
+            if (!s->context.private && !requires_canvas(s))
+                obs_context_data_remove_name(
+                    &s->context,
+                    &obs->data.sources_mutex,
+                    &obs->data.public_sources);
+
             obs_source_release(s);
```

**変更2: `obs_source_destroy()` — ハッシュ二重削除の防止**

```diff
-    if (!source->context.private) {
+    if (!source->context.private && !source->removed) {
+        /* Name was not yet removed by obs_source_remove(),
+         * so remove it now during destruction. */
```

このガードは、すでに削除済みのエントリに対する `HASH_DELETE` が uthash で未定義動作になるため必要です。また、`obs_source_remove()` を経由せずに `obs_source_destroy()` が呼ばれるケース（例: OBS 終了時）でも、`removed` が `false` のままなので名前は従来通り削除されます。

## 問題2: 音声ミキサーのゴーストエントリ (フロントエンド)

`obs_source_remove()` が `source_remove` シグナルを発火し、ミキサーの `removeSource()` スロットがウィジェットを削除した後でも、音声スレッドは削除済みソースに対して `source_audio_activate` を発火できます。`AudioMixer::obsSourceAudioActivated()` は `Qt::QueuedConnection` を使用しているため、`addSource()` スロットが `removeSource()` の**後に**実行され、ゴーストウィジェットを再追加してしまいます:

```
音声スレッド                    Qt メインスレッド
─────────────                ──────────────
obs_source_remove()
  → source_remove シグナル
  → removeSource() キュー投入
                              removeSource() 実行 → ウィジェット削除
obs_source_set_audio_active()
  → source_audio_activate
  → addSource() キュー投入
                              addSource() 実行 → ゴースト再追加!
```

`obs_source_set_audio_active()` はシグナル発火前に `source->removed` をチェックしません。また `AudioMixer::addSource()` / `addControlForUuid()` もウィジェット作成前に `obs_source_removed()` をチェックしません。

### 修正案 (`AudioMixer.cpp` の3箇所)

**変更3: `addSource()` — メインガード**

```diff
 void AudioMixer::addSource(QString uuid)
 {
+    OBSSourceAutoRelease source = obs_get_source_by_uuid(uuid.toUtf8().constData());
+    if (!source || obs_source_removed(source))
+        return;
+
     addControlForUuid(uuid);
     updatePreviewSources();
     updateGlobalSources();
 }
```

**変更4: `obsSourceAudioActivated()` — シグナルハンドラでの早期フィルタ**

```diff
-    if (flags & OBS_SOURCE_AUDIO && audioActive) {
+    if (flags & OBS_SOURCE_AUDIO && audioActive && !obs_source_removed(source)) {
```

**変更5: `reloadVolumeControls()` — ソース列挙時の防御的フィルタ**

```diff
     if ((flags & OBS_SOURCE_AUDIO) == 0) {
         return true;
     }
+
+    if (obs_source_removed(source)) {
+        return true;
+    }
```

これは `SourceTreeModel.cpp`、`OBSBasic_Scenes.cpp`、`obs-audio.c` 等で使われている既存の `obs_source_removed()` チェックパターンに準拠しています。

---

2つの修正は独立しています — 問題1は名前ハッシュのクリーンアップ、問題2は Qt イベントの順序に関するものです。両方の修正を適用して OBS 32.1.0 をソースビルドし、インストール済み OBS 32.0.4 の `obs.dll` + `obs64.exe` を差し替えて、両方の問題が解消されることを確認済みです。

このアプローチが妥当であれば PR を提出したいと思います。
