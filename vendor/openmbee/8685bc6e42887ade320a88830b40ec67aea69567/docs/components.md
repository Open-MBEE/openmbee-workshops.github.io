# Components

All components need tokens, foundations, components, and a `.openmbee-theme` scope.
The [examples](../examples/index.html) include rendered components and copyable markup.

| Component | Base class | Supported modifiers |
| --- | --- | --- |
| Button/link | `openmbee-button` | `openmbee-button--secondary` |
| Panel | `openmbee-panel` | `openmbee-panel--featured` |
| Organization | `openmbee-organization-card` | `openmbee-organization-card--violet`, `openmbee-organization-card--neutral` |
| Resource link | `openmbee-resource-card` | None |
| Label | `openmbee-label` | `openmbee-label--violet`, `openmbee-label--muted` |
| Logo field | `openmbee-logo` | None; primary artwork on black |

Modifiers always accompany their base class. `.openmbee-dark` supplies a dark
palette for panels or larger sections, including nested cards. Labels with cyan or
violet backgrounds retain their explicit high contrast text colors.

## Markup and behavior

- Use anchors for destinations and native buttons for actions. Buttons have a
  44px minimum height; use native `disabled` only on buttons, never on anchors.
  There are no JavaScript actions in this CSS library.
- Use section/article elements with meaningful headings for panels and organizations.
  Match heading levels to the consuming page. Organization accent colors are
  decorative; put any category or status in text.
- Resource cards are single anchors. Do not nest links or buttons inside them.
  Use a descriptive heading and visible action text. Resource cards change border
  and shadow on hover and retain an outlined keyboard focus state.
- Labels are static spans, not controls or live status announcements. Never convey
  meaning by color alone.
- Give logo images meaningful alt text when identifying the brand; use empty alt
  when adjacent text repeats it. Keep the supplied aspect ratio and isolation zone.
  The example logo field is illustrative; verify clear space at the intended size
  against the official guideline diagram. Single colour artwork is for white only.

## Layout and accessibility

`.openmbee-grid` has two equal columns and becomes one below 760px. Cards allow long
words to wrap. Panels reduce padding below 620px. `.openmbee-actions` wraps controls.
Typography uses rem units and fluid headings. Components contain no animation.

Check all pages at 320px and desktop widths, 200% zoom, keyboard-only navigation,
and with a screen reader. Focus outlines use semantic colors for light/dark surfaces.
Subtle card borders are decorative grouping, not the sole control affordance.
Links retain underlines except buttons and whole resource cards, which have a visible
underlined action. Consumer resets and overrides can affect these behaviors.
