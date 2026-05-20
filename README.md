# srvl-bridge release artifacts

Public mirror for built release artifacts of [srvl/srvl-bridge](https://github.com/srvl/srvl-bridge). The source code is private; this repo carries only the **signed Android APK** and the **Minecraft plugin JARs** so they have a stable, no-auth download URL.

## What lives here

### Android app

Pushed when the source repo tags `android-v*`. Stable URL:

```
https://github.com/srvl/srvl-bridge-android-releases/releases/latest/download/srvl-bridge.apk
```

The signing cert SHA-256 is constant across releases — installs from one tag can update to the next directly.

### Minecraft plugin

Pushed when the source repo tags `mc-v*`. Latest assets are at the most recent `mc-v*` release. The Bridge plugin's in-process update checker reads this repo's releases list (filtered by tag prefix) and prints a one-line "update available" notice on the next server start.

## Versioning

Tags are upstream tags (`android-v0.2.0`, `mc-v0.2.0`). Release notes mirror the upstream release. Issues + source belong in the private repo; this is artifact-only.
