> **Fictional example.** The bug below is invented and only shows the format of [bug-doc-template.md](bug-doc-template.md); read **Data pipeline** and **Files & connections** first, the two hardest sections to get right.

## Problem
After a user adds a device on the Devices page, the new device does not appear in the list until about 30 seconds later, or until the page is reloaded twice.

## Root cause
- The device was saved correctly: the upstream device API (L3) returned it on every read after the add.
- The bug was a **missing cache invalidation** in the backend (L2). `GET /api/devices` serves its list from a 30-second in-memory cache, and `POST /api/devices` never cleared it.
- So the page's refetch after the add hit the cache and received the old list, which does not contain the new device.
- Nothing upstream was broken, and the UI did refetch as intended.

## Fix
- Add `invalidate()` to the devices cache.
- Call it in `POST /api/devices` after the upstream accepts the new device.
- Add a regression test: list, add, list again.

## Data pipeline
```
L5  registry store (device registry database)
     │  new device row committed by POST /v1/devices        ░ already worked
     ▼
L4  reverse proxy in front of the device API                ░ already worked
     ▼
L3  device API  GET /v1/devices                             ░ already worked
     │  [{"id":1,"name":"bolt-sensor"},{"id":2,"name":"new-device"}]
     ▼
╔════════════════════════════════════════════════════════════╗
║ L2  routes/devices.py          █ THE BUG WAS HERE          ║
║     GET answered from a 30 s cache that POST never cleared ║
╚════════════════════════════════════════════════════════════╝
     │  (fix) POST calls devices_cache.invalidate() → next GET goes upstream
     ▼  GET /api/devices   [{"id":1,…},{"id":2,"name":"new-device"}]
L1  useDevices.ts → DevicesView.vue                shows the new row immediately
```

## Files & connections
`█ changed` = edited for this fix &nbsp;·&nbsp; `░ pass-through` = already worked, untouched

| Layer | File / component | Function | Input | Output | Changed (lines @ fix) |
|-------|------------------|----------|-------|--------|-----------------------|
| L5 | device registry database _(external system, not in this repo)_ | stores the registered devices | rows written by the device API | rows read by the device API | ░ n/a |
| L4 | reverse proxy _(3rd-party, configured, not written)_ | forwards `/v1/*` to the device API | HTTP from the backend | same (relayed) | ░ n/a |
| L3 | device API `GET /v1/devices`, `POST /v1/devices` _(upstream service)_ | lists and registers devices | `{"name"}` on POST | `[{"id","name"},…]` on GET | ░ n/a |
| **L2** | `backend/routes/devices.py` | serves `/api/devices` to the browser, forwarding to the device API | `POST {"name"}`, `GET` | `201 {"id","name"}`, `[{"id","name"},…]` | █ 41-45 |
| **L2** | `backend/services/devices_cache.py` | holds the device list for 30 s | list from upstream | cached list, or `None` when empty or expired | █ 22-25 |
| L1 | `frontend/src/composables/useDevices.ts` | fetches the list and exposes it as a reactive ref | `GET /api/devices` | `devices` ref | ░ n/a |
| L1 | `frontend/src/views/DevicesView.vue` | the Devices page: add form and table | `devices` ref | rows on screen | ░ n/a |
| L2 | `backend/tests/test_devices_refresh.py` | regression test for the list after an add | stubbed upstream | pass/fail | █ new file |

## Code changes
Every changed file, grouped by file. The cache module and the route gain one addition each, and the test file is new.

**`backend/services/devices_cache.py` (L2)**: a way to drop the cached list:
```diff
  def put(now: float, devices: list[dict]) -> None:
      global _cache
      _cache = (now + _TTL_SECONDS, devices)

+ def invalidate() -> None:
+     """Drop the cached list so the next read goes to the device API."""
+     global _cache
+     _cache = None
```

**`backend/routes/devices.py` (L2)**: clear the cache once the upstream has accepted the device:
```diff
  @router.post("/api/devices", status_code=201)
  async def add_device(body: DeviceIn) -> dict:
      resp = await upstream.post("/v1/devices", json=body.model_dump())
      resp.raise_for_status()
+     devices_cache.invalidate()
      return resp.json()
```

**`backend/tests/test_devices_refresh.py` (L2)**: (new) the list reflects an add:
```diff
+ async def test_list_includes_device_after_add(client, upstream_stub):
+     first = await client.get("/api/devices")
+     assert [d["name"] for d in first.json()] == ["bolt-sensor"]
+
+     await client.post("/api/devices", json={"name": "new-device"})
+
+     second = await client.get("/api/devices")
+     assert [d["name"] for d in second.json()] == ["bolt-sensor", "new-device"]
```

## Verification
The new test fails without the `invalidate()` call (the second list still has one device) and passes with it. In a browser against a running backend, adding a device made its row appear at once, and the network panel showed the refetch reaching the device API instead of returning the cached body.

## Notes
- The 30-second cache still applies to devices added by another user, which is accepted: a change from another session shows up after the cache expires.
- `DELETE /api/devices/{id}` has the same gap. It was reported rather than fixed here, to keep the change to this bug (AGENTS.md §3).
- The UI needed no change: it already refetched after the add.

---
**Layers:** L1 = UI · L2 = backend · L3 = upstream device API · L4 = middleware · L5 = hardware or external system
_Line numbers are as of the fix commit and may drift as code changes._
