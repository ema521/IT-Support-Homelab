# 07 - UPS e spegnimento automatico con NUT

[Torna al README](../README.md)

Sul mini PC girano le VM e c'è attaccato il disco di Immich, e un blackout improvviso può rovinare i dischi delle VM e i dati. Volevo quindi che, se la corrente manca per più di qualche minuto, tutto si spegnesse in ordine.

Invece di comprare un UPS ne ho recuperato uno che avevo in casa, un Nilox Value 1400 LCD. Gli ho cambiato la batteria e funziona. Al mini PC si collega con un cavo USB-A/USB-B, quello delle stampanti.

## Il driver

Con `lsusb` l'UPS compariva come `0665:5161`. Cercando quell'ID ho trovato che è un chip montato su tanti UPS economici, con il protocollo generico Megatec/Q1, e che la percentuale di batteria che dà è solo una stima fatta sulla tensione. Per questo lo spegnimento l'ho impostato a tempo e non sulla carica.

Per parlare con l'UPS uso NUT (Network UPS Tools), installato sull'host Proxmox, che è il computer collegato via USB:

```bash
apt install nut
```

E in `/etc/nut/ups.conf`:

```text
[nilox]
    driver = nutdrv_qx
    port = auto
    vendorid = 0665
    productid = 5161
    desc = "Nilox Value 1400 LCD"
```

Il driver però non partiva:

```text
libusb1: Could not open any HID devices: insufficient permissions on everything
Driver failed to start (exit status=1)
```

Il driver di NUT non gira come root ma come utente `nut`, e quell'utente non poteva aprire il dispositivo USB. Credo di aver collegato l'UPS prima di installare NUT, quindi la regola udev che dà il dispositivo al gruppo `nut` non era mai stata applicata. L'ho riapplicata:

```bash
udevadm control --reload-rules
udevadm trigger
```

e il driver è partito (`Using protocol: Q1`). Nell'output c'erano anche delle righe `upsnotify` che sembravano errori, ma uscivano solo perché avevo avviato il driver a mano invece che come servizio.

Subito dopo `upsc nilox` rispondeva `Connection refused`. `upsc` non interroga il driver ma upsd, il server di NUT, che era spento: in `/etc/nut/nut.conf` c'era ancora `MODE=none`, e così i servizi non partono. L'ho messo su `MODE=standalone`, visto che UPS, server e monitor stanno sullo stesso computer, e sono passato ai servizi:

```bash
systemctl restart nut-driver.target nut-server.service
upsc nilox
```

Risultato: `ups.status` su `OL` (alimentato dalla rete) e `battery.voltage` a 13.6.

La percentuale di carica all'inizio era sballata, perché NUT non sapeva che la batteria è da 12 V. Gli ho dato io i valori in `ups.conf`:

```text
    default.battery.voltage.nominal = 12
    default.battery.voltage.high = 13.6
    default.battery.voltage.low = 10.4
```

e adesso `upsc nilox battery.charge` mostra una percentuale sensata.

## Lo spegnimento dopo 3 minuti

La parte di spegnimento sta in quattro file. In `upsd.users` c'è l'utente con cui il monitor si collega al server. In `upsmon.conf` ho detto quale UPS sorvegliare e di avvisare upssched quando l'UPS passa in batteria o torna sulla rete. In `upssched.conf` c'è il timer:

```text
AT ONBATT * START-TIMER spegnimento 180
AT ONLINE * CANCEL-TIMER spegnimento
```

Se la corrente non torna entro 180 secondi, lo script `/etc/nut/upssched-cmd` lancia `upsmon -c fsd`, lo spegnimento forzato di NUT.

```bash
chmod +x /etc/nut/upssched-cmd
systemctl restart nut-driver.target nut-server.service nut-monitor.service
```

Le password che stanno in questi file qui non le metto.

## Le VM

Quando l'host si spegne, Proxmox chiede alle VM di spegnersi a loro volta. Per farlo bene ci vuole il QEMU Guest Agent dentro ogni VM, altrimenti Proxmox può solo "premere il tasto di accensione" e il sistema può anche ignorarlo.

L'agente va attivato nelle Opzioni della VM e installato dentro. Dopo aver attivato l'opzione ho spento e riacceso la VM da Proxmox, perché il canale virtuale che usa l'agente viene creato solo quando la VM parte da zero.

Per SRV01, che è Windows, ho scaricato `virtio-win.iso` direttamente nello storage di Proxmox, l'ho messa nel lettore CD della VM e ho installato `virtio-win-guest-tools.exe`, che porta i driver VirtIO e l'agente. I componenti li ho lasciati tutti selezionati; quello che non deve mancare è VioSerial, il canale tra agente e host.

## Il BIOS

Nel BIOS ho messo After Power Loss su Power On (è in [01 - L'inizio](01-installazione.md)), così il mini PC si riaccende quando torna la corrente. Resta un caso scoperto: se la corrente torna prima che la batteria dell'UPS finisca, il PC non ha mai perso alimentazione e resta spento. Dovrei far togliere corrente alle prese dall'UPS dopo lo spegnimento, ma non so ancora se il Nilox accetta questo comando via USB.

## Cosa manca

La prova vera la devo ancora fare: staccare la spina e vedere se dopo 3 minuti VM e host si spengono in ordine e se poi il mini PC riparte. Devo anche controllare l'agente su SRV01 con `qm agent <ID> ping`, provare `qm shutdown <ID>` e attivare "Start at boot" sulle VM che devono ripartire da sole.
