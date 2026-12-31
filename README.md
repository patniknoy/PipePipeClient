# PipePipeClient (unofficial fork with portrait zoom)

**This is an unofficial, modified version of [PipePipeClient](https://github.com/InfinityLoop1308/PipePipeClient)**, the Android app code of [PipePipe](https://github.com/InfinityLoop1308/PipePipe). It is not made, endorsed or supported by the PipePipe developers. Please don't report problems with this version to them.

⚠️ **Disclaimer: this mod was made with AI (Claude).** It is not guaranteed to work, may contain bugs, and may stop working at any time. Use it at your own risk and back up your data first.

For the full description, features and screenshots, see the main repository: **[patniknoy/PipePipe](https://github.com/patniknoy/PipePipe)**.

## Branches

| Branch | Contents |
| --- | --- |
| [`portrait-zoom`](https://github.com/patniknoy/PipePipeClient/tree/portrait-zoom) | The modified app code for version 5.7.1, for reading. Newer versions are built by applying the [patch](https://github.com/patniknoy/PipePipe/blob/main/.github/mod/portrait-zoom.patch) to the original code. |
| `dev` (this one) | The original code. Only this README is changed. |

## Changes in `portrait-zoom` (31 December 2026)

- Pinch to zoom also works in the normal portrait view, not only in fullscreen. Drag to move around, double-tap to reset.
- The debug build is named "PipePipe Portrait Zoom" and has its own app ID, so it installs next to the original.

## Build

Build from [patniknoy/PipePipe](https://github.com/patniknoy/PipePipe), which downloads the original code and applies the zoom change.

## License

GNU GPL v3, the same as the original. See [LICENSE](LICENSE). There is no warranty. Copyright in the original code stays with the PipePipe and NewPipe authors.
