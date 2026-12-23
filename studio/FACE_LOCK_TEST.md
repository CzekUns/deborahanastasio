# Face Lock 0.7 — verifica tecnica

## Come provarlo
Aprire `studio/`, importare un video, scegliere **Camera**, mettere in pausa su un fotogramma nitido, premere **Tocca il volto** e toccare il volto. Premere **Analizza tutta la clip**. Il punto selezionato viene mantenuto come ancora temporale; la scansione usa i timestamp dei fotogrammi presentati dal decoder. Il tracking avviene nel browser; il video non viene inviato a servizi esterni.

Default: zoom 125%, rigidità 90%, zoom adattivo attivo (limite 280% per non degradare eccessivamente l'immagine). Il rilevatore MediaPipe è facoltativo e viene caricato dalla CDN quando attivato. Disattivandolo si usa il tracciamento locale della texture intorno al punto; non è un rilevatore di volti in senso semantico. L'analisi usa entrambe le direzioni temporali. I punti incerti sono interpolati e segnalati; **Correggi qui** permette di correggere la traiettoria nell'intervallo ±1,2 s senza rifare la scansione. Anteprima ed esportazione applicano lo stesso crop.

## Test effettuati (23 dicembre 2026)
Browser: Chrome Headless Shell 131.0.6778.85, modello MediaPipe 0.10.21 reale; per il test i file originali del modello sono stati serviti da una copia locale per evitare dipendenza dalla rete.

| Test | Esito |
| --- | --- |
| Estratto 7 s da `deborah_media/AQNXFOCJHgNHNgGljCNciKX6gMVnHxlx0eNYs27tPjhC2ahiAcEqIIOTEelmlpgR4KsLA2ZyoBGnn_Dj1gOER0it3o5XzYIYcZ1cAHU.mp4`, dal secondo 8; volto selezionato a t=3 s, x=.47, y=.38 | 210/210 fotogrammi a 30 fps; 132 rilevamenti volto, 67 punti tramite movimento locale, 11 interpolati. Nessun salto del browser. |
| Estratto 5 s da `deborah_media/AQNaZpAdoFfd0VXdn0SLpQzMcJ_bFDlhlMvx4UQJXLFm3GkIZUpRxTsMSwUHyrMPaSVDCt5qX7ECfZsAYtHvSBhKzy1yOdtUE5TxyHk.mp4`, dal secondo 1; t=2 s, x=.72, y=.50; AI disattivata | 150/150 fotogrammi, tutti tracciati tramite movimento locale; 0 interpolati, 0 salti. |
| Correggi qui / Azzera correzioni, entrambe le clip | Verificato tramite browser e stato della traiettoria. |
| Export, entrambe le clip | File MP4 decodificabili, 540×960 con audio non silenzioso (VP9/Opus: codec scelti dal browser). Durate 6,97 s e 4,97 s. |

Con `ffprobe -count_frames -select_streams v -show_entries stream=nb_read_frames,avg_frame_rate` sono stati contati i frame delle clip test. Lo stato riporta separatamente i fotogrammi decodificati e i campioni recuperati per eventuali salti.

## Limiti
- Non è un sistema di riconoscimento dell'identità: un volto completamente coperto o un cambio scena può rendere il tracciamento incerto. L'ispezione del video d'esibizione mostra ancora deviazioni quando il microfono copre il volto; usare la correzione locale.
- Non è garantita la decodifica di ogni fotogramma nativo su qualunque dispositivo: se il browser salta dei frame si tenta un recupero temporale; su browser senza requestVideoFrameCallback l'analisi campiona a 30 Hz. L'export usa MediaRecorder in tempo reale, non un encoder offline frame-exact.
- Le prove sono state condotte su due estratti brevi e Chrome desktop, non su Caruso, dispositivi mobili o file da 800 MB; i risultati non attestano qualità assoluta su tutte le clip.
- MediaRecorder dipende dai codec del browser. Per i social preferire l'opzione MP4 H.264/AAC quando disponibile; il MP4 generico può avere codec non supportati dalle piattaforme.
- La cache di movimento monocromatica ha un limite prudenziale di memoria; la risoluzione di ricerca scende per video lunghi. Verificare anteprima prima dell'esportazione.
