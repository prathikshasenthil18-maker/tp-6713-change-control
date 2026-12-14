# TP-6713 — one repo, two branches

Public fixture for SOC 2 **Change Control Verification** ([TP-6713](https://testable.atlassian.net/browse/TP-6713)).

| Branch | Scan in Testable | Gate expectation (on `main` PR history) |
|--------|------------------|----------------------------------------|
| **TP-6713-SOC1** | SOC-1 (nothing to measure) | **N/A** — not 100 / PASS |
| **TP-6713-SOC2** | SOC-2 (after step below) | Score **0** — not N/A, not 100 |

GitHub change control counts **merged PRs into `main`**, not the scan branch name.

## SOC-1

1. Confirm **no merged PRs** on `main` (GitHub → Pull requests → Closed → merged).
2. White Box scan branch **`TP-6713-SOC1`** (or `main`).
3. Gate: **Change Control Verification** → **N/A**.

## SOC-2

1. Merge **`TP-6713-SOC2` → `main`** without a non-author **Approved** review (one-time):

   ```powershell
   gh pr create --repo prathikshasenthil18-maker/tp-6713-change-control --base main --head TP-6713-SOC2 --title "TP-6713 SOC-2" --body "unreviewed QA merge"
   gh pr merge 1 --repo prathikshasenthil18-maker/tp-6713-change-control --merge
   ```

2. White Box scan **`TP-6713-SOC2`** or **`main`**.
3. Gate: **Change Control Verification** → **0**.

After the SOC-2 merge, SOC-1 on this repo will show a score (not N/A). Run SOC-1 first, or recreate the repo.