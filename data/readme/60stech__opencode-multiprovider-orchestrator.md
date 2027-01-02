# MultiProvider Orchestrator by 60s Tech

![MultiProvider Orchestrator — plugin per OpenCode](docs/images/social-commenta-mpo.png)

**Plugin/runtime per OpenCode** che coordina agenti di provider diversi: configuri uno o più provider, i modelli vengono letti dinamicamente dall'account/provider, per ogni task definisci una cascata ordinata e, se un provider raggiunge un limite, il lavoro passa al fallback successivo.

> Versione **0.1.36 beta**. Fallback e lettura dei modelli provati in OpenCode 2.7 con account reali (Copilot, OpenRouter, OpenCode). Leggi “Limiti onesti” prima di usarlo su progetti importanti.

## ⚡ Installa il plugin da OpenCode

Prerequisiti: **OpenCode V2**, Node.js 20+, almeno un provider/piano/API key/modello locale.

```powershell
opencode plugin add @60stech/opencode-multiprovider-orchestrator
opencode reload
opencode plugin list
```
Aggiornare all’ultima versione:

```powershell
opencode plugin update @60stech/opencode-multiprovider-orchestrator
opencode reload
opencode plugin list
```


Poi configura provider e cascate. `mpo config` chiede se vuoi wizard **CLI** o interfaccia **Web** locale:

```powershell
npx @60stech/opencode-multiprovider-orchestrator config
```

Se hai installato la CLI globale da npm (`npm install -g @60stech/opencode-multiprovider-orchestrator`) o dal repository clonato (`npm install -g .`), lo stesso comando breve è:

```powershell
mpo config
```

> Pacchetto npm scoped: **`@60stech/opencode-multiprovider-orchestrator`** (organizzazione npm `60stech`). Dopo `plugin add`, esegui prima `opencode reload`: senza reload, `plugin list` può non mostrare ancora il plugin appena installato.
>
> Windows PowerShell: se `opencode` viene bloccato perché `opencode.ps1` non può essere caricato, abilita una volta gli script locali per il tuo utente con `Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned`, riapri PowerShell, oppure usa `opencode.cmd`.

Alternativa GitHub (sempre disponibile dal repository):

```powershell
opencode plugin add github:60stech/opencode-multiprovider-orchestrator
npx --yes github:60stech/opencode-multiprovider-orchestrator config
```

Oppure clone locale:

```powershell
git clone https://github.com/60stech/opencode-multiprovider-orchestrator.git
cd opencode-multiprovider-orchestrator
.\mpo.ps1 setup        # Windows PowerShell
```

```bash
git clone https://github.com/60stech/opencode-multiprovider-orchestrator.git
cd opencode-multiprovider-orchestrator
./mpo.sh setup         # macOS / Linux
```

Configurazione manuale in `opencode.jsonc` globale o di progetto:

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "plugins": ["@60stech/opencode-multiprovider-orchestrator"]
}
```

Rimozione:

```powershell
opencode plugin remove @60stech/opencode-multiprovider-orchestrator
opencode reload
opencode plugin list
```

📘 **Guida beginner scaricabile (PDF):** [docs/guida-multiprovider-orchestrator.pdf](docs/guida-multiprovider-orchestrator.pdf)  
English README: [README.en.md](README.en.md)

## Prima di installare: verifica di affidabilità

1. Leggi i file sciolti nel repository, in particolare `bin/mpo.mjs`, `src/`, `public/` e `agent-pack/`: il codice è visibile, non solo uno ZIP.
2. Controlla strumenti e permessi richiesti: Node.js, OpenCode, eventuale Ollama locale; il server Web ascolta solo su `127.0.0.1`.
3. Cerca script/download esterni: installazioni/aggiornamenti proposti dal wizard vengono mostrati prima e richiedono consenso esplicito; niente installazione silenziosa.
4. Prova prima in un progetto separato/di test, con `--dry-run` o `--mock`, e verifica il diff prima di confermare.
5. Controlla che la configurazione esportata non contenga credenziali: deve contenere solo provider, modelli, endpoint e nomi di variabili ambiente.

Il wizard fa tutto lui, domande minime:
1. rileva OpenCode, Ollama locale e variabili ambiente presenti (**solo nome, mai valore**);
2. chiede **quali provider hai** (Muse, Muse API, Ollama piano mensile Pro/Max/Team, ChatGPT, Claude Code, OpenCode Go, API key, locale…); se scegli Ollama chiede piano e metodo: **consigliato `ollama signin` locale + modelli `:cloud`** oppure diretto API key;
3. **discovery dinamica modelli** per provider (dropdown/selezione dai modelli reali account, mai lista hardcodata; mock solo se richiesto con `--mock`);
4. preset **Bilanciato / Risparmio / Qualità / Locale**;
5. cascate per task precompilate, anteprima + diff, conferma;
6. scrive config + agent-pack con **backup automatico** (rollback: `mpo rollback`), niente edit manuale JSON.

**Attivare MPO:** ogni sessione parte con MPO spento. `/mpo on` lo attiva: da quel momento ogni messaggio passa dall'orchestrazione configurata. `/mpo off` lo spegne e ripristina agente e modello di prima; `/mpo usage` mostra i limiti di ogni account (usati / totale e percentuale) e i token usati da ogni gruppo sul totale, negli ultimi 30 giorni; i limiti del piano Claude li dice Claude Code, che deve essere installato e collegato (`/mpo usage 7`: 7 giorni; `/mpo usage session`: questa sessione; `/mpo usage all`: tutto lo storico); `/mpo costs` confronta la spesa di ogni task con i prezzi dei modelli configurati; `/mpo` mostra lo stato. Sotto il prompt vedi gli agenti in esecuzione con modello e durata; nella barra laterale la cronologia della sessione, con il totale per modello.

**Versione:** `/mpo version` in OpenCode, `mpo version` nella chat di un client API o nel terminale. Indica anche se c'è un aggiornamento.

**Sprechi di token:** `/mpo tips` in OpenCode controlla la sessione aperta e i suoi subagenti. `mpo tips`, scritto nella chat di un client API, analizza quella chat e indica istruzioni troppo lunghe, strumenti mai usati e letture ripetute.

**Fallback suggeriti:** `/mpo models` mostra per ogni gruppo la catena consigliata e il punteggio di ogni modello, confrontata con quella attuale. Pesi: affidabilità 20% e velocità 10%, dai tuoi ultimi 30 giorni; il resto si divide tra qualità pubblica e prezzo, secondo il cursore della pagina Web. Con poche risposte i tuoi dati contano poco. Per Copilot `auto`, che non ha prezzo né punteggio, contano successi, tempi e la qualità media stimata dei modelli scelti da GitHub. I dati non dicono se le risposte erano giuste, e la configurazione non cambia da sola.

**Globale o per progetto:** la configurazione globale sta nella cartella utente e vale per tutti i progetti. Per personalizzarne uno, avvia `mpo config --project` dalla sua cartella (o scegli "Solo questo progetto" nella Web): quella del progetto sostituisce per intero la globale. Senza configurazione propria il progetto eredita la globale. Dopo ogni modifica: `opencode reload`.

Alla fine, nel progetto da PowerShell: `opencode`. Controlli: `mpo doctor` · `mpo test`.

Per modificare la configurazione: `mpo config` chiede l’interfaccia — **1 CLI** wizard con domande/proposte (Invio = scelta consigliata) oppure **2 Web** locale nel browser. Puoi saltare la domanda con `mpo config --cli` o `mpo config --web`. La Web non richiede installazioni specifiche: avvia un server solo su `127.0.0.1`, prova ad aprire il browser già presente e mostra comunque l’URL (default `http://127.0.0.1:4317`; opzioni `--port` e `--no-open`).
Dopo il salvataggio OpenCode viene ricaricato da solo, senza interrompere le sessioni al lavoro (`--no-reload` per evitarlo dalla CLI).
Varianti: `mpo setup --dry-run` (anteprima senza scrivere) · `mpo setup --mock --yes` (demo senza account) · `mpo setup --providers github-copilot,ollama-cloud,ollama --preset bilanciato`.

Prima dei provider OAuth: apri OpenCode una volta e fai `/connect` (Copilot/ChatGPT/Claude Agent). **Ollama Pro/Max/Team è un piano mensile con crediti inclusi**: percorso principale `ollama signin` una volta, server Ollama locale e modelli `:cloud`, **nessuna API key creata/inviata**. Solo se scegli accesso diretto senza installazione locale, imposta `OLLAMA_API_KEY` in env: stessa account/piano/crediti, non un piano pay-as-you-go separato; wizard non la chiede e non la salva.


Orchestratore multi-provider per OpenCode: configuri **1+ provider**, i modelli si scoprono **dinamicamente** dal provider/account (dropdown), per ogni task definisci una **cascata ordinata provider/modello** con fallback su limiti (429/402/quota/crediti/timeout/overload/concorrenza), cooldown e reviewer diverso dal coder.

**Nessuna credenziale salvata**: config contiene solo provider, modelli, endpoint e *nome* variabile ambiente. Login OAuth/API key restano in OpenCode auth / env / secure storage. Niente aggiramento termini, account multipli o token riusati. Claude Agent è un **provider integrato in OpenCode**, non un plugin Anthropic separato: wizard verifica versione OpenCode e presenza provider `claude-agent`; se manca offre aggiornamento OpenCode con consenso esplicito, se presente ma manca prerequisito Claude Code/login offre installazione guidata prerequisito, poi `claude auth login` utente e collegamento `opencode auth login claude-agent` o `/connect` → Claude Agent.

## Alternative (dopo il comando unico)
```bash
npm test          # test core + orchestratore + UI + setup/config wizard + Claude Agent integrato
mpo config        # chiede CLI o Web; Invio = CLI
mpo config --cli  # wizard CLI diretto
mpo config --web  # Web locale, apre browser se possibile e mostra URL
npm start         # alternativa sviluppo: UI locale http://127.0.0.1:4317
node scripts/orchestrate.mjs "Implementa una feature"   # demo orchestratore mock con fallback 429
```
Comandi: `mpo setup|doctor|config|test|rollback`. `mpo config` senza flag chiede CLI/Web; UI browser opzionale, non obbligatoria.

## Più account dello stesso provider

Collega gli account in OpenCode con `/connect`: in `mpo config --web` compaiono tutti nella sezione del provider, con i loro limiti. Il provider resta uno solo.

- **Account automatico** (predefinito): nei task il provider è una voce sola. MPO usa l'account attivo; se fallisce (crediti finiti, troppe richieste, accesso), la stessa richiesta prosegue con gli altri account e solo dopo con la riga successiva. Gli account con i crediti già esauriti vengono provati per ultimi.
- **Senza automatico**: nei task il menu elenca i singoli account e ogni riga indica il suo. Togliendo la spunta, le righe prendono l'account attivo; rimettendola, le righe con lo stesso modello tornano una sola.

**Rischio di sospensione.** Molti provider vietano di usare più account per superare i limiti e possono sospenderli tutti; GitHub, per esempio, consente un solo account gratuito a persona. Per questo la funzione è spenta finché non confermi l'avviso al salvataggio, e il rischio resta scritto nella sezione del provider. **Non passare ad altri account** ritira il consenso per tutti i provider, dopo il salvataggio: MPO usa solo l'account attivo. Usala solo se le condizioni dei tuoi piani lo permettono, per esempio con un account personale e uno di lavoro.

OpenCode ha un solo account attivo per provider: il cambio vale anche per le altre sessioni aperte.

## API OpenAI-compatibile: usare MPO da VS Code o da un altro PC

`mpo api` espone l'OpenCode in esecuzione come API. I client usano i modelli scelti da MPO, con gli account già collegati a OpenCode e il fallback automatico.

```powershell
mpo api                                # solo da questo PC
mpo api --host <IP-Tailscale>          # altri PC con Tailscale: cifrato, anche fuori casa
mpo api --host <IP-LAN-di-questo-PC>   # altri PC della stessa rete, senza Tailscale: non cifrato
mpo api key                            # nuova chiave: la precedente non vale più
mpo api stats --days 30                # token per gruppo, composizione, strumenti mai usati
```

La cartella da cui lo avvii è quella in cui lavora `mpo/agent` e ne decide la configurazione (progetto o globale). Al primo avvio compare la chiave: viene mostrata una sola volta.

**OpenCode resta attivo da solo.** All'avvio `mpo api` apre il servizio di OpenCode, se non c'è già, e poi lo controlla ogni 2 secondi: se si chiude lo riavvia e si ricollega. Le richieste arrivate nel frattempo aspettano fino a 45 secondi. Una risposta già iniziata termina con un errore; `mpo/agent` non viene mai ripetuto da solo, perché potrebbe aver già modificato dei file. È lo stesso servizio usato dal terminale di OpenCode: chiudendo `mpo api` resta aperto.

**Una chat del client, una sessione in OpenCode.** Con `mpo/agent` ogni nuova chat apre una nuova sessione, e continuandola si prosegue la stessa. Con gli altri modelli conta solo il contesto inviato dal client. Una chat nuova per ogni argomento riduce i token: a ogni messaggio il modello rilegge tutta la chat.

| Modello | Dove si lavora | Quando usarlo |
|---|---|---|
| `mpo/auto` | file e strumenti **del client** | **consigliato** in Cline, Copilot, Continue, OpenCode su un altro PC: MPO sceglie il gruppo |
| `mpo/coding` | file e strumenti **del client** | sempre i modelli di Sviluppo |
| `mpo/research`, `mpo/review` | file e strumenti **del client** | sempre i modelli di Analisi o di Revisione |
| `mpo/autocomplete` | il testo vicino al cursore | suggerimenti mentre scrivi, con Continue e simili |
| `mpo/agent` | file e strumenti **del PC che offre l'API** | programmi di questo stesso PC: **dalla rete è bloccato** |

`mpo/agent` rifiuta le richieste con strumenti del client: eviti che un editor creda di aver modificato i propri file.

**Come sceglie `mpo/auto`.** Legge solo quello che hai scritto, in italiano o in inglese, senza chiamare altri modelli: domande e spiegazioni vanno ad Analisi, "controlla" e "rivedi" a Revisione, modifiche ed errori a Sviluppo, come i casi dubbi. Il gruppo resta lo stesso mentre il client usa i suoi strumenti. Il terminale di `mpo api` mostra la scelta: `mpo/auto → mpo/research`.

**Quanto pesa ogni richiesta.** Sotto ogni risposta il terminale divide i token in ingresso, in modo approssimato: `ingresso ~ istruzioni 6k · strumenti 12k (41) · conversazione 5k`. Quando cambiano gli strumenti elenca i più pesanti: disattiva nell'editor quelli che non usi. `mpo api stats` riassume i giorni passati (al massimo 90) e indica gli strumenti inviati spesso ma mai usati. In `~/.mpo/api-stats.json` restano solo conteggi e nomi degli strumenti: il contenuto non viene mai registrato.

**Costi e consumi dalla chat.** Scrivi `mpo costs`, `mpo usage`, `mpo models`, `mpo tips`, `mpo stats` o `mpo version` come unico testo del messaggio: risponde MPO, senza chiamare modelli né consumare crediti. Con un numero cambi i giorni: `mpo costs 7`. Funziona da ogni PC collegato: chi ha la chiave API vede anche costi e crediti.

**Cline, Continue e simili:** provider "OpenAI Compatible", URL `http://<IP>:4318/v1`, chiave MPO, modello `mpo/auto`.

**Guida passo passo per VS Code:** [docs/usare-mpo-da-vscode.md](docs/usare-mpo-da-vscode.md).

**Copilot in VS Code:** `Chat: Manage Language Models` → Add Models → Custom Endpoint, tipo Chat Completions, `id` `mpo/auto`, `url` `http://<IP>:4318/v1/chat/completions` (completo), `toolCalling` `true`, `vision` `false`. Vale per la chat: per i suggerimenti mentre scrivi vedi **Autocompletamento**.

**OpenCode su un altro PC** (`opencode.json`, chiave nella variabile `MPO_API_KEY`):

```json
{
  "providers": {
    "mpo-api": {
      "name": "MPO API",
      "env": ["MPO_API_KEY"],
      "package": "@opencode/ai/providers/openai-compatible",
      "settings": { "baseURL": "http://<IP>:4318/v1" },
      "models": { "auto": { "name": "MPO Auto", "modelID": "mpo/auto" } }
    }
  }
}
```

Non aggiungere questo provider sul PC che offre l'API, né alle sue cascate: le richieste tornerebbero su sé stesse.

**Sicurezza**
- In rete il traffico non è cifrato: usala in una rete fidata o in VPN, mai con porte aperte su Internet.
- Senza `--host` risponde solo a questo PC. Con `--host` gli altri PC usano solo i modelli: nessuna loro richiesta può leggere o modificare file qui.
- `mpo/agent`, l'unico che lavora sui file, risponde solo su `http://127.0.0.1:4318/v1`. Non mettere davanti all'API un proxy o un tunnel su questo PC: le richieste sembrerebbero locali. Le azioni che chiedono conferma, come i comandi, vengono rifiutate; `--auto-approve` le consente.
- È pensata per uso personale: gli abbonamenti collegati hanno condizioni proprie.

**Autocompletamento.** `mpo/autocomplete` risponde su `/v1/fim/completions` e `/v1/completions`, per l'estensione Continue (ID `Continue.continue`) e programmi simili, non per Copilot. È facoltativo: si attiva aggiungendo modelli veloci al gruppo **Autocompletamento**. Configurazione, modelli misurati e costi in [docs/usare-mpo-da-vscode.md](docs/usare-mpo-da-vscode.md#suggerimenti-mentre-scrivi).

**Non ancora disponibili:** immagini, `response_format`, `tool_choice` obbligatorio.

## Provider definibili
Muse OAuth · Muse API (Meta Model API, MODEL_API_KEY) · ChatGPT Plus/Pro OAuth · Claude Agent provider integrato OpenCode (prerequisito Claude Code + login) · **Ollama piano mensile Pro/Max/Team** (`ollama-cloud`: consigliato signin locale `:cloud`, API key solo diretto opzionale) · OpenCode Go · API key pay-as-you-go (OpenRouter/Anthropic/OpenAI/Gemini/custom OpenAI-compatible) · Ollama locale/LM Studio/vLLM senza chiave · Mock demo.

API key: se provider già connesso in OpenCode (`opencode auth list`), config lo mostra e non chiede chiave. Altrimenti CLI chiede chiave mascherata / Web campo password; salvataggio in variabile ambiente utente Windows, su Linux/macOS `~/.config/opencode-multiprovider-orchestrator/credentials.env` 0600 caricata da profilo shell. Mai in config/log.

**Gruppi e modelli suggeriti.** Si configurano 4 gruppi, ognuno con un agente e una catena di modelli: Coordinamento (`orchestrator`), Analisi (`researcher`: ricerca e piani), Sviluppo (`coder`: codice, errori, test, documentazione), Revisione (`reviewer`). "Personalizza un task" dà a un singolo task agente e catena propri. "Suggerisci per tutti" propone il numero di modelli indicato, almeno uno per provider, tra quelli riconosciuti da OpenCode; il cursore decide quanto contano prezzo e qualità. Qualità: indici Artificial Analysis pubblicati da OpenRouter, riletti ogni 24 ore; `~` indica una stima dai voti di Design Arena, `n/d` nessun punteggio. Con OpenCode aperto MPO ripete il controllo ogni 24 ore e mostra un avviso se trova un modello più conveniente: non cambia mai la configurazione da solo.

Prezzi modelli: dopo discovery CLI/Web mostrano prezzo input/output per 1M token, costo task stimato e modello consigliato per task con `(*)`; fonte Models.dev (cache 24h) più prezzi noti provider, `n/d` se non verificabile. Github Copilot Free `auto` non espone prezzo modello e consuma crediti piano; locale costo marginale 0.

Discovery modelli: `opencode models <provider>` (account reale), endpoint OpenAI-compatible `/models`, Ollama locale `/api/tags` (per piano mensile signin filtra modelli `:cloud`), diretto Ollama `https://ollama.com/api/tags`, mock dichiarato. Cache con timestamp; se discovery fallisce, errore chiaro, **nessuna sostituzione mock silenziosa**.

## Architettura
- `src/core.mjs` — registry provider, validazione config (rifiuta campi credenziale), classificazione errori, cooldown, fallback engine, generazione agent pack.
- `src/discovery.mjs` — adapter discovery dinamica + cache.
- `src/orchestrator.mjs` — **runtime deterministico**: riceve richieste CLI, classifica, piano di delega (parallelismo solo indipendente, un writer per gruppo), invia compiti agli agenti secondo cascata, raccoglie risultati strutturati, gate test/repair, conflitti file, sintesi/merge, report. L'agente LLM orchestratore propone; il runtime decide routing/sicurezza. Dettagli: `docs/orchestrator-runtime.md`.
- `src/server.mjs` — server locale 127.0.0.1, API discovery/validate/simulate/agent-pack.
- `public/index.html` + `public/ui-logic.mjs` — UI configurazione phone/desktop: aggiungi provider → test/discovery → dropdown provider→modelli dinamico → cascata task aggiungi/rimuovi/riordina → export/import JSON senza credenziali.
- `agent-pack/` — agenti OpenCode generati (orchestrator/planner/coder/debugger/reviewer/researcher/tester/docs, permessi prudenti).
- `docs/opencode-verification.md` — cosa è reale/documentato vs mock, fonti ufficiali.

## Limiti onesti
- Fallback provato dentro OpenCode 2.7 con un errore 429 reale; gli altri errori sono stati simulati.
- Lettura dei modelli provata con Copilot, OpenRouter e OpenCode; gli altri provider sono da verificare.
- Costi/crediti sono stime configurate finché non collegati a usage reale provider. Status bar/dashboard deve mostrare per Ollama **crediti inclusi piano mensile** e reset quando disponibili, altrimenti `n/d`, mai presentarli come saldo API pay-as-you-go.
- Adapter `opencode run` costruisce argv; esecuzione reale opt-in dopo verifica `opencode run --help`.

## Checklist test reale Christian
1. Installa OpenCode, `/connect` Copilot Pro → `opencode models github-copilot` elenca modelli account.
2. `mpo config --web`, disattiva Mock, aggiungi Copilot Pro → Test/discovery → dropdown modelli reali.
3. Ollama piano mensile: `ollama signin`, avvia server locale, `ollama pull <modello>:cloud`, aggiungi Ollama Pro/Max/Team con metodo consigliato → discovery locale `:cloud`, nessuna API key. Alternativa diretta: `OLLAMA_API_KEY` solo in env del server → `https://ollama.com/api/tags`, stessi crediti piano.
4. Ollama locale avviato → discovery `/api/tags`; LM Studio/vLLM se usati.
5. Definisci cascata implementation Copilot→Ollama Pro→locale, review provider diverso; Export JSON e verifica assenza chiavi.
6. `npm run generate-agents` con la tua config, copia `agent-pack/.opencode` in un repo di prova (backup prima), prova un task piccolo.
7. Simula limite: modello inesistente o quota bassa → verifica fallback/report; poi prova hook retry/plugin in-session sulla tua versione OpenCode.

Nessun acquisto viene fatto dal plugin. La configurazione reale viene scritta solo dopo anteprima/diff e conferma, con backup automatico.


## Claude Agent integrato OpenCode
Non è un plugin Anthropic da scaricare. Se scegli Claude Agent, wizard CLI/Web verifica `opencode --version` e provider `claude-agent` (`opencode models claude-agent`). Provider assente/OpenCode vecchio → opzioni **Aggiorna OpenCode ora / Comando manuale / Salta**, comando mostrato prima (`opencode upgrade`, o `opencode upgrade --major` da 1.x), esecuzione solo con consenso esplicito. Provider presente ma Claude Code assente → opzioni **Installa prerequisito ora / Manuale / Salta**, comando ufficiale OS mostrato prima, verifica `claude --version`, poi login utente `claude auth login` nel browser e collegamento `opencode auth login claude-agent` o `/connect` → Claude Agent, quindi discovery modelli. Mai password/token chiesti o salvati; rimozione prerequisito solo istruzioni ufficiali Anthropic.

### Più account Claude
```bash
mpo claude add            # accede a un altro account: cartella ~/.mpo-claude-01, poi 02…
mpo claude add lavoro     # nome scelto da te: ~/.mpo-claude-lavoro
mpo claude login 01       # rifà l'accesso quando scade ("principale" per il primo)
mpo claude list           # account, piano, scadenza e limiti usati
mpo claude remove 01      # lo toglie da OpenCode; cartella e accesso restano
```
Il login lo fa Claude Code: MPO non vede né copia le credenziali. Puoi scegliere **modelli separati** (in `mpo config --web`, per ogni riga dei gruppi: provider **Claude Agent · 01**, poi il modello) oppure **`--rotate`**: al limite OpenCode passa all'altro account. Usa solo account tuoi o che sei autorizzato a usare, e controlla i termini di Anthropic prima di alternarli.

**Linux e server senza browser:** il comando mostra un link da aprire sul tuo PC; se ricevi un codice, incollalo nel terminale. Eseguilo con lo stesso utente che avvia OpenCode. Se OpenCode non trova Claude Code: `opencode service set env OPENCODE_CLAUDE_PATH "$HOME/.local/bin/claude"`, poi `opencode service restart`.

## Pubblicazione npm (maintainer)

Pacchetto scoped `@60stech/opencode-multiprovider-orchestrator`. La prima versione va pubblicata manualmente da Christian con 2FA; poi GitHub Actions pubblica con trusted publishing OIDC, senza `NPM_TOKEN`, tramite `.github/workflows/publish-npm.yml` su release/tag `v*` con environment `npm`. Dettagli: [docs/publishing-npm.md](docs/publishing-npm.md).
