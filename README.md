# tdesk client builds

Branded RustDesk client builds for tdesk (desk.tsaleh.com): the app name, icon, colors and server settings are built in.

- Settings: `tdesk-config.json` (server, key, API server, name, colors, default options).
- Icon and logo: `brand/icon.png`, `brand/logo.png`.
- Build: Actions → "Custom Windows/macOS/Android Client Generator" → Run workflow (version defaults to 1.5.5). Each build is uploaded as a run artifact.

The workflows are adapted from [rdgen](https://github.com/bryangerlach/rdgen) (AGPL-3.0) and build [RustDesk](https://github.com/rustdesk/rustdesk) (AGPL-3.0). The builds are unsigned unless signing secrets are added.
