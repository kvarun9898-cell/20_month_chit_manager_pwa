# 20-Month Chit Manager PWA

## Included
- Admin PIN gate on the device
- 20-member register (editable)
- 20-month auction schedule and highest-discount recording
- Winner payout and dividend estimates
- Month-wise collection tracking
- CSV exports and full JSON backup
- Installable PWA shell and offline caching

## Run locally
Open `index.html` in a modern browser. For PWA installation and service-worker offline support, serve this folder over HTTPS or localhost.

## Publish
Upload all files to any static HTTPS host (for example, your own web hosting). Open the hosted URL on Android Chrome and choose **Install app** / **Add to Home screen**.

## Important limitations
This is a single-device, local-storage prototype. The PIN is a convenience lock, not strong security. Data is not synced to a server and can be lost if browser data is cleared. Export JSON backups regularly. For multi-device access, encrypted server storage, secure authentication, roles, audit logs and verified payment integration, a backend is required.

The calculator uses:
- Base instalment = chit value / member count
- Indicative foreman commission = chit value × configured commission %
- Indicative dividend/member = max(0, discount − commission) / member count
- Indicative winner payout = chit value − discount
- Indicative net payable = base instalment − dividend

These are configurable planning estimates, not legal advice or a substitute for the registered chit agreement. Verify Telangana registration, auction procedure, commission, security and disclosures with the competent authority / qualified professional before operating a real chit.
