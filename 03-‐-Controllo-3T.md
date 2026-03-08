# Pannello Controllo 3T

## Descrizione

Il pannello Controllo 3T è la sezione principale dell'interfaccia e raggruppa i controlli per le tre componenti meccaniche dell'osservatorio: **Tetto**, **Telescopio** e **Tende**. È suddiviso in due aree: la sezione di controllo meccanico a sinistra e il pannello Alimentatori & Luci a destra.

---

## Tetto

Il pannello Tetto mostra lo stato attuale del tetto scorrevole e consente di avviarne l'apertura o la chiusura.

**Stati possibili:**

- **Aperto** — il tetto è completamente aperto
- **Chiuso** — il tetto è completamente chiuso
- **In apertura** — il tetto è in movimento verso la posizione aperta
- **In chiusura** — il tetto è in movimento verso la posizione chiusa
- **Errore** — si è verificato un problema durante il movimento

Il pulsante di controllo è disabilitato durante il movimento del tetto e in presenza di condizioni che ne impediscono l'operazione (vedere la sezione Interblocchi di Sicurezza nella Sequenza Operativa).

---

## Telescopio

Il pannello Telescopio raggruppa i controlli per la connessione e il posizionamento della montatura.

**Pulsante Connetti / Disconnetti**

Consente di stabilire o interrompere la connessione con il software di controllo della montatura. Il pulsante mostra lo stato corrente e cambia etichetta in base alla connessione attiva:

- **Connetti** — il telescopio non è connesso, premere per avviare la connessione
- **Disconnetti** — il telescopio è connesso, premere per interrompere la connessione

**Pulsante Park**

Invia il telescopio alla posizione di parcheggio predefinita. Durante il movimento verso la posizione di park il pulsante risulta disabilitato. Una volta raggiunta la posizione, lo stato di connessione mostrerà "Parked". Il pulsante è abilitato solo quando il telescopio è connesso.

**Pulsante Flat**

Invia il telescopio alla posizione predefinita per l'acquisizione dei flat field e disattiva l'inseguimento siderale (untracking). La disattivazione dell'inseguimento ha lo scopo di mantenere il telescopio fisso sul pannello flat durante le operazioni di configurazione del software di acquisizione, evitando che il campo di vista si sposti dal pannello.

Una volta raggiunta la posizione, lo stato di connessione mostrerà "Flatter".

All'accensione del pannello flat tramite lo switch **Luce Flat**, il sistema riattiva automaticamente l'inseguimento siderale. In questo modo il telescopio si sposta lentamente sul pannello durante l'acquisizione, mediando le eventuali disomogeneità di illuminazione dovute a depositi di polvere o imperfezioni sulla superficie del pannello stesso.

Il pulsante è abilitato solo quando il telescopio è connesso.

---

## Tende

Il pannello Tende consente di attivare o disattivare le tende antivento/paraluce

**Pulsante Attiva / Disattiva**

- **Attiva** — le tende sono disattivate, premere per avviarle. Le tende si posizioneranno automaticamente in base alla posizione corrente del telescopio e si aggiorneranno durante la sessione
- **Disattiva** — le tende sono attive, premere per abbassarle e disattivarle

Il pulsante è abilitato solo quando il tetto è aperto e il telescopio è connesso.

---

## Alimentatori & Luci

Il pannello Alimentatori & Luci è posizionato nella parte destra del Controllo 3T e consente la gestione dell'alimentazione e dell'illuminazione.

**Switch Telescopio**

Controlla l'alimentazione della montatura e della relativa elettronica. Deve essere il primo switch ad essere attivato all'inizio della sessione e l'ultimo ad essere spento al termine.

**Switch Dispositivi**

Controlla l'alimentazione della camera e degli altri dispositivi collegati alla strumentazione.

**Switch Luce Flat**

Controlla l'accensione del pannello flat per l'acquisizione dei flat field.

**Switch Luce Cupola**

Controlla l'illuminazione interna della cupola, utile per le operazioni di manutenzione o per il monitoraggio via webcam durante le operazioni meccaniche.

**Checkbox AutoLight**

Quando attiva, la funzione AutoLight accende automaticamente la luce della cupola durante le operazioni di slew del telescopio, consentendo il monitoraggio della movimentazione tramite le webcam. La luce viene spenta automaticamente al termine dello slew.