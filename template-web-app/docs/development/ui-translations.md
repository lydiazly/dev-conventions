# UI translations

How text on the pages is stored, translated and checked. Read it before adding
or changing any text a page shows. The rules a code change follows are in
[i18n-development.md](i18n-development.md).

This document says **interface language** for the language the pages are shown
in. {{TERM_CLASH: a term in this project that "localization" or "locale" could
be confused with. Delete the sentence if there is none.}}

## Languages

| Code | In the menu | Where its text comes from |
| --- | --- | --- |
| `en` | English | Written in the YAML. The source, and the fallback for every key |
| {{CODE_2}} | {{NAME_2: the language named in itself}} | Written in the YAML{{, with a note on regional usage if one applies}} |
| {{CODE_3}} | {{NAME_3}} | Written in the YAML |
| {{GENERATED_CODE}} | {{GENERATED_NAME}} | Generated from {{SOURCE_CODE}} at build time by {{CONVERTER: the tool and its mode, and what it changes}}. Delete this row if no language is generated |

Add one row for each further language.

{{LANGUAGE_SWITCH: where the user switches language, and where it sits on a
narrow screen.}} The choice is stored per browser under the `localStorage` key
`locale`. With no stored choice the browser's languages decide:
{{BROWSER_LANGUAGE_MAPPING: which browser language tags select which interface
language, and which language is the default}}.

If a language is generated from another by a converter, the converter works by
phrase and can turn a source phrase into a different word (for example, a
Simplified Chinese phrase meaning "an interruption" can come out as a different
Traditional Chinese word). Check the generated result of new entries and reword
the source when it comes out wrong.

## Where text lives

`{{FRONTEND_DIR: the frontend's directory}}/src/locales/<file>.yaml`. One file
per page or component folder; the file name is the first segment of every key in
it.

| File | Covers |
| --- | --- |
| `layout.yaml` | {{WHAT it covers, for example the top bar, the sidebar, page names and system dialogs}} |
| `settings.yaml` | {{WHAT it covers, for example the Settings page}} |
| {{FILE}} | {{WHAT it covers: one row per file, naming the directory or view it belongs to and any runtime messages of that page}} |
| `labels.yaml` | Values from a finite set that the backend sends, shown with `labelFor` (see [Runtime messages](#runtime-messages)) |

Words with the same meaning and role everywhere (Save, Cancel, Close, Delete,
Loading) {{COMMON_WORDS: are written in each file that needs them, or live in a
shared file; say which}}.

## An entry

```yaml
device:
  confirmRemove:
    en: "Remove this device? Its settings will be lost."
    {{CODE_2}}: "{{the sentence in this language}}"
    {{CODE_3}}: "{{the sentence in this language}}"
```

- Every value is double-quoted. A language that puts a space before `:` makes an
  unquoted `Label : value` invalid YAML. A double quote inside is written `\"`.
- Every language column is present and non-empty. Never write the column of a
  generated language ({{GENERATED_CODE}}).
- Every language uses the same `{placeholders}`.
- {{TYPOGRAPHY: the punctuation and spacing rules of each language, and any
  conversion the build applies. For example, a language that puts a space before
  `:` can be typed with an ordinary space and given a no-break space by the
  build. Delete the bullet if no language has rules of its own.}}
- `{`, `}`, `@` and `|` mean something to vue-i18n. To show one, write
  `{'{'}`, `{'}'}`, `{'@'}` or `{'|'}`. An unescaped `@` fails the build; an
  unescaped `|` cuts the text at the pipe.

### Plurals

```yaml
deviceCount:
  en: "{count} device | {count} devices"
  {{CODE_2}}: "{{the plural forms in this language, separated by |}}"
```

The code calls `t('settings.device.deviceCount', { count: n }, n)`. A language
with a single plural form writes the entry without a pipe. Three forms
(`none | one | many`) are allowed when English needs a zero form.
{{PLURAL_RULES: a language with its own plural rule, and where the rule is
defined. Delete if none.}}

## Keys

- `<file>.<area>.<item>`, camelCase, at most four segments.
- Named for what the text is for: `settings.device.confirmRemove`. A key that
  repeats the English goes stale when the wording changes.
- In page order within a file, so the file reads like the page.
- One sentence is one entry. Never build a sentence from pieces: the order of
  the pieces differs between languages.
- Two texts that share an English spelling and differ in meaning get two keys.

## Using a translation

In a component:

```vue
<script setup lang="ts">
import { useI18n } from 'vue-i18n'
const { t } = useI18n()
</script>

<template>
  <h2>{{ t('settings.device.title') }}</h2>
  <button :aria-label="t('layout.languageMenu.button')">…</button>
</template>
```

- Text with markup inside the sentence uses `<i18n-t keypath="..." tag="span">`
  with a named slot per placeholder.
- A constant list of labels renders `` t(`settings.themes.${theme.key}`) ``.
  Add the prefix and its ids to `DYNAMIC_FAMILIES` in
  `vite-plugins/translations.spec.ts`, because the literal-key check cannot see
  keys built at runtime.
- {{DATA_DRIVEN_TEXT: text that comes from a registry or a config in code, how it
  is translated, and the test that fails when an entry is missing. Delete the
  bullet if there is none.}}
- Text drawn in script (a canvas, a chart) is drawn again when the language
  changes.
- Text built in script (a tooltip, a reason a button is disabled, a status word,
  a question) is interface text and is translated like template text. It goes in
  the YAML file of the component that shows it, and its keys sit beside that
  component's other keys. A translated string is never placed inside an English
  log line or message.
- Outside a component: `import { i18n } from '@/i18n'` and call
  `i18n.global.t(...)` inside a function.
- Never translate at the top level of `<script setup>` or of a module
  (`const label = t('...')`). The value would keep the old language after a
  switch, and a test refuses it.
- Dates, times and counts: from `@/i18n/format`, ISO 8601 (`isoDateTime`,
  `isoDate`, `isoTime`) in tables, logs and other records, and
  `formatDateTime`, `formatDate`, `formatTime` in text written to be read
  ([i18n-development.md](i18n-development.md)); `formatCount` for counts.
  Technical readouts formatted with `toFixed()` keep their `.` decimal point
  in every language.

### Runtime messages

What a page tells the user while it runs (a toast, a log line, an inline
error) is built with `@/i18n/messages` and `@/i18n/labels`.

- `notify(text, type, detail)` shows a toast. `text` is the translated
  sentence. `detail` is text from outside the page (the backend, an error),
  shown in English on a muted line under it and marked `lang="en"`.
  Text in the interface language never goes in `detail`: a reason the page
  words itself is a param of the sentence (next point). A repeat with the same
  text, detail and type refreshes the toast already up.
- A message kept on screen longer than a toast is stored as a `Message`,
  `{ key, params?, detail? }` or `{ text, detail? }`, and shown with
  `messageText()` or `MessageText.vue` (`components/shared/`), so it follows a
  language change. `notifyMessage()` shows one as a toast. A param that is
  itself translated (a reason after a colon) is stored as a `Message` too, and
  `messageText()` shows it in the same language as the line. `sameMessage()`
  tells whether two messages say the same thing, for a repeat check.
- A caught error goes through `failure(summaryKey, error, params)`: the summary
  entry, with the error's text as its detail. An error the frontend throws for
  the user to read is a `KeyedError(message, key, params, detail)`. Its
  `message` stays English for the console and the tests; the screen shows its
  entry in place of the summary.
- A value from a finite set that the backend sends (a status, an event type, a
  fixed sentence) is shown with `labelFor(family, value, fallback)`.
  `LABEL_FAMILIES` in `src/i18n/labels.ts` maps each wire value to its entry
  `labels.<family>.<segment>` in `labels.yaml`. A value with no entry shows as
  `fallback`, or as it arrived. Comparisons and CSS classes keep the raw value.
  `hasLabel(family, value)` says whether the family has the value, and
  `labelMessage(family, value)` keeps one as a `Message`.
- The key check also finds keys passed to `failure()` and `new KeyedError()`,
  and keys written as `{ key: '...' }`.

Text from outside the page follows three rules:

1. Shown alone, it gets a summary the frontend writes, with the outside text as
   its detail line.
2. The upstream's own account in a status row or an overlay (a device's detail,
   a service's exit reason) is shown as sent, with no summary.
3. A fixed sentence the backend sends is translated by exact lookup with
   `labelFor`, and shown as sent when it has no entry. A sentence with a name in
   it is shown as sent.

{{EXCEPTIONS: a call site that breaks one of these rules, with the issue that
decided it and the file. Delete the paragraph if there is none.}}

## What stays English

- Anything that leaves the browser: request bodies, socket messages, saved JSON
  and XML, downloaded file names, `localStorage` values.
- Strings the code compares, and values a CSS class is built from. To show one
  of these, map it to an entry; never translate the value itself.
- Product names ({{PRODUCT_NAMES: the names, including the one that ends the
  browser tab's title}}). The `<title>` in `index.html`, shown until the app
  mounts, stays English.
- {{LEGAL_DOCS: legal documents that the company publishes in one language only,
  and which translated text around them stays English, such as the company name
  in a copyright line. Delete the bullet if there are none.}}
- User data: the names a user gives to records, folders and files. A file
  manager shows every file and folder name as it is on disk.
- Format and protocol abbreviations (XML, PDF), {{PROJECT_ABBREVIATIONS: terms
  specific to the project's field}} and unit symbols (m, m/s, °, %).
- Commands, service names and paths.
- Key caps as printed on a US keyboard (Ctrl, Shift, Space, Esc). The
  description beside them is translated.
- Console output, and the `message` of an error the frontend throws. A
  `KeyedError` shows its entry on screen; its `message` stays English for the
  console and the tests.
- Text from outside the page: a reason the backend or another upstream service
  gives, an HTTP `detail`, an error's text. It arrives in English and is shown
  as it came, on the detail line under the page's own sentence for what
  happened (rule 1 of [Runtime messages](#runtime-messages)). Such text is never
  put inside a translated sentence; a value the backend sends may be (below). An
  English sentence the frontend wraps around outside text before it is caught,
  such as `Failed to list devices: ...`, is shown the same way. A fixed
  sentence `LABEL_FAMILIES` lists is translated (rule 3).
- The upstream's own account in a status row or an overlay (rule 2): a device's
  detail, the reason over a video, the reason a service stopped.
- A sentence the backend sends with a name in it (rule 3), such as
  `Connected to 'Device 1'`, and a fixed sentence or a value that
  `LABEL_FAMILIES` does not list yet.
- A value the backend sends inside a translated sentence: a category, a device
  name, a workflow name with no entry. It is shown as sent, as user data is.
- {{OTHER_ENGLISH_ONLY: other text that stays English and why, for example the
  output of a model or a generated report. Delete the bullet if there is none.}}

## Checks

`npm run test` runs:

| Test | Checks |
| --- | --- |
| `vite-plugins/localeMessages.spec.ts` | The loader: the pivot, a generated language built from its source, per-language spacing, a malformed entry or file failing with its file and key |
| `vite-plugins/translations.spec.ts` | The real files: the same placeholder names, plural forms, compilation, every key the code uses, runtime-built keys, nothing translated at setup |
| `src/i18n/locales.spec.ts` | Choosing the starting language, plural rules, the date locale, and that every language module has the same keys as English |
| `src/i18n/labels.spec.ts` | Every value `LABEL_FAMILIES` maps has an entry, a fixed sentence's English entry is the sentence itself, and a value outside its family shows as its fallback or as it arrived |
| {{TEST}} | {{WHAT a project-specific translation check covers. Delete the row if there is none.}} |

A YAML mistake also fails `npm run build`, naming the file and the key. A key
missing at runtime prints `Missing translation for "<key>"` to the console once.

## Glossary

Use these for consistency. Change a term here and in the YAML together. The
rows below are examples of the format. Replace them with the project's terms.

| English | {{LANGUAGE_2}} | {{LANGUAGE_3}} |
| --- | --- | --- |
| Settings (the page that holds preferences) | {{TERM_2}} | {{TERM_3}} |
| device (a unit the user registers in the app) | {{TERM_2}} | {{TERM_3}} |
| schedule (when a saved item runs on its own) | {{TERM_2}} | {{TERM_3}} |
| {{TERM}} | {{TERM_2}} | {{TERM_3}} |

The detail line under a message is never named on screen, so it has no
term.

{{GLOSSARY_NOTES: terms that need a paragraph, such as two words that must stay
distinct and the keys where the distinction shows. Delete if there are none.}}
