# M10 Surftablet 🌍

Ein altes BQ Aquaris M10 FHD (10 Zoll, 2 GB RAM) wird zum schlanken Surftablet für das Heimnetz: schnell, sicher, mit möglichst wenigen Apps.

**Stand (17.11.2026):** LineageOS 15.1 läuft als Versuch, dazu Firefox (Fennec) mit uBlock Origin, F-Droid und KeePassDX. H.264-Videos laufen über den Video-Chip, Werbung ist im Browser und systemweit gesperrt. Bildschirmsperre und das Abschalten des Debuggings stehen noch aus.

## Warum LineageOS?

Die letzte Originalfirmware endet bei Android 6, dort bekommt kein Browser mehr Updates. Das inoffizielle LineageOS 15.1 (Android 8.1) ist der einzige Weg zu einem aktuellen Firefox. Der Preis: ein Build von 2021, SELinux nur im Protokollmodus, entsperrter Bootloader und ein Kernel ohne Updates. Deshalb ist das Tablet nur fürs Heimnetz gedacht, ohne Konten und ohne Bankgeschäfte.

## Was eingerichtet ist

| Bereich | Was |
|---|---|
| System | LineageOS 15.1 vom 06.09.2021, ohne Google-Dienste, 14 mitgelieferte Apps deaktiviert |
| Browser | Fennec (Firefox aus F-Droid) mit uBlock Origin, Lesezeichen für Netflix, YouTube, ARD und ZDF |
| Werbung | zusätzlich die Sperrliste [StevenBlack/hosts](https://github.com/StevenBlack/hosts) als `/system/etc/hosts` |
| Tempo | Video-Chip repariert (fehlende Herstellerbibliothek, Gerätrechte) und 768 MB zram, Dateien in [`werkzeug/`](werkzeug/) |
| Passwörter | KeePassDX |

## Pflege

- **Apps aktualisieren:** in F-Droid die Paketquellen aktualisieren; Updates für Fennec und F-Droid müssen auf Android 8 einzeln bestätigt werden.
- **Sperrliste aktualisieren** (Root-Zugriff „Nur ADB“ nötig):

  ```bash
  curl -sSfL -o hosts https://raw.githubusercontent.com/StevenBlack/hosts/master/hosts
  adb root
  adb push hosts /data/local/tmp/hosts
  adb shell "mount -o rw,remount /system && cp /data/local/tmp/hosts /system/etc/hosts && chmod 644 /system/etc/hosts && chcon u:object_r:system_file:s0 /system/etc/hosts && mount -o ro,remount /system && rm /data/local/tmp/hosts"
  ```

- **Seite funktioniert nicht:** erst uBlock für diese Seite abschalten, dann die Adresse in der Sperrliste suchen.
- **Zurück zum Original:** Der komplette Speicher ist gesichert (außerhalb des Repositorys); die Originalfirmware gibt es bei [bq-mtk/firmware_collection](https://github.com/bq-mtk/firmware_collection).

## Noch zu erledigen

1. In KeePassDX eine Datenbank mit Hauptpasswort anlegen.
2. Bildschirmsperre setzen.
3. In den Entwickleroptionen Root-Zugriff und USB-Debugging abschalten. Solange es an ist, hat jeder mit USB-Kabel vollen Zugriff.

Wie alles ermittelt, installiert, repariert und gesichert wurde (mit Quellen, Befehlen und Stolpersteinen): [docs/protokoll.md](docs/protokoll.md).
