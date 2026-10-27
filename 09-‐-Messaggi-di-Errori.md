# Messaggi di Errore

## Descrizione

Questa sezione raccoglie i principali messaggi di errore e di avviso che possono comparire nell'interfaccia CRaC, con la relativa spiegazione e le azioni consigliate.

---

## Pannello «Stato di CRaC»

L'etichetta di riepilogo mostra **«Nessun errore riscontrato**» in condizione normale, altrimenti **«N avvisi attivi»**. Ogni avviso è in forma «Componente: descrizione», con severità e conteggio delle occorrenze. I guasti dei singoli componenti (tetto, telescopio, tende) arrivano qui con il nome del componente davanti; le voci specifiche del pannello sono elencate di seguito.

**Errore di connessione al server**
L'interfaccia non riesce a comunicare con il server di controllo. I valori a schermo sono fermi. Verificare che il server sia in esecuzione e che la connessione di rete sia attiva. Ricaricare la pagina dopo aver ripristinato la connessione.

**UPS in condizione critica**
Un UPS è in condizione critica (carica sotto soglia, stato critico o corrente di uscita pericolosa). La chiusura d'emergenza parte da sola: non serve alcun intervento, monitorare l'avanzamento.

**UPS non leggibile o con dati mancanti**
Un UPS non risponde o i suoi dati sono incompleti. Oltre il tempo concesso con il tetto aperto la chiusura d'emergenza parte da sola; finché lo stato non è noto, l'apertura di tetto e tende è rifiutata. Entrambi gli UPS devono essere leggibili e in stato normale perché i comandi tornino disponibili.

**Chiusura d'emergenza bloccata**
Il tetto andrebbe chiuso per una condizione critica (meteo, UPS, dati non disponibili), ma la sequenza non può completare. L'avviso dice il motivo e l'azione possibile:

- posizione del telescopio sconosciuta — collegare il telescopio
- park non raggiunto — portare il telescopio in park a mano
- tende non disattivate — abbassare le tende a mano
- tetto non chiuso o errore interno — verificare il sistema

L'azione indicata va eseguita in loco, scavalcando CRAC; dopo l'intervento crac riprende da solo.

**Chiusura d'emergenza completata**
La chiusura è terminata e il tetto rimane chiuso finché la condizione critica (meteo o UPS) non termina. Avviso informativo: nessun intervento richiesto.

---

## Pannello Tetto

**Errore**
Si è verificato un problema durante il movimento del tetto. Le cause più comuni sono un ostacolo meccanico o il superamento del tempo massimo di movimento configurato. Verificare lo stato fisico del tetto prima di riprovare.

---

## Pannello Telescopio

**INDIGO OFF**
Il sistema ha perso la comunicazione con la montatura durante una sessione attiva. Verificare la connessione di rete tra il server e il software di controllo del telescopio (Indigo). Potrebbe essere necessario disconnettere e riconnettere il telescopio.

**Errore**
Si è verificato un errore generico nella comunicazione con la montatura. Consultare i log del server per maggiori dettagli.

---

## Mappa del campo

**Telescopio non connesso**
La mappa del campo e il grafico Airmass non vengono generati se il telescopio non è connesso. Connettere il telescopio per visualizzare le mappe.

---

## Airmass

**HIGH Airmass**
Il valore di Airmass supera la soglia di 4, corrispondente ad un'altitudine molto bassa sull'orizzonte. Le condizioni di osservazione non sono ottimali. Attendere che l'oggetto salga di quota o puntare un oggetto diverso.

---

## Dati Meteo

**Condizioni Meteo Non Conosciute**
La stazione meteo non è raggiungibile o i dati ricevuti non sono validi. Verificare il funzionamento della stazione meteo e la connessione di rete. Con il tetto aperto, oltre il tempo concesso questa condizione fa partire la chiusura d'emergenza; finché i dati non tornano, l'apertura di tetto e tende è rifiutata.

**PERICOLO: Condizioni Meteo Critiche**
Uno o più parametri meteorologici hanno superato la soglia critica. Il sistema avvia automaticamente la procedura di emergenza. Non è necessario alcun intervento da parte dell'operatore — monitorare il pannello «Stato di CRaC» per seguire l'avanzamento della procedura.

---

## Note generali

In caso di errori persistenti o comportamenti anomali non descritti in questa sezione, consultare i log del server per una diagnosi più dettagliata. I log sono configurabili tramite le variabili di ambiente `LOG_LEVEL` e `LOG_TO_FILE` descritte nella documentazione di installazione.
