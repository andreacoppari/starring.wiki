### Starring
## La piattaforma
Starring è una piattaforma che nasce con l'intento di rivalutare le recensioni sui film lasciate dagli utenti di IMDb.com. Al fine di ottenere un nuovo star rating le recensioni vengono analizzate da un'intelligenza artificiale che esegue un text-classification task sul testo delle recensioni, attribuendo ad ognuna di esse un nuovo valore compreso tra 1 e 10.

Nelle prime implementazioni la piattaforma considera solo le recensioni valutate più utili da IMDb, ovvero quelle più votate dagli utenti, poiché calcolare lo "Starring rating" prendendo tutte le recensioni di tutti i film (~10 milioni di film) sarebbe troppo dispendioso in termini di tempo. Bisogna però sottolineare che in molti casi nonostante il numero ridotto di recensioni, i risultati sono notevoli in quanto a vicinanza al voto della Metacritica.

La web app è stata deployata tramite Heroku, è online e si può raggiungere utilizzando il seguente link: [Starring](starring.herokuapp.com)

## Il gruppo del progetto
* Andrea Coppari, 209198
* Mattias Trettel, 209950
* Tobias Carcereri, 209493
* Stefano Rizzi, 209684