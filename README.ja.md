<div align="center">

<img src="icon.svg" width="96" height="96" alt="3DChinese-Mahjong Logo" />

# 3DChinese-Mahjong

**Godot 4 と GDScript で構築された完全な 3D 中国麻雀 — 外部アート素材不要のフルプロシージャル実装。**

[![Release](https://img.shields.io/github/v/release/wangchaozhi/3DChinese-Mahjong?color=007aff&label=Release)](https://github.com/wangchaozhi/3DChinese-Mahjong/releases)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Stars](https://img.shields.io/github/stars/wangchaozhi/3DChinese-Mahjong?style=flat&color=f59e0b)](https://github.com/wangchaozhi/3DChinese-Mahjong/stargazers)
[![Godot CI](https://github.com/wangchaozhi/3DChinese-Mahjong/actions/workflows/godot-ci.yml/badge.svg)](https://github.com/wangchaozhi/3DChinese-Mahjong/actions/workflows/godot-ci.yml)

[English](README.md) | [简体中文](README.zh-CN.md) | **日本語**

[最新版をダウンロード](https://github.com/wangchaozhi/3DChinese-Mahjong/releases/latest)

</div>

Godot 4.7 と GDScript で記述された本格的な 3D 中国麻雀ゲームです。全 136 牌、プレイヤー対 AI 3 名の対局、チー・ポン・カン・アガリ、複数局の累計スコア、3D 麻雀卓、コード生成 UI、プロシージャル効果音を備えています。

## スクリーンショット

画像は [Zhihu プロジェクト紹介記事](https://zhuanlan.zhihu.com/p/2095651789966202171) より引用しています。

**配牌・開局**

![配牌・開局](docs/images/zhihu/2095651789966202171-01.jpg)

**対局と副露（チー・ポン・カン・アガリ）**

![対局と副露](docs/images/zhihu/2095651789966202171-02.jpg)

**AI 対局**

![AI 対局](docs/images/zhihu/2095651789966202171-03.jpg)

## 主な特徴

- チー、ポン、明槓、暗槓、加槓、槍槓、ツモ、ロン、流局に対応。
- 役（番型）判定とゼロサム得点計算を内蔵し、複数局にわたる累計スコアをサポート。
- AI は向聴数探索、捨て牌評価、見えている牌の情報をもとに意思決定を実施。
- 3D シーン、牌面、UI、効果音はすべてコードで生成され、外部アート素材への依存はありません（Web 版用に約 92 KB の中国語サブセットフォントのみ同梱）。
- タグプッシュ時に GitHub Actions が自動で検証を行い、Windows / Linux / Web / macOS / Android / iOS 向けビルドをエクスポート。

## ダウンロード

[Releases](https://github.com/wangchaozhi/3DChinese-Mahjong/releases) から最新版をダウンロードできます。

リリースアセットには通常以下が含まれます：

- Windows x86_64 アーカイブ
- Linux x86_64 アーカイブ
- Web 静的バンドル
- macOS universal アーカイブ
- Android arm64 APK
- iOS Xcode プロジェクトアーカイブ（リポジトリに Apple 署名情報が設定されている場合、CI が IPA の生成も試行）
- `PRODUCT_CHANGELOG-<tag>.md` 更新履歴と各プラットフォームのエクスポートログ

## 実行方法

**Godot 4.7 stable** が必要です。スクリプト解析や実行ログを確認しやすいため、コンソール出力対応の Godot 実行ファイルの使用を推奨します。

`godot` が PATH に通っている場合：

```powershell
godot --path .
```

PATH に通っていない場合は、ローカルの Godot 4.7 console 実行ファイルのパスに置き換えてください：

```powershell
& "C:\Path\To\Godot_v4.7-stable_win64_console.exe" --path .
```

## 開発と検証

インポートを更新し、GDScript の構文エラーをチェックします：

```powershell
godot --headless --path . --import
```

自動対局リグレッションテストを実行します。このモードでは AI が人間プレイヤーの席を代打し、20 倍速で 6 局を完了してから終了します：

```powershell
$env:MJ_AUTOPLAY = "1"
godot --headless --path . --quit-after 200000
Remove-Item Env:\MJ_AUTOPLAY
```

任意のビジュアル検証として、フレーム連番と音声トラックを書き出すこともできます：

```powershell
godot --path . --write-movie .\movie\mj.png --quit-after 240
```

終了時に少数の `ObjectDB instances leaked` が出力される場合がありますが、通常は Godot 終了時の Tween 解放に伴う警告であり、本プロジェクトでは無視して問題ありません。

## リリース手順

バージョンタグをプッシュすると、GitHub Actions が自動ビルドと GitHub Release の作成を行います：

```powershell
git tag v1.0.0
git push origin v1.0.0
```

Windows と Linux は必須ビルドであり、失敗するとリリースが中断されます。Web、macOS、Android、iOS は補助ビルドとして失敗を許容しつつエクスポートログを保持します。変数・Secrets・署名設定の詳細は [docs/RELEASE.md](docs/RELEASE.md) を参照してください。

## プロジェクト構成

| パス | 説明 |
|---|---|
| `scripts/rules.gd` | アガリ判定、聴牌、役（番型）、牌名ユーティリティ |
| `scripts/ai.gd` | AI の向聴数探索、打牌・鳴き判断 |
| `scripts/game.gd` | ゲーム状態、非同期進行、鳴き調停、得点計算 |
| `scripts/main.gd` | 3D シーン、UI、入力、オーディオ、レイアウト |
| `scripts/tile_node.gd` | 個別の 3D 麻雀牌ノード |
| `scripts/sfx.gd` | プロシージャル効果音合成 |
| `fonts/cjk_subset.ttf` | Web 版用の中国語サブセットフォント（Noto Sans SC、OFL ライセンス） |
| `tools/build_cjk_font.py` | サブセットフォントを再生成するスクリプト |
| `scenes/main.tscn` | `main.gd` のみをアタッチした最小限のメインシーン |
| `docs/ARCHITECTURE.md` | 詳細なアーキテクチャ、データモデル、アルゴリズム解説 |
| `docs/RELEASE.md` | CI リリース、署名、リリースアセットの説明 |

## 設計方針

本プロジェクトは意図的に `scenes/main.tscn` を単一のルートノードのみに保ち、麻雀卓・牌・UI・効果音をすべて GDScript で構築しています。ゲームロジック層は 3D や UI に依存せず、`main.gd` は状態の描画・入力の受け取り・`game.submit()` の呼び出しのみを担当します。

デスクトップ版はシステムの中国語フォント（Windows では Microsoft YaHei）を優先し、文字が不足する場合に同梱の `fonts/cjk_subset.ttf` へフォールバックします。ブラウザからはシステムフォントを参照できないため、Web 版は同梱フォントを直接使用します。サブセットにはスクリプト内の文字列で使われる文字のみが含まれるため、中国語テキストを追加した際は再生成してください：

```powershell
pip install fonttools
python tools/build_cjk_font.py <NotoSansSC フォントファイル>
```

## ライセンス

本プロジェクトは [MIT License](LICENSE) のもとで公開されています。同梱フォント Noto Sans SC は [SIL Open Font License 1.1](fonts/OFL.txt) に従います。
