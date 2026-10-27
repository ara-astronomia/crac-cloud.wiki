# Stato Alimentazione - UPS

## Descrizione

La sezione Stato Alimentazione monitora in tempo reale lo stato dei gruppi di continuità (UPS) installati nell'osservatorio. Sono presenti due UPS distinti, uno per la **Cupola** e uno per la **Sala Controllo**, ciascuno monitorato in modo indipendente.

<img width="1093" height="129" alt="CRAC_Cloud_Stato_Alimentazione-UPS" src="https://github.com/user-attachments/assets/65840cab-ddf2-4d8b-a6e0-2c1af0830032" />

---

## Informazioni visualizzate

Per ciascun UPS sono visualizzate due informazioni:

**Batterie** — percentuale di carica residua della batteria, espressa in percentuale e rappresentata graficamente tramite una barra di avanzamento. Il colore della barra è indicativo del livello di carica:

Stato | Intervallo
-- | --
Verde | 75% - 100%
Giallo | 50% - 75%
Rosso | 0% - 50%

**Tensione Rete** — tensione della rete elettrica in ingresso all'UPS, espressa in Volt. Consente di verificare la qualità della fornitura elettrica e di rilevare eventuali anomalie di tensione. È una diagnostica: non ha soglie di sicurezza e non fa mai scattare la chiusura d'emergenza.

---

## Soglie di sicurezza

CRaC monitora continuamente lo stato degli UPS, separato dalle bande colorate dei grafici. La chiusura d'emergenza scatta al `critical_battery_percentage` configurato (60%), oppure quando un UPS resta a batteria oltre il tempo configurato, o quando il suo stato non è leggibile da troppo tempo con il tetto aperto. La procedura è descritta nella sezione [Sequenza operativa](https://github.com/ara-astronomia/crac-cloud/wiki/01-%E2%80%90-Sequenza-operativa), e avviene indipendentemente dalle condizioni meteorologiche.

---

## Avvisi

Lo stato degli UPS è riportato anche nel pannello **Stato di CRaC** in cima alla pagina:

- **UPS in condizione critica** — un UPS è in condizione critica: la chiusura d'emergenza parte da sola
- **UPS non leggibile o con dati mancanti** — un UPS non risponde o i suoi dati sono incompleti

---

## Frequenza di aggiornamento

I dati degli UPS vengono aggiornati ogni 30 secondi, in quanto la variazione dello stato della batteria e della tensione di rete è un fenomeno lento che non richiede un monitoraggio più frequente.
