# Forma — allenamento, menù e diario

App web installabile (PWA) per iPhone e Android. Ognuno la installa sul proprio telefono e la configura per sé.
**Nessun dato personale è nel codice**: profilo, diario, esami e piani restano solo sul telefono di chi la usa.

## Contenuto del repository

| File | A cosa serve |
| --- | --- |
| `index.html` | Tutta l'app (un solo file) |
| `manifest.webmanifest` | Nome, icone e colori per l'installazione sulla Home |
| `sw.js` | Funzionamento offline e aggiornamenti |
| `icons/` | Icone dell'app |
| `esempi/esempio-piano.json` | Esempio del formato del piano alimentare |
| `esempi/esempio-scheda.json` | Schede A e B nel formato importabile |

> Non caricare qui i piani personali: contengono dati sanitari.

## Pubblicare su GitHub Pages

1. Crea un repository pubblico, ad esempio `forma`.
2. **Add file → Upload files**: trascina tutto il contenuto della cartella, compresa la cartella `icons`. Commit.
3. **Settings → Pages → Build and deployment**: Source *Deploy from a branch*, Branch `main`, cartella `/ (root)`. Save.
4. Dopo 1-2 minuti l'app è su `https://TUO-UTENTE.github.io/forma/`.

## Aggiornare l'app

Carica il nuovo `index.html` e, in `sw.js`, cambia il numero di versione in `CACHE` (es. `forma-v1.0.1`).
I telefoni ricevono l'aggiornamento alla successiva apertura con internet. I dati salvati non vengono toccati.

## Formato dei file da importare

- **Piano**: `"tipo": "piano"`, giorni `lun`…`dom`, pasti `pranzo` e `cena`. Ogni pasto ha `porzioni` con una voce per ogni tipo di porzione e una lista `items` (`cibo`, `q`, `u`: `g` oppure `n` per i pezzi). L'ordine della lista è l'ordine in cui si mangia. Facoltativi: `colazione`, `spuntino`, `frutta`, `alternativa_cena`, `regole`, `promemoria` (per giorno e per porzione).
- **Scheda**: `"tipo": "scheda"`, `esercizi` (nome, attrezzi, zone del corpo, istruzioni) e `sedute` (A, B…) con serie, ripetizioni o secondi e recupero.
- **Backup**: file creato dall'app con *Esporta backup*.
