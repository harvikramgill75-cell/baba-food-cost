BABA FOOD COST MANAGER — iPHONE WEB APP

Included files
- index.html: the app
- manifest.webmanifest and sw.js: install/offline support when served over HTTPS

DATA AND PRIVACY
- App records are stored in browser localStorage on the device where the app is used.
- No app data is sent to a cloud database by this app.
- Export a JSON backup regularly. Browser data can be cleared by iOS, so backups matter.
- This package includes the menu and ingredient master from the supplied BABA_Food_Cost_Calculator.xlsx. The workbook's Saved Recipe Database was empty in that source file; saved recipes from a separate Excel copy are not included. You can rebuild/import them in the app.

INSTALL ON IPHONE
1. Host the folder on a static HTTPS host (for example, a free static site host). The hosting serves only the app files; your recipes and prices remain in local browser storage.
2. Open the HTTPS site in Safari on iPhone.
3. Tap Share, then Add to Home Screen, then Add.
4. Launch BABA Cost from the Home Screen.
5. Use Settings & Backup > Export backup regularly.

This is a first working PWA prototype, not an App Store-signed native iOS app.
