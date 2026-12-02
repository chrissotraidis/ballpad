# BallPad

<p align="center">
  <img src="mobile/ios/Assets.xcassets/AppIcon.appiconset/AppIcon.png" width="128" height="128" alt="BallPad geometric black-and-white soccer icon">
</p>

<p align="center">
  <img alt="Configured iOS and iPadOS target 17+" src="https://img.shields.io/badge/iOS%20%2F%20iPadOS%20target-17%2B-0A84FF?logo=apple">
  <img alt="Metal through Aurora and Dawn" src="https://img.shields.io/badge/renderer-Metal%20via%20Aurora-5E5CE6">
  <img alt="Native source port" src="https://img.shields.io/badge/game%20code-native%20source%20port-FF9F0A">
  <img alt="Experimental preview" src="https://img.shields.io/badge/status-experimental%20preview-FFD60A">
  <img alt="Game data not included" src="https://img.shields.io/badge/game%20data-not%20included-FF453A">
  <a href="https://github.com/chrissotraidis/padmint"><img alt="Build BallPad with PadMint" src="https://img.shields.io/badge/PadMint-build%20your%20own-3EB489"></a>
  <a href="https://discord.gg/xwHfUD2bxW"><img alt="Join the Discord community" src="https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&amp;logoColor=white"></a>
  <a href="https://discord.gg/UwhfwXx4C"><img alt="Join the BallPad Discord" src="https://img.shields.io/badge/Discord-BallPad%20community-5865F2?logo=discord&amp;logoColor=white"></a>
</p>

**Super Mario Strikers on iPhone and iPad, through the community native source port.**
BallPad is an experimental Apple app with Metal rendering, GameCube touch
controls, physical controller support and local game-data import. Supply your
own supported disc image. BallPad does not download or include game images,
extracted assets or saves.

BallPad is an iOS/iPadOS port of [new-coke/strikers](https://github.com/new-coke/strikers),
the native desktop port based on the [community decompilation](https://github.com/yannicksuter/smstrikers-decomp)
by Yannick Suter and contributors. [Aurora](https://github.com/encounter/aurora)
provides the platform and graphics layer, and [SunPad](https://github.com/chrissotraidis/sunpad)
provides the touch interface BallPad adapts. Engine changes live in the
maintained [Strikers fork](https://github.com/chrissotraidis/strikers), built
from `new-coke/strikers` v1.3.0 with the upstream history preserved. BallPad's
work is the Apple integration, touch adaptation, importer, mobile fixes, and
build and test tooling. See [full attribution](ATTRIBUTION.md) and
[third-party notices](THIRD_PARTY_NOTICES.md).

> [!NOTE]
> **AI disclosure:** BallPad uses substantial AI assistance for code, tests,
> documentation, debugging and maintenance. Some support replies and maintenance
> tasks are automated. There is no audited percentage of AI-generated code.
> Build, test and device records describe what was checked. This disclosure
> concerns BallPad's workflow, not the authorship of its upstream projects.

<a id="experimental-preview"></a>
## Get BallPad

Releases publish no app. BallPad is compiled from its decompilation, so
[PadMint](https://github.com/chrissotraidis/padmint) makes your own copy from
this repository's latest release.

You need an Apple Silicon Mac with Xcode, and once, in Terminal:

```sh
brew install cmake ninja ripgrep
```

1. Download [PadMint](https://github.com/chrissotraidis/padmint/releases/latest),
   unzip it and double-click `PadMint.command`.
2. Choose BallPad. PadMint builds the app and saves an unsigned IPA in your
   Downloads folder.
3. Install it with AltStore Classic, SideStore or Sideloadly, signing with your
   own Apple account.
4. Open BallPad. Under **Add your game**, choose **Choose ISO or GCM** and select
   your own **Super Mario Strikers USA (`G4QE01`, revision 0)** raw ISO or GCM
   image, or place it in BallPad's Files folder and choose **Import from BallPad
   Folder**. Choose **Start the Game** when the data is ready.

**Updating:** rebuild with PadMint and install over the existing app with the
same signing identity, and your saves stay. Uninstalling can remove local game
data and saves, so export your memory card from the menu first.

**No Mac?** You can build the iPhone and iPad app on GitHub's free Mac from
Windows, Linux or any computer with a web browser. Follow
[PadMint's steps](https://github.com/chrissotraidis/padmint#no-mac-build-on-githubs-mac).

First launch details, controls and the three-dot menu are in the
[player guide](docs/PLAYER_GUIDE.md).

## Current status

**BallPad 1.1.4 is the current version.** It fixes playing on a TV or monitor
connected to an iPad, where the game now comes up the right way up and fills the
screen. Its release notes record it being installed over the previous build with
saves kept, opened from PadMint and played on an iPad Pro connected to a
1280×720 TV with a controller. Since 1.1.3, **Show Touch Controls** at the top of
the ⋯ menu brings the touch controls back while a controller has hidden them.

The engine follows upstream Strikers v1.3.0. The owner reported that the game
plays well on an iPad Pro, and an earlier build was played on an iPad Pro and an
iPhone 14. Simulator checks cover the front end, a live match with scoring and
replay, memory-card screens, and focused controls and settings flows.

| Area | Current result |
| --- | --- |
| Game setup | Local import validates USA `G4QE01`, revision 0, raw ISO/GCM header and size |
| Rendering | Native engine with Metal presentation, render resolution and aspect-ratio settings |
| Controls | Floating movement stick, GameCube buttons, physical controller mapping, editable layouts |
| Saves | Sandboxed Slot A memory card, with import and export |
| Platforms | iPhone/iPad targets. The configured iOS/iPadOS 17 minimum is not verified oldest-device compatibility |

Known issues:

- Intro movies and some stadium introductions have reported rendering artifacts
  on hardware.
- Local multiplayer with two physical controllers is not wired, because the
  port's host seam carries a single pad.
- Controller rumble through SDL is unavailable.
- Sustained performance, multitouch behavior, dedicated physical controller
  checks and full-game validation remain in progress.

See the [build history](docs/BUILD_HISTORY.md), the
[controller notes](docs/42-physical-controller-single-reader-2026-09-22.md),
the [testing notes](docs/37-local-controls-2026-09-16.md) and the
[development record](docs/36-native-strikers-progress.md). Simulator results do
not establish physical-device performance.

## Frequently asked questions

<details>
<summary><strong>Is this native recompilation or emulation?</strong></summary>

The active app builds reconstructed C/C++ game source from `new-coke/strikers`
into native ARM64 code. Aurora supplies platform and graphics support, with
Dawn's Metal backend. It does not use a runtime PowerPC JIT.

BallPad's active source-port engine differs from GalaxyPad's ahead-of-time
PowerPC recompilation and Dolphin-derived runtime. The older static-recompilation
experiment in `app/` and `host/` remains in this repository for history. It is
not the engine built by `scripts/native/`.

</details>

<details>
<summary><strong>Is the game included, and which version do I need?</strong></summary>

Supply your own lawfully obtained **Super Mario Strikers USA, `G4QE01`, revision 0**
raw ISO or GCM image. Its raw size is **1,459,978,240 bytes**. Other regions,
revisions and compressed images are unsupported. Game data is never downloaded
or bundled by BallPad.

The executable builds reconstructed game code from the upstream source port,
which is separate from the disc image and assets supplied at first launch.
See [rights-status limitations](ATTRIBUTION.md#rights-status-limitations).

</details>

<details>
<summary><strong>Does it run at 60 FPS?</strong></summary>

The FPS badge is a live diagnostic reading. Performance varies with the scene and
device. Sustained iPad frame rates, thermals, audio quality and battery use still
need broader testing.

</details>

<details>
<summary><strong>Will updates preserve my save?</strong></summary>

Use an in-place update with the same application identity. Uninstalling the app
can remove local game data and saves. Imported game data is managed in the app
sandbox, and the active memory card is stored in app support data. Use the menu’s
memory-card export to keep a portable backup before changing installation or
signing boundaries.

</details>

## Report a problem

Open the three-dot menu → **Report a Problem**. Describe what happened and choose
**Continue**. BallPad saves a diagnostic log and prepares an issue for
[the BallPad repository](https://github.com/chrissotraidis/ballpad/issues).
Choose **Open GitHub**, review the draft, and manually attach the saved log from
**Files → BallPad → Diagnostics** before submitting. **Share Log…** also exports
it. A GitHub account is required to submit an issue.

The log includes build and device context, control settings, bounded recent
runtime and interface logs, movie decoder details, and scene and stadium
transitions. Review it before sharing. Nothing is uploaded or submitted
automatically.

Never attach disc images, extracted assets, saves or signing material.

## Build and contribute

```sh
scripts/native/bootstrap.sh --platform simulator
scripts/native/build.sh --platform simulator
scripts/native/test.sh --suite unit
```

Engine changes are maintained directly in the pinned source fork, and the build
verifies source identity before compiling. Keep contributions small, preserve
upstream notices and record visible results and remaining failures.

[Build instructions](docs/BUILDING.md) · [Implementation runbook](docs/33-native-strikers-implementation.md) ·
[Acceptance specification](docs/34-native-strikers-acceptance.md) ·
[Dependency manifest](docs/native-strikers-dependency-manifest.json) ·
[Documentation index](docs/INDEX.md)

## Community and support

[Join the Discord](https://discord.gg/xwHfUD2bxW) for help and news. It is one
community for BallPad and its sibling projects, such as KartPad, BlueWake and
MeleePad. Ask about setup, building with PadMint and installing, share how it
runs on your device, and hear about new releases first. The
[BallPad community on Discord](https://discord.gg/UwhfwXx4C) is for discussion
and testing feedback.

Found a bug? [Open an issue](https://github.com/chrissotraidis/ballpad/issues)
with your device, its OS version and the steps that led to it.

## License

BallPad's original code is [GPL-3.0-only](LICENSE). See [license scope](LICENSE-SCOPE.md)
for inherited material. SunPad's interface retains its GPL-3.0 license. Static
FFmpeg linkage also requires the applicable relinking and corresponding-source
material to accompany distribution. Upstream's CC0 offer covers its author's own
material within their rights. It does not clear reconstructed game code or other
third-party material.

BallPad builds on **new-coke/strikers**, **Yannick Suter and the Strikers
decompilation contributors**, **Aurora/Dawn**, **SDL**, **FFmpeg**, **SunPad**, and
their dependencies. The [manifest](docs/native-strikers-dependency-manifest.json),
[attribution](ATTRIBUTION.md) and [notice inventory](THIRD_PARTY_NOTICES.md)
identify their exact roles, revisions and license status.

## Legal

BallPad is an unofficial, fan-made project. It is not affiliated with, endorsed
by, or sponsored by Nintendo or Next Level Games. Super Mario Strikers and
related names and marks are trademarks of Nintendo (and their respective
owners). BallPad grants no rights to redistribute game images or assets. This
repository contains no game data, disc images, or extracted assets. To use it,
you need your own legally obtained copy of the game, and you build it yourself
on your own machine. Please don't share game files or builds made from them.
