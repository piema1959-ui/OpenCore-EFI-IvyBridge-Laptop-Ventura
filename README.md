# Universal Ivy Bridge Laptop EFI (Intel HD 4000) – macOS Ventura

Universal **OpenCore 1.0.9** EFI for laptops equipped with **3rd Gen Intel Core (Ivy Bridge)** processors and integrated **Intel HD Graphics 4000**, preconfigured for installing and booting **macOS Ventura (13.x)**.

> ⚠️ **Important Note on Graphics Acceleration:** Apple dropped native Intel HD 4000 drivers starting with macOS Ventura. This EFI allows you to boot the installer and complete the installation, but **you MUST run [OpenCore Legacy Patcher (OCLP)](https://github.com) Post-Install Root Patches** after installation to enable full graphics acceleration (Metal / QE-CI).

---

## 📋 What's Included

* **OpenCore Version:** `1.0.9`
* **SMBIOS:** `MacBookPro14,1` (with `Skip Board ID check` patch + `RestrictEvents` for update support and compatibility).
* **ACPI:** Generic SSDTs (`EC`, CPU PM via kexts, `PNLF`, `HPET` + IRQ patches, `SBUS`, `MCHC`, `ALS0`, `XOSI`) compatible with most Intel 7-Series chipsets (HM76 / HM77 / QM77).
* **Graphics:** Intel HD 4000 configured out-of-the-box for **HD (1366×768)** displays + `-wegnoegpu` boot-arg to disable unsupported discrete GPUs (NVIDIA/AMD).
* **Ethernet:** Built-in support for both **Intel** (`IntelMausiEthernet.kext`) and **Realtek** (`RealtekRTL8111.kext`) LAN controllers.
* **Wi-Fi & Bluetooth:** Preconfigured with `AirportItlwm.kext` for **Intel** wireless cards on Ventura (disable or replace if using Broadcom).
* **USB:** Generic USB mapping via `USBToolBox.kext` + `UTBDefault.kext` for reliable port detection during installation.
* **Battery:** `ECEnabler.kext` + `SMCBatteryManager.kext` (reads battery status without needing model-specific DSDT battery patches).

---

## ⚙️ Recommended BIOS Settings (All Brands)

Before booting from your USB installer, configure these settings in your laptop's BIOS:
* **SATA Mode:** `AHCI` *(Required)*
* **Secure Boot:** `Disabled`
* **UEFI / Legacy Boot:** `UEFI Only` *(or UEFI First with CSM disabled)*
* **VT-d:** `Disabled` *(already handled by `DisableIoMapper`, but disabling is safer)*
* **Fast Boot:** `Disabled`
* **Graphics / DVMT Pre-Allocated:** `64MB` *(if available; already handled via framebuffer patches)*

---

## 🔧 Brand & Model Specific Adjustments

This EFI is designed to boot as many Ivy Bridge laptops as possible, but some hardware varies by manufacturer. After installing macOS, fine-tune your `config.plist` as needed:

### 1. Screen Resolution (HD vs FullHD) – *All Brands*
By default, `DeviceProperties -> PciRoot(0x0)/Pci(0x2,0x0)` uses `AAPL,ig-platform-id` = `AwBmAQ==` (`03006601`), which works for **1366×768** screens.
* **If your laptop has a 1600×900 or 1920×1080 (FullHD) display** and you get a black or garbled screen after verbose text, change `AAPL,ig-platform-id` to:
  * **Data:** `BABmAQ==` (`04006601`).

### 2. Lenovo (ThinkPad X230, T430, T530, W530, IdeaPad)
* **Keyboard & TrackPoint:** Works out-of-the-box with `VoodooPS2Controller.kext`. For advanced TrackPoint customization on ThinkPads, consider `VoodooRMI` or dedicated PS2 properties.
* **Audio (`AppleALC`):** Default `layout-id` is `11`. On *30 series ThinkPads (e.g., X230/T430 with ALC269VC), try **`18`** or **`29`** if the mic or headphone jack doesn't work.
* **Wi-Fi:** ThinkPads have a BIOS whitelist. Original Intel cards (e.g., Centrino Advanced-N 6205) work with the included `AirportItlwm.kext`.

### 3. Dell (Latitude E6230, E6330, E6430, E6530, Inspiron)
* **Touchpad:** Many Dell Latitudes use **Alps** touchpads. If the cursor doesn't move or stutters, use an external USB mouse for installation and replace `VoodooPS2Controller.kext` with an Alps-compatible build (e.g., `VoodooPS2Controller-Alps`).
* **Audio (`AppleALC`):** Try `layout-id` **`11`**, **`12`**, or **`28`** (common for IDT 92HD93 codecs on Latitudes).
* **BIOS:** Make sure **UEFI Boot** is enabled and **Legacy Option ROMs** is disabled to prevent distorted boot screens.

### 4. HP (ProBook 4540s/6470b, EliteBook 8470p/2570p, Pavilion)
* **Touchpad:** HP laptops commonly use **Synaptics** (works out-of-the-box) or **ELAN** touchpads. If an ELAN touchpad isn't recognized, add `ApplePS2SmartTouchPad.kext` or `VoodooI2C` (if I2C-based).
* **Audio (`AppleALC`):** On ProBooks/EliteBooks with IDT codecs, try `layout-id` **`12`**, **`13`**, or **`27`**.
* **`LapicKernelPanic` Error:** If the system panics immediately after selecting macOS in the OpenCore picker (common on HP BIOSes), enable in `Kernel -> Quirks`:
  * `LapicKernelPanic` = `True`

### 5. Asus & Acer (K55, S56, Aspire V3, TravelMate)
* **Ethernet:** Most models use Realtek LAN chips, already supported by the included `RealtekRTL8111.kext`.
* **Touchpad:** Mostly **ELAN**. Keep a USB mouse handy during installation, then add the specific ELAN kext for your model post-install.
* **Audio (`AppleALC`):** For Realtek ALC269/ALC270 codecs, try `layout-id` **`11`**, **`13`**, **`27`**, or **`28`**.
* **Brightness / Fn Keys:** On Asus laptops, you may need `AsusSMC.kext` for brightness and keyboard backlight `Fn` keys.

---

## 🚀 Post-Installation (Mandatory Steps)

1. **Reset NVRAM:** On first boot on a new machine, select **Reset NVRAM** in the OpenCore boot menu.
2. **Enable Graphics Acceleration (OCLP):**
   * Download the latest [OpenCore Legacy Patcher](https://github.com).
   * Open the app and click **Post-Install Root Patch** -> **Start Root Patching**.
   * Reboot your laptop to enable Metal graphics acceleration and smooth UI performance.
3. **Map Your USB Ports:** This EFI ships with `UTBDefault.kext` (generic). Once inside macOS, use [USBToolBox](https://github.com) to generate your hardware-specific `UTBMap.kext` and remove `UTBDefault.kext` for proper Sleep/Wake behavior.
4. **Generate Your Own SMBIOS:** Before signing into iCloud / iMessage / FaceTime, use [GenSMBIOS](https://github.com) to generate unique `SystemSerialNumber`, `MLB`, `SystemUUID`, and `ROM` values for `MacBookPro14,1`.

---

## 🛠️ Quick Troubleshooting

* **Stuck at `[EB|#LOG:EXITBS:START]`:** Double-check BIOS settings (especially `CFG Lock` / `VT-d`) or try setting `DevirtualiseMmio` = `True` under `Booter -> Quirks`.
* **Black screen after verbose boot:** Change `AAPL,ig-platform-id` from `AwBmAQ==` to `BABmAQ==` (see *Screen Resolution* section).
* **No Audio:** Change the numeric `layout-id` under `DeviceProperties -> PciRoot(0x0)/Pci(0x1b,0x0)` using the [AppleALC Supported Codecs list](https://github.com).
