# VERMiet-es – Downloads

Offizielle, digital signierte Installationsdateien von **VERMiet-es**. VERMiet-es ist eine Software für Windows und Mac für private Vermieterinnen und Vermieter. Sie verwaltet Objekte, Mieter und Zahlungen, erstellt Nebenkostenabrechnungen und bereitet die Anlage V vor.

Herausgeber: Marco Winter (Einzelunternehmer) · VERMiet-es ist ein Produkt von Wiker Tools.

Websites: [www.vermiet-es.de](https://www.vermiet-es.de) · [www.wiker-tools.de](https://www.wiker-tools.de)

> Dieses Repository enthält **keinen Quellcode**. Es stellt nur die Installationsdateien der veröffentlichten Versionen zum manuellen Download bereit.

## Download oder Update?

| Sie möchten … | So geht es |
|---|---|
| VERMiet-es **kennenlernen** (Demo) oder **neu installieren** (erstes Gerät, neues Gerät, Neuinstallation) | Installationsdatei für Windows oder Mac hier unter **[Releases](https://github.com/Wiker-Tools/vermiet-es-releases/releases/latest)** herunterladen. Demo und Kaufversion sind je System dieselbe Datei. |
| eine **bestehende, lizenzierte Installation aktualisieren (Windows)** | im Programm unter **Einstellungen → Lizenzen → Updates → „Nach Updates suchen“**. Updates kommen über den VERMiet-es-Lizenzserver, **nicht über GitHub**. |
| eine **bestehende Installation aktualisieren (Mac)** | Neue DMG über [Hilfe & Downloads](https://www.vermiet-es.de/hilfe-downloads) laden und die App im Ordner „Programme“ ersetzen. Vorher in VERMiet-es selbst eine Sicherung speichern. |

## Download

| Datei | Zweck |
|---|---|
| `Vermiet-es.de-Setup-<Version>.exe` | Installer für Windows 11 (64 Bit) – Demo und Kaufversion |
| `Vermiet-es.de-<Version>-arm64.dmg` | Ausgabe für Mac mit Apple-Chip – Demo und Kaufversion |

Aktuelle Version: **2.5.4** für Windows und Mac. Zu jedem Release stehen in den Release-Notizen die Dateigröße, die **SHA-256-Prüfsumme** und die Angaben zur digitalen Signatur.

**Benutzerhandbuch 5.0.4** für Version 2.5.4 (PDF): [Deutsch](https://irp.cdn-website.com/c5a8ccf6/files/uploaded/VERMiet-es_Benutzerhandbuch_DE_2.5.4_HB-5.0.4.pdf) · [English](https://irp.cdn-website.com/c5a8ccf6/files/uploaded/VERMiet-es_User_Manual_EN_2.5.4_HB-5.0.4.pdf)

## Systemvoraussetzungen

- **Windows:** Windows 11, 64 Bit. Kein 32-Bit-Windows.
- **Mac:** Apple-Chip (M1 oder neuer) mit macOS 27 oder neuer. Keine Intel-Macs.
- Kein Linux.
- Internetverbindung für Download, Aktivierung, Freigabe und Updates sowie mindestens alle 30 Tage für die Online-Prüfung der Lizenz.
- Freier Speicherplatz für die Datensicherung, die VERMiet-es unter Windows vor jedem Update aus dem Programm anlegt.
- Windows: Administratorrechte nur einmalig, wenn die Lizenz für alle Windows-Benutzerkonten des PCs eingerichtet werden soll.
- Windows: Ein Sicherheitschip (TPM) ist nicht erforderlich.

## Installation

**Windows**

1. Installer aus den **[Releases](https://github.com/Wiker-Tools/vermiet-es-releases/releases/latest)** herunterladen.
2. Empfohlen: Echtheit prüfen (siehe unten).
3. Installer starten. Als Installationsart **„Nur für mich“** wählen; dafür sind keine Administratorrechte nötig.
4. Bei einer bestehenden Installation den vorhandenen Programmordner beibehalten. Ihre Daten bleiben erhalten.

**Mac**

1. DMG aus den Releases herunterladen und öffnen.
2. „Vermiet-es.de“ in den Ordner „Programme“ ziehen und das Laufwerk auswerfen.
3. VERMiet-es aus „Programme“ starten und die Rückfrage von macOS bestätigen.

## Demo-Modus

- Ohne Lizenzschlüssel startet VERMiet-es im **Demo-Modus mit Musterdaten**. Die Demo ist kostenlos und **zeitlich nicht begrenzt**.
- In der Demo lernen Sie die Software anhand der Musterdaten kennen. Eigene Objekte und Mieter legen Sie in der Kaufversion an; einige Funktionen sind in der Demo begrenzt, PDFs tragen einen Demo-Hinweis.
- Für die Kaufversion installieren Sie nichts neu: Sie aktivieren einfach Ihren Lizenzschlüssel. **Dabei werden die Demodaten einschließlich Ihrer eigenen Einträge aus dem Demobetrieb gelöscht.** Erfassen Sie echte Daten erst nach der Aktivierung.

## Lizenz und Aktivierung

- Den **Lizenzschlüssel** erhalten Sie nach dem Kauf per E-Mail mit der Kaufbestätigung. Er beginnt mit „VE-“; auf den Bestellseiten heißt er „Code“.
- Aktivierung im Programm unter **Einstellungen → Lizenzen → „Lizenz aktivieren“**: Schlüssel eingeben und **„Online aktivieren“** wählen. Die Aktivierung erfolgt einmalig online und bindet die Lizenz an dieses Gerät.
- Eine Lizenz gilt für **ein aktives Gerät, Windows-PC oder Mac**. Für einen Gerätewechsel geben Sie die Lizenz auf dem bisherigen Gerät im Programm frei und aktivieren sie auf dem neuen.
- Auf dem Mac gilt die Lizenz für ein macOS-Benutzerkonto.
- VERMiet-es prüft die Lizenz etwa **alle 14 Tage** online. Nach jeder erfolgreichen Prüfung ist das Programm bis zu **30 Tage ohne Internet** voll nutzbar. Danach können Sie Ihre Daten weiter lesen, sichern und exportieren, bis die nächste Prüfung gelingt.
- Bitte veröffentlichen Sie Ihren Lizenzschlüssel nie, auch nicht in Anfragen, Screenshots oder auf GitHub.

## Updates

- **Windows:** Mit aktivierter Lizenz erhalten Sie Updates im Programm: **Einstellungen → Lizenzen → Updates → „Nach Updates suchen“**, solange der Update-Zeitraum Ihrer Lizenz läuft.
- Bereitgestellt werden die Windows-Updates über den **VERMiet-es-Lizenzserver**; die Update-Datei lädt das Programm über eine kurzlebige Adresse beim Speicherdienst **Cloudflare R2**.
- Übertragen werden dabei nur Lizenz-, Geräte- und Verbindungsangaben und die installierte Version, **keine Mieter- oder Objektdaten**.
- Vor einem Windows-Update aus dem Programm legt VERMiet-es automatisch eine vollständige Datensicherung an. Ihre Daten und Ihre Freischaltung bleiben erhalten.
- **Mac:** VERMiet-es weist auf eine neue Version hin, installiert sie aber nicht selbst. Laden Sie die DMG über [Hilfe & Downloads](https://www.vermiet-es.de/hilfe-downloads) und ersetzen Sie die App. Speichern Sie vorher selbst eine Sicherung.
- **Demo ohne Lizenz:** Neue Versionen laden Sie von Hand.
- **GitHub dient nur dem manuellen Download.** Die Updatefunktion im Programm verwendet die Releases in diesem Repository nicht.

## Echtheit prüfen

**Windows:** in Windows PowerShell im Download-Ordner (Dateinamen an die Version anpassen):

```powershell
Get-FileHash .\Vermiet-es.de-Setup-2.5.4.exe -Algorithm SHA256
Get-AuthenticodeSignature .\Vermiet-es.de-Setup-2.5.4.exe
```

**Mac:** im Programm „Terminal“

```
shasum -a 256 ~/Downloads/Vermiet-es.de-2.5.4-arm64.dmg
```

- Die Prüfsumme muss mit der Angabe in den Release-Notizen übereinstimmen.
- Windows: Die Signatur muss den Status **Valid** haben und für **„Marco Winter“** ausgestellt sein (Aussteller: Sectigo Public Code Signing CA R36).
- Mac: Die Ausgabe ist mit Apple Developer ID „Marco Winter“ signiert und von Apple notarisiert.

Weicht etwas ab, starten Sie die Datei bitte nicht und wenden Sie sich an den Support.

## Daten

Ihre Mieter-, Abrechnungs- und Verwaltungsdaten bleiben **lokal auf Ihrem Gerät**. Datensicherungen speichern Sie an einem Ort Ihrer Wahl. Beim Download über diese Seite verarbeitet GitHub Ihre Verbindungsdaten nach den Datenschutzbestimmungen von GitHub.

## Hinweise

- Die Anlage-V-Funktionen dienen der **Vorbereitung** und ersetzen keine Steuerberatung.
- Vorlagen und Schreiben sind **Muster** und vor der Verwendung zu prüfen.

## Support und Rechtliches

- Support: **support@vermiet-es.de** – bitte keine Anfragen über GitHub.
- [Impressum](https://www.vermiet-es.de/impressum) · [Datenschutz](https://www.vermiet-es.de/datenschutz) · [AGB](https://www.vermiet-es.de/agb) · [Lizenzbedingungen](https://www.vermiet-es.de/lizenzbedingungen) · [Widerrufsbelehrung](https://www.vermiet-es.de/widerruf)

VERMiet-es ist proprietäre Software. Die Nutzung der Kaufversion richtet sich nach den AGB und Lizenzbedingungen. Alle Rechte vorbehalten.
