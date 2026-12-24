# OpenRCD — Buildroot Configurations (`OpenRCD/external_configs`)

Target Buildroot defconfigs and top-level `BR2_EXTERNAL` descriptors (`br2_external/`, copied into `external/` by [`OpenRCD/manifest`](https://github.com/OpenRCD/manifest)):

- `openrcd_qemu_x86_64_defconfig` — x86_64 QEMU prototyping target (Linux `6.18.7`, Mesa3D VirGL 3D OpenGL ES, ALSA `dmix`, BlueZ 5 + BlueALSA, `wpa_supplicant`, `openrcd-apps`).
- `openrcd_ac8257_defconfig` — AutoChips AC8257 (Jancar UJC201 / JAC_8258C) ARM64 Cortex-A53 headunit target (`glibc` targeting Linux `4.9.337` headers, PowerVR GE8300 via `libhybris`, `openrcd-tools`, `openrcd-apps`).
