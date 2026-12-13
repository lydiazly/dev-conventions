# docs/

What lives here, and what lives in the other repository.

**Every document has exactly one home.** {{SIBLING_REPOS: which repositories
keep documents for the other half of the system, and which half each owns.}}
Each repository keeps the docs for the half it owns, and links across rather
than copying. Copies go stale, which is what this layout exists to prevent. If
you find yourself pasting a document from one repository into another, link it
instead. {{EXCEPTION: any file that is deliberately copied between repositories,
and where the master copy lives, or delete this sentence.}}

Documents are grouped by what brought you here: `setup/` to provision a machine,
`architecture/` to understand how a subsystem works, `development/` to work on
the code, `operations/` to run a deployed machine, `archive/` for dated records
that are no longer maintained.

## setup/

| Document | What it covers |
| --- | --- |
| {{LINK to a setup document}} | {{WHAT it covers}} |

## architecture/

| Document | What it covers |
| --- | --- |
| {{LINK to an architecture document}} | {{WHAT it covers, and when to read it}} |

## development/

Working on the code. The process these sit inside is
[CONTRIBUTING.md](../CONTRIBUTING.md) at the repository root.

| Document | What it covers |
| --- | --- |
| [coding-standard.md](development/coding-standard.md) | The rules every change follows across the repository: naming, comments and docstrings, Python on 3.8, ROS 2 nodes on Foxy, C++, shell, formatting and linting, tests, dependencies, CI and deployment, commits, and the review checklist |
| [ci.md](development/ci.md) | The CI jobs, what triggers each one, their time limits, what is not covered, how to turn CI off and on, and how to reproduce a failure locally |
| {{LINK to another development document}} | {{WHAT it covers}} |
| [bug-doc-template.md](development/bug-doc-template.md) | The template to copy for every bug write-up, per [CONTRIBUTING.md](../CONTRIBUTING.md) §3 |
| [bug-doc-example.md](development/bug-doc-example.md) | A complete filled bug doc to mirror, especially its data pipeline section |

## operations/

| Document | What it covers |
| --- | --- |
| {{LINK to an operations document}} | {{WHAT it covers}} |

## archive/

Dated, and **not rewritten** when the code moves on. They say what was true when
written, and the ISO date in each filename is that date. Read them for how a
decision was reached; the guides above are the current word.

| Document | Reading note |
| --- | --- |
| {{LINK to an archived document, named `YYYY-MM-DD-<name>.md`}} | {{WHAT it was, and what has changed since}} |

## In {{SIBLING_REPO: name and link of the other repository}}

Documents of the other half, not duplicated here:

| Document | Why it is there |
| --- | --- |
| {{PATH of a document in the other repository}} | {{WHAT it covers}} |
