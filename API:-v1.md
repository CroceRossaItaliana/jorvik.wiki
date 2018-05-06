# Introduzione

** TBC -- GRANDE DISCLAIMER -- LE API SONO SPERIMENTALI E POTREBBERO CAMBIARE!!!1!!! **

## Motivazione

Gaia espone delle API ai seguenti scopi:

- [...] identificazione tramite Gaia;
- [...] validazione del Comitato di appartenenza;
- [...] ottenere un elenco aggiornato delle Sedi CRI.

## Registrare una applicazione

Per utilizzare le API, è necessario registrare l'applicazione su Gaia. [...]

### Requisiti

Requisiti di sicurezza e trattamento dei dati degli utenti [...]


## Autenticazione

L'autenticazione deve avvenire tramite OAuth 2.0. [...]


## Scope

OAuth 2.0 prevede l'uso di *scope* [...]

La seguente tabella elenca gli *scope* disponibili e la loro descrizione (i dati a cui danno accesso).

## Formato richieste

Le API sono REST e utilizzano il formato JSON (JavaScript Object Notation) (come da specifica su [json.org](https://www.json.org/)). Il *Content Type* utilizzato per tutte le risposte è `application/json`.


***

# Tipi

## `Sede`

Il tipo `Sede` si riferisce ad un oggetto JSON con i seguenti attributi [...]

## `Luogo`

Il tipo `Luogo` si riferisce ad un oggetto JSON con i seguenti attributi [...]

# Errori

In caso di errore, la risposta ricevuta avrà un codice di risposta HTTP diverso da 200 (`200 OK`).

Il corpo della risposta conterrà un oggetto JSON con un singolo attributo, `detail`, contenente una descrizione dell'errore riscontrato. Questa descrizione è una descrizione leggibile per gli umani e può cambiare: per riconoscere un errore in modo programmatico, è fondamentale fare affidamento sul codice di errore HTTP, piuttosto che su questo messaggio.


## Permessi mancanti (403)

In caso di mancata autenticazione, o qualora lo *scope* necessario per una richiesta non sia stato concesso dall'utente, Gaia risponderà con un codice di errore HTTP 403 (`403 Not Authorized`).

Il corpo della risposta potrebbe assomigliare al seguente:

```json
{
  "detail": "Non hai l'autorizzazione per eseguire questa azione."
}
```

***

# Prefisso

**Importante**: Tutti i metodi elencati in questa pagina hanno un URL con il seguente prefisso:
```
/api/v1/
```

Ad esempio, per il metodo elencato sotto come `/me/anagrafica/`, è necessario utilizzare il seguente URL:
```
https://gaia.cri.it/api/v1/me/anagrafica/
```


# Metodi

Ecco una tabella di tutti i metodi disponibili:

[...]

| Verbo | Metodo                         | Scope                            |
| ----- | ------                         | -----                            |
| GET   | [`/me/anagrafica/base/`](https://github.com/CroceRossaItaliana/jorvik/wiki/API:-v1#get-meanagraficabase)  | `anagrafica_lettura_base`        | 
| GET   | [`/me/anagrafica/completa/`](#get-meanagraficacompleta)     | `anagrafica_lettura_completa`    | 
| GET   | [`/me/appartenenze/attuali/`](#get-meappartenenzeattuali)    | `appartenenze_lettura`           | 

## GET /me/anagrafica/base/

Questo metodo ottiene le informazioni anagrafiche basilari dell'utente identificato, che possono utilizzare a scopo di autenticazione.

#### Autenticazione

Questa richiesta necessita autenticazione tramite OAuth 2.0.

#### Richiesta

Questa richiesta non necessita di alcun parametro.

#### Risposta

| Parametro        | Opz.? | Tipo                               | Descrizione |
| ---------------- | ----- |----------------------------------- | ----------- |
| `id`  | No | Numero | Un numero intero positivo univoco che identifica la persona in Gaia. |
| `nome_completo`  | No | Stringa | Il nome completo della persona identificata |
| `nome`  | No | Stringa | Il nome della persone identificata. |
| `cognome`  | No | Stringa | Il cognome della persone identificata. |
| `email`  | Sì | Stringa | L'indirizzo email di contatto della persona identificata. |

#### Scope necessari

- `anagrafica_lettura_base`


#### Risposta di esempio

```json
{
    "id": 3,
    "nome_completo": "Douglas Adams",
    "nome": "Douglas",
    "cognome": "Adams",
    "email": "supporto@gaia.cri.it"
}
```

## GET /me/anagrafica/completa/

#### Autenticazione

Questa richiesta necessita autenticazione tramite OAuth 2.0.

#### Scope necessari

- `anagrafica_lettura_base`
- `anagrafica_lettura_completa`

#### Richiesta

Questa richiesta non necessita di alcun parametro.

#### Risposta

| Parametro        | Opz.? | Tipo                               | Descrizione |
| ---------------- | ----- |----------------------------------- | ----------- |
| `id`  | No | Numero | Un numero intero positivo univoco che identifica la persona in Gaia. |
| `nome_completo`  | No | Stringa | Il nome completo della persona identificata |
| `nome`  | No | Stringa | Il nome della persone identificata. |
| `cognome`  | No | Stringa | Il cognome della persone identificata. |
| `email`  | Sì | Stringa | L'indirizzo email di contatto della persona identificata. |
| `luogo_di_nascita`  | Sì | [Luogo](#luogo) | Luogo di nascita della persona identificata. |
| `luogo_di_residenza`  | Sì | [Luogo](#luogo) | Luogo di residenza della persona identificata. |
| `sesso`  | Sì | Stringa | Il sesso della persona identificata. Valori possibili: "M", "F". |
| `codice_fiscale`  | Sì | Stringa | Il codice fiscale della persona identificata. |


#### Risposta di esempio

```json
{
    "id": 3,
    "nome_completo": "Douglas Adams",
    "nome": "Douglas",
    "cognome": "Adams",
    "email": "supporto@gaia.cri.it",
    "luogo_di_nascita": {
        "comune": "arena po",
        "stato": "IT"
    },
    "luogo_di_residenza": {
        "comune": "velturno",
        "stato": "IT",
        "provicina": "ZZ",
        "cap": "00100",
        "indirizzo": "Via prova 34"
    },
    "sesso": "F",
    "codice_fiscale": "DMSDLS71L54A387U"
}
```


## GET /me/appartenenze/attuali/

#### Autenticazione

Questa richiesta necessita autenticazione tramite OAuth 2.0.

#### Scope necessari

- `anagrafica_lettura_base`
- `anagrafica_lettura_completa`

#### Richiesta

Questa richiesta non necessita di alcun parametro.

#### Risposta di esempio

```json
{
    "appartenenze": [
        {
            "inizio": "2005-08-12T22:45:59.984893",
            "fine": null,
            "tipo": {
                "id": "VO",
                "descrizione": "Volontario"
            },
            "sede": {
                "nome": "Comitato di Gaia",
                "estensione": {
                    "id": "L",
                    "descrizione": "Sede Locale"
                },
                "tipo": {
                    "id": "C",
                    "descrizione": "Comitato"
                },
                "comitato": {
                    "nome": "Comitato di Gaia",
                    "estensione": {
                        "id": "L",
                        "descrizione": "Sede Locale"
                    },
                    "tipo": {
                        "id": "C",
                        "descrizione": "Comitato"
                    }
                }
            }
        }
    ]
}
```
