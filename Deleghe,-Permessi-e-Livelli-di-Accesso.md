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


# Creare una nuova Delega (ie. Ruolo)

  1. In `anagrafica/permessi/applicazioni.py`
    1. Creare una costante ed assegnarvi un valore di due caratteri, es. 

        ```python
        UFFICIO_SOCI = 'US'
        ```

    2. Assegnare un nome alla delega creata, modificando `PERMESSI_NOMI`, es.

        ```python
        PERMESSI_NOMI = (
          ...,
          (UFFICIO_SOCI,    "Ufficio Soci"),
        )
        ```

    3. Assegnare [uno slug](https://en.wikipedia.org/wiki/Semantic_URL#Slug), modificando `APPLICAZIONI_SLUG`, es.

        ```python
        APPLICAZIONI_SLUG = (
          ...,
          (UFFICIO_SOCI,    "ufficio-soci"),
        )
        ```

  2. In `anagrafica/permessi/costanti.py`
    1. Assegnare una tipo di oggetto alla Delega. Ad esempio, si è delegati Ufficio Soci di una Sede (Comitato). In modo diverso, ad esempio, si è referenti di una Attività. Es.

        ```python
        DELEGHE_OGGETTI = (
          ...,
          # Notasi che il secondo parametro è una Stringa, pari al nome del modello assegnato,
          #  piuttosto che una referenza al modello. Questo è voluto e necessario, al fine di
          #  evitare referenze circolari (oh, python...).
          (UFFICIO_SOCI,    'Sede'),
        )
        ```

  3. In `anagrafica/permessi/funzioni.py
    1. Creare una funzione che restituisca i permessi che scaturiscono dalla delega creata. Es.

        ```python
        def permessi_ufficio_soci(sede):
            """
            Permessi della delega di UFFICIO SOCI.
        
            :param sede: Sede di cui si e' ufficio soci.
            :return: Lista di permessi.
            """
            from anagrafica.models import Sede
            return [
                (GESTIONE_SOCI,     Sede.objects.filter(pk=sede.pk)),
                (ELENCHI_SOCI,      sede.esplora()),
            ]
        ```

      Notasi che:
        * La funzione deve aver nome di tipo `permessi_{nome_delega}` 
        * La funzione **accetta un solo parametro**. Questo è un oggetto del tipo specificato al punto (2).
        * La funzione **ritorna una lista di tuple**, nel formato (LIVELLO, ELENCO OGGETTI).
          * Il livello è una costante intera tra quelle dichiarate in `anagrafica/permessi/costanti.py`
          * L'elenco degli oggetti sui quali è valido il permesso deve essere un oggetto QuerySet.
            * Il tipo di modello del QuerySet deve essere concorde da quello aspettato dal Permesso, specificato in `PERMESSI_OGGETTI` all'interno di `anagrafica/permessi/costanti.py`
          * La lista deve essere elencata **in ordine** dal permesso più vasto a quello più restrittivo.
        * **IMPORTANTE** La funzione **non deve effettuare operazioni sul database (hit)**, ma ritornare solo oggetti QuerySet che non sono ancora stati elaborati. Altrimenti, le performance dell'intero sistema potrebbero essere seriamente compromesse.
    2. Aggiungere la funzione a `PERMESSI_FUNZIONI` per la relativa Delega creata. Es.

        ```python
        PERMESSI_FUNZIONI = (
          ...,
          (UFFICIO_SOCI,      permessi_ufficio_soci),  # Il secondo parametro è il nome della funzione
                                                       #  sopra creata, SENZA parantesi o argomenti. 
        )
        ```
  4. Fatto. Verificarne il funzionamento. 
    * Se adeguato, creare un test in `anagrafica/tests.py`.