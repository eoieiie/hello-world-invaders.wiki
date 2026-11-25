# Screen Rules

Every menu screen in this game is written by a different person. Without one
written rule they drift apart, and we have the history to prove it: the footer
separator alone was fixed and lost **three times** in the first half.

This page is the rule. If a screen disagrees with this page, the screen is
wrong — or this page is out of date and should be changed here first.

Owner: 재원 (screen rules). Raise a change in `#team9-main-menu` before you
depart from anything below.

---

## Why this page exists

| When | What happened |
|---|---|
| Sep | Four menu screens written by four people in the same week already differed in the back key, the back hint and the colours. Raised as issue #29 in the first-half repo |
| Oct 12 | #72 fixed the Customize footer to use commas |
| Oct | The fix was lost in an upstream sync |
| Oct | Upstream `oh-gnues#163` sent the old format back again |
| Oct 24 | Upstream `oh-gnues#183` (shop effects) reverted it a third time |
| Nov 2 | #84 fixed Customize and Tutorial together |

In the second half there is no upstream. Nothing outside this repository can
revert these rules any more, so the only way they drift now is if we let them.

---

## The rules

### 1. Titles go through `drawScreenTitle`

```java
drawManager.drawScreenTitle(this, MenuItem.HIGH_SCORES.getTitle());
```

- Always `DrawManager.drawScreenTitle`. It places the title at `height / 8` and
  colours it green, so every screen's title sits at the same height.
- If the screen has a `MenuItem`, pass `MenuItem.X.getTitle()`. Do not retype
  the string — the menu and the screen must never disagree.
- If it has no `MenuItem` (Tutorial, Cash out), pass a literal in **sentence
  case**: `"Tutorial"`, not `"TUTORIAL"`.
- Gameplay screens have no title.
- The main menu is the exception: its title is drawn by `drawTitle`, not
  `drawScreenTitle`. See rule 5.

**If your screen extends `MenuScreen`, this rule is kept for you.** Since
PR #9, `MenuScreen` calls `drawScreenTitle` with whatever your `getTitle()`
returns, so all you write is the string. A new screen reached from the main
menu should extend `MenuScreen` instead of `Screen`.

### 2. One footer, through `drawKeyHints`

```java
drawManager.drawKeyHints(this, "arrows adjust, esc back");
```

- Always `DrawManager.drawKeyHints`. It centres the hint two line-heights from
  the bottom, draws it grey, and shrinks the font if it would not fit. Drawing
  a key hint any other way puts it at a different height in a different colour.
- **One footer per screen.** If you need to say more, shorten it.

**If your screen extends `MenuScreen`, this rule is kept for you.**
`MenuScreen` draws exactly one footer through `drawKeyHints`, and it defaults
to `esc back`. Override `getKeyHints()` only when the screen has more keys
than ESC; the wording still has to follow rule 3. New menu screens should
extend `MenuScreen`.

> **For now:** `MenuScreen.update()` is `final` and only handles ESC, so a
> screen with its own input (Settings, Shop, Customize, Achievements) cannot
> move onto it yet. That needs an input hook first — the follow-up named in
> PR #9. Until then those screens keep calling the helpers directly.

### 3. Footer wording

- **Lower case throughout**, key names included: `esc`, `space`, `s`, `p`.
- **Comma and a space** between items. Never `|`, never a colon after the key.
- Write **`<key> <what it does>`**, not `<key> to <what it does>`:
  `space select`, not `space to select`.
- Slashes join alternatives with no spaces around them: `up/down row`,
  `w+s/arrows move`.
- `esc back` is the default last item, including on Tutorial, where ESC
  returns to the main menu (decided 10 November, see [[Decision Log]]). Use
  something else only when ESC does not go back — Cash out ends the run, so it
  says `esc cash out and end run`.
- **A transient status may take the footer's place while input is locked**, in
  lower case and without a key: `preparing results`. `drawKeyHints` is always
  grey, so colour can no longer say "not ready yet" the way a hand-drawn hint
  used to, and the words have to carry it. Only while the screen genuinely
  rejects input, and only one line — the key hints come back the moment input
  opens. (Added 21 November, from PR #32.)

The game font has only upper-case glyphs, so the case rule is about the source,
not about what the player sees. Two screens can look identical and still
disagree in the code — which is part of why the separator was lost three times
without anyone noticing.

Examples that follow the rule:

```
esc back
arrows adjust, esc back
left right page, up down move, esc back
up/down row, left/right change, esc back
w+s/arrows move, space select, esc exit
```

### 4. Keys

- **ESC goes back, everywhere. Space selects.** From #29, and still the rule.
- A screen may add keys, but it may not change what ESC and Space do.

### 5. Colours

The colours below are decided for you by the shared helpers. Do not set them by
hand:

| What | Colour | Set by |
|---|---|---|
| Screen title | green | `drawScreenTitle` |
| Main menu title | amber | `drawTitle` |
| Selected row | green, larger font, between `> <` | `drawMenuRow` |
| Normal row | white | `drawMenuRow` |
| Disabled row | dark grey | `drawMenuRow` |
| Footer hint | grey | `drawKeyHints` |

**Green means selected, on, or available.** Besides the title and the selected
row, a screen may use green for a state that is *on*, *active* or *unlocked* —
as Customize and Shop already do. Green must never mark something that is
off, locked or unavailable. (Decided 10 November, see [[Decision Log]].)

**The main menu title is the one title that is not green.** It is drawn by
`drawTitle`, which only `TitleScreen` calls, so it is the only title this
affects. The reason is the rule above: green already means *selected, on or
available* on these screens, and a green title competes with `> PLAY <` right
below it. Do not change it back to green to "match the other screens" — the
other screens have no selected row next to their title. (Decided 11 November,
see [[Decision Log]].)

### 6. Rows go through `drawMenuRow`

```java
drawManager.drawMenuRow(this, "Settings", y, selected);
drawManager.drawMenuRow(this, "Shop", y, selected, enabled);
```

A screen that draws its own selected-row styling will drift the moment the
shared style changes. That is what issue #57 was, and it took #77 and #79 to
close.

### 7. Motion

Animation is new here, so these are rules for what we write from now on, not a
verdict on what already exists. Existing effects keep their timings.

#### Durations

Four steps. Every one is a value already in the game — pick the nearest rather
than inventing one.

| Step | Duration | Use it for | Already used by |
|---|---|---|---|
| Instant | 100 ms | A hit registering, a blink | `HitFlash`, `RespawnBlink` |
| Quick | 200 ms | A row highlighting, a key responding | Menu selection on four screens |
| Normal | 300 ms | Screen fades, counters, panels | `RunSummaryCounters` |
| Slow | 600 ms | Emphasis that should land | `DamageDimEffect` |

Anything above 1 second is a cutscene, not a transition. It needs a skip key,
and that key goes in the footer under rule 3.

**A screen's own animation does not get the clock to itself.** Since PR #36
`Frame.setScreen` starts a 300 ms fade from black before `run()` returns, so
anything a screen starts at the top of `run()` plays underneath it. Measured on
the run summary: during the first row's whole 300 ms count-up the screen is
50% black on average — 85% black at 100 ms, when the counter is already a third
done — and the row reaches its final value at the millisecond the fade clears.
Start a screen's own motion `ScreenTransition.DURATION_MILLIS` after `run()`
begins, taken from the constant and not a literal 300. Then add that offset to
your total before checking it against the one-second line above: the run
summary's four 300 ms rows are 1.2 s already and 1.5 s with the offset, so it
needs the skip key that clause asks for. (Added 21 November. Outcome, 25
November: #45 took the offset, #32 merged without it, so the run summary's
counters still start with the fade. Both sequences are listed as exceptions
below.)

**Named exceptions.** Two sequences on `main` run over the one-second line
with no skip key. They are written down here rather than left for the next
reviewer to rediscover.

| Sequence | Length | Why it stands |
|---|---|---|
| Level entry | 1200 ms | `GameScreen.STAGE_INTRO_MS`: a 600 ms warp on the Slow step and 600 ms of stage label, with input held for the whole of it. PR #45 cut this down from a 6000 ms countdown, so it is already five times shorter than what the clause was written against, and asking for a skip key as well on the day before the freeze would have cost more than it was worth. |
| Run summary counters | 1200 ms | Four rows at the Normal step, from PR #32. PR #38 adds `space skip to results`, but that skips the game over animation on `GameScreen`; it does not reach these counters on `ScoreScreen`. |

Neither is a licence to add a third. A new sequence over a second still needs
the skip key the clause above asks for, and anything that wants to join this
table needs a reason in it. (Added 25 November.)

#### Easing

Almost everything is linear today — `(now - start) / duration` used raw. The
one exception is `WarpIn`, which has a private cubic ease-out,
`1 - (1 - t)^3`. New motion uses one of three curves, from a single shared
`Easing` class so nobody writes their own.

| Curve | Use it for |
|---|---|
| `linear` | Continuous, unending motion: the starfield, meteors |
| `linear` | Digit counters that are read rather than watched: the run summary rows |
| `easeOut` | Anything arriving: a fade in, a row becoming selected |
| `easeInOut` | Anything travelling between two resting states: a screen fade |

Nothing starts and stops abruptly except deliberate impact — a hit, a shake.

A counter is the second exception. Easing a number makes its last increments
crawl, so it looks stuck just short of its target — worse than a clean stop,
because the player is reading digits, not watching motion. Count digits
linearly and let them land. (Added 21 November from PR #32, the same kind of
carve-out as the impact clause above.)

`easeOut` is the same cubic `WarpIn` already uses, so `WarpIn` can move onto
the shared class later without looking any different.

(Corrected 20 November. This section first said there was no easing in the
codebase at all — @Aninnom pointed out `WarpIn.ease`.)

#### Colours

Rule 5 decides the colours. Motion does not invent new ones.

- **Transitions** change alpha, never hue. Fading green out is green at a
  lower alpha, not green turning grey.
- **Impact is the exception.** A hit flash recolours the sprite flat for one
  Instant step, because fading it instead reads as destruction — the opposite
  of what a survivable hit should say. One flat colour, under 200 ms.
  `HitFlash` uses `Color.WHITE`. (Added 19 November after PR #33; the original
  wording was written for screen fades and did not fit impact effects.)
- Fades to and from black use `Color.BLACK`, already `DamageDimEffect`'s
  default.
- Alpha goes through `AlphaComposite.SRC_OVER`, the way `DrawManager` and
  `MeteorManager` already do it. Restore the composite afterwards, or
  everything drawn later inherits it.

---

## Where the rules live in code

| Rule | Code |
|---|---|
| Title placement and colour | `DrawManager.drawScreenTitle` |
| Main menu title | `DrawManager.drawTitle` |
| Footer placement, colour, auto-shrink | `DrawManager.drawKeyHints` |
| Row colours, selected markers, disabled state | `DrawManager.drawMenuRow` |
| Screen titles | `MenuItem.getTitle()` |
| Title, one footer and ESC back for menu screens | `MenuScreen` (since PR #9) |
| Motion durations and curves | `Easing` (since PR #36) |
| Screen fade on every screen change | `ScreenTransition`, `Frame.setScreen` (since PR #36) |

How the screens fit together is in [[Setup]].

---

## Current state

Checked against `main` (`b5925b9`) on 21 November.

| Screen | Title | Footer | Follows the rules |
|---|---|---|---|
| Title | `"Invaders"`, amber, via `drawTitle` | `w+s/arrows move, space select, esc exit` / `arrows choose, space ok, esc cancel` | Yes — fixed by PR #34 |
| High scores | `MenuItem.HIGH_SCORES` | `esc back` (`MenuScreen` default) | Yes — extends `MenuScreen` since PR #9 |
| Settings | `MenuItem.SETTINGS` | `drag volume, arrows adjust, esc back` | Yes |
| Achievements | `MenuItem.ACHIEVEMENTS` | `a/d page, w/s row, f all/locked, esc back` | Yes — reworded by PR #23 |
| Customize | `MenuItem.SHIP_SELECT` | `up/down row, left/right browse, space on/off, esc back` / `up/down row, left/right change, esc back` | Yes — one footer, two variants by row |
| Tutorial | `"Tutorial"` | `s skip to stage 1, esc back` | Yes — fixed by PR #16 |
| Cash out | `"Level N ..."` | `space risk it, esc cash out and end run` | Yes — fixed by PR #25 |
| Shop | `MenuItem.SHOP` | `arrows/click select, c coins, v diamonds, esc back` | Yes |
| Game | — | `p pause` / `w+s/arrows move, space select, p resume` | Yes — fixed by PR #24 |
| Run summary | `"Game Over"`, green, hand-drawn with `drawCenteredBigString` | `Press Space to play again, Escape to exit`, hand-drawn with `drawCenteredRegularString` | **No** — rules 1, 2 and 3 |

Nine of the ten follow the rules. The title screen's exit confirm hint, the
last of the five violations listed on 11 November, was closed by PR #34.

### What is wrong right now

1. **`DrawManager.drawGameOver`, called from `ScoreScreen.java:174`** — the run
   summary draws its own title and footer instead of going through the shared
   helpers. `drawCenteredBigString` puts the title wherever the screen asks
   rather than at `height / 8` (rule 1), and `"Game Over"` is title case where
   rule 1 asks for sentence case. The footer goes through
   `drawCenteredRegularString` at `height / 2` plus ten line-heights instead of
   `drawKeyHints` (rule 2), and it is coloured green or grey by hand rather
   than grey (rule 5). The wording
   `Press Space to play again, Escape to exit` breaks rule 3 three ways: it is
   capitalised, `Space to play again` is `<key> to <what it does>`, and
   `Escape` should be `esc`.

   PR #32 replaces all of it with `drawRunSummaryHeader`, which calls
   `drawScreenTitle` and `drawKeyHints`. Open as of 21 November.

2. **This screen was not in the table until today.** It passed the 5 November
   audit, the 11 November audit and the 19 November refresh because nobody had
   listed it, not because anybody checked it. The three audits each compared
   the table against the code and the table was the wrong population. A screen
   that draws a title or a footer belongs in this table even when it is not a
   menu screen — that is the only thing that would have caught it.

`GameScreen.java` is a shared file, so a pull request touching it needs 혁준 as
a reviewer.

---

## Open decisions

None right now. The earlier ones were closed on 10 and 11 November and are
written into the rules above; the reasoning is in [[Decision Log]].

| Was open | Decided | Now in |
|---|---|---|
| How far does "green" reach? | Widened: green means selected, on, or available | Rule 5 |
| `esc back` or `esc menu` on Tutorial? | `esc back` | Rule 3, Current state |
| What colour is the main menu title? | Amber, the one title that is not green | Rule 5 |

---

## How a screen gets checked

1. Anything visible on screen needs a screenshot in the pull request. That is
   in the Working Agreement checklist already.
2. The screen-rules owner reads screen pull requests against this page. If a
   change breaks a rule, it gets a review comment; if it is already merged, it
   gets a Jira bug.
3. Since PR #7 (9 November), `CODEOWNERS` routes `src/screen/` to the
   screen-rules owner and the shared files to the tech lead, so screen pull
   requests arrive without anyone having to remember. Before that they did not:
   PR #4 and PR #9 both merged without the check.

If you are about to depart from this page, say so in `#team9-main-menu` first.
Changing the rule is fine. Changing it silently in one screen is what cost us
four pull requests and two issues in the first half.