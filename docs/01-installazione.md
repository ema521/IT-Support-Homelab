# 01 - L'inizio: installazione di Proxmox

[Torna al README](../README.md)

Pensavo fosse la parte più semplice e invece è stata quella che mi ha fatto perdere più tempo, tra la chiavetta e il BIOS dell'HP.

---

## La chiavetta di installazione

Ho scritto la ISO di Proxmox sulla chiavetta con Rufus. Dopo, Windows la vedeva come un disco da circa 220 KB e non riusciva più a formattarla. Lì per lì ho pensato che si fosse rotta.

Cercando online ho scoperto che non era guasta: la ISO di Proxmox crea delle partizioni che Windows non sa leggere, e per questo la mostrava in quel modo. L'ho recuperata ripulendola con `diskpart`, dal prompt dei comandi come amministratore:

```text
diskpart
list disk
select disk N
clean
create partition primary
format fs=fat32 quick
assign
```

Su `select disk` sono stato molto attento a scegliere il numero giusto, perché `clean` cancella tutto il disco selezionato.

Mi sono segnato una cosa per la prossima volta: quando si scrive questa ISO, Rufus chiede se usare la modalità ISO o DD. Ho letto che per Proxmox va scelta la DD, e che dopo è normale che Windows non legga più la chiavetta.

---

## Il BIOS HP che non parte da USB

Il secondo problema: all'avvio l'HP mi dava sempre "Boot device not found. Please install an operating system.", come se la chiavetta non ci fosse, anche mettendola prima nella priorità di boot.

Ho provato in tanti modi:
- disattivato Secure Boot;
- disattivato HP Sure Start;
- messo il TPM su "Hidden";
- disattivato Fast Boot;
- attivato il boot da USB;
- cambiato porte USB, sia 2.0 che 3.0;
- provato ad avviare direttamente il file `EFI/boot/bootx64.efi` dal menu F9.

Nessuno ha funzionato. Strada facendo ho scoperto un paio di cose su questo BIOS: alcune voci non compaiono finché non si imposta una password di amministratore, e dopo aver cambiato Secure Boot al riavvio chiede di digitare un codice numerico per confermare.

Alla fine ho aggirato il problema: ho tolto il disco dall'HP, l'ho collegato a un altro PC con un adattatore SATA-USB, ci ho installato Proxmox e poi l'ho rimontato nell'HP. Ha funzionato al primo avvio.

---

## Il primo accesso all'interfaccia web

Al primo login il mio utente veniva rifiutato. Ho scoperto che dipendeva dal campo "Realm": per entrare con `root` serviva "Linux PAM". Approfondendo ho letto che l'altra opzione, "Proxmox VE authentication server", usa gli utenti interni di Proxmox, dove `root` non esiste.

## Alcuni upgrade hardware sull'host

Modello: HP EliteDesk 800 G2 Mini, CPU Intel Core i7-6700T

| Componente | Prima | Dopo | Motivazione |
|---|---|---|---|
| RAM | 2 x 4 GB DDR4-2133 SO-DIMM (SK hynix HMA451S6AFR8N-TF) = 8 GB | 2 x 16 GB DDR4 SO-DIMM Kingston KVR26S19S8/16, 2666 MHz = 32 GB | Eseguire più VM contemporaneamente |
| Disco di sistema | SSD SATA 2,5" Samsung PM871 da 128 GB | SSD NVMe M.2 2280 Samsung PM991A, 512 GB | Maggiore velocità di lettura/scrittura per le VM |
| Scheda Wi-Fi | Assente (solo antenne) | Intel Dual Band Wireless-AC 8260 (M.2 2230) | Connettività wireless dell'host |

Per verificare gli upgrade ho usato questi comandi dalla shell di Proxmox:

```bash
free -h
lsblk -d -o NAME,MODEL,SIZE,TRAN
lspci | grep -i network
```

---

## La password del BIOS dimenticata

Avevo messo una password per entrare nel BIOS e, quando mi è servito tornarci, non me la ricordavo più.

Sugli HP business togliere la batteria CMOS non basta, la password resta. Nella documentazione HP la soluzione è il ponticello PSWD sulla scheda madre.

Ho spento Proxmox dall'interfaccia web (Shutdown sul nodo), così VM e disco di Immich si sono fermati bene, e ho staccato l'alimentatore. Il ponticello è quello blu con scritto E49 / PSWD. Lì accanto c'è un pulsante giallo CMOS che ho lasciato stare: da quello che avevo letto riporta il BIOS alle impostazioni di fabbrica ma la password non la toglie, e in più rischiavo di ritrovarmi la virtualizzazione disattivata.

Tolto il ponticello, ho riacceso e premuto F10: il BIOS si è aperto senza chiedere niente. Poi ho spento e rimesso il ponticello al suo posto.

Una password nuova per ora non l'ho messa. Già che c'ero ho impostato After Power Loss su Power On, così il mini PC si riaccende da solo quando torna la corrente, cosa che mi serviva per l'UPS ([07 - UPS](07-ups.md)).
