# PRIVATE MESSENGER — Brand foundation

Status: initial visual direction, not yet integrated into the Electron UI or installers.

## Brand idea

A calm, modern private-messaging product. The identity should communicate clarity, control and trust without implying that branding alone guarantees anonymity or any particular security property.

## Logo

- Primary mark: `private-messenger-mark.svg`
- Two interlocking conversation forms represent a private exchange.
- Use the mark on dark or light neutral surfaces with sufficient clear space.
- Do not redraw, stretch, rotate or add effects to the mark.

## Color tokens

| Token | Hex | Intended use |
|---|---|---|
| Ink 950 | `#0A1426` | Deep dark surfaces |
| Navy 900 | `#172B4D` | Dark brand surface |
| Blue 500 | `#2878F0` | Primary action/accent |
| Sky 300 | `#63B3FF` | Highlight/accent |
| Sky 200 | `#9CCEFF` | Secondary highlight |
| White 50 | `#F7FBFF` | High-contrast foreground |

## Typography and interface

- Prefer the platform/system sans-serif stack for a native, readable feel.
- Use sentence case for controls and navigation.
- Keep layouts spacious, restrained and consistent across light and dark themes.
- Blue is an accent, not a substitute for accessible contrast.
- Preserve the existing accessibility, localization and keyboard-navigation behavior.

## Product naming

- Display name: PRIVATE MESSENGER
- Compact display name: Private Messenger
- Keep protocol names, Session IDs, upstream library names and legally required notices accurate.
- Do not remove Session Foundation or third-party attribution required by GPL-3.0 and upstream licenses.

## Integration checklist

1. Review SVG rendering and export platform-specific PNG/ICO/ICNS assets.
2. Integrate the mark into app window, tray, about screen and installers.
3. Update localized app-name and menu strings without changing protocol identifiers.
4. Keep app ID, production data directory and update feed unchanged until migration and release ownership are implemented and tested.
5. Verify contrast and appearance in light/dark themes and on Windows, macOS and Linux.
