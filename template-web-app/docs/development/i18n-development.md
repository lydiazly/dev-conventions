# Interface languages in development

The rules every change to the frontend follows, so that {{LANGUAGES: the
interface languages, for example English and the others the project ships}} keep
working. This page says what a change must do;
[ui-translations.md](ui-translations.md) has the entry format, the keys, what
stays English and the glossary.

This page says **interface language** for the language the pages are shown in.
{{TERM_CLASH: a term in this project that "localization" or "locale" could be
confused with, and which word to use instead. Delete the sentence if there is
none.}}

## When the rules apply

Any change under {{FRONTEND_DIR: the frontend's directory, for example
`frontend/`}} that adds, changes, moves or removes text a page shows, or changes
code that shows text: a list of labels, a value displayed through a key, a date
or a count, a drawing.

## Adding text

- Never write user-visible text straight into a template or a script. Add an
  entry to `src/locales/<file>.yaml` with every language column ({{COLUMNS: the
  language codes written in the YAML, for example `en`, `xx-YY`}}) in the same
  commit, and show it with `t()`. This covers `title`, `aria-label`,
  `placeholder`, `alt`, the questions `askConfirm()` asks, and text drawn on a
  canvas or in an SVG.
- Notifications, log lines and error messages are translated too.
- A new runtime message uses `notify` with a detail, `Message`, `failure`,
  `KeyedError` and `labelFor` ([ui-translations.md](ui-translations.md#runtime-messages)).
  An English sentence from outside the page is never put inside a translated
  sentence. A value or a name the backend sends may be, as user data is.
- One sentence is one entry. Variable parts are named placeholders (`{name}`,
  `{count}`). Never build a sentence from pieces: word order differs between
  languages.
- A plural is an entry with plural forms (`"{count} item | {count} items"`)
  shown with `t(key, { count: n }, n)`. Never pluralize in code
  (`n === 1 ? '' : 's'`).
- Use the glossary's terms. If you are unsure of a translation, write your best
  version and say so in the pull request.

## Changing or removing text

- Change the English and update every other language column in the same commit.
  A translation left as it was now says something the English no longer says.
- When a text's meaning changes, rename its key: keys are named for what the
  text is for.
- When you remove a view or a control, remove its entries. The checks catch a key
  the code uses without an entry; they do not catch an entry nothing uses.
- When you rename a key, rename it in the YAML and at every use, including the
  id lists of keys built at runtime (below).

## Values that are not text

- Translate only what is displayed. A value that is sent to the backend, saved,
  compared in code, or used as a CSS class, a key or a file name keeps its
  value. To show it, look up an entry by its id
  (`` t(`layout.status.items.${item.key}`) ``) and keep using the raw value in the
  logic.
- Text from the backend travels in English. Show a value from a known set
  through an entry by its id (`labelFor`). Free text follows the three rules in
  [ui-translations.md](ui-translations.md#runtime-messages): the detail line
  under a sentence of the page's own, as sent in a status row or an overlay, or
  a fixed sentence's own entry when it has one.
- Never translate user data (the names a user gives to records, folders and
  files), product names, units, key caps, commands or console output.

## Code that shows text

- Call `t()` where the text is shown: in a template, a `computed` or a function.
  Never keep a translated string from setup or module load
  (`const label = t('...')`): it would not follow a language change.
- A key built at runtime (`` t(`settings.themes.${id}`) ``) has its ids listed in
  `DYNAMIC_FAMILIES` in `vite-plugins/translations.spec.ts`, or is covered by a
  test that takes the ids from their source, so a new id cannot ship without an
  entry.
- Text drawn in script (a canvas, d3) is drawn again when the language changes:
  watch `useLocale().locale`.
- Dates, times and counts go through `@/i18n/format`. A table, a list of
  records, a log, a parameter, or any time that must be uniform or fixed in
  width uses ISO 8601 on the 24-hour clock in local time: `isoDateTime`
  (`2026-12-08 14:05`), `isoDate`, and `isoTime` (`14:05`, or `14:05:09`
  with `isoTime(date, true)`). Text written to be read, such as a notice, a
  sentence or a tooltip, uses the interface language's format:
  `formatDateTime`, `formatDate`, `formatTime`. Counts use `formatCount`.
  Technical readouts formatted with `toFixed()` keep their `.` decimal point.
- Never compare against displayed text, and never read text back from the page
  to decide anything.

## Layout

- Translations are often longer than English (French by 15 to 30%, for
  example), and a Chinese character is about twice as wide as a Latin letter.
  Give text room: no fixed widths for labels, and let long text wrap, or
  truncate it with the full text in `title`.
- If the project ships Chinese: it can break between any two characters, so a
  short label that must stay on one line gets `word-break: keep-all`, and a size
  change for Chinese only is scoped with `:lang(zh)`.
- When a visible label is shortened to fit, keep the full text in `aria-label`
  and `title`, and keep the visible text inside the accessible name (WCAG 2.5.3).

## Before you open a pull request

1. `npm run test`. The translation checks fail on a missing column, a key the code
   uses without an entry, placeholders that differ between languages, plural
   forms that do not match, a message that does not compile, and a translation
   kept from setup.
2. Search the changed files for text left in templates and attributes, and
   account for every hit:

   ```sh
   grep -n -E '>[^<{]*[A-Za-z]{3,}[^<]*<|(title|aria-label|placeholder|alt)="[^"]*[A-Za-z]' <files>
   ```

3. Open the changed pages in each language written in the YAML, at about 400px
   and at desktop width: nothing that should be translated is in English,
   nothing is cut off, and the layout wraps as it does in English. If a language
   is generated from another by a converter, look it over once: a converter
   works by phrase and can produce the wrong word.
4. Reload with the console open. `Missing translation for "<key>"` means an entry
   is missing.
5. Unless the change means to alter it, the English a page shows is exactly what
   it showed before.
6. Text built in script (composables, stores, utils, a function bound to `title`)
   gets the same check as template text. The grep above does not see it: read
   the script for strings a user can read. A translated string never goes inside
   an English log line or message.

## Reviewing

Look for text in a template or script without `t()`; a translated value that is
also sent, saved or compared; a sentence built from pieces; a plural built in
code; `const x = t(...)` at the top level of a script; an English change without
the other language columns; and the entries of a removed view left behind.
