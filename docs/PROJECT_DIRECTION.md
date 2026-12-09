# PRIVATE MESSENGER — Project Direction

## Product goal

Build a publicly available, cross-platform messenger based on Session Foundation's
Session Desktop codebase. The product should have its own identity and interface
while preserving Session's established messaging, privacy, and network foundations.

## Product decisions

- **Product name:** PRIVATE MESSENGER
- **Audience:** Anyone who wants to use the application; the project is not limited
  to a private circle of invited users.
- **Registration:** Always open. Do not add an invitation-code gate to account creation.
- **Private spaces:** Private conversations and invitation-controlled groups may be
  offered as in-product privacy features. They do not imply that the underlying
  Session network is a separate or closed network.
- **Platforms:** Desktop first; Android and iOS follow after the desktop direction
  and shared product identity are established.
- **Foundation:** Session Foundation's Session Desktop and the compatible Session
  protocol/network components.

## Architecture and security guardrails

1. Keep Session's cryptographic identity, key handling, message encryption,
   transport, and network integration intact unless a change is separately
   designed, reviewed, and tested.
2. Never claim end-to-end encryption or anonymity for a feature without verifying
   that the implementation actually provides it.
3. Do not introduce a conventional account database or third-party backend as a
   replacement for Session's identity, cryptography, or message transport.
4. Treat product branding and user-interface changes as separate from protocol
   changes.
5. Any future service used for optional product features must not receive Session
   private keys or plaintext message content unless a documented, reviewed design
   explicitly requires it.
6. Preserve upstream copyright notices and comply with the repository's GPL-3.0
   license and all applicable third-party licenses when distributing modified
   builds.

## Initial implementation sequence

1. Establish this product direction and a dedicated development branch.
2. Audit application name, icons, installer metadata, update channels, and visible
   Session branding before changing them.
3. Apply a consistent PRIVATE MESSENGER desktop identity in a small, reviewable
   set of changes.
4. Build and test desktop packages on supported operating systems.
5. Plan corresponding Android and iOS branding and release work.
6. Consider additional product features only after their security and protocol
   impact is understood.

## Important distinction

Open registration means anyone can create and use an account in the app. It does
not, by itself, create a private network or prevent users from communicating with
other compatible Session clients. A genuinely separate network would be a distinct
protocol and infrastructure project, not a cosmetic registration setting.
