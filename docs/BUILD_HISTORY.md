# BallPad build history

[Back to the README](../README.md)

Notes on the 1.0 builds, newest first, carried over from the README. Later versions are described in the GitHub release notes.

Version 1.0, build 7 updates the maintained engine to upstream Strikers v1.3.0.
It includes upstream fixes for an AI pass crash, goal replay hangs, and input lag
with VSync. BallPad retains its own iOS controller bridge, game-data importer,
and host pause hooks. Upstream's desktop settings app, Switch support, and
texture-pack controls are not BallPad features. See the
[v1.3.0 integration notes](45-strikers-v1.3-integration-2026-09-23.md).

Version 1.0, build 6 moves the engine pin forward ten upstream commits — including a
crash and texture-cache rework and a goal-replay crash fix — and adds a pause the host
can ask for. Opening the menu now stops the game rather than slowing it: two new weak
hooks in the port (`PortHostUIWantsPause`, `PortHostUIIdle`) hold the game still, keep
the audio transport fed so music carries on, and hand the frame to the interface. The
same hooks pace the loop when there is no surface to draw into, which build 4 could only
contain from outside. The Experimental frame row is renamed **Lift the Port's Frame Cap**:
it was called "Uncapped Frame Rate" and measured at 170 fps uncapped against 59.9 capped,
which on this engine is the game running fast rather than drawing more — vsync is what
holds a phone at sixty, not the limiter. See the
[engine notes](44-engine-rebase-and-pause-2026-09-22.md).

Version 1.0, build 4 makes the interface usable while the game is running. The port's
frame loop owns the main thread and SDL's pump hands UIKit two microseconds a frame,
so the three-dot menu was starved; and when the render surface was unavailable the
loop skipped the frame limiter and spun a core flat out, which is why the app stayed
unstable until it was backgrounded and brought back. The app now shares each frame
with UIKit, paces a loop nothing else is pacing, and does far less per-frame
diagnostic work. The three-dot button can also be hidden — **Controls ▸ Hide Menu
Button**, with a two-finger tap anywhere to bring it back. See the
[main-thread notes](43-sharing-the-main-thread-2026-09-22.md).

Version 1.0, build 3 repairs physical controller input. One controller was reaching
the game twice — once through BallPad's own GameController bridge and once through
SDL's MFi driver, which Aurora reads on its own account — so the engine saw two
GameCube pads pressing every button. A frame carrying both A and B is resolved as B
by the front-end screens that test B first, which is why the main menu worked and
every submenu behaved as if B had been pressed. The app's bridge is now the only
reader. Build 3 also stops a quick tap being dropped between queue hops, stops a
button held across a background from sticking down, and keeps the pad polled while
the overlay is being rebuilt. See the
[controller notes](42-physical-controller-single-reader-2026-09-22.md).

Build 2 refreshed the app icon, About & Credits, keyboard-aware problem reporting
and the FPS badge, added movie/scene diagnostics for rendering reports, and kept
imported game-data paths working when iOS relocates the app during an in-place
update.

Build 7 was installed in place and launched with game data on an iPad Pro; the
imported ISO, memory-card save, and preferences matched their pre-install hashes.
The owner subsequently reported that the game plays well on that iPad. Its
controller repair and live-match path passed focused Simulator checks; dedicated
physical controller and extended gameplay checks remain to be done.
Build 2 was played on iPad Pro and iPhone 14. Simulator checks cover the front
end, a live match with scoring and replay, memory-card screens, and focused
controls/settings flows.
Sustained performance, multitouch behavior, and full-game validation remain work
in progress.
