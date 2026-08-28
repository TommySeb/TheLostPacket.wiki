**L'interfaccia grafica (GUI)** di The Lost Packet è stata realizzata utilizzando il framework JavaFX.

## Struttura dei file
Per ogni finestra si è deciso di creare tre file:
* Un **file .fxml** per la dichiarazione degli elementi;
* Un **file .css** per la dichiarazione dello stile degli elementi;
* Una **classe Java** per la logica di gestione e interazione della finestra (chiamate controller).
Così da garantire una separazione tra struttura, stile e metodi di una finestra.

## Gestore delle finestre
Nel progetto è stata realizzata un'apposita classe, chiamata **GestoreFinestre**, che si occupa di aprire nuove finestre a partire da un file .fxml specificato.