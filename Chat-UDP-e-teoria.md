
> CONCETTI REALIZZAZIONE CHAT

I concetti per realizzare la CHAT sono:

1. Il client una volta connesso al server deve rimanere in ascolto perché il server potrebbe inviare messaggi di qualche altro utente in qualsiasi momento;
2. Il server una volta ricevuto un messaggio da un client/utente deve quindi inoltrarlo a tutti gli utenti connessi alla CHAT;

> COMPOSIZIONE CHAT

Per svolgere l'esercitazione sono state usate cinque classi, di cui tre per il client (ChatUDPclient, ReceiveFromServerAndPrint e SendUserInputToServer) e due per il server (ServerUDPEcho, UDPEcho). Ogni classe è stata adattata al sistema multi-threading che permette la comunicazione di più client in un solo server ed ha una funzione particolare:

* ChatUDPclient: crea i threads necessari per inviare i messaggi e mostrarli all'utente, e si appoggia alle classi ReceiveFromServerAndPrint e SendUserInputToServer
* ReceiveFromServerAndPrint : si occupa di ricevere i messaggi da parte del server e di convertirli in modo tale da renderli leggibili (quindi li converte da byte a string)
* SendUserInputToServer: permette all'utente di scrivere il messaggio, una volta scritto converte quella stringa in un array di byte dove lo andrà a mettere in un datagramma specificando indirizzo, messaggio da inviare e la porta del server a cui ci si vuole collegare
* ServerUDPEcho: gestisce l'apertura e la chiusura della stanza virtuale aperta dell'host, nella quale vengono visualizzati i messaggi
* UDPEcho: alla ricezione del messaggio memorizza il mittente creandogli un clientID, dove verrà immesso nella lista dei client connessi

> MODIFICHE EFFETTUATE

Avendo capito il codice lo abbiamo modificato:
Abbiamo modificato Client per richiedere all'utente un "user name" affinché' possa essere inviato al server insieme ai messaggi.
In seguito abbiamo modificato il Client per dare una interfaccia grafica all'utente e per ultima cosa abbiamo modificato il Server per inviare gli ultimi 10 messaggi della CHAT e quindi la lista degli utenti collegati alla chat quando un nuovo utente si collega per la prima volta.



# TEORIA

> CLIENT

Nel campo informatico il termine _client_ indica una componente che accede ai servizi o alle risorse di un'altra componente, detta _server_. Quindi un client è generalmente un computer(o host) che richiede un servizio o risorse ad un server. Nella struttura del client per stabilire una chat udp è necessario l'utilizzo del datagram packet e datagram socket

Il _client_ comprende due thread che stabiliscono la connessione e gestiscono:
1. THREAD per l'invio del messaggio digitato da utente
2. THREAD per la ricezione dei messaggi inviati dal server

> SERVER

Il software _server_, oltre alla gestione logica del sistema, deve implementare tutte le tecniche di gestione degli accessi, allocazione e rilascio delle risorse, condivisione e sicurezza dei dati o delle risorse.

Il _server_ rimane praticamente invariato rispetto a quello visto nell'esercizio del ServerEcho

Le differenze sono nell'utilizzo di una struttura dati per memorizzare i client connessi al _server_, usata per poi implementare il broadcast dei messaggi ricevuti a tutti i client connessi

> SOCKET

Alla base della creazione di una chat UDP tra client e server c'è l'utilizzo dei SOCKET. I socket sono un canale di comunicazione che permette di inviare e ricevere dati tra due o più host. Questo è possibile attraverso una combinazione di IP e PORTA.

> MULTITHREADING

mi permette di gestire al meglio una comunicazione tra un client e un server tramite l'utilizzo di threads. nel codice per usufruire dei threads è necessare "Estendere" la classe,nel quale mi occorrono, alla classe Thread

`public class nomeClasse extends Thread`

grazie a questo codice posso usufruire degli elementi della classe thread e quindi;

Creare un thread: `Thread thread1 = new Thread()`;

Eseguire un thread:`thread1.start()`;

Interrompere un thread: `thread1.stop()`;