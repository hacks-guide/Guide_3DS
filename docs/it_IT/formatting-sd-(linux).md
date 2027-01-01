# Formattazione SD (Linux)

## Lettura necessaria

Questa è una sezione aggiuntiva per la formattazione di una scheda SD per il 3DS.

Se il 3DS riconosce già la scheda SD, questa parte non è necessaria.

::: warning

Questa pagina è solo per utenti Linux. Se non stai utilizzando Linux, puoi seguire la guida alle pagine [Formattazione SD (Windows)](formatting-sd-(windows)) o [Formattazione SD (Mac)](formatting-sd-(mac)).

:::

::: warning

Formattare una scheda SD rimuoverà tutto il suo contenuto. Se hai dei file che desideri tenere, fanne il backup sul tuo computer prima di seguire queste istruzioni.

:::

::: info

Alcune distribuzioni Linux forniscono metodi più semplici da usare per la formattazione delle schede SD rispetto quelli forniti da questa guida, tra cui [questo](https://wiki.hacks.guide/wiki/Formatting_an_SD_card/Linux). In particolare, se usi SteamOS (ad esempio con Steam Deck o Steam Machine), consulta la pagina [Formattazione SD (KDE Partition Manager)](formatting-sd-(kde)).

:::

## Istruzioni

1. Assicurati che la tua scheda SD **non** sia inserita
2. Apri una finestra del terminale, digita `watch lsblk`, poi premi Invio
3. Inserisci la scheda SD e verifica l'apparizione di un nuovo dispositivo su lsblk
4. Osserva l'output associato. Dovrebbe corrispondere a qualcosa del genere:

   ```
   NAME        MAJ:MIN RM   SIZE RO TYPE MOUNTPOINT
   mmcblk0     179:0    0   29.7G  0 disk
   └─mmcblk0p1 179:1    0   29.5G  0 part /run/media/user/FFFF-FFFF
   ```
5. Prendi nota del nome apparso per il dispositivo. Nell'esempio sopra era `mmcblk0p1`, ma potrebbe apparire anche come `sda` o `sdb` se stai usando un adattatore USB
   - Se `RO` è 1, assicurati che il blocco della scheda SD non sia settato (solitamente, la levetta nella posizione 'giù')
6. Premi CTRL + C per uscire da lsblk
7. Se necessario, installa `parted` e `dosfstools` dal tuo package manager
   - Solitamente sono preinstallati nella maggior parte delle distribuzioni
   - Puoi controllarlo eseguendo `sudo parted --help` e `sudo mkfs.vfat` rispettivamente
8. Digita `sudo parted /dev/<nome dispositivo> mklabel msdos`, poi premi Invio
9. Digita `sudo parted -a opt /dev/<nome dispositivo> mkpart primary fat32 0% 100%`, poi premi Invio
10. Digita i seguenti comandi a seconda delle dimensioni della scheda SD, poi premi Invio per riformattare la nuova partizione:
    - 2GB o meno: `sudo mkfs.vfat /dev/<nome partizione> -s 64 -F 16`
    - da 4GB a 64GB: `sudo mkfs.vfat /dev/<nome partizione> -s 64 -F 32`
    - 128GB o più: `sudo mkfs.vfat /dev/<nome partizione> -s 128 -F 32`
11. Digita `sudo eject /dev/<nome dispositivo>`, premi Invio, poi rimuovi e reinserisci la scheda SD
12. Se la scheda SD aveva file o cartelle al suo interno prima della formattazione, ripristinane il contenuto dal tuo backup

## Risoluzione dei problemi

- La scheda SD continua a non venire rilevata dalla console o continua a mostrare una capacità errata dopo la formattazione
  - La tua scheda SD potrebbe essere partizionata o avere spazio non allocato. Segui le istruzioni [qui](https://wiki.hacks.guide/wiki/SD_Clean/Linux) per riformattare la tua scheda SD.
