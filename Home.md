# Benvenuto nella Home page di CRAC -Control Remote Astronomical Center

Questa guida descrive l'utilizzo dell'interfaccia utente di **CRAC** (Control Remote Astronomical Center), il sistema di controllo remoto della cupola astronomica dell'Osservatorio Virginio Cesarini di Frasso Sabino. 

CRAC consente di gestire in modo sicuro e coordinato il tetto scorrevole, le tende antivento/paraluce e il telescopio, monitorando in tempo reale le condizioni meteorologiche, lo stato degli alimentatori e dei gruppi di continuità

---
## Panoramica dell'interfaccia

<img width="1095" height="889" alt="image" src="https://github.com/user-attachments/assets/e9d86806-6531-4bd2-b7d1-b27c9794ab8d" />

L'interfaccia è suddivisa in sei sezioni principali, disposte verticalmente nella pagina:

**Barra di stato** — In cima alla pagina, il pannello **Stato di CRaC** riepiloga gli avvisi attivi sui componenti: un avviso per componente con severità e conteggio delle occorrenze, lo storico con orario di inizio e fine, e i dettagli della chiusura d'emergenza. In condizioni normali visualizza «Nessun errore riscontrato».

**Controllo 3T** — Il pannello principale di controllo, suddiviso in quattro aree: Tetto, Telescopio, Specchio e Tende. Da qui è possibile eseguire tutte le operazioni di apertura, chiusura e gestione della sessione osservativa. Nella stessa sezione è presente il pannello **Alimentatori & Luci** per la gestione degli switch di alimentazione, del pannello flat e dell'illuminazione della cupola.

**Stato Tende** — Mostra la rappresentazione grafica della posizione delle tende antivento/paraluce e le relative informazioni di altezza e stato.

**Stato Telescopio** — Mostra la mappa del campo inquadrato (immagine DSS), il grafico Airmass, le coordinate Alt/Az correnti e lo stato della connessione, dell'inseguimento e dello slew.

**Stato Alimentazione - UPS** — Monitora lo stato dei gruppi di continuità della cupola e della sala controllo, mostrando la carica delle batterie e la tensione di rete.

**Dati Meteo** — Visualizza le condizioni meteorologiche in tempo reale tramite gauge analogici per temperatura, umidità, vento, raffiche, pressione e pioggia, con indicazione della tendenza barometrica e delle condizioni generali.

---

## Aggiornamento dei dati

L'interfaccia si aggiorna automaticamente senza necessità di ricaricare la pagina. Ogni sezione ha una frequenza di aggiornamento ottimizzata in base alla natura dei dati:

- **Telescopio** — ogni secondo
- **Tetto, Tende, Pulsanti, Copertura specchio** — ogni 3 secondi
- **UPS** — ogni 30 secondi
- **Meteo** — ogni 60 secondi
- **Grafico Airmass** — ogni 30 secondi
- **Valore numerico di Airmass** — ogni 5 secondi
- **Mappa del campo** — solo quando le coordinate del telescopio cambiano significativamente.

---

## Note di sicurezza

CRAC implementa una serie di interblocchi di sicurezza che impediscono operazioni potenzialmente dannose per il telescopio o la strumentazione. Alcuni comandi risulteranno disabilitati se le condizioni necessarie non sono soddisfatte. Per maggiori dettagli sugli interblocchi e sulla sequenza operativa corretta, consultare la sezione **Sequenza Operativa**.

***
## _**INDICE**_
* [1. Sequenza operativa](https://github.com/ara-astronomia/crac-cloud/wiki/01-%E2%80%90-Sequenza-operativa)
* [2. Barra di stato](https://github.com/ara-astronomia/crac-cloud/wiki/02-%E2%80%90-Barra-di-stato)
* [3. Controllo 3T](https://github.com/ara-astronomia/crac-cloud/wiki/03-%E2%80%90-Controllo-3T)
* [4. Alimentatore e Luci](https://github.com/ara-astronomia/crac-cloud/wiki/04-%E2%80%90-Alimentatore-e-Luci)
* [5. Stato Tende](https://github.com/ara-astronomia/crac-cloud/wiki/05-%E2%80%90-Stato-Tende)
* [6. Stato Telescopio](https://github.com/ara-astronomia/crac-cloud/wiki/06-%E2%80%90-Stato--Telescopio)
* [7. Stato UPS-Tensione di rete](https://github.com/ara-astronomia/crac-cloud/wiki/07-%E2%80%90-Stato-UPS-%E2%80%90-Tensione-di-rete)
* [8. Dati Meteo](https://github.com/ara-astronomia/crac-cloud/wiki/08-%E2%80%90-Dati-Meteo)
* [9. Messaggi di errore](https://github.com/ara-astronomia/crac-cloud/wiki/09-%E2%80%90-Messaggi-di-Errori)

