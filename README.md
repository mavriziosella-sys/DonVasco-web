# DonVasco — web app

Interfaccia web personale di DonVasco: annunci trovati, avvisi, mercato dei prezzi, build del PC, ricerca al volo e stato.

Contiene solo la pagina statica. I dati stanno su Supabase e sono visibili solo dopo il login
(registrazioni chiuse, regole RLS). La chiave in `config.js` è quella *publishable*, pensata per il browser.
Il codice che cerca gli annunci non è qui.
