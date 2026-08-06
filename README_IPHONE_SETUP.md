# CCBC Bullpen Tracker — iPhone Setup

## What players record

Each pitch can include:

- pitch type
- optional velocity
- intended target
- actual location
- optional feel score
- optional note

The app automatically grades:

- **Target Hit:** actual location matches the intended 5×5 cell.
- **Competitive Miss:** actual location is within one grid cell of the target.
- **Noncompetitive Miss:** actual location is more than one grid cell away.

Players also record readiness, soreness, planned intent, post-session RPE and session notes.

## How to distribute it

This folder is a small progressive web app. For the best iPhone experience, host the entire folder on an HTTPS website.

Common options include a team website, GitHub Pages, Cloudflare Pages, or another static website host. Upload every file in this folder together.

After it is hosted:

1. Send players the link.
2. Players open the link in **Safari**.
3. Tap **Share**.
4. Choose **Add to Home Screen**.
5. Open the installed Bullpen Tracker icon.

The app works offline after the first successful load. Each phone stores its own data locally.

## Player workflow

1. Open **Setup** and enter the session information.
2. Tap **Start / update session**.
3. For every pitch:
   - choose the pitch type;
   - enter velocity if available;
   - tap the intended target;
   - tap the actual location;
   - tap **Save pitch**.
4. Open **Export** after the bullpen.
5. Enter post-session RPE, soreness and notes.
6. Tap **Save finish details**.
7. Tap **Share CSV** and send the file to the coaching staff.

## Coach workflow

1. Save every received CSV in a dated Google Drive folder.
2. Open the CSV.
3. Copy the data rows beneath the header.
4. Paste them into `Raw_Data!A4` in the coach workbook.
5. Never paste the same CSV twice; Session ID identifies each bullpen.
6. Add each player’s exact name to `Settings!A4:A53`.
7. Use the Dashboard filters to view a pitcher, date range, session type or pitch type.

## Backups

Players should occasionally tap **Backup all data** and save the JSON file. A JSON backup can restore every saved session on that phone.

Deleting Safari website data, removing the hosted site’s stored data, or resetting the app can erase local sessions. The CSV files already sent to staff are unaffected.
