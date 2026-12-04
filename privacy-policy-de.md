# NZB Mule – Datenschutzerklärung

Stand: 4. Dezember 2026

NZB Mule verarbeitet von dir geöffnete NZBLNK-Links und NZB-Dateien und verbindet sich mit den von dir eingerichteten Downloadprogrammen. Die App hostet und liefert keine herunterladbaren Inhalte.

## Lokale Speicherung

Zugangsdaten für Downloadprogramme liegen im Schlüsselbund des Geräts. Auf beiden Plattformen werden dort auch Provider- und Easynews-Zugangsdaten sowie die Suchkonfiguration gespeichert. Einstellungen, ein lokaler Fingerabdruck zur Erkennung einer bereits eingerichteten Downloader-Verbindung und macOS-Berechtigungsverweise auf einen Exportordner werden lokal gespeichert. Bei einer neuen Downloader-Verbindung liest NZB Mule die Usenet-Servereinstellungen aus und speichert ein verfügbares Passwort lokal. Maskiert die API das Passwort, fragt die App es einmalig ab. Noch nicht versendete Importe und Suchfortschritt bleiben im Arbeitsspeicher. Exportierte NZBs oder ZIPs bleiben am gewählten Speicherort und können Titel, Artikelkennungen und ein Archivpasswort enthalten.

## Verbindungen zu eingerichteten Diensten

Beim Auflösen eines NZBLNK wird dessen Suchheader an die aktivierten Suchdienste gesendet. Auf beiden Plattformen stehen NZBIndex, NZBKing, Binsearch, Easynews und die direkte Providersuche zur Verfügung. Bei aktiviertem Easynews werden dessen Zugangsdaten übertragen. Die direkte Providersuche meldet sich beim eingerichteten Usenet-Server an und ruft Artikelköpfe für die angegebenen Newsgroups und den Datumsbereich ab. Kontaktierte Dienste erhalten übliche Verbindungsdaten einschließlich deiner IP-Adresse; für sie gelten ihre eigenen Datenschutzbestimmungen.

Mit Senden werden die NZB und, soweit unterstützt, Titel, Kategorie, Priorität und Archivpasswort an das ausgewählte Downloadprogramm übermittelt. Erweiterte Ziele können mehrere eingerichtete Downloadprogramme oder Synology Download Station ansprechen oder Dateien im ausgewählten Ordner speichern. Optionale Exporteinstellungen können das Passwort in den Dateinamen oder die Zwischenablage übernehmen und ältere NZB-Dateien im gewählten Exportordner löschen.

NZB Mule betreibt keinen zentralen Konto- oder Erfassungsserver und enthält keine Werbe-, Tracking- oder Analyse-SDKs. Eingerichtete Dienste erhalten die für die angeforderte Aktion notwendigen Daten.

## Berechtigungen und Mitteilungen

Dateizugriff dient Importen und ausgewählten Exporten. Für optionale lokale Downloadmitteilungen kann macOS eine Berechtigung erfragen. Mitteilungen können Auftragsname, Kategorie, Größe, Status, Downloadprogramm und einen erreichbaren Zielpfad enthalten. Der Start bei der Anmeldung ist optional. Unter iOS dient die Kamera dem lokalen Scannen von QR-Codes für die Downloader-Konfiguration; Bilder werden nicht an einen NZB-Mule-Server gesendet.

## Deine Möglichkeiten

Du kannst Suchquellen deaktivieren, gespeicherte Verbindungen entfernen, Mitteilungen und Anmeldestart ausschalten und Dateizugriffe in den Systemeinstellungen entziehen. Lokale App-Daten löschen entfernt auf beiden Plattformen gespeicherte Verbindungen und Suchkonfiguration sowie unter macOS Berechtigungsverweise auf Exportordner. Exportierte Dateien und Daten bei Downloadprogrammen oder Diensten werden dadurch nicht gelöscht. Bei aktivierter Passwortkopie muss die Zwischenablage separat geleert werden. Nicht versendete Importe lassen sich in der App verwerfen.

## Kontakt

Datenschutzfragen: [info@emudev.de](mailto:info@emudev.de).
