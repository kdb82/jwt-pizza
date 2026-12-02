# Incident: 2026-12-02 18-00-08

All times are UTC (MST + 7 hours).

## Summary

Between 18:00:08 and 18:06:58 UTC on 2026-12-02, every pizza order placed on JWT Pizza failed with an HTTP 500 response ("Failed to fulfill order at factory"). The event was triggered by chaos injected by the JWT Pizza Factory, which had been armed from the Pizza Factory vendor dashboard at about 22:16 UTC on 2026-12-01. While the chaos was active, the factory answered every order request with HTTP 500 and the message "chaos monkey", along with a `reportUrl` for ending the chaos.

The event was detected by the Grafana alert rules "Pizza creation failures" and "Server errors in logs", which fired 22 seconds after the first failed order and paged the on-call engineer through Grafana OnCall. The engineer diagnosed the failure from the Pizza Factory error logs and resolved it by following the factory's `reportUrl`. This high-severity incident affected 100% of pizza orders for 6 minutes 50 seconds. Logins, the menu, and all other endpoints were unaffected.

## Detection

The incident was detected automatically. The traffic simulation's order at 18:00:08 was the first to fail, and at 18:00:30 two alert rules fired:

| Time (UTC) | Alert | Why it fired |
| --- | --- | --- |
| 18:00:30 | Pizza creation failures | `pizza_failures_total` increased (> 0 in 5 minutes) |
| 18:00:30 | Server errors in logs | Error-level logs: factory error responses and HTTP 500 responses from `POST /api/order` |

Grafana OnCall created alert groups #4 and #5 at 18:01:50 and 18:01:53, started the `jwt-pizza` escalation chain at 18:02:16, and sent an SMS to Kaden Bradshaw at 18:02:26. The SMS was confirmed delivered at 18:02:49 for alert group #5 and at 18:04:32 for the bundled notification for alert group #4. Because neither alert group was acknowledged, OnCall escalated to a phone call at 18:07:48.

Time to detect (first failure to alert firing): 22 seconds. Time to first page (first failure to SMS delivered): 2 minutes 41 seconds.

About half of the time to page was spent between the alert firing (18:00:30) and the OnCall alert group being created (18:01:50), mostly in Grafana's notification policy grouping delay, plus SMS delivery time. To cut the time to page in half:

- Lower the notification policy `group_wait` for the critical JWT Pizza alerts.
- Use Grafana IRM mobile app push notifications as the first notification step, which arrive faster than SMS and allow one-tap acknowledgement.

## Impact

For 6 minutes 50 seconds, between 18:00:08 and 18:06:58 UTC on 2026-12-02, no pizza orders could be fulfilled.

- 15 orders failed: 9 from the traffic simulation's diner account and 6 manual orders placed by the on-call engineer while reproducing the issue.
- Every order attempted during the incident failed (100%). No revenue was recorded for the failed orders.
- Users saw the order page fail with "Failed to fulfill order at factory".
- All other functionality (login, menu, franchises, health checks) worked normally, and latency, CPU, and memory stayed normal.
- Because traffic was simulated, the affected users were the synthetic diner account and the on-call engineer. No support tickets were submitted.

## Timeline

All times are UTC.

Preparation (2026-12-01):

- _21:07_ - Created 8 Grafana alert rules in the "JWT Pizza Alerts" folder
- _21:18_ - Connected Grafana Alerting to Grafana OnCall (`jwt-pizza` integration and escalation chain); first test page received
- _22:08_ - False alarm: "Endpoint latency high" fired from a single 6.6 s cold-start request; rule changed to ignore stale values
- _22:13_ - Started the traffic simulation (`generatePizzaTraffic.sh`) against https://pizza-service.kdnbradshaw.click
- _22:14_ - False alarm: "Server errors in logs" fired on the simulated bad logins (HTTP 404); rule changed to ignore 4xx errors
- _22:16_ - Armed the chaos from the Pizza Factory vendor dashboard

Incident (2026-12-02):

- _17:43_ - Added a "Pizza Factory errors" logs panel to the JWT Pizza Service dashboard
- _17:46_ - Added an "Unhandled errors (excluding 4xx)" logs panel to the dashboard
- _17:59:17_ - Last successful order before the incident
- _18:00:08_ - First failed order: the Pizza Factory returned HTTP 500 "chaos monkey" to the traffic simulation's order
- _18:00:30_ - Alerts "Pizza creation failures" and "Server errors in logs" fired
- _18:01:50_ - OnCall alert groups #4 (Pizza creation failures) and #5 (Server errors in logs) created
- _18:02:16_ - OnCall escalation chain started notifying the on-call engineer
- _18:02:24_ - On-call engineer placed a manual order on the site, which failed with HTTP 500 (failure reproduced)
- _18:02:26_ - SMS page sent (delivered 18:02:49)
- _18:03_ - Root cause identified from the "Pizza Factory errors" panel: factory response `{"message":"chaos monkey","reportUrl":"https://[REDACTED]/api/support/.../report/i7kmomov"}`. The logger had redacted the URL's host, which was filled back in from the service's factory URL (`https://pizza-factory.cs329.click`)
- _18:06_ - Opened the chaos report URL (between 18:06:07, the last failed order, and 18:06:58)
- _18:06:58_ - First successful order after the fix; service restored
- _18:07:15_ - Manual order succeeded, confirming the fix
- _18:07:48_ - OnCall escalated to a phone call because the alert groups had not been acknowledged
- _18:16:06_ - Both alert rules returned to normal and OnCall alert groups #4 and #5 resolved automatically

## Response

Kaden Bradshaw was on call and responded. At 18:02:24, before the SMS page arrived, he was placing a manual order to test the site and saw it fail. The alerts had already fired at 18:00:30 and the SMS page followed at 18:02:26.

He investigated using the Grafana metrics and logs: pizza failures were rising and orders were no longer succeeding, while requests, logins, latency, and CPU were normal. This isolated the problem to ordering. The Pizza Factory error logs (the same query as the "Pizza Factory errors" dashboard panel) showed that every order was failing at the Pizza Factory with HTTP 500 "chaos monkey" and a `reportUrl`. He opened the report URL at about 18:06, and orders succeeded again from 18:06:58.

Obstacles and delays:

- The service's log redaction replaced the host of the `reportUrl` with `[REDACTED]` because its JWT pattern also matches hostnames. The path survived, and the host was recovered from the factory URL in the service configuration (also visible at `/api/docs`). The unredacted URL was also available in the browser's response to the failed order (DevTools, Network tab, `POST /api/order`, `followLinkToEndChaos`).
- The alert groups were never acknowledged in OnCall, so OnCall escalated to a phone call at 18:07:48, after the incident was already fixed.

## Root cause

The JWT Pizza Factory, an external dependency that fulfills every pizza order, was put into a chaos state by the chaos test armed from the Pizza Factory vendor dashboard. While in that state, the factory rejected every order with HTTP 500 and the message "chaos monkey". The JWT Pizza service handled this correctly: it recorded a pizza failure, logged the factory error, and returned HTTP 500 "Failed to fulfill order at factory" to the client, passing the factory's `reportUrl` back as `followLinkToEndChaos`. No defect in the JWT Pizza code or infrastructure caused the incident.

## Resolution

Service was restored by following the `reportUrl` included in the Pizza Factory's error response, which ended the chaos at the factory. Recovery was confirmed by:

- the traffic simulation's order at 18:06:58 succeeding (HTTP 200 from the factory)
- a manual order at 18:07:15 succeeding
- "Pizza creation failures" stopping and both alerts resolving at 18:16:06, with the OnCall alert groups closing automatically

How time to mitigation could be cut in half: the 6 minute 50 second outage was mostly spent reproducing the issue and recovering the report URL's host from the redacted logs. Logging the `reportUrl` unredacted, and acknowledging the page right away so diagnosis starts from the alert, would have cut this to a few minutes.

## Prevention

This is the first incident with this root cause; there are no earlier incidents to compare against.

The failure came from an external dependency, so it cannot be fully prevented from the JWT Pizza side. The focus is on detecting it quickly and making the recovery step obvious. Detection worked as intended. Diagnosis was slowed by the log redaction hiding the recovery link.

## Action items

1. Narrow the logger's JWT redaction pattern in `jwt-pizza-service/src/logger.js` so that it only matches real JWTs (which start with `eyJ`) and no longer redacts hostnames in URLs such as the factory `reportUrl`.
1. Log the full request URL (`req.originalUrl`) in HTTP logs, not the router-relative `req.path`, so that order requests appear as `/api/order` and not `/`.
1. Install the Grafana IRM mobile app and add a push notification as the first escalation step for faster paging and one-tap acknowledgement. Acknowledge pages as soon as they are received.
1. Lower the notification policy `group_wait` for critical JWT Pizza alerts to shorten the time from alert to page.
1. Add monitoring for the browser-to-factory pizza verification call (`/api/order/verify`), which bypasses the JWT Pizza service and is not covered by any current metric, log, or alert.
1. Remove the database hostname from the public `/api/docs` response.

## Changes made to monitoring and alerting

Changes made before the incident (2026-12-01 and the morning of 2026-12-02):

1. **Created 8 alert rules** (Grafana folder "JWT Pizza Alerts", group `jwt-pizza-service`, evaluated every minute):

   | Alert | Query | Fires when | Severity |
   | --- | --- | --- | --- |
   | Pizza creation failures | `sum(increase(pizza_failures_total[5m]))` | > 0 | critical |
   | Pizza Factory latency high | `max_over_time(pizza_latency_milliseconds[5m])` | > 2000 ms | critical |
   | Server errors in logs | `count_over_time({component="jwt-pizza-service", level="error"} !~ "statusCode":4xx [5m])` | > 0 | critical |
   | Endpoint latency high | latest `http_request_latency_milliseconds` (values under 30 s old) | > 1000 ms for 2 min | warning |
   | Service down or no traffic | `sum(rate(http_requests_total[5m]))` | ~0 or no data for 5 min | critical |
   | No pizzas sold | `sum(increase(pizzas_sold_total[15m]))` | < 1 for 5 min | warning |
   | CPU usage high | `cpu_usage_percent` | > 80% for 5 min | warning |
   | Memory usage high | `memory_usage_percent` | > 80% for 5 min | warning |

2. **Connected alerts to Grafana OnCall.** Created the `jwt-pizza` Grafana Alerting integration and escalation chain, and renamed the contact point to `jwt-pizza-oncall`. Notifications: SMS, then a phone call after 5 minutes; the escalation chain notifies again after 15 minutes.
3. **Fixed a false alarm in "Endpoint latency high".** Latency is only reported for endpoints that received requests, and Prometheus keeps showing the last value for several minutes. One slow request (6.6 s) therefore looked like sustained slowness. The rule now only counts values reported in the last 30 seconds.
4. **Fixed a false alarm in "Server errors in logs".** The service logs every handled error at `level="error"`, including 4xx client errors such as failed logins. The rule now ignores log lines with a 4xx status code.
5. **Disabled the deliberate failing-order loop** (22 pizzas every 5 minutes) in `generatePizzaTraffic.sh`, so simulated failures would not be confused with the chaos.
6. **Added two log panels to the JWT Pizza Service dashboard:** "Pizza Factory errors" (`{component="jwt-pizza-service", type="factory", level="error"}`) and "Unhandled errors (excluding 4xx)". The Pizza Factory errors panel is where the chaos response and its `reportUrl` were found during the incident.

Changes made after the incident:

- None to the alert rules. Both "Pizza creation failures" and "Server errors in logs" fired within 22 seconds of the first failed order, so the existing alerts caught this failure. Follow-up improvements are listed under Action items.
