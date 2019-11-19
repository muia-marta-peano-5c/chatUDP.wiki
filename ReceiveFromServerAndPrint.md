## SPIEGAZIONE CODICE

* Creo buffer per contenere il messaggio ricevuto o da inviare
* Creo una stringa e il DatagramPacket
* Gestisco l'eccezione con un try catch in cui costruisco il datagram per ricevere i pacchetti inviati dal server  fino a quando il main non interrompe il thread rimango in ascolto 
* Attendo il prossimo pacchetto da server, converto in string il messaggio contenuto nel buffer e quindi scrivo su schermo il messaggio appena ricevuto
* Infine scrivo anche il prompt nel caso utente voglia digitare un altro messaggio da inviare