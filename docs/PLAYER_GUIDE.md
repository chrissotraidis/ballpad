# BallPad player guide

[Back to the README](../README.md)

## First launch and game data

1. Launch BallPad to open **Add your game**.
2. Choose **Choose ISO or GCM** and select your supported image, or place it in
   BallPad's Files folder and choose **Import from BallPad Folder**.
3. Keep BallPad open while it copies and validates the image.
4. Choose **Start the Game** when the data is ready.

The folder route takes an ISO or GCM image, not an extracted `files` directory.
BallPad ignores its retained installation and picker Inbox when listing images
you placed in Files. Temporary picker copies are removed after each import
attempt; manually supplied originals and existing game data are preserved.

Wrong game codes, revisions, headers, and sizes are rejected without replacing
existing valid data. Use **Game Data** in the menu to manage the image later;
memory-card import/export is separate. Do not erase the app container to fix a
launch problem.

For local scripted Simulator scenarios, `SIMCTL_CHILD_STRIKERS_DATA` can point
to a private image path. This development route does not bundle that image.

## Controls and the three-dot menu

The touch overlay adapts SunPad's GameCube controls and native menu. BallPad's
changes live alongside the unmodified vendored reference.

- **Movement:** touch the lower-left movement area to place the stick at your
  thumb. It is invisible at rest and disappears on release.
- **GameCube buttons:** D-pad and L on the left; C-stick, A/B/X/Y, Z, R, and Start
  on the right. Touch shoulders provide analog pressure and the digital click.
- **Controls:** controller button mapping, touch visibility, and touch settings.
  Touch and physical-controller input can be used together.
- **Touch Control Settings → Move controls:** drag a control, select it to change
  its size or visibility, then choose **Done**. Phone and iPad layouts are stored
  separately. Reset restores the current device's layout.
- **Display:** FPS counter, render resolution, and aspect ratio. The experimental
  frame-rate limiter is separate from these display settings.
- **Game data, memory card, diagnostics, and About & Credits** are available
  from the same menu. Credits and license texts are bundled for offline viewing.

If a layout is uncomfortable or an input behaves incorrectly, include your device,
controller model, and reproduction steps in a report. Touch and controller feedback
helps improve the defaults.
