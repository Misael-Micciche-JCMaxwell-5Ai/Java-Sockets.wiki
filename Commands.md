##LISTA COMANDI##

**User** - Visualizza l'elenco utenti connessi al client. Scorre la lista degli utenti e li stampa in ordine (numerati), aggiornando sul server la lista delle operazioni eseguite dal client.

**New** - Crea un nuovo gruppo utilizzando il metodo newGroup(), presente nella stessa classe. Questo metodo controlla tramite due cicli che il gruppo non sia già esistente. Se trova un gruppo con lo stesso nome, chiede di reinserirlo. Una volta effettuato l'inserimento e passati i controlli stampa a video una notifica di creazione del gruppo, sia sul client che l'ha creato, sia sul server (in formato "Nick" ha creato il gruppo "group").

**Join** - Permette di unirsi a un gruppo già esistente utilizzando il metodo joinGroup(). La struttura del metodo è molto simile a quella del metodo newGroup() e degli altri metodi. Controlla infatti tramite vari cicli che il gruppo a cui l'utente cerca di unirsi esista, e dopo di che stampa una notifica, sia sul client che sul server, in base all'esito del controllo. Una particolarità del metodo in questione è che in caso di esito positivo ai controlli, la notifica viene stampata sia sul client che si unisce al gruppo che agli altri client già presenti nel gruppo.

**Groups** - Visualizza elenco gruppi creati

**Invite** - Invita un client

**Quit** - Abbandonare il gruppo

**Help** - Stampa semplicemente sul client l'elenco dei comandi disponibili.

**Delete** - Elimina il gruppo, stampando un messaggio nel server con scritto il nome del gruppo in questione. 

**Exit** - Scollega il client richiamando il metodo Close della classe client. Stampa a video sul server un messaggio nel quale viene specificato il nome del client dal quale ci si è disconnessi.