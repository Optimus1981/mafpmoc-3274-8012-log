# Microarray MAFP MOC Fingerprint Sensor (3274:8012) - Linux Debug Log

Dit project bevat de debug-logs en testresultaten voor de USB-vingerafdrukscanner **MicroarrayTechnology MAFP General Device (`3274:8012`)** onder Linux (`libfprint 1.94.100`).

## Hardware-gegevens
* **USB ID:** `3274:8012`
* **Driver:** `mafpmoc` (`libfprint 1.94.100`)
* **Serienummer:** `1120050901090314`

## Probleemomschrijving
Bij het opstarten (`mafp_probe`) wordt de sensor herkend en het serienummer uitgelezen. Zodra `fprintd-enroll` wordt gestart, loopt de handshake vast in `MAPF_INIT_STATES` (state 3) met een USB time-out.

## Debug-uitvoer (`G_MESSAGES_DEBUG=all`)
    (fprintd:5581): libfprint-mafpmoc-DEBUG: serial: 1120050901090314
    (fprintd:5581): libfprint-SSM-DEBUG: [mafpmoc] MAPF_INIT_STATES entering state 0
    (fprintd:5581): libfprint-SSM-DEBUG: [mafpmoc] MAPF_CMD_TRANSFER_STATES entering state 0
    (fprintd:5581): libfprint-mafpmoc-DEBUG: error: 2, transfer timed out
    (fprintd:5581): libfprint-SSM-DEBUG: [mafpmoc] SSM MAPF_CMD_TRANSFER_STATES failed in state 1 with error: transfer timed out
    (fprintd:5581): libfprint-mafpmoc-DEBUG: handshake fail
    (fprintd:5581): libfprint-SSM-DEBUG: [mafpmoc] SSM MAPF_INIT_STATES failed in state 3 with error: transfer timed out

## Status
* [ ] Testen met vervangende USB-vingerafdrukscanner om hardwaredefect uit te sluiten.

## Gerelateerde documentatie in deze repository
* [Lenovo Performance IR Camera - Dual-Boot & Howdy Setup](./lenovo-ir-camera-setup.md)
* [Udev USB-autosuspend regel voor Microarray 3274:8012](./99-microarray-reset.rules)
