# FinBuddy

A mobile-first personal finance ledger. The app has no server or account system: finance records are saved in the current browser's local storage on the device.

## Run locally

Serve this folder from a local web server (for example, `python3 -m http.server 8000`) and open `http://localhost:8000`. For phone testing on the same Wi-Fi, use your laptop's local network address and allow the phone to connect. Browser installation and offline behavior work best on HTTPS; GitHub Pages can host the app files for free.

## Publish with GitHub Pages

Create a GitHub repository, add these project files, then in repository Settings → Pages choose **Deploy from a branch**, select `main` and `/ (root)`, and save. After Pages provides the HTTPS site link, open it in your phone browser and use the browser's **Add to Home Screen** option.

The site source is public when the repository is public. Do not commit exported finance backups. Ledger records are kept in browser storage, not written into the repository. Export a private JSON backup regularly; restoring a backup replaces the current local ledger.

## Ledger behavior

- SBI and HDFC balances start from manually configured opening balances.
- Income, expenses, transfers, friend deposits/returns, lending/repayments and goal contributions are stored as dated entries.
- Friends' deposits increase the selected bank balance and the amount you owe that friend.
- Returns reduce both the selected bank balance and the amount owed. Over-returns and over-repayments are blocked.
- Loans are assets owed to you, not spending. Repayments are not income.
- Credit-card purchases count as spending and add to the card balance. Payments reduce the selected bank balance and the card balance without counting as spending again.
- Goal contributions earmark available cash without changing actual bank balances.
- Overview available cash subtracts friend funds and earmarked goals from recorded bank cash. Loans owed to you are shown separately.
- Money Plan uses an editable 100% monthly income split and manually recorded entries. Emergency fund tracking uses an optional essential-cost baseline and an existing savings-goal entry type.

Backups exported before credit-card tracking was added can still be restored; they will start with an empty card list. Earlier backup versions migrate into the current format when restored. Restore replaces the current device's ledger rather than merging records. Keep a backup and verify important balances against your bank statements. To correct an entry, delete it from Activity and record it again.
