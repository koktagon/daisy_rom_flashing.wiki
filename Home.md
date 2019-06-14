**# Daisy ROM flashing**

How to flash a custom ROM on a Mi A2 Lite:

Step 0. Find a ROM, make sure you have the correct stock ROM as base (for Pie ROMs, 10.0.3.0.PDLMIXM as base is recommended)

Step 1. Download offain's TWRP 3.3.1-0 (available on XDA or through the #twrp command in the Mi A2 Lite Global Telegram group: https://t.me/mia2lite_global)

Step 2. Download ADB and fastboot (google es tua amigo)

Step 3. Place TWRP img (and optionally installer ZIP), ROM and any extra ZIPs in the same folder as ADB and fastboot (saves some time on typing commands)

Step 4. Open CMD in the location of ADB and fastboot

Step 5. Enter this command: `fastboot boot twrp-daisy-3.3.1-0-offain.img`

Step 6. In TWRP on your phone, go to wipe > Format Data, type yes and confirm

Step 7. In CMD use adb push to place the ZIPs on your phone's internal storage: `adb push filename.zip /sdcard`

Step 7.5. Make sure you aren't an idiot and just copypasted that without changing the filename

Step 8. Flash ROM and optionally TWRP and force encryption disabler (the latter can also be flashed after you change slot)

Step 9. Go to Reboot > under "Active Slot: *" tap on whatever is not your active slot (if it says active slot A, select slot B, if active slot is B, select slot A)

Step 10. go back, select recovery if you flashed TWRP previously, if not select bootloader and boot back into TWRP via fastboot

Step 11. Flash any additional things you'd like in your system (custom kernel, Magisk, GApps, force encryption disabler if you wish to, etc.)

Step 12. Select reboot system after your last flash or go back, select Reboot > System

Step 13 (optional). Hope to whatever higher being you believe in it actually boots up (usually takes around 2-3 minutes for the first boot)

congrats you did it, if you bricked your phone it's not my problem.