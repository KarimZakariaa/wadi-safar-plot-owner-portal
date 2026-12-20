# Wadi Safar plot owner portal: HTML prototype

Open `index.html` in a browser for the web portal, or `mobile.html` for the mobile app.

- Each file is self-contained: markup, styles, script and the Wadi Safar logo are inside it. No build step and no server are needed.
- The only outside request is the Instrument Sans font from Google Fonts. Offline, the pages fall back to the system font.
- All data is sample data held in the page. Nothing is sent or saved, attachments only record the file name, and a reload resets everything.
- The dashed "Demo:" buttons move a request through its stages (guest or contractor completes details, DC admin approves), because DC admin works in the back office.
- The live dashboard adds a simulated entry or exit every few seconds. Use "Pause live feed" to stop it.

This is a clickable prototype for agreeing the scope and the experience. It is not connected to the VESA back office.
