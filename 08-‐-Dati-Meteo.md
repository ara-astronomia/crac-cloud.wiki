# Dati Meteo

## Descrizione

La sezione Dati Meteo visualizza le condizioni meteorologiche rilevate dalla stazione meteo dell'osservatorio. I dati vengono aggiornati ogni 60 secondi.

<img width="1123" height="218" alt="CRAC_Cloud_Stato_Meteo" src="https://github.com/user-attachments/assets/770cd150-37f3-43d8-b0e1-8754e8982546" />

---

## Indicatore condizioni generali

In cima alla sezione è riportato un indicatore testuale delle condizioni meteorologiche generali:

- **Condizioni Meteo Adeguate** — le condizioni sono idonee per l'osservazione
- **Attenzione: Condizioni Meteo in Peggioramento** — uno o più parametri si avvicinano alle soglie di attenzione
- **PERICOLO: Condizioni Meteo Critiche** — uno o più parametri hanno superato la soglia critica. Il sistema avvia automaticamente la procedura di emergenza
- **Condizioni Meteo Non Conosciute** — la stazione meteo non è raggiungibile o i dati non sono disponibili

---

## Gauge meteorologici

Sono presenti sei gauge analogici, ciascuno dedicato ad un parametro meteorologico:

**Temperatura** — temperatura esterna in gradi Celsius.

**Umidità** — umidità relativa dell'aria in percentuale.

**Vento** — velocità del vento in km/h.

**Raffiche** — velocità massima delle raffiche di vento in km/h.

**Pressione** — pressione atmosferica in hPa.

**Pioggia** — intensità delle precipitazioni in mm/h.

Ciascun gauge è suddiviso in settori colorati che indicano visivamente le soglie di attenzione e di pericolo configurate per quel parametro. La lancetta indica il valore attuale.

---

## Tendenza barometrica

In cima alla sezione è riportata la tendenza barometrica delle ultime 3 ore, espressa in mmbar. Una tendenza negativa significativa indica un peggioramento delle condizioni meteorologiche in arrivo.

---

## Stazione meteo non disponibile

In caso di mancata disponibilità dei dati dalla stazione meteo, il sistema tratta la condizione come **Condizioni Meteo Non Conosciute**. Per ragioni di sicurezza, in questa condizione l'apertura del tetto e delle tende è rifiutata; se il tetto è aperto e i dati non tornano entro il tempo concesso (5 minuti), la chiusura d'emergenza parte da sola. Si raccomanda di non avviare sessioni osservative in assenza di dati meteorologici affidabili.