# Why the pad goes mute on Linux reconnect — and the fix

## Symptom

Fresh pairing works. After the pad powers off and reconnects on its
own, Linux gets nothing useful: only `0x3F` reports, host output is
ignored, `hid-nintendo` fails with `ret=-110`. Same pad on Windows
works fine.

## Root cause

It comes down to who opens the HID L2CAP channels:

- **Host-initiated** (fresh pairing): Linux opens them, the pad uses
  its incoming allocator, peer-MTU field = 672. Works.
- **Pad-initiated** (reconnect): the pad opens them, using its
  outgoing allocator `FUN_08012910`, which sets the peer-MTU field
  (`channel + 0x2c`) to `0x30` (48). That's the bug.

Linux's Configure Request is bare — no MTU option — so 48 is never
corrected. Windows sends MTU 1691 and BlueKitchen 65535; both fix
the field via the config parser. That's why the failure is
Linux-only.

With the field at 48, every 50-byte send is rejected inside the pad
with error `0x6A` (`if (*(channel+0x2c) < 50) return 0x6a;`).
Subcommand replies and input reports alike — the pad is muted.

Measured directly with an instrumented build: probe byte of
`channel + 0x2c` read `0x30` (48) on reconnect, `0xA0` (672) on a
host-initiated session.

## Fix

In `FUN_08012910` at `0x0801294c`, one instruction:

```asm
strh r0, [r4, #0x2c]   ; r0 = 0x30/48, the broken default
strh r6, [r4, #0x2c]   ; r6 = param_4, clamped to 0x1fc/508
```

`r6` is the same clamped value the allocator already stores at
`+0x2a` as the pad's own MTU. 508 is below every real peer MTU
(Linux 672, Windows 1691, BlueKitchen 65535), so the cap is safe.

Patch bytes: `0x85A0 -> 0x85A6` (file offset `0xf54c` in the
decrypted image). Verified: the decrypted patched image differs
from stock v2.07 by exactly that one byte. In the encrypted `.dat`
the diff is 51 bytes — the stream-cipher avalanche stays inside
the containing 512-byte page, plus the header version byte
(207 → 247).

## Verification

After the patch, the probe byte reads `0xFC` (508) in a
pad-initiated session. On a device-initiated reconnect to Linux the
driver now completes init (`using factory cal for left/right stick
/ IMU`) and `0x30` reports with live gyro flow. Buttons, sticks and
gyro confirmed working on the real pad, on two controllers.
