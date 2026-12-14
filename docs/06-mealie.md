# 06 - Mealie, le ricette di famiglia

[Torna al README](../README.md)

Volevo un posto dove raccogliere le ricette e modificarle insieme a famiglia e amici, senza pagare niente. Ho scelto Mealie e l'ho messo su una VM tutta sua, separata da docker01: lì ci sono le foto di Immich e preferivo non toccarle.

## La VM

La VM si chiama `mealie` e ha Ubuntu Server. Stavolta l'opzione QEMU Agent di Proxmox l'ho attivata subito, alla creazione, e dentro ho installato `qemu-guest-agent`. Prima di andare avanti ho fatto uno snapshot chiamato `base`, così se rompevo qualcosa potevo tornare indietro.

Ci lavoro in SSH dal laptop con Linux Mint. Docker questa volta l'ho preso dai pacchetti di Ubuntu invece che dallo script ufficiale, così si aggiorna con il resto del sistema:

```bash
sudo apt install -y docker.io docker-compose-v2
sudo docker run --rm hello-world
```

Il mio utente non l'ho aggiunto al gruppo `docker` e uso sempre `sudo docker`: stare in quel gruppo vale quanto avere i permessi di root.

## Il docker-compose.yml

Sta tutto in `~/mealie`: il file compose e la cartella `data/` con ricette, foto e database.

```yaml
services:
  mealie:
    image: ghcr.io/mealie-recipes/mealie:v3.33.0
    container_name: mealie
    restart: always
    ports:
      - "127.0.0.1:9925:9000"
    volumes:
      - ./data:/app/data/
    environment:
      ALLOW_SIGNUP: "false"
      PUID: 1000
      PGID: 1000
      TZ: Europe/Rome
      BASE_URL: https://mealie.<tailnet>.ts.net
```

La riga a cui tengo di più è `127.0.0.1:9925:9000`: Mealie risponde solo dall'interno della VM e dalla rete di casa non ci arriva nessuno. A pubblicarlo ci pensa Tailscale. `ALLOW_SIGNUP: "false"` invece blocca le registrazioni libere.

```bash
sudo docker compose up -d
curl -I http://127.0.0.1:9925
```

## Solo sulla mia rete Tailscale

Tailscale ha due modi per pubblicare un servizio: Funnel, che lo mette su internet, e Serve, che lo rende raggiungibile in https solo dentro la mia rete Tailscale. Non volevo la pagina di login di Mealie esposta su internet, quindi ho usato Serve. Prima ho dovuto attivare MagicDNS e i certificati HTTPS nel pannello di Tailscale, alla voce DNS.

```bash
sudo tailscale serve --bg 9925
```

Mealie adesso si apre su `https://mealie.<tailnet>.ts.net`. Il nome è quello della VM in Tailscale e deve essere uguale a quello scritto in `BASE_URL`; se cambio qualcosa nel file, `sudo docker compose up -d` ricrea il container e le ricette in `data/` restano dove sono.

## Cosa manca

Devo ancora condividere la VM con la famiglia da Tailscale e scrivere le regole di accesso, in modo che da lì vedano solo Mealie. Poi voglio un backup periodico della VM con `vzdump`, su un disco diverso da quello della VM.
