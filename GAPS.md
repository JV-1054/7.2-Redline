# 7.2 Redline — S10e (beyond0lte) Gap Checklist

## Validated (builds clean)
- Kernel Image (aarch64, clang/LLVM, magic `ARMd`) — builds, ~43 MB.
- DTB `exynos9820-beyond0lte.dtb` — builds and round-trips through dtc byte-identical.
- 6 GB RAM layout (low banks + two 2 GB high banks) derived from `/proc/iomem` on SM-G970F.
- 1080×2280 simple-framebuffer (was 1440×3040 S10+).
- decon 68×140 mm, battery 3100 mAh, charge current 2.5 A.
- Removed ultrasonic in-display fingerprint (qbt2000) — S10e has side-mounted.
- Sound (CS47L93 + CS35L40) node present, compatible `samsung,beyond0lte-madera`.

## Open gaps (need runtime validation / drivers)
1. **Fingerprint**: S10e uses side-mounted Egis ET523 (capacitive, on power key). No Egis driver in tree; only qbt2000 (ultrasonic) exists. Fingerprint disabled until a driver is added. Hardware: ET523.
2. **Sensor hub**: `bcm4775-shub` (S10/S10+ hub) now `status = "disabled"` in DT for first boot (S10e may use a different MCU). Re-enable once validated on hardware. On-device sensors: ssp_sensor, accel, gyro, mag, prox, light, baro, grip.
3. **Display panel**: S10e panel is S6E3FC2 (FHD+ Dynamic AMOLED). Panel timing/DSIM init handled by vendor firmware + decon driver; no DT panel node in this tree. Validate brightness/DPMS on boot.
4. **Cameras**: S10e has fewer modules (wide + ultrawide rear, single front) vs S10+. Camera enumeration is via vendor HAL/fimc-is; not in DT here. Validate.
5. **Boot packaging**: requires donor boot.img from phone (dumped to `/sdcard/Download/DSH-Go/boot-donor.img`) + uniLoader payload. `mkbootimg` not available in this environment; package on a host with the toolchain.
6. **SELinux / init**: bootargs set `androidboot.selinux=permissive` for bring-up. Tighten to enforcing after validation.

## Not validated on hardware
No on-device boot test performed. Flashing should only be done with a verified stock boot image backup.
