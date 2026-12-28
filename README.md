# Nexiquar Desktop ROM 0.1.0 — guida e rischi

ROM Android nostra in forma **modulare**: base AOSP/Pixel GSI (Treble) + overlay Nexiquar
con il nostro Launcher HyperOS 4 come app privilegiata di sistema e default HOME.
Dentro: Desktop Pixel freeform (finestre/taskbar, anche schermo telefono, WiFi/HDMI esterno),
Dynamic Island, gesture nostre, Gaming Boost console, icone ROM, sfondi HyperOS.

## Perché non una system.img già pronta da 3 GB
Una GSI completa va compilata da sorgenti AOSP (centinaia di GB, ore) e firmata;
qui c'è tutto il nostro livello pronto da applicare a una GSI AOSP/Pixel pulita
oppure da installare come modulo Magisk su una ROM già avviata. Il pacchetto contiene:
- `gsi-overlay/` albero system/ da copiare nella system.img GSI
- `magisk-module/` modulo flashabile (launcher privilegiato + props desktop + default HOME al boot)
- `scripts/` backup, applicazione overlay, flash fastboot con controlli

## NON è sicura / non testata
**Non provata su Redmi veri.** Flashare può causare bootloop o brick.
Serve: bootloader sbloccato (sblocco = wipe + possibile perdita garanzia),
backup completo, ROM stock di ritorno scaricata PRIMA, batteria carica.
Mai ribloccare il bootloader con ROM non stock: brick.
Su Redmi Note 10 Pro (sweet) serve GSI Treble arm64 compatibile e vendor stock adeguato;
HDMI via USB-C solo se l'hardware supporta DP Alt Mode (molti Redmi economici no).

## Strada consigliata (meno rischiosa)
1. Backup (scripts/backup-prima-del-flash.sh + copia foto a mano).
2. GSI AOSP/Pixel pulita avviata e funzionante, oppure ROM attuale con Magisk.
3. Installa `magisk-module` da Magisk, riavvia, concedi overlay/accessibilità/notifiche.
4. Desktop: cassetto app -> Desktop Pixel. Schermi esterni: pulsante WiFi/HDMI nel Desktop.

## Strada GSI completa
1. Scarica GSI AOSP/Pixel Treble per il tuo device, verifica Treble/AB.
2. `sudo scripts/apply-to-gsi.sh system.img` (ext4; EROFS richiede rebuild con erofs-utils).
3. `scripts/flash-gsi-fastboot.sh system.img` — wipe incluso, dati persi.

Asset Xiaomi/Pixel rispettivi proprietari, progetto non ufficiale/non affiliato.
