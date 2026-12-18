# materix-signal-ledger
Materix's Performance over Time, Hashed for Security and Trustworthyness.


## Verifying (for buyers and auditors)

Materix provides an export: one `YYYY-MM-DD.jsonl` file per day, containing the
exact lines that were hashed (`npm run ledger -w packages/api -- export <dir>`).

Check it against this repo:

```
npm run ledger -w packages/api -- verify <dir> <owner>/materix-signal-ledger
```

Or check one day by hand:

```
sha256sum < 2026-12-17.jsonl     # must equal day_sha256 in days/2026/2026-12-17.json
```

Then confirm in this repo's commit history that each day's file was first committed
the day after that date.

Materix can also re-check its own database against the stored ledger at any time:
`npm run ledger -w packages/api -- check-db`.