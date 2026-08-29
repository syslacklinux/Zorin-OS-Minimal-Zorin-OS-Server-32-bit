# Zorin OS Minimal/Zorin OS Server 32-bit
Not affiliated with Zorin OS BTW

For 64 bit Variant https://github.com/syslacklinux/Zorin-OS-Minimal-Zorin-OS-Server

# To Install Zorin OS Minimal 32 Bit
1 Download Zorin OS 15 Lite iso https://sourceforge.net/projects/zorin-os/files/15/Zorin-OS-15.3-Lite-32-bit.iso/download

2 Flash usb to iso

3 Setup Zorin OS Lite 32 Bit

4 After Install Dont Login to desktop

5 ctrl alt f3 then login on tty3

6 Run sudo apt update then run purge command to delete the package and its configuration files
  sudo apt remove --purge zorin-os-lite-desktop xfce4 xfce4-goodies

7 Clean up remaining orphan dependencies by running sudo apt autoremove --purge

8 remove lightdm
  Run sudo systemctl stop lightdm then sudo systemctl disable lightdm then sudo apt remove --purge lightdm lightdm-gtk-greeter then sudo apt autoremove --purge

9 Remove the XFCE Core Session Package sudo apt remove --purge xfce4-session then Clean Up Remaining XFCE Components sudo apt autoremove --purge

10 Reboot

11 Remove GNOME Software and flatpak sudo apt remove --purge gnome-software flatpak

12 You May Stop The Services Of Snap sudo systemctl stop snapd sudo systemctl disable snapd

Purge Snapd (Recommended) sudo apt purge snapd

Clean Up Leftover Directories rm -rf ~/snap sudo rm -rf /var/snap /var/lib/snapd /var/cache/snapd

Autoremove sudo apt autoremove

System Updates: Zorin OS may reinstall Snapd during major upgrades. To prevent this, you can block Snapd from being reinstalled: sudo apt-mark hold snapd

Then reboot

13 You can continue without gui or install other desktop environment or window manager you like

If you are installing Any Desktop Environment You Like Change Desktop Background From Default to Wallpapers From Zorin OS that available on /usr/share/backgrounds by right click then change wallpaper then change Default to Wallpapers From Zorin OS that available on /usr/share/backgrounds

# To Install Zorin OS Server 32 Bit
1 Download Zorin OS 15 Lite iso https://sourceforge.net/projects/zorin-os/files/15/Zorin-OS-15.3-Lite-32-bit.iso/download

2 Flash usb to iso

3 Setup Zorin OS Lite 32 Bit

4 After Install Dont Login to desktop

5 ctrl alt f3 then login on tty3

6 Run sudo apt update then run purge command to delete the package and its configuration files
  sudo apt remove --purge zorin-os-lite-desktop xfce4 xfce4-goodies

7 Clean up remaining orphan dependencies by running sudo apt autoremove --purge

8 remove lightdm
  Run sudo systemctl stop lightdm then sudo systemctl disable lightdm then sudo apt remove --purge lightdm lightdm-gtk-greeter then sudo apt autoremove --purge

9 Remove the XFCE Core Session Package sudo apt remove --purge xfce4-session then Clean Up Remaining XFCE Components sudo apt autoremove --purge

10 Reboot

11 Remove Remove GNOME Software only and keep flatpak and snap sudo apt remove --purge gnome-software

12 Then install any server apps like apache or similar

If you Prefer Server with GUI

Login to zorin os desktop Then install any server apps like apache or similar
