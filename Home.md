##LATO CLIENT

**ClientTesto** - ClientTesto.java e' il programma per connettersi ad un Server usando i socket ed inviare il testo ricevuto dalla linea di comando.
Utilizza un _Thread_ per l'ascolto dei messaggi provenienti dal Server.
Verifica per prima cosa la correttezza dei parametri(ip server e numero di porta).
Dopo ciò permette all'utente di inserire il nickname (che non dev'essere uguale a uno precedentemente inserito). Prende poi l'indirizzo ip dalla riga di comando e crea il socket.
Dopo aver visualizzato la lista di possibili comandi all'utente si connette al socket per ricevere i dati dal server, utilizzando un thread.
Spedisce al server la stringa digitata dall'utente e contemporaneamente la stampa a video su client. Infine chiude il socket.

**Listener** - Listener.java e' una classe _runnable_ che serve ad agire quando il Client riceve testo dal Server. In questo caso la classe riceve il testo e lo scrive su terminale, nel caso in cui riceva _Bye_ chiude il socket e termina il client.

##LATO SERVER

**ServerTestoMultiThreaded** - Server che attende richieste di connessioni da Clients e le gestisce in modo contemporaneo generando un socket _worker_ per ogni connessione.
Inizialmente dichiara la lista contenente i nomi degli utenti. Poi controlla, come nel ClientTesto(già commentato) che la stringa sia scritta in modo corretto. Se la stringa è univoca legge il numero di porta inserito e procede creando l'oggetto server di tipo serverSocket passandogli il numero della porta. Cicla di continuo affinché tutti i nuovi client vengano registrati nella lista ed eseguiti come thread.

**socketWorker** - Ha il compito di gestire la connessione del socket da parte di un Client. Elabora il testo ricevuto che in questo caso viene semplicemente mandato indietro con l'aggiunta di un'indicazione (il testo che viene dal Server).
Le prime righe del codice sono dedicate alla dichiarazione della variabile per controllare il primo stream di dati e al costruttore. All'interno della funzione inizializzata all'avvio del _Thread_ vi è la connessione con il socket per ricevere(_in_) e mandare(_out_) il testo. 