# 495 Lodge Bar Till

Cash-only bar till for the lodge. It runs in Chrome on an Android phone and emails a report at the end of each night.

## Where things are

- **Live app:** https://projectdarksidedevelopments-wq.github.io/lodge-till/
- **GitHub repository:** https://github.com/projectdarksidedevelopments-wq/lodge-till
  (GitHub Pages: Settings > Pages > Deploy from branch `main`, `/ (root)`)
- **This folder:** C:\Users\croft_zvh2rhe\Projects\lodge-till

## Files

| File | Purpose |
|---|---|
| index.html | The whole app: till, Tonight report, Stock used, Prices, Settings |
| sw.js | Lets the app open offline (bump the cache name `lodge-till-vN` when you change files) |
| manifest.json, icon.svg | Home-screen icon and app name |
| ISRG_Root_X1.crt | Let's Encrypt root certificate, installed on the Moto C Plus (Android 7.0 lacks it) |

## How the app works

- **Till:** tap items, then Take cash, then Complete sale. Food is listed first.
- **Tonight:** shows takings, items sold and the cash count (float and counted).
  - **Send report** emails croftjason@yahoo.co.uk through Web3Forms. No email app is needed.
  - **Void last sale** removes the last sale. The void is listed on the report.
  - **End session** saves the night to history and starts a fresh till.
- **Stock used:** shows what was used tonight and a running total. Reset it at restock or month end.
- **Prices:** edit prices, names and units, or hide and add items. Old sales keep the price they were sold at, and every change is logged.
- **Settings:** bar name, report email, report key, the cash count switch, and Backup/Restore.

All sales are stored on the phone only. Use **Save backup** in Settings now and then.

## Report emails (Web3Forms)

- Free plan: 250 sends a month. The CSV arrives as text in the email body because the free plan has no attachments.
- The access key is in index.html (`w3key`) and in the app's Settings.
- Sends only work from a browser page. Web3Forms blocks script or command-line tests.

## Updating the app

1. Edit index.html in this folder (and bump the cache name in sw.js).
2. Commit and push:
   ```
   git add -A
   git commit -m "describe change"
   git push
   ```
3. GitHub Pages republishes in about a minute. Reload the app on the phone.

## Phone setup notes (Moto C Plus, Android 7.0)

- ISRG Root X1 is installed as a user certificate so Chrome trusts github.io.
- **Meg's kiosk (Fully Kiosk Browser) is disabled, not deleted.** To restore it, run this on the laptop with the phone connected by USB:
  ```
  adb shell pm enable de.ozerov.fully
  ```
  adb is at C:\Users\croft_zvh2rhe\AppData\Local\Android\platform-tools\adb.exe
- Google accounts were removed from the phone.
- Gmail was re-enabled, but adding Yahoo to it failed on this phone. Use **Send report** instead.
