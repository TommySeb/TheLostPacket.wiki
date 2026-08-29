## Associazioni Classi - Responsabilità
Di seguito vengono riportate le classi e interfacce sviluppate con le relative responsabilità assegnate:

| Nome | Tipo| Responsabilità |
|:-----| :-- | :------------- |
| GestoreFinestre | Classe | Gestire le finestre dell'interfaccia grafica (GUI) |
| *Controller | Classe | Gestire la logica di gestione e interazione delle finestre dell'interfaccia grafica (GUI) |
| GestoreCombattimento | Classe | Gestire il combattimento |
| GestoreTurno | Classe | Gestire i turni durante un combattimento |
| Livello | Classe | Memorizzare le informazioni su un livello |
| Partita | Classe |Gestire la partita |
| Ambienti | Enumeratore | Associare gli ambienti al loro sfondo e sottofondo musicale |
| Attacchi | Enumeratore | Associare gli attacchi alle loro descrizioni |
| GiocatoreBot | Classe | Rappresentare un giocatore virtuale (bot) |
| Player | Interfaccia | Definire le operazioni che un personaggio deve poter effettuare |
| Personaggio | Classe Astratta | Rappresentare un personaggio del gioco e implementare i comportamenti comuni |
| FormattatoreAttacchi | Classe | Convertire una lista di attacchi in un elenco di opzioni |
| GeneratoreCasuale | Classe | Gestire numeri casuali e probabilità |
| GeneratoreLivelli | Classe | Generare i livelli del gioco |
| LoaderImmagini | Classe | Caricare le immagini dalle risorse di progetto |
| RiproduttoreMusicale | Classe | Riprodurre le risorse musicali |

NB: *Controller indica l'insieme delle classi controller associate alle diverse interfacce grafiche.

## Divisione in package
Per migliorare la struttura del progetto, si è deciso di dividere le varie classi in package:
| Package | Scopo |
| :------ | :---- |
| Componenti | Contiene i componenti fondamentali del gioco |
| Controller | Contiene i controller delle interfacce grafiche (GUI) |
| Enumerazione | Contiene gli enumeratori |
| Giocatori | Contiene i tipi di giocatori del gioco |
| Personaggi | Contiene i personaggi del gioco |
| Utili | Contiene delle classi di utilità |