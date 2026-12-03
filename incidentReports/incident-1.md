# Incident: YYYY-MM-DD HH-mm-ss

## Summary

Between the hour of 15:57 and 16:17 UTC on 12/03/26, all users encountered a failure to place a pizza order. The event was triggered by the activation of chaos mode at the JWT Pizza Factory at 9:57.

The Pizza Factory failed to fulfil orders during chaos mode. The event was detected by our Grafana alert system. The team started working on the event by debugging the network requests. This medium severity incident affected 100% of users.

## Detection

This incident was detected when the number of pizza creation failures exceeded the acceptable threshold. Our team was notified by email and began working on a solution after 14 minutes.

## Impact

For 20 minutes between 15:57 UTC and 16:17 UTC on 12/03/26, Pizza orders would fail at the Pizza Factory.

This incident affected 100% of users, who experienced errors upon sending.

## Timeline

All times are UTC.

- _15:58_ - Grafana dashboard detects an increase in pizza creation failures above acceptable threshold
- _15:59_ - Grafana activates pizza failure alert and sends email notification to team
- _16:10_ - Team begins to investigate failure
- _16:16_ - Team locates the solution in the network API calls and defuses chaos mode
- _16:19_ - Grafana reports pizza creation failure rate normal

## Response

After receiving an email at 15:59 UTC, Josh Brown came online at 16:10 UTC.

## Root cause

JWT Pizza Factory activated chaos mode which caused all pizza requests to fail.

## Resolution

Upon location and navigation to the URL contained in the API responses received from JWT Pizza Factory, chaos mode was deactivated and pizzas orders were processed successfully.

## Prevention

There is no precedent for this issue.

## Action items

1. Avoid activating chaos mode on JWT Pizza Factory
