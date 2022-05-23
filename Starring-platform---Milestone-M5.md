# Sezione introduttiva
## Team Members
  * Andrea Coppari, 209198
  * Mattias Trettel, 209950
  * Tobias Carcereri, 209493
  * Stefano Rizzi, 209684

### Project idea: Catalogo online di film
## Links
  * [https://github.com/andreacoppari/starring](https://github.com/andreacoppari/starring)
  * [https://app.apiary.io/starring/](https://app.apiary.io/starring/)

# Sezione generale
## Organizzazione repo

### client
* public: cartella con i file statici
* src: cartella con i componenti React e le pagine. Contiene anche il router App.js

### server
* models: contiene i modelli di MongoDB
* index.js: contiene le API

### scraping
* data: contiene un json con i dati dei film
* Contiene script python per lo scraping dei dati da IMDb e per il sentiment-analysis delle recensioni

## Strategia di branching:
Abbiamo creato un branch per ogni feature. Il branch feature/mern è stato utilizzato per cambiare framework di sviluppo da express-handlebars a React.

## Product backlog
Alleghiamo di seguito il link per il product backlog:
[https://docs.google.com/document/d/1cBeL-FVYG1HkS2MB5Y21O0Ik89DStEElh05J_1Lfrg4/](https://docs.google.com/document/d/1cBeL-FVYG1HkS2MB5Y21O0Ik89DStEElh05J_1Lfrg4/)

## Definizione di done
Quando il codice relativo alla user story è completo di ogni funzionalità, la documentazione non deve essere obbligatoriamente 

# Sezione sprint 1

## Goal
L'obiettivo di questo primo sprint è di realizzare una versione utilizzabile della piattaforma con tutte le funzioni principali, abbiamo quindi individuato 5 user stories necessarie affinché la piattaforma non sia priva di senso.


## Sprint planning

Durante il planning abbiamo rivisto le priorità delle user stories, in particolare di quanto la funzione di login potesse essere vitale per un utente. Abbiamo quindi optato di gestire l'autenticazione tramite Google, che ci avrebbe dato un vantaggio considerevole nello sviluppo delle fasi iniziali del progetto, e sarebbe stato comunque implementato nel futuro. Abbiamo quindi anticipato parzialmente lo sviluppo delle user story **Login** e **Logout**, tuttavia verranno riprese nel prossimo sprint e gestite tramite JWT. La registrazione invece verrà gestita durante questo sprint sia tramite Google che tramite JWT e form su apposita pagina.

[https://docs.google.com/spreadsheets/d/1I--r-b9LCPwvv1Z0s4Sq3pHxpM37Yi3aw9SLJUZKraI/](https://docs.google.com/spreadsheets/d/1I--r-b9LCPwvv1Z0s4Sq3pHxpM37Yi3aw9SLJUZKraI/)

## Test cases
Sotto il link al documento:
[https://docs.google.com/spreadsheets/d/1vFvXcPcU9ptdS75WBdrCXhrD9jt5fsWj/edit#gid=756029386](https://docs.google.com/spreadsheets/d/1vFvXcPcU9ptdS75WBdrCXhrD9jt5fsWj/edit#gid=756029386)

## Sprint review
La demo presentata allo Sprint review riguardava le funzionalità Registrazione e feature della Homepage, con il cambio di framework a React lo sviluppo è migliorato notevolmente secondo tutti i membri del team.

## Product backlog
Il product backlog è rimasto inalterato, ma abbiamo inserito dei nuovi task per quanto riguarda Login e Registrazione, per l'autenticazione tramite Google che non avevamo considerato.

## Sprint retrospective

Per la retrospective abbiamo deciso di utilizzare [metroretro.io](metroretro.io) un tool online che mette a disposizione una board personalizzabile sulla quale possono interagire più utenti contemporaneamente. Il seguente [https://metroretro.io/board/LB2UEGNH0TF4#](https://metroretro.io/board/LB2UEGNH0TF4#) porta alla board prima citata con gli sticker dei membri del team progetto sezioni Good, Bad e Actions ovvero le soluzioni optate per risolvere i problemi (Bad) riscontati.