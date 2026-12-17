---
name: app-design
description: Design method and rules for every mobile app we build (Flutter, iPhone first, iPad and Android when the app ships there). Use when designing or building a new screen or flow, restyling an app, choosing colour, type, spacing, motion or navigation, designing onboarding, a paywall, forms, empty, loading or error states, reviewing or auditing an app's design, or when an app is called bare, cheap, generic, confusing or "not like a paid app".
---

# App design

A buyer decides in the first minute whether an app is worth paying for, and decides it on
feel: does it behave like the phone, is the one thing I came for obvious, does every detail
look meant. This skill is how we get there on every app. It is built from Apple's Human
Interface Guidelines and Design Awards, WCAG 2.2, Nielsen Norman Group and Baymard research,
Material 3, the makers of Flighty, Halide, Things, Overcast, Linear and Duolingo, and three
published design skills (sources in `sources.md`).

**Files in this folder. Read the ones the work needs, in full, before designing:**

| File | Read it when |
|---|---|
| `foundations.md` | always, for a new app or a restyle: layout, type, colour, dark mode, materials, icons, motion, haptics, with the numbers |
| `patterns.md` | the work touches navigation, sheets, buttons, alerts, lists, forms, onboarding, loading, empty or error states, a paywall, settings, notifications, ratings |
| `flutter.md` | before writing Flutter UI code: how each rule is met in Flutter, and the tests that prove it |
| `review.md` | before you report: the scored audit, the heuristics, the generic-UI tells, the delivery checklist |

## The eight principles (Apple's, 2026) as questions

Ask them of every screen. A "no" is a defect, not a matter of taste.

1. **Purpose.** What is the one thing a person came to this screen to do? Is it the most obvious thing on it?
2. **Agency.** Can they do it their own way, leave at any point, and undo a mistake?
3. **Responsibility.** Is anything hidden, pre-selected, or worded to get a yes they would not give if they understood?
4. **Familiarity.** Does it work the way every other iPhone app has taught them?
5. **Flexibility.** Does it hold at the largest text size, in dark mode, one-handed, offline, on the smallest and largest device?
6. **Simplicity.** Is it clear and direct? (Simplicity is hierarchy, not emptiness.)
7. **Craft.** Is every alignment, spacing, state and word deliberate?
8. **Delight.** Is there one moment that feels human? (Delight is not decoration.)

## The method

### 1. Understand before drawing

Write, in the spec, in plain sentences:

- **The person and the moment**: who, where, in what light, with how many hands, in what
  hurry, looking at it how often. (A contractor on a job site and a traveller at a gate need
  different apps even with the same data.)
- **The job of each screen** in one line, and its single primary action.
- **The real-world format** this resembles. Mature formats carry decades of knowing what
  matters: Flighty copied the airport departures board. Find yours (a receipt, a logbook, a
  ticket, a ledger, a recipe card) and borrow its order of information.
- **What the app is not.** Linear's rule: design for one specific user and do less,
  exceptionally well. List what you are leaving out.

### 2. Decide the character

Three words it is and three it is not. One sentence on what should be remembered. Then the
tokens, written down before any screen (`foundations.md` has the scales):

- one tint colour for interaction, meaning colours for state, neutrals tinted toward the tint;
- the type styles (five or six, from the platform's own scale);
- the spacing scale, the radius family, the elevation rule;
- the motion and haptic rules.

Design in greyscale first; a screen that has no hierarchy without colour has none with it.

**Check the plan against the default.** If this is what you would have made for any app in
any category (stock widgets, system blue or purple, everything in a rounded card, the same
padding everywhere), change the generic part and say what you changed and why.

### 3. Structure before style

Lay out navigation and every state before polishing any of it (`patterns.md`):

- the navigation model (tabs for 2 to 5 sections, a stack for depth, a sheet for a task);
- for each screen: loaded, loading, empty, error, offline, and the largest-text layout;
- what is on screen at once. Halide's rule: the complexity exists, a few taps away, never
  all at once.

### 4. Build with tokens

All colour, type, spacing, radius and motion values come from one theme file. No literal
colour, font size or duration in a screen. Use the platform's own components and behaviour
wherever one exists; build custom only where the product's character lives. `flutter.md`
says how.

### 5. Look at it, on the device

Design is not done until it has been seen. On the simulator, with realistic data:

1. Screenshot every changed screen, **before** and **after**, in light and dark.
2. Again at the largest accessibility text size, on the smallest and largest phone the app
   supports, and on iPad if it ships there.
3. Look as a designer: what does the eye land on first, and is that the purpose of the
   screen? Is anything misaligned by a few points? What is still stock? Squint: does the
   hierarchy survive?
4. Remove one thing. Then run `review.md`.

Iterate until you would pay the app's price for it. Sketch more than one answer for the
hard screen; Flighty's team draws about twenty before choosing.

### 6. Report

Per screen: the screenshots (light, dark, largest text), the audit score from `review.md`,
what you tried and rejected, and **what still looks weak**. Requirements in the spec are
things a test can check (see `flutter.md`), never adjectives.

## The floor: never waived

Everything else is judgement; these are not. A screen that breaks one is not finished.

1. Every tappable thing has a hit area of at least 44 x 44 pt (48 x 48 dp on Android), with space between neighbours.
2. Nothing sits under the status bar, Dynamic Island, home indicator, rounded corners or keyboard.
3. The system back gesture and back button work on every pushed screen. The gesture may be held back only while there are unsaved changes, and then the back button asks; better, save drafts so nothing needs guarding.
4. Text follows the user's text size up to the largest accessibility size with nothing cut off, overlapping or unreachable.
5. Text contrast is at least 4.5:1 (3:1 for text of 18 pt or more, bold text, and meaningful icons and control outlines), in light and in dark. Placeholder and hint text count as text. Only a disabled control is exempt, and it stays legible.
6. Colour is never the only signal: a word, icon or shape goes with it. A selected state differs from an unselected one by more than hue: a fill or outline with 3:1 between the two, a heavier weight, or a mark.
7. Every control and meaningful image has a screen-reader label; decoration is hidden from it.
8. Dark mode is designed, and both appearances are checked.
9. Reduce Motion is honoured: slides and zooms become fades.
10. Every screen has its loading, empty and error states, and none of them is blank.
11. One primary action per screen (two at most), and it is the most prominent thing on it.
12. No dark patterns: nothing pre-selected in the seller's favour, no fake urgency or scarcity, no guilt-worded decline, no hidden price, cancelling as easy as buying.
13. No invented numbers, reviews, testimonials or logos, anywhere, including sample data shown to customers.
14. No emoji as icons, and one icon family throughout.
15. Colours, text styles and durations come from the theme, never a literal outside it. Spacing in layouts comes from the spacing scale. The fixed dimensions of a drawn thing (a ring's diameter, a stroke) are named constants beside it, not numbers in a screen.

## When rules conflict

The brief and the app's own rules (its `CLAUDE.md`, its specs) win over this skill's defaults, except the floor. A review still lists each default the app has overridden, marked "by decision" with where it was decided, not as a finding.
The platform's conventions win over brand expression in structure, navigation and
interaction; brand shows in tint, type, motion, words and content. When two readings of a
rule are possible, choose the one a fluent iPhone user would not notice.
