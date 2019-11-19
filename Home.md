# CHAT UDP

Abbiamo trasformato il ServerEcho in una CHAT semplice

> CONCETTI REALIZZAZIONE CHAT

I concetti per realizzare la CHAT sono:

1. Il client una volta connesso al server deve rimanere in ascolto perché il server potrebbe inviare messaggi di qualche altro utente in qualsiasi momento;
2. Il server una volta ricevuto un messaggio da un client/utente deve quindi inoltrarlo a tutti gli utenti connessi alla CHAT;

> COMPOSIZIONE CHAT

Per raggiungere tale scopo sono state usate cinque classi, di cui tre per il client (ChatUDPclient, ReceiveFromServerAndPrint e SendUserInputToServer) e due per il server (ServerUDPEcho, UDPEcho). Ogni classe è stata adattata al sistema multi-threading che permette la comunicazione di più client in un solo server ed ha una funzione particolare:

ChatUDPclient [MAIN]: crea i threads necessari per inviare i messaggi e mostrarli all'utente, e si appoggia alle classi ReceiveFromServerAndPrint e SendUserInputToServer
ReceiveFromServerAndPrint : si occupa di ricevere i messaggi da parte del server e di convertirli in modo tale da renderli leggibili (quindi li converte da byte a string)
SendUserInputToServer: permette all'utente di scrivere il messaggio, una volta scritto converte quella stringa in un array di byte dove lo andrà a mettere in un datagramma specificando indirizzo, messaggio da inviare e la porta del server a cui ci si vuole collegare
ServerUDPEcho [MAIN]: gestisce l'apertura e la chiusura della stanza virtuale aperta dell'host, nella quale vengono visualizzati i messaggi
UDPEcho: alla ricezione del messaggio memorizza il mittente creandogli un clientID, dove verrà immesso nella lista dei client connessi

> MODIFICHE EFFETTUATE

Avendo capito il codice lo abbiamo modificato:
Abbiamo modificato Client per richiedere all'utente un "user name" affinché' possa essere inviato al server insieme ai messaggi.
In seguito abbiamo modificato il Client per dare una interfaccia grafica all'utente e per ultima cosa abbiamo modificato il Server per inviare gli ultimi 10 messaggi della CHAT e quindi la lista degli utenti collegati alla chat quando un nuovo utente si collega per la prima volta.



# TEORIA

> CLIENT

Nel campo informatico il termine _client_ indica una componente che accede ai servizi o alle risorse di un'altra componente, detta _server_. In questo contesto si può quindi parlare di _client_ riferendosi all'hardware o al software.

Il _client_ riceve modifiche del codice più sostanziali e viene realizzato con la seguente architettura:
main THREAD che stabilisce la connessione e gestisce:
1. THREAD per l'invio del messaggio digitato da utente
2. THREAD per la ricezione dei messaggi inviati dal server

> SERVER

Il software _server_, oltre alla gestione logica del sistema, deve implementare tutte le tecniche di gestione degli accessi, allocazione e rilascio delle risorse, condivisione e sicurezza dei dati o delle risorse.

Il _server_ rimane praticamente invariato rispetto a quello visto nell'esercizio del ServerEcho

Le differenze sono nell'utilizzo di una struttura dati per memorizzare i client connessi al _server_, usata per poi implementare il broadcast dei messaggi ricevuti a tutti i client connessi