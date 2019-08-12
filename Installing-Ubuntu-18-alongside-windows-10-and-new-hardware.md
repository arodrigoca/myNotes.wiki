To do this on new motherboards, you can do this:

-Keep all UEFI options in the BIOS enabled (it usually comes like that by default)
-boot from the usb
-install Ubuntu. Warning: if you install Ubuntu on a different HDD which is not the windows one, you can, but have in mind: default installation of ubuntu will install GRUB on the drive that Ubuntu is, which means that boot will be broken. To fix this: boot from a live USB, download boot-repair, go to advanced options and tell boot-repair to install grub on the HDD in which windows is (you know this by SDA or SDB. You can check it with the built-in disk tool of Ubuntu)
-reboot and change the bios settings so your first UEFI option is Ubuntu.
-next time, grub should come up and let you choose from ubuntu or windows boot loader.