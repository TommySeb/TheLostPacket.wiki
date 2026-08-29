## Organizzazione dei dati
I **dati utilizzati dal gioco** sono rappresentati mediante degli appositi oggetti Java e vengono mantenuti in memoria RAM durante l'esecuzione della partita.
Più in particolare:
* I dati del personaggio sono contenti nella classe astratta `Personaggio` e nelle relative sottoclassi;
* I dati del livello sono contenuti nella classe `Livello`;
* I dati degli ambienti sono contenuti nell'enumeratore `Ambienti`;
* I dati degli attacchi sono contenuti nell'enumeratore `Attacchi`.

## Persistenza
Il progetto non prevede la persistenza permanente dei dati, in quanto il gioco non richiede funzioni come il salvataggio dei punteggi o dei nomi dei giocatori.
Ad ogni esecuzione del progetto, i dati necessari al funzionamento del gioco vengono ricreati e mantenuti in memoria RAM per tutta la durata della partita. Al termine dell'esecuzione, tali dati vengono persi.