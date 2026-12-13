# Forma — il tuo allenamento in tasca

App web installabile (PWA) per iPhone e Android, dedicata solo all'allenamento.
Ognuno la installa sul proprio telefono e la configura per sé. **Nessun dato personale è nel codice**: profilo, sedute, diario e foto restano solo sul telefono.

## Cosa fa
- Schede A e B con immagini, serie, ripetizioni, recuperi e istruzioni.
- Seduta guidata: riscaldamento, esercizio corrente, timer di recupero, carico suggerito, defaticamento.
- Diario (movimento, energia, sonno, dolori) e misure settimanali (peso, girovita).
- Progressi: calendario, grafici di peso, girovita e carichi, foto prima/dopo.
- Promemoria nel calendario del telefono, backup su file, tema chiaro/scuro.

## File
| File | A cosa serve |
| --- | --- |
| `index.html` | Tutta l'app |
| `manifest.webmanifest`, `sw.js`, `icons/` | Installazione e funzionamento offline |
| `img/ex/` | Immagini degli esercizi |
| `esempi/esempio-scheda.json` | Formato di una scheda da importare |

## Pubblicare e aggiornare
GitHub Pages: Settings → Pages → branch `main`, cartella `/ (root)`.
Per aggiornare: carica i file nuovi e cambia la versione in `CACHE` dentro `sw.js`.

## Formato scheda
`"tipo": "scheda"`, `esercizi` (nome, attrezzi, zone del corpo, istruzioni, `img` facoltativa) e `sedute` (A, B…) con serie, ripetizioni o secondi e recupero.
