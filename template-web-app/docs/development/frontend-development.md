# Frontend development

How to write UI code for `{{FRONTEND_DIR: path of the frontend, for example frontend/}}`.
Read it before changing anything under that directory.

The directories, components and classes named here describe the current code. A
redesign may change them. Update this document in the same branch.

## Reuse before you write

Extend what exists instead of adding a near-duplicate.

| Where | What lives there |
| --- | --- |
| `src/components/<feature>/` | Components owned by one feature: {{FEATURE_DIRS: the feature directory names}} |
| `src/components/shared/` | Components used across features, such as `AppDialog`, `NotificationHost`, `ImageLightbox` and {{SHARED_EXAMPLES: other shared components}} |
| `src/components/layout/` | The shell: `Sidebar`; `PageHeader`, the top bar, and the strip under the bar that holds a page's own header controls; system modals |
| `src/composables/` | Reusable behaviour: sockets, notifications, theme, mobile navigation, keyboard inset |
| `src/services/` | Everything that talks to the backend over HTTP |
| `src/types/` | Types shared across features |

A component two features need belongs in `shared/`; behaviour two components
need belongs in a composable. A composable owning app-wide state (the drawer,
page visibility) keeps that state at module level.

Reach the backend through the existing layers: HTTP via
{{HTTP_WRAPPER: the one HTTP wrapper and its functions, for example `services/http.ts` with `request()` for JSON and `apiFetch()` when the caller needs the raw `Response`, as an upload or a download does}},
sockets via `useSocket`, messages via `useNotifications`. A view with its own
`fetch` or socket gets none of their error handling, cancellation or
reconnection.
{{FETCH_GUARD: the test or lint rule that fails on a bare `fetch`, if there is one}}

### Per-window context

{{WINDOW_CONTEXT: if each browser tab works with one selected entity (for example a device or an account), document here where it is kept (for example `sessionStorage`), how a page declares that it depends on it (for example route meta), how it is switched, how every HTTP call, URL and socket handshake names it, and what the user is told when it changes or disappears. Delete this section if the app has no such context.}}

### Exclusive control of a shared resource

{{EXCLUSIVE_CONTROL: if one window at a time may act on a shared resource and the backend refuses the others, document here how the window is identified, where the state comes from, what the page shows (button, notice, dialogs), how controls are greyed while another window holds the resource, and how a refusal reaches the user. Delete this section if the app has no such rule.}}

**Deployment variants.** {{DEPLOYMENT_VARIANTS: if the same source builds for more than one deployment (for example a hosted build and a self-hosted one), say where the variant-only code lives, how the build selects the variant, and which components and helpers gate template content, script and permissions. Delete this paragraph if there is one deployment.}}

## Brand

{{BRAND_SOURCES: list, highest precedence first, the documents that set how the product looks (brand guidelines, design system), where each lives, and how conflicts between them are settled.}}

Where they disagree, the higher one wins. This guide covers what none of them
does, and its accessibility floor applies to whatever the others specify.
Material Design 3 fills in proportion and behaviour where none of them says
anything.

{{DEPARTURES: list each place where the app departs from the brand sources on purpose, with the reason and what would end the departure. Delete if there are none.}}
Everything else follows the brand sources.

### Logo

- **Approved forms** ({{LOGO_REF: the guideline section}}): {{LOGO_FORMS: list the approved forms}}. Use the one with the strongest contrast against its background.
- **Never alter it.** {{LOGO_DONTS: what the guidelines rule out}}. The app also gives it no hover effect; focus draws the ring around the link that holds it.
- **Minimum size on screen**: {{LOGO_MIN_SIZE: minimum width of each form}}. Where the wordmark does not fit, show the icon.
- **Clear space** around the logo is {{LOGO_CLEAR_SPACE: the rule}}.
- **In the sidebar**: {{LOGO_SIDEBAR: which form at which width}}.
- **Dark theme**: {{LOGO_DARK: the file used on the dark theme, and any condition on it}}.

### Type

| Element | Typeface | Weight | Size / line height |
| --- | --- | --- | --- |
| h1 | {{HEADING_FACE: heading typeface}} | {{WEIGHT: weight}} | {{SIZE: size / line height}} |
| h2 | {{HEADING_FACE: heading typeface}} | {{WEIGHT: weight}} | {{SIZE: size / line height}} |
| h3 | {{HEADING_FACE: heading typeface}} | {{WEIGHT: weight}} | {{SIZE: size / line height}} |
| h4 | {{BODY_FACE: body typeface}} | {{WEIGHT: weight}} | {{SIZE: size / line height}} |
| h5 | {{BODY_FACE: body typeface}} | {{WEIGHT: weight}} | {{SIZE: size / line height}} |
| h6 | {{BODY_FACE: body typeface}} | {{WEIGHT: weight}} | {{SIZE: size / line height}} |
| Body | {{BODY_FACE: body typeface}} | {{WEIGHT: weight}} | {{SIZE: size / line height}} |

{{TYPE_SCALE_SOURCE: where the scale comes from, and the sizes it takes on narrow screens.}}
Buttons (`.btn`) use {{BUTTON_TYPE: typeface and weight}}. Text that only looks
like a heading, such as a card or tile title, uses the body typeface:
`--font-heading` belongs to the heading levels that use the heading typeface and
to a page's title. Code and logs use `--font-mono`.
{{FONT_LOADING: which fonts are bundled or loaded, which are deliberately not loaded, and how other scripts fall back.}}

## Design language

The brand sources set identity, Material Design 3 is the reference for
proportion and behaviour where they are silent, and WCAG 2.2 level AA sets the
accessibility floor.
`{{STYLESHEET: path of the global stylesheet that defines the tokens, for example src/assets/css/main.css}}`
holds the values. Material says which rule applies, the tokens say which number.

- **Space on a 4px grid**, usually 8px and 16px steps.
- **Touch targets at least 44px** in both dimensions, the `--touch-target`
  token. Write a target size against the token, never as a number. `.btn`
  already sets `min-height: var(--touch-target)`; anything else clickable reaches
  it through its own size or padding. Where the layout needs the control painted
  smaller (an icon square sharing a row height, a button in the top bar), add
  `.touch-target`, which extends the hit area to the token without moving
  anything, and space such controls at least `--touch-target` apart, centre to
  centre, so their areas do not overlap.
- **Every interactive element has rest, hover, pressed, focus and disabled
  states.** [Buttons and states](#buttons-and-states) gives their colours.
- **A state change is a colour change**: 125ms,
  `cubic-bezier(0.455, 0.03, 0.515, 0.955)` (the `--ease` token), with no scale or lift and no
  shadow. Larger movements, such as a drawer sliding in, take up to 250ms. All
  motion is off under `prefers-reduced-motion: reduce`.
- **One radius, 8px**, the `--radius` token, for buttons, inputs, cards, chips
  and modals.
- **Cards are flat**, set apart by their background and a 1px `--border`. The
  one shadow, `--shadow`, is for what floats above the page: menus, popovers,
  modals and toasts. Wanting a second means the hierarchy needs rethinking.

**New and changed code follows these rules**, even where the code around it
does not. Existing code that breaks them and that your change does not otherwise
touch is reported, and anything worth tracking is proposed as a GitHub issue
(AGENTS.md §3). Fixing unrelated violations makes the real change harder to
review.

## One screen, one job

{{USER_CONTEXT: who uses the app and in what setting, for example on a phone, on site, with attention on something other than the screen.}}

- **One primary action per view.** It is the only `.btn-primary` on screen and is
  visible without scrolling. Everything else is `.btn-secondary`, `.btn-icon` or
  a menu entry.
- **About seven interactive elements** in one card or toolbar is the ceiling.
  Past that, group into sections, move rare ones behind a menu, or split the
  view.
- **Group by task.** Controls used together sit in one `.card` whose header
  names the task. Which endpoint feeds them is not a grouping.
- **Destructive actions use `.btn-danger`** and confirm with what is about to
  happen: "Discard the draft? The changes have not been saved."
- **A control that cannot be used is disabled and says why.** Hiding it changes
  the shape of the page between states.

## Styling and theme

The stylesheet is the design system: CSS custom properties plus a small set of
utility classes. Style from it.

- **Colours, type, radius and shadow come from tokens**: the colours in
  [Colour](#colour), `--font-body`, `--font-heading`, `--font-mono`, and one
  `--radius` and one `--shadow` for everything. Hard-coded hex, font stacks and
  border radii are what makes a page look bolted on.
- **Both themes have to work.** Dark is `[data-theme="dark"]` on `<html>`. The
  theme menu in the top bar (behind More where the bar is narrow, and on a
  phone) offers Light, Dark and System. System, the default,
  follows the system setting (`prefers-color-scheme`) and changes with it; a
  picked theme is stored per browser under the `localStorage` key `theme`
  (`useTheme`), and the browser's other open tabs follow it. `data-theme`
  always holds the theme shown, `light` or `dark`.
  Every token is redefined for dark, so a view built from tokens follows
  automatically and a hard-coded colour does not.
- **Scrollbars come from the stylesheet**, the same on every scroll region: thin,
  with a `--text-muted` thumb, set through `scrollbar-width` and
  `scrollbar-color`. A component sets its own only to hide one
  (`scrollbar-width: none`, plus `::-webkit-scrollbar { display: none }` for the
  browsers the stylesheet falls back for), and adds no other
  `::-webkit-scrollbar` rules: a browser with `scrollbar-color` ignores them.
- **Reach for the existing classes**: `.card` with `.card-header` / `.card-body`
  / `.card-footer`, `.btn` with `.btn-primary` / `.btn-secondary` / `.btn-danger`
  / `.btn-success` / `.btn-icon`, `.input`, `.status-pill`, `AppDialog` for a
  dialog ([Dialogs](#dialogs)), `.grid-2` / `.grid-3` / `.grid-4`, `.chrome-btn`
  for top-bar icon buttons, `.notice` for a message in the page
  ([Notices](#notices)), `.spinner`, `.touch-target` for a hit area larger than
  what is painted, and `.sr-only` for text only a screen reader reads. The
  patterns in [Controls](#controls) add `.btn-sm`, `.btn-text`, `.chip-btn`,
  `.tab-list`, `.stepper`, `.menu-item`, `.is-selected`, `.is-busy` and
  `.is-recording`, with `SegmentedControl`, `ToggleSwitch` and `RowMenu`.

### Colour

The stylesheet defines each colour once per theme. {{PALETTE_SUMMARY: where each group of tokens takes its colours from, for example which brand grays and which accent ramp}}
([Brand](#brand)). {{GAP_NOTE: if the stylesheet does not match every value here yet, link the issue that tracks the gap and say that new code follows this table. Delete otherwise.}}

The token names are the template's defaults; rename them to match the
project's stylesheet. Replace the placeholder in each Light and Dark cell with
the token's value in that theme.

| Token | Light | Dark | Use |
| --- | --- | --- | --- |
| `--bg-app` | {{LIGHT}} | {{DARK}} | Page |
| `--bg-sidebar` | {{LIGHT}} | {{DARK}} | Sidebar |
| `--bg-card` | {{LIGHT}} | {{DARK}} | Cards and panels |
| `--bg-card-hover` | {{LIGHT}} | {{DARK}} | A card or row under the pointer |
| `--text-primary` | {{LIGHT}} | {{DARK}} | Text and the focus ring |
| `--text-secondary` | {{LIGHT}} | {{DARK}} | Supporting text |
| `--text-muted` | {{LIGHT}} | {{DARK}} | Timestamps, hints, placeholders |
| `--border` | {{LIGHT}} | {{DARK}} | Dividers and card edges |
| `--border-control` | {{LIGHT}} | {{DARK}} | The edge of an input or outlined control |
| `--accent` | {{LIGHT}} | {{DARK}} | Primary button fill |
| `--accent-hover` | {{LIGHT}} | {{DARK}} | Primary button under the pointer |
| `--accent-pressed` | {{LIGHT}} | {{DARK}} | Primary button while pressed |
| `--accent-text` | {{LIGHT}} | {{DARK}} | Text and icons on an accent or `--warning` fill |
| `--accent-line` | {{LIGHT}} | {{DARK}} | Accent edges and marks: the secondary button's edge, a selection, the current step |
| `--accent-tint` | {{LIGHT}} | {{DARK}} | Secondary and icon buttons under the pointer |
| `--accent-tint-pressed` | {{LIGHT}} | {{DARK}} | Secondary and icon buttons while pressed |
| `--info` | {{LIGHT}} | {{DARK}} | Information text, icons and lines |
| `--info-fill` | {{LIGHT}} | {{DARK}} | An information fill |
| `--on-info` | {{LIGHT}} | {{DARK}} | Text and icons on `--info-fill` |
| `--success` | {{LIGHT}} | {{DARK}} | Success text and icons |
| `--warning` | {{LIGHT}} | {{DARK}} | Warning fills only |
| `--danger` | {{LIGHT}} | {{DARK}} | Destructive actions, errors and alarms, as text, icons and edges, and a level bar's red |
| `--danger-fill` | {{LIGHT}} | {{DARK}} | A red fill: a destructive button, an error badge |
| `--danger-fill-hover` | {{LIGHT}} | {{DARK}} | A red fill under the pointer |
| `--danger-fill-pressed` | {{LIGHT}} | {{DARK}} | A red fill while pressed |
| `--on-danger` | {{LIGHT}} | {{DARK}} | Text and icons on `--danger-fill` |
| `--scrim` | {{LIGHT}} | {{DARK}} | The backdrop behind a dialog |

What the table implies:

- **The accent fills are never a text colour, and white text never sits on
  them.** Text on any accent fill is `--accent-text`
  ({{RATIO: measured contrast of `--accent-text` on the darkest accent fill, and of white on the lightest}}).
  Success text uses `--success`.
- **`--warning` is a fill.** A warning shows as a badge or bar with its word and
  icon in `--accent-text` ({{RATIO: measured contrast}}). As a text or icon
  colour it reaches {{RATIO: measured contrast on the light page background}},
  so it is not used that way in either theme.
- **`--info` is for information and status only.** In dark it is lightened so it
  reads on a dark card ({{RATIO: measured contrast}}); a fill uses `--info-fill`,
  the same in both themes, so `--on-info` stays readable.
- **Red text and red fills are separate tokens.** `--danger` is the red for
  text, icons and edges. It is lightened in dark so red text reads on a dark card
  ({{RATIO: measured contrast}}), and white on it is then lower. A red fill is
  `--danger-fill`, the same in both themes: white on it reaches
  {{RATIO: measured contrast}}, and it stands out from the dark sidebar at
  {{RATIO: measured contrast}}. Hover and pressed darken it, as they darken the
  accent. A level bar, such as a disk's or a queue's, turns red in `--danger`:
  against a dark card or bar track `--danger-fill` reaches as little as
  {{RATIO: measured contrast}}, and `--danger` at least
  {{RATIO: measured contrast}}.
- **`--border-control` outlines a control** and reaches 3:1 against `--bg-card`
  and `--bg-app` in both themes. `--border` divides surfaces and is too faint
  for a control's edge.
- {{EXTRA_PALETTES: palettes for features that have their own, such as a chart or a map, and the rules for them. Delete if none.}}

{{LEGACY_TOKENS: token names that exist only for old code and that new code does not use, removed names, and tokens that keep the role their comment in the stylesheet gives them. Delete if none.}}

### Buttons and states

{{GAP_NOTE: if the code does not follow every rule in this section yet, link the issue that tracks the gap. Delete otherwise.}}

| Class | Rest | Hover | Pressed |
| --- | --- | --- | --- |
| `.btn-primary` | `--accent` fill, `--accent-text` | `--accent-hover` | `--accent-pressed` |
| `.btn-secondary` | Transparent, 1px `--accent-line` edge, `--text-primary` | `--accent-tint` | `--accent-tint-pressed` |
| `.btn-icon` | Transparent, `--text-muted` icon | `--accent-tint`, `--text-primary` icon | `--accent-tint-pressed` |
| `.btn-danger` | `--bg-card`, `--danger` text, 1px `--border-control` edge | `--bg-card-hover` | 10% `--danger` over the card |

`.btn-success` paints like `.btn-primary`. `.chrome-btn` takes the `.btn-icon`
hover and pressed colours. The `.on` state (a toggle that is on), which a
`.btn-icon` toggle such as a player's Loop also takes, is the `--accent` fill
with `--accent-text` and a 2px edge, a 1px border plus a 1px inset shadow, in
`--accent-text` in light and `--border-control` in dark. The light fill is
{{RATIO: measured contrast of the light accent fill on a card}} on a card, so the
edge is what tells on from off (WCAG 1.4.11). On hover the fill is
`--accent-hover`, and when pressed `--accent-pressed`.

**A selected item** among options (a segment of a segmented control, a filter
chip, a mode button) is an `--accent-tint` fill with a 1px `--accent-line` edge,
`--text-primary` text and a check icon before its label, as Material Design 3's
segmented buttons are. The edge and the check carry the state, so it does not
rest on the faint tint. It stays apart from `.btn-primary`, the pale accent fill
that marks an action. An item that is not selected takes `--bg-card-hover` on
hover, never the tint, so it never looks selected. A toggle that is on keeps the
`.on` look above.

**A critical-action button.** {{CRITICAL_ACTION: if the product has a safety-critical or business-critical button, document its states here: fill, hover, pressed, engaged, disabled, and whether it pulses. Delete if none.}}

**An alarm**, a finding someone has to act on at once such as an outage report
marked urgent, takes `--danger` words and a siren icon (lucide `Siren`) inside a
2px `--danger` edge, the 1px border plus a 1px inset ring. An error uses the same
red, so the siren and the edge tell the two apart, by shape as well as by
colour. Its toast pulses until it is closed ([Toasts](#toasts)). Everything else
that shows it, such as a status chip or a dialog headline, holds still. A mark
that pulsed for as long as it is shown could not be stopped (WCAG 2.2.2). One
that is a control takes `--bg-card-hover` on hover and 10% `--danger` over its
surface when pressed, as `.btn-danger` does.

**Media overlays.** {{MEDIA_OVERLAYS: if the app draws controls or marks over video, a map or an image, document their backdrops, outlines, contrast rules, per-control states and how the focus ring is drawn over them. Delete if none.}}

- **Hover styles sit inside `@media (hover: hover)`**, so a tap does not leave a
  button looking hovered. Pressed (`:active`) applies on touch too.
- **Disabled is the native `disabled` attribute**, painted at 40% opacity with
  `cursor: not-allowed` by one `.btn:disabled` rule in the stylesheet. Tab skips
  a disabled button, so its reason sits beside it as visible text, linked with
  `aria-describedby`. Where the reason opens from the button itself, the button
  uses `aria-disabled="true"` instead, keeps taking clicks to show the reason,
  refuses its own action, and looks the same: the stylesheet paints
  `aria-disabled="true"` on a `.btn` or `.chrome-btn` as it paints `disabled`.
  `useReasonPopover` and `components/shared/ReasonPopover.vue` give a button
  this behaviour. The reason closes on its own when the button stops being
  greyed.
- **Focus shows on `:focus-visible`** as `outline: 2px solid var(--text-primary)`
  with `outline-offset: 2px`, on every interactive element, inputs included.
  `outline: none` without a replacement is a bug.

### Controls

The patterns for controls beyond the plain button. Each has its classes in the
stylesheet, and the components named carry the behaviour. A selected item uses
the selected look above, `.is-selected`, with a check icon the component draws.

- **Segmented control** (`SegmentedControl.vue`, `.segmented-control` and
  `.segment`): one choice out of two to five, side by side, such as list or grid
  view. A 44px frame with a 1px `--border-control` edge holds segments painted
  at 36px, and each segment's hit area fills the frame's height. It is a
  `radiogroup` of `radio` buttons with one Tab stop, on the selected segment: the
  arrow keys, Home and End move and select, and Enter or a click selects. The
  caller names the group with `aria-label` or `aria-labelledby`.
- **Chip** (`.chip-btn`): a filter or an option that toggles on its own, with
  `aria-pressed`, several on at once. Radius 8px, a 1px `--border-control`
  edge, 36px painted with a 44px hit area, 8px between chips in each
  direction. A chip that cannot be used says why in text beside the group,
  since a `title` reaches neither touch nor keyboard users. A chip that holds
  a name the user gave, such as a saved filter, wraps a long name onto more
  lines and grows taller to hold it.
- **Filter chip** (`FilterChip.vue`, a `.chip-btn` with `.filter-chip`): one
  filter of a list, which opens its choices as a menu (`RowMenu.vue`). While
  it filters nothing it shows the filter's name and a chevron. Once it filters
  it takes the selected look, check included, and shows "Name: value", or the
  value alone at 768px and below; its accessible name is always the name and
  the value. A list's filter chips stand in a `.filter-bar` of their own,
  under the search and apart from the list's actions, with a Clear filters
  `.btn-text` while any filter is on. The bar wraps and never scrolls, so no
  filter is out of sight. A choice that needs more input, such as a custom
  date range, is a menu item ending in "…" that opens a dialog; Cancel leaves
  the filter as it was. A list page uses them through wrappers such as
  `StatusFilter.vue` and `DateFilter.vue`.
- **Tabs** (`.tab-list` and `.tab-item`): views of one thing that replace each
  other in place. `role="tablist"`, then `role="tab"` with `aria-selected` and
  `aria-controls` naming its panel. 44px tall; the current tab is
  `--text-primary` over a 2px `--accent-line` underline, the others
  `--text-muted`. One Tab stop, on the current tab: the arrow keys move between
  tabs and Enter opens one. `utils/rovingFocus.ts` gives the next index for
  this, for a segmented control and for a menu.
- **Switch** (`ToggleSwitch.vue`, `.switch-row`): a setting that takes effect
  at once. The whole row, label and track, is one `role="switch"` button at
  least 44px tall, so the label is its name and a tap anywhere on it toggles
  it. Off is a 2px `--border-control` track edge with a knob in the same
  colour; on is an `--accent-line` track with a `--bg-app` knob. The row is
  `--bg-card-hover` on hover and `--accent-tint-pressed` when pressed. A
  setting that waits for a form's Save button is a checkbox.
- **Row actions**: icon buttons in a list row are `.btn-icon .touch-target`,
  painted at 36px and 8px apart, so their 44px hit areas meet without
  overlapping. Each has an `aria-label`. A delete icon stays `--text-muted`.
  It asks before it deletes something saved; removing one item from a draft
  still being edited, such as a line in an order form, does not ask, while
  removing a group with its lines or clearing the draft does. A row holds at
  most four; past that, the one or two used most stay as buttons (`.btn-sm`
  when labelled) and the rest go into a ⋯ menu, `RowMenu.vue`, named for its
  row ("More actions for Order 1042").
- **Row icon buttons**: {{ROW_ICONS: if list rows carry icon buttons that act on that row's entity, document their look, states, accessible names, keys and the rules for who may press them. Delete if none.}}
- **Small button** (`.btn-sm`): 36px painted with a 44px hit area, for a list
  row or a card only. A view's primary action keeps the full size.
- **Text button** (`.btn-text`): an action written as a word, such as a
  breadcrumb or "View all". `--text-primary`, underlined, 44px tall.
- **Stepper** (`.stepper`, `.stepper-readout`): − and + either side of the
  value, as `.btn-icon .touch-target` with a 1px `--border-control` edge, each
  with an `aria-label`. The value keeps its width as it changes.
- **Slider** (`input[type="range"]`, styled once in the stylesheet): a 6px
  `--bg-app` track with a 1px `--border-control` edge and an 18px
  `--accent-line` thumb. The element is a transparent box `--touch-target`
  tall, so its whole height takes a drag; a row that must stay shorter hands
  the height back with negative margins. Hover and a drag outline the track in
  `--accent-line`, and the pressed thumb is `--accent-pressed`. The value shows
  beside it as text.
- **Menus and option lists** (`.menu-item`): the pattern of `LanguageMenu.vue`
  and `RowMenu.vue`, which also takes a toolbar's choice behind an icon of its
  own, such as a list's sort on a phone, and a filter chip's choices.
  `aria-haspopup` and `aria-expanded` on the button; focus goes to the first
  item, or the chosen one, when it opens; arrow keys, Home and End inside;
  Escape closes and returns focus to the button, or, in a group with one Tab
  stop such as a tree view, to the item the menu belongs to (`RowMenu`'s
  `returnTo`); Tab and a click elsewhere close it. Each row is 44px,
  `--bg-card-hover` on hover and `--accent-tint-pressed` when pressed. The
  chosen row of a choice menu is weight 600 with a check at its end, and a
  destructive action is `.is-danger`, in `--danger`, which pressed is 10%
  `--danger` over the card, as `.btn-danger` is.
- **Option rows** (`.option-row`): a list that stays on the page and holds
  one choice, such as a list of devices. Each row is a button, 44px, with the
  same hover and pressed as a menu item; the chosen one is `.is-selected` with a
  check before its label and carries `aria-pressed` or, in a `listbox`,
  `aria-selected`.
- **Navigation items** (the sidebar): 44px rows of `--text-muted` text,
  `--bg-card-hover` on hover and `--accent-tint-pressed` when pressed. The
  current page is an `--accent-tint` fill with `--text-primary` text and a
  3px `--accent-line` bar at its left edge, and carries
  `aria-current="page"`. In the 160px column at 1024px and below, a label too
  long for one line wraps onto a second and the row grows taller.
- **The top bar** (`PageHeader.vue`) is one row above 768px: the page's title,
  {{TOP_BAR_ITEMS: what the bar holds between the title and the app's controls, if anything}},
  then the app's controls (language, theme, help, the account). A page's own
  header controls, its `left` and default slots, go in a strip under the bar,
  which wraps when it must. As the bar narrows it sheds parts in steps:
  {{FOLD_STEPS: for each step from 1 up, what goes away or moves behind a More button (`MoreMenu.vue`), and what stays. If the bar is still too narrow after the last step, the title ends in an ellipsis.}}
  No step has a fixed width: `useBarFold` (`utils/barFold.ts`) measures the bar
  and sets `data-fold` on it to the first step, from 0 to
  {{FOLD_MAX: the last step}}, at which nothing overflows, again whenever the
  bar or one of its parts changes size. A part marked `data-fold-hide="n"`
  hides from step n on, and one marked `data-fold-show="n"` shows only from
  step n on. A new control in the bar that has to give way takes one of these
  marks. At 768px and below the bar is fixed at its last step and has
  {{PHONE_BAR: how many rows it has on a phone and what each holds}}.
- **Disclosure headers, clickable cards and choice cards**: a section header
  that opens and closes is a `<button aria-expanded>` holding its title and a
  chevron. A card or row that opens something as a whole is one `<button>` or
  link covering it, and so is a card that acts at once and closes its dialog
  (one option of a mode dialog). A large option chosen from a few that stays on
  screen is a radio group, each card a `radio` with the selected look. A `div`
  with `@click` cannot be reached from the keyboard.
- **Busy, recording and hold**, on a `.btn` or `.chip-btn`: `.is-busy` marks an
  action under way: the `--warning` fill with an `--accent-text` label, the fill
  breathing lighter while the label holds still, `aria-busy="true"`, and a label
  that says what is happening ("Starting…"); a control too narrow to change its
  label, such as a toggle or an icon button, says it in its accessible name
  instead. `.is-recording` is the `--danger-fill` with `--on-danger` and a ring
  pulsing outward, with a label that says it is recording. Both stop moving
  under reduced motion. A press-and-hold button shows the press by its colour
  alone, and its label or the text beside it says to hold it. Focused, it is
  held with Enter, since Space is {{GLOBAL_SPACE_ACTION: what Space does app-wide, if anything is bound to it}}; a
  release, or focus leaving, stops it, and `utils/pressHold.ts` honours a
  release that comes before the action has started.
- **Checkboxes**: the browser's own, in `--accent-line` through
  `accent-color`, which the stylesheet sets once on the root, so radios follow
  too. Space is {{GLOBAL_SPACE_ACTION: what Space does app-wide, if anything is bound to it}}, so `useCheckboxEnter`, mounted once in `App.vue`, makes Enter
  toggle a focused checkbox on every page. A custom control drawn as a checkbox
  or a switch handles Enter itself; a `<button>`, as in `ToggleSwitch.vue`, does
  so already.

## Dialogs, notices and hints

**Which one.** A toast reports the result of an action just taken that needs
nothing more. A notice in the page reports a state that lasts, such as a stale
view or a service offline, or an error the user has to act on. A dialog appears
only when the user must decide before going on. `alert()`, `confirm()` and
`prompt()` are not used: they ignore the theme, and their buttons can only say
OK and Cancel.

The toasts, the page notices and the dialogs follow this section.
{{GAP_NOTE: if the tooltips do not follow it yet, link the issue that tracks the gap. Delete otherwise.}}

### Dialogs

`components/shared/AppDialog.vue` draws every dialog on `.modal-overlay` and
`.modal-content`; its comment lists the props and slots, and
`composables/useDialogFocus.ts` holds the keyboard rules below. A question
before an action is `askConfirm()` from `composables/useConfirm.ts`, or
`askText()` for one that needs a name typed. Each takes a title, a body and an
action label, and `ConfirmHost`, mounted once in `App.vue`, draws it.

- **Semantics.** `role="dialog"`, or `alertdialog` for a confirmation or a
  blocking alert, with `aria-modal="true"` and `aria-labelledby` its title. A
  confirmation adds `aria-describedby` its text.
- **Focus.** It starts on the first field, or the first button when there is
  no field, and on Cancel in a destructive confirmation. Tab stays inside,
  Escape cancels as Cancel does, and focus returns to the trigger on close.
  When the trigger has gone, such as a deleted row's button, focus starts over
  in the dialog underneath; a dialog whose own content changes while it stays
  open calls `focusStart()` (exposed by `AppDialog`). `data-autofocus` marks a
  different starting point. A field that uses Escape itself calls
  `preventDefault()`, and the dialog leaves that key alone, as it does a key
  that belongs to an input method's composition.
- **Anything else modal** goes through `useDialogFocus` too: a full-screen
  viewer such as an image viewer. A dialog's own key handler, such as a
  picker's Escape handler, checks `topDialogPanel()` first, so a dialog opened
  over it takes the key. While any dialog is open the root element carries
  `data-dialog-open`.
- **Keys that act on external equipment.** {{KEY_GUARD: if some keys drive or control external equipment, say how they are suspended while a dialog is open and how a key held at that moment is stopped. Delete if none.}}
- **An image viewer that steps through a set** (`ImageLightbox` with
  `position` and `count`, as a file list does for a folder's images) shows
  Previous and Next at the picture's sides and takes Left or Up for the previous
  picture and Right or Down for the next. It stops at either end, where that
  button is `aria-disabled` so focus stays in the viewer, and says "3 of 12" in
  a polite live region.
- **The scrim** is `--scrim`, with no blur. A click on it closes only a dialog
  with nothing to lose, such as a picker. A form or a confirmation stays open.
- **Look.** `--bg-card`, a 1px `--border`, the radius and `--shadow`; the title
  at 20px (h3) and the body at 16px. Header and footer stay put and the body
  scrolls. Opening and closing fade over 125ms with no scale.
- **Widths.** 440px for a confirmation, 560px for a form (the default), 960px
  for a list or a viewer. At 640px and below the dialog is full width less
  12px a side, and its buttons stack full width with the action on top.
- **Buttons** sit right, Cancel before the action. A destructive action names
  what it does ("Delete order") on a `.btn-danger`, and an action that cannot be
  undone, such as deleting something saved, always asks first. Removing one
  item from a draft still being edited does not ask (see Row actions). The
  header's close button is a 44px `.btn-icon` with an `aria-label`; a
  confirmation has none, since Cancel does the job.

### Toasts

`NotificationHost` is the one toast.

- **Place.** Bottom centre; at most 520px wide, and full width less 16px a side
  on a phone. Toasts sit above dialogs. While a dialog is open they move to the
  top of the screen, clear of its footer's buttons, when they fit above it. A
  dialog that leaves no room there, such as a report viewer or any dialog that
  fills a phone's screen, has them 8px under its header, over its body. Either
  way they cover neither its title, its header's controls nor its footer's
  buttons (`toastsTop` in `utils/panelPlacement.ts`).
- **Look.** A card tinted 7% with the kind's colour, a 4px edge in that colour
  and the kind's icon; the text is `--text-primary` at 14px. The warning icon is
  an `--accent-text` glyph on a `--warning` disc. An alarm
  ([Buttons and states](#buttons-and-states)) is red, as an error is; its edge
  runs all the way round at 2px, its icon is a siren, and a `--danger` ring
  pulses outward from it every 1.2s until it is closed. Its text holds still.
- **Time.** Info and success are confirmations the user can do without. They
  leave after 5 seconds, and the timer pauses while the pointer is over the
  toast or focus is in it, restarting at 5 seconds when both leave. Warnings,
  errors, alarms and any toast that carries an action stay until closed, so
  nothing the user has to read or act on leaves on a timer (WCAG 2.2.1). At
  most three info or success toasts show, and a new one pushes out the oldest.
  Warnings, errors and alarms are never pushed out.
- **Action.** A toast may carry one action, `notify`'s fourth argument, such
  as Undo on a deletion's notice. It is a `.btn-secondary .btn-sm` after the
  text, and pressing it closes the toast. It stays until closed, as a warning
  does. When what it offers no longer applies, the code that raised it closes
  it: a deletion's notice goes once the deletion is final.
- **Screen readers.** The stack holds two live regions that are always in the
  page, neither inside the other: errors and alarms go into a `role="alert"`
  region and are announced at once, everything else into an
  `aria-live="polite"` one. A live region created together with its text is
  not announced reliably. Each toast starts with its kind as visually hidden
  text ("Error:", "Alarm:"). An alarm is read once: its pulse is drawn by CSS,
  and a repeat refreshes the toast already up. The close button is 44px with
  an `aria-label`.
- **Motion.** A fade and an 8px rise over 200ms, and an alarm's pulse; none
  under `prefers-reduced-motion`.

### Notices

`.notice` in the stylesheet has the toast's anatomy without the shadow and sits
in the page. Its kind is a class, `.notice-info`, `.notice-success`,
`.notice-warning`, `.notice-error` or `.notice-alarm`, and `NoticeIcon`
(`components/shared/`) draws the kind's icon and gives the kind as visually
hidden text, as in toasts. The text goes in `.notice-text`. It may carry one
action button (`.notice-action`) and a close button (`.notice-close`, 44px, with
an `aria-label`).

A notice that can appear later keeps its live region in the page and fills it:
`role="alert"` for an error that follows an action, `role="status"` for
anything else. One present when the page opens needs neither. The region is a
`.notice-region` element around the notice's `v-if`, which takes no room while
it is empty:

```vue
<div class="notice-region" role="alert">
  <div v-if="error" class="notice notice-error">
    <NoticeIcon kind="error" />
    <span class="notice-text" v-text="errorText" />
  </div>
</div>
```

### Tooltips, toggletips and menus

- **`title`** only repeats text that is already visible or in an `aria-label`.
  It is never a control's only name or the only place a piece of information
  lives, since a touch screen never shows it.
- **A tooltip** shows an icon button's name: after 500ms of hover, or at once
  on keyboard focus. Escape hides it, the pointer can move onto it, and it
  stays until pointer and focus have both left (WCAG 1.4.13). It is
  `--text-primary` with `--bg-app` text at 14px, at most 240px wide. A touch
  user never sees it, so it holds nothing they need. `useTooltip` decides when
  it shows and `HintTooltip.vue` draws it.
- **A toggletip** holds an explanation the user needs, such as a parameter's
  meaning or why a control is unavailable. It is a button with `aria-expanded`
  and a 44px hit area (`.touch-target`); beside a field's label the hit area is
  24px tall, so it stays clear of the field below. It opens on click, tap or
  Enter and closes on a second press, Escape, a click elsewhere or focus moving
  to another control; its content is `role="status"`. `InfoTooltip.vue` is
  one. Its bubble is teleported to `<body>` and placed once, on opening, so a
  resize or a scroll outside the bubble closes it too. `ReasonPopover.vue`, the
  reason a greyed control gives, is another. It sits inside its control's
  wrapper and moves with the control, so a scroll leaves it open.
- **A menu or popover** follows `LanguageMenu.vue`: `aria-haspopup` and
  `aria-expanded` on the toggle, arrow keys inside, Escape returning focus to
  the toggle, and a click elsewhere closing it.

### Layers

New code uses these layers. Values under 40 are local to a page's own
stacking, such as controls over an image.

| z-index | What sits there |
| --- | --- |
| 40 to 50 | The header and the sidebar |
| 110 to 120 | The sidebar drawer and its backdrop |
| 130 | Menus, popovers and tooltips |
| 1000 | Dialogs and full-screen viewers. A dialog opened over another takes the next layer up |
| 1100 | Toasts |

## Mobile

A phone layout is part of the work.

- **Use the shared breakpoints.** The stylesheet uses 1024px, 768px and
  640px; components add 480px. 768px is the main one, and `.grid-*` already
  collapses at 1024px and 640px.
- **Below 768px the sidebar is an off-canvas drawer.** State lives in
  `useMobileNav` (`drawerOpen`, `toggleDrawer`, `closeDrawer`), and
  `isMobileViewport` says whether the viewport is at drawer width. Read those
  instead of adding another media query in script.
- **The window never scrolls.** Every page is a viewport-height shell
  (`height: calc(100dvh - var(--kb-inset))`, `overflow: hidden` on `html, body`)
  whose long content scrolls in its own region. A new view is a flex column with
  an inner scroll area.
- **The on-screen keyboard is measured for you.** `useKeyboardInset` publishes
  `--kb-inset` and the shell subtracts it. A `position: fixed` panel resolves
  against the layout viewport, so it subtracts `--kb-inset` itself, the way
  modals do.
- **Use pointer events**, size hit areas for a gloved thumb, and never hide a
  control behind hover.
- **Pinch zoom stays on.** The viewport tag in `index.html` carries only
  `width=device-width, initial-scale=1`: `maximum-scale` and `user-scalable=no`
  stop a low-vision user enlarging the page. Every drag surface, such as a
  joystick or a map, sets `touch-action: none` on its own element, so a drag
  there steers or pans, and a pinch anywhere else zooms the page.

## Accessibility

WCAG 2.2 level AA is the floor for every screen, in both themes and every
interface language. The criteria a change most often meets or breaks:

| Criterion | What it means here |
| --- | --- |
| 1.4.1 Use of Color | State is never carried by colour alone. A status pill carries its word. |
| 1.4.3 Contrast (Minimum) | Text 4.5:1 against what is behind it, in every state; large text (24px, or 18.66px at weight 700) 3:1. Weight 600 does not count as bold, so text at that weight below 24px needs 4.5:1. A disabled control is exempt. |
| 1.4.11 Non-text Contrast | 3:1 for an icon that carries meaning, for a control edge the control is recognised by, and for the focus ring. |
| 1.4.4 Resize Text, 1.4.10 Reflow | Pinch zoom works. At 320px wide and at 200% zoom nothing is cut off, and only the page's own scroll region scrolls. {{REFLOW_EXEMPT: content exempt from reflow, such as a map or video}} |
| 2.1.1 Keyboard | Everything interactive can be reached and used from the keyboard. {{GLOBAL_KEYS: shortcuts bound app-wide, and any key they reserve}} Every control works with Enter: a `<button>` does already, and a checkbox or a custom control needs an Enter handler, as `ToggleSwitch.vue` has. |
| 2.4.7 Focus Visible, 2.4.11 Focus Not Obscured (Minimum) | The focus ring shows on every stop. AA asks that the focused element is never entirely hidden; the app goes further, as 2.4.12 does, and lets no header, drawer or toast cover any of it. |
| 2.5.7 Dragging Movements | Anything done by dragging can also be done with taps or clicks. |
| 2.5.8 Target Size (Minimum) | The minimum is 24px. The app's `--touch-target` is 44px. |
| 4.1.2 Name, Role, Value | An icon-only button carries an `aria-label`, and the `lucide-vue-next` icon inside carries `aria-hidden="true"`. Every input has a `<label>` or an `aria-label`. |
| 4.1.3 Status Messages | Notifications reach screen readers through `NotificationHost`'s two live regions, and a notice through a live region kept in the page ([Dialogs, notices and hints](#dialogs-notices-and-hints)). |

Two more rules, from this guide:

- A modal traps focus and returns it to the trigger on close.
- A disabled control says why, in visible text linked with `aria-describedby`.

## Asynchronous work and events

- **Debounce what the user types**, about 250ms, on search and filter fields.
  Debouncing a button is the wrong tool: disable it instead.
- **Throttle what arrives fast.** {{THROTTLED_STREAMS: high-rate outbound input and its rate, for example a slider's updates every 50 ms}}; `resize`
  and `scroll` are throttled; canvas redraws go through `requestAnimationFrame`
  rather than once per incoming message.
- **One request in flight per purpose.** Abort the superseded one with
  `AbortController`, or tag requests with an incrementing id and drop stale
  responses. This is what stops an out-of-order response painting old data over
  new.
- **A mutation disables its own trigger** while in flight, so it cannot be sent
  twice.
- **Clean up in `onUnmounted`**: timers, listeners, socket subscriptions,
  `AbortController`s, `requestAnimationFrame` handles, object URLs.
- **Prefer the stream to the poll.** Where SSE or a Socket.IO event exists,
  subscribe instead of adding an interval.
- **Pause when the tab is hidden**, via `usePageVisibility`.

## What the screen says, and what the console says

On screen:

- One short line: what happened and what to do. "Cannot reach the server. Check
  the connection and try again". A raw `NetworkError` never reaches the screen.
- No stack traces, no bare status codes, no `[object Object]`. `ApiError` in the
  HTTP wrapper carries `status` and `detail` for the caller to turn into a
  sentence.
- Messages go through `useNotifications`. Never `alert()`.
- Every data view shows loading, empty and error distinguishably. An empty list
  and a failed request must not look alike.

In the console:

- `console.error` for broken, `console.warn` for degraded, `console.debug` for
  tracing, each carrying what the screen left out: status, URL, payload, the
  caught error.
- `console.info` and `console.log` are reserved. The startup version banner is
  the entire list. Nothing prints per frame, per message or per render.
- Never swallow an error. `catch {}` and `.catch(() => {})` delete the only
  record that something failed.

## Text on the page

Every piece of text a page shows lives in
`{{LOCALES_DIR: path of the translation files, for example src/locales/*.yaml}}`,
in {{LANGUAGES: the interface languages}} side by side, and reaches the template
through `t()`. A string written straight into a template is English on every
language. [i18n-development.md](i18n-development.md) has the rules a change
follows; [ui-translations.md](ui-translations.md) has the format, what stays
English, and the glossary.

Dates and times in a table, a list of records, a log or a parameter, and any
that must be uniform or fixed in width, are ISO 8601 on the 24-hour clock in
local time (`2026-12-08 14:05`, `14:05:09`), in every interface language. A
date in text written to be read, such as a notice, a sentence or a tooltip,
takes the interface language's usual format. The functions for each are in
`@/i18n/format` ([i18n-development.md](i18n-development.md)).

## Vue and TypeScript conventions

- `<script setup lang="ts">` in every component.
- Props and emits are typed. `any` earns a review comment.
- Composables are named `useX`, live in `src/composables/`, return refs and
  functions, and do not reach into a caller's DOM.
- Views stay thin. Logic worth testing belongs in a composable or a service,
  because that is what `vitest` can reach.
- **A `true` default for a boolean prop comes from `withDefaults`, never from
  `??`.** Vue casts an absent `Boolean` prop to `false`, and `??` substitutes
  only for `null` and `undefined`, so `props.thing ?? true` is `false` wherever
  the prop is omitted. It reads as though it works and is wrong only for the
  callers that leave the prop out, which is how a button can be dead on one page
  and fine on another. `props.thing ?? false` is harmless,
  because the cast and the default agree. The grep:
  `grep -rn "props\.[a-zA-Z]* ?? true" src/ --include=*.vue`

## Before you call it done

| Check | How |
| --- | --- |
| Types and build | `npm run build`, which runs `vue-tsc` first |
| Unit tests | `npm run test` |
| Both themes | Pick Light and Dark in the theme menu on the screen you changed |
| Phone width | Device toolbar at about 400px, keyboard open on any view with a text field |
| Other languages | Switch to {{OTHER_LANGUAGE: a non-default interface language with long text, for example French}} from the language menu and check the page at about 400px: nothing cut off, nothing wrapping the header |
| Keyboard | Tab through the new controls; every stop is visible |
| Contrast | Any new colour pair: read its ratio in both themes (the devtools colour picker shows it) against [Accessibility](#accessibility) |
| Zoom | Pinch-zoom on a phone, and set the browser to 200%: nothing cut off or overlapping |
| Console | Reload, use the feature, read the console. Only the version banner belongs there |
