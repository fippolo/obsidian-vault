## acquisizione computer
il laptop (prova n. 2026-0001-02) è stato consegnato a Claudio Rozzi in una busta di pluri-ball aperta annotata con "CASO 3/2019 ACME vs GMBH rep. 1/2", la busta oltre a contener il laptop contiene un alimentatore Trust PW-1300p impostato su 16 volt.
il laptop è detenuto dal titolare dell'azienda "GMBH srl" (di seguito GMBH), una prima analisi visiva denota un utilizzo estensivo del portatile che presenta ingenti danni:
- la scocca è piegata nel lato posteriore destro intorno la cerniera dello schermo
- mancano 3 viti nel lato sinistro
- la batteria non si incastra correttamente nel suo scompartimento
- manca un tasto nella tastiera sopra la freccia destra
la batteria risulta guasta e il computer non si accende se non è alimentato dall'alimentatore incluso.
sul poggiapolsi risulta incollato un PostIt con scritto:
```
Admin : "admin"
Mario Rossi : autologin
WIN XP Ok
no WiFi 
```

per l'acquisizione abbiamo deciso di avviare la macchina e di eseguire il boot da un supporto esterno (memoria usb) contenente un sistema operativo, questa pratica ci ha permesso di svolgere l'acquisizione senza mai rischiare di modificare accidentalmente i dati contenuti nella memoria interna del portatile.
Al primo avvio il bios del portatile riporta un errore con il clock interno di sistema indicando che la batteria cmos è assente o scarica ciò implica che la memoria rom contenente la configurazione del bios è stata riportata alle condizioni di fabbrica, non sarà quindi oggetto dell'acquisizione.
il laptop è un IBM R40 Type 2682-CG3 con il numero seriale KBHB634
su uno sticker nel retro è anche riportato un indirizzo mac 00:06:1B:D3:07:DC.
Per effettuare l'acquisizione abbiamo tentato di eseguire il boot nei seguenti sistemi operativi:
- Caine4.0 (32 bit)
- kali-linux-2024.3-live-i386
- grml32-small_2024.02
- SuSe LINUX 7.3 (dvd computer magazine gennaio 2002)
- alpine-standard-3.25.1-x86
i primi tre non sono stati in grado di terminare l'esecuzione di avvio e di quindi fornire un ambiente funzionante sul quale svolgere l'acquisizione dato che durante il processo di boot delle distribuzioni una volta caricato il kernel sulla ram tutte fallivano in un errore `Kernel panic - not syncing: No working init found.` che può essere causato da vari fattori e seppur non si possa affermare con certezza crediamo che la causa più probabile sia l'assenza di memoria ram sufficiente per caricare i sistemi operativi.
SuSe linux 7.3 è stato invece scartato perché non fornisce completamente tutti gli strumenti software necessari per fare un acquisizione ed essendo una versione di 24 anni fa la documentazione è pressocché impossibile da reperire. 
Abbiamo quindi deciso di acquisire la memoria interna del laptop utilizzando alpine linux, scelto per la sua magrezza, non presenta i problemi degli altri sistemi operativi moderni provati e fornisce nella sua distribuzione live (utilizzabile da un supporto esterno senza che sia necessaria alcuna installazione) gli strumenti necessari per fare un' acquisizione.

Una volta nel ambiente cli di alpine abbiamo eseguito i seguenti comandi:
- `lsblk`
	- per identificare le memorie di massa collegate al computer e il loro nome nel sistema operativo concludendo che /dev/sda e la sua partizione principale e unica /dev/sda1 sono l'obbiettivo da acquisire
- `cat /proc/mounts`
	- per verificare che il disco oggetto dell'acquisizione non sia stato montato
- `blockdev --setro /dev/sda`
- `blockdev --setro /dev/sda1`
	- per impostare le memori in read only anche se non sono state montate nel sistema operativo per evitare scritture accidentali
- `fdisk -l`
	- per avere ulteriori informazioni sui dischi connessi
- inserito una secconda memoria usb sull'altra porta libera del portatile
- `cat /proc/partitions`
	- per identificare la chiavetta appena inserita
- `mkdir /mnt/acq`
	- per creare la cartella su cui verrà montata la partizione principale e unica della chiavetta
- `mount -t exfat /dev/sdd1 /mnt/acq`
	- montare la memoria usb esterna su cui verrà salvata l'acquisizione
- `cat /sys/block/sda/device/model`
	- per identificare il modello del disco rigido soggetto al acquisizione. Risultato essere un HITACHI DK23EA-3
- `cat /sys/block/sda/queue/logical_block_size`
	- per identificare la dimensione dei blocchi 
- `dd if=/dev/sda of=/mnt/acq/R40-int.raw bs=512 conv=noerror,sync 2>/mnt/acq/R40-int.log`
- `dd if=/dev/sda of=/mnt/acq/R40-int2.raw bs=512 conv=noerror,sync 2>/mnt/acq/R4-int2.log`
- `dd if=/dev/sda of=/mnt/acq/R40-int3.raw bs=512 conv=noerror,sync 2>/mnt/acq/R40-int3.log`
	- questi sono i comandi utilizzate per creare le 3 copie delle immagini del disco fino al primo errore di I/O dovuto al deterioramento meccanico ed elettronico di un hard disk così vecchio
- `cd /mnt/acq`
	- spostare la working dir del terminale sulla chiavetta che ha ricevuto le immagini
- `sha256sum R40-int.raw > R40-int.sha256`
- `sha256sum R40-int2.raw > R40-int2.sha256`
- `sha256sum R40-int3.raw > R40-int3.sha256`
	- calcolare gli hash delle copie e salvarli (sono tutte uguali)
- `cd /`
	- riportare la working dir del terminale sul root del filesystem live 
- `umount /mnt/acq`  
	- espellere la chiavetta cone le tre acquisizioni
- a questo punto viene rimossa la chiavetta e inserita un altra identica ma vuota
- `mount -t exfat /dev/sdd1 /mnt/acq`
	- idem a sopra ma cona la nuova chiavetta
- `cd /mnt/acq`
	- idem a sopra
- `dd if=/dev/sda of=/mnt/acq/R40-full.raw bs=512 conv=noerror,sync 2>/mnt/acq/R40-full.log`
	- identico ai comandi dd precedenti ma utilizzando conv=noerror,sync quando c'è un errore di lettura probabilmente dovuto a bad sectors dd riempre i dati non reperibili con 0 e continua a tentare la lettura di tutto il disco risultando in un immagine complenta
- `sha256sum R40-full.raw > R40-full.sha256`
	- calcolo e salvo l'hash in sha256 dell'immagine completa
- `stat -c %s /mnt/acq/R40-full.raw`
	- controllo la dimensione dell'immagine per verificare che sia stato copiato l'intero disco
- `cd /`
	- idem a sopra
- `umount /mnt/acq`
	- idem a sopra
- `poweroff`
	- spengo la macchina


da notare che sarebbe stato opportuno verificare che l'immagine creata fosse identica bit per bit al disco utilizzando l'hash sha 256 con il comando `sudo sha256sum /dev/sda /mnt/acq/R40-full.raw | tee /mnt/acq/R40-full.sha256`
ma non è stato possibile, visti gli errori nella lettura dell'hard disk è impossibile calcolarne l'hash e anche se si riuscisse i dati al suo interno possono risultare diversi se letti in diversi momenti anche se nulla ha concretamente cambiato il contenuto della memoria