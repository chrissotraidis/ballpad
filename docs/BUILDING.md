# Building BallPad

[Back to the README](../README.md)

Players build BallPad with PadMint as described in the [README](../README.md#get-ballpad). These are the developer builds.

## Build from source

Engine changes are maintained directly in the pinned source fork. To make local
changes, commit them in your engine fork and update its URL, commit, and tree in
`scripts/native/common.sh` and the dependency manifest. The build verifies source
identity before compiling.

Use an Apple Silicon Mac with Xcode 26.x or newer and its command-line tools, CMake,
Ninja, Git, Python 3.10+, and ripgrep. Keep your own supported game image in
ignored local storage. The [runbook](33-native-strikers-implementation.md)
and [dependency manifest](native-strikers-dependency-manifest.json) record
the engine and dependency pins. Preview 2 was built with Xcode 27.0; its device
and Simulator targets retain the iOS/iPadOS 17 deployment minimum.

From the repository root, bootstrap the pinned engine and dependencies, then
build the Simulator app:

```sh
scripts/native/bootstrap.sh --platform simulator
scripts/native/build.sh --platform simulator
```

Install and launch on an already-booted Simulator:

```sh
xcrun simctl install booted build/native/simulator-release/port/BallpadStrikers.app
xcrun simctl launch booted com.ballpad.strikers
```

For a device build, run bootstrap and build with `--platform device`. That
produces an unsigned app. A Simulator bundle cannot be installed on an iPad.

To sign that app with your own Apple account and install it on a connected
iPhone or iPad:

```sh
scripts/native/build.sh --platform device
scripts/native/install-device.sh
```

The device must be plugged in, unlocked, paired, and have Developer Mode on
(Settings > Privacy & Security > Developer Mode). Signing material is whatever
this Mac already has: the Apple Development certificate in the login keychain
and a provisioning profile Xcode has downloaded that covers the device. Nothing
is uploaded and no Apple account is contacted. Pass `--device`, `--identity` or
`--profile` when more than one is available, and `--sign-only` to stop before
installing.

Installing over an existing copy is an in-place update, so the app's container —
the imported disc image and the memory card — is kept. iOS keys that on the
`application-identifier` entitlement rather than the bundle identifier, so a copy
signed earlier by another tool can carry a string this script would not have
chosen; the installer names it in its refusal and the script re-signs with it and
retries once. If it still refuses, the copy on the device belongs to a different
team: export your memory card from inside the app, delete BallPad, and run it
again.

Bootstrap fetches the maintained engine fork into ignored `work/native/strikers`
and checks out the exact manifest revision. Engine changes belong in the maintained
fork; update the manifest pin after committing them there. Upstream authorship and
notices remain intact.
Do not commit `build/`, `work/`, `ref/`, or `.local-assets/`.

## Validation

```sh
scripts/native/test.sh --suite unit
scripts/native/verify-notices.sh --inventory-only --final
scripts/native/verify-notices.sh --final --require-bundle
scripts/native/verify-clean.sh --scope all
```

Simulator checks include `scripts/native/test.sh --suite acceptance --device <UDID>`
and `scripts/native/run-uitests.sh --run-id <id> --device <UDID> --form-factor pad`.
Scenario and UI runs record evidence under ignored `build/proofs/native-strikers/`.
See the [acceptance specification](34-native-strikers-acceptance.md) for what
each check establishes. Passing checks does not prove full-game or device readiness.

## Package an IPA

After building the device target and committing the exact app source, run:

```sh
scripts/native/package-release.sh --out build/releases/ballpad-preview-2 --source-ref HEAD
```

This creates an unsigned IPA, source-material archive, portable FFmpeg relink
archive, and `SHA256SUMS`. Keep those materials together when distributing a
build. The packager verifies the engine pin and exercises relinking with the
recipient’s Xcode paths. It does not upload anything or include game data.

## Contributing

Keep contributions small, preserve upstream notices, commit engine changes in
the maintained fork, and record visible results and remaining failures. Never commit
game images, extracted assets, generated game code, saves, signing material, or
private runtime evidence.

## Project map

| Path | Purpose |
| --- | --- |
| `mobile/` | Apple app, engine bridge, touch adapter, importer, and credits |
| `mobile/interface/sunpad/` | Unmodified SunPad interface with source revision and hashes |
| [Maintained Strikers fork](https://github.com/chrissotraidis/strikers) | Native engine with committed iOS/iPadOS adaptations |
| `scripts/native/`, `tests/native/` | Build, reproduction, audit, scenario, and UI tools |
| `notices/`, `ATTRIBUTION.md` | Upstream notices and contribution boundaries |
| `docs/` | Runbook, evidence, dependency manifest, and release readiness |
| `app/`, `host/` | Superseded static-recompilation experiment |
| `work/`, `build/`, `ref/`, `.local-assets/` | Ignored local sources, builds, evidence, and private game data |
