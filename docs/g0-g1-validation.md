# G0/G1 compatibility validation

Record the donor baseline and observed development checks for AGOS-platform.

```mermaid
flowchart LR
  Baseline --> Correction --> Tests --> Wheel --> Host
```

| Check | Outcome |
| --- | --- |
| Original 8c42803217a677da0523cc7b64c1027b06d3ebe4 install with Django 5.2.19 | FAIL: declared Django <5.2 |
| Approved ADR history | Reconciled from 76591bd into dev-ai |
| Python 3.14.4 / Django 5.2.19 editable install | PASS |
| pip check | PASS |
| manage.py check and makemigrations --check --dry-run | PASS |
| Original regression suite | 45 passed |
| python -m build | PASS: wheel and sdist 0.1.1 |
| Independent wheel host | PASS: checks, migrations, explicit grants and ASGI mount |
| SQLite upgrade from historical channels 0001 to current migrations | PASS: canonical allow/deny grants preserved |
| PostgreSQL runtime validation | BLOCKED: no local server available |
| Docker image rebuild | NOT RUN |

These checks validate the compatibility increment, not production security or the full AS-001 acceptance gate. No external provider operations were enabled.

## Next

Complete the outstanding database and image validation and continue the transport-independent core under the AGOS-platform integration plan.
