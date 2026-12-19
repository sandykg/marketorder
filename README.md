# Market orders (offline)

A phone app for taking customer orders at a farmers market stall. It works with no internet once it has been opened from the Home Screen.

Customers, orders and items are stored only on the phone (in the browser's local storage). Nothing is sent to any server. Use **Backup → Save backup file** at the end of each market day.

When you change any file, bump `VERSION` in `sw.js` so phones pick up the update.
