# Xiaomi Redmi Note 4 MTK (`nikel`) — Proprietary Vendor Overrides (LineageOS 20.0)

Device-specific proprietary vendor blobs and overrides for the **Xiaomi Redmi Note 4 MediaTek (MT6797M / Helio X20)** on **LineageOS 20.0 (Android 13)**.

> For prebuilt TWRP flashable releases, build instructions, and patches, see the main repository:
> **[`m08garcia/lineageos-20-xiaomi-nikel`](https://github.com/m08garcia/lineageos-20-xiaomi-nikel)**

## Contents
- Stock `nikel` MIUI Android 6.0 camera libraries (with `GraphicBuffer` allocation size patched from 136 → 192 bytes for Android 13 compatibility)
- Stock `nikel` modem firmware (`md1img` / `md3img`), Bosch BMI160 sensor HAL, and Consumer IR HAL (`consumerir.mt6797.so`)
- Android 13 AIDL **Widevine L3** (`android.hardware.drm-service.widevine` + `libwvaidl.so`, CDM v17.0.0, software L3 fallback)

## Credits
- **Xiaomi / MIUI Stock (`nikel`)** — Original hardware blobs for camera, modem, sensors, and IR
- **[TheMuppets](https://github.com/TheMuppets)** — Android 13 AIDL Widevine L3 binaries from [`proprietary_vendor_google_redfin`](https://github.com/TheMuppets/proprietary_vendor_google_redfin) (`lineage-20`)
- **[ReMeizu](https://github.com/ReMeizu)** / **[@nomorecoolnicknames](https://github.com/nomorecoolnicknames)** — Base MT6797 vendor platform ([`ReMeizu/android_vendor_meizu_m95`](https://github.com/ReMeizu/android_vendor_meizu_m95))
