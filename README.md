# Archer-C2300-V1-OpenWRT-Full-working-build


This repository is again old after just maybe 1 or 2 days of opening, since I moved on to Linux 6.18. PR #76 is now officially closed by me and will be missed for bringing up b43-next on the C2300 with Linux 6.12. Go ahead to the new repository: NO LINK HERE FARTERYGUY by the way I am roasting myself not you.
The Archer C2300, what I call a Farcher C2300 after my sleep deprivation in my PR #86 https://github.com/aleferri/b43-next/pull/86 is now fully supported unofficially with the 2.4ghz radio, SPEC: BCM4360 with a in-built BCM2069 radio with 802.11ac Wave 1 in 2.4ghz mode 3x3 MIMO 40Mhz stream for the V1  which maxes out at 450 Mbps but boosts to 600 Mbps with NitroQAM on stock firmware, OpenWRT does not support NitroQAM although I will work out on it and the 5ghz radio, BCM4365E with a in-built BCM20693 Radio 802.11ac Wave 2 with MU-MIMO 3x3 stream on the V1 which maxes out at 1300 Mbps but boosts up to 1625 Mbps on NitroQAM. The Archer C2300 V1 also has a BCM 4906 SoC with a clock speed of 1.8 Ghz and 2 cores aka a dual core SoC System-on-Chip. Even more powerful than my Firestick Model E9L29Y aka mantis which has been rooted by me! It also has 512 MB of DDR3 RAM and 128MB of SPI NAND Flash, particularly the Macronix MX30LF1G18AC or ESMT F59L1G81LA. This build also implements a fallback SPROM that b43-next uses incase it fails to read from Fallback SPROM, which for me it always does. No DTS tree for SPROM patch since upstream OpenWrt's BCM4908 DTS (bcm4906-tplink-archer-c2300-v1.dts) does not define a brcm,sprom fixup node on the PCIe bus (0001:01:00.0), so bcma_arch_fallback_sprom returns -22 (-EINVAL) unless bcma-next/sprom.c supplies the fallback directly. The MSI fix also guarentees that the b43-next driver does not print a ERROR: Cannot request IRQ-0 error. The build is also built across bcma-next which does not use B43_KERNEL_BUS=y so that no PLL lock timeout occurs. It also has backported b43-next from Linux 6.18 to Linux 6.12 using PR #76 https://github.com/aleferri/b43-next/pull/76 and it also fixes the FEM issue from PR #108 https://github.com/aleferri/b43-next/pull/108. This build also enables a hardcoded FEM table for the brcmfmac driver to read, since some C2300 units come with bad tp_data from the factory like mine did. So, this build has a FEM table that automatically sets the FEMs to full power. FEM - Front End Module. This same fix was for the 2.4ghz radio too as observed the Netgear R7000's FEM tables from b43-next, the C2300 uses a multi-step process to initialize the FEMs. femctrl = 3, sub = 5. 

No build is here at the moment so please wait for a few hours/minutes/days/years/decades/centuries while I am compiling

A century has passed and now it is December 12 2026 That my .bin has finished at 10:8PM. Tested on the C2300 V1 and now it works out of the box directly with 2.4ghz! No NitroQAM and DTS SPROM fixup though.

These next few steps are copy-pasted from my old README with a few edits.

FOR FLASHING OPENWRT AND REVERTING TO STOCK!

DO NOT FLASH ON V2 SINCE IT DOES NOT HAVE CFE!!!!

This repository is new so don't go ahead to the old repository: Do not click on this: https://github.com/RouteryGuy/Archer-C2300-V1-Firmware-Download-

1. Download the firmware file from here.

2. Rename it to "ArcherC2300v1_tp_recovery"

3. If your PC has file format or whatever it is called turned off, do not add.bin as the bootloader will not accept it.

4. If it is on and you see the file format, make sure .bin is there at the end. Mine has it turned on and flashing is successful.

5. Next, I recommend you to not make it your main router after this and replace it with a better router maybe.

6. Now download a free software like Tftpd64 and make the file directory to whatever folder you kept it in.

7. Next, set your PC's Static IP to 192.168.0.66 (For windows, press WIN+R at the same time or right click on the Windows Start Icon and press Run. Then type ncpa.cpl and once youare in the config menu, Right click on Ethernet, right click on TCP/IPv4 Properties and select properties, then choose set your own IP or whatever it is called.

8. Set the IP to 192.168.0.66, and Subnet Mask will be 255.255.255.0 no default gateway is needed.)

9. Turn off the router.

10. Next, while it is off, press and hold the Reset pin button and turn on the router, until you see the WPS light on at the top.

11. Tftpd64 will start the transfer. Once it is done, you are successfully in OpenWRT!

12. Next to enter OpenWRT, type 192.168.1.1

13. Log into OpenWRT with root, then password root.

14. Now you have wireless freedom and good not garbage range!

To revert back to stock, use the mtd functiom in the SSH terminal.

1. To log in, type ssh root@192.168.1.1

2. It will ask you for a fingerprint thingy or whatever.

3. Type yes.

4. Then type the password "root"

5. Type this command: 
```sh
cat /proc/mtd
```
6. You will see a firmware directory.

7. Then exit the SSH Shell.

8. Once you are out, open the folder of your Archer firmware file. I name it ArcherC2300v1_tp_recovery

9. Type or paste this command:
```powershell
$bytes = [System.IO.File]::ReadAllBytes(".\Your_Firmware_Name.bin")
$text = [System.Text.Encoding]::ASCII.GetString($bytes)
$offset = $text.IndexOf("fwup-ptn")
"Offset in decimal: $offset | Hex: 0x{0:X}" -f $offset
```

10. Replace Your Firmware Name with whatever the file name is.

Note: On most TP-Link Broadcom/SafeLoader images, this prints 131584 (0x20200) or 524800 (0x80200).

11. If it returns -1, use 0x20200 (131584) as the standard TP-Link bootloader skip length.

12. After it is done, then type or paste this command:
```powershell
$inFile  = ".\Your_Firmware_File.bin"
$outFile = ".\ArcherC2300v1_tp_recovery.bin"
$skip    = 0x20200  # Replace with the exact $offset found in Step 1

$bytes = [System.IO.File]::ReadAllBytes($inFile)
$stripped = $bytes[$skip..($bytes.Length - 1)]
[System.IO.File]::WriteAllBytes($outFile, $stripped)
```


Note again: Replace "Your_Firmware_File" with the name but not .bin


Note 2: Please do not change the name of the stripped bootloader bin file.

13. After that, type this command:
```powershell
Get-Item $inFile, $outFile | Select-Object Name, Length
[System.Text.Encoding]::ASCII.GetString([System.IO.File]::ReadAllBytes($outFile)[0..31])
```

Note: ArcherC2300v1_tp_recovery.bin will be smaller than the original file by $skip bytes (e.g., 131,584 bytes smaller),
and the first 32 characters will show fwup-ptn (or your kernel header) instead of U-Boot/CFE strings.

14. After that, download a free software called WinSCP.

15. Then make whatever a session just type the Host, 192.168.1.1, then in username type root and password root.

16. Then drag and drop your stripped firmware file into the tmp folder.

17. Then after that, paste this command:
```sh
mtd -r write /tmp/ArcherC2300v1_tp_recovery.bin firmware
```
Note: If it does not reboot, type:
```sh
reboot
```
And wallah! You are back into Stock firmware.

@RouteryGuy - Firmware Compiler and README Writer along with b43-next driver contributor.
