# Design and development guidelines

The rules dwkns has asked for across every project, gathered in one place on
30 November 2026. They began as Lift's design guidelines and were widened with
what the Frame, YouPods, ScreenViewer, Mill House and Sketch and Bloom
sessions had each been told. Quotes are dwkns's own words.

How to use this file:

- A new app or site starts from these rules. A project's own guide (listed at
  the end) wins where it says something different, and holds the detail: the
  token names, the exact sizes, the tests.
- When dwkns gives a rule that should hold everywhere, add it here in
  `~/.sys/docs/design-guidelines.md` and run `sys push`.
- This repo is public. No secrets, private addresses or personal details.

---

## 1. Principles

- **Considered and consistent.** No piecemeal, one-off styling. "Think harder
  about design." "Consistency everywhere please."
- **Restraint.** "Pentagram good": neutral inks and one accent per view.
  "Small subtle. Slick."
- **Simple.** "Simple clean and easy." One way to do a thing; one control per
  job.
- **One meaning per look.** The same symbol, colour and shape mean the same
  thing on every screen. Downloaded is always the same green tick; delete is
  always the same red bin.
- **Reuse what works.** When a pattern is right, copy it everywhere rather
  than invent a second one. "It's slick and beautifully designed. Copy that
  pattern."
- **Design from tokens.** Colours, type sizes, spacing and corner radii have
  names, defined once. Views use the names, never raw numbers or one-off
  colours.
- **Same on every platform.** Controls look and behave the same on iPhone,
  iPad and Mac unless the platform demands otherwise (native switches,
  keyboards, alerts and navigation frames are the accepted differences).
- **Build from the shared parts.** If a part is missing, add it to the design
  system first, then use it. No changes beyond what was asked.
- **Show designs before building** anything large. "Give some designs before
  build." For a big change, offer a few options and refine them first.
- **Suggest improvements with every feature.** When I describe a feature,
  also suggest the few improvements most likely to make the experience
  significantly better (not minor polish), before building, so I can pick.

## 2. Text

- **As short as possible.** "Only the very briefest as most important text
  here. Shorter is better." No footer or description unless it is needed;
  longer explanations move to a secondary screen.
- **Wrap, never truncate or shrink a label.** "If words don't fit wrap them
  properly." A taller row beats a cut-off word. Where something must be
  shortened, shorten the secondary text, not the title.
- **One style per kind of text**: row label, value, unit, section header,
  footer, button label, title, big number. Sizes follow the reader's chosen
  text size (Dynamic Type); no fixed point sizes.
- **Numbers**: one size for every value, monospaced digits so they do not
  jitter, the unit one size smaller and directly after the number ("6 kg").
  One formatter for each kind of value (durations, dates), used everywhere.
- **Dates**: drop the year from recent dates.
- **What's new** notes are written for the person holding the phone, one line
  per change.
- **Help text must match how the thing really works**, on the real device.
- **dwkns sets the names** of things, and they are used everywhere, the same
  way (Lift: Workouts, Exercises, "Built in", "Yours").
- British English.

## 3. Layout and spacing

- **One vertical rhythm** on a 4/8 pt grid, set once and used on every screen.
  Things that belong together sit closer than things that do not.
- **No hand-made gaps** between groups (stray padding, empty spacer rows).
- **Even spacing and padding.** "Icons are not evenly spaced." "Consistency in
  padding." The same gap on both sides of a bar; nothing touching the edge of
  its sheet.
- **Check alignment**: shared baselines across sibling panes and titles;
  controls in fixed columns so they line up down a group.
- **Concentric corners**: an inner radius is the outer radius minus the gap.
  A small, fixed set of radii.
- **Nothing overlaps.** Fixed controls get their own space; scrolling content
  fades or stops before it reaches them.
- **Rows**: a minimum height (Lift: 52 pt), all rows equal, one kind of
  separator.
- **Touch targets** at least 44 pt.
- **Bars only as wide as they need to be.**

## 4. Colour

- **Colour by role, never a raw colour**: action (anything you can tap),
  success (done), warning (needs attention), danger (delete, remove, discard,
  errors), info (quiet facts), highlight (new; sparingly, never on something
  you tap).
- **One red, one amber.** No near-neighbours of a role colour: pink next to
  red was rejected.
- **Destructive actions are red**, in word and glyph. "Make the delete icon
  red."
- **Text on a coloured fill must read**: at least 3:1.
- **Light and dark**: every screen is checked in both.
- **"Subtle" still has to read on the real screen.** Too faint is a fault.
- **Separate surfaces by fill steps** before reaching for borders (Frame uses
  no borders at all).

## 5. Controls

- **A filled rounded rectangle means a button, always.** Labels and facts
  never look like chips or buttons.
- **A button in a list is never a bare word**: it has a glyph and reads as an
  action. One action-row style for list actions; only the colour differs.
- **A control is one thing.** "Either this is a control to open the player (no
  play icon) or it is a play pause button." Extra options go on a long press.
- **Every visible control works.** No duplicates of the same control on one
  screen.
- **Extra UI is optional**: make it a setting rather than always on.
- **Every field you can type in has a tinted background**; a value that
  cannot be typed has none. "It should have a background. Don't make this
  mistake again."
- **No glass bubbles around toolbar items.**
- **Round shapes are deliberate.** Lift allows two circle sizes (28 pt beside
  a word, 44 pt as a target); Frame allows none but status dots. Do not add a
  one-off round control.
- **Icons must read at a glance**, with one symbol per meaning.
- **Drag handles drag and nothing else.** Reordering is the classic list
  drag, the other rows sliding out of the way, within a section.
- **Selected and current are different**: selected is a fill; the thing you
  are working on gets a marker, not a fill.

## 6. Navigation, titles and toolbars

- **Tab bar for an app's main sections.**
- **Large title only on a section's first screen.** Screens inside a section
  carry their name in the content, where it can wrap; the bar keeps only
  navigation and actions.
- **Toolbar order**: settings, then grid/list, then sort, then add, wherever
  those appear. Titles left-aligned. Unrelated controls are not merged into
  one.
- **The navigation chevron means "opens another screen"** and nothing else. A
  section that opens in place uses a disclosure arrow.
- **Swipe back** works when viewing; it is off while editing.
- **In a list of rows the row text is the main action**; an (i) on the right
  opens the detail.

## 7. Pop-ups, sheets and confirmations

- **Prefer pop-up cards to sheets**: full width, no scrolling inside unless
  unavoidable. "Prefer pops over sheets." Tapping outside closes it. Some
  things stay sheets where the project says so (YouPods' player).
- **A sheet moves as one piece**: everything in it travels with it, and a drag
  down anywhere closes it, including over text scrolled to its top.
- **Close when the job is done** (after adding an item).
- **Saving says Save.** Done only closes something that changed nothing.
- **Ask before losing work**: Cancel or Back with unsaved changes confirms
  first, and swipe-to-close is off on that sheet.
- **Avoid system permission prompts** where an API allows it.

## 8. Lists, items and settings

- **Recents at the top.** Pull down to refresh.
- **More actions on an item**: a long press (context menu) and swipe left to
  delete or remove. Lift uses these and no three-dot buttons; Mill House
  keeps a three-dot menu. Follow the project, and do not mix the two in one
  app.
- **Archive rather than delete**: archive sits in the three-dot menu, with a
  searchable archive at the end of the list. Deleting is a separate, manual
  act.
- **An item's detail ends with its history**: created and changed, when and by
  whom.
- **Settings are grouped**: Account, Notifications (a master switch first,
  then one per type), Debug.
- **A setting with a global value and per-item overrides**: items follow the
  global value by default and always show the value in force.

## 9. Status and feedback

- **Status and progress indicators always go away when done.**
- **Sync status** is a small dot and one word (Synced, Syncing, Offline) that
  never shifts the layout. Changes that only affect display never count as
  waiting to sync.
- **When content opens or closes, only what is appearing or going moves.**
  Titles stay still.
- **Update banners show the latest update** and refresh themselves while
  showing. The in-app update bar looks and behaves the same in every app.
- **A preview shows the thing in use**, not a bare block of colour.

## 10. Checking a design before calling it done

- **Look at it on the real device** and send the screenshot when the screen
  is new, redesigned, or asked for. "Show me screenshots here of how it works
  when you are done." Not for every small change: "screenshots take far too
  long."
- **A drag or gesture change needs a UI test** proving it before release.
- **Preview every state**: light and dark, empty or failing data, panels
  open, confirm dialogs, large text sizes, phone width. Measure for overflow.
- **Try the gestures** in the simulator (AXe: `axe`), not only screenshots.
- **For a big visual change**, have an independent review agent critique the
  screenshots against dwkns's own words.
- **Let tests hold the rules** where they can (Lift's `DesignRulesTests` fails
  on point-size fonts, bare-text buttons and off-system circles).

## 11. Development patterns

**Doing the work**

- "I want simple. I want you to do things." Do as much as possible; do not
  hand steps back that Claude could do.
- Ask before anything irreversible or outward-facing: deletes, renames,
  account changes, payments, DNS, credentials.
- One repo and one Claude project per thing.
- Ship in slices: a list of changes is released one at a time, the most
  wanted first. Keep small changes small: about two minutes end to end, with
  checks sized to the change. No silence over 30 seconds.
- A branch per task in a worktree, merged to main; deploy from main. Stage
  named files, never whole directories: other sessions share the checkout.
- A preflight script finds what is missing before the work starts.
- Commit messages say plainly what changed and why.
- Keep it simple: no framework or build step that is not needed.

**Versions and releases (apps)**

- Lift is the template for getting an app onto the phone and updating it.
- Semantic versioning; one version number across every platform, bumped by
  the release script (patch by default). "Sync version numbers. Dont treat
  them as build numbers."
- One release script does the lot: tests, build, upload, commit
  ("Release iOS x.y.z"), push. Every release changes the what's-new notes.
- "Always deploy unless I say not to." Every finished change ships, and each
  milestone is released, without asking.
- One script per job: a deploy script that backs up, checks migrations,
  deploys, smoke-tests and rolls back; a release script for the apps.
- Over-the-air installs from our own server, with an in-app update banner.
  The release feed is uploaded last, so a phone is never offered a build that
  is not there. TestFlight where a project has set it up.
- Two test suites, a quick one (under two minutes) and a full one. Tests run
  before every release, and the release script refuses a tree that has not
  passed them. If the tests are stuck: release, test when
  possible, and re-release.
- A server change an app depends on is deployed before the app release that
  uses it.

**Versions and releases (sites and services)**

- Tests pass before a deploy; tests change in the same commit as behaviour.
- The deployed build exposes its commit, so "is it live?" can be checked.
- Show a preview first where the owner is not technical; publish on a yes.
- Make undo easy before a risky change: a tag, a revert, the host's previous
  deploy.
- Private by default: dashboards and APIs are not public.

**Secrets and data**

- Secrets live in 1Password and in the host's own environment. Never printed,
  never committed. Use one inline, from where it lives, for the command that
  needs it.
- Scripted edits to live data: back up first, and send no notifications. A
  bulk update on the server also sets the changed-at time, or clients never
  fetch it.
- No third-party analytics.
- Prefer designs that could run without our own server, where possible.

**Code hygiene**

- Do not copy code from GPL or AGPL projects; reading their documentation is
  fine. Keep a third-party notices file and record vendored patches.
- A changelog entry for every version.

## 12. Each project's own guide

| Project | Where its rules live |
|---|---|
| Lift | `~/Developer/lifts/docs/design-guidelines.md`; tokens in `backend/design/tokens.py`; rules in `ios/Lift/DesignRules.swift` and `ColourRoles.swift`; tests in `DesignRulesTests`; the repo's `CLAUDE.md` and `docs/decisions/` for the development conventions |
| Frame | `~/Developer/Frame/docs/claude-notes/frame-design-system.md`; tokens in `:root` of `public/index.html` |
| YouPods | No guide file; `ios/WhatsNew.md`, and the rules above |
| ScreenViewer | No guide file; `CHANGELOG.md`, `Tools/release.sh` |
| Mill House | `~/Developer/mill-house/docs/ios-plan.md` ("Follow the Lifts conventions") |
| Sketch and Bloom | The project's `CLAUDE.md` and `site/assets/css/site.css` (on dwkns-m5) |
