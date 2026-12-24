# Was auf Hardware gelaufen ist

Deutsche Fassung von [docs/STATUS.md](../STATUS.md); bei Abweichungen gilt die englische.

Gemessen an einem MacBook9,1 (CachyOS). Der Nachweis je Test steht in `docs/test-status.json`,
Rohdaten in `docs/entwicklung/measurements/`. Was nicht unter „Gelaufen“ steht, ist nicht gelaufen.

## Gelaufen

Wenn eine Zeile keinen anderen Kernel nennt, ist es der Standardkernel des Nachweises,
7.2.9-2-cachyos (`kernel` in `docs/test-status.json`).

- 100 Öffnen/Schließen-Zyklen, 60 Minuten Streaming (108 000 Bilder, keine Lücke), mehr als 30
  echte Suspends in S3 und s2idle mit und ohne Stream, eingespeiste Hänger beim Streaming und im
  Leerlauf, mehr als 60 Aus-/Einschaltzyklen ohne Speicherleck, v4l2-compliance 57/57.
- Paket 20261013.01 hat sein Hardware-Gate bestanden: DKMS baute für beide installierten Kernel,
  `macbook91-facetimehd-verify` PASS nach einem Neustart.
- Patch 0017 (feste Bildgrößen), mit einem Testmodul: sechs Größen aufgelistet, jede Größe
  streamt, 300 Bilder bei 640x480 in 11,1 s, v4l2-compliance 48/48, Chromium 154 listet die Kamera
  und öffnet sie.
- Kernel 6.18 LTS: am 2026-10-20 mit 20261020.01 gestartet; das Modul lud und
  `macbook91-facetimehd-verify` bestand mit 0 Warnungen (60 Bilder in 3008 ms, Ausschalten nach
  5000 ms Leerlauf).
- Kernel 7.3: am 2026-10-24 mit 20261021.01 gestartet; Modul und Firmware geladen, keine
  Treiberfehler im Kernel-Log. Am 2026-11-09 (7.3.3) bestand `macbook91-facetimehd-verify
  --no-capture` mit 0 Warnungen; Aufnahme, Ausschalten im Leerlauf und Suspend liefen nicht.
- Patches 0013 bis 0016 am 2026-12-16 (Modul 20261202.02, Kernel 7.3.8): Stream und Ausschalten im
  Leerlauf, S_FMT unter laufendem Stream liefert EBUSY, debugfs im ausgeschalteten Zustand liefert
  EIO, eingespeister Hänger im Stream behoben, Hänger im Leerlauf mit `rmmod` und `modprobe`, kein
  Oops und keine Workqueue-Warnung (`hw.patch_0013`, `hw.patch_0014`, `hw.patch_0015_0016`: PASS).
- Patch 0018 und Suspend auf 6.18 am 2026-12-22 (Modul 20261202.02, Kernel 6.18.68-1-cachyos-lts,
  gestartet mit `debugfs=off`): der Probe läuft ohne debugfs weiter und die Kamera streamt; S3 und
  s2idle mit offener und geschlossener Kamera, `macbook91-facetimehd-verify` PASS mit 0 Warnungen
  nach jedem Lauf (`hw.patch_0018`, `hw.lts_suspend`: PASS).
- 20261014.01 gestartet: Modul lädt, streamt, schaltet im Leerlauf aus, keine Warnung zur
  veralteten Workqueue.

## Nicht gelaufen

- Suspend mit den Patches 0013 bis 0018 auf 7.3 und der Fehlerpfad von Patch 0018
  (`hw.patch_0018_failure_path`: NOT_RUN).
- Aufnahme und Suspend auf 7.3, deshalb steht 7.3 nicht in `TESTED-SERIES`.
- Akku-Wirkung des Ausschaltens im Leerlauf (gemessen wurde nur die CPU-Package-Leistung am Netz),
  Ruhezustand, DMABUF-Streaming, ein echter (nicht eingespeister) Firmware-Hänger.

Jedes Release seit 20261013.02 wurde ohne das Hardware-Gate veröffentlicht, auch das aktuelle
20261202.02; sein Modul lief erst nach dem Release auf dem Testrechner (2026-12-16 und 2026-12-22). Der Modul-Quelltext blieb von 20261021.01 bis
20261124.01 unverändert (Quell-ID 949038441c655353); 20261202.01 fügt Patch 0018 hinzu; der
Fehlerpfad von Patch 0018 ist NOT_RUN (`hw.patch_0018_failure_path`).
