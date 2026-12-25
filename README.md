# LogSentinel-CLI

Raw logs are noisy. LogSentinel turns Nginx/Apache logs or Wireshark CSV exports into a
short, ranked list of alerts, each with **why it fired** and **how it could be wrong**.
Python 3.10+, no dependencies.

## Quick start

```bash
python3 -m logsentinel samples/access.log -o reports
python3 -m logsentinel samples/capture.csv --sensitivity high
python3 -m logsentinel access.log --allow 10.0.0.5
python3 -m unittest discover -s tests -v
```

Exit codes: `0` no alerts, `1` alerts found, `2` input/output error.

## Example output

```text
LogSentinel | access.log | sensitivity=medium
parsed=203 skipped=0 alerts=7 ips=6

SEVERITY  SCORE  IP               RULE                  COUNT
CRITICAL     90  198.51.100.20    Brute Force           12
CRITICAL     90  203.0.113.30     SQL Injection         2
HIGH         80  203.0.113.40     XSS                   1
HIGH         70  203.0.113.50     Path Traversal        1
MEDIUM       50  198.51.100.10    Path Scanning         15
MEDIUM       45  198.51.100.10    Sensitive Path Probe  1
MEDIUM       40  203.0.113.60     Rate Anomaly          130
```

## Rules and thresholds (per 60 s, per IP)

| Rule | low / medium / high |
|---|---|
| Path Scanning (distinct 404 paths) | 20 / 10 / 5 |
| Brute Force (failed login POSTs) | 15 / 8 / 4 |
| Rate Anomaly (requests, and × median of other IPs) | 200 (10×) / 100 (5×) / 40 (3×) |
| SQLi, XSS, Path Traversal, sensitive paths | any match |

## Ranking

The score is a heuristic, not a probability. Evidence that the attack may have worked
(2xx on an injection, a successful login after failures, 200 on a sensitive file) ranks
above volume alone.

## False Positives & Limitations

- A 2xx response does not prove exploitation; many apps return 200 for rejected input.
- Apps that return 200 on a failed login (e.g. WordPress) evade the Brute Force rule.
- POST bodies and headers other than User-Agent are not inspected.
- Regex rules can be bypassed by obfuscation and can match legitimate text.
- Distributed or slow attacks stay under per-IP thresholds.
- Behind a proxy or CDN, the logged IP may not be the real client.
- Wireshark input needs readable HTTP (not encrypted HTTPS). It has no status codes, so
  Path Scanning is skipped and every login POST counts as an attempt.
- The whole file is loaded into memory; very large logs need splitting.
- Reports contain raw request data (possibly tokens). Redact before sharing.
- This is a triage aid, not an IDS or WAF. Analyse only logs you are authorised to read.
