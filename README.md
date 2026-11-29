# Hotel Numbers – sito

Sito pubblico del gioco Hotel Numbers, pubblicato con GitHub Pages su https://hotelnumbersgame-coder.github.io

Contiene:
- `index.html` – pagina di presentazione con la storia dell'Hotel Faro e il modulo di iscrizione alla lista d'attesa (6 lingue, scelta automatica dalla lingua del browser, `?lang=xx` per forzarla). Fa anche da pagina di assistenza per gli store.
- `privacy*.html` – informativa privacy in 6 lingue (linkata dal gioco e dagli store), con la sezione `#lista` per le iscrizioni.
- `img/` – immagini prese dal gioco; `fonts/` – Playfair Display e Nunito (licenza OFL) ospitati qui, senza Google Fonts.
- `app-ads.txt` – autorizzazione degli annunci AdMob.

Iscrizioni: il modulo invia a Brevo. L'indirizzo del modulo va messo in `BREVO_FORM_URL` in fondo a `index.html`; finché è vuoto il modulo non invia niente e mostra "le iscrizioni aprono a breve". Dopo la conferma via email Brevo deve rimandare a `https://hotelnumbersgame-coder.github.io/?confermato=1`.

Il codice del gioco non è qui.
