Questa pagina raccoglie una serie di Mixin. I Mixin sono delle estensioni che
possono essere applicate ai modelli per aggiungere delle funzionalità.

### Applicare un Mixin

Per applicare il Mixin, aggiungere il nome della classe del Mixin tra parentesi. Questo estenderà la classe.

```python
class Attivita(ModelloSemplice, ConCommenti)
  # ...
```

Dopo aver applicato un Mixin ad una classe, sarà necessario creare una migrazione ed applicarla, come per ogni altra modifica ai modelli.

```bash
python3 manage.py makemigrations
python3 manage.py migrate
```

## ConGeolocalizzazione

Questo Mixin aggiunge una posizione opzionale geografica e fornisce dei metodi
per facilitarne l'individuazione a partire da un indirizzo, sfruttando il
servizio esposto dalle Google Maps API.

Vedi [Locazione](Locazione) per maggiori informazioni.

* Metodi
  * `imposta_locazione(indirizzo)`, imposta la locazione a partire da una stringa
  contenente un indirizzo inserito da un utente (già presente o da ricercare su Google Maps). Vedi [Locazione](Locazione).
* Proprieta
  * `locazione`, oggetto [`Locazione`](Locazione) o `None` se non localizzato

## ConCommenti

Questo Mixin rende il modello commentabile, ed aggiunge una proprietà che permette
di accedere rapidamente ad un elenco di commenti.

Vedi [Commenti](Commenti) per maggiori informazioni e per come inserire commenti.

* Proprieta
  * `commenti`, il QuerySet di commenti (Commento) per l'oggetto


## ConDelegati

Questo Mixin rende il modello associabile a delle deleghe.

Vedi [Deleghe](https://github.com/CroceRossaItaliana/jorvik/wiki/Deleghe,-Permessi-e-Livelli-di-Accesso#deleghe-e) per maggiori informazioni e per come inserire e modificare le deleghe.

* Proprieta
  * `deleghe` (`QuerySet<Delega>`), il QuerySet di deleghe, anche passate, per l'oggetto
  * `deleghe_attuali` (`QuerySet<Delega>`), il QuerySet di deleghe (Delega) temporalmente valide per l'oggetto
  * `delegati` (`QuerySet<Persona>`), il QuerySet di tutti i delegati (Persona), anche passati, per l'oggetto
  * `delegati_attuali` (`QuerySet<Persona>`), il QuerySet di tutti i delegati (Persona) temporalmente validi per l'oggetto

## ConMarcaTemporale

Questo Mixin aggiunge le marche temporali automatiche per la creazione e l'ultima modifica.

* Proprieta
  * `creazione` (`DateTime`), data e ora automatiche di creazione dell'oggetto
  * `ultima_modifica` (`DateTime`), data e ora automatiche di ultima modifica

## ConAllegati

Questo Mixin aggiunge la possibilità di aggiungere allegati.

* Proprieta
  * `allegati` (`QuerySet<Allegato>`), elenco degli allegati al file
  
