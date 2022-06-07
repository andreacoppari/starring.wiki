# Sezione sprint #2
## Team Members
  * Andrea Coppari, 209198
  * Mattias Trettel, 209950
  * Tobias Carcereri, 209493
  * Stefano Rizzi, 209684

## Goal
L'obiettivo del secondo sprint è quello di effettuare il deploy della web app con le funzionalità di personalizzazione e di moderazione della piattaforma. Inoltre ci siamo posti l'obiettivo di perfezionare il sistema di autenticazione e di scrivere i test per le chiamate API.

## Sprint planning
Durante il planning abbiamo ripartito tra di noi le user stories, il testing e il deployment. Ci siamo resi conto che avremmo potuto lavorare in parallelo su tutte le user stories dando priorità al logout, che in parte era stato implementato nello Sprint #1 ed è la user story che richiede meno tempo per lo sviluppo. Sotto il link allo Sprint backlog:

[https://docs.google.com/spreadsheets/d/1I--r-b9LCPwvv1Z0s4Sq3pHxpM37Yi3aw9SLJUZKraI](https://docs.google.com/spreadsheets/d/1I--r-b9LCPwvv1Z0s4Sq3pHxpM37Yi3aw9SLJUZKraI) 

## Test cases
Sotto il link al documento:

[https://docs.google.com/spreadsheets/d/1vFvXcPcU9ptdS75WBdrCXhrD9jt5fsWj](https://docs.google.com/spreadsheets/d/1vFvXcPcU9ptdS75WBdrCXhrD9jt5fsWj)

## Sprint review
La demo di fine sprint somiglia molto ad un prodotto finale, l'unica task mancante è l'autenticazione con Google della user story "Login", componente marginale e soprattutto non prevista inizialmente, in quanto non rientra tra i Requisiti Funzionali.

## Product backlog refinement

Le previsioni sull'estimate delle user stories si sono rivelate perlopiù corrette, non sono stati effettuati aggiustamenti se non per quanto riguarda le How to Demo, che inizialmente erano indefinite.

## Sprint retrospective

Per la seconda retrospective abbiamo optato per un semplice meeting. Il secondo sprint è stato molto più organizzato per quanto riguarda lo sviluppo tramite feature/branching, questo ha portato ad un miglioramento nelle fasi di integrazione tra le parti di codice, riducendo al minimo conflitti al momento dei merge. Abbiamo escluso di attuare Test Driven Development in quanto, unico aspetto negativo dello sprint, le API sono state cambiate diverse volte fino all'ultimo.

# Sezione finale

## Stack tecnologico utilizzato

Lo stack utilizzato è MERN (MongoDB + Express + React + NodeJS) + Python.

MERN per lo sviluppo della piattaforma e Python per scraping e sentiment-analysis.

## Diagramma infrastrutturale del deploy finale, CI/CD

Il deploy è stato effettuato su due diverse applicazioni "starring-server" per il server e "starring-client" per il client, entrambi su Heroku. Per CI/CD abbiamo utilizzato GitHub Actions, fare riferimento allo YAML sul repo ( [https://github.com/andreacoppari/starring/blob/main/.github/workflows/deploy.yml](https://github.com/andreacoppari/starring/blob/main/.github/workflows/deploy.yml) ) per visualizzare la pipeline di deploy.


## Conclusioni

La realizzazione della piattaforma ha presentato diverse sfide, prima tra tutti la collaborazione e il team-working che abbiamo imparato a gestire nel corso dei due sprint. Va aggiunto che nel corso dello sviluppo dell'applicazione abbiamo cambiato elementi dello stack tecnologico utilizzato, siamo passati da express-handlebars a React, il secondo si è rivelato migliore e molto più moderno.
In generale ci riteniamo soddisfatti del risultato, anche per i risultati ottenuti dal sentiment-analysis in Python, elemento non necessario ma che riteniamo valore aggiunto già dal primo deliverable del corso.