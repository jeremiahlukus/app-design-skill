# Patterns: navigation, components, flows, words

Apple's Human Interface Guidelines unless marked (NN = Nielsen Norman Group, B = Baymard,
W = WCAG 2.2, AR = App Review Guidelines).

## Navigation

- **Tab bar** for 2 to 5 top-level sections. Sections, never actions. Always visible except
  under a modal. Never hide or disable a tab; an empty one explains itself. One-word labels,
  filled symbols for the selected tab. Badges only for something that needs attention. No
  "More" tab: if there are six sections, the structure is wrong.
- **Stack** for depth. Large title on top-level screens, collapsing on scroll; inline titles
  deeper. Titles under about 15 characters, and not the app's name. The back control is the
  standard symbol; the edge swipe always works (floor 3). Titles sit in the same place on
  every screen (Duolingo's rule).
- **Sheet** for a self-contained task that returns to where it started. Half-height and
  full-height stops, with a grabber when it resizes. Cancel leading, Done trailing; never
  Cancel, Done and Back at once. Swipe down dismisses; if there are unsaved changes, ask
  first. One sheet at a time. A long or multi-step flow is full-screen instead.
- **Modality** only when it earns the interruption. Always an obvious way out and a title
  naming the task.
- **Toolbars.** At most three groups. One prominent action, trailing. Overflow into a
  "more" menu.
- **Search** goes at the bottom when there is room (reach), otherwise in the top bar or
  inline above the list. The placeholder says what is searched. Recent searches can be
  cleared.
- **Segmented control** for two to five views of the same content.
- Hidden functions get a visible hint (Overcast's rule): reorder handles are always shown,
  swipe panels have page dots, anything reachable only by a gesture is also reachable by a
  tap (W 2.5.1, 2.5.7).

## Buttons and actions

- One prominent (filled) button per view, two at most. Secondary is tinted or outlined,
  tertiary is plain text. Distinguish by style, not size. All of them 44 pt high or more.
- Labels start with a verb and say what happens: "Save Signature", not "Submit" or "OK".
  The same action keeps one name through the whole flow, including its confirmation.
- Destructive actions are red, are never the prominent default, and are confirmed only when
  they cannot be undone. Prefer undo to a confirmation (NN heuristic 3). An undo message
  goes away by itself after a few seconds; check that it does (in current Flutter a
  `SnackBar` with an action stays until dismissed unless it is given a duration and told
  to close).
- A slow action shows progress in the button and disables it; it never looks idle. Act on
  touch-up, so a finger can slide off to cancel (W 2.5.2).
- Every custom button has pressed, disabled and loading states, in both appearances, that
  do not shift the layout.
- The bottom action bar never covers the last item of a list: pad the list by its height.

## Alerts, action sheets, menus

- **Alert**: rare. For something the person must know or decide now. Never for information
  only, never at launch, never for a common undoable action. Title states the situation in
  plain words (never "Error"), two lines at most. Up to three buttons, titled with one- or
  two-word verbs; "OK" only when purely informational. Cancel is always offered, leading.
- **Action sheet**: choices that follow something the person just did. Destructive at the
  top in red, Cancel at the bottom. It does not scroll.
- **Menus and context menus**: frequent items first; icons on all items of a group or none;
  one level of submenu; destructive last. Everything in a context menu is also reachable
  another way.
- Small confirmations ("Saved") are a brief inline change or a haptic, not an alert.

## Lists

- A row is one tap target. Leading: what it is. Trailing: its state or a disclosure arrow
  if it drills in. Secondary line in secondary colour.
- Group with inset sections and short headers for settings-shaped content.
- Swipe actions for the one or two things done often (trailing: destructive last); each is
  also available elsewhere.
- Long lists are built lazily, keep their scroll position, and have section headers or
  search past about twenty items.
- Reordering shows handles. Selection shows checkmarks.

## Forms (NN, Baymard, Luke Wroblewski)

- One column. A visible label above every field; the placeholder is an example, never the
  label. Fields sized to the expected input.
- Ask for less: remove every optional field you can; mark the one or two that remain
  "optional". Never ask twice for something already given (W 3.3.7). Good defaults.
- Prefer choosing to typing: a switch, a segmented control, a stepper, a date picker.
  Dropdowns are the last resort.
- The right keyboard for the field (email, number, phone, URL), the right Return key
  (Next, Done, Search), autofill hints, and paste and password managers always allowed
  (W 3.3.8). Secure fields for secrets; never prefill a password.
- The field being edited stays above the keyboard; Next moves through fields; tapping
  outside or scrolling dismisses.
- **Validate when the person leaves the field** (or at the expected length), never while
  typing. Remove the error on the keystroke that fixes it. The message sits by the field,
  says what is wrong and how to fix it, and keeps what was typed.
- The submit button stays enabled and explains what is missing when tapped, or is disabled
  with the reason visible. Never a dead button with no explanation, and never a busy
  button that still shows its idle label. The reason sits beside the button with its
  space reserved, so the layout does not jump when it appears; at the largest text sizes,
  where a bottom bar has no room, it moves into the page just above the bar.

## First run and onboarding

- **Fast, optional, skippable, and findable again.** Get to the app's value first; ask for
  an account, a permission or a purchase only at the moment it is needed, with the reason
  (NN: no login wall). No licence text, no tour of features nobody has needed yet.
- The launch screen looks like the first screen, empty: no logo, no text, no splash.
  Restore where the person left off.
- Teach in place: an empty state with one sentence and one button teaches more than three
  intro pages.
- **Permissions**: ask in context, right after the tap that needs it. A screen before the
  system prompt, if any, has one button ("Continue") and no "not now". Notifications are
  never asked at launch unless they are the product.

## Loading (NN)

- Under 1 second: show nothing. 1 to 10 seconds: a skeleton shaped like the real content
  for a whole screen, a small spinner for one module. Over 10 seconds: a progress bar with
  an estimate and a way to cancel.
- Show what is already known at once (cached data, the frame, the title) and fill in.
  Never a blank screen, never "Loading…" text alone, never an empty state while still
  loading.
- Where failure is rare and reversible, show the result at once and reconcile after.
- A loading state is never words alone: a moving indicator or a skeleton goes with them.
- Design for no network (not applicable to an app that never uses one): show the last known state, labelled quietly as such (Flighty
  assumes the traveller is offline after boarding).

## Empty states (NN)

Never blank. Say what belongs here, why it is empty in one sentence, and give the button
that fills it. A first-use empty state invites; a "no results" empty state says what was
searched and how to widen it; a "cleared everything" empty state can celebrate.

## Errors (NN)

- Next to the cause, in words, with an icon, not colour alone.
- Plain language, no codes: what happened, and what to do now.
- Never blame the person, never joke about it, never lose their input.
- Offer the recovery as a button (Try Again, Open Settings). "Come back later" is not a
  recovery.
- Full-screen or modal only when nothing else can be done.

## Paywall and purchases (Apple, AR 3.1, FTC, deceptive.design)

- Let people use the app before asking for money.
- Show the full price of every product, in the store's own formatting. For a subscription
  the billed amount is the most prominent price on the screen, with its period, what is
  included, and how it renews. For a trial: its length, the date and amount of the first
  charge, and a reminder if promised, stated in the body and not only on the button. A
  trial timeline (today, reminder day, charge day) increases trials and reduces complaints.
- **Restore Purchases** is on the paywall and in settings (required).
- **A one-time purchase** says so in words ("Pay once. No subscription."), shows the
  store's price, what it unlocks and what stays free.
- **Terms and privacy.** A subscription links both on the paywall. Every app, whatever it
  sells, has its privacy policy and a support contact reachable inside the app (settings
  or about; AR 5.1.1). An app that must not open links shows the address as text.
- The decline is as visible and as neutrally worded as the purchase: a clear close button
  from the first moment, "Not Now", never "No, I don't want to save money".
- Nothing pre-selected toward the more expensive option without saying so; no countdown
  that is not real; no "only 3 left"; no invented reviews or user counts (floors 12, 13).
- Never restyle or imitate the system's purchase confirmation.
- Offer the purchase in settings too, and hide the store entirely when purchases are
  restricted on the device.
- No prices in App Store screenshots (AR 2.3.7).

## Settings

Few, with good defaults. A choice that belongs to a task lives with the task, not in
settings. Do not duplicate what the system's Settings already controls (appearance, text
size, notifications on/off). A switch only inside a list row. Include: restore purchases,
help or contact, privacy policy, version, and account deletion if there are accounts
(AR 5.1.1).

## Ratings and feedback

Only the system's rating prompt (the system shows it at most three times a year). Ask after
a clear success, never at first launch, never mid-task, never as a gate.

## Words

- Name things as the person would, not as the code does. Describe; do not sell.
- Sentence case for labels, titles and messages; Title Case for buttons on iOS. No
  exclamation marks for routine events. No "please", "sorry", "oops", "successfully".
- Numbers and dates in the device's locale; relative dates ("Tomorrow") near the present,
  absolute further out. Singular and plural both correct ("1 item", "2 items").
- Every element does one job. About eighty words on a screen is a lot.
- Real content in every design and screenshot: plausible names, long names, no "Lorem
  ipsum", no "John Doe".
- Text grows 30 to 40 percent in translation; nothing depends on a word fitting exactly.

## Response and feedback

Every action is acknowledged (NN heuristic 1): pressed state within 100 ms, a result or a
progress sign within a second. The interface always shows where the person is, what is
selected, what is in progress and what just changed. Selected and unselected are
unmistakable without reading (Halide redesigned a toggle after field tests showed people
misread it).
