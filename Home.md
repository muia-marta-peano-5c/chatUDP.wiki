# CHAT UDP

Abbiamo trasformato il ServerEcho in una CHAT semplice

> CONCETTI REALIZZAZIONE CHAT

I concetti per realizzare la CHAT sono:

1. Il client una volta connesso al server deve rimanere in ascolto perché il server potrebbe inviare messaggi di qualche altro utente in qualsiasi momento;
2. Il server una volta ricevuto un messaggio da un client/utente deve quindi inoltrarlo a tutti gli utenti connessi alla CHAT;

> MODIFICHE EFFETTUATE

Avendo capito il codice lo abbiamo modificato:
Abbiamo modificato Client per richiedere all'utente un "user name" affinché' possa essere inviato al server insieme ai messaggi.
In seguito abbiamo modificato il Client per dare una interfaccia grafica all'utente e per ultima cosa abbiamo modificato il Server per inviare gli ultimi 10 messaggi della CHAT e quindi la lista degli utenti collegati alla chat quando un nuovo utente si collega per la prima volta.



# TEORIA

> CLIENT

Nel campo informatico il termine _client_ indica una componente che accede ai servizi o alle risorse di un'altra componente, detta _server_. In questo contesto si può quindi parlare di _client_ riferendosi all'hardware o al software.

Il _client_ riceve modifiche del codice più sostanziali e viene realizzato con la seguente architettura:
* main THREAD che stabilisce la connessione e gestisce:
     1. THREAD per l'invio del messaggio digitato da utente
     2. THREAD per la ricezione dei messaggi inviati dal server

> SERVER

Il software _server_, oltre alla gestione logica del sistema, deve implementare tutte le tecniche di gestione degli accessi, allocazione e rilascio delle risorse, condivisione e sicurezza dei dati o delle risorse.

Il _server_ rimane praticamente invariato risptetto a quello visto nell'esercizio del ServerEcho

Le differenze sono nell'utilizzo di una struttura dati per memorizzare i client connessi al _server_, usata per poi implementare il broadcast dei messaggi ricevuti a tutti i client connessi