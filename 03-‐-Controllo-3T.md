# Pannello Controllo 3T

## Descrizione

Il pannello Controllo 3T è la sezione principale dell'interfaccia e raggruppa i controlli per le componenti meccaniche dell'osservatorio: **Tetto**, **Telescopio**, **Specchio** e **Tende**. È suddiviso in due aree: la sezione di controllo meccanico a sinistra e il pannello Alimentatori & Luci a destra.

<img width="583" height="77" alt="CRAC_Cloud_Stato_Controllo_3T" src="https://github.com/user-attachments/assets/14dc538c-51cc-4c62-bf15-ab0b0aeb4047" />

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

## Specchio

Il pannello Specchio controlla la copertura dello specchio del telescopio.

**Pulsante Apri / Chiudi**

Il pulsante apre e chiude la copertura dello specchio e ne mostra lo stato; l'azione successiva è quella opposta allo stato corrente. Il pulsante è disabilitato quando l'alimentazione del telescopio (switch **Telescopio**) è spenta e durante il movimento della copertura. In caso di errore, il pannello «Stato di CRaC» riporta l'avviso «Copertura specchio: errore».

---

## Tende

Il pannello Tende consente di attivare o disattivare le tende antivento/paraluce

**Pulsante Attiva / Disattiva**

- **Attiva** — le tende sono disattivate, premere per avviarle. Le tende si posizioneranno automaticamente in base alla posizione corrente del telescopio e si aggiorneranno durante la sessione
- **Disattiva** — le tende sono attive, premere per abbassarle e disattivarle

Il pulsante è abilitato solo quando il tetto è aperto e il telescopio è connesso. Inoltre, il movimento verso l'apertura è rifiutato quando le condizioni esterne sono pericolose (meteo o UPS critici o non leggibili): disattivare le tende è invece sempre permesso.

