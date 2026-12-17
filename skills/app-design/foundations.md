# Foundations: layout, type, colour, materials, icons, motion, haptics

Numbers are Apple's unless marked (M3 = Material 3, W = WCAG 2.2, R = research or craft
source). Where Apple gives no number, that is said.

## Layout

- **Hit targets.** 44 x 44 pt minimum on iOS (Apple's absolute floor is 28 pt, for dense
  secondary controls only; do not design to it). 48 x 48 dp on Android, 8 dp apart (M3).
  A small glyph gets a larger invisible hit area. W 2.5.8 requires 24 px; we hold 44.
- **Padding around controls.** About 12 pt around elements with a visible bezel, about
  24 pt around ones without.
- **Safe areas.** Lay out inside them. Backgrounds and scrolling content extend under bars
  to the screen edge; controls and text do not. Never hide the status bar permanently.
  Leave the home indicator alone.
- **Margins.** Apple gives no number; the system's own apps use 16 pt on compact widths and
  20 pt on larger phones. Pick one and hold it on every screen.
- **Spacing scale.** 2, 4, 8, 12, 16, 20, 24, 32, 48, 64. Nothing off the scale (R). 2 is for a
  title over its subtitle and optical nudges; 20 is the wide-phone margin. Tight inside
  a group, generous between groups: related things are closer together than unrelated
  things, always. More space above a heading than below it. When in doubt, more space:
  start with too much and remove (R).
- **Separation.** Prefer space, then a background change, then a hairline. Borders around
  everything is the most common sign of an amateur layout (R). Never a card inside a card.
- **Reach.** People hold phones one-handed about half the time and change grip constantly
  (Hoober). Primary actions go in the lower half; never put a risky or essential action
  only in a top corner. Allow for left-handed use: do not hang meaning on the right edge.
- **Line length.** 45 to 90 characters for running text (R). On iPad, cap the content
  width; never let a paragraph run edge to edge.
- **Density.** About five to nine things are held in mind at once (Miller). Group, and
  show the rest on demand.
- **Adapting.** Decide layout from the width available (size class), never from the device
  name or orientation. Do not lock orientation without a reason (W 1.3.4). iPad gets a
  layout, not a stretched phone: two columns, a sidebar, or a capped width. On a folding
  iPhone the outer display is compact and the inner regular; keep content off the fold.

## Type

Use the platform's text styles as the scale, so size follows the user's setting.

| Style | Size / leading (pt) | Weight | Use |
|---|---|---|---|
| Large Title | 34 / 41 | Regular (Bold when emphasised) | the title of a top-level screen |
| Title 1 | 28 / 34 | Regular (Bold) | a hero figure, a section opener |
| Title 2 | 22 / 28 | Regular (Bold) | section headings |
| Title 3 | 20 / 25 | Regular (Semibold) | card titles |
| Headline | 17 / 22 | Semibold | row titles, emphasis at body size |
| Body | 17 / 22 | Regular | everything read |
| Callout | 16 / 21 | Regular | secondary body |
| Subhead | 15 / 20 | Regular | supporting lines |
| Footnote | 13 / 18 | Regular | metadata, helper text |
| Caption 1 | 12 / 16 | Regular | labels on small things |
| Caption 2 | 11 / 13 | Regular | the floor; use rarely |

- **Body is 17 pt. Nothing below 11 pt.** Callout (16) and Subhead (15) are for secondary
  text; the main reading text of a screen set below 17 is a finding unless the app's spec
  decided it. At the largest accessibility size Body is 53 pt
  and Large Title 60: design the layout that survives that (rows grow and wrap, they do not
  truncate what matters; a side-by-side pair stacks).
- **Five or six styles per app**, not all eleven. Two weights: regular (400 to 500) and
  emphasis (600 to 700). Never Ultralight, Thin or Light for interface text.
- **Hierarchy comes from weight and colour before size** (R). Three text colours: primary,
  secondary, tertiary. A big bold number with a small quiet label is a legitimate
  hierarchy; twelve sizes is not.
- **The system font carries the interface.** A brand face may appear in display moments
  (a title, a figure) if it is bundled, supports the text-size and bold-text settings, and
  is legible at its size. Never fetch a font at run time.
- **Numbers that change or align** use tabular figures.
- **Centre** only short, standalone text (an empty state, a figure). Body text is
  leading-aligned.
- **Capitals.** All caps for at most a short label, letterspaced; never for sentences.
  Sentence case for labels and titles; button titles in Title Case on iOS.
- Real quotation marks and apostrophes, a real ellipsis, non-breaking space before units.

## Colour

- **One tint colour** for what can be tapped. It is not decoration: if everything is tinted,
  nothing reads as interactive. Halide uses one highlight colour, for active state only.
- **Meaning colours**, used the same way on every screen, in every export: success (green),
  attention (amber), danger and destructive (red), information (the tint or blue). Always
  with a word or an icon (floor 6).
- **Neutrals.** Tint the greys slightly toward the brand hue (R). Text is never pure black
  on pure white for long reading, and never grey on a coloured surface: on colour, use the
  same hue lighter or darker (R).
- **Surfaces.** Three levels: the page, a group on it, a group within a group. In light
  mode the page is slightly tinted and groups are white, or the reverse; pick one.
- **Roughly 60 / 30 / 10**: neutral surfaces, secondary surfaces and text, tint and
  meaning. A rule of thumb, not a law.
- **Contrast** (floor 5): text to 17 pt 4.5:1; 18 pt and above, or bold, 3:1; icons and
  control outlines that carry meaning 3:1. Apple suggests aiming for 7:1 on small custom
  text. Check every pair in both appearances.
- **Placeholder and hint text is text**: 4.5:1. Tell an example from an entry by the
  visible label above the field and a lighter weight or italic, never by faintness.
- **Disabled controls** are exempt from the ratio but must still be readable; aim for 3:1
  and say why it is disabled.
- **Every custom colour has four values**: light, dark, and increased-contrast versions of
  each.
- **Gradients** only when they mean something (depth, a real material, data). Never the
  purple-to-blue wash, never gradient text.

## Dark mode

- Designed, not inverted. Offer no in-app appearance switch; follow the system.
- Base surfaces are dimmer, raised ones (sheets, cards, popovers) lighter: elevation is
  shown by lightness, not by shadow.
- Desaturate bright tints slightly; pure saturated colour vibrates on black.
- Hairlines and dividers must be visible in both; a shadow that works in light usually
  needs to become a lighter surface or a hairline in dark.
- Images and illustrations get a dark variant or sit on a surface.

## Materials and depth

- **Light comes from above** (R): raised things are lighter at the top and cast a shadow
  downward with a vertical offset and a soft blur. A zero-offset glow is decoration.
- **One elevation rule** per app: hairline or shadow, not both on the same element.
- **Liquid Glass (iOS 26 and later).** It belongs to the control and navigation layer
  (bars, tab bars, sheets), never the content layer. Flutter draws its own controls, so
  nothing is automatic: keep bars plain and translucent or solid, do not hand-roll glass on
  cards or content, and never tint more than the primary action. If a blur is used, test
  with Reduce Transparency and Increase Contrast.
- **Radius family.** One set (for example 8 small controls, 12 fields and chips, 16 cards,
  full for pills). A nested corner is the outer radius minus the padding.

## Icons

- One family, one weight, one style (outline or filled) per level of hierarchy. On iOS the
  SF Symbols look is the native one. In Flutter the Cupertino set is closest but small; one
  Material style used throughout (all rounded, or all outlined, never mixed with the plain
  set) or one bundled family is acceptable. Filled for the selected tab, outline for the rest.
- Sizes are tokens (for example 20, 24, 28). Do not scale a small icon up; put it in a
  tinted shape instead (R).
- An icon alone is a guess. Pair it with a label unless it is universal (close, share,
  search, add, back). Every icon button has a screen-reader label.
- Never emoji as interface icons (floor 14).

## Motion

Apple gives no durations: motion is purposeful, brief, cancellable, never the only carrier
of information, and avoided on things done constantly. Use Material's figures for timing:

- **Durations.** 50 to 200 ms for small things (a press, a checkbox, a fade), 250 to 400 ms
  for larger ones (a card expanding, a sheet), up to 500 ms for full-screen. Leaving is
  faster than arriving. Not one duration for everything.
- **Easing.** Decelerate on the way in, accelerate on the way out; never linear for
  movement. Springs for anything following a finger.
- **Response.** A press shows within 100 ms of being recognised as a press (a touch in a
  scrolling list is held briefly to tell it from a scroll). Anything over 1 s shows that work is happening;
  over 10 s shows progress, an estimate and a way to cancel. Aim to respond inside 400 ms.
- **Motion explains.** A thing that opens grows from where it was tapped; a thing dismissed
  goes back where it came from (Things 3's task opening into a card). Use the platform's
  own push, sheet and dismiss transitions.
- **One authored moment** per app or flow (the tick that completes a task, a milestone),
  not an entrance animation on every row.
- **Reduce Motion** (floor 9): replace slides, zooms and parallax with a fade; stop looping
  and decorative motion; keep springs tight. No more than three flashes a second, ever.

## Haptics

Only on iPhone, only with a visible change, only with these meanings:

| Haptic | For |
|---|---|
| success / warning / error (notification) | the outcome of a task: saved, needs attention, failed |
| light / medium / heavy impact | something physically lands: a snap into place, a card docking |
| selection | a value changes as a finger moves: a picker, a slider detent, a reorder |

Sparingly. A haptic on every tap is noise. Never the only feedback.

## Sound

Off unless the product is about sound. Never the only signal.
