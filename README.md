# Parenti Tour – sito ufficiale

Sito del Parenti Tour Summer Festival (Villanova Park, Modena).

I file del sito sono nella cartella `public/`:

- `index.html` – la pagina del sito
- `comuni.txt` – elenco dei comuni italiani per il modulo "Diventa socio" (si carica solo quando si apre il modulo)
- `img/` – logo, avatar di Giaggi, loghi di sponsor e patrocinio

Pubblicato su Cloudflare (Worker "parentitour", configurazione in `wrangler.jsonc`): ogni modifica salvata sul ramo `main` va online in automatico.
