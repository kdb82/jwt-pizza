# Incident: 2026-12-02 11-00-08

All times are MST (UTC-7).

## Summary

Between 11:00:08 and 11:06:58 MST on 2026-12-02, every pizza order placed on JWT Pizza failed with an HTTP 500 response ("Failed to fulfill order at factory"). The event was triggered by chaos injected by the JWT Pizza Factory, which had been armed from the Pizza Factory vendor dashboard at about 15:16 MST on 2026-12-01. While the chaos was active, the factory answered every order request with HTTP 500 and the message "chaos monkey", along with a `reportUrl` for ending the chaos.

The event was detected by the Grafana alert rules "Pizza creation failures" and "Server errors in logs", which fired 22 seconds after the first failed order and paged the on-call engineer through Grafana OnCall. The engineer diagnosed the failure from the Pizza Factory error logs and resolved it by following the factory's `reportUrl`. This high-severity incident affected 100% of pizza orders for 6 minutes 50 seconds. Logins, the menu, and all other endpoints were unaffected.

## Detection

The incident was detected automatically. The traffic simulation's order at 11:00:08 was the first to fail, and at 11:00:30 two alert rules fired:

| Time (MST) | Alert | Why it fired |
| --- | --- | --- |
| 11:00:30 | Pizza creation failures | `pizza_failures_total` increased (> 0 in 5 minutes) |
| 11:00:30 | Server errors in logs | Error-level logs: factory error responses and HTTP 500 responses from `POST /api/order` |

Grafana OnCall created alert groups #4 and #5 at 11:01:50 and 11:01:53, started the `jwt-pizza` escalation chain at 11:02:16, and sent an SMS to Kaden Bradshaw at 11:02:26. The SMS was confirmed delivered at 11:02:49 for alert group #5 and at 11:04:32 for the bundled notification for alert group #4. Because neither alert group was acknowledged, OnCall escalated to a phone call at 11:07:48.

Time to detect (first failure to alert firing): 22 seconds. Time to first page (first failure to SMS delivered): 2 minutes 41 seconds.

## Impact

For 6 minutes 50 seconds, between 11:00:08 and 11:06:58 MST on 2026-12-02, no pizza orders could be fulfilled.

- 15 orders failed: 9 from the traffic simulation's diner account and 6 manual orders placed by the on-call engineer while reproducing the issue.
- Every order attempted during the incident failed (100%). No revenue was recorded for the failed orders.
- Users saw the order page fail with "Failed to fulfill order at factory".
- All other functionality (login, menu, franchises, health checks) worked normally, and latency, CPU, and memory stayed normal.
- Because traffic was simulated, the affected users were the synthetic diner account and the on-call engineer. No support tickets were submitted.

## Timeline

All times are MST.

Incident (2026-12-02):
- _10:59:17_ - Last successful order before the incident
- _11:00:08_ - First failed order: the Pizza Factory returned HTTP 500 "chaos monkey" to the traffic simulation's order
- _11:00:30_ - Alerts "Pizza creation failures" and "Server errors in logs" fired
- _11:01:50_ - OnCall alert groups #4 (Pizza creation failures) and #5 (Server errors in logs) created
- _11:02:16_ - OnCall escalation chain started notifying the on-call engineer
- _11:02:24_ - On-call engineer placed a manual order on the site, which failed with HTTP 500 (failure reproduced)
- _11:02:26_ - SMS page sent (delivered 11:02:49)
- _11:03_ - Root cause identified by submitting a manual order and viewing the response body of the network request. The "Pizza Factory errors" panel: factory response `{"message":"chaos monkey","reportUrl":"https://[REDACTED]/api/support/.../report/i7kmomov"}` also showed the URL with the host redacted.
- _11:06_ - Opened the chaos report URL (between 11:06:07, the last failed order, and 11:06:58)
- _11:06:58_ - First successful order after the fix; service restored
- _11:07:15_ - Manual order succeeded, confirming the fix
- _11:16:06_ - Both alert rules returned to normal and OnCall alert groups #4 and #5 resolved automatically

## Response

Kaden Bradshaw was on call and responded. At 11:02:24, before the SMS page arrived, he was placing a manual order to test the site and saw it fail. The alerts had already fired at 11:00:30 and the SMS page followed at 11:02:26.

He investigated using the Grafana metrics and logs: pizza failures were rising and orders were no longer succeeding, while requests, logins, latency, and CPU were normal. This isolated the problem to ordering. The Pizza Factory error logs (the same query as the "Pizza Factory errors" dashboard panel) showed that every order was failing at the Pizza Factory with HTTP 500 "chaos monkey" and a `reportUrl`. He also viewed the response body of the network request after placing a manual order, this showed a URL to "FOLLOWLINKTOENDCHAOS". He opened the report URL at about 11:06, and orders succeeded again from 11:06:58.

Obstacles and delays:

- The service's log redaction replaced the host of the `reportUrl` with `[REDACTED]` because its JWT pattern also matches hostnames. The path survived, and the host was recovered from the factory URL in the service configuration (also visible at `/api/docs`). The unredacted URL was also available in the browser's response to the failed order (DevTools, Network tab, `POST /api/order`, `followLinkToEndChaos`).

## Root cause

The JWT Pizza Factory, an external dependency that fulfills every pizza order, was put into a chaos state by the chaos test armed from the Pizza Factory vendor dashboard. No defect in the JWT Pizza code or infrastructure caused the incident.

## Resolution

Service was restored by following the `reportUrl` included in the Pizza Factory's error response, which ended the chaos at the factory. Recovery was confirmed by:

- the traffic simulation's order at 11:06:58 succeeding (HTTP 200 from the factory)
- a manual order at 11:07:15 succeeding
- "Pizza creation failures" stopping and both alerts resolving at 11:16:06, with the OnCall alert groups closing automatically

How time to mitigation could be cut in half: the 6 minute 50 second outage was mostly spent reproducing the issue and recovering the report URL's host from the redacted logs.

## Prevention

This is the first incident with this root cause; there are no earlier incidents to compare against.

The failure came from an external dependency, so it cannot be fully prevented from the JWT Pizza side. The focus is on detecting it quickly and making the recovery step obvious. Detection worked as intended. Diagnosis was slowed by the log redaction hiding the recovery link.

## Action items
1. Log the full request URL (`req.originalUrl`) in HTTP logs, not the router-relative `req.path`, so that order requests appear as `/api/order` and not `/`.
2. Lower the notification policy `group_wait` for critical JWT Pizza alerts to shorten the time from alert to page.
3. Add monitoring for the browser-to-factory pizza verification call (`/api/order/verify`), which bypasses the JWT Pizza service and is not covered by any current metric, log, or alert.
