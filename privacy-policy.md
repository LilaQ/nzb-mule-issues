# NZB Mule Privacy Policy

Updated: 4 December 2026

NZB Mule handles NZBLNK links and NZB files you open and connects to the download clients you configure. It does not host or supply downloadable content.

## Local storage

Downloader credentials are stored in the device Keychain. Provider and Easynews credentials and search configuration are also stored in the Keychain on both platforms. App preferences, a local fingerprint identifying an already configured downloader connection, and macOS permission bookmarks for a selected export folder are stored locally. On a newly connected downloader, NZB Mule reads its Usenet-server settings and stores an available password locally; if the API masks it, the app asks you to enter it once. Pending imports and search progress are held in memory. Exported NZBs or ZIPs remain in the destination you choose and can contain titles, article identifiers and an archive password.

## Connections you configure

NZBLNK resolution sends its search header to the enabled search services. Both platforms support NZBIndex, NZBKing, Binsearch, Easynews and direct provider search. Easynews receives its account credentials when enabled. Direct provider search authenticates with your configured Usenet server and requests article headers for the supplied newsgroups and upload date range. Each contacted service receives normal network connection information, including your IP address, and applies its own privacy terms.

Choosing Send transmits the NZB and selected title, category, priority and archive password, where supported, to the selected downloader. Advanced targets can send to multiple configured downloaders or Synology Download Station, or save to your selected folder. Optional export settings can place the archive password in the filename or clipboard and delete older NZB files in the selected export folder.

NZB Mule does not operate a central account or collection server and includes no advertising, tracking or analytics SDK. Your configured services receive the data necessary for the actions you request.

## Permissions and notifications

File access is used for imports and user-selected exports. macOS can request notification permission for optional local download notifications. These can contain the job name, category, size, status, downloader and a reachable destination path. Login startup is optional. On iOS, camera access is used for local QR-code scanning of downloader configuration; images are not sent to an NZB Mule server.

## Your choices

You can disable search sources, remove saved connections, turn off notifications and login startup, and revoke file access in system settings. Clear Local App Data removes saved connections and search configuration on both platforms, plus export-folder permission bookmarks on macOS. It does not delete files you exported or data held by a downloader or external service. Clear the clipboard separately if you enabled password copying. Unsent imports can be discarded in the app.

## Contact

For privacy questions, contact [info@emudev.de](mailto:info@emudev.de).
