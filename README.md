# VERMiet-es – Downloads

Offizielle, digital signierte Installationsdateien von **VERMiet-es**. VERMiet-es ist eine Windows-Software für private Vermieterinnen und Vermieter. Sie verwaltet Objekte, Mieter und Zahlungen, erstellt Nebenkostenabrechnungen und bereitet die Anlage V vor.

Herausgeber: Marco Winter (Einzelunternehmer) · VERMiet-es ist ein Produkt von Wiker Tools.

Websites: [www.vermiet-es.de](https://www.vermiet-es.de) · [www.wiker-tools.de](https://www.wiker-tools.de)

> Dieses Repository enthält **keinen Quellcode**. Es stellt nur die Installationsdateien der veröffentlichten Versionen zum manuellen Download bereit.

## Download oder Update?

| Sie möchten … | So geht es |
|---|---|
| VERMiet-es **kennenlernen** (Demo) oder **neu installieren** (erster PC, neuer PC, Neuinstallation) | Installer hier unter **[Releases](https://github.com/Wiker-Tools/vermiet-es-releases/releases/latest)** herunterladen. Demo und Kaufversion sind dieselbe Datei. |
| eine **bestehende, lizenzierte Installation aktualisieren** | im Programm unter **Einstellungen → Lizenzen → Updates → „Nach Updates suchen“**. Updates kommen über den VERMiet-es-Lizenzserver, **nicht über GitHub**. |

## Download

| Datei | Zweck |
|---|---|
| `Vermiet-es.de-Setup-<Version>.exe` | Installer für Windows 11 (64 Bit) – Demo und Kaufversion |

Zu jedem Release stehen in den Release-Notizen die Dateigröße, die **SHA-256-Prüfsumme** und die Angaben zur digitalen Signatur.

## Systemvoraussetzungen

- **Windows 11, 64 Bit.** Kein macOS, kein Linux, kein 32-Bit-Windows.
- Internetverbindung für Download, Aktivierung, Freigabe und Updates sowie mindestens alle 30 Tage für die Online-Prüfung der Lizenz.
- Freier Speicherplatz für die Datensicherung, die VERMiet-es vor jedem Update anlegt.
- Administratorrechte nur einmalig, wenn die Lizenz für alle Windows-Benutzerkonten des PCs eingerichtet werden soll.
- Ein Sicherheitschip (TPM) ist nicht erforderlich.

## Installation

1. Installer aus den **[Releases](https://github.com/Wiker-Tools/vermiet-es-releases/releases/latest)** herunterladen.
2. Empfohlen: Echtheit prüfen (siehe unten).
3. Installer starten. Als Installationsart **„Nur für mich“** wählen; dafür sind keine Administratorrechte nötig.
4. Bei einer bestehenden Installation den vorhandenen Programmordner beibehalten. Ihre Daten bleiben erhalten.

## Demo-Modus

- Ohne Lizenzschlüssel startet VERMiet-es im **Demo-Modus mit Musterdaten**. Die Demo ist kostenlos und **zeitlich nicht begrenzt**.
- In der Demo lernen Sie die Software anhand der Musterdaten kennen. Eigene Objekte und Mieter legen Sie in der Kaufversion an; einige Funktionen sind in der Demo begrenzt, PDFs tragen einen Demo-Hinweis.
- Für die Kaufversion installieren Sie nichts neu: Sie aktivieren einfach Ihren Lizenzschlüssel.

## Lizenz und Aktivierung

- Den **Lizenzschlüssel** erhalten Sie nach dem Kauf per E-Mail mit der Kaufbestätigung. Er beginnt mit „VE-“; auf den Bestellseiten heißt er „Code“.
- Aktivierung im Programm unter **Einstellungen → Lizenzen → „Lizenz aktivieren“**: Schlüssel eingeben und **„Online aktivieren“** wählen. Die Aktivierung erfolgt einmalig online und bindet die Lizenz an diesen PC.
- Ein Lizenzschlüssel gilt für **einen PC**. Für einen PC-Wechsel geben Sie die Lizenz im Programm frei und aktivieren sie auf dem neuen PC.
- VERMiet-es prüft die Lizenz etwa **alle 14 Tage** online. Nach jeder erfolgreichen Prüfung ist das Programm bis zu **30 Tage ohne Internet** voll nutzbar. Danach können Sie Ihre Daten weiter lesen, sichern und exportieren, bis die nächste Prüfung gelingt.
- Bitte veröffentlichen Sie Ihren Lizenzschlüssel nie, auch nicht in Anfragen, Screenshots oder auf GitHub.

## Updates

- Updates erhalten Sie **ausschließlich im Programm**: **Einstellungen → Lizenzen → Updates → „Nach Updates suchen“**, solange der Update-Zeitraum Ihrer Lizenz läuft.
- Bereitgestellt werden sie über den **VERMiet-es-Lizenzserver**; die Update-Datei lädt das Programm über eine kurzlebige Adresse beim Speicherdienst **Cloudflare R2**.
- Übertragen werden dabei nur Lizenz-, Geräte- und Verbindungsangaben und die installierte Version, **keine Mieter- oder Objektdaten**.
- Vor einem Update legt VERMiet-es automatisch eine vollständige Datensicherung an. Ihre Daten und Ihre Freischaltung bleiben erhalten.
- **GitHub dient nur dem manuellen Download.** Die Releases in diesem Repository werden nicht für Updates verwendet.

## Echtheit prüfen

In Windows PowerShell im Download-Ordner (Dateinamen an die Version anpassen):

```powershell
Get-FileHash .\Vermiet-es.de-Setup-2.5.3.exe -Algorithm SHA256
Get-AuthenticodeSignature .\Vermiet-es.de-Setup-2.5.3.exe
```

- Die Prüfsumme muss mit der Angabe in den Release-Notizen übereinstimmen.
- Die Signatur muss den Status **Valid** haben und für **„Marco Winter“** ausgestellt sein (Aussteller: Sectigo Public Code Signing CA R36).

Weicht etwas ab, starten Sie die Datei bitte nicht und wenden Sie sich an den Support.

## Daten

Ihre Mieter-, Abrechnungs- und Verwaltungsdaten bleiben **lokal auf Ihrem PC**. Datensicherungen speichern Sie an einem Ort Ihrer Wahl. Beim Download über diese Seite verarbeitet GitHub Ihre Verbindungsdaten nach den Datenschutzbestimmungen von GitHub.

## Hinweise

- Die Anlage-V-Funktionen dienen der **Vorbereitung** und ersetzen keine Steuerberatung.
- Vorlagen und Schreiben sind **Muster** und vor der Verwendung zu prüfen.

## Support und Rechtliches

- Support: **support@vermiet-es.de** – bitte keine Anfragen über GitHub.
- [Impressum](https://www.vermiet-es.de/impressum) · [Datenschutz](https://www.vermiet-es.de/datenschutz) · [AGB](https://www.vermiet-es.de/agb) · [Lizenzbedingungen](https://www.vermiet-es.de/lizenzbedingungen) · [Widerrufsbelehrung](https://www.vermiet-es.de/widerruf)

VERMiet-es ist proprietäre Software. Die Nutzung der Kaufversion richtet sich nach den AGB und Lizenzbedingungen. Alle Rechte vorbehalten.
