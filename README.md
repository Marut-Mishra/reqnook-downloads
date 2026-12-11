# ReqNook

[Use ReqNook in your browser](https://reqnook-qrf9.onrender.com) · [Desktop preview downloads](https://github.com/Marut-Mishra/reqnook-downloads/releases/tag/v1.4.0-rc.1)

An API workbench with shared workspaces, collections, environments, saved responses and team invitations. Desktop requests run on your computer automatically, including localhost, LAN and VPN APIs. No separate agent window or pairing key is needed in the desktop app.

| Computer | Download |
| --- | --- |
| Windows, most PCs | [Windows x64](https://github.com/Marut-Mishra/reqnook-downloads/releases/download/v1.4.0-rc.1/reqnook-desktop-windows-x64.zip) |
| Windows on ARM | [Windows ARM64](https://github.com/Marut-Mishra/reqnook-downloads/releases/download/v1.4.0-rc.1/reqnook-desktop-windows-arm64.zip) |
| Mac with Apple Silicon | [macOS ARM64](https://github.com/Marut-Mishra/reqnook-downloads/releases/download/v1.4.0-rc.1/reqnook-desktop-macos-arm64.zip) |
| Mac with Intel | [macOS x64](https://github.com/Marut-Mishra/reqnook-downloads/releases/download/v1.4.0-rc.1/reqnook-desktop-macos-x64.zip) |
| Linux, Intel/AMD | [Linux x64](https://github.com/Marut-Mishra/reqnook-downloads/releases/download/v1.4.0-rc.1/reqnook-desktop-linux-x64.zip) |
| Linux, ARM | [Linux ARM64](https://github.com/Marut-Mishra/reqnook-downloads/releases/download/v1.4.0-rc.1/reqnook-desktop-linux-arm64.zip) |

Extract the whole ZIP and open ReqNook.exe, ReqNook.app or ReqNook. Keep its accompanying files together. Sign in with the same account used on the website. New users can create an account at [signup](https://reqnook-qrf9.onrender.com/signup). To join an office workspace, ask its owner to invite your registered email; accept in Inbox.

These are preview builds. Publisher signing, Apple notarization, installers and automatic updates are not configured. macOS bundles have a local development signature rather than a trusted publisher signature. Follow your office's software policy; do not disable OS security protections. Linux needs Chromium sandbox support. Each archive has a matching SHA256 file on the release page.

Browser mode needs a CORS-enabled API and browser network permission where required. Desktop provides native HTTP access. Both use the same cloud accounts and shared storage, so internet access to the workspace is required. Free hosting may cold-start.

HTTP(S) support is tested. Full Postman/Hoppscotch parity is not complete: WebSocket, gRPC, MQTT, HTTP/3, OAuth acquisition, client certificates, cookie jars and user scripts are still pending. No market-leading speed/security claim is made.

This public repository distributes app binaries and documentation only. Application source and deployment configuration remain in a separate private repository. Downloads do not contain user data or configuration secrets.
