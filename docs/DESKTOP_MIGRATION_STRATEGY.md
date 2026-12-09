# Desktop Identity and Data Migration Strategy

Branch: `private-messenger/project-foundation`

## Why this is required

The current Electron application derives part of its platform identity and default storage location from its packaged product identity. The repository also explicitly uses a Session-named profile for non-production instances. Changing the visible product name or application identifier without a migration plan can make an existing installation appear to be a fresh install, leave encrypted local data behind, or break update continuity.

## Required migration design

### 1. Separate visible branding from protocol identity

- Introduce PRIVATE MESSENGER as the user-facing product name.
- Keep Session protocol, Session IDs, libsession interfaces, Service Node behavior, cryptographic formats and compatibility semantics unchanged.
- Do not rename upstream dependencies merely to remove the word Session.

### 2. Preserve existing local data

Before changing Electron app identity or storage paths:

- Determine the effective production `userData` path on Windows, macOS and Linux for currently released Session Desktop builds.
- Determine the target PRIVATE MESSENGER path for each platform and release channel.
- Define a one-time migration that locates the old profile and moves or safely reuses the existing encrypted database, configuration, attachments and other required state.
- Make migration idempotent: a restart or interrupted migration must not corrupt or overwrite data.
- Never delete the source profile automatically after copying. Retain a recoverable backup until the new profile is validated.
- Handle permissions, disk-full errors, locked files, symlinks and concurrent app instances.
- Provide clear logs without exposing keys, recovery phrases, message contents or other secrets.
- Test both upgrade-in-place and fresh installation paths.

### 3. Treat application identifiers as distribution contracts

- Select a stable reverse-DNS identifier owned/controlled by the project before the first public release.
- Check Windows AUMID, macOS bundle identifier, Linux desktop entry and executable naming together.
- Decide whether existing Session installations are upgraded in place or installed side-by-side. Do not accidentally promise either behavior through an isolated appId edit.
- Do not impersonate Session Foundation or reuse its publisher identity, signing certificates or release credentials.

### 4. Establish update ownership before enabling automatic updates

- Configure a PRIVATE MESSENGER-controlled release repository and update metadata.
- Establish signing keys/certificates and a documented release process.
- Verify artifact signatures and update metadata on every supported OS.
- Keep development, alpha and stable channels isolated.
- Never point a branded build at upstream Session release artifacts unless an explicitly reviewed compatibility policy authorizes it.

### 5. Rollout gates

A public release must not proceed until:

1. Migration tests prove existing encrypted local data remains accessible.
2. Fresh installs create the expected new profile.
3. Repeated and interrupted migrations are safe.
4. App identifiers and shortcuts are correct on Windows, macOS and Linux.
5. Update feeds and signing identities belong to the project and are verified.
6. GPL-3.0 source and third-party notices accompany distributed binaries.

## Current status

This document defines required engineering gates. No profile migration, application-ID change, signing configuration, update-feed change or production build is claimed to have been implemented or tested yet.
