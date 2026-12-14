# 05 - Immich e il disco esterno

[Torna al README](../README.md)

Volevo tenere le foto del telefono a casa mia, senza pagare un abbonamento. Ho scelto Immich, un'alternativa self-hosted a Google Foto con un'app che carica le foto in automatico. È stata anche la prima volta che ho usato Docker.

## La VM docker01

La documentazione di Immich sconsiglia di installarlo in un container LXC, quindi gli ho dato una VM con Ubuntu Server. L'ho chiamata docker01 perché più avanti ci voglio mettere anche altri servizi in container. Sopra c'è anche Tailscale, così la raggiungo da fuori con il suo indirizzo `100.x.x.x`.

## Il disco esterno

Per le foto uso un disco USB da 8 TB attaccato al mini PC, che avevo già diviso in tre partizioni da circa 2,4 TB. Il database di Immich invece sta sul disco della VM, quindi sull'NVMe.

Ho passato il disco alla VM da Proxmox (Hardware > Add > USB Device) e lì mi sono accorto che Proxmox passa tutto il disco, non una partizione sola: dentro docker01 le vedo tutte e tre. Immich però usa solo quella che ho montato, `sdb1`.

Il primo procedimento che avevo in mano partiva con `parted`, creando una nuova tabella delle partizioni: su `/dev/sdb` avrebbe cancellato tutto. Mi sono fermato prima di lanciarlo. Adesso, prima di qualsiasi comando che scrive su un disco, faccio `lsblk -f` e ricontrollo il nome: `/dev/sdb` è il disco intero, `/dev/sdb1` la prima partizione.

`sdb1` era già ext4 e vuota, quindi niente formattazione. Per montarla a ogni avvio ho aggiunto questa riga in `/etc/fstab`:

```text
UUID=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx   /mnt/immich   ext4   defaults,nofail   0   2
```

Ho messo l'UUID invece di `/dev/sdb1` perché il nome del dispositivo può cambiare tra un riavvio e l'altro, e `nofail` per non bloccare l'avvio della VM se il disco è staccato.

```bash
sudo systemctl daemon-reload
sudo mount -a
df -h /mnt/immich
```

Con `mount -a` ho controllato subito che la riga fosse giusta, invece di scoprirlo al riavvio.

## Docker e Immich

Docker l'ho installato con lo script ufficiale (`get.docker.com`). Immich gira in quattro container: l'applicazione, il riconoscimento di volti e oggetti, il database e una cache. Li avvia tutti il file `docker-compose.yml`, mentre le mie impostazioni stanno nel `.env`.

```bash
mkdir ~/immich-app && cd ~/immich-app
wget -O docker-compose.yml https://github.com/immich-app/immich/releases/latest/download/docker-compose.yml
wget -O .env https://github.com/immich-app/immich/releases/latest/download/example.env
```

Nel `.env` ho cambiato `UPLOAD_LOCATION=/mnt/immich`, per mandare le foto sul disco USB, e ho lasciato il database in `./postgres`.

```bash
sudo docker compose up -d
sudo docker compose ps
```

## Il container che si riavviava di continuo

L'app del telefono diceva "server not reachable". Ho provato dal browser del telefono, poi da quello del laptop e infine sulla VM, dove `docker compose ps` mostrava `immich_server` in restarting e gli altri tre container a posto. Nei log c'era questo:

```bash
sudo docker compose logs --tail 30 immich-server
```

```text
Failed to read (/data/encoded-video/.immich): Error: ENOENT: no such file or directory
```

Era colpa dell'ordine in cui avevo fatto le cose: Immich l'avevo avviato prima di montare `sdb1`. Al primo avvio aveva creato le sue cartelle, ognuna con un file di controllo `.immich`, dentro `/mnt/immich`, che in quel momento era una cartella vuota sul disco della VM. Quando ci ho montato sopra `sdb1` quei file sono rimasti sotto e non si vedevano più, ma il database si ricordava di averli creati. Così a ogni avvio Immich non li trovava (`ENOENT` vuol dire proprio che il file non c'è) e si fermava, per non salvare le foto nel posto sbagliato.

Non avevo ancora caricato niente, quindi ho cancellato il database e l'ho fatto ripartire da zero:

```bash
sudo docker compose down
sudo rm -rf ./postgres
sudo docker compose up -d
```

Ci ho rimesso solo l'account amministratore, che ho rifatto dal browser. Stavolta i file `.immich` sono finiti direttamente su `sdb1`.

## Il telefono

Sul telefono ho installato Tailscale e l'app di Immich. Come server ho messo l'indirizzo Tailscale di docker01 (`http://100.x.x.x:2283`), perché quello di casa (`192.168.0.x`) funziona solo sotto il Wi-Fi di casa. Il primo account, quello amministratore, l'ho dovuto creare dalla pagina web: dall'app non si può.

Prima di toccare il telefono ho copiato tutte le foto su un SSD esterno che tengo scollegato dal resto del sistema. Poi le ho caricate su Immich dall'app e solo dopo le ho cancellate dal telefono. Le foto vecchie adesso sono in due posti: su `sdb1`, tramite Immich, e sull'SSD.
