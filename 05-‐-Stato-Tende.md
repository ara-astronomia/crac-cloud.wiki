# Stato Tende

## Descrizione

La sezione Stato Tende fornisce una rappresentazione grafica e numerica della posizione delle tende antivento e paraluce. Le tende sono due, denominate **Tenda Est** e **Tenda Ovest**, e si aprono in modo indipendente in base alla posizione del telescopio.

---

## Rappresentazione grafica

La grafica mostra una vista frontale stilizzata della cupola con le due tende rappresentate come poligoni. La posizione dei poligoni riflette in tempo reale l'angolo di apertura delle tende:

- A tetto chiuso o tende disattivate, i poligoni rappresentano le tende in posizione abbassata
- All'aumentare dell'angolo di apertura, i poligoni ruotano verso l'alto seguendo il profilo del tetto

Lo sfondo della grafica cambia in base allo stato del tetto:

- **Cielo notturno** — il tetto è aperto
- **Sfondo grigio** — il tetto è chiuso

---

## Informazioni numeriche

Sotto la grafica sono riportate quattro etichette:

**Alt Ovest** — angolo di apertura in gradi della tenda Ovest. Il valore -12° indica la posizione di riposo (tenda abbassata), il valore massimo dipende dalla configurazione dell'osservatorio.

**Alt Est** — angolo di apertura in gradi della tenda Est, con la stessa convenzione della tenda Ovest.

**Tenda Est** — stato operativo della tenda Est.

**Tenda Ovest** — stato operativo della tenda Ovest.

---

## Stati possibili delle tende

- **Disattivata** — la tenda è disabilitata e non risponde ai comandi automatici
- **Disattivazione** — la tenda si sta abbassando per la disattivazione
- **Chiusa** — la tenda è in posizione abbassata
- **Chiusura** — la tenda è in movimento verso il basso
- **Ferma** — la tenda si è fermata durante il movimento
- **Apertura** — la tenda è in movimento verso l'alto
- **Aperta** — la tenda è in posizione di massima apertura
- **Errore** — la tenda ha riportato un errore
- **Pericolo** — la tenda si trova in una posizione di pericolo

---

## Logica di posizionamento automatico

Quando le tende sono attivate, il sistema le posiziona automaticamente in base alla posizione del telescopio secondo la seguente logica:

- La tenda sul lato **opposto** al telescopio viene aperta al massimo
- La tenda sul lato **verso cui punta** il telescopio viene aperta fino all'altitudine del telescopio diminuita di 1°, per garantire che il campo visivo non sia ostruito

Le tende si aggiornano automaticamente durante la sessione osservativa seguendo il movimento della montatura. Un meccanismo di zona morta (dead-band) evita movimenti inutili per variazioni di altitudine del telescopio inferiori alla soglia configurata.

Quando il telescopio si trova in una posizione di azimuth compresa tra le due tende — indicativamente nelle zone del meridiano Nord e del meridiano Sud — entrambe le tende vengono aperte completamente, in quanto in queste posizioni nessuna delle due può ostacolare il campo visivo del telescopio.