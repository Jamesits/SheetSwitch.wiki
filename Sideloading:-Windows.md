Installation:

1. Set up a SMB share on your PC, for example, `\\localhost\office-addins`
2. Put `manifest.xml` in your SMB share (e.g. `\\localhost\office-addins\sheetswitch.xml`)
3. Excel -> File -> Options -> Trust Center -> Trust Center Settings -> Trusted Add-in Catalogs -> Catalog Url: `\\localhost\office-addins`, click Add catalog, OK
4. Relaunch Excel
5. Excel -> Insert -> My Add-ins -> Shared Folder -> SheetSwitch, click Add

Upgrade metadata:

1. Download the new `manifest.xml` to the SMB share
2. Open Excel -> Insert -> My Add-ins -> Shared Folder, Click Refresh on the top right, then select SheetSwitch and click Add again