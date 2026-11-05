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

### 2. One footer, through `drawKeyHints`

```java
drawManager.drawKeyHints(this, "arrows adjust, esc back");
```

- Always `DrawManager.drawKeyHints`. It centres the hint two line-heights from
  the bottom, draws it grey, and shrinks the font if it would not fit. Drawing
  a key hint any other way puts it at a different height in a different colour.
- **One footer per screen.** If you need to say more, shorten it.

### 3. Footer wording

- **Lower case throughout**, key names included: `esc`, `space`, `s`, `p`.
- **Comma and a space** between items. Never `|`, never a colon after the key.
- Write **`<key> <what it does>`**, not `<key> to <what it does>`:
  `space select`, not `space to select`.
- Slashes join alternatives with no spaces around them: `up/down row`,
  `w+s/arrows move`.
- `esc back` is the default last item. Use something else only when ESC does
  not go back — Cash out ends the run, so it says `esc cash out and end run`.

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

Three colours are decided for you by the shared helpers. Do not set them by
hand:

| What | Colour | Set by |
|---|---|---|
| Screen title | green | `drawScreenTitle` |
| Selected row | green, larger font, between `> <` | `drawMenuRow` |
| Normal row | white | `drawMenuRow` |
| Disabled row | dark grey | `drawMenuRow` |
| Footer hint | grey | `drawKeyHints` |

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
| Footer placement, colour, auto-shrink | `DrawManager.drawKeyHints` |
| Row colours, selected markers, disabled state | `DrawManager.drawMenuRow` |
| Screen titles | `MenuItem.getTitle()` |

How the screens fit together is in [[Setup]].

---

## Current state

Checked against `main` on 5 November.

| Screen | Title | Footer | Follows the rules |
|---|---|---|---|
| Title | — | `w+s/arrows move, space select, esc exit` / `arrows to choose, space ok, esc cancel` | Yes |
| High scores | `MenuItem.HIGH_SCORES` | `esc back` | Yes |
| Settings | `MenuItem.SETTINGS` | `drag volume, arrows adjust, esc back` | Yes |
| Achievements | `MenuItem.ACHIEVEMENTS` | `left right page, up down move, esc back` | Yes |
| Customize | `MenuItem.SHIP_SELECT` | `up/down row, left/right change, esc back` | Yes |
| Tutorial | `"Tutorial"` | `s skip to stage 1, esc menu` | See decision 2 |
| Cash out | `"Level N ..."` | `esc cash out and end run` | Second hint breaks rule 2 |
| Shop | `MenuItem.SHOP` | `arrows/click select \| C coins \| V diamonds \| esc back` | **No** |
| Game | — | `P to pause` / `w+s / arrows to move, space to select, P to resume` | **No** |

### What is wrong right now

1. **`ShopScreen.java:500`** — arrows/click select | C coins | V diamonds |
   esc back`. Pipe separators and upper-case `C` and `V. Breaks rule 3.
   This is the same separator that was fixed and lost three times.
2. **`GameScreen.java:987`** — `P to pause`. Upper-case `P`, and <key> to
   <action> phrasing. Breaks rule 3.
3. **`GameScreen.java:971`** — w+s / arrows to move, space to select, P to
   resume`. Upper-case `P`, `to move` / `to select phrasing, and spaces around
   the slash. The title screen says `w+s/arrows move, space select` for the
   same keys. Breaks rule 3.
4. **`CashOutScreen.java:139`** — a second hint, `space risk it on level N`,
   drawn with `drawCenteredRegularString` at `height - 45` instead of
   `drawKeyHints`. Different height, different colour, and it will not shrink
   to fit. Breaks rule 2.

`GameScreen.java` is a shared file, so a pull request touching it needs 혁준 as
a reviewer.

---

## Open decisions

These are not settled. Do not treat either answer as the rule until it is
decided and written above.

**1. How far does "green" reach?**
#29 says green is for the title and the selected item only. Customize and Shop
also use green for *on*, *active* and *unlocked* states — about a dozen places.
That looks deliberate rather than drifted. Either we widen the rule to "green
means selected, on, or available" or we treat those as violations. Widening
looks right, but it should be said out loud.

**2. `esc back` or `esc menu` on Tutorial?**
Five screens say `esc back`. Tutorial says `esc menu` — the wording #84 used
when it closed #81. Both are accurate: ESC returns to the main menu. `esc back`
is more consistent and matches #29's "ESC goes back, everywhere". Changing it
is a one-line fix.

---

## How a screen gets checked

1. Anything visible on screen needs a screenshot in the pull request. That is
   in the Working Agreement checklist already.
2. The screen-rules owner reads screen pull requests against this page. If a
   change breaks a rule, it gets a review comment; if it is already merged, it
   gets a Jira bug.
3. **Gap:** `CODEOWNERS` currently covers only `/.github/` and `/tests/`, so
   screen pull requests are not routed to the screen-rules owner
   automatically. PR #4 merged without that check. Adding the screen files to
   `CODEOWNERS` would close this.

If you are about to depart from this page, say so in `#team9-main-menu` first.
Changing the rule is fine. Changing it silently in one screen is what cost us
four pull requests and two issues in the first half.
