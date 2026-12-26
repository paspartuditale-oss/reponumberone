[ScanVoce README(1).html](https://github.com/user-attachments/files/36874622/ScanVoce.README.1.html)   https://paypal.me/nessuno186folgore
# reponumberone
descrive ripondendo alle domande vocali e scritte sui requsiti e configurazione dei sistemi debbian e  linux mint
<!doctype html><html lang="it"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>ScanVoce README</title>
<meta name="claude:search" content="README di ScanVoce, un assistente vocale per Linux che analizza hardware e software su richiesta. Documenta funzioni, installazione e problemi comuni.">
<style>
:root{--bg:#fff;--fg:#1f2328;--c:#f3f4f6;--b:#d0d7de;box-sizing:border-box;padding:env(safe-area-inset-top,0px) 0 env(safe-area-inset-bottom,0px)}
@media(prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#0d1117;--fg:#e6edf3;--c:#161b22;--b:#30363d}}
:root[data-theme="dark"]{--bg:#0d1117;--fg:#e6edf3;--c:#161b22;--b:#30363d}
body{margin:0 auto;max-width:48rem;padding:1.5rem;background:var(--bg);color:var(--fg);font:16px/1.6 system-ui,sans-serif}
a{color:inherit}pre{background:var(--c);padding:1rem;overflow-x:auto;border-radius:6px}code{background:var(--c)}
.w{overflow-x:auto}table{border-collapse:collapse;width:100%}td,th{border:1px solid var(--b);padding:.35rem .6rem;text-align:left}
</style></head><body><h1>ScanVoce</h1>
<p>Assistente vocale per Linux che analizza hardware e software del PC <strong>solo su richiesta</strong>. Progetto dimostrativo per distribuzioni basate su Debian con systemd (pensato per Linux Mint e Ubuntu).</p>
<h2>Cosa fa</h2>
<h3>Analisi hardware</h3>
<ul>
<li>Rileva i dispositivi PCI e USB con il relativo driver.</li>
<li>Legge processore, memoria RAM, spazio su disco, distribuzione e kernel.</li>
<li>Risponde a domande su scheda video, rete, audio, controller di memoria e periferiche USB.</li>
</ul>
<h3>Analisi software</h3>
<ul>
<li>Sistema operativo, kernel e ambiente grafico.</li>
<li>Programmi installati, con la versione quando rilevabile.</li>
<li>Numero di pacchetti installati.</li>
<li>Aggiornamenti disponibili (in base all’ultimo <code>apt update</code>; non li installa).</li>
<li>Servizi attivi e servizi in errore.</li>
</ul>
<h3>Voce e intelligenza artificiale</h3>
<ul>
<li>Riconoscimento vocale in italiano sul PC, con Vosk.</li>
<li>Lettura delle risposte con espeak-ng.</li>
<li>Domande scritte da tastiera.</li>
<li>IA locale con Ollama, oppure Claude se è impostata <code>ANTHROPIC_API_KEY</code>.</li>
</ul>
<h3>Documenti e stampa</h3>
<ul>
<li>Ogni analisi salva un report di testo in <code>Documenti/ScanVoce</code>.</li>
<li>Stampa dell’ultimo report, oppure di un file di testo o PDF, con conferma.</li>
</ul>
<h2>Pulsanti</h2>
<div class="w"><table>
<thead>
<tr>
<th>Pulsante</th>
<th>Funzione</th>
</tr>
</thead>
<tbody>
<tr>
<td>🎤 Parla</td>
<td>Ascolta una domanda</td>
</tr>
<tr>
<td>Hardware</td>
<td>Esegue la scansione completa</td>
</tr>
<tr>
<td>Software</td>
<td>Analizza il software</td>
</tr>
<tr>
<td>Zitto</td>
<td>Interrompe la lettura</td>
</tr>
<tr>
<td>Stampa report</td>
<td>Stampa l’ultimo report creato</td>
</tr>
<tr>
<td>Stampa file...</td>
<td>Sceglie un documento da stampare</td>
</tr>
<tr>
<td>Invia</td>
<td>Invia la domanda scritta</td>
</tr>
</tbody>
</table></div>
<h2>Esempi di richieste</h2>
<ul>
<li>«Analizza l’hardware»</li>
<li>«Mostrami i programmi»</li>
<li>«Ci sono aggiornamenti?»</li>
<li>«Quale scheda video ho?»</li>
<li>«Quanto spazio ho sul disco?»</li>
<li>«Stampa»</li>
</ul>
<h2>Installazione</h2>
<pre><code class="language-bash">git clone https://github.com/TUO_UTENTE/ScanVoce.git
cd ScanVoce
bash installa.sh
</code></pre>
<p>Servono internet e la password di amministratore. Poi apri <strong>ScanVoce</strong> dal menu applicazioni.</p>
<p>Per l’IA locale, installa <a href="https://ollama.com">Ollama</a> ed esegui:</p>
<pre><code class="language-bash">ollama pull llama3.2:1b
</code></pre>
<p>Per usare un altro modello installato, imposta <code>OLLAMA_MODEL</code>.</p>
<h2>Chiavetta USB</h2>
<p>Copia la cartella <code>ScanVoce</code>, compreso il file nascosto <code>.scanvoce</code>, nella radice della chiavetta. Su ogni PC esegui una volta <code>bash installa.sh</code>. Da quel momento l’icona compare sul desktop quando inserisci la chiavetta e sparisce quando la togli.</p>
<h2>File del progetto</h2>
<div class="w"><table>
<thead>
<tr>
<th>File</th>
<th>Utilità</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>scanvoce.py</code></td>
<td>L’applicazione</td>
</tr>
<tr>
<td><code>installa.sh</code></td>
<td>Installa dipendenze, app, icona e rilevatore USB</td>
</tr>
<tr>
<td><code>disinstalla.sh</code></td>
<td>Rimuove l’applicazione, lasciando i report</td>
</tr>
<tr>
<td><code>.scanvoce</code></td>
<td>Riconosce la chiavetta</td>
</tr>
<tr>
<td><code>.gitignore</code></td>
<td>Esclude file locali da Git</td>
</tr>
<tr>
<td><code>.github/workflows/controllo.yml</code></td>
<td>Controlla la sintassi su GitHub</td>
</tr>
<tr>
<td><code>LICENSE</code></td>
<td>Licenza MIT</td>
</tr>
</tbody>
</table></div>
<h2>Funzioni del codice</h2>
<div class="w"><table>
<thead>
<tr>
<th>Funzione</th>
<th>Cosa fa</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>run</code></td>
<td>Esegue un comando di sistema</td>
</tr>
<tr>
<td><code>leggi</code></td>
<td>Legge un file di sistema</td>
</tr>
<tr>
<td><code>scansiona</code></td>
<td>Raccoglie i dati hardware e di sistema</td>
</tr>
<tr>
<td><code>software</code></td>
<td>Raccoglie programmi, aggiornamenti e servizi</td>
</tr>
<tr>
<td><code>salva_documento</code></td>
<td>Crea il report di testo</td>
</tr>
<tr>
<td><code>chiama</code></td>
<td>Effettua le richieste ai servizi IA</td>
</tr>
<tr>
<td><code>chiedi_ia</code></td>
<td>Interroga Claude o Ollama</td>
</tr>
<tr>
<td><code>elabora</code></td>
<td>Interpreta la richiesta e sceglie l’azione</td>
</tr>
<tr>
<td><code>parla</code></td>
<td>Legge un testo ad alta voce</td>
</tr>
<tr>
<td><code>zitto</code></td>
<td>Ferma la voce</td>
</tr>
<tr>
<td><code>ascolta</code></td>
<td>Trascrive la voce dal microfono</td>
</tr>
<tr>
<td><code>avvia_gui</code></td>
<td>Costruisce e avvia la finestra</td>
</tr>
</tbody>
</table></div>
<h2>Strumenti usati</h2>
<p>Python 3, Tkinter, Vosk, espeak-ng, <code>arecord</code>, <code>lspci</code>, <code>dpkg</code>, <code>apt</code>, <code>systemctl</code> e CUPS (<code>lp</code>, <code>lpstat</code>).</p>
<h2>Privacy</h2>
<p>Con Ollama i dati restano sul PC. Con <code>ANTHROPIC_API_KEY</code>, le domande e i dati tecnici necessari alla risposta vengono inviati ad Anthropic (servizio a pagamento). I report contengono informazioni sul PC: controllali prima di condividerli.</p>
<h2>Problemi comuni</h2>
<div class="w"><table>
<thead>
<tr>
<th>Problema</th>
<th>Soluzione</th>
</tr>
</thead>
<tbody>
<tr>
<td>L’IA non risponde</td>
<td>Controlla i modelli con <code>ollama list</code></td>
</tr>
<tr>
<td>Non senti la voce</td>
<td>Prova <code>espeak-ng -v it "prova"</code></td>
</tr>
<tr>
<td>Non stampa</td>
<td>Controlla le stampanti con <code>lpstat -e</code></td>
</tr>
<tr>
<td>Icona non visibile</td>
<td>Abilita le icone sul desktop e consenti l’avvio</td>
</tr>
</tbody>
</table></div>
<h2>Disinstallazione</h2>
<pre><code class="language-bash">bash disinstalla.sh
</code></pre>
<h2>Licenza</h2>
<p>MIT, vedi il file <code>LICENSE</code>.</p></body></html>https://paypal.me/nessuno186folgore
