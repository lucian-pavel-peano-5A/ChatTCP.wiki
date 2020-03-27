# Ecco a voi la chat TCP. Qui vi spieghero come funziona il Client e il server TCP.
Iniziamo con una introduzione al protocollo TCP.
Prima di tutto TCP sta per Transmission Control Protocol e fornisce un servizio byte-stream,cioè indica che i dati da e per i livelli superiori vengono presentati e ricevuti come un unico flusso di byte, e non come pacchetti.
Dopo questa piccola introduzione vi spiego inizialmete il clientTesto piu' la sua classe Listener.
Quando noi avviamo il client (con gia il server attivo se no non funzionerebbe) "ClientTesto.java" che ci servirebbe a connetterci ad un Server usando i socket  ed inviare il testo ricevuto dalla linea di comando. Si utilizza un thread per ricevere i messaggi provenienti dal Server.