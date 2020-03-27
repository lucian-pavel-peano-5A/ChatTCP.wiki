# Ecco a voi la chat TCP. Qui vi spieghero come funziona il Client e il server TCP.
Iniziamo con una introduzione al protocollo TCP.
Prima di tutto TCP sta per Transmission Control Protocol e fornisce un servizio byte-stream,cioè indica che i dati da e per i livelli superiori vengono presentati e ricevuti come un unico flusso di byte, e non come pacchetti.
Dopo questa piccola introduzione vi spiego inizialmete il clientTesto piu' la sua classe Listener.
Quando noi avviamo il client (con gia il server attivo se no non funzionerebbe) "ClientTesto.java" che ci servirebbe a connetterci ad un Server usando i socket  ed inviare il testo ricevuto dalla linea di comando. Si utilizza un thread per ricevere i messaggi provenienti dal Server.
Elenco in modo cronologico gli eventi che esegue il ClientTesto.java:
* prende l'indirizzo IP del server;
* crea il socket;
* visualizza istruzioni
* connessione al socket per ricevere i dati dal Server (viene eseguito contemporaneamente agli altri sockets)
* connessione al socket per inviare i dati al server
* connessione allo StdIn per inserire il testo dalla linea di comando
* scrittura del messaggio da spedire nel socket
* e in fine la chiusura del tutto.


## Allora questo è tutto quanto per la prima parte del client ora c'è la classe runnable "Listener.java"
 Il client nel modo precedente puo' solo inviare i messaggi, quindi si crea una classe per fare l'inverso, cioè ricevere.
 Pure se fa un compito opposto dal "ClientTesto.java" l'esecuzione è la stessa:
* connesione al socket per ricevere i dati sal server
* si mette a video il testo ricevuto
            	