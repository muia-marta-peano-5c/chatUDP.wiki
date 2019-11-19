## SPIEGAZIONE CODICE

* Utilizzo la classe Clients per memorizzare indirizzo e porta dei clients che si collegano al server, questo poi mi servira' per poter inviare i messaggi ricevuti da un client a tutti i client connessi
* Modifico la classe UDPecho usata dal server echo per uso con la chat
* All'interno della public void Run richiamo il datagram usato per creare il pacchetto di risposta
* Creo buffer per contenere il messaggio ricevuto o da inviare,  creo un un datagramma UDP usando il buffer come contenitore per i messaggi
* Uso hashmap per memorizzare i vari client connessi al server, creo un clientID formato da indirizzo e porta IP trasformati in stringa e richiamo la stringa con il messaggio ricevuto
* Creo un ciclo while con all'interno un try catch
* Mi metto in attesa di ricevere pacchetto da un client, memorizzo indirizzo e port
* Genero poi il clientID del client cha ha inviato il pacchetto appena ricevuto
* Verifico se il client e' gia' conosciuto o se e' la prima volta che invia un pacchetto e nel caso sia la prima volta lo inserisco nella lista
* Successivamente il client si e' rimosso da chat, quindi lo rimuovo da lista dei client connessi, invio il messaggio ricevuto a tutti i client connessi al server
* Infine costruisco il datagram di risposta usando il messaggio appena ricevuto e inviandolo a ogni client connesso