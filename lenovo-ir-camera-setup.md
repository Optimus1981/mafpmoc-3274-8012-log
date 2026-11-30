# Lenovo Performance IR Camera - Dual-Boot & Howdy Setup

Documentatie voor het stabiel laten werken van de **Lenovo Performance Camera (IR)** in een dual-boot setup met **Windows 11** en **Kali Linux**.

## 1. Windows 11 Instellingen (voorkomt camera-uitval na dual-boot)
* **Verbeterde aanmeld-beveiliging (ESS):** Uitschakelen onder *Instellingen → Accounts → Aanmeldingsopties → Extra instellingen* (anders blokkeert Windows de Lenovo camera).
* **Snel opstarten (Fast Startup) uitschakelen:** Voorkomt dat Windows de USB-camera vergrendelt bij wisselen naar Linux:
  `reg add "HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\Power" /v HiberbootEnabled /t REG_DWORD /d 0 /f`
* **USB selectieve onderbreking:** Uitschakelen onder *Energiebeheer → Geavanceerde energie-instellingen → USB-instellingen*.
* **Windows Camera Frame Server herstarten:** Indien de camera na een dual-boot wissel niet reageert, herstart de service *Windows Camera Frame Server* in `services.msc`.
* **Ngc-kluis resetten (indien Aanmeldingsopties bevriest):**
  1. Stop `Windows Biometric Service` in `services.msc`.
  2. Verwijder `C:\Windows\ServiceProfiles\LocalService\AppData\Local\Microsoft\Ngc`.
  3. Start `Windows Biometric Service` opnieuw.

## 2. Kali Linux (`howdy` voor `sudo` en inlog-/vergrendelscherm)
* **IR-camera pad:** `/dev/video2`
* **Instellingen in `/usr/local/etc/howdy/config.ini`:**
  * `device_path = /dev/video2`
  * `dark_threshold = 80` (nodig voor infraroodbeeld in donkere ruimtes)
  * `timeout = 6` (geeft voldoende tijd om het gezicht te scannen)
* **PAM-koppeling voor terminal (`sudo`) en inlog-/vergrendelscherm (`common-auth`):**
  * `/etc/pam.d/sudo`: `auth sufficient /usr/local/lib/x86_64-linux-gnu/security/pam_howdy.so`
  * `/etc/pam.d/common-auth`: `auth sufficient /usr/local/lib/x86_64-linux-gnu/security/pam_howdy.so`
