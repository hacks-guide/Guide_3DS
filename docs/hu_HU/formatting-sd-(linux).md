# SD formázás (Linux)

## Kötelező olvasmány

Ez egy kiegészítő rész az SD kártya formázásához, hogy az működjön a 3DS-el.

Ha a 3DS már felismeri az SD kártyát, ez az útmutató nem szükséges.

::: warning

Ez az oldal Linux felhasználókra vonatkozik. Ha nem Linux rendszeren vagy, kövesd az [SD formázás (Windows)](formatting-sd-(windows)) vagy [SD formázás (Mac)](formatting-sd-(mac)) útmutatókat.

:::

::: warning

Az SD-kártya formázása a kártyán található összes adatot törli. Ha vannak olyan fájlok, amelyeket meg szeretnél megőrizni, készíts róluk biztonsági másolatot a számítógépedre, mielőtt végrehajtod az alábbi utasításokat.

:::

::: info

Számos Linux disztribúció felhasználóbarátabb módszereket kínál az SD-kártyák formázására, mint ez az útmutató, ezek közül néhány [itt található](https://wiki.hacks.guide/wiki/Formatting_an_SD_card/Linux). Különösen, ha SteamOS-t használsz (pl. Steam Deck, Steam Machine), nézd meg az [SD formázása (KDE Partition Manager)](formatting-sd-(kde)) oldalt.

:::

## Lépések

1. Gondoskodj arról, hogy az SD kártya **nincs** bedugva
2. Nyiss meg egy Terminal ablakot, majd írd be a `watch lsblk` parancsot és nyomj Enter-t
3. Helyezd be az SD-kártyát, és figyeld, hogy megjelenik-e egy új eszköz az lsblk listában
4. Figyeld az új eszköz kimenetét. Válaszként valami hasonlót kell kapj:

   ```
   NAME        MAJ:MIN RM   SIZE RO TYPE MOUNTPOINT
   mmcblk0     179:0    0   29.7G  0 disk
   └─mmcblk0p1 179:1    0   29.5G  0 part /run/media/user/FFFF-FFFF
   ```
5. Jegyezd fel a most megjelenő eszköz nevét. A fenti példában ez a `mmcblk0p1` volt, de USB-adapter használata esetén `sda` vagy `sdb` néven is megjelenhet
   - Ha az `RO` 1-re állított, ellenőrizd, hogy a SD kártya zároló csúszka nincs-e bekapcsolva (az 'alsó' pozícióban)
6. Nyomj CTRL + C-t az lsblk-ból kilépéshez
7. Szükség esetén telepítsd a `parted` és a `dosfstools` csomagokat a csomagkezelőd segítségével
   - Ezek a csomagok előre telepítettek a legtöbb disztribúcióban
   - A telepítésüket a `sudo parted --help`, illetve a `sudo mkfs.vfat` parancsok futtatásával ellenőrizheted
8. Írd be a `sudo parted /dev/<device name> mklabel msdos` parancsot, majd nyomj Entert
9. Írd be a `sudo parted -a opt /dev/<device name> mkpart primary fat32 0% 100%` parancsot, majd nyomj Entert
10. Az SD-kártyád méretétől függően írd be az alábbi parancsot, majd nyomd meg az Enter billentyűt az új partíció újraformázásához:
    - 2 GB vagy kisebb: `sudo mkfs.vfat /dev/<partition name> -s 64 -F 16`
    - 4 GB - 64 GB: `sudo mkfs.vfat /dev/<partition name> -s 64 -F 32`
    - 128 GB vagy nagyobb: `sudo mkfs.vfat /dev/<partition name> -s 128 -F 32`
11. Írd be a `sudo eject /dev/<device name>` parancsot, nyomd meg az Enter billentyűt, majd vedd ki és rakd vissza az SD-kártyát
12. Ha az SD kártya tartalmazott adatot a formázás előtt, akkor azokat most másold vissza az SD kártyára

## Hibaelhárítás

- SD kártya továbbra sem detektálható a konzol által, vagy a formázás után továbbra is a rossz kapacitást mutatja
  - Az SD kártyád lehet, hogy partícionált vagy van nem lefoglalt területe. Kövesd a lépéseket [itt](https://wiki.hacks.guide/wiki/SD_Clean/Linux) az SD kártyád újraformázásához.
