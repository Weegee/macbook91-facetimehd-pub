# Lizenzen nach Pfad

Deutsche Fassung von [docs/LICENSING.md](../LICENSING.md); bei Abweichungen gilt die englische.

SPDX-Kennungen. `LICENSE` enthält den GPL-3.0-Text, `LICENSES/` die übrigen Texte. Eigene Dateien
mit Kommentarsyntax beginnen mit einer Zeile `SPDX-License-Identifier`; Markdown-, JSON- und
Textdateien tragen keine und folgen dieser Tabelle.

| Pfad | Lizenz |
|---|---|
| alles, was unten nicht genannt ist: Werkzeuge, Tests, Paketierung, Dokumentation, Daten | GPL-3.0-or-later |
| `packaging/overlay/`: `Kbuild`, `Makefile`, `dkms.conf` und `TESTED-SERIES` des Moduls | GPL-2.0-or-later: GPLv2 Abschnitt 3 zählt die Skripte, die das Modul bauen und installieren, zu seinem Quelltext |
| `po/`, `locale/`: Übersetzungskataloge der Werkzeuge | GPL-3.0-or-later |
| `tools/macbook91-facetimehd-fetch-firmware` | GPL-2.0-only: angepasst aus patjak/facetimehd-firmware (Commit 60ee212, GPL-2.0) |
| `patches/`: 0001-0004 von pschatzmann (Upstream-PR #355), 0005-0017 von diesem Projekt | GPL-2.0-only, die Lizenz der Treiberdateien, die sie ändern |
| `src/macbook91-facetimehd/` (zusammengesetzt, nicht verfolgt): die `fthd_*`-Dateien von Upstream mit den Patches | GPL-2.0-only; sein `Kbuild`, `Makefile`, `dkms.conf` und `TESTED-SERIES` stammen aus `packaging/overlay/` |
| `docs/entwicklung/diag/`: erfasste Systemausgaben und Kernel-Konfiguration | von diesem Projekt nicht lizenziert |

Das Modul ist GPL-2.0-only und erklärt `MODULE_LICENSE("GPL")`; GPL-3.0-Code lässt sich nicht
hineinkompilieren, und wer ein gebautes Modul weitergibt, muss auch seine Build-Dateien unter GPLv2
bereitstellen. Das „or later“ bei `packaging/overlay/` ist die Entscheidung dieses Projekts für
seine eigenen Dateien und erweitert nicht die Lizenz der Upstream-Dateien daneben. Releases bis
20261019.01 nannten GPL-2.0 als einzige Lizenz und behalten sie.

## Herkunft

Der Treiber ist patjak/facetimehd an dem Commit, den `packaging/upstream.lock` festlegt. Die
Firmware gehört Apple; dieses Repository und seine Pakete enthalten sie nicht. Es sind keine
Apple-Binärdateien und kein Apple-Code enthalten. Das Timing von Energiesparen und Wiederherstellung
folgt dem Verhalten von Apples macOS-Treiber; `docs/entwicklung/POWER-RECOVERY.md` hält es als
Tatsachen über Register und Timing fest, und `docs/entwicklung/HARDWARE.md` beschreibt in den
eigenen Worten dieses Projekts, was die ACPI-Tabellen des Testgeräts tun.
