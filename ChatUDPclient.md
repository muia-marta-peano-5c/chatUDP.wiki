## SPIEGAZIONE CODICE

* Creo un DatagramSocket e Gestisco l'eccezione con un try catch.
* creo il thread che riceve i messaggi dal server e scrive su schermo i messaggi ricevuti
* In seguito creo il thread che invia il messaggio digitato da utente verso il server
* Mi metto in attesa che utente voglia terminare digitando "quit" e quindi chiudo baracca e burattini, mi metto in attesa il thread finisca, interrompo anche il receive thread, aspetto che anche questo thread finisca, ora posso chiudere il socket in modo pulito
