# Barcode scanner

A small live-camera barcode scanner page. It opens from a Google Apps Script web app,
reads one barcode with Chrome's built-in barcode reader, and sends the number back to
the app address it was given. It only accepts Google Apps Script web app addresses
to return to. It stores nothing and sends nothing anywhere else.

## App launchers

Small installable launchers for the family meal app. Installed from Chrome, they show the
app icon without Chrome's badge and open the app's Google address. They hold only the icon
and that address.

- `app/`: the family link (live sheet). Install page: https://tyrelniedfeldt-korsair1.github.io/barcode-scanner/app/
- `test-app/`: the test link (test copy). Install page: https://tyrelniedfeldt-korsair1.github.io/barcode-scanner/test-app/
- `icons/`: the app icon.
