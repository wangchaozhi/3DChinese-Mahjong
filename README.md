<div align="center">

<img src="icon.svg" width="96" height="96" alt="3DChinese-Mahjong Logo" />

# 3DChinese-Mahjong

**A complete 3D Chinese Mahjong game built with Godot 4 and GDScript — zero external art assets required.**

[![Release](https://img.shields.io/github/v/release/wangchaozhi/3DChinese-Mahjong?color=007aff&label=Release)](https://github.com/wangchaozhi/3DChinese-Mahjong/releases)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Stars](https://img.shields.io/github/stars/wangchaozhi/3DChinese-Mahjong?style=flat&color=f59e0b)](https://github.com/wangchaozhi/3DChinese-Mahjong/stargazers)
[![Godot CI](https://github.com/wangchaozhi/3DChinese-Mahjong/actions/workflows/godot-ci.yml/badge.svg)](https://github.com/wangchaozhi/3DChinese-Mahjong/actions/workflows/godot-ci.yml)

**English** | [简体中文](README.zh-CN.md) | [日本語](README.ja.md)

[Download Latest](https://github.com/wangchaozhi/3DChinese-Mahjong/releases/latest)

</div>

A complete 3D Chinese Mahjong game written in Godot 4.7 and GDScript. It features a full 136-tile set, 1 human player vs. 3 AI opponents, Chow/Pong/Kong/Hu mechanics, multi-round scoring, a 3D table, procedurally generated UI, and synthesized sound effects.

## Screenshots

Images from the [Zhihu project showcase](https://zhuanlan.zhihu.com/p/2095651789966202171).

**Opening Hand**

![Opening Hand](docs/images/zhihu/2095651789966202171-01.jpg)

**Gameplay & Melds (Chow / Pong / Kong / Hu)**

![Gameplay & Melds](docs/images/zhihu/2095651789966202171-02.jpg)

**AI Match**

![AI Match](docs/images/zhihu/2095651789966202171-03.jpg)

## Features

- Supports Chow (吃), Pong (碰), Exposed Kong (明杠), Concealed Kong (暗杠), Added Kong (补杠), Robbing the Kong (抢杠胡), Self-Draw (自摸), Discard Win (点炮), and Exhaustive Draw (流局).
- Built-in hand patterns (番型) and zero-sum scoring with cumulative multi-round score tracking.
- AI opponents powered by shanten search, discard value evaluation, and visible-tile tracking.
- 3D scene, tile faces, UI, and sound effects are all procedurally generated in code with no external art dependencies (only a ~92 KB CJK subset font is bundled for the Web export).
- GitHub Actions automatically validates and exports Windows, Linux, Web, macOS, Android, and iOS builds on version tags.

## Download

Go to [Releases](https://github.com/wangchaozhi/3DChinese-Mahjong/releases) to download the latest build.

Release assets typically include:

- Windows x86_64 archive
- Linux x86_64 archive
- Web static bundle
- macOS universal archive
- Android arm64 APK
- iOS Xcode project archive (if Apple signing credentials are configured in the repository, CI also attempts to produce an IPA)
- `PRODUCT_CHANGELOG-<tag>.md` product changelog and per-platform export logs

## Running the Project

Requires **Godot 4.7 stable**. Using the console-enabled Godot executable is recommended so you can inspect script parsing and runtime logs.

If `godot` is in your PATH:

```powershell
godot --path .
```

If `godot` is not in your PATH, replace it with the full path to your local Godot 4.7 console executable:

```powershell
& "C:\Path\To\Godot_v4.7-stable_win64_console.exe" --path .
```

## Development & Verification

Refresh imports and check for GDScript parse errors:

```powershell
godot --headless --path . --import
```

Run the automated match regression test. This mode lets an AI play the human seat and completes 6 rounds at 20x speed before exiting:

```powershell
$env:MJ_AUTOPLAY = "1"
godot --headless --path . --quit-after 200000
Remove-Item Env:\MJ_AUTOPLAY
```

Optional visual verification renders frame sequences and an audio track:

```powershell
godot --path . --write-movie .\movie\mj.png --quit-after 240
```

A few `ObjectDB instances leaked` messages on exit are typically Tween cleanup warnings during Godot shutdown and can be safely ignored in this project.

## Release Workflow

Pushing a version tag triggers GitHub Actions to build and create a GitHub Release automatically:

```powershell
git tag v1.0.0
git push origin v1.0.0
```

Windows and Linux are required builds; failures block the release. Web, macOS, Android, and iOS are supplementary builds that may fail while retaining export logs. See [docs/RELEASE.md](docs/RELEASE.md) for variables, secrets, and signing setup.

## Project Structure

| Path | Description |
|---|---|
| `scripts/rules.gd` | Win detection, tenpai/waiting tiles, hand patterns (fan), and tile naming utilities |
| `scripts/ai.gd` | AI shanten search, discard selection, and meld decisions |
| `scripts/game.gd` | Game state, async turn flow, meld arbitration, and scoring |
| `scripts/main.gd` | 3D scene, UI, input handling, audio, and visual layout |
| `scripts/tile_node.gd` | Individual 3D tile node |
| `scripts/sfx.gd` | Procedural sound effect synthesis |
| `fonts/cjk_subset.ttf` | CJK subset font for Web builds (Noto Sans SC, OFL license) |
| `tools/build_cjk_font.py` | Script to regenerate the subset font |
| `scenes/main.tscn` | Minimal main scene attaching only `main.gd` |
| `docs/ARCHITECTURE.md` | Detailed architecture, data models, and algorithm notes |
| `docs/RELEASE.md` | CI release, signing, and release asset documentation |

## Design Conventions

This project intentionally keeps `scenes/main.tscn` to a single root node—the table, tiles, UI, and sound effects are all constructed in GDScript. The game logic layer has no dependency on 3D or UI; `main.gd` solely renders state, captures input, and calls `game.submit()`.

Desktop builds prefer system Chinese fonts (Microsoft YaHei on Windows) and fall back to the bundled `fonts/cjk_subset.ttf` for missing glyphs. Because browsers cannot read system fonts, Web builds use the bundled font directly. The subset only includes characters referenced in script strings; regenerate it after adding new Chinese text:

```powershell
pip install fonttools
python tools/build_cjk_font.py <NotoSansSC font file>
```

## License

This project is open-sourced under the [MIT License](LICENSE). The bundled Noto Sans SC font is licensed under the [SIL Open Font License 1.1](fonts/OFL.txt).
