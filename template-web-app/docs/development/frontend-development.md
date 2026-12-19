# Frontend development

How to write UI code for `{{FRONTEND_DIR: path of the frontend, for example frontend/}}`.
Read it before changing anything under that directory.

The directories and components named here describe the current code. A redesign
may change them. Update this document in the same branch.

## Reuse before you write

| Where | What lives there |
| --- | --- |
| `src/components/<feature>/` | Components owned by one feature |
| `src/components/shared/` | Components used across features: {{SHARED_EXAMPLES: for example the dialog, the toast host}} |
| `src/components/layout/` | The shell: sidebar, page header |
| `src/composables/` | Reusable behaviour |
| `src/services/` | Everything that talks to the backend over HTTP |
| `src/types/` | Types shared across features |

A component that two features need belongs in `shared/`, and behaviour that two
components need belongs in a composable.

Reach the backend through the shared layers: HTTP through
{{HTTP_WRAPPER: the one HTTP wrapper, for example `services/http.ts`}}, sockets
through {{SOCKET_WRAPPER: for example `useSocket`; delete if there are none}}, and
messages to the user through {{NOTIFIER: for example `useNotifications`}}. A view
with its own `fetch` or socket gets none of their error handling, cancellation or
reconnection.

{{APP_CONTEXT: rules that apply to every page of this app, for example one
selected device per browser tab, exclusive control of a shared resource, or
several deployment variants. Delete if there are none.}}

## Design

{{BRAND_SOURCES: the documents that set how the product looks, highest precedence
first, and where each lives. Include the rules for the logo.}} Where they
disagree, the higher one wins. Material Design 3 is the reference for proportion
and behaviour where they say nothing, and the [accessibility](#accessibility)
floor applies to all of them.

`{{STYLESHEET: path of the global stylesheet, for example src/assets/css/main.css}}`
defines the design tokens and the shared classes, and is the reference for their
values.

- **Colours, type, spacing, radius and shadow come from tokens.** Add a token when
  a new value is needed. Do not hard-code a value in a component.
- **Both themes work.** Every colour token is defined for light and dark.
- **Every interactive element has rest, hover, pressed, focus and disabled
  states.** Hover styles sit inside `@media (hover: hover)`, so a tap does not
  leave a button looking hovered.
- **Touch targets are at least 44px** in both dimensions. Where a control is
  painted smaller, extend its hit area and keep neighbouring areas from
  overlapping.
- **Motion is short**, and is off under `prefers-reduced-motion: reduce`.

{{USER_CONTEXT: who uses the app and in what setting, for example on a phone, on
site, with attention on something other than the screen.}}

- **One primary action per view**, visible without scrolling.
- **Group controls by the task they serve**, whichever endpoint they call.
- **A control that cannot be used is disabled and says why.** Hiding it changes
  the shape of the page between states.

## Controls

- Use the native element where there is one: a `<button>` for an action, a link
  for navigation. A `div` with `@click` cannot be reached from the keyboard.
- A custom control follows the keyboard behaviour and roles of its pattern in the
  [ARIA Authoring Practices Guide](https://www.w3.org/WAI/ARIA/apg/patterns/).
- A setting that takes effect at once is a switch. A setting that waits for a
  Save button is a checkbox.
- A disabled button is skipped by Tab, so its reason is visible text beside it,
  linked with `aria-describedby`. If pressing the button shows the reason, use
  `aria-disabled="true"` instead and refuse the action in the handler.
- A control whose action is under way says so in its label or accessible name,
  and carries `aria-busy="true"`.

{{CRITICAL_ACTION: if the product has a safety-critical button, keys that control
external equipment, or controls drawn over video or a map, document their rules
here. Delete if there are none.}}

## Dialogs, notices and hints

A toast reports the result of an action just taken that needs nothing more. A
notice in the page reports a state that lasts, or an error the user has to act
on. A dialog appears only when the user must decide before going on. `alert()`,
`confirm()` and `prompt()` are not used.

**Dialogs**

- `role="dialog"`, or `alertdialog` for a confirmation, with `aria-modal="true"`
  and `aria-labelledby` its title.
- Focus starts on the first field or button, and on Cancel in a destructive
  confirmation. Tab stays inside, Escape cancels, and focus returns to the
  trigger on close.
- A click on the backdrop closes a dialog only when closing it loses nothing.
- An action that cannot be undone asks first. The question says what will happen,
  and the button names the action ("Delete order").

**Toasts and notices**

- Information and success leave on a timer, which pauses while the toast has the
  pointer or focus. Warnings, errors and any toast with an action stay until
  closed (WCAG 2.2.1).
- Errors go into a `role="alert"` region and everything else into a polite one.
  Keep the region in the page and fill it: a live region created together with
  its text is not announced reliably.

**Hints**

- `title` only repeats text that is already visible or in an `aria-label`, since
  a touch screen never shows it.
- A tooltip holds nothing a touch user needs. An explanation the user needs opens
  from a button, by click, tap or Enter.

## Mobile

A phone layout is part of the work.

- Use the stylesheet's breakpoints: {{BREAKPOINTS: for example 1024px, 768px and
  640px}}.
- Never hide a control behind hover.
- {{MOBILE_SHELL: how the shell behaves on a phone, for example which region
  scrolls and how the on-screen keyboard is handled.}}
- Pinch zoom stays on: the viewport tag has no `maximum-scale` or
  `user-scalable=no`. A drag surface, such as a map, sets `touch-action: none` on
  its own element.

## Accessibility

WCAG 2.2 level AA is the floor for every screen, in both themes and every
interface language. The criteria a change most often meets or breaks:

| Criterion | What it means here |
| --- | --- |
| 1.4.1 Use of Color | State is never carried by colour alone. A status pill carries its word. |
| 1.4.3 Contrast (Minimum) | Text 4.5:1 against what is behind it, in every state; large text (24px, or 18.66px bold) 3:1. A disabled control is exempt. |
| 1.4.11 Non-text Contrast | 3:1 for an icon that carries meaning, for a control edge the control is recognised by, and for the focus ring. |
| 1.4.4 Resize Text, 1.4.10 Reflow | At 320px wide and at 200% zoom nothing is cut off. {{REFLOW_EXEMPT: content exempt from reflow, such as a map or video}} |
| 2.1.1 Keyboard | Everything interactive can be reached and used from the keyboard. {{GLOBAL_KEYS: shortcuts bound app-wide, and any key they reserve}} |
| 2.4.7 Focus Visible, 2.4.11 Focus Not Obscured (Minimum) | The focus ring shows on every stop, and nothing hides the focused element. `outline: none` without a replacement is a bug. |
| 2.5.7 Dragging Movements | Anything done by dragging can also be done with taps or clicks. |
| 4.1.2 Name, Role, Value | An icon-only button carries an `aria-label`, and its icon `aria-hidden="true"`. Every input has a `<label>` or an `aria-label`. |

## Asynchronous work and events

- **Debounce what the user types** on search and filter fields, and throttle what
  arrives fast. Canvas redraws go through `requestAnimationFrame`.
- **One request in flight per purpose.** Abort the superseded one with
  `AbortController`, or drop stale responses, so an out-of-order response cannot
  paint old data over new.
- **A mutation disables its own trigger** while in flight, so it cannot be sent
  twice.
- **Clean up in `onUnmounted`**: timers, listeners, socket subscriptions,
  `AbortController`s, `requestAnimationFrame` handles, object URLs.
- **Prefer the stream to the poll.** Where SSE or a Socket.IO event exists,
  subscribe to it. Pause polling while the tab is hidden.

## What the screen says, and what the console says

- The screen says in one short line what happened and what to do: "Cannot reach
  the server. Check the connection and try again." It never shows a raw error, a
  bare status code or a stack trace.
- Every data view shows loading, empty and error distinguishably. An empty list
  and a failed request must not look alike.
- The console carries what the screen left out: status, URL, the caught error.
  Use `console.error` for broken, `console.warn` for degraded and `console.debug`
  for tracing. `console.log` does not stay in committed code.
- Never swallow an error. `catch {}` and `.catch(() => {})` delete the only record
  that something failed.

## Text on the page

Every piece of text a page shows lives in
`{{LOCALES_DIR: path of the translation files, for example src/locales/*.yaml}}`
and reaches the template through `t()`.
[i18n-development.md](i18n-development.md) has the rules, including the formats of
dates and times, and [ui-translations.md](ui-translations.md) has the entry format
and the glossary.

## Vue conventions

The language rules are in [coding-standard.md](coding-standard.md) §6. One more:

- **A `true` default for a boolean prop comes from `withDefaults`, never from
  `??`.** Vue casts an absent `Boolean` prop to `false`, and `??` substitutes
  only for `null` and `undefined`, so `props.thing ?? true` is `false` wherever
  the prop is omitted.

## Before you call it done

| Check | How |
| --- | --- |
| Types, build and tests | `npm run build`, then `npm run test` |
| Themes and width | The changed screen in light and dark, at about 400px and at desktop width |
| Languages | The changed screen in {{OTHER_LANGUAGE: a non-default interface language with long text, for example French}}: nothing cut off |
| Keyboard and zoom | Tab through the new controls, then set the browser to 200% |
| Contrast | Any new colour pair, in both themes |
| Console | Use the feature and read the console: no new errors or warnings |
