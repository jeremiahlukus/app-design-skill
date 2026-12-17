# Flutter: how each rule is met, and the tests that prove it

Flutter draws every pixel itself, so nothing here is automatic: an iPhone app built with
default Material widgets looks and behaves like an Android app. This file is how to close
that gap. Check an API against the Flutter version in the repo before relying on it.

**Imports.** Where Material and Cupertino come from depends on the Flutter version. In
older versions `package:flutter/material.dart` and `package:flutter/cupertino.dart` both
ship with the SDK. From Flutter 3.50 they are the separate packages `material_ui` and
`cupertino_ui`; `cupertino_ui` usually arrives through `material_ui` without being a direct
dependency. Look at `pubspec.yaml` first: use what the repo already imports, and treat
naming `cupertino_ui` as adding a dependency, which needs saying.

## Tokens and theme

- One theme file: colour roles, text styles, spacing, radii, icon sizes, durations and
  curves as named constants, in light and dark, exposed through `ThemeData`
  (`ColorScheme`, `TextTheme`, component themes) and `ThemeExtension`s for anything
  Material has no slot for (meaning colours, spacing).
- Screens read `Theme.of(context)` and the extensions. A gate fails on a literal
  `Color(0x...)`, `fontSize:`, `fontWeight:` or `Duration(` outside the theme file, and on a
  bare number inside `EdgeInsets`, `SizedBox` or `Gap` in the screens folder. Shared
  component files count as screens for this. A drawn thing's own dimensions are named
  constants in its file. The gate lets through zero, ratios and fractions (`flex`,
  `aspectRatio`, an opacity, a `0.5` of something), and the coordinates of a drawn picture
  (a `CustomPainter`'s path on its own grid): those are not sizes on the screen's scale.
- **The iOS scale in Flutter's `TextTheme`** (set the sizes; the names are only slots):

  | iOS style | Slot | iOS style | Slot |
  |---|---|---|---|
  | Large Title 34 | `headlineLarge` | Callout 16 | `bodyMedium` |
  | Title 1 28 | `headlineMedium` | Subhead 15 | `bodySmall` |
  | Title 2 22 | `titleLarge` | Footnote 13 | `labelLarge` |
  | Title 3 20 | `headlineSmall` | Caption 1 12 | `labelMedium` |
  | Headline 17 semibold | `titleMedium` | Caption 2 11 | `labelSmall` |
  | Body 17 | `bodyLarge` | | |

  Screens use the slots; a `copyWith(fontWeight:)` in a screen is a new style and counts
  toward the five or six.
- Theme the components once (`FilledButtonThemeData`, `InputDecorationTheme`,
  `ListTileThemeData`, `CardThemeData`, `BottomSheetThemeData`, `DividerThemeData`) so no
  screen restyles a button.
- `themeMode: ThemeMode.system`. No in-app appearance switch.

## Making it feel like iOS

- **Transitions and back swipe.** `MaterialPageRoute` already slides and supports the edge
  swipe on iOS; do not replace it with a custom route that loses either. **The trap:**
  `PopScope(canPop: false)` switches the edge swipe off silently, with no callback, so the
  swipe just does nothing. Keep `canPop: true` unless there are unsaved changes
  (`canPop: !dirty`), and make the back button ask when dirty. That alone leaves the swipe
  dead while dirty: to make the swipe ask too, put a gesture listener on the leading edge
  of the screen (a narrow strip, active only while dirty) that opens the same question
  when dragged inward. A screen where an edge drag means something else (drawing) is the
  exception; its back button asks. Saving a draft so nothing needs guarding is better
  still, where the product allows it. Check on the simulator that the swipe works or asks
  on every pushed screen.
- **No ripple on iOS.** `splashFactory: NoSplash.splashFactory` and a pressed-state
  highlight or opacity change instead. Inside a scrolling list Flutter waits about 100 ms
  before it treats a touch as a press (it may be the start of a scroll), so "within
  100 ms" means the highlight starts as soon as the press is recognised and is not slowed
  further: keep its fade-in short, and do not add a delay of your own.
- **Scrolling.** Keep the platform's physics (bouncing on iOS); do not force clamping.
- **Large titles.** `CupertinoSliverNavigationBar` in a `CustomScrollView`, or a themed
  `SliverAppBar.large`, on top-level screens.
- **Adaptive controls.** `Switch.adaptive`, `Slider.adaptive`,
  `CircularProgressIndicator.adaptive`, `showAdaptiveDialog` with `AlertDialog.adaptive`.
- **Action sheets and pickers.** `showCupertinoModalPopup` with `CupertinoActionSheet`;
  `CupertinoDatePicker` or the adaptive date picker.
- **Sheets.** `showModalBottomSheet(isScrollControlled: true, useSafeArea: true,
  showDragHandle: true)`; `DraggableScrollableSheet` for half and full stops.
- **Icons.** One family and one style throughout: `CupertinoIcons` where it has the glyphs,
  otherwise a single Material style (all `_rounded`, or all `_outlined`), never the plain,
  rounded and outlined variants together. The suffix is not the whole story: in the
  outlined set a few plain-looking names are filled glyphs (`error_outlined`,
  `check_circle_outlined`, `delete_outlined`, `person_outlined`) and the outline form is
  `..._outline_outlined`. Look at the glyph, not only the name.
- **Fonts.** Leave `fontFamily` unset so iOS gets San Francisco. No `google_fonts` at run
  time; a brand face is bundled as an asset.
- **Field names at large text.** `InputDecoration.labelText` is one line and is cut with
  an ellipsis at the accessibility sizes, which breaks floor rule 4 and no overflow test
  catches it. At large text scales put the field's name above the field as ordinary
  wrapping text. Only a screenshot at the largest size shows this; reading the source
  does not.
- **Tabs.** A themed `NavigationBar` or `CupertinoTabBar`; state of each tab preserved
  (`IndexedStack` or a shell route).
- On Android the same app keeps Material behaviour: branch on
  `Theme.of(context).platform`, not on a hard-coded platform.

## Safe areas and the keyboard

- `SafeArea` around content, not around backgrounds: let colour and scroll views run to the
  edges and pad the content (`MediaQuery.paddingOf(context)`, sliver padding).
- A bottom action bar adds `MediaQuery.viewPaddingOf(context).bottom`; the list above it
  gets bottom padding equal to the bar's height.
- Forms scroll; `resizeToAvoidBottomInset` stays on;
  `scrollPadding` on fields keeps the focused one clear of the keyboard.
- `keyboardDismissBehavior: ScrollViewKeyboardDismissBehavior.onDrag` on scrolling forms.

## Text size

- Flutter scales text from the system setting through `MediaQuery.textScalerOf(context)`.
  Never set a fixed `textScaler` or clamp it below what the system asks; clamp only a
  specific widget that truly cannot grow (a tab label), and give it another way to be read.
- Build rows with `Flexible` / `Expanded` and wrapping text; avoid fixed heights on
  anything containing text; switch a `Row` to a `Column` when the scale is large.
- Honour Bold Text (`MediaQuery.boldTextOf(context)`) and Increase Contrast
  (`MediaQuery.highContrastOf(context)`, `highContrastTheme` / `highContrastDarkTheme`).
- Tabular figures: `fontFeatures: [FontFeature.tabularFigures()]`.

## Targets

- `IconButton` keeps its 48 px box; do not shrink it with `constraints` or
  `VisualDensity.compact`. Wrap a small custom control so its hit area is at least 44 x 44
  (`SizedBox` plus `HitTestBehavior.opaque`), and keep `MaterialTapTargetSize.padded`.

## Accessibility

- `Semantics(label: ..., button: true)` or `tooltip:` on every icon-only control;
  `ExcludeSemantics` on decoration; `MergeSemantics` so a row reads as one item;
  `Semantics(header: true)` on headings; state (`selected`, `checked`, `value`) exposed.
- Announce a change that is not focused: `SemanticsService.sendAnnouncement` (`announce` is deprecated).
- Reading order follows visual order; check with VoiceOver in the simulator's
  Accessibility Inspector, and say in the report whether you did.
- Images: `semanticLabel` when they carry meaning, excluded when they do not.

## Motion and haptics

- Durations and curves are tokens. `Curves.easeOutCubic` arriving,
  `Curves.easeInCubic` leaving; springs for drag-driven motion.
- Reduce Motion: `MediaQuery.disableAnimationsOf(context)`; when true, use a fade or no
  animation and stop looping ones. Routes, sheets and dialogs need no code: an
  `AnimationController` with the default `AnimationBehavior.normal` shortens itself to
  near-instant when the setting is on. Do not set `AnimationBehavior.preserve` except on a
  progress indicator. Confirm on the simulator with Reduce Motion switched on.
- Implicit animations (`AnimatedContainer`, `AnimatedSwitcher`, `TweenAnimationBuilder`)
  for state changes; `Hero` for a thing that travels between screens.
- `HapticFeedback.selectionClick()` for a changing value, `lightImpact()` /
  `mediumImpact()` for something landing; pair success or failure with a visible change.

## Forms

`TextInputType`, `TextInputAction`, `autofillHints`, `textCapitalization`,
`autocorrect: false` for codes and emails, `obscureText` for secrets, validation in
`onEditingComplete` / on focus loss, `FocusScope.of(context).nextFocus()` on Next.

## Lists and performance

`ListView.builder` / slivers for anything that can grow; `const` constructors; thumbnails
decoded at display size (`cacheWidth`); nothing slow in `build`. Scrolling a long list on
the simulator in profile mode should not drop frames.

## Tests that prove the design

Every design requirement in the spec names one of these.

```dart
// Contrast and target size, in both themes
final handle = tester.ensureSemantics();
await expectLater(tester, meetsGuideline(textContrastGuideline));
await expectLater(tester, meetsGuideline(iOSTapTargetGuideline));
await expectLater(tester, meetsGuideline(labeledTapTargetGuideline));
handle.dispose();

// Largest text size: nothing overflows
tester.platformDispatcher.textScaleFactorTestValue = 3.1;
addTearDown(tester.platformDispatcher.clearTextScaleFactorTestValue);
await tester.pumpWidget(app);
expect(tester.takeException(), isNull);   // no RenderFlex overflow
```

- **Smallest and largest device**: set `tester.view.physicalSize` and `devicePixelRatio`
  and repeat the overflow check (smallest supported iPhone, largest, iPad if shipped).
- **Dark mode**: pump every screen with the dark theme and run the guidelines again.
- **Tokens**: a test or gate that fails on literal colours, sizes and durations in screens.
- **States**: a widget test per screen for loading, empty, error and long-content states.
- **Golden files** for the screens that carry the design, in light and dark, so a change
  to the look is seen in review.
- **What these tests do not prove.** `textContrastGuideline` only sees text that is on
  screen: pump the state where the hint, the error and the disabled label are showing. The
  overflow check proves nothing overflowed, not that nothing was cut off with an ellipsis:
  truncation is checked by eye in the largest-text screenshots. The target guideline runs
  at the size you pumped: run it at the smallest device too.
- **On the simulator** (a simulator driver, or `xcrun simctl io booted screenshot <path>`):
  before and after, light and dark (`xcrun simctl ui booted appearance dark`), largest
  text size (`xcrun simctl ui booted content_size accessibility-extra-extra-extra-large`).
  Screenshots come from the simulator, never from a browser or a test render alone.
- What a simulator cannot show (reach, haptics, real brightness, scrolling performance on
  an old phone) is said plainly in the report as not checked.
