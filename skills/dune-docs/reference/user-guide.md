# User guide

`docs/user-guide.md` explains the app to the people who use it. The reader has never seen the code. This file holds
everything specific to that doc: whether it applies, where its facts come from, how it is laid out and how it is written.

## Does the repo have a user interface?

Create the guide only when both signals are present:

1. **Something renders a UI.** A front-end framework in use, server-rendered pages, a desktop or mobile shell, or plain
   HTML files that a person opens.
2. **At least one screen a person can reach.** A route, a screen switch driven by state or `history.pushState`, a page
   file, or a window. A router library is not required.

A framework dependency alone is not enough: a component library has the first signal and no screens.

These are not screens, and a repo with nothing else gets no guide:

- API documentation pages and health-check pages.
- Email templates.
- A command-line tool's terminal output.
- Storybook or demo pages for a library.

When unsure, create the guide only if you can name at least one screen, and say in the report why you were unsure.
If the repo has no UI, skip the doc without comment beyond one line in the report.

**Several UIs in one repo** (for example a public app and an admin app) share one guide. Give each app its own part
under a heading with the app's name, and write the shared sections (getting started, glossary, troubleshooting) once.

## Sources

Read the code for what a person sees and does, never for how it is built:

| Fact | Where to look |
|---|---|
| Screens and how to reach them | Routes, the screen-switch state, navigation menus and links |
| Button labels, headings, messages | Component text, copied exactly |
| Form fields | Labels, placeholders, required markers, validation messages |
| Modes and roles | Conditions that show, hide or disable a control (signed in or out, role, game mode) |
| Empty and error states | The text shown with no data and when a request fails |
| Hidden or admin screens | See "Admin and hidden screens" below |

A label built at runtime or loaded from a database cannot be read from code. Write it as Unverified (see below).

## Structure

Sections, in this order:

1. **What the app is**: one or two sentences, and who it is for.
2. **Getting started**: how to open it, sign in if needed, and reach the first screen.
3. **One section per screen or flow**, named for the task ("Start a game", not "GameView"). Each has numbered steps,
   then what the person sees when it works.
4. **Glossary**: the app's own terms, one line each. Only terms a new user would not know.
5. **Troubleshooting**: a table of what the person sees, why, and what to do. Draw from the error and empty states.

Template, using an invented app:

```
# Pantry Pal user guide

Pantry Pal tracks what is in your kitchen and what to buy next.

## Getting started

1. Open Pantry Pal in your browser.
2. Select **Sign in**, enter your email and select **Send link**.
3. Open the link in your email. You land on **My Pantry**.

To install Pantry Pal yourself, see the [README](../README.md).

## Add an item

1. On **My Pantry**, select **Add item**.
2. Type a name in **Item name**. **Quantity** is optional.
3. Select **Save**. The item appears at the top of the list.

If **Save** is greyed out, **Item name** is empty.

## Glossary

| Term | Meaning |
|---|---|
| Low stock | An item whose quantity is at or under its **Alert at** number |

## Troubleshooting

| You see | Why | What to do |
|---|---|---|
| "No items yet" | The pantry is empty | Select **Add item** |
```

If the repo has a README, link to it once as `../README.md`, because the guide sits in `docs/` (for example under
Getting started, for installing or running the app).
That link is the only file reference allowed.

## Style

Written for people who do not write code.

- Copy every label exactly as the code spells it, in **bold**. Keep its capitals and punctuation. If styling alone
  changes the capitals on screen (for example all caps set in a stylesheet), keep the code's spelling.
- A control with only an icon has no label to copy. Describe what a person sees and where it is ("the crown icon under
  the life total"). Do not use a label meant for screen readers as if it were visible.
- When text on a screen is wrong about the app (help text that names a button that is gone), describe what the app
  does, and report the wrong text under **Not fixed**.
- Numbered steps, one action each, in the order a person does them. Say what they see after the last step.
- Explain a term the first time it appears, or point to the glossary.
- Describe conditions in screen terms: "greyed out until you enter a name", not "disabled when the field is empty".
- Second person, present tense, plain words. The filler list in `style.md` applies.
- Keep to the screens and flows the app has. Do not describe plans or features that are not built.

### Banned in the guide

The guide never contains:

- file names or paths (except the link to `README.md`)
- function, component, class or variable names
- environment variable names
- routes and URL paths (say "the settings screen", not `/settings`)
- table, column or database names
- library, framework or package names
- terms like API, endpoint, JSON, state, props, build, deploy

If a person must be told something that needs one of these, the guide is not the place: leave it to the README.

A label or message on the screen may contain a banned item itself. Quote it up to the banned part and end with "…"
("Failed to save. …"), and say what it means in plain words. If a label or message reads as nonsense once shortened,
describe it instead of quoting it.

## Admin and hidden screens

- A screen reachable only by a password, a secret gesture or a role the reader may not hold is described only
  as far as the visible interface shows. Write what the screen is for if its own text says so; give no way in.
- A screen that nothing in the app leads to (no link, button or menu item, and no invite link or code it hands out) is left out of the guide, even when it holds
  no admin features. List it under **Not fixed** as unreachable, so the user can link it or remove it.
- Never print a password, access code, token or unlinked address found in code. Do not hint at where it is.
- A password or secret found in code is reported under **Not fixed** in the run report, by file and line (rule 5).
  The guide stays silent on it.

## Unverified in the guide

Use the format in `style.md`, with a "Confirm by" that an app user can follow without reading code:

`**Unverified:** **Share** works only after the first move. Confirm by selecting **Share** before and after a move.`

List each one in the report.

## Screenshot placeholders

A screenshot is optional. When the writer thinks a screen is hard to describe in words, add one line after the steps:

`<!-- screenshot: <screen name> -->`

It names the screen as the guide does ("screenshot: My Pantry") and gives no file name. Nobody adds the image
automatically.

## Existing guides

A hand-written end-user guide elsewhere in the repo counts as present. Leave it alone: do not move, copy or check it,
and name it in the report. See `doc-set.md`.
