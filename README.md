# SN30 Pro — Linux reconnect fix

Modified stock firmware (v2.07) with a single 2-byte patch.

Bug: in Switch mode the pad pairs fine on Linux, but after a power
cycle a device-initiated reconnect goes mute. It streams only `0x3F`
reports, ignores host output, and the `hid-nintendo` driver fails
with `ret=-110` — no gyro. Windows is unaffected. See
[ANALYSIS.md](ANALYSIS.md) for the root cause.

## Flash

File: `sn30_v247_clean.dat`
SHA256: `37c7123aede8e77d37367be6f330dca8c9c4d0516237df8d15f21c1e0f7ad83e`

```sh
sha256sum sn30_v247_clean.dat   # check against the hash above
```

1. Put the pad in bootloader mode: hold **L1 + R1 + START**.
2. Flash it:

```sh
sudo fwupdtool install-blob sn30_v247_clean.dat 809393a5a616ceee01c5f132d2bd08605ca95663
```

3. Power-cycle the pad and reconnect it to Linux. It should come
   back streaming `0x30` reports with working IMU.

Flashing firmware is at your own risk. This is modified 8BitDo
stock v2.07; the only change from stock is the patch described in
ANALYSIS.md — no debug code, no report-rate changes, nothing else.

## Contents

- `sn30_v247_clean.dat` — the flashable image
- `ANALYSIS.md` — root cause, measurements, the patch, verification
- `SHA256SUMS`
