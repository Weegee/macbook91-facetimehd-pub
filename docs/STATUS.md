# What has run on hardware

Measured on one MacBook9,1 (CachyOS). The record per test is `docs/test-status.json`; raw data is
in `docs/entwicklung/measurements/`. Anything not listed under "Run" has not been run.

## Run

Unless a line names another kernel, the default kernel of the record is 7.2.9-2-cachyos
(`kernel` in `docs/test-status.json`).

- 100 open/close cycles, 60 minutes of streaming (108 000 frames, no gap), more than 30 real
  suspends in S3 and s2idle with and without a stream, injected hangs while streaming and idle,
  more than 60 power cycles without a memory leak, v4l2-compliance 57/57.
- Package 20261013.01 passed its hardware gate: DKMS built for both installed kernels,
  `macbook91-facetimehd-verify` PASS after a reboot.
- Patch 0017 (fixed frame sizes), with a test module: six sizes listed, every size streams,
  300 frames at 640x480 in 11.1 s, v4l2-compliance 48/48, Chromium 154 lists and opens the camera.
- Kernel 6.18 LTS: booted on 2026-10-20 with 20261020.01; the module loaded and
  `macbook91-facetimehd-verify` passed with 0 warnings (60 frames in 3008 ms, power-off after 5000 ms
  idle).
- Kernel 7.3: booted on 2026-10-24 with 20261021.01; module and firmware loaded, no driver errors
  in the kernel log. On 2026-11-09 (7.3.3) `macbook91-facetimehd-verify --no-capture` passed with
  0 warnings; capture, idle power-off and suspend were not run.
- Patches 0013 to 0016 on 2026-12-16 (module 20261202.02, kernel 7.3.8): stream and idle power-off,
  S_FMT under a stream returns EBUSY, debugfs while powered off returns EIO, injected hang during a
  stream recovered, hang while idle then `rmmod` and `modprobe`, no oops or workqueue warning
  (`hw.patch_0013`, `hw.patch_0014`, `hw.patch_0015_0016`: PASS).
- Patch 0018 and suspend on 6.18 on 2026-12-22 (module 20261202.02, kernel 6.18.68-1-cachyos-lts
  booted with `debugfs=off`): the probe continues without debugfs and the camera streams; S3 and
  s2idle with the camera open and closed, `macbook91-facetimehd-verify` PASS with 0 warnings after
  each (`hw.patch_0018`, `hw.lts_suspend`: PASS).
- 20261014.01 booted: module loads, streams, powers off when idle, no deprecated-workqueue warning.

## Not run

- Suspend with patches 0013 to 0018 on 7.3, and the failure path of patch 0018
  (`hw.patch_0018_failure_path`: NOT_RUN).
- Capture and suspend on 7.3, so 7.3 is not in `TESTED-SERIES`.
- Battery effect of the idle power-off (only CPU package power on mains was measured),
  hibernation, DMABUF streaming, a real (not injected) firmware hang.

Every release since 20261013.02 was released without the hardware gate, including the current
20261202.02; its module ran on the test machine only after the release (2026-12-16 and 2026-12-22). The module source was unchanged from 20261021.01 up to
20261124.01 (source ID 949038441c655353); 20261202.01 adds patch 0018 (20261202.02 changes no driver code), and the failure path of patch 0018
is NOT_RUN (`hw.patch_0018_failure_path`).
