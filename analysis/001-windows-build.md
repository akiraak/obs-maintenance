# Windows で修正済み OBS をビルドして検証する手順

## 前提条件

以下を Windows にインストール:

- **Visual Studio 2022** (17.13.2以上)
  - ワークロード: 「C++ によるデスクトップ開発」
  - 個別コンポーネント:
    - Windows 11 SDK (10.0.22621.0 以上)
    - C++ ATL for latest v143 build tools (x86 & x64)
    - MSVC v143 build tools
- **Git for Windows**
- **CMake 3.28以上** (Visual Studio に同梱、またはcmake.orgから)

## パス

- Windows: `C:\Users\akira\Downloads\obs-studio`
- WSL: `/mnt/c/Users/akira/Downloads/obs-studio`

WSL から修正の適用が可能。ビルドは Windows 側で実行する。

## 手順

### 1. リポジトリをクローン（Windows の PowerShell で実行）

```powershell
cd ~\Downloads
git clone --recursive https://github.com/obsproject/obs-studio.git
cd obs-studio
```

> `--recursive` はサブモジュール取得に必要。初回は数分かかる。

### 2. 修正適用

WSL から修正を適用できる:

```bash
# WSL 側
cd /mnt/c/Users/akira/Downloads/obs-studio
# Claude Code で libobs/obs-source.c を編集
```

`libobs/obs-source.c` に以下の2箇所を変更:

#### 変更1: `obs_source_remove()` に名前の即時削除を追加

`obs_source_remove()` 関数内の `obs_source_release(s);` の直前に追加:

```c
			/* Remove name from public sources immediately so
			 * the name can be reused even while references to
			 * this source still exist. */
			if (!s->context.private && !requires_canvas(s))
				obs_context_data_remove_name(
					&s->context,
					&obs->data.sources_mutex,
					&obs->data.public_sources);
```

#### 変更2: `obs_source_destroy()` に二重削除防止ガードを追加

```c
// 変更前
	if (!source->context.private) {

// 変更後
	if (!source->context.private && !source->removed) {
		/* Name was not yet removed by obs_source_remove(),
		 * so remove it now during destruction. */
```

### 3. CMake 構成（Windows の PowerShell で実行）

```powershell
cd ~\Downloads\obs-studio
cmake --preset windows-x64
```

> 初回実行時に依存関係が自動ダウンロードされる（数分かかる）。
> ブラウザソースも含めてフルビルドする場合はオプション不要。
> 軽量にしたい場合:
> ```powershell
> cmake --preset windows-x64 -DENABLE_BROWSER=OFF
> ```

### 4. ビルド

```powershell
cmake --build --preset windows-x64 --config Release
```

> または Visual Studio で `build_x64/obs-studio.sln` を開いて Release ビルド。

### 5. インストール

```powershell
cmake --install build_x64 --config Release --prefix build_x64\installed
```

### 6. 修正済みバイナリでインストール済み OBS を検証

ソースからビルドした OBS のフル起動はテーマ読み込みの問題がある。
代わりに、インストール済み OBS のバイナリを差し替えて検証する。

修正は2つのバイナリに含まれる:
- `obs.dll` — libobs（名前再利用の修正 / Bug 001）
- `obs64.exe` — フロントエンド（ミキサーゴースト修正 / Bug 002）

```powershell
# 管理者 PowerShell で実行
# OBS が起動中なら先に終了する
Stop-Process -Name obs64 -Force -ErrorAction SilentlyContinue

# バックアップ
Copy-Item "C:\Program Files\obs-studio\bin\64bit\obs.dll" "C:\Program Files\obs-studio\bin\64bit\obs.dll.bak"
Copy-Item "C:\Program Files\obs-studio\bin\64bit\obs64.exe" "C:\Program Files\obs-studio\bin\64bit\obs64.exe.bak"

# 修正版で差し替え
$src = "C:\Users\akira\Downloads\obs-studio\build_x64\installed\bin\64bit"
$dst = "C:\Program Files\obs-studio\bin\64bit"
Copy-Item "$src\obs.dll" "$dst\obs.dll" -Force
Copy-Item "$src\obs64.exe" "$dst\obs64.exe" -Force
```

> 32.0.4 → 32.1.0 間の API 変更は新規関数追加のみ（ABI 互換性あり）。
> OBS ログで `OBS 32.1.0` と表示されれば差し替え成功。

元に戻す場合:

```powershell
Move-Item "C:\Program Files\obs-studio\bin\64bit\obs.dll.bak" "C:\Program Files\obs-studio\bin\64bit\obs.dll" -Force
Move-Item "C:\Program Files\obs-studio\bin\64bit\obs64.exe.bak" "C:\Program Files\obs-studio\bin\64bit\obs64.exe" -Force
```

### 7. バグの再現テスト

Python スクリプトで WebSocket 経由でテスト:

```bash
pip install obsws-python
```

```python
import obsws_python as obs
import time

client = obs.ReqClient(host="localhost", port=4455, password="your_password")

SCENE = "テスト"  # 既存シーン名
NAME = "ghost_test"

# 1. 作成
client.create_input(SCENE, NAME, "color_source_v3", {}, True)
print(f"Created: {NAME}")
time.sleep(0.5)

# 2. 削除
client.remove_input(NAME)
print(f"Removed: {NAME}")
time.sleep(0.5)

# 3. 同名で再作成（修正前: エラー、修正後: 成功）
try:
    client.create_input(SCENE, NAME, "color_source_v3", {}, True)
    print(f"Re-created: {NAME} -- FIX WORKS!")
except Exception as e:
    print(f"Failed to re-create: {e} -- BUG STILL EXISTS")

# cleanup
try:
    client.remove_input(NAME)
except:
    pass
```

### 8. 期待される結果

| 状態 | 結果 |
|------|------|
| 修正前（通常の OBS） | `Failed to re-create: ... already exists` |
| 修正後（ビルドした OBS） | `Re-created: ghost_test -- FIX WORKS!` |

## 注意事項

- Windows でのフルビルドは初回10〜30分程度かかる
- CEF（ブラウザソース）を含むとダウンロードが大きい。`-DENABLE_BROWSER=OFF` で回避可能
- ビルドした OBS は `build_x64/rundir/` から実行。インストール済みの OBS は影響を受けない
- WebSocket はデフォルトでポート 4455。OBS 設定 → ツール → WebSocket サーバー設定 で確認
