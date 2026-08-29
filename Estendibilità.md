Il progetto è stato strutturato in modo da **permettere l'introduzione di nuove funzionalità** senza dover modificare in modo significativo le componenti già esistenti.

In particolare:
* **Aggiunta di nuovi personaggi:** è possibile introdurre un nuovo personaggio creando una nuova sottoclasse di `Personaggio` definendone poi le caratteristiche e le eventuali abilità specifiche;
* **Aggiunta di nuovi livelli:** è possibile introdurre nuovi livelli tramite la classe `GeneratoreLivelli`, associando un nuovo nemico e una nuova ambientazione;
* **Aggiunta di nuovi attacchi:** è possibile introdurre nuove tipologie di attacco mediante l'aggiunta di nuovi record nell'enumeratore `Attacchi`;
* **Aggiunta di nuovi ambienti:** è possibile introdurre nuovi ambienti mediante l'aggiunta di nuovi record nell'enumeratore `Ambienti`;
* **Aggiunta di nuove finestre di interfaccia grafica (GUI):** è possibile aggiungere nuove finestre di interfaccia grafica al progetto creando, all'interno delle risorse di progetto, dei file .fxml, .css e una classe Controller associata ad essi;

Inoltre, la **separazione delle responsabilità** adottata all'interno del progetto (che ha portato alla suddivisione della logica in componenti distinti) permette di estendere o modificare una parte del gioco limitando l'impatto sulle altre componenti.