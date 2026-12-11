# Barcode scanner

A small live-camera barcode scanner page. It opens from a Google Apps Script web app,
reads one barcode with Chrome's built-in barcode reader, and sends the number back to
the app address it was given. It only accepts Google Apps Script web app addresses
to return to. It stores nothing and sends nothing anywhere else.

## App launcher

`test-app/` is a small installable launcher for the family meal app's test link. Installed
from Chrome, it shows the app icon without Chrome's badge and opens the app's Google
address. It holds only the icon and that address. `icons/` holds the app icon.
