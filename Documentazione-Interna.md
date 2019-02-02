## Benvenuto nella wiki interna!
### Qui potrai apprendere meglio la logica ed il funzionamento del programma!

Il programma è diviso in tre parti principali:
* La definizione di un'attività attraverso la classe Attivita
* Un calcolatore che calcola tutte le date e tutti gli ES, EF, LS e LF
* L'interfaccia grafica per l'utente ed i relativi controlli su input con passaggio di dati al calcolatore

La classe Attivita presenta tutti gli attributi visibili anche in tabella nell' interfaccia grafica e non esegue particolari metodi.
La classe Calcolatore, rappresentate appunto il calcolatore presenta un unico metodo pubblico che si occupa del calcolo richiamando tutti gli altri metodi della classe.
Il problema del calcolo è stato così analizzato:
//IMG
//IMG
In figura sono rappresentate due casistiche che sono le principali su cui è stato analizzato il problema e che racchiudono tutti i casi possibili.
È infatti possibile calcolare la data finale di un progetto (o iniziale, a seconda della modalità; per comodità sarà supposto di partire da una data di inizio), partendo da una precisa attività finale, che ricondurrà a tutte le altre.
Dunque la prima delle due casistiche è risolta.
Per la risoluzione della seconda è sufficiente ricondursi alla casistica precedente: accomunando tutte le attività finali ad una fittizia di valore nullo si avrà una sola attività finale e sarà dunque possibile effettuare il calcolo.
Il calcolo viene effettuato in due diverse modalità:
* una prima, assoluta, che imposta che ES, EF, LS e LF dei numeri interi; in tal modo sarà possibile trasporre l'intero sistema su un ulteriore sistema
* L'ulteriore sistema sopracitato nel nostro caso sarà un sistema di date basato su quella inserita in input; esso, tenendo conto dei vari giorni non lavorativi, fornirà per ogni attività una data specifica per ES, EF, LS e LF

Infine la classe grafica(GestioneProgetto) si occupa della parte grafica e della raccolta dei dati in input al calcolatore, nonchè della rappresentazione grafica degli output.
