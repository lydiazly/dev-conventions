# docs/

What lives here{{, and what lives in the other repositories}}.

**Every document has exactly one home.** {{HOMES: if the system spans several
repositories, say that each keeps the docs for the part it owns and links across
rather than copying. Say that copies go stale, which is what this layout exists
to prevent, and that a pasted doc should become a link.}} {{EXCEPTION: name any
verbatim copy that is allowed, for example a legal page kept byte for byte in
several repositories, and where its own README says how to update it.}}

Documents are grouped by what brought you here: `setup/` to provision a machine,
`architecture/` to understand how a subsystem works, `development/` to work on
the code, `operations/` to run and maintain a deployed machine, `archive/` for
dated records that are no longer maintained.

## setup/

| Document | What it covers |
| --- | --- |
| {{LINK: setup document, for example `setup/setup-guide.md`}} | {{WHAT: provisioning a machine end to end, and the scripts the repository ships}} |

## architecture/

| Document | What it covers |
| --- | --- |
| {{LINK: architecture document}} | {{WHAT: the subsystem or layer it explains, and the questions it answers}} |
| {{LINK: layers document}} | {{WHAT: the layers that the architecture documents and every bug doc's data pipeline are numbered against, and which part of the system owns each}} |

## development/

Working on the code. The process these sit inside is
[CONTRIBUTING.md](../CONTRIBUTING.md) at the repository root.

| Document | What it covers |
| --- | --- |
| [coding-standard.md](development/coding-standard.md) | The rules every change follows across the repository: naming, comments and docstrings, language style, formatting and linting, tests, dependencies, CI and deployment, commits, and the review checklist. Links to the area documents below for the detail |
| [releases.md](development/releases.md) | Cutting a release: tag names and version numbers, pinning the commit, the annotated tag, the git bundle, the notes and the GitHub Release, and what a release does not contain |
| [ci.md](development/ci.md) | The CI jobs, what triggers each one, their time limits, what is not covered, how to turn CI off and on, and how to reproduce a failure locally |
| [frontend-development.md](development/frontend-development.md) | Writing UI code: reuse, the design rules and tokens, controls and their states, dialogs and notices, debounce and throttle, accessibility, and the layout on small screens |
| [i18n-development.md](development/i18n-development.md) | The rules a frontend change follows so that the interface languages keep working: adding, changing and removing text, values that are not text, code that shows text, layout, and the checks before a pull request |
| [ui-translations.md](development/ui-translations.md) | The interface languages: where page text lives, the entry format, keys, what stays untranslated, the checks, and the glossary |
| [backend-development.md](development/backend-development.md) | Writing server code: checking for an existing API before adding one, the consumers a changed endpoint has, keeping mocks in step, async and logging conventions |
| [testing.md](development/testing.md) | Where the tests are and how to run them, what a test has to guard to be kept, what is not covered and why, and the conventions tests here follow |
| [bug-doc-template.md](development/bug-doc-template.md) | The template to copy for every bug write-up, per [CONTRIBUTING.md](../CONTRIBUTING.md) §3 |
| [bug-doc-example.md](development/bug-doc-example.md) | A complete filled bug doc to mirror, especially its data pipeline section |

## operations/

Running and maintaining a deployed machine.

| Document | What it covers |
| --- | --- |
| {{LINK: operations document}} | {{WHAT: the procedure or feature it describes, and the symptoms it helps with}} |

## archive/

Worklogs, fix logs, audits and superseded designs are **records, not
references**: they say what was true on their date, and they are not rewritten
when the code moves on. The ISO date in each filename is that date. Each one
carries a banner naming what has changed since. Read them for how a decision was
reached; the guides above are the current word.

| Document | Reading note |
| --- | --- |
| {{LINK: archive/YYYY-MM-DD-name.md}} | {{WHAT it recorded, and which current document replaced it}} |

## In other repositories

Keep this section only if the system spans several repositories.

| Document | Why it is there |
| --- | --- |
| {{LINK: document in another repository}} | {{WHY it lives there and is not duplicated here}} |
