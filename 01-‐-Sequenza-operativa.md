# Sequenza Operativa

## Premessa

Per garantire la sicurezza del telescopio e della strumentazione, è fondamentale seguire la sequenza operativa descritta in questa sezione. CRAC implementa una serie di interblocchi automatici che impediscono operazioni non consentite, tuttavia è responsabilità dell'operatore rispettare l'ordine corretto delle operazioni.

---

## Avvio della sessione osservativa

Le operazioni di avvio devono essere eseguite nel seguente ordine:

**1. Alimentazione Telescopio**
Attivare lo switch **Telescopio** nel pannello Alimentatori & Luci. Questo fornisce alimentazione alla montatura e alla relativa elettronica. Verificare che il led di stato diventi verde ("Acceso").

**2. Alimentazione Dispositivi**
Attivare lo switch **Dispositivi** nel pannello Alimentatori & Luci. Questo fornisce alimentazione alla camera e agli altri dispositivi collegati. Verificare che il led di stato diventi verde ("Acceso").

**3. Connessione al Telescopio**
Prima di usare il pulsante di CRaC, collegare la montatura dal pannello di controllo Indigo: aprire la scheda della montatura e attivare l'opzione **Connected** della proprietà CONNECTION.

<img width="960" alt="Indigo" src="immagini/INDIGO_Connessione_Telescopio.png" />

Premere quindi il pulsante **Connetti** nel pannello Telescopio. Il sistema stabilisce la connessione con il software di controllo della montatura (Indigo). Attendere che il bottone della connessione diventi verde e le etichette mostrino lo stato della connessione del telescopio e la posizione corrente del telescopio.

**4. Apertura del Tetto**
Premere il pulsante **Apri** nel pannello Tetto. Attendere che il tetto raggiunga la posizione completamente aperta prima di procedere. Durante il movimento il pulsante risulterà disabilitato.

**5. Attivazione delle Tende**
Premere il pulsante **Attiva** nel pannello Tende. Le tende si posizioneranno automaticamente in base alla posizione del telescopio e si aggiorneranno durante la sessione seguendo il movimento della montatura.

**6. Inizio delle osservazioni**
Il sistema è ora operativo. È possibile controllare il telescopio tramite il software di acquisizione e monitorare lo stato della sessione attraverso l'interfaccia CRaC.

---

## Chiusura della sessione osservativa

Le operazioni di chiusura devono essere eseguite in ordine inverso rispetto all'avvio:

**1. Parcheggio del Telescopio**
Premere il pulsante **Park** nel pannello Telescopio. Attendere che il telescopio raggiunga la posizione di parcheggio. Lo stato di connessione mostrerà "Parked".

**2. Disattivazione delle Tende**
Premere il pulsante **Disattiva** nel pannello Tende. Le tende si abbasseranno completamente prima di consentire la chiusura del tetto.

**3. Chiusura del Tetto**
Premere il pulsante **Chiudi** nel pannello Tetto. Attendere che il tetto raggiunga la posizione completamente chiusa.

**4. Disconnessione dal Telescopio**
Premere il pulsante **Disconnetti** nel pannello Telescopio.

**5. Spegnimento dei Dispositivi**
Disattivare lo switch **Dispositivi** nel pannello Alimentatori & Luci.

**6. Spegnimento del Telescopio**
Disattivare lo switch **Telescopio** nel pannello Alimentatori & Luci.

---

## Interblocchi di sicurezza

CRaC impedisce automaticamente le seguenti operazioni non consentite:

- Il tetto non può essere chiuso se le tende sono attive
- Il tetto non può essere chiuso se il telescopio non è in una posizione sicura: parcheggio, flat, oppure altezza inferiore al valore di sicurezza preimpostato pari a 10°
- Le tende non possono essere attivate se il tetto è chiuso
- Le tende non possono essere attivate se il telescopio non è connesso
- L'apertura del tetto e il movimento delle tende che la seguirebbe sono rifiutati quando le condizioni esterne sono pericolose: meteo critico o non leggibile, UPS in condizione critica o non leggibile. Chiudere è invece sempre permesso
- In caso di condizioni critiche (meteo o UPS), il sistema avvia automaticamente la procedura di emergenza: parcheggio del telescopio, abbassamento delle tende e chiusura del tetto

---

## Procedura di emergenza automatica

In caso di rilevamento di condizioni pericolose — meteo critico (vento eccessivo, pioggia, umidità critica) o UPS in condizione critica (carica sotto soglia, lunga permanenza a batteria, stato non leggibile da troppo tempo con tetto aperto) — CRAC avvia automaticamente la seguente sequenza di emergenza:

1. Parcheggio del telescopio
2. Attesa del completamento del parcheggio
3. Abbassamento e disattivazione delle tende
4. Chiusura del tetto
5. Spegnimento dell'alimentazione del telescopio

Durante la procedura il pannello **Stato di CRaC** in cima alla pagina segnala l'anomalia con i dettagli. Non è necessario alcun intervento da parte dell'operatore.

Se la sequenza non può completare, l'avviso «chiusura d'emergenza bloccata» indica il motivo e l'azione possibile (per esempio abbassare le tende a mano, collegare il telescopio, portare il telescopio in park a mano): l'azione va eseguita in loco, scavalcando CRAC, che poi riprende da solo. Al termine della chiusura il tetto resta chiuso finché la condizione critica non termina. I singoli messaggi sono descritti nella sezione [Messaggi di errore](https://github.com/ara-astronomia/crac-cloud/wiki/09-%E2%80%90-Messaggi-di-Errori).