# ASCEND Fitness v0.1.1
Foundation preview. No REBUILT files are included or modified.

## Deploy on GitHub Pages
1. Create a new public repository named `ascend-fitness` (not your REBUILT repository).
2. Extract this ZIP. Upload its contents, including the `art` folder, to the root of the new repository on the main branch. Ensure index.html is at the root. If uploading through the web interface, preserve the art folder structure.
3. Commit the files. In repository Settings > Pages, choose Deploy from a branch, main, / (root), and Save.
4. Open the published HTTPS URL shown in Pages. On Android Chrome, use the menu > Install app or Add to Home screen (wording varies).
5. Open the app online once before trying offline. Export a backup before updates. Keep the same URL to retain browser storage. Close all app windows and reopen after updates.

## Included
Five tabs, editable goals/units/accent/reduced motion, hydration logging and undo, weight logging, histories, IndexedDB persistence, JSON export and validated replacement import, scoped service worker and manifest. Default goals are examples. Settings water goal uses mL even in US mode. No personal data is preloaded.

## Not included
Workout engine, REBUILT exercise database, rest timer, food logging, barcode lookup, charts, achievements, onboarding wizard, original user artwork. No cloud sync. The provisional geometric artwork is bundled under art/.

## Privacy
Records stay in browser storage; hosting requests are handled by GitHub Pages. Backups contain personal records in plaintext. Clearing browser data may erase records. Different browsers/devices do not share records. Use one app window when editing records; simultaneous edits are not supported.


v0.1.1: Original artwork 7 appears on Home; all eight original photos are available in Settings. Exercise catalog included as data only. Existing database and backup identity unchanged. JavaScript syntax and archive integrity checked; browser, Android and offline behavior not tested.
