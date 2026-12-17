# Casa budget

App da telefono per spese, budget mensile per categoria, spese ricorrenti e salvadanai di risparmio.
Hosting statico su GitHub Pages, dati e login su Firebase (Auth Google + Firestore).
Senza configurazione Firebase l'app parte in **modalità demo** (dati di esempio salvati solo nel browser).

## File

| File | A cosa serve |
|---|---|
| `index.html` | Tutta l'app (HTML, CSS, JS). In cima allo script c'è `FIREBASE_CONFIG` da compilare |
| `firestore.rules` | Regole di sicurezza da incollare nella console Firebase |
| `manifest.webmanifest`, `icon-192.png`, `icon-512.png` | Installazione come app sulla Home del telefono |
| `sw.js` | Service worker: l'app si apre anche offline |

## Setup (circa 15 minuti)

### 1. Firebase
1. Vai su https://console.firebase.google.com → **Aggiungi progetto** (Google Analytics non serve).
2. **Panoramica progetto → icona Web `</>`** → registra l'app (nome a piacere, niente Hosting) → copia l'oggetto `firebaseConfig`.
3. **Authentication → Inizia → Metodo di accesso → Google → Abilita**.
4. **Authentication → Impostazioni → Domini autorizzati → Aggiungi dominio**: `TUONOME.github.io`.
5. **Firestore Database → Crea database** → modalità produzione → località `europe-west6 (Zurigo)` o `eur3`.
6. **Firestore → Regole** → incolla il contenuto di `firestore.rules` → **Pubblica**.

Il piano gratuito (Spark) basta ampiamente per una famiglia. Non servono indici aggiuntivi.

### 2. Config nell'app
Apri `index.html`, cerca `FIREBASE_CONFIG` e incolla i valori copiati al punto 1.2.
La config Firebase non è un segreto: la protezione la fanno le regole Firestore, che consentono l'accesso solo alle email nella lista della famiglia.

### 3. GitHub Pages
1. Nuovo repository su GitHub (es. `casa-budget`, pubblico: Pages sui repo privati richiede un piano a pagamento).
2. Carica tutti i file di questa cartella nella radice del repo.
3. **Settings → Pages → Source: Deploy from a branch → `main` / `(root)`** → Save.
4. Dopo un minuto l'app è su `https://TUONOME.github.io/casa-budget/`.

### 4. Sul telefono
- **iPhone (Safari)**: apri l'indirizzo → Condividi → **Aggiungi a schermata Home**.
- **Android (Chrome)**: menu ⋮ → **Installa app**.

Al primo accesso con Google tocca **Crea lo spazio famiglia**: vengono creati categorie e salvadanai di base, tutti modificabili. Poi aggiungi le tue ricorrenti (Budget → Ricorrenti).

### 5. Secondo step: tua moglie
**Impostazioni → Famiglia → Aggiungi alla famiglia** con la sua email Google.
Quando lei apre l'app e fa login con quell'account, vede gli stessi movimenti, budget, ricorrenti e salvadanai.

## Come funziona

- **Mese**: saldo del conto, entrate, spese, soldi messi da parte, tasso di risparmio, % di budget usato. Sotto: **Scadenze** (ricorrenti da confermare e quelle dei prossimi 30 giorni), categorie, chi ha speso, ultimi movimenti.
- **+ rosso**: inserimento rapido. Tipo **Spesa / Entrata / Risparmio**, importo in € o CHF (convertito con il cambio impostato), categoria o salvadanaio, data, chi, nota.
- **Movimenti**: lista per giorno con filtri (spese, entrate, risparmi, persona, categoria) e ricerca.
- **Budget → Categorie**: quanto resta nel mese per ogni categoria e la **quota mensile da accantonare** per le spese non mensili (es. abbonamento annuale ÷ 12).
- **Budget → Ricorrenti**: abbonamenti, bollette, rate, PAC. Frequenza mensile, 2, 3, 6 o 12 mesi. *Automatiche*: si registrano da sole alla data. *Da confermare*: compaiono in Mese con Registra / Salta (utile per importi variabili).
- **Risparmi**: salvadanai con obiettivo e saldo (saldo iniziale + versamenti − prelievi). Il PAC va qui come risparmio: esce dal conto (il saldo lo toglie) ma non conta come spesa nel budget.
- **Impostazioni**: membri, categorie, cambio CHF→EUR, export CSV.

### Spese ricorrenti: come vengono generate
GitHub Pages non ha un server: le ricorrenti automatiche vengono registrate quando qualcuno apre l'app. Ogni registrazione ha un ID fisso (ricorrente + data), quindi se due telefoni le generano insieme non si creano doppioni.

Funziona offline: le modifiche fatte senza rete vengono sincronizzate quando torna la connessione.

## Struttura dati Firestore

```
households/{id}             name, owner, members[email], names{email:nome}, cats[], pots[], recs[], rate
households/{id}/tx/{id}     type 'in'|'out'|'save', amount (EUR), cat | pot, wd (prelievo), date 'YYYY-MM-DD', who, note, orig, origCur, rec, at
```

## Aggiornare l'app
Modifica i file e fai commit: GitHub Pages pubblica da solo. Se il telefono mostra ancora la versione vecchia, chiudi e riapri l'app (oppure cambia `casa-v1` in `casa-v2` dentro `sw.js`).
Se un giorno l'SDK non si carica, aggiorna `FB_VER` in `index.html` all'ultima versione di Firebase JS.
