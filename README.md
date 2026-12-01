# Hotel Numbers – sito

Sito pubblico del gioco Hotel Numbers, pubblicato con GitHub Pages su https://hotelnumbersgame-coder.github.io

Contiene solo:
- `index.html` – pagina iniziale con i link alla privacy
- `privacy*.html` – informativa privacy in 6 lingue (linkata dal gioco e dagli store)
- `app-ads.txt` – autorizzazione degli annunci AdMob
- `sfida/` – pagina che si apre dal link di una sfida weekly condivisa dal gioco (`?n=` numero della sfida), con i pulsanti App Store e Google Play. Al lancio inserire il link App Store in `STORES.ios` e mettere `LAUNCHED = true`.
- `.well-known/apple-app-site-association` – dice all'iPhone che i link `/sfida/...` vanno aperti nel gioco, se è installato (universal link). Serve `_config.yml`, perché GitHub Pages altrimenti salta le cartelle che iniziano col punto.
- `.well-known/assetlinks.json` – lo stesso per Android, con l'impronta SHA-256 (pubblica, non segreta) della chiave di firma dell'app presa da Play Console (Configurazione → Integrità app → Firma dell'app).

Il codice del gioco non è qui.
