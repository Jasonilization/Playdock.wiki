# The Skin System

Playdock's library has two independent axes, both changeable in Settings → Library Look (or the
first-launch setup wizard):

- **Layout** (`LibraryLayoutStyle`) - the *structure*: Grid, Shelves, Sidebar, List, Steam-style,
  Carousel, Spotlight. Real, distinct navigation models researched against actual apps (PS5/Xbox
  home screens, Music.app, Playnite, Apple TV, Steam's own current library), not the same grid
  reskinned seven times.
- **Skin** (`PlaydockSkin`) - the *look*: 7 real visual identities (Luxury, Glass, Brutalist,
  Terminal, Soft, Pixel, Minimal), each ported from its own real HTML/CSS mockup rather than an
  approximation of it.

Any layout can be paired with any skin.

## How the Grid layout is rendered

The Grid view - the default, most-used layout - is rendered by a real `WKWebView`
(`Sources/ExeDock/Support/SkinWebGridView.swift`), loading the actual per-skin HTML/CSS from
`Sources/ExeDock/Resources/SkinTemplate/` (`index.html`, `skins.css`, `skins.js`). This isn't an
approximation rebuilt in SwiftUI - it's the literal mockup markup and stylesheet each skin was
designed from, populated with real game data (title, genre, description, art, running/custom state)
via a small JSON bridge, with clicks routed back to Swift through
`window.webkit.messageHandlers.playdock`.

If you want to add a new skin or tweak an existing one's look, **edit `skins.css`/`skins.js`
directly** - that's the real source of truth for what Grid looks like, and it takes effect on the
next rebuild with no SwiftUI changes needed.

## Steam-style and Spotlight also embed the real grid

Steam-style's poster grid and Spotlight's "Also In Your Collection" section are structurally the
same shape Grid itself is - a filtered set of cards in a wrapping grid - so they embed a second,
lighter `WKWebView` (`SkinWebGridFragmentView.swift`) that renders the exact same real `.card`
markup as Grid, just without the topbar/search field around it
(`window.PlaydockRenderGridFragment` in `skins.js`, and the small `.grid-fragment` CSS override in
`skins.css`). Each skin's card markup lives in exactly one place (the `CARDS` registry in
`skins.js`) - both the full Grid page and every embedded fragment call the same functions, so
there's never a second, drifting copy of what a card looks like.

## How the other four layouts are rendered

Shelves, Sidebar, List, and Carousel are real native SwiftUI
(`Sources/ExeDock/Views/LibraryLayouts.swift`), reading the same `PlaydockSkin` tokens (accent
color, corner radius, font, border weight) through `cardSurface()`/`tileSurface()`
(`Sources/ExeDock/Support/DesignSystem.swift`) and `SkinBackground`
(`Sources/ExeDock/Support/SkinBackgrounds.swift`) for the per-skin background treatment. Every
skin's real `.art` filter/overlay (Terminal's scanning CRT lines, Brutalist/Pixel's saturation
bump, Glass's bottom gradient scrim) is ported too, via `skinArtTreatment()`, so a game's own
artwork gets the same treatment here as it does in Grid.

Glass renders through Apple's real Liquid Glass material (`glassEffect(_:in:)`) on macOS 26 and
newer, falling back to a manual translucent-material blend on any older system this app still
supports - see `CardSurface`/`TileSurface`'s own `glassSurface(shape:)` helper.

## Per-game accent tint

Cards, tiles, and the Launch/View Details buttons can pick up a subtle tint from that specific
game's own artwork - blended into the active skin's own accent (buttons/borders) or laid directly
over the art/card fill (`GameArtColor.swift`), never enough to override the skin's own identity. A
naive pixel average tends to land on a pale, low-saturation gray for a lot of real cover art (a
mostly-white background with a logo on it); `GameArtColor` keeps the image's own real hue but
pulls saturation/brightness into a range that actually reads as a color.

## Light and dark

Every skin has a genuinely separate light *and* dark identity - not every skin's original design
had both (some were designed dark-only), so those got real light variants built for them rather
than just being left dark regardless of system setting. The whole app follows the Mac's actual
current appearance; no skin is pinned to one mode. Terminal and Pixel's own accent color is a
different real value in light mode than in dark mode too (matching their own mockups exactly, not
just their surface colors).

## Real fonts

Skins with a strong typographic identity register their own bundled OFL-licensed display face at
launch (`Sources/ExeDock/Support/SkinFonts.swift`, files under
`Sources/ExeDock/Resources/Fonts/`) for their SwiftUI-rendered titles (grid cards use the WebView's
own Google Fonts `<link>` instead, matching the mockup exactly).
