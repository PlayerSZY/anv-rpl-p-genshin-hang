# Logs: ANV RCS GPU hang in Genshin Impact on Raptor Lake-P Iris Xe (8086:a7a0)

Public logs for a Mesa ANV bug report: repeated RCS GPU hangs in Genshin Impact
via DXVK on Intel Iris Xe (Raptor Lake-P, PCI 8086:a7a0), reproduced on both i915 and xe.

Files:

- `i915-error-2026-12-20-154631-summary.txt` - key registers and decode of the hung batch from the i915 GPU error state (2026-12-20 15:40 hang).
- `dmesg-i915-2026-12-27.txt` - full kernel log of the last i915 boot (hangs at 13:35 and 13:49).
- `dmesg-xe-2026-12-27.txt` - full kernel log of the xe boot (hangs at 15:52 and 15:53).
- `steam-13867426273183137792-dwproton-11.0-20.log` - DXVK/Proton log of the xe run (dwproton-11.0-20).
- `xe-devcoredump.txt` - Xe device coredump from the 2026-12-27 15:52 Xwayland hang.

The full i915 GPU error state (65 MB uncompressed, 51 MB gzip) is a release asset of this repository.

Prepared with the help of generative AI from the user's logs.
