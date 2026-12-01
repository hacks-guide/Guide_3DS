# Formattazione SD (Linux)

## Lettura necessaria

Questa è una sezione aggiuntiva per la formattazione di una scheda SD per il 3DS.

Se il 3DS riconosce già la scheda SD, questa parte non è necessaria.

::: warning

Questa pagina è solo per utenti Linux. Se non stai utilizzando Linux, puoi seguire la guida alle pagine [Formattazione SD (Windows)](formatting-sd-(windows)) o [Formattazione SD (Mac)](formatting-sd-(mac)).

:::

::: warning

Formatting an SD card will remove all of its contents. If you have files that you wish to keep, back them up to your computer before following these instructions.

:::

::: info

Several Linux distributions provide more user-friendly methods for formatting SD cards than this guide provides, some of which can be [found here](https://wiki.hacks.guide/wiki/Formatting_an_SD_card/Linux). In particolare, se usi SteamOS (ad esempio con Steam Deck o Steam Machine), consulta la pagina [Formattazione SD (KDE Partition Manager)](formatting-sd-(kde)).

:::

## Istruzioni

1. Make sure your SD card is **not** inserted
2. Open a Terminal window, type `watch lsblk`, then press Enter
3. Insert the SD card and watch for a new device appearing in lsblk
4. Observe the output for the new device. Dovrebbe corrispondere a qualcosa del genere:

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
    - 2GB or smaller: `sudo mkfs.vfat /dev/<device name> -s 64 -F 16`
    - 4GB to 64GB: `sudo mkfs.vfat /dev/<device name> -s 64 -F 32`
    - 128GB or larger: `sudo mkfs.vfat /dev/<device name> -s 128 -F 32`
11. Type `sudo eject /dev/<device name>`, press Enter, then remove and reinsert the SD card
12. If the SD card had any files and folders on it before the format, copy everything from your backup to the SD card

## Risoluzione dei problemi

- La scheda SD continua a non venire rilevata dalla console o continua a mostrare una capacità errata dopo la formattazione
  - La tua scheda SD potrebbe essere partizionata o avere spazio non allocato. Segui le istruzioni [qui](https://wiki.hacks.guide/wiki/SD_Clean/Linux) per riformattare la tua scheda SD.
