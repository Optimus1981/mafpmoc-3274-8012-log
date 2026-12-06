# Blestech Betterlife Fingerprint Sensor (347d:00f0) - Windows & Kali Linux Setup

Documentatie en conclusie na het vervangen van de defecte Microarray-scanner (`3274:8012`) door een **Blestech Betterlife USB Fingerprint Device (`347d:00f0`, chip `0x5f83`, Match-on-Chip)**.

## 1. Conclusie hardwaretest
* **Oude scanner (`3274:8012`):** Hardwarematig defect (`WUDFHost.exe` crashes in Windows en USB-reset loops in Linux).
* **Nieuwe scanner (`347d:00f0`):** Werkt direct en stabiel onder zowel Windows 11 als Kali Linux.

## 2. Windows 11 Installatie
* Wordt herkend in Apparaatbeheer als **Betterlife Fingerprint Device** (zonder foutcodes).
* Zorg dat **Verbeterde aanmeld-beveiliging (ESS)** uitstaat onder *Instellingen → Accounts → Aanmeldingsopties*.
* Herstart zo nodig de service **Windows Biometric Service (`WbioSrvc`)** via `services.msc`, waarna **Vingerafdrukherkenning (Windows Hello)** direct beschikbaar is.

## 3. Kali Linux Installatie (aangepaste `libfprint` MOC-driver)
Omdat standaard `libfprint` het product-ID `347d:00f0` nog niet bevat, is de open-source driver `betterlife-347d-libfprint` (`betterlife347d_moc.c`) aangepast en gecompileerd:

1. **Product-ID `0x00f0` toevoegen aan de Match-on-Chip driver (`0x0302` → `0x00f0`):**
   ```bash
   sed -i 's/0x0302/0x00f0/g' drivers/betterlife347d/betterlife347d_moc.c patches/*.patch
   sed -i 's/0302/00f0/g' udev/*.rules
