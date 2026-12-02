# Changelog

Deutsche Fassung von [docs/CHANGELOG.md](../CHANGELOG.md); bei Abweichungen gilt die englische.

Versionen haben die Form YYYYMMDD.NN (Release-Datum, NN zählt die Releases des Tages). Das Release-Tag
ist v<Version>. Die Einträge nennen, was sich für Nutzer ändert. Commit-Hashes vor 20261021.01 gehören
zur privaten Historie des Maintainers. Laufzeittests je Release: `docs/test-status.json`.

## Unreleased

Keine Treiberänderung. Nicht auf Hardware gelaufen.

- Meldungen sind übersetzbar und auf Englisch und Deutsch ausgeliefert: die drei Werkzeuge und die
  pacman-Installationsmeldung lesen die Sprache aus `LANGUAGE`, `LC_ALL`, `LC_MESSAGES` oder `LANG`;
  `LC_ALL=C` ergibt Englisch. `PASS`, `FAIL`, `WARN`, die Präfixe `macbook91-facetimehd: note:` und
  `error:`, Optionen und Exit-Codes sind in jeder Sprache unverändert. Das Paket braucht zum Bauen
  jetzt `gettext`.
- Deutsche Dokumentation: `README.de.md` und `docs/de/`.

## 20261202.01 (2026-12-02)

Treiberänderung: Patch 0018 ist neu (Patches 0001-0018, derselbe Upstream-Commit c9b063a). Nicht auf
Hardware gelaufen.

- Treiber (Patch 0018): Die Kamera verschwindet nicht mehr, wenn debugfs nicht verfügbar ist (zum
  Beispiel `debugfs=off` auf der Kernel-Befehlszeile); ein Probe, der nach dem Start der Kamera
  fehlschlägt, lässt keine Wiederherstellung mehr auf freigegebenem Speicher laufen. Nicht auf
  Hardware gelaufen.
- `macbook91-facetimehd-verify`: Wenn die Kamera keinen Treiber hat, weil das Modul vor der Firmware
  gestartet ist, und wenn DKMS keinen Build für den laufenden Kernel hat, nennt die Zeile den Befehl,
  der hilft. `docs/INSTALL.md` sagt, wie du das Modul erneut lädst.
- `macbook91-facetimehd-fetch-firmware` ersetzt die Dateien in einem Schritt, damit der Treiber nie
  eine halb geschriebene Firmware liest.

## 20261124.01 (2026-11-24)

Keine Treiberänderung (derselbe Upstream-Commit c9b063a und Patches 0001-0017 wie 20261109.01). Nicht
auf Hardware gelaufen.

- `macbook91-facetimehd-verify`: Im Terminal nutzt der Bericht Symbole und Farbe, markiert Probleme in
  der ersten Spalte und wiederholt sie unter „To check:“ vor dem Ergebnis. `fetch-firmware` und
  `kernel-series` färben ihre Fehler- und Hinweiszeilen. Eine Pipe, eine Datei, `NO_COLOR` und
  `TERM=dumb` bekommen wie bisher den schlichten Text; Exit-Codes und Zeilenformate sind unverändert.
- Das README ist kürzer (etwa 90 Zeilen). Installation, Status und Lizenzen haben eigene Seiten unter
  `docs/`: `INSTALL.md`, `STATUS.md`, `LICENSING.md`. Entwicklerseiten zogen nach `docs/entwicklung/`.

## 20261109.01 (2026-11-09)

Nur Dokumentation; keine Treiberänderung (derselbe Upstream-Commit c9b063a und Patches 0001-0017 wie
20261102.01). Nicht auf Hardware gelaufen.

- README: nummerierte Installationsschritte mit der erwarteten Prüfsummen-Ausgabe, eine Prüfung nach
  der Installation, ein Abschnitt „Remove“, Nutzung mit der Ausgabe von
  `macbook91-facetimehd-verify`, die eine Modul-Option und wie du Fehler meldest.

## 20261102.01 (2026-11-02)

Keine Treiberänderung.

- Die pacman-Installationsmeldung bei einem Upgrade ist ein kurzer Hinweis: alte und neue Version, dass
  das geladene Modul beim nächsten Start oder Neuladen ersetzt wird, die Warnungen, die den DKMS-Build
  scheitern lassen, und vier Zeilen, wenn Apples Firmware fehlt. Eine Erstinstallation ist unverändert.
- `kernel-series --hook`: Die erste Zeile des Hinweises endet nicht mehr mit einem Punkt.

## 20261026.02 (2026-10-26)

Keine Treiberänderung. **Inkompatibel für Skripte:** `macbook91-facetimehd-fetch-firmware` schreibt
Hinweis und Frage auf stderr (den Hinweis schrieb es auf stdout) und endet ohne Terminal und ohne
`--yes` mit Exit-Status 2 (vorher 1); übergib in Skripten `--yes`. `tools/dev-cam-load.sh` und
`dev-cam-unload.sh` enden mit 1, wenn insmod oder rmmod fehlschlug (vorher 0).

- Jeder Befehl beantwortet `--help` und `--version`. Ein falsches Argument ist ein Aufruffehler:
  Exit-Status 2, der Fehler, eine `Usage:`- und eine `Example:`-Zeile, und bei einem knappen Verfehlen
  steht die gemeinte Option da. Strg+C und SIGTERM beenden die Werkzeuge mit `NAME: cancelled`
  (Exit 130 und 143).
- `macbook91-facetimehd-fetch-firmware` bekommt `-y/--yes`, `--no-input`, `-q/--quiet`,
  `-o/--output DIR`, `--keep DIR` und `--timeout SEC`; ein stockender Download endet nach 30 s (vorher
  gab es keine Grenze); der Fortschritt geht auf stderr, stdout bleibt leer.
- `macbook91-facetimehd-verify`: Das Berichtsformat ist unverändert; Mehrzahlen stimmen
  (`PASS (1 warning)`).
- Alle `tools/dev-*.sh` weigern sich, ohne root zu laufen, statt auf halbem Weg zu scheitern.

## 20261026.01 (2026-10-26)

Keine Treiberänderung.

- Neu: Der DKMS-Baum nennt die Kernel-Serien, auf denen der Treiber getestet ist (`TESTED-SERIES`:
  6.18 und 7.2), und ein pacman-Hook (`71-macbook91-facetimehd-series.hook`) gibt nach einer Kernel-
  oder Paket-Transaktion einen Hinweis zu jedem installierten Kernel einer anderen Serie aus. Er baut
  und blockiert nichts; DKMS baut weiter für jeden Kernel.
- Kernel 7.3: DKMS baute das Modul und es erkannte die Kamera; Aufnahme, Ausschalten im Leerlauf und
  Suspend liefen nicht, deshalb steht 7.3 nicht in der Liste.

## 20261021.01 (2026-10-21)

Erstes für ein öffentliches Repository vorbereitetes Release. Keine Änderung der Treiberlogik
(Modul-Quell-ID 949038441c655353 unverändert).

**Inkompatibel:** Das Treiberpaket hängt nicht mehr von einem Firmware-Paket ab und lädt beim Build
nichts. Starte nach der Installation einmal `sudo macbook91-facetimehd-fetch-firmware`, auf eigene
Verantwortung. Die vier Entwicklungshelfer heißen jetzt `tools/dev-*.sh`.

- `macbook91-facetimehd-fetch-firmware` verlangt ein ausdrückliches `yes`, lädt Apples Update von
  Apples Server, prüft vier festgelegte Hashes und schreibt die Firmware nach
  `/usr/lib/firmware/facetimehd/`. Die Installationsmeldung sagt das, wann immer die Firmware fehlt.
- `macbook91-facetimehd-verify` prüft die zwei Firmware-Dateien per Hash und nennt den Abruf-Befehl,
  wenn sie fehlen.
- Lizenzen: eigene Dateien GPL-3.0-or-later, die Build-Dateien des Moduls GPL-2.0-or-later, Treiber
  und Patches GPL-2.0-only (`docs/LICENSING.md`). Die dekompilierten ACPI-Auszüge sind nicht mehr im
  Repository; `docs/entwicklung/HARDWARE.md` beschreibt diese Methoden in den eigenen Worten des
  Projekts.
- `docs/entwicklung/HARDWARE.md` berichtigt: Das Warten auf den Link nach `CMPE(1)` dauert bis zu 1 s,
  nicht 10 s.
- Nicht auf Hardware gelaufen; von 20261020.02 übernommen, weil die Treiberquellen identisch sind.

## 20261020.02 (2026-10-20)

Nur Dokumentation, keine Treiberänderung. Das README sagt, dass 6.18.55-2-cachyos-lts mit 20261020.01
gestartet wurde: `macbook91-facetimehd-verify` PASS mit 0 Warnungen, 60 Bilder in 3008 ms, Ausschalten
nach 5000 ms Leerlauf. Suspend auf 6.18 lief nicht.

## 20261020.01 (2026-10-20)

Keine Treiberänderung.

- Lizenzen: eigene Dateien GPL-3.0-or-later mit SPDX-Zeile; `Kbuild`, `Makefile` und `dkms.conf` des
  Moduls GPL-2.0-or-later (GPLv2 Abschnitt 3); Treiber und Patches GPL-2.0-only. `LICENSES/` enthält
  die Texte.
- Das README sagt, dass auch 20261015.01 ohne das Hardware-Gate erschien. Der Rollback-Hinweis des
  Installationsskripts nutzt sudo. Die Dokumentation ist englisch.

## 20261019.01 (2026-10-19)

- 0017: Der Treiber listet feste Bildgrößen (320x240, 424x240, 640x360, 640x480, 848x480 und die native
  848x588) statt eines stufenlosen Bereichs. Chromium und libwebrtcs PipeWire-Kamera überspringen
  stufenlose Größen, deshalb fehlte die Kamera in Chromium-Browsern und in WhatsApp-Web-Anrufen. Mit
  einem Testmodul getestet.

## 20261015.01 (2026-10-15)

- 0015: `VIDIOC_S_FMT` gibt EBUSY zurück, solange die Queue Puffer hat (es änderte das Format unter einem
  laufenden Stream, und der nächste Neustart ließ die Firmware über die Puffer hinaus schreiben).
  Puffer, die kleiner als ein Bild sind, werden abgelehnt.
- 0016: Schreiben der debugfs-Datei `debug` bei ausgeschalteter Kamera gibt EIO zurück statt den Kernel
  abstürzen zu lassen; der Bild-Watchdog stoppt nach der Interrupt-Arbeit, und remove bricht ihn ab.

## 20261014.01 (2026-10-14)

- 0014: Leerlauf-Ausschalten, Bild-Watchdog und Wiederherstellung laufen auf `system_dfl_wq` statt auf
  `system_wq`, das Kernel 7.2 als veraltet meldet.
- `macbook91-facetimehd-verify` warnt vor Kernel-Workqueue-Warnungen, die das Modul nennen.
- `dkms.conf` setzt `CLEAN` nicht mehr, was dkms 3 bei jedem Build als veraltet meldet.

## 20261013.02 (2026-10-13)

- 0013: remove und shutdown lassen keine Wiederherstellung mehr in der Warteschlange, wenn das Stoppen
  einer hängenden Firmware ein Timeout hat (Use-after-free); STREAMON während remove wird abgelehnt;
  eine Set-Datei, die für ihren Speicherbereich zu groß ist, wird wie eine fehlende übersprungen statt
  abzustürzen. Auf Hardware NOT VERIFIED.

## 20261013.01 (2026-10-13)

Erstes Release: Paket `macbook91-facetimehd-dkms`, Modul `macbook91-facetimehd`. Treiber:
patjak/facetimehd c9b063a mit

- 0001-0004 Upstream-PR #355 (IOMMU-Puffer innerhalb einer Seite, teilweiser Puffer-Aufbau, kein
  endloses Warten auf Puffer)
- 0005-0006 leckfreier, wiederholbarer Firmware-Start und -Stopp; ein Signal ist kein Firmware-Timeout
  mehr
- 0007-0008 Aus- und Einschalten über ACPI `CMPE`, Wiederherstellungsarbeit, ein Stream übersteht S3
  und s2idle
- 0009 Hänger-Erkennung: Befehls-Timeout, 2-s-Bild-Watchdog, begrenztes `stop_streaming`
- 0010 Ausschalten im Leerlauf nach `idle_poweroff_ms` (Vorgabe 5000)
- 0011-0012 debugfs-Ordner nach dem Modul benannt; Modulversion = Paketversion + Quell-Hash

DKMS-Baum vor jedem Build gegen `SOURCES.sha256` geprüft. Messungen:
`docs/entwicklung/measurements/2026-10-13-T0` und `2026-10-13-phase2`.
