# OBS Bug: 入力削除後にゴースト入力が残る問題

## ステータス: libobs修正 — 実装・Linux/Windows検証完了 / フロントエンド修正 — 調査中

## 関連Issue

- **[obsproject/obs-studio#12919](https://github.com/obsproject/obs-studio/issues/12919)** — Inputs with audio are not destroyed via websocket 'RemoveInput' (OBS 32.0.3+, Open)
- **[obsproject/obs-studio#12880](https://github.com/obsproject/obs-studio/issues/12880)** — Audio sources not destroyed when deleting scene (32.0.3, Fixed in 32.0.4)
- 歴史的に同種の問題が繰り返し報告されている: #3334, #6145, #5451, #4591

## 概要

OBSで `obs_source_remove()` (WebSocket API: `RemoveInput`) を呼び出した後、入力の名前がハッシュテーブルに残り続け、同名の入力を再作成しようとすると「already exists」エラーになる。特にブラウザソースで発生しやすい。

## 発見経緯

[ai-twitch-cast](https://github.com/akiraak/ai-twitch-cast) プロジェクトで、OBS WebSocket経由でブラウザソースのsetup/teardownを繰り返す際に遭遇。コミット [66c3fe9](https://github.com/akiraak/ai-twitch-cast/commit/66c3fe9) でワークアラウンドを実装。

### ワークアラウンドの内容

1. **setup時**: `already exists` エラー発生時にゴースト入力をリネーム退避(`set_input_name`)してから再作成
2. **teardown時**: シーン削除→入力削除の順序変更、入力削除を最大3回リトライ（0.5秒間隔）

## 根本原因

### 名前の登録解除が `obs_source_destroy()` でしか行われない

OBS内部では入力名はハッシュテーブル (`obs->data.public_sources`) で管理される。

**名前の登録** (`obs-source.c:284`):
```c
obs_context_data_insert_name(&source->context, &obs->data.sources_mutex,
                             &obs->data.public_sources);
```

**名前の解除** (`obs-source.c:754`):
```c
obs_context_data_remove_name(&source->context, &obs->data.sources_mutex,
                             &obs->data.public_sources);
```

問題は、名前の解除が `obs_source_destroy()` (L709) 内でしか呼ばれないことにある。

### `obs_source_remove()` は名前を解除しない（修正前）

```c
// obs-source.c:927-944 (修正前)
void obs_source_remove(obs_source_t *source)
{
    if (!source->removed) {
        obs_source_t *s = obs_source_get_ref(source);
        if (s) {
            s->removed = true;                          // フラグのみ
            obs_source_dosignal(s, "source_remove", "remove");
            if (source->canvas)
                obs_canvas_remove_source(s);            // canvas名は解放される
            obs_source_release(s);                      // refcount--
            // ← public_sources の名前はここで解放されない!
        }
    }
}
```

注目点:
- canvas ソースは `obs_canvas_remove_source()` で canvas のハッシュテーブルから名前が削除される
- **非canvas ソース**（ブラウザソース等）の名前は `obs->data.public_sources` に残ったまま

### 参照カウントが0にならないとdestroyされない

```c
// obs-source.c:853-869
void obs_source_release(obs_source_t *source)
{
    obs_weak_source_t *control = get_weak(source);
    if (obs_ref_release(&control->ref)) {   // refcount == 0 ?
        obs_source_destroy(source);          // ここでしか名前が消えない
        obs_weak_source_release(control);
    }
}
```

### 発生シナリオ

```
1. 入力作成 → 名前を public_sources ハッシュテーブルに登録
2. シーンに追加 → refcount が増加
3. obs_source_remove() 呼び出し（WebSocket RemoveInput）
   → removed=true, refcount++ → refcount-- (シーンの参照が残っている)
   → refcount > 0 なので obs_source_destroy() は呼ばれない
   → 名前はハッシュテーブルに残ったまま
4. 同名入力を作成しようとする → "already exists" エラー
5. (後で) シーン削除 → refcount-- → refcount == 0 → obs_source_destroy()
   → やっと名前がハッシュテーブルから削除される
```

### ブラウザソースで特に発生しやすい理由

- CEFプロセスの破棄が非同期で遅い
- `obs_source_destroy()` 内でも実際のリソース破棄は `os_task_queue_queue_task()` で非同期キューイングされる (L762)
- シーンアイテムからの参照が即座に解放されない場合がある

## 実装した修正

`libobs/obs-source.c` に対して2箇所を変更。

### 変更1: `obs_source_remove()` で非canvasソースの名前を即座に削除 (L929-955)

```c
void obs_source_remove(obs_source_t *source)
{
    if (!obs_source_valid(source, "obs_source_remove"))
        return;

    if (!source->removed) {
        obs_source_t *s = obs_source_get_ref(source);
        if (s) {
            s->removed = true;
            obs_source_dosignal(s, "source_remove", "remove");
            /* Remove from canvas if there is one. */
            if (source->canvas)
                obs_canvas_remove_source(s);

            /* Remove name from public sources immediately so
             * the name can be reused even while references to
             * this source still exist. */
            if (!s->context.private && !requires_canvas(s))
                obs_context_data_remove_name(
                    &s->context,
                    &obs->data.sources_mutex,
                    &obs->data.public_sources);

            obs_source_release(s);
        }
    }
}
```

設計判断:
- **元の canvas 処理 (`if (source->canvas)`) はそのまま保持** — ランタイムチェック `source->canvas` と静的チェック `requires_canvas()` は異なる条件であり、元のロジックを変更すべきではない
- **非canvas・非private ソースのみ** `public_sources` から名前を削除 — canvas ソースの名前は canvas 独自のハッシュテーブルで管理されるため
- `removed=true` セット後に名前削除するため、同一スレッドで `obs_source_release()` → `obs_source_destroy()` が即座に呼ばれても `!source->removed` ガードで二重削除を防止

### 変更2: `obs_source_destroy()` で二重削除を防止 (L750)

```c
// 変更前
if (!source->context.private) {

// 変更後
if (!source->context.private && !source->removed) {
```

- `obs_source_remove()` で既に名前削除済みの場合はスキップ
- `obs_source_remove()` を経由せずに直接 destroy される場合（OBSシャットダウン時など）は従来通り名前を削除
- **uthash の `HASH_DELETE` は既に削除されたエントリに対して呼ぶと未定義動作** になるため、このガードは必須

## 多方面からの検証

### 1. Canvas パスの安全性 ✅

| 条件 | 結果 |
|------|------|
| `source->canvas` が NULL で `requires_canvas()` が true | `obs_canvas_remove_source()` 内で `obs_weak_canvas_get_canvas(NULL)` → NULL → if文でスキップ。安全 |
| `obs_canvas_remove_source()` の二重呼び出し | 1回目で `source->canvas = NULL` にセット。2回目は NULL チェックでスキップ。安全 |
| 元のコードでの canvas 二重呼び出し | `obs_source_remove()` で1回目、`obs_source_destroy()` で2回目の可能性があった。`!source->removed` ガードで修正後は防止される |

### 2. 名前検索への影響 ✅

`obs_get_source_by_name()` で `removed=true` のソースを名前で検索するコードの調査:

| 呼び出し元 | `removed` チェック | 影響 |
|-----------|-------------------|------|
| `obs-scene.c:1141` (シーンアイテム読み込み) | `obs_scene_add_internal()` 内で `source->removed` をチェック (L2270) | 安全 |
| `obs-source-transition.c:556` | チェックなし | 修正後は名前で見つからなくなるが、`removed=true` のソースをトランジション対象にすべきではないので**むしろ正しい動作** |
| `compressor-filter.c:390` | チェックなし | 同上。`removed=true` のソースをサイドチェインに使うべきではない |

### 3. 同名ソース再作成の安全性 ✅

シナリオ: ソースA を remove → 同名ソースB を作成 → ソースA が遅延 destroy

- ソースA の名前は `obs_source_remove()` で即座にハッシュテーブルから削除される
- ソースB は `obs_context_data_insert_name()` で問題なく登録される
- ソースA の `obs_source_destroy()` では `!source->removed` ガードにより名前削除をスキップ
- → ソースB の名前エントリは影響を受けない（`HASH_DELETE` はポインタベースでコンテキスト固有のため、仮にガードがなくてもソースA固有のエントリしか削除しない。ただしソースAは既にテーブルにないのでUB）

### 4. スレッド安全性 ⚠️ (既存の問題)

- `source->removed` フラグは非アトミック (`bool`)。`source->destroying` は `volatile long` + `os_atomic_set_long()` で保護されているのと対照的
- 異なるスレッドで `obs_source_remove()` と `obs_source_destroy()` が同時実行された場合、`removed` フラグの可視性がメモリモデルに依存（ARM64で顕在化しうる）
- **これは今回の修正で導入された問題ではなく、元のコードからの既存の問題**
- ハッシュテーブル操作自体は `pthread_mutex_lock()` で保護されている

### 5. `obs_source_release()` → 即 `obs_source_destroy()` ✅

同一スレッド内での呼び出し順序:

```
obs_source_remove()
  s->removed = true                    // ①
  obs_context_data_remove_name()       // ② 名前削除
  obs_source_release(s)
    refcount == 0 ?
      obs_source_destroy(source)
        if (!source->removed)          // ① により false → スキップ ✅
```

二重削除は発生しない。

## 該当コード箇所

| ファイル | 行 | 関数 | 役割 |
|---------|-----|------|------|
| `libobs/obs-source.c` | 284 | (obs_source_init内) | 名前をハッシュテーブルに登録 |
| `libobs/obs-source.c` | 709-763 | `obs_source_destroy()` | 入力破棄・名前削除 |
| `libobs/obs-source.c` | 750 | (destroy内) | **変更2**: `!source->removed` ガード追加 |
| `libobs/obs-source.c` | 853-869 | `obs_source_release()` | refcount管理、0でdestroy呼び出し |
| `libobs/obs-source.c` | 929-955 | `obs_source_remove()` | **変更1**: 名前の即時削除を追加 |
| `libobs/obs.c` | 2727-2756 | `obs_context_data_insert_name()` | 名前登録（重複チェック付き） |
| `libobs/obs.c` | 2800-2812 | `obs_context_data_remove_name()` | 名前削除（uthash HASH_DELETE） |

## ビルド・テスト検証

### ビルド環境

- Ubuntu 24.04 (WSL2), x86_64, GCC 13.3.0
- OBS Studio 32.1.0 (master HEAD, shallow clone --depth 100)
- CMake preset: `ubuntu` + `-DENABLE_BROWSER=OFF -DENABLE_VLC=OFF -DENABLE_UI=OFF -DENABLE_FRONTEND=OFF -DENABLE_PLUGINS=OFF -DENABLE_SCRIPTING=OFF -DENABLE_WEBRTC=OFF`

### ビルド結果

libobs.so のビルドに成功。`obs-source.c` を含む全ソースファイルがコンパイル・リンクエラーなしで完了。

```
[99/104] Building C object libobs/CMakeFiles/libobs.dir/obs-source.c.o
[103/104] Linking C shared library libobs/libobs.so.30
[104/104] Creating library symlink libobs/libobs.so
```

### テストプログラム

`test_source_remove.c` を作成し、4つのシナリオを検証:

| テスト | シナリオ | 結果 |
|--------|---------|------|
| 1. basic create and remove | ソース作成→remove→removedフラグ確認 | PASS |
| 2. reuse name after remove **(#12919再現)** | extra ref保持→remove→**同名で再作成** | PASS |
| 3. remove then destroy | remove→release(refcount=0)→destroyで名前解放確認 | PASS |
| 4. destroy without remove | removeを呼ばずにrelease→destroyで名前解放確認 | PASS |

テスト2が Issue #12919 の再現シナリオ。修正前は `obs_source_remove()` で名前が解放されないため、同名での `obs_source_create()` が名前を重複回避して `"test_input_1 2"` になってしまう。修正後は即座に名前が解放され、元の名前 `"test_input_1"` で作成に成功。

テスト4は `obs_source_remove()` を経由しないパス（OBSシャットダウン時など）で、`!source->removed` ガードにより従来通り `obs_source_destroy()` 内で名前が削除されることを確認。

### 修正前コードでの検証

修正を revert してテスト2が FAIL することも確認済み（名前が `"test_input_1 2"` に変更される）。

## 既存の修正状況（upstream）

Issue #12919 は 2025年12月15日に報告され、2026年3月時点で **未修正（Open）**。

| PR | 内容 | ステータス | #12919 を解決するか |
|----|------|----------|-------------------|
| #12712 | ソース削除時の参照カウント修正 | Merged | **リグレッションの原因**と疑われている |
| #12882 | シーン削除時のオーディオソース残存修正 | Merged (32.0.4) | No（シーン削除のケースのみ） |
| #12921 | ミキサーから remove signal で削除 | Closed | No（#12735 でクローズ） |
| #12735 | AudioMixer フロントエンドリファクタリング | Merged (32.1) | No（UI表示の修正のみ） |

既存の修正はすべて**フロントエンド（UIのオーディオミキサー表示）** 側。`obs_source_remove()` で名前がハッシュテーブルに残る **libobs 内部の根本原因は未修正**。

## PR 提出計画

詳細は [001-submit-plan.md](001-submit-plan.md) を参照。

## 影響範囲

- obs-websocket の `RemoveInput` リクエスト
- OBS UI からの入力削除操作
- シーンコレクション切り替え時の入力破棄

## 再現手順

1. OBSでブラウザソースを含むシーンを作成
2. obs-websocket API で `RemoveInput` を呼び出す
3. 即座に同名の `CreateInput` を呼び出す
4. → 「already exists」エラーが発生

## Windows 検証結果

### ビルド環境

- Windows 11 23H2, Visual Studio 2022 (MSVC v143)
- OBS Studio 32.1.0 (git tag)
- CMake preset: `windows-x64` + `-DENABLE_AJA=OFF -DENABLE_QSV11=OFF`
- ビルド: `cmake --build --preset windows-x64 --config Release`
- インストール: `cmake --install build_x64 --config Release --prefix build_x64/installed`

### 検証方法

インストール済み OBS 32.0.4 の `obs.dll` を修正版で差し替えて検証。
32.0.4 → 32.1.0 間の API 変更は新規関数追加のみ（ABI 互換性あり）。

```powershell
# 管理者 PowerShell で実行
Copy-Item "C:\Program Files\obs-studio\bin\64bit\obs.dll" "C:\Program Files\obs-studio\bin\64bit\obs.dll.bak"
Copy-Item "C:\Users\akira\Downloads\obs-studio\build_x64\installed\bin\64bit\obs.dll" "C:\Program Files\obs-studio\bin\64bit\obs.dll" -Force
```

### 検証結果

ai-twitch-cast の WebUI から Teardown → Setup を実行:

| 項目 | 結果 |
|------|------|
| OBS バージョン | 32.1.0（修正版 DLL が読み込まれた） |
| Teardown | 全入力の削除成功 |
| Setup | **0 エラーで完了**（3シーン, 10ソース） |
| "already exists" エラー | **発生せず** |
| リネーム回避策の発動 | **なし**（不要になった） |

修正前は Setup 時に "already exists" エラーが発生し、ゴースト入力のリネーム退避が必要だった。
修正後は名前が即座に解放され、回避策なしで正常に再作成できた。

### 未解決: 音声ミキサーのゴースト表示

obs.dll の修正で名前の再利用は解決したが、音声ミキサーにゴースト入力が残る UI 表示の問題は別の原因で発生している。

- `obs_enum_sources()` は `removed` フラグをチェックせずにソースを列挙する
- `AudioMixer::obsSourceRemove()` は `source_remove` シグナルで正しく呼ばれるが、ソースへの参照が残っている間はソース自体が生存し続ける
- これは libobs のソースライフサイクル設計に起因するフロントエンド側の問題

→ [002-mixer-ghost-after-remove.md](002-mixer-ghost-after-remove.md) で追跡

## 参考

- OBS Studio リポジトリ: https://github.com/obsproject/obs-studio
- obs-websocket プロトコル: https://github.com/obsproject/obs-websocket/blob/master/docs/generated/protocol.md
- ワークアラウンド実装: https://github.com/akiraak/ai-twitch-cast/commit/66c3fe9
- 関連 Issue #12919: https://github.com/obsproject/obs-studio/issues/12919
- 関連 Issue #12880: https://github.com/obsproject/obs-studio/issues/12880
- 関連 PR #5277 (過去の修正): https://github.com/obsproject/obs-studio/pull/5277
