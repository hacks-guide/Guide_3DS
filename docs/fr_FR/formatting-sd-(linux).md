# Formater la SD (Linux)

## Lecture requise

Ceci est une section complémentaire sur comment formater une carte SD pour être compatible avec la 3DS.

Si la carte SD est déjà reconnue par la 3DS, ce guide n'est pas nécessaire.

::: warning

Cette page est seulement pour les utilisateurs de Linux. Si vous n'êtes pas sous Linux, consultez les pages [Formater la SD (Windows)](formatting-sd-(windows)) ou [Formater la SD (Mac)](formatting-sd-(mac)).

:::

::: warning

Formatting an SD card will remove all of its contents. If you have files that you wish to keep, back them up to your computer before following these instructions.

:::

::: info

Several Linux distributions provide more user-friendly methods for formatting SD cards than this guide provides, some of which can be [found here](https://wiki.hacks.guide/wiki/Formatting_an_SD_card/Linux). En particulier, si vous êtes sous SteamOS (par ex. Steam Deck, Steam Machine), consultez la page [Formater la SD (Gestionnaire de partitions de KDE)](formatting-sd-(kde)).

:::

## Instructions

1. Make sure your SD card is **not** inserted
2. Open a Terminal window, type `watch lsblk`, then press Enter
3. Insert the SD card and watch for a new device appearing in lsblk
4. Observe the output for the new device. Il devrait ressembler à quelque chose comme ça :

   ```
   NAME        MAJ:MIN RM   SIZE RO TYPE MOUNTPOINT
   mmcblk0     179:0    0   29.7G  0 disk
   └─mmcblk0p1 179:1    0   29.5G  0 part /run/media/user/FFFF-FFFF
   ```
5. Take note of the name of the device that now appears. In the example above, it was `mmcblk0p1`, but it could also show up as `sda` or `sdb` if you are using a USB adapter
   - If `RO` is set to 1, make sure the SD card lock switch is not engaged (in the 'down' position)
6. Press CTRL + C to exit lsblk
7. If necessary, install the `parted` and `dosfstools` packages using your package manager
   - These packages are preinstalled on most distributions
   - You can check if they are installed by running `sudo parted --help` and `sudo mkfs.vfat`, respectively
8. Type `sudo parted /dev/<device name> mklabel msdos`, then press Enter
9. Type `sudo parted -a opt /dev/<device name> mkpart primary fat32 0% 100%`, then press Enter
10. Depending on the size of your SD card, type the following, then press Enter to reformat the new partition:
    - 2GB or smaller: `sudo mkfs.vfat /dev/<partition name> -s 64 -F 16`
    - 4GB to 64GB: `sudo mkfs.vfat /dev/<partition name> -s 64 -F 32`
    - 128GB or larger: `sudo mkfs.vfat /dev/<partition name> -s 128 -F 32`
11. Type `sudo eject /dev/<device name>`, press Enter, then remove and reinsert the SD card
12. If the SD card had any files and folders on it before the format, copy everything from your backup to the SD card

## Dépannage

- La carte SD reste non reconnue par la console ou continue d'afficher la mauvaise capacité après le formatage
  - Votre carte SD pourrait être partitionnée ou avoir de l'espace non alloué. Suivez les instructions [ici](https://wiki.hacks.guide/wiki/SD_Clean/Linux) pour reformater votre carte SD.
