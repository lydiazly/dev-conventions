# Testing

Where the tests are, how to run them, what a test has to guard to be kept, and
what is not tested.

This document lists no suites and no test counts. A test's name says what it
holds you to, and a per-suite list or a count would change on every branch that
touches a test and conflict at every merge.

## Running

```bash
# Backend, from {{BACKEND_DIR}}/
{{BACKEND_TEST_COMMANDS}}

# Frontend, from {{FRONTEND_DIR}}/
npm run test          # once
npm run test:watch    # while working

# {{OTHER_SUITES: one block for each further suite, or delete this line}}
```

`npm run build` type-checks the specs with the rest of `src` (`vue-tsc -b`), so
run it as well after changing a spec. CI runs the suites in separate jobs, each
only when its part changed; the jobs are described in [ci.md](ci.md).

## Where the tests are

| Part | Location | Framework and harness |
| --- | --- | --- |
| Backend and mock of the upstream API | `{{BACKEND_TESTS_PATH}}` | pytest. {{FIXTURES: the fixtures in `conftest.py` and what each wires up, for example `upstream` is the mock upstream API running live, `api` is the backend's routes wired to it over ASGI, and `stub_api` is the same routes against a `FakeUpstream` stub that raises on any call a test did not expect}} |
| Frontend | `{{FRONTEND_DIR}}/src/**/*.spec.ts`, beside the module they test | Vitest with no DOM environment |
| Frontend build plugins | {{BUILD_PLUGIN_SPECS_PATH, or delete this row}} | Vitest, type-checked by the config that covers them |
| {{OTHER_PART}} | {{PATH}} | {{FRAMEWORK and what it stubs}} |

{{SHARED_FIXTURES: fixtures that other repositories copy, where they live, the
document that describes them, and that a change there is a change to the
contract. Delete the paragraph if there are none.}}

Frontend specs never reach `dist`: the build entry is `index.html`, which does
not import them. A component's markup is tested by rendering it to a string
with `vue/server-renderer` (`createSSRApp(Component, props).use(i18n)`, then
`renderToString`), as {{EXAMPLE_SPEC: a spec in the project that does this}}
does. That render has no DOM, so events, focus, scrolling and `flush: 'post'`
watchers are not exercised.

## What a test has to guard

Keep a test when its failure would mean one of these:

- **The system is unsafe or out of the user's control.** {{SAFETY_CASES: the
  project's cases, for example a stop that does not reach a device, a command
  accepted in a state that forbids it, a command reaching the wrong target.}}
- **A contract is broken.** A field, status code, id or envelope that another
  repository or component reads; a line format one component writes and another
  parses; the mock of the upstream API answering differently from the real one.
- **Data is lost or wrong.** A write, a version, a deploy and its verification,
  a backup, a file on disk.
- **A security boundary is open.** Authentication and permissions, the origin
  check, a path that climbs out of its directory.
- **A decision takes the wrong branch.** Test each branch with a representative
  case and the boundaries, in a small table.
- **A bug that was fixed comes back.** One test that reproduces it, with the
  issue number in the test's name or comment.

Leave out:

- Exact wording, rendered text, styling and layout, unless the text is itself a
  contract (a sentence the backend sends and the frontend matches). For
  translations, check structure: the same keys in every language, placeholders
  and plurals that agree, every key the code uses present.
- A second test of a behaviour another test already pins, at the same layer or
  another one, and long lists of near-identical cases.
- Constants, defaults restated, getters, and the behaviour of a library or a
  test fake. A fake that stands in for another component, such as the mock of
  the upstream API, is a contract: its tests stay where they pin what the real
  component does.
- Internal call arguments, call order and private state, when the outcome they
  lead to can be checked instead.

## Conventions

- **Name the behaviour.** `reverts a failed save to the previous version, not to
  empty` says what breaks if it fails; `test_saveItem_error` does not.
- **Record why the behaviour exists.** A test comment should say what goes
  wrong for a user without it, so the next reader knows the behaviour was
  decided on purpose.
- **Mutation-test a new test before trusting it.** Break the code it covers and
  confirm that test, and ideally only that test, fails on an assertion. A test
  that passes either way is worse than none, because it reads as coverage.
- **No snapshot tests.** They record what the code does, which is what a
  regression also does.
- **No external network or real hardware.** The backend runs the mock of the
  upstream API through `conftest.py`.
- **Do not list suites or counts in documents.** Describe a new area of
  coverage, or a gap, in the sections of this document instead.

## Not tested

| Area | Reason |
| --- | --- |
| Vue components in a DOM: events, focus, scrolling | Needs `environment: 'jsdom'` and `@vue/test-utils`, if the project has not installed them. Markup is tested by server-side rendering (above) |
| {{AREA}} | {{REASON}} |
| End to end, the app plus the real upstream API | Checked by hand, {{LABEL: for example under a label on the PR}} |

{{NOT_TESTED: one row for each area with a reason. Typical reasons: it needs a
real browser and mocking the browser API would test the mock; it draws to a
canvas or renders 3D output that a test with no DOM cannot read; it is
appearance; it needs a microphone or other hardware, so it is run by hand and
not by CI; it has no tests yet, with the next candidates named. Say which pure
helpers around an untested area are tested.}}

{{COVERAGE_ISSUE: a link to the issue that tracks widening coverage, or delete
this line.}}
