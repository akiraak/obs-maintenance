# OBS Maintenance Project

OBS (Open Broadcaster Software) のバグ修正・メンテナンスを行うプロジェクト。

## プロジェクト概要

- OBS本体やプラグインのバグを調査・修正する
- パッチやフィックスを管理する
- ライセンス: MIT

## リポジトリ

- GitHub: git@github.com:akiraak/obs-maintenance.git
- メインブランチ: main

## ディレクトリ構成

```
obs-maintenance/
├── CLAUDE.md
├── LICENSE
├── .gitignore           # repos/ を除外
├── repos/               # 外部リポジトリ（git管理外）
│   ├── ai-twitch-cast/  # バグ発見元リポジトリ
│   └── obs-studio/      # OBS本体ソース（修正・ビルド・テスト用）
└── analysis/            # バグ分析ドキュメント
    ├── 001-ghost-input-after-remove.md  # Bug 001: 名前再利用の分析・修正・検証
    ├── 001-windows-build.md             # Windows ビルド・検証手順
    ├── 002-mixer-ghost-after-remove.md  # Bug 002: ミキサーゴーストの分析・修正
    ├── submit-plan.md                   # PR提出計画（001+002統合）
    └── issue-comment.md                 # Issue #12919 コメント案
```

## バグ一覧

| ID | タイトル | upstream Issue | ステータス | ドキュメント |
|----|---------|---------------|-----------|-------------|
| 001 | 入力削除後に名前が再利用できない | [#12919](https://github.com/obsproject/obs-studio/issues/12919) | libobs修正済み・Linux/Windows検証完了 | [分析](analysis/001-ghost-input-after-remove.md) / [ビルド手順](analysis/001-windows-build.md) |
| 002 | 音声ミキサーに削除済みソースのゴーストが残る | [#12919](https://github.com/obsproject/obs-studio/issues/12919) | frontend修正済み・Windows検証完了 | [分析](analysis/002-mixer-ghost-after-remove.md) |
| — | PR提出計画（001+002統合） | [#12919](https://github.com/obsproject/obs-studio/issues/12919) | 準備中 | [提出計画](analysis/submit-plan.md) / [Issueコメント案](analysis/issue-comment.md) |

## 開発ルール

- コミットメッセージは変更内容を簡潔に記述する
- バグ修正は対象のOBSバージョンとIssue番号を明記する
- 分析ドキュメントは `analysis/` に `NNN-短い説明.md` の形式で保存する
- 言語: ユーザーとのやり取りは日本語で行う

## OBS ビルド手順（libobs のみ）

```bash
cd repos/obs-studio

# 依存関係 (Ubuntu 24.04)
sudo apt-get install cmake ninja-build pkg-config extra-cmake-modules \
  libsimde-dev uthash-dev libjansson-dev libcurl4-openssl-dev \
  libavformat-dev libavutil-dev libswscale-dev libswresample-dev libavcodec-dev \
  libx11-dev libx11-xcb-dev libwayland-dev libpulse-dev libpipewire-0.3-dev \
  libgl1-mesa-dev libdrm-dev libgbm-dev libxcb-randr0-dev libxcb-xfixes0-dev \
  libxcb-shm0-dev libxcb-composite0-dev libxkbcommon-dev \
  librist-dev libsrt-openssl-dev libqrcodegencpp-dev qt6-base-dev

# CMake 構成（libobs のみ）
cmake --preset ubuntu \
  -DENABLE_BROWSER=OFF -DENABLE_VLC=OFF -DENABLE_UI=OFF \
  -DENABLE_FRONTEND=OFF -DENABLE_PLUGINS=OFF -DENABLE_SCRIPTING=OFF \
  -DENABLE_WEBRTC=OFF -Wno-dev

# ビルド
ninja -C build_ubuntu libobs.so
```

## OBS コントリビューションルール

- コードスタイル: Kernel Normal Form (Linux variant), タブ8カラム, 120カラム制限
- コミット: `libobs: Fix description` 形式, 50/72ルール, 現在形, 英語
- **AI生成コードの提出は禁止** — 修正内容を自分で完全に理解し説明できること
