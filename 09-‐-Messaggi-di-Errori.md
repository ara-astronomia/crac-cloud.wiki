# Messaggi di Errore

## Descrizione

Questa sezione raccoglie i principali messaggi di errore e di avviso che possono comparire nell'interfaccia CRaC, con la relativa spiegazione e le azioni consigliate.

---

## Barra di stato

**Nessun Errore Riscontrato**
Condizione normale, il sistema funziona correttamente.

**Errore di connessione al server**
L'interfaccia non riesce a comunicare con il server di controllo. Verificare che il server sia in esecuzione e che la connessione di rete sia attiva. Ricaricare la pagina dopo aver ripristinato la connessione.

---

## Pannello Tetto

**Errore**
Si è verificato un problema durante il movimento del tetto. Le cause più comuni sono un ostacolo meccanico o il superamento del tempo massimo di movimento configurato. Verificare lo stato fisico del tetto prima di riprovare.

---

## Pannello Telescopio

**Lost**
Il sistema ha perso la comunicazione con la montatura durante una sessione attiva. Verificare la connessione di rete tra il server e il software di controllo del telescopio (Indigo). Potrebbe essere necessario disconnettere e riconnettere il telescopio.

**Errore**
Si è verificato un errore generico nella comunicazione con la montatura. Consultare i log del server per maggiori dettagli.

---

## Mappa del campo

**Telescopio non connesso**
La mappa del campo e il grafico Airmass non vengono generati se il telescopio non è connesso. Connettere il telescopio per visualizzare le mappe.

---

## Airmass

**High Airmass**
Il valore di Airmass supera la soglia di 4, corrispondente ad un'altitudine molto bassa sull'orizzonte. Le condizioni di osservazione non sono ottimali. Attendere che l'oggetto salga di quota o puntare un oggetto diverso.

---

## Dati Meteo

**Condizioni Meteo Non Conosciute**
La stazione meteo non è raggiungibile o i dati ricevuti non sono validi. Verificare il funzionamento della stazione meteo e la connessione di rete. Non avviare sessioni osservative in assenza di dati meteorologici affidabili.

**PERICOLO: Condizioni Meteo Critiche**
Uno o più parametri meteorologici hanno superato la soglia critica. Il sistema avvierà automaticamente la procedura di emergenza. Non è necessario alcun intervento da parte dell'operatore — monitorare la barra di stato per seguire l'avanzamento della procedura.

---

## Note generali

In caso di errori persistenti o comportamenti anomali non descritti in questa sezione, consultare i log del server per una diagnosi più dettagliata. I log sono configurabili tramite le variabili di ambiente `LOG_LEVEL` e `LOG_TO_FILE` descritte nella documentazione di installazione.