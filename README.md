## README

**This is an unofficial, modified version of [PipePipeClient](https://github.com/InfinityLoop1308/PipePipeClient)**, not made, endorsed or supported by the PipePipe developers.

⚠️ **Disclaimer: this mod was made with AI (Claude).** It is not guaranteed to work, may contain bugs, and may stop working at any time. Use it at your own risk and back up your data first.

**Version: 5.7.1-zoom.1** (based on original PipePipe **5.7.1**, build **1** of this fork)

Changes, 31 December 2026:

- Pinch to zoom also works outside fullscreen, in the normal portrait view (`PlayerGestureController.kt`, `BasePlayerGestureListener.kt`, plus a comment in `PlayerUiModeController.kt` and the setting text in `strings.xml`).
- The debug build has its own name, app ID, version and APK filename (`app/build.gradle`). The update check ignores the build number of this fork (`NewVersionWorker.kt`).

License: GNU GPL v3, the same as the original. See [LICENSE](LICENSE). There is no warranty. Copyright in the original code stays with the PipePipe and NewPipe authors.

Build it from [patniknoy/PipePipe](https://github.com/patniknoy/PipePipe), which includes this repository as a submodule.

---

The client of [PipePipe](https://codeberg.org/NullPointerException/PipePipe).
