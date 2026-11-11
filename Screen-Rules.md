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

How the screens fit together is in [[Setup]].

---

## Current state

Checked against `main` on 11 November.

| Screen | Title | Footer | Follows the rules |
|---|---|---|---|
| Title | `"Invaders"`, amber, via `drawTitle` | `w+s/arrows move, space select, esc exit` / `arrows to choose, space ok, esc cancel` | Yes |
| High scores | `MenuItem.HIGH_SCORES` | `esc back` (`MenuScreen` default) | Yes — extends `MenuScreen` since PR #9 |
| Settings | `MenuItem.SETTINGS` | `drag volume, arrows adjust, esc back` | Yes |
| Achievements | `MenuItem.ACHIEVEMENTS` | `left right page, up down move, esc back` | Yes |
| Customize | `MenuItem.SHIP_SELECT` | `up/down row, left/right change, esc back` | Yes |
| Tutorial | `"Tutorial"` | `s skip to stage 1, esc menu` | **No** — fix open in PR #16 |
| Cash out | `"Level N ..."` | `esc cash out and end run` | Second hint breaks rule 2 |
| Shop | `MenuItem.SHOP` | `arrows/click select \| C coins \| V diamonds \| esc back` | **No** |
| Game | — | `P to pause` / `w+s / arrows to move, space to select, P to resume` | **No** |

### What is wrong right now

1. **`ShopScreen.java:500`** — `arrows/click select | C coins | V diamonds | esc back`.
   Pipe separators and upper-case `C` and `V`. Breaks rule 3. This is the same
   separator that was fixed and lost three times.
2. **`GameScreen.java:987`** — `P to pause`. Upper-case `P`, and
   `<key> to <action>` phrasing. Breaks rule 3.
3. **`GameScreen.java:971`** — `w+s / arrows to move, space to select, P to resume`.
   Upper-case `P`, `to move` / `to select` phrasing, and spaces around the
   slash. The title screen says `w+s/arrows move, space select` for the same
   keys. Breaks rule 3.
4. **`CashOutScreen.java:139`** — a second hint, `space risk it on level N`,
   drawn with `drawCenteredRegularString` at `height - 45` instead of
   `drawKeyHints`. Different height, different colour, and it will not shrink
   to fit. Breaks rule 2.
5. **`TutorialScreen.java:178`** — `s skip to stage 1, esc menu`. Should end in
   `esc back`. Breaks rule 3. Fix open in PR #16.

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