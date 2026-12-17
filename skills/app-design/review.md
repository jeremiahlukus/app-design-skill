# Review: score it, hunt the tells, then deliver

Run this before reporting any design work, and whenever asked to audit an app. Review from
the screenshots and the running app first, the code second. Be hard on it: the reviewer and
the buyer will be.

**If the app cannot be run** (a source-only audit): say so at the top, score from source and
tests, and mark each score and each floor rule with what it rests on: *seen* (on the
simulator or a device), *tested* (a test you read or ran), *read* (source only), or *could
not tell*. A dimension resting only on *read* is provisional.

## 1. The first-minute test

Open the app cold with sample data and answer without reading the code:

1. In five seconds, what is this app for and what do I do first?
2. Would a fluent iPhone user trust it, or pause at something off (a web-shaped button, a
   back gesture that fails, an Android ripple, a custom control where a system one exists)?
3. Squint at each screen: is there exactly one thing that stands out, and is it the
   purpose of the screen?
4. Would I pay the price for this, next to the best app in its category?

## 2. Scored audit

Score each dimension 0 to 4 with one line of evidence. Report the table.

| Dimension | 0 | 2 | 4 |
|---|---|---|---|
| **Platform conformance** | a ported website | one or two things a native user notices | a fluent user trusts every screen |
| **Hierarchy and clarity** | everything equal weight | purpose clear on most screens | one obvious focus on every screen; reads in a glance |
| **Consistency and tokens** | values hard-coded everywhere | tokens exist, used unevenly | every colour, size, space and duration from tokens; components identical everywhere |
| **Accessibility** | unusable with VoiceOver or large text | labels exist; scaling or contrast breaks somewhere | labelled, ordered, scales to the largest size, contrast passes in both appearances, Reduce Motion honoured |
| **States and resilience** | only the happy path | most states exist | loading, empty, error, offline, long content, slow network all designed |
| **Adaptivity** | one screen size | small phone or iPad breaks | every supported size, orientation, dark mode and text size holds |
| **Words** | developer wording, vague errors | mostly clear | every label, button and message says exactly what it is or does |
| **Craft and character** | stock widgets | tidy but generic | distinct, deliberate, with one memorable moment |

An item that cannot apply (offline behaviour in an app with no network, iPad in an
iPhone-only app) is "not applicable"; score the dimension on the rest.

**Total out of 32.** 28 and above: ship. 22 to 27: fix the weak dimensions. Below 22: not
ready; say so. Any floor rule broken (SKILL.md) is a failure whatever the score.

Tag each finding: **P0** blocks the task, **P1** breaks a guideline or the floor, **P2** an
annoyance with a way round, **P3** polish. Give the screen, the file and line, why it
matters to the person using it, and the fix. Keep P3s few.

## 3. Nielsen's ten heuristics

One pass, one line each where there is a problem:

1. **Visibility of system status**: is it always clear what is happening and what just changed?
2. **Match with the real world**: the person's words and order, not the system's.
3. **User control and freedom**: cancel, back and undo everywhere.
4. **Consistency and standards**: the same thing looks and works the same; the platform's conventions hold.
5. **Error prevention**: constraints, defaults and confirmation only for the irreversible.
6. **Recognition rather than recall**: nothing to remember from another screen.
7. **Flexibility and efficiency**: shortcuts for the frequent user (swipe actions, defaults, recents).
8. **Aesthetic and minimalist design**: nothing on screen that is not needed now.
9. **Recognise, diagnose, recover from errors**: plain words, the cause, the way out.
10. **Help**: findable in the same place, rarely needed.

## 4. Walk it as five people

- **In a hurry, knows the app**: how many taps for the most common task? Anything in the way?
- **First time, unsure**: is the first screen self-explanatory? Is any jargon unexplained?
- **Large text and VoiceOver**: can every task be completed? Is anything unlabeled, truncated, unreachable?
- **Trying to break it**: empty input, 500 characters, 1,000 items, no network, rotate, background and return, double-tap the button.
- **Distracted, one hand, bright sun**: is the primary action reachable and legible? Can a slip be undone?

## 5. Tells of generic or generated UI

Each one found is fixed or justified in the report.

- Stock Material look on iPhone: ripples, a floating action button as the only action, Roboto, Android-style app bar.
- Everything in a rounded card; cards inside cards; the same radius, padding and shadow on everything, so nothing is primary.
- More than one accent colour, or tint used as decoration. System blue or a purple-to-blue gradient chosen by default.
- Grey text below 4.5:1; grey text on a coloured surface.
- Borders around everything; dividers and cards and shadows together.
- Centred body text; a centred hero with three identical tiles beneath.
- More than six type styles; weights under regular; several sizes where weight or colour would do.
- Spacing off the scale; unrelated things as close together as related ones.
- Several filled buttons on one screen.
- Emoji as icons; mixed icon families; outline and filled mixed on one level; icons scaled up.
- A coloured stripe down one side of every row or panel.
- Tracked all-caps labels above every heading; meta strings joined with middle dots.
- Missing empty, loading or error states; a spinner on a blank screen.
- No motion at all, or the same fade on everything; entrance animations on every row.
- Everything visible at once, with no progressive disclosure.
- Placeholder content: "John Doe", "Lorem ipsum", "Item 1", round numbers.
- Generic copy: "Welcome!", "Get Started", "Something went wrong".
- Glass or blur as decoration; gradient text.

## 6. Delivery checklist

**Platform**
- [ ] Back swipe works on every pushed screen; sheets dismiss by swipe
- [ ] Nothing under the status bar, Dynamic Island, home indicator or keyboard
- [ ] System components and transitions wherever one exists
- [ ] Launch screen matches the first screen; state restored

**Look**
- [ ] One tint; meaning colours consistent; every value from tokens
- [ ] Five or six text styles, two weights
- [ ] Spacing on the scale; one radius family; one elevation rule
- [ ] One icon family; no emoji icons
- [ ] Light and dark both designed and both screenshotted

**Use**
- [ ] One primary action per screen, reachable with a thumb
- [ ] Every target 44 pt or more, with space between
- [ ] Pressed, disabled, loading states on every custom control
- [ ] Loading, empty, error, offline states on every screen
- [ ] Forms: labels, right keyboard, validation on leaving the field, input kept on error
- [ ] Destructive actions red, confirmed only if irreversible, undo preferred

**Access**
- [ ] Largest text size: nothing clipped, overlapping or unreachable
- [ ] Contrast 4.5:1 text, 3:1 large text and meaningful graphics, both appearances
- [ ] Every control labelled for the screen reader; decoration hidden; order sensible
- [ ] Nothing by colour alone; nothing by gesture alone
- [ ] Reduce Motion honoured

**Honesty**
- [ ] No dark patterns; decline as clear as accept
- [ ] Prices complete; restore purchases present; terms and privacy linked
- [ ] No invented numbers, reviews or logos; sample data plausible and marked as sample

**Evidence**
- [ ] Before and after screenshots: light, dark, largest text, smallest and largest device
- [ ] The tests in `flutter.md` exist and pass

## 7. The report

In this order:

1. What the evidence is: seen, tested, read (and what could not be run).
2. The score table, eight dimensions with one line of evidence each, and the total.
3. The fifteen floor rules, each: holds, broken (file and line), or could not tell.
4. Findings, most serious first, tagged P0 to P3, twelve at most.
5. The generic-UI tells found.
6. Defaults the app overrides by decision, with where it was decided.
7. What was not checked, and what still looks weak.
