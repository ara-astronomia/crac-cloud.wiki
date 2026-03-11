<html><head></head><body><h1>Stato Alimentazione - UPS</h1>
<h2>Descrizione</h2>
<p>La sezione Stato Alimentazione monitora in tempo reale lo stato dei gruppi di continuità (UPS) installati nell'osservatorio. Sono presenti due UPS distinti, uno per la <strong>Cupola</strong> e uno per la <strong>Sala Controllo</strong>, ciascuno monitorato in modo indipendente.</p>
<img width="1093" height="129" alt="CRAC_Cloud_Stato_Alimentazione-UPS" src="https://github.com/user-attachments/assets/65840cab-ddf2-4d8b-a6e0-2c1af0830032" />


<hr>
<h2>Informazioni visualizzate</h2>
<p>Per ciascun UPS sono visualizzate due informazioni:</p>
<p><strong>Batterie</strong> — percentuale di carica residua della batteria, espressa in percentuale e rappresentata graficamente tramite una barra di avanzamento. Il colore della barra varia in base al livello di carica:</p>
<ul>
<li><strong>Verde</strong> — carica sufficiente, condizioni normali</li>
<li><strong>Giallo</strong> — carica in diminuzione, prestare attenzione</li>
<li><strong>Rosso</strong> — carica critica, procedere con la chiusura della sessione</li>
</ul>
<p><strong>Tensione Rete</strong> — tensione della rete elettrica in ingresso all'UPS, espressa in Volt. Consente di verificare la qualità della fornitura elettrica e di rilevare eventuali anomalie di tensione.</p>
<hr>
<h2>Soglie di sicurezza</h2>
<p>CRaC monitora continuamente lo stato degli UPS. In caso di carica della batteria inferiore alla soglia critica configurata, il sistema avvia automaticamente la procedura di emergenza descritta nella sezione <strong>Sequenza Operativa</strong>, indipendentemente dalle condizioni meteorologiche.</p>
<hr>
<h2>Frequenza di aggiornamento</h2>
<p>I dati degli UPS vengono aggiornati ogni 30 secondi, in quanto la variazione dello stato della batteria e della tensione di rete è un fenomeno lento che non richiede un monitoraggio più frequente.</p>
<hr>
<h2>Soglie configurate</h2>
<p><strong>Batteria:</strong></p>

Stato | Intervallo
-- | --
Normale | 50% - 100%
Attenzione | 35% - 50%
Critico | 0% - 35%


<p>In caso di tensione al di fuori dell'intervallo normale, la barra di tensione verrà evidenziata in rosso indipendentemente dal valore della batteria.</p></body></html>