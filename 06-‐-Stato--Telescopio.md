# Stato Telescopio

## Descrizione

La sezione Stato Telescopio fornisce informazioni dettagliate sulla posizione e sullo stato operativo della montatura, ed include la visualizzazione della mappa del campo inquadrato e del grafico Airmass.

<img width="752" height="353" alt="CRAC_Cloud_Stato_Telescopio" src="https://github.com/user-attachments/assets/009b3e97-68d9-4123-b3e1-7fea2b7224a6" />

---

## Mappa del campo inquadrato

La mappa mostra un'immagine del cielo nella zona verso cui punta il telescopio, scaricata dal catalogo DSS (Digitized Sky Survey). Sul campo è sovrapposto un rettangolo rosso che rappresenta il campo visivo della camera in uso.

La mappa viene aggiornata automaticamente ogni volta che il telescopio viene puntato verso una nuova posizione. Quando le coordinate non cambiano in modo significativo, la mappa precedentemente generata viene riutilizzata senza effettuare un nuovo download, ottimizzando i tempi di risposta.

In alcune condizioni particolari, al posto della mappa del campo viene visualizzata un'immagine fissa:

- **Telescopio in posizione di Park** — viene visualizzata un'immagine della posizione di parcheggio  (Immagine de aggiungere)

- **Telescopio in posizione di Flat** — viene visualizzata una fotografia del pannello flat (Immagine de aggiungere)

---

## Grafico Airmass

Il grafico mostra l'andamento dell'Airmass (massa d'aria attraversata dalla luce dell'oggetto osservato) nelle 24 ore centrate sull'istante corrente. Sull'asse sinistro è riportato il valore di Airmass, sull'asse destro la corrispondente altitudine in gradi.

Una linea verticale rossa indica l'ora corrente, una linea orizzontale rossa indica il valore di Airmass attuale. Un marcatore triangolare indica la posizione corrente del telescopio nel grafico.

Il grafico consente di pianificare la sessione osservativa valutando il momento migliore per osservare l'oggetto puntato, ovvero quando l'Airmass è minimo (oggetto al culmine).

---

## Informazioni numeriche

Sotto le mappe sono riportate sei etichette:

**Altezza** — altitudine del telescopio in gradi sull'orizzonte.

**Azimuth** — azimuth del telescopio in gradi, misurato da Nord in senso orario.

**Airmass** — valore attuale della massa d'aria attraversata. Per valori superiori a 4, corrispondenti ad altitudini molto basse sull'orizzonte, viene visualizzato il messaggio **"HIGH Airmass"** ad indicare che le condizioni di osservazione non sono ottimali.

**Connessione** — stato corrente della connessione e della posizione del telescopio. I valori possibili sono:

- **Disconnesso** — il telescopio non è connesso
- **INDIGO OFF** — la comunicazione con la montatura è stata persa durante una sessione attiva
- **In Sicurezza** — il telescopio è connesso e si trova ad un'altitudine inferiore alla soglia di sicurezza per la chiusura del tetto
- **Est / Ovest / NordEst / NordOvest / SudEst / SudOvest** — indica il quadrante verso cui punta il telescopio
- **Parked** — il telescopio è in posizione di parcheggio
- **Flatter** — il telescopio è in posizione di acquisizione flat

**Tracking** — indica lo stato dell'inseguimento siderale:

- **Track On** — inseguimento attivo
- **Track Off** — inseguimento disattivo

**Slewing** — indica se il telescopio è in movimento verso una nuova posizione:

- **Slewing On** — telescopio in movimento
- **Slewing Off** — telescopio fermo