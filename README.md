# manfreda.finanza

App personale di finanza (Fatture, Personale, Casa, Investimenti, Patrimonio).

- `index.html`: accesso, sincronizzazione con Supabase e funzionamento offline.
- `app.bin`: l'app vera e propria, **cifrata**. Si apre solo dopo l'accesso con l'account autorizzato.
- I dati stanno su Supabase (tabella `docs`), visibili solo al proprietario.
- `.github/workflows/keepalive.yml`: ogni 3 giorni tiene attivo il database (piano gratuito).
