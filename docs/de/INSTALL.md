# Installieren, Firmware, entfernen

Deutsche Fassung von [docs/INSTALL.md](../INSTALL.md). Befehle, Optionen und Dateinamen bleiben englisch.

Für Arch Linux und Ableger. Du brauchst `base-devel`, `dkms`, die Header jedes Kernels, den du
benutzt, und für mit clang gebaute Kernel (einige CachyOS-Kernel) `clang`, `lld` und `llvm`. Der
Modul-Build bricht ab, wenn die Compiler-Familie nicht zu der des Kernels passt oder wenn seine
Quellen nicht zu `SOURCES.sha256` passen.

Kurz: Release-Dateien laden und prüfen, `makepkg -si`, dann
`sudo macbook91-facetimehd-fetch-firmware`, `sudo modprobe macbook91-facetimehd` und
`macbook91-facetimehd-verify`. Die Abschnitte unten erklären jeden Schritt.

## Das Treiberpaket installieren

1. Lade `PKGBUILD`, `macbook91-facetimehd-dkms.install`, `macbook91-facetimehd-VERSION.tar`
   und `SHA256SUMS` vom [neuesten Release](https://github.com/Weegee/macbook91-facetimehd-pub/releases/latest)
   in einen neuen Ordner.
2. Prüfe die Dateien in diesem Ordner. Die Ausgabe muss drei Dateien nennen, jede mit `OK`:

   ```sh
   sha256sum -c --ignore-missing SHA256SUMS
   ```

   `--ignore-missing` überspringt Dateien, die du nicht geladen hast, ohne Meldung. Der Exit-Status
   allein zeigt deshalb nicht, dass alle drei geprüft wurden. Fehlt eine oder steht `FAILED` da,
   hör hier auf.
3. Bauen und installieren:

   ```sh
   makepkg -si
   ```

4. Prüfe, ob DKMS das Modul für jeden installierten Kernel gebaut hat. Jede Zeile muss mit
   `installed` enden:

   ```sh
   dkms status macbook91-facetimehd
   ```

Geprüft am 2026-11-09 an den Dateien von Release 20261102.01: Schritt 2 und der Befehl
`dkms status`. Für diese Fassung des Textes nicht ausgeführt: Schritt 3, der Firmware-Download,
das Laden des Moduls, das Entfernen.

Aus einem Git-Checkout bauen (braucht Netz für den Upstream-Treiber):

```sh
make arch-pkg
sudo pacman -U build/arch/macbook91-facetimehd-dkms-VERSION-1-x86_64.pkg.tar.zst
```

`make arch-pkg-dev` baut einen unveröffentlichten Arbeitsstand und kopiert das Paket nach `dist/`.
Die Pakete sind nicht signiert.

## Die Firmware holen

Ohne Apples Firmware funktioniert die Kamera nicht. Dieses Projekt enthält sie nicht und verbreitet
sie nicht. Sie ist Apples proprietäre Software; ob ihre Lizenzbedingungen diese Nutzung erlauben,
ist NICHT geprüft, und das ist keine Rechtsberatung. Wenn du sie holen willst:

```sh
sudo macbook91-facetimehd-fetch-firmware
```

Das Skript verlangt, dass du `yes` tippst. Ohne Terminal endet es mit Exit-Status 2 und sagt, dass
du `--yes` übergeben musst; damit bestätigst du, dass du Apples Bedingungen gelesen hast. Es lädt
etwa 18 MB von Apples macOS-10.12.6-Combo-Update von `updates.cdn-apple.com` per HTTP-
Bereichsanfragen, prüft jedes Stück gegen eine festgelegte SHA256, führt nichts aus, was es
geladen hat, und schreibt Firmware 5.60.0 und die Sensor-Set-Datei 1675 nach
`/usr/lib/firmware/facetimehd/`. Es wird nichts geschrieben, solange nicht jedes Stück passt.
`-q` unterdrückt den Fortschritt, `-o DIR` schreibt nach `DIR/facetimehd`, `--help` nennt den Rest.

Andere Distributionen, oder wenn der Download nicht mehr funktioniert: Der Extraktor von
patjak/facetimehd-firmware (`make && sudo make install`, Commit 60ee212 oder neuer) installiert
dieselben Dateien.

## Laden und prüfen

1. Lade das Modul, oder starte neu:

   ```sh
   sudo modprobe macbook91-facetimehd
   ```

   Wurde das Modul geladen, bevor die Firmware da war (zum Beispiel beim Start), hat die Kamera
   keinen Treiber, bis du das Modul erneut lädst:

   ```sh
   sudo modprobe -r macbook91-facetimehd && sudo modprobe macbook91-facetimehd
   ```

2. Starte die Prüfung. Sie liest nur, ändert nichts und braucht kein root; starte sie auch nach
   jedem Kernel-Update. Die letzte Zeile muss `PASS` lauten, mit oder ohne Warnungen:

   ```sh
   macbook91-facetimehd-verify
   ```

`--no-capture` überspringt die Aufnahme von 60 Bildern und die Prüfung des Ausschaltens im Leerlauf.

Die Meldungen der Werkzeuge erscheinen in der Sprache deiner Umgebung (`LANGUAGE`, `LC_ALL`,
`LC_MESSAGES`, `LANG`). `LC_ALL=C` erzwingt Englisch, zum Beispiel für Fehlerberichte.

## Die Option

`idle_poweroff_ms`: Millisekunden ohne Stream, nach denen die Kamera ausgeschaltet wird (Vorgabe
5000, `-1` nie). Damit die Kamera im Leerlauf eingeschaltet bleibt, setze die Option und starte
dann neu oder lade das Modul neu:

```sh
echo 'options macbook91_facetimehd idle_poweroff_ms=-1' | sudo tee /etc/modprobe.d/macbook91-facetimehd.conf
```

## Entfernen

Entferne das Paket und starte neu; das geladene Modul bleibt bis dahin:

```sh
sudo pacman -R macbook91-facetimehd-dkms
```

Entferne die Firmware (nur wenn du sie geholt hast) und die Optionsdatei (nur wenn du sie angelegt
hast):

```sh
sudo rm -r /usr/lib/firmware/facetimehd
sudo rm /etc/modprobe.d/macbook91-facetimehd.conf
```

## Weitere Werkzeuge

`/usr/lib/macbook91-facetimehd/kernel-series` mit dem pacman-Hook
`71-macbook91-facetimehd-series.hook`: nach einer Transaktion, die einen Kernel oder dieses Paket
installiert, ein Hinweis zu jedem installierten Kernel, dessen Serie nicht in `TESTED-SERIES`
steht. Es baut nichts und blockiert nichts.
