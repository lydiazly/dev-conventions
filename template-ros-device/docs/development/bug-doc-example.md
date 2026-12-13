> **Fictional example.** This example shows the format of [bug-doc-template.md](bug-doc-template.md). Everything in it is invented: the bug, the `/api/devices` endpoints, the device API, the 30-second cache, pull request #128 and issue #131. None of them exist in this repository. The issue body, which is not shown, describes what the user saw and how to reproduce it.

## Root cause
- The device API stored the new device correctly and returned it on every read after the add.
- The backend serves `GET /api/devices` from an in-memory cache that expires after 30 seconds. The handler for `POST /api/devices` did not clear this cache after it added a device.
- As a result, the page requested the list again after the add and received the cached list, which did not contain the new device. The device API and the UI worked as designed.

## Fix
Fixed in #128.
- The handler for `POST /api/devices` now clears the cached device list after the device API accepts the new device. The next `GET /api/devices` request therefore reads the list from the device API.
- A regression test was added. It requests the list, adds a device, requests the list again, and checks that the second list contains the new device.

## Verification
- [x] The steps to reproduce from the issue were run again against a running backend. The new device appeared in the list immediately, and the browser's network panel showed that the second list request reached the device API.
- [x] The regression test fails when the cache is not cleared, because the second list then contains only the original device. It passes with the fix.

## Notes
- The risk is low. The only new behaviour is one additional request to the device API after each add.
- The cache still applies to devices that other users add. Those devices appear after the cache expires, and this behaviour is accepted.
- `DELETE /api/devices/{id}` has the same defect. It is tracked in #131 and was not fixed here, so that this change stays limited to this bug (AGENTS.md §3).
