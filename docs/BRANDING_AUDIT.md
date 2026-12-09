# Branding and Distribution Audit

Branch: `private-messenger/project-foundation`

## Scope

Initial repository inspection for the PRIVATE MESSENGER rebrand. This is an inventory, not a claim that a branded build has been produced or tested.

## Confirmed findings

| Area | Current implementation | Assessment |
|---|---|---|
| Package identity | `package.json`: `name=session-desktop`, `productName=Session` | User-visible packaging identity; change only alongside installer and update review. |
| Windows application identity | `build.appId=com.loki-project.messenger-desktop`; `ts/mains/main_node.ts` hardcodes the same AUMID | Platform identity. A new ID may create a separate Windows app profile and affect shortcuts/updates. |
| Windows installer | `build/installer.nsh` creates and deletes `Session.lnk`; completion-page text says “Start Session when Windows starts” | Safe branding target after product identity decision. |
| Publisher/signing | `package.json` contains publisher `Session Technology Stiftung`; macOS notarization uses environment credentials | Requires legitimate PRIVATE MESSENGER signing identities. Never substitute invented publisher/certificate values. |
| User data path | `ts/node/config/user_config.ts` uses `Session-${storageProfile}` for non-production profiles; production uses Electron's default userData path | High-risk migration area. Preserve access to existing databases, keys, attachments, and configuration. |
| Tray icon | `ts/node/tray_icon.ts` loads assets from `images/session/`; tooltip uses localized `appName` | Branding/assets target. |
| Main window icon | `ts/mains/main_node.ts` loads `images/session/session_icon.png` on Linux | Branding/assets target. |
| Linux AppImage launcher | `build/afterPackHook.js` renames the executable dynamically; `build/launcher-script.sh` invokes the generated executable | Keep executable-name assumptions synchronized with package metadata. |
| Auto-update | `electron-updater` is used; updater checks a release version advertised by the app and then queries GitHub | Must inspect release feed, repository, channels, signing and artifact naming before changing update ownership. |
| Protocol/network dependencies | Package dependencies include Session Foundation libsession, Curve25519, libsodium and Session-hosted packages; main process loads the Service Node cache | Preserve these protocol, cryptographic and network components. They are not cosmetic branding. |
| Public documentation | `README.md` still points to getsession.org and Session Foundation repository/issues/releases; license/attribution section names upstream copyright holders | Replace project-specific support/download links only when PRIVATE MESSENGER destinations exist. Preserve required GPL and upstream notices. |

## Guardrails

1. Do not globally replace the word “Session”. It appears in protocol, library, upstream attribution and compatibility contexts.
2. Do not change application IDs, data directories, update feeds, signing configuration or release ownership as isolated cosmetic edits.
3. Before changing the app ID or data directory, define a migration/upgrade plan that prevents accidental creation of an empty profile or loss of access to existing encrypted local data.
4. Keep GPL-3.0 compliance and all applicable third-party notices.
5. Keep Session protocol, cryptography, identity and transport intact unless a separately reviewed technical change explicitly requires otherwise.
6. Do not claim end-to-end encryption, anonymity, independent network operation or verified release security without implementation and build evidence.

## Next implementation sequence

1. Complete a focused inventory of updater endpoints, release workflow, localization app-name keys, menus/about screen and icon assets.
2. Decide the distribution/update model and signing ownership for PRIVATE MESSENGER.
3. Implement a small, reviewable branding slice (localized product name, installer text and new app artwork) without changing protocol or stored user data.
4. Build and test on supported desktop platforms, including upgrade/data-preservation and update-signature checks.
5. Plan Android/iOS only after the desktop product identity and release pipeline are stable.
