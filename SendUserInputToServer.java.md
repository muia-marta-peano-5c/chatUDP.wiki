## SPIEGAZIONE CODICE

# SendUserInputToServer.java:

* Con il seguente codice creiamo la connessione con il server:                   
    DatagramSocket socket;                     
    InetAddress address;                             
    int UDP_port;

* Creo un metodo run in cui dichiaro un buffer di tipo byte e un messaggio di tipo string, inseguito richiamo lo scanner e chiudo tutto nella scatola DatagramPacket

* Gestisco l'eccezione con un try catch. All'interno è presente il ciclo do in cui leggo da tastiera il messaggio utente che vuole inviare con il seguente codice:         
    messaggio = tastiera.nextLine();                             
* Trasformo in array di byte la stringa che voglio inviare, costruisco il datagram (pacchetto UDP) di richiesta specificando indirizzo e porta del server a cui mi voglio collegare e il messaggio da inviare che a questo punto si trova nel buffer.
Fatto ciò spedisco il datagram.


