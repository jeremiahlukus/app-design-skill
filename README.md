# app-design-skill

A design skill for [Claude Code](https://claude.com/claude-code) and other coding agents
that build mobile apps. Flutter and iPhone first; the principles carry to iPad and Android.

An agent left alone builds an app out of stock widgets: everything in a rounded card, the
same padding everywhere, Android ripples on an iPhone, grey hint text nobody can read. It
works, and nobody would pay for it. This skill gives the agent what a designer brings: a
method, the platform's real numbers, the patterns that research says work, and a hard
review at the end.

It is plain Markdown. No scripts, no engine, nothing to run or trust.

## What is in it

| File | What it holds |
|---|---|
| [`SKILL.md`](skills/app-design/SKILL.md) | Apple's eight design principles as questions to ask of every screen; a six-step method; **the floor**, fifteen rules that are never waived |
| [`foundations.md`](skills/app-design/foundations.md) | layout, type (the iOS text styles with sizes), colour, dark mode, materials, icons, motion, haptics |
| [`patterns.md`](skills/app-design/patterns.md) | navigation, buttons, alerts, lists, forms, onboarding, loading, empty and error states, paywalls, settings, words |
| [`flutter.md`](skills/app-design/flutter.md) | how each rule is met in Flutter, the traps (the back swipe that silently dies), and the tests that prove a design requirement |
| [`review.md`](skills/app-design/review.md) | a scored audit out of 32, Nielsen's ten heuristics, five walk-throughs, the tells of generic or generated UI, a delivery checklist, the report's shape |
| [`sources.md`](skills/app-design/sources.md) | where every rule comes from |

## The floor

A screen that breaks one of these is not finished, whatever else is true of it:

1. Every tappable thing has a 44 x 44 pt hit area (48 x 48 dp on Android).
2. Nothing sits under the status bar, Dynamic Island, home indicator or keyboard.
3. The system back gesture and back button work on every pushed screen.
4. Text scales to the largest accessibility size with nothing cut off.
5. Text contrast is at least 4.5:1, in light and in dark, placeholders included.
6. Colour is never the only signal.
7. Every control has a screen-reader label.
8. Dark mode is designed, not inverted.
9. Reduce Motion is honoured.
10. Every screen has loading, empty and error states, and none is blank.
11. One primary action per screen.
12. No dark patterns.
13. No invented numbers, reviews or logos.
14. No emoji as icons; one icon family.
15. Colour, type and spacing come from tokens.

The full wording, with the exceptions, is in `SKILL.md`.

## Install

As a plugin:

```sh
/plugin marketplace add jeremiahlukus/app-design-skill
/plugin install app-design@app-design-skill
```

Or copy the folder:

```sh
git clone https://github.com/jeremiahlukus/app-design-skill.git
cp -R app-design-skill/skills/app-design ~/.claude/skills/app-design
```

Then ask for design work ("restyle the settings screen", "audit this app's design") and
the skill loads; or name it: `/app-design`.

## How it was made

Researched in December 2026 from Apple's Human Interface Guidelines and Design Awards,
WCAG 2.2, Nielsen Norman Group, Baymard, Material 3, and the accounts of the people who
made Flighty, Halide, Things, Overcast, Linear and Duolingo. Ideas were taken, with credit,
from four published design skills: Impeccable, UI UX Pro Max, Anthropic's frontend-design
and Hallmark. Then an agent audited a real Flutter app with it and reported
fifteen places where the skill was unclear, contradicted itself or was wrong for Flutter;
those are fixed. API names in `flutter.md` were checked against Flutter 3.50.

Numbers are Apple's own where Apple gives one, and the skill says so where it does not
(Apple publishes no animation durations, for example).

## Limits

- It is written for Flutter. The foundations, patterns and review apply to any mobile
  app; `flutter.md` does not.
- It has been run on one app so far. If it is wrong or unclear on yours, open an issue
  with the screen and what it told you.
- A simulator cannot show reach, haptics, sunlight or performance on an old phone. The
  skill tells the agent to say so, not to guess.

## See also

[web-design-skill](https://github.com/jeremiahlukus/web-design-skill): the same idea for
websites.

## License

MIT. See [`sources.md`](skills/app-design/sources.md) for the work this draws on.
