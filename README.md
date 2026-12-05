# android_vendor_xiaomi_chopin, branch lyriq-6.6 (private)

Tree path: `vendor/xiaomi/chopin`. Chopin-only blobs for the 6.6 line (chopin port on the
lyriq device tree, LineageOS 24.0 style). The lyriq blobs live in
`vendor/motorola/lyriq-chopin` (froyoandroid/android_vendor_motorola_lyriq-chopin-private).

- Producer: device/xiaomi/chopin (branch lyriq-6.6) `chopin-proprietary-files.txt`, run as the second
  extract-utils module (`ExtractUtilsModule('chopin', 'xiaomi', ...)`, skip_main_proprietary_file,
  64-bit only). The makefiles here were written by hand in setup-makefiles style from the chopin
  gki-porting generated stanzas (no Android build tree on the VPS); a real `setup-makefiles.py` run
  should reproduce them (UNVERIFIED).
- Blob source: chopin stock vendor V14.0.6.0.TKPMIXM (stock-rom/fs/vendor_a), byte-identical copies.
- Installed set (boot-fix-libs, 2026-12-05; boot-ext-libs, 2026-12-06): chopin sensor units libksensor,
  libsensor_custom, sensors.mt6893 and firmware/remoteproc_scp (chopin wins over the lyriq copies, which stay on
  disk unreferenced in vendor/motorola/lyriq-chopin). Android.bp imports namespace vendor/motorola/lyriq-chopin
  for libhfmanager and libaedv (lyriq copies, link ABI checked: docs/2026-12-06-boot-ext-libs-66.md).
- TODO(chopin): proprietary/vendor/lib64/libhfmanager.so and libhwm.so (chopin stock) stay on disk but are NOT
  installed since 2026-12-06: libhfmanager is a frye-approved exception (lyriq's copy matches the 6.6 kernel
  hf_manager ioctl ABI, chopin's is the 4.14/4.19 one), libhwm went back to lyriq with the rest of the NVRAM unit.
  Re-enable only together with a chopin sensors/NVRAM stack that matches the kernel.
- Installed set (P7, 2026-12-05): Microtrust/beanpod TEE only (teei_daemon, keymaster 4.0 beanpod,
  gatekeeper.beanpod, thh 2.0, client libs, init rc, TAs under vendor/thh/ta). Every entry of
  chopin-proprietary-files.txt is listed in Android.bp or chopin-vendor.mk, nothing else is installed.
- Not yet wired (device tree, another work stream): device.mk must
  `$(call inherit-product, vendor/xiaomi/chopin/chopin-vendor.mk)` and extract-files.py must carry
  the second module. Until then nothing from this repo is in the image.
- No firmware images: Android.mk and BoardConfigVendor.mk carry no radio files / AB_OTA_PARTITIONS.
  Whether the chopin stock firmware (radio/*.img, incl. tee.img, mitee.img, lk.img, preloader) ships
  in the OTA is an open frye question; the radio/ files stay in the tree, unreferenced.
- Kept on disk but NOT referenced on this branch: the gki-porting (4.19-era) blobs under proprietary/
  and radio/. They are the source for later units (touch firmware, cs35l41, camera tuning, MIUI
  services: TODO) and stay untouched on gki-porting.
- kmsetkey.beanpod (vendor/lib64/hw, hw module of bp_kmsetkey_ca) installed since boot-fix-libs (2026-12-05).
- TODO: 32-bit TEE libs (vendor/lib, frye question open), MITEE (tee_type=1), soter / mlipay /
  mtdservice / fidoca / tidaservice / vsimapp, keymaster_attestation 1.1.
- Docs: ~/chopin/docs/2026-12-05-boot-p7-blobs-66.md.
