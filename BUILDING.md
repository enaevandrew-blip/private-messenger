# Building PRIVATE MESSENGER Desktop

This repository is a development fork of Session Desktop. The current branch contains
project direction, branding assets and a first desktop build workflow. It is not yet
a signed public release.

## Requirements

- Git
- Node.js 24.22.1
- pnpm 10.28.1
- Platform build prerequisites for Electron, SQLCipher and native dependencies

## Build locally

```bash
pnpm install --frozen-lockfile
pnpm build
pnpm build-release
```

Packaged installers are written to `release/` according to the existing
Electron Builder configuration.

For development mode:

```bash
pnpm build:dev
pnpm start-dev
```

## Build with GitHub Actions

1. Open the repository's **Actions** tab.
2. Select **PRIVATE MESSENGER desktop builds**.
3. Choose **Run workflow** and select branch
   `private-messenger/project-foundation`.
4. Wait for the Linux, Windows and macOS jobs to finish.
5. Download the corresponding installer artifact from the completed workflow run.

The workflow creates test build artifacts only. It does not publish a GitHub Release,
sign installers with a PRIVATE MESSENGER-owned certificate, notarize macOS builds,
or configure production auto-updates.

## First launch

- Windows: run the generated `.exe` installer.
- macOS: open the generated `.dmg`, then move the app into Applications.
- Linux: install the generated `.deb` on a supported Debian/Ubuntu system.

Unsigned builds may trigger operating-system security warnings. Do not bypass a
warning unless you have verified the artifact and trust the build source.

## Important status

The branding artwork is in `branding/`. The current packaging still uses inherited
Session application identifiers, product metadata and publisher configuration.
Do not distribute this as a finished PRIVATE MESSENGER release yet.

Before public distribution, complete app identity and data-profile migration,
replace upstream release/update ownership with project-controlled infrastructure,
configure legitimate signing identities, verify GPL-3.0 and third-party notices,
and test upgrades, fresh installs and data preservation on each platform.
