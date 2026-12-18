# ZineROM One UI 7 Port — Galaxy A11 (SM-A115F)

Public build repo for a boot-first One UI 7 (Android 15) port to the Samsung Galaxy A11 `SM-A115F` (binary S6, bootloader `A115FXXS6CWK2`).

## Honest status (2026-12-18)

- The build workflow here is real. Public build run 3 succeeded and produced the flashable ZIP artifact `ZineROM_OneUI7_A115F-Port-A057F.zip` (1,837,945,591 bytes), together with `SHA256SUMS.txt`, the boot audit and the source commit.
  - Run: https://github.com/ZineFather/ZineROM-A115F-BootPort/actions/runs/50287582149
- **The port is NOT verified to boot on a real phone yet.** No hardware boot test has succeeded or been done for this build. A ZIP building is not proof of boot.
- Earlier device logs reached second-stage init and vendor services, then failed at `/data` file-based encryption: `cryptfs enablefilecrypto` returned `Status(-8, EX_SERVICE_SPECIFIC)`, followed by Rescue Party `enablefilecrypto_failedK00R` and a reboot to Recovery around 14 s.
- The source branch adds a legacy fscrypt bridge (init wrapper + vold LD_PRELOAD shim) for the A11 4.9 kernel. That bridge is the latest attempt and is **untested on hardware**.
- Experimental only. Do not flash on a daily-driver phone; keep a full backup and stock firmware.

## Source and build

- Full source mirror: https://github.com/ZineFather/ZineROM-A115F-OneUI7 (branch `manus/a115f-legacy-fscrypt`, commit `15ac3381e281b81b5459037cda94dfe389fbe1ba`).
- Donor firmware: `SM-A057F/TUR` `A057FXXUFDZH2` (Android 15 / One UI 7). Target firmware: `SM-A115F/MWD` `A115FXXS6CWK2`.
- The donor kernel, vendor, modem, PIT and EFS are never used; only the A11 pinned firmware is used for device-specific partitions.
- Build: **Actions → Build ZineROM One UI 7 (Galaxy A11) → Run workflow**. The ZIP, SHA-256, boot audit and source commit are attached as workflow artifacts.
- Output ZIP in the artifact: `ZineROM_OneUI7_A115F-Port-A057F.zip`.

## Audit trail

- Port status repo: https://github.com/zinerom48-tech/ZineROM-A115F-OneUI7-port-status
- Earlier release (unverified on device): `ZineROM_OneUI7_A115F-Port-A057F.zip`, size `1,842,649,818`, SHA-256 `f51460eff376466d24c12d39902e954e6037e5de22b3a7aef68088346f26fa95`.
