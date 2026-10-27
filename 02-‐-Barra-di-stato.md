# Barra di Stato

## Descrizione

La barra di stato è posizionata in cima all'interfaccia e fornisce un riscontro immediato sullo stato generale del sistema. È sempre visibile indipendentemente dalla posizione nella pagina. È il pannello **Stato di CRaC**: un avviso per componente, con lo storico degli avvisi della sessione e i dettagli della chiusura d'emergenza.

<img width="1384" alt="CRAC_Cloud_Stato_di_CRaC" src="immagini/CRAC_Cloud_Stato_di_CRaC.png" />

---

## Messaggi

In condizioni normali il pannello visualizza il messaggio:

> **Nessun errore riscontrato**

In caso di anomalie o errori rilevati dal sistema, l'etichetta conta gli avvisi attivi («1 avviso attivo», «N avvisi attivi») e sotto l'elenco riporta un avviso per componente, in forma «orario - Componente: descrizione». La severità è evidenziata dal colore: rosso per gli errori, giallo per le condizioni di pericolo, azzurro per le informazioni.

<img width="1384" alt="CRAC_Cloud_Stato_di_CRaC_avviso" src="immagini/CRAC_Cloud_Stato_di_CRaC_avviso.png" />

Un avviso che si ripete non genera nuove righe: accanto al messaggio compare il conteggio delle occorrenze con l'orario dell'ultima. Il riquadro **Storico avvisi**, richiudibile, conserva tutti gli avvisi della sessione con l'orario di inizio e di fine («rientrato alle HH:MM:SS», oppure «in corso»).

Gli avvisi della chiusura d'emergenza riportano i dettagli nel testo: perché il tetto andrebbe chiuso, perché la sequenza è bloccata e quale azione è possibile, oppure per quale condizione il tetto rimane chiuso dopo la chiusura completata. I singoli messaggi sono descritti nella sezione [Messaggi di errore](https://github.com/ara-astronomia/crac-cloud/wiki/09-%E2%80%90-Messaggi-di-Errori).

---

## Note

Il pannello riflette lo stato comunicato dal server di controllo. In caso di perdita di connessione tra l'interfaccia e il server, il pannello lo segnala con gli avvisi di collegamento e i valori a schermo si fermano. In tal caso verificare la connessione di rete e ricaricare la pagina dopo il ripristino.
