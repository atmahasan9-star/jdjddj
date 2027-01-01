# Heartwood kernel — Bergamota ginkgo (Redmi Note 8) CI mirror

Minimal CI tree to build the Heartwood XNU kernel (xnu-11215, BERGAMOTA)
on GitHub Actions macOS runners, because XNU does not build on Linux.

- Upstream: https://github.com/ry-diffusion/Bergamota (develop@11bca72),
  MIT, see LICENSE. Patch series copied verbatim from
  `xnu/patches-11215/` plus one added patch:
  `1158-ginkgo-board-v1.patch`.
- Target: Xiaomi Redmi Note 8 (`ginkgo`, SM6125/SDM665, Adreno 610,
  1080x2340, eMMC). Adds `bergamota_board_ginkgo()` — ginkgo is NOT
  aliased to beryllium or sweet. Risky drivers OFF for v1: touch,
  charger writes, GPU A610, WLAN/BT, cpufreq, MDP page-flip, WLED,
  watchdog, USB gadget, UFS root (ginkgo storage is eMMC SDHCI
  0x04744000; no eMMC root driver yet, so root mount will fail).
  Early FB console is log-only on ginkgo (FB 0x5c000000 spans two
  32MB blocks); MPIDR Aff1=cluster topology accepted.
- UNTESTED on real ginkgo hardware.
- CI: `.github/workflows/xnu.yml` (macos-15, Xcode 16.2) publishes
  `kernel.development.bergamota` + SHA256SUMS as a release asset
  `ginkgo-kernel-<run_id>` and as the `xnu-kernel` artifact.
