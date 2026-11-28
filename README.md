# Universal Samsung Full AOD + Smooth Transitions (One UI 6.1 – One UI 9)

A universal, systemless **Magisk / KernelSU / APatch** module (compatible with **Temp Root**) that unlocks **Full Always On Display (AOD)**, **Lockscreen Wallpaper on AOD**, and Galaxy S-series **smooth clock transition animations** on Samsung Galaxy OLED/AMOLED devices.

---

## ✨ Choose Your Edition (Download in [Releases](../../releases))

1. **`Universal_Samsung_Full_AOD_v1.3_Smooth.zip` (Full Wallpaper Edition)**
   - Unlocks **Show Lock Screen Wallpaper** on AOD (`aodversion=7,clocktransition,wallpaper`).
   - Includes non-LTPO refresh-rate fix (`SEC_FLOATING_FEATURE_LCD_CONFIG_AOD_REFRESH_RATE=1`) and `1000ms` SurfaceFlinger idle timer to prevent `SystemUI` crashes and improve wake-up smoothness.
   - *Best on LTPO displays (S21–S23 Ultra, Z Fold/Flip); works on non-LTPO OLED panels with minor wake-up transition stutter.*

2. **`Universal_Samsung_AOD_Animations_v1.0.zip` (Pure Black Smooth Edition)**
   - Enables smooth flagship clock & widget transitions (`aodversion=7,clocktransition`) on a pure black AOD background.
   - *Best for non-LTPO OLED panels (Galaxy A / M / F series) seeking 100% lag-free transitions and maximum battery life.*

---

## 🚀 Installation
1. Download your preferred `.zip` from **[Releases](../../releases)**.
2. Open **Magisk** (or **KernelSU** / **APatch**) -> **Modules** -> **Install from storage**.
3. Flash the `.zip` and reboot (or perform a **Soft Reboot** if using Temp Root).
4. *(For Full Wallpaper Edition)* Go to **Settings -> Lock screen and AOD -> Always On Display** and enable **Show Lock screen wallpaper**.

---

## ⚠️ Requirements & Disclaimer
- **OLED / AMOLED Display Required**: Do **not** flash on Samsung devices with LCD panels.
- Tested on **Samsung Galaxy A57 5G (One UI 9 / Android 17)**. Flash at your own risk.
