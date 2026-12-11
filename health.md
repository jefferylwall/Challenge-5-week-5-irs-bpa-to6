# Is the endpoint answering? (part 4)

Read these from **Serving > trainer-case-selection > Metrics**, with the time range set to cover your burst (cell 11 prints when it started and ended, in UTC: right after the burst, **Last 30 mins** covers it). Hover over a point to read its value. `calls.json`, written by cell 11, keeps your twenty calls and what came back.

The endpoint is shared and its charts may not show your broken calls: `calls.json` is the record of your own failures.

| Number | Value | Unit |
|---|---|---|
| Request rate (chart: Response rate) | 0.28 | per second |
| Error rate (chart: Response error rates; add the 4XX and 5XX lines) | 0.02 (4XX 0.02 + 5XX 0.00) | per second |
| Latency P50 (chart: Latency, p50) | 21 | ms |
| Latency P99 (chart: Latency, p99) | 59 | ms |

Values read at the 14:31 UTC point, the minute that holds my burst (cell 11: 14:29:56 to 14:29:57 UTC).

Failures I caused on purpose: 3 of my 20 calls. Call 4 used a wrong token (401), call 11 left out the required field agi_amt (400), and call 17 used a 0.001-second timeout, so no answer came in time. Each returned "no score now".

Share of my unbroken calls that failed: 0% (0 of 17; cell 11 printed 0.0)

Is the endpoint answering as it should, against the limits in README.md? Write yes or no after "Verdict:".

Verdict: yes

Why: 0% of my unbroken calls failed, under the 15% limit, and P99 latency was 59 ms, far under 30,000 ms. My three broken calls failed because I broke them on purpose (wrong token, missing field, a timeout too short), so they show my get_score handling failures, not a fault in the endpoint.
