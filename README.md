# Hotel Numbers – sito

Sito pubblico del gioco Hotel Numbers, pubblicato con GitHub Pages su https://hotelnumbersgame-coder.github.io

Contiene:
- `index.html` – pagina di presentazione con la storia dell'Hotel Faro e il modulo di iscrizione alla lista d'attesa (6 lingue, scelta automatica dalla lingua del browser, `?lang=xx` per forzarla). Fa anche da pagina di assistenza per gli store.
- `privacy*.html` – informativa privacy in 6 lingue (linkata dal gioco e dagli store), con la sezione `#lista` per le iscrizioni.
- `img/` – immagini prese dal gioco; `fonts/` – Playfair Display e Nunito (licenza OFL) ospitati qui, senza Google Fonts.
- `app-ads.txt` – autorizzazione degli annunci AdMob.
- Per motori di ricerca e assistenti AI: in `index.html` ci sono la sezione Domande e risposte (#faq, 6 lingue) e i dati strutturati JSON-LD (gioco + FAQ, in inglese); `llms.txt` è il riassunto del gioco per le AI; `robots.txt` lascia leggere tutto; `sitemap.xml` elenca le pagine (non /gioca/ e /sfida/, che restano noindex). Se cambiano data di uscita, Android o prezzo, aggiornare anche JSON-LD e `llms.txt`.
- `sfida/` – pagina che si apre dal link di una sfida weekly condivisa dal gioco (`?n=` numero della sfida), con i pulsanti App Store e Google Play. Al lancio inserire il link App Store in `STORES.ios` e mettere `LAUNCHED = true`.
- `.well-known/apple-app-site-association` – dice all'iPhone che i link `/sfida/...` vanno aperti nel gioco, se è installato (universal link). Serve `_config.yml`, perché GitHub Pages altrimenti salta le cartelle che iniziano col punto.
- `.well-known/assetlinks.json` – lo stesso per Android, con l'impronta SHA-256 (pubblica, non segreta) della chiave di firma dell'app presa da Play Console (Configurazione → Integrità app → Firma dell'app).

Iscrizioni: il modulo invia a Brevo. L'indirizzo del modulo va messo in `BREVO_FORM_URL` in fondo a `index.html`; finché è vuoto il modulo non invia niente e mostra "le iscrizioni aprono a breve". Dopo la conferma via email Brevo deve rimandare a `https://hotelnumbersgame-coder.github.io/?confermato=1`.

Il codice del gioco non è qui.
