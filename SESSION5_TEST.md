# HERO5 Session BLE diagnostic A1

Based on main 5cb176bd094b9ee734a2daff509b125d6b35b536. Bench only; do not use for flight until recording and reconnect have been tested. This is deliberately a legacy-only GoPro backend, not a normal CamBuddy release.

- Configure using the normal Easy Config page: https://alfonsogordon.github.io/FPV-CamBuddy/config.html
- Back up settings first; use only one powered GoPro. Set camera type to GoPro, put Session in GoPro App pairing mode, and turn off Wake Guard temporarily if unknown advertisements are ignored. Other cameras must be off since disabling Wake Guard can wake nearby cameras.
- USB serial at 115200: capture boot, scanning, pairing, characteristic discovery, hardware info, status queries, and start/stop during a props-off bench test. Disconnect configurator before opening a serial monitor. Redact addresses/serials before sharing logs.
- Test uses legacy bonding, default ATT MTU, FEA5 discovery fallback, read-only status poll with legacy recording ID 8, verified status before READY, and identical existing shutter byte encoding. No modern LED keepalive or preset registration.
- We have not verified that periodic status queries keep the camera awake; no successful status means reconnect after eight seconds.
- Revert by flashing the normal stable flasher and restoring saved settings. Avoid erasing board settings unless deliberately resetting bonds/configuration.

Sources: https://github.com/KonradIT/goprowifihack/blob/master/Bluetooth/bluetooth-api.md
