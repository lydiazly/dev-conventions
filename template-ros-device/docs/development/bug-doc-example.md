> **Fictional example.** This example shows the format of [bug-doc-template.md](bug-doc-template.md). Everything in it that is specific to a project is invented: the bug, the `GET /api/battery` endpoint, the `/battery_state` topic, the battery driver node, pull request #128 and issue #131. None of them exist in this repository. The QoS behaviour of ROS 2 that it describes is real. The issue body, which is not shown, describes what the user saw and how to reproduce it.

## Root cause
- The battery driver node published `sensor_msgs/BatteryState` messages on `/battery_state` correctly. `ros2 topic echo /battery_state` showed a new message every second.
- The driver publishes with the sensor-data QoS profile, which uses the best-effort reliability policy. The API service subscribed to `/battery_state` with the default QoS profile, which uses the reliable policy.
- ROS 2 does not connect a reliable subscription to a best-effort publisher, because the publisher does not offer the delivery guarantee that the subscription requests. The API service therefore received no messages, and `GET /api/battery` returned `null` for the battery percentage.

## Fix
Fixed in #128.
- The API service now subscribes to `/battery_state` with the sensor-data QoS profile (`qos_profile_sensor_data` from `rclpy.qos`), which matches the profile of the driver.
- A regression test was added. It starts a publisher with the sensor-data QoS profile, publishes one `BatteryState` message, and checks that `GET /api/battery` returns the percentage from that message.

## Verification
- [x] The steps to reproduce from the issue were run again on a test stand. `curl` on `GET /api/battery` returned the current percentage, and the value changed when the battery level changed.
- [x] `ros2 topic info -v /battery_state` listed the subscription of the API service with the best-effort reliability policy.
- [x] The regression test fails with the default QoS profile, because the API service receives no message and the endpoint returns `null`. It passes with the fix.

## Notes
- The risk is low. A best-effort subscription can miss a message, and the next message replaces it one second later. The endpoint reports the most recent message, so a missed message does not change the result for longer than one second.
- To apply the fix on a robot, restart the API service, and then start the ROS stack again if the restart stopped it. The ROS workspace does not need a rebuild, because the change is only in the API service. Both steps wait for the developer's go-ahead (AGENTS.md §10).
- The subscription to `/imu/data` in the API service has the same QoS mismatch. It is tracked in #131 and was not fixed here, so that this change stays limited to this bug (AGENTS.md §3).
