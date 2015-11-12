Questo documento descrive il funzionamento delle attivita.

## Modelli


### Attività (`attivita.Attivita`)

Rappresenta una attività. Ognuna ha un elenco di turni, con data ed ora.

* Proprietà
  * `sede`, la sede che ha organizzato l'attività (es. Comitato Provinciale di Catania)
  * `estensione`, la sede ai cui volontari è permesso partecipare all'attività. Deve contenere o essere equivalente alla `sede`
  * `nome`, il nome dell'attività, es. "Giornata della Pace"
  * `apertura`, stato attuale per la partecipazione
    * `Attivita.APERTA` accetta iscrizioni
    * `Attivita.CHIUSA` non accetta iscrizioni
  * `stato`, stato attuale per la visibilità
    * `Attivita.VISIBILE` può essere elencata
    * `Attivita.BOZZA` non deve essere elencata
  * `area`, l'area di riferimento, vedi [sotto](#Area)
  * `descrizione`, un testo di descrizione per i volontari
* Mixin
  * `ConGeolocalizzazione`, vedi [Locazione](Posizione)
  * `ConDelegati`, vedi [Deleghe](Deleghe,-Permessi-e-Livelli-di-Accesso#deleghe-e-permessi)
    * `REFERENTE_ATTIVITA`
  * `ConCommenti`, vedi [Commenti](#)
  * `ConMarcaTemporale`, vedi [ConMarcaTemporale](Mixin#ConMarcaTemporale)
  * `ConAllegati`, vedi [ConAllegati](Mixin#ConAllegati)

### Area (`attivita.Area`)

Rappresenta una Area di Attività in una Sede, contenitore e organizzatore delle attività.

  * Proprietà
    * `sede`, la sede che ha creato l'area
    * `obiettivo`, l'obiettivo strategico di riferimento (1-6)
    * `nome`, il nome dell'area
  * Mixin
    * `ConDelegati`, vedi [Deleghe](Deleghe,-Permessi-e-Livelli-di-Accesso#deleghe-e-permessi)
      * `DELEGATO_AREA`
    * `ConMarcaTemporale`, vedi [ConMarcaTemporale](Mixin#ConMarcaTemporale)

### Turno (`attivita.Turno`)

Rappreseta un turno a cui possono partecipare i volontari.

  * Proprietà
    * `attivita`, l'attività di riferimento, vedi [sopra](#Attivita)
    * `inizio`, giorno ed ora di inizio del turno
    * `fine`, giorno ed ora di fine del turno
    * `prenotazione`, giorno ed ora limite per la prenotazione
    * `minimo`, n. minimo di volontari partecipanti per la copertura del turno
    * `massimo`, n. massimo di volontari partecipanti per la copertura del turno
    * `massimo`, n. massimo di volontari partecipanti per la copertura del turno
  * Mixin
    * `ConMarcaTemporale`, vedi [ConMarcaTemporale](Mixin#ConMarcaTemporale)


### Partecipazione (`attivita.Partecipazione`)

Rappresenta una richiesta di partecipazione.

* Proprietà
  * `turno`, il turno di partecipazione, vedi [sopra](#Turno)
  * `persona`, il volontario che ha richiesto di partecipare [sopra](#Persona)
  * `stato`, stato della richiesta di partecipazione
    * `Partecipazione.RICHIESTA`
    * `Partecipazione.RITIRATA`
    * `Partecipazione.NON_PRESENTATO`
  * `stato`, stato della richiesta di partecipazione
* Mixin
  * `ConDeleghe`, vedi [Deleghe](Deleghe,-Permessi-e-Livelli-di-Accesso#deleghe-e-permessi)
    * `DELEGATO_AREA`
  * `ConMarcaTemporale`, vedi [ConMarcaTemporale](Mixin#ConMarcaTemporale)
  * `ConAutorizzazioni`, vedi [ConAutorizzazioni](Mixin#ConAutorizzazioni)
