# Benvenuti nella seconda parte della ChatTCP.
Questa sezione si parlerà del serverTCP "ServerTCP.java" delle sue funzionalità e a cosa serve.
Mettiamo a chiaro cosa sono i client e i server in modo generico.
Il client si connette ad un server per la funzionalità di un certo tipo di servizio, nel nostro caso TCP, 
che con questo progetto noi abbiamo lo scambio di informazioni tra il server e il client.
## Adesso andiamo nel specifico con il nostro server e cosa fa in dettaglio 
 E' un ServerTCP MultiThreaded che attende le richieste di connessioni da diversi Client e li gestisce in modo contemporaneo 
 generando un socket "worker" per ogni connessione, cioè detto in modo semplice puo' gestire piu' di due client alla volta.
 Il progetto esegue in modo sequenziale queste azioni:
* metto il server in ascolto alla porta desiderata;
* si crea un ciclo per creareun Socket Worker (cioè un oggetto he si occupa di servire ogni client che si è connesso 
  generando un Worker)
* facendo un breve riassundo di questa parte del worker sarebbe: accetta la connessione del client, si crea un Worker per avere il collegamento attivo, si genera un thread per tenere il Worker attivo e in fine si esegue il tutto.
* Si crea una piccola classe per la gestione di tutti i Worker: la quale ogni Worker invia l'ultimo messaggio inviato dal client.
* poi successivamente esiste il vero e proprio controllo di tutti i worker, cioè l'arrayList dove vengono continuamente aggiunti e rimossi i Worker che dipendono da quanti client si sono connessi.
* e si crea un piccolo thread "syncronized" per evitare i conflitti tra i vari Worker che ricevono piu' messaggi allo stesso tempo.

Non è ancora finita, perchè ora si deve descrive le azione di ogni Worker con la sua classe apposita "SocketWorker.java"
* si crea un metodo per ricevere il messaggio appena ricevuto da un client;
* si crea un thread per la gestione dei messaggi in input ed in output
* e in fine con il thread operativo si aspetta l'arrivo dei messaggi dai client presi dalla variabile messaggio

Adesso abbiamo finito la guida turistica del codice :D
