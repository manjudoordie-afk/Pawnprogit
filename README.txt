# PawnPro — Free Offline-First Starter

## Included
- Gold and silver pawn tickets
- Customer and phone details
- Gold/silver purity and weight fields
- Daily interest: principal × daily rate × days
- Monthly interest: principal × monthly rate × CEILING(days ÷ 30)
- Payment ledger with separate principal and interest payments
- Staff profiles on the same device
- English/Tamil interface toggle
- Print ticket, export CSV, JSON backup and restore
- Local browser storage and offline cache

## Run locally on a computer
1. Unzip this folder.
2. Open `index.html` in a modern browser.
3. Start entering records. Use Backup regularly.

## Install on Android/iPhone
A PWA must be served from a secure HTTPS address for installation and offline service-worker support.
1. Publish these files to a free HTTPS static host (for example, a GitHub Pages site).
2. Open the HTTPS site once while online.
3. Android: browser menu → Install app / Add to Home screen.
4. iPhone: Safari Share → Add to Home Screen.
5. Open it once online, then it can work offline after the files are cached.

The app itself uses no paid API and does not send records to a server. Each browser/device has its own separate local records. Export a JSON backup from one device and restore it on another to transfer records manually. There is no automatic multi-device sync.

## Important limitations
- This is a starter app, not a certified pawnshop accounting or statutory-compliance system.
- Staff profiles are labels, not secure accounts or PIN-protected permissions. Anyone with access to the device/browser profile may see its records.
- Monthly interest charges one full 30-day block for any started block. Confirm this policy and applicable local rules before using real customer transactions.
- Interest is a fixed estimate based on the ticket's entered duration; it does not automatically accrue with the passage of time.
- Keep backups in a secure location. Clearing browser data can erase local records.
