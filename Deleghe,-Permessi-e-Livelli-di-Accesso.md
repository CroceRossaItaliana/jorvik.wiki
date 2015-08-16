## Deleghe e Permessi

In questa sezione sono documentati i Permessi che derivano da ogni delega.

* **PRESIDENTE** (Sede)
  * **GESTIONE_SOCI** per tutti i membri della Sede
  * **GESTIONE_ATTIVITA_SEDE** per la Sede
  * **GESTIONE_CORSI_SEDE** per la Sede
* **UFFICIO_SOCI** (Sede)
  * **GESTIONE_SOCI** per tutti i membri della Sede
* **REFERENTE_ATTIVITA** (Attivita)
  * **GESTIONE_ATTIVITA** per l'Attivita

## Permessi e Livelli di Accesso (aka. Espansione dei Permessi)

In questa sezione sono documentati i vari Permessi e la relativa espansione in permessi.
  
  * **GESTIONE_SEDE** (QuerySet{Sede}) Permette la modifica dei dati di locazione, contatto e preferenze di una data Sede.
    * **MODIFICA** per la sede Selezionata
    * **MODIFICA** per tutte le Sedi sottostanti
  * **GESTIONE_SOCI** (QuerySet{Sede}) Permette la modifica dei membri direttamente annessi alle Sedi selezionate. Permette inoltre la lettura dei membri estesi presso le Sedi selezionate.
    * **MODIFICA** per tutti i membri diretti delle Sedi
    * **LETTURA** per tutti i membri estesi presso le Sedi
  * **ELENCHI_SOCI** (QuerySet{Sede}) Permette la lettura degli Elenchi soci. Permette la lettura degli elenchi soci delle Sedi sottostanti.
    * **LETTURA** per tutti i membri diretti delle Sedi
    * **LETTURA** per tutti i membri estesi presso le Sedi
    * **LETTURA** per tutti i membri diretti e estesi presso le Sedi sottostanti.
  * **GESTIONE_ATTIVITA_SEDE** (QuerySet{Sede})
    * **COMPLETO** per tutte le attivita' della sede
    * **LETTURA** per tutti i membri che partecipano alle attivita' della Sede
  * **GESTIONE_ATTIVITA_AREA** (QuerySet{Sede})
    * **COMPLETO** per tutte le attivita' dell'Area
    * **LETTURA** per tutti i membri che partecipano alle attivita' dell'Area
  * **GESTIONE_ATTIVITA** (QuerySet{Attivita})
    * **MODIFICA** per l'attivita' selezionata
    * **LETTURA** per tutti i membri che hanno partecipazioni, confermate o meno, alla attivita' selezionata
  * **GESTIONE_CORSI_SEDE** (QuerySet{Sede})
    * **COMPLETO** per tutti i Corsi organizzati dalla Sede
    * **MODIFICA** per tutti gli Aspiranti iscritti ai Corsi dela Sede
    * **LETTURA** per tutti i Soci iscritti ai Corsi del Comitato
  * **GESTIONE_CORSO** (QuerySet{Corso})
    * **MODIFICA** per il Corso selezionato
    * **MODIFICA** per tutti gli Aspiranti iscritti al Corso selezionato
    * **LETTURA** per tutti i Soci iscritti al Corso selezionato