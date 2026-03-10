# OBS Bug: 音声ミキサーに削除済みソースのゴーストが残る問題

## ステータス: 根本原因特定・修正方針確定

## 関連

- 親バグ: [001-ghost-input-after-remove.md](001-ghost-input-after-remove.md)（名前再利用の問題 — libobs修正済み）
- upstream Issue: [#12919](https://github.com/obsproject/obs-studio/issues/12919)
- 関連 PR: [#12735](https://github.com/obsproject/obs-studio/pull/12735)（AudioMixer リファクタリング、Merged in 32.1）

## 概要

`obs_source_remove()`（WebSocket: `RemoveInput`）で入力を削除した後、OBS の音声ミキサー UI にゴーストエントリが残り続ける。ソースは removed 状態だが、音声スレッドからの `source_audio_activate` シグナルがミキサーにソースを再追加してしまう。

## 001（名前再利用バグ）との違い

| | 001: 名前再利用 | 002: ミキサーゴースト |
|---|---|---|
| 問題箇所 | libobs (`obs-source.c`) | フロントエンド (`AudioMixer.cpp`) |
| 症状 | 同名ソース作成で "already exists" エラー | ミキサーに削除済みエントリが表示され続ける |
| 修正済み | Yes (obs.dll 差し替えで検証済み) | No |
| 原因 | 名前がハッシュテーブルに残る | Qt イベントキューのレース + removed チェック欠如 |

## 根本原因

### 1. UUID ハッシュテーブルが remove 時にクリアされない

`obs_source_remove()` は以下を行う:
- `source->removed = true` をセット (obs-source.c:937)
- `source_remove` シグナルを発火 (obs-source.c:938)
- 名前を `public_sources` から削除 (001の修正)
- **UUID ハッシュテーブル (`obs->data.sources`) からは削除しない**

UUID からの削除は `obs_source_destroy()` (obs-source.c:749) でのみ行われる。
そのため、`obs_get_source_by_uuid()` は removed ソースを返し続ける。

### 2. 音声スレッドからのシグナル競合

```c
// libobs/obs-source.c:5692-5704
void obs_source_set_audio_active(obs_source_t *source, bool active)
{
    if (os_atomic_set_bool(&source->audio_active, active) == active)
        return;

    if (active)
        obs_source_dosignal(source, "source_audio_activate", "audio_activate");
    else
        obs_source_dosignal(source, "source_audio_deactivate", "audio_deactivate");
}
```

`obs_source_set_audio_active()` は:
- `audio_active` フラグをアトミックに変更
- **`source->removed` をチェックしない**
- removed ソースに対しても `source_audio_activate` シグナルを発火可能

注: `obs-audio.c:61` ではオーディオレンダリングツリーで `obs_source_removed()` チェックを行っているが、シグナル発火側ではチェックがない。

### 3. Qt イベントキューのレース条件

`AudioMixer` のシグナルハンドラはすべて `Qt::QueuedConnection` を使用:

```cpp
// AudioMixer.cpp:1047-1057 — source_remove ハンドラ
void AudioMixer::obsSourceRemove(void *data, calldata_t *params)
{
    // ... flags チェック ...
    QMetaObject::invokeMethod(..., "removeSource", Qt::QueuedConnection, ...);
}

// AudioMixer.cpp:1009-1020 — source_audio_activate ハンドラ
void AudioMixer::obsSourceAudioActivated(void *data, calldata_t *params)
{
    // ... flags チェック ...
    // obs_source_removed() のチェックがない!
    QMetaObject::invokeMethod(..., "addSource", Qt::QueuedConnection, ...);
}
```

競合シナリオ:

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

`addSource()` が `removeSource()` の後に実行されると、removed ソースがミキサーに再追加される。

### 4. `addSource()` / `addControlForUuid()` に removed ガードがない

```cpp
// AudioMixer.cpp:379-384
void AudioMixer::addSource(QString uuid)
{
    addControlForUuid(uuid);  // removed チェックなし
    updatePreviewSources();
    updateGlobalSources();
}

// AudioMixer.cpp:851-859
void AudioMixer::addControlForUuid(QString uuid)
{
    OBSSourceAutoRelease source = obs_get_source_by_uuid(uuid.toUtf8().constData());
    // obs_get_source_by_uuid() は UUID ハッシュから検索
    // → removed ソースでも見つかる!

    QPointer<VolumeControl> newControl = createVolumeControl(source);
    volumeList.insert({uuid, newControl});
    queueLayoutUpdate();
}
```

### 5. `reloadVolumeControls()` も removed をフィルタしない

```cpp
// AudioMixer.cpp:477-502
void AudioMixer::reloadVolumeControls()
{
    clearVolumeControls();

    auto createMixerControls = [](void *param, obs_source_t *source) -> bool {
        // ...
        // obs_source_removed(source) のチェックがない!
        mixer->addControlForUuid(QString::fromUtf8(uuidPointer));
        return true;
    };

    obs_enum_sources(createMixerControls, this);
    // obs_enum_sources() も removed をフィルタしない (obs.c:1837)
}
```

`reloadVolumeControls()` はコンストラクタで呼ばれるのみで、通常運用で再呼び出しされることはない。ただしフロントエンドイベントで将来的に呼ばれる可能性がある。

## 多方面からの検証

### 1. VolumeControl のライフサイクル ✅

```cpp
// VolumeControl.hpp:71
OBSWeakSource weakSource_;

// VolumeControl.cpp:48-49
VolumeControl::VolumeControl(obs_source_t *source, ...)
    : weakSource_(OBSGetWeakRef(source)),
```

- VolumeControl は**弱参照** (`OBSWeakSource`) を保持 — ソースの寿命を延長しない
- `remove` / `destroy` シグナルに接続し、`deleteLater()` でキュー削除 (VolumeControl.cpp:122, 199-202)
- 弱参照なのでソースの破棄はブロックしない

### 2. `updatePreviewSources()` の安全性 ⚠️

```cpp
// AudioMixer.cpp:428-434
if (!obs_source_audio_active(source)) {
    return true;  // skip
}
// obs_source_removed() チェックなし!
previewSources.insert(QString::fromUtf8(uuidPointer));
```

- `removeSource()` 呼び出し後に `updatePreviewSources()` が呼ばれる (AudioMixer.cpp:389)
- スタジオモード時、プレビューシーンのアイテムを列挙
- removed ソースがシーンにまだ参照されている場合、`previewSources` に追加される
- ただし `previewSources` は表示制御にのみ使用され、ウィジェットの追加はしない

### 3. シーン変更時の動作 ✅

```cpp
// AudioMixer.cpp:884-900
void AudioMixer::handleFrontendEvent(obs_frontend_event event)
{
    switch (event) {
    case OBS_FRONTEND_EVENT_PREVIEW_SCENE_CHANGED:
        updatePreviewSources();     // ← reloadVolumeControls() は呼ばない
        updatePreviewHandlers();
        queueLayoutUpdate();
        break;
    }
}
```

- シーン変更で `reloadVolumeControls()` は呼ばれない
- ウィジェットの追加/削除はシグナルベースのみ
- ゴースト再追加のリスクはシーン変更では低い

### 4. `obsSourceCreate` の安全性 ✅

```cpp
// AudioMixer.cpp:1034-1045
void AudioMixer::obsSourceCreate(void *data, calldata_t *params)
{
    obs_source_t *source = static_cast<obs_source_t *>(calldata_ptr(params, "source"));
    uint32_t flags = obs_source_get_output_flags(source);

    if (flags & OBS_SOURCE_AUDIO && obs_source_audio_active(source)) {
        auto uuidPointer = obs_source_get_uuid(source);
        QMetaObject::invokeMethod(..., "addSource", Qt::QueuedConnection, ...);
    }
}
```

- `source_create` は新規ソース作成時のみ発火
- removed ソースに対して `source_create` が発火することはない
- 問題なし

### 5. 既存コードでの `obs_source_removed()` パターン ✅

OBS コードベースでは `obs_source_removed()` チェックが確立されたパターンとして存在:

| ファイル | 行 | コンテキスト |
|---------|-----|-------------|
| `frontend/widgets/OBSBasic_Scenes.cpp` | 300 | シーンソースの検証 |
| `frontend/widgets/OBSBasic_Scenes.cpp` | 505 | シーン切り替え時 |
| `frontend/components/SourceTreeModel.cpp` | 49 | ソースツリー列挙 |
| `libobs/obs-audio.c` | 61 | オーディオレンダリングツリー |
| `libobs/obs-audio.c` | 595 | オーディオミキシング |
| `libobs/obs-video.c` | 67, 80 | ビデオレンダリング |
| `libobs/obs-scene.c` | 1015 | シーンアイテム操作 |

AudioMixer にも同じパターンを適用すべき。

### 6. スレッド安全性 ✅

- `source->removed` は非アトミック `bool` だが、`source_remove` シグナル発火後に設定されるため、シグナルハンドラ内では可視性が保証される
- Qt の `QueuedConnection` はメインスレッドで実行されるため、`addSource()` / `removeSource()` 間のスレッド競合はない
- **問題はスレッド安全性ではなく、イベントキューの順序**

### 7. `std::map::insert` の重複防止 ⚠️

```cpp
// AudioMixer.cpp:857
volumeList.insert({uuid, newControl});
```

- `std::map::insert` は既存キーがあれば**挿入しない**（上書きもしない）
- `removeControlForUuid()` で `volumeList.erase(item)` 済みなら、再 insert は成功する
- つまり `removeSource()` → `addSource()` の順で実行されると、新しいウィジェットが作られる

## 修正方針

### 推奨: フロントエンド側で3箇所に `obs_source_removed()` チェック追加

影響範囲が最も限定的で、既存パターンに準拠した修正。

#### 修正1: `addSource()` に removed ガード (AudioMixer.cpp:379)

```cpp
void AudioMixer::addSource(QString uuid)
{
    OBSSourceAutoRelease source = obs_get_source_by_uuid(uuid.toUtf8().constData());
    if (!source || obs_source_removed(source))
        return;

    addControlForUuid(uuid);
    updatePreviewSources();
    updateGlobalSources();
}
```

**これがメインの修正**。`source_audio_activate` → `addSource()` のパスを遮断する。

#### 修正2: `reloadVolumeControls()` のラムダに removed フィルタ (AudioMixer.cpp:486)

```cpp
auto createMixerControls = [](void *param, obs_source_t *source) -> bool {
    AudioMixer *mixer = static_cast<AudioMixer *>(param);

    uint32_t flags = obs_source_get_output_flags(source);
    if ((flags & OBS_SOURCE_AUDIO) == 0) {
        return true;
    }

    if (obs_source_removed(source)) {
        return true;
    }

    // ... 残りは既存のまま
};
```

防御的修正。現状コンストラクタでのみ呼ばれるが、将来の変更で問題になる可能性を防ぐ。

#### 修正3: `obsSourceAudioActivated()` に removed チェック (AudioMixer.cpp:1015)

```cpp
void AudioMixer::obsSourceAudioActivated(void *data, calldata_t *params)
{
    obs_source_t *source = static_cast<obs_source_t *>(calldata_ptr(params, "source"));
    uint32_t flags = obs_source_get_output_flags(source);
    bool audioActive = obs_source_audio_active(source);

    if (flags & OBS_SOURCE_AUDIO && audioActive && !obs_source_removed(source)) {
        // ... addSource キュー投入
    }
}
```

シグナルハンドラ段階で早期フィルタ。Qt キュー投入前にブロックするので効率的。

### 見送り: `obs_enum_sources()` に removed フィルタ

```c
// libobs/obs.c:1837 の変更は見送り
// 影響範囲が広すぎる（全プラグイン、全フロントエンドコード）
```

`obs_enum_sources()` は OBS 全体で広く使われており、removed ソースを意図的に列挙するケースが存在する可能性がある。この変更は今回のスコープ外。

## Windows 検証手順

フロントエンド修正は `obs64.exe` に含まれる。libobs 修正の `obs.dll` と合わせて差し替え:

```powershell
# ビルド（Windows PowerShell）
cd C:\Users\akira\Downloads\obs-studio
cmake --build --preset windows-x64 --config Release
cmake --install build_x64 --config Release --prefix build_x64\installed

# 差し替え（管理者 PowerShell）
Stop-Process -Name obs64 -Force -ErrorAction SilentlyContinue
$src = "C:\Users\akira\Downloads\obs-studio\build_x64\installed\bin\64bit"
$dst = "C:\Program Files\obs-studio\bin\64bit"
Copy-Item "$src\obs.dll" "$dst\obs.dll" -Force
Copy-Item "$src\obs64.exe" "$dst\obs64.exe" -Force
```

検証: ai-twitch-cast の WebUI から Teardown を実行し、音声ミキサーからゴーストが消えることを確認。

## 該当コード箇所

| ファイル | 行 | 関数 | 役割 | 修正 |
|---------|-----|------|------|------|
| `frontend/widgets/AudioMixer.cpp` | 379 | `addSource()` | ソース追加スロット | **修正1** |
| `frontend/widgets/AudioMixer.cpp` | 486 | `reloadVolumeControls()` | ソース列挙 | **修正2** |
| `frontend/widgets/AudioMixer.cpp` | 1015 | `obsSourceAudioActivated()` | audio_activate ハンドラ | **修正3** |
| `frontend/widgets/AudioMixer.cpp` | 851 | `addControlForUuid()` | UUID でウィジェット追加 | (修正1でガード) |
| `frontend/widgets/AudioMixer.cpp` | 1047 | `obsSourceRemove()` | source_remove ハンドラ | (既存・正常動作) |
| `frontend/widgets/AudioMixer.cpp` | 861 | `removeControlForUuid()` | UUID でウィジェット削除 | (既存・正常動作) |
| `libobs/obs-source.c` | 5692 | `obs_source_set_audio_active()` | 音声アクティブ状態変更 | (変更なし) |
| `libobs/obs.c` | 1837 | `obs_enum_sources()` | ソース列挙 | (変更なし) |
