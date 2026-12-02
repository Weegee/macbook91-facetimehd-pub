# macbook91-facetimehd

English: [README.md](README.md)

Die FaceTime-HD-Kamera des Apple MacBook9,1 (12-Zoll-MacBook, 2016) unter Linux: der Treiber
[facetimehd](https://github.com/patjak/facetimehd) plus die Patches dieses Projekts, als DKMS-Paket
für Arch Linux und Ableger. Apples Firmware ist nicht enthalten; ein Skript lädt sie auf deinen
Wunsch.

## Installieren

Lade `PKGBUILD`, `macbook91-facetimehd-dkms.install`, `macbook91-facetimehd-VERSION.tar` und
`SHA256SUMS` vom [neuesten Release](https://github.com/Weegee/macbook91-facetimehd-pub/releases/latest)
in einen neuen Ordner. VERSION ist die Version des Releases, zum Beispiel `20261102.01`. Dann:

```sh
sha256sum -c --ignore-missing SHA256SUMS
makepkg -si
```

Der erste Befehl muss drei `OK`-Zeilen ausgeben (`PKGBUILD`, die `.install`-Datei, das tar); fehlt
eine oder steht `FAILED` da, starte `makepkg` nicht. Voraussetzungen: `base-devel`, `dkms`, die
Header jedes Kernels, den du benutzt, und für mit clang gebaute Kernel (CachyOS) `clang`, `lld`,
`llvm`. Einzelheiten, andere Wege zum Bauen, Entfernen: [docs/de/INSTALL.md](docs/de/INSTALL.md).

## Firmware holen und prüfen

Die Kamera braucht Apples Firmware, Apples Software unter Apples Lizenzbedingungen. Ob sie diese
Nutzung erlauben, ist NICHT geprüft, und das ist keine Rechtsberatung. Wenn du sie holen willst:

```sh
sudo macbook91-facetimehd-fetch-firmware
sudo modprobe macbook91-facetimehd
macbook91-facetimehd-verify
```

Der erste Befehl verlangt, dass du `yes` tippst, lädt etwa 18 MB von Apples Server, prüft jedes Stück
gegen eine festgelegte SHA256 und schreibt zwei Dateien nach `/usr/lib/firmware/facetimehd/`. Die
letzte Zeile der Prüfung muss `PASS` lauten:

```text
macbook91-facetimehd verify (7.3.3-1-cachyos)
  PASS  Gerät ist ein MacBook9,1
  PASS  Firmware 5.60.0 und Set-Datei 1675 passen zu ihrer festgelegten SHA256
  PASS  0000:03:00.0 ist an macbook91_facetimehd gebunden
  PASS  Kernel-Log: keine Fehler von macbook91_facetimehd seit dem Start

PASS (0 Warnungen)
```

(Gekürzt. Ausgabe des Testgeräts mit 20261102.01 und `--no-capture`, die Zeilen hier auf Deutsch.)

## Was die Patches hinzufügen

- **Suspend bei geöffneter Kamera.** S3 und s2idle scheitern nicht mehr mit `-EBUSY`; ein laufender
  Stream läuft nach dem Aufwachen weiter (Lücke etwa 2 s nach S3, etwa 3 s nach s2idle).
- **Wiederherstellung nach einem hängenden Bildprozessor.** Ein Befehls-Timeout oder ein Stream, der
  keine Bilder mehr liefert (2-s-Watchdog), startet den Chip mit einem vollen Aus- und Einschalten
  neu; das Stoppen eines Streams auf einem hängenden Chip dauert höchstens 2 s statt ewig.
- **Ausschalten im Leerlauf.** Nach `idle_poweroff_ms` (Vorgabe 5000) ohne Stream wird der Chip
  ausgeschaltet: etwa 0,4 W weniger Package-Leistung; das erste Bild braucht dann etwa 1,1 s statt
  0,4 s.
- **Chromium-basierte Browser finden die Kamera** (feste Bildgrößen statt eines stufenlosen Bereichs).
- Leckfreier Start und Stopp der Firmware; die Modulversion trägt einen Hash ihrer Quellen.

Das Modul heißt `macbook91-facetimehd` und steht im Konflikt mit `facetimehd-dkms`, das dieselbe
PCI-ID bindet.

## Getestet, und nicht

Entwickelt und getestet an einem MacBook9,1 (CachyOS). Die Kernel-Serien, auf denen der Treiber
getestet ist, sind 6.18 (LTS) und 7.2; nach einer pacman-Transaktion gibt ein Hook einen Hinweis zu
jedem installierten Kernel einer anderen Serie aus. Kernel 7.3 baut, lädt und erkennt die Kamera;
Aufnahme und Suspend darauf sind nicht gelaufen. Suspend auf 6.18, Akku-Wirkung, Ruhezustand und
DMABUF sind nicht geprüft. Je Release und je Test: [docs/de/STATUS.md](docs/de/STATUS.md).

## Weiterlesen

| Wofür | Seite |
|---|---|
| Installieren, Firmware, Entfernen, die eine Option | [docs/de/INSTALL.md](docs/de/INSTALL.md) |
| Was auf Hardware gelaufen ist | [docs/de/STATUS.md](docs/de/STATUS.md) |
| Was sich je Release geändert hat | [docs/de/CHANGELOG.md](docs/de/CHANGELOG.md) |
| Lizenzen nach Pfad | [docs/de/LICENSING.md](docs/de/LICENSING.md) |
| Ordnerregeln, Build, Tests | [STRUCTURE.md](STRUCTURE.md) (englisch) |

Die Werkzeuge und Installationsmeldungen sprechen Englisch oder Deutsch, je nach `LANGUAGE`,
`LC_ALL`, `LC_MESSAGES` oder `LANG`; `LC_ALL=C` erzwingt Englisch. Fehlerberichte:
<https://github.com/Weegee/macbook91-facetimehd-pub/issues>. Nenne den Kernel (`uname -r`), die
Paketversion (`pacman -Q macbook91-facetimehd-dkms`) und hänge die Ausgabe von
`macbook91-facetimehd-verify` an, am besten mit `LC_ALL=C`.

Dieses Projekt wurde von Claude (einem KI-Modell von Anthropic) unter Anleitung des Maintainers
geschrieben; Hardware-Prüfungen zählen nur, soweit `docs/test-status.json` sie als gelaufen
verzeichnet. Lies den Code, bevor du ein Kernel-Modul lädst oder ein Skript als root startest. Eigene
Dateien sind GPL-3.0-or-later; der Treiber und die Patches GPL-2.0-only.
