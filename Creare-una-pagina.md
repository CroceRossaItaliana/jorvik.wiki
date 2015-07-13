Questa pagina vuole servire come spunto sul come creare una pagina in `jorvik`.

1. Identificare il modulo appropriato (i.e. `base`, `anagrafica`, `attivita`, etc.)
2. Scegliere un nome per la funzione. Questo deve essere coerente con lo stile attuale. Alcune note:
  * Preferire `normativa_privacy` a `normativaPrivacy`
3. Creare la funzione in `<modulo>/viste.py`
4. "Decorare" la nuova funzione con uno dei tre seguenti:
  * `@pagina_pubblica` per le pagine per utenti registrati e non registrati. `def funzione(request, me=None)`
  * `@pagina_anonima` per le pagine per utenti non registrati
  * `@pagina_privata` per le pagine per utenti registrati `def funzione(request, me)`
5. Assicurarsi che la funzione restituisca in uno dei seguenti formati accettati:
  * `return 'base_normativa_privacy.html'` (solo template)
  * `return 'base_normativa_privacy.html', { x: 42, y: 'Yeah!' }` (template con dati)
  * `return redirect('/altra-pagina/')` (redirect)
  * Uno stream o altra richiesta HTTP (avanzato).
6. Creare il template `<modulo>/templates/<modulo>_<pagina>.html` e riempirlo di contenuto (per un esempio base vedere `base/templates/base_informazioni.html`.
7. Associare un URL
  * Aprire `jorvik/urls.py`
  * Aggiungere una riga a `urlpatterns` nel formato: `url(r'^QUINOMEPAGINA/$', '<modulo>.viste.<pagina>'),`
8. Yeah!
