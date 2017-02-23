##VARIABILI UTILI##

**List String listaClient = new ArrayList();** - Lista utilizzata per raccogliere e conservare i nickname degli utenti connessi, viene utilizzata principalmente nel metodo _USER_

**List String listaGroup = new ArrayList();** - Lista utilizzata per raccoglie e conservare le informazioni relative ai gruppi, utilizzata soprattutto nel metodo _GROUPS_

**List SocketWorker listaSocket = new ArrayList();** - Lista utilizzata per conservare tutti i thread, e quindi i client, comprensivo di informazioni relative al nickname e all'appartenenza o meno ad un gruppo.

##LISTA COMANDI##

**User** - Visualizza l'elenco utenti connessi al client. Scorre la lista degli utenti e li stampa in ordine (numerati), aggiornando sul server la lista delle operazioni eseguite dal client.

**New** - Crea un nuovo gruppo utilizzando il metodo newGroup(), presente nella stessa classe. Questo metodo controlla tramite due cicli che il gruppo non sia già esistente. Se trova un gruppo con lo stesso nome, chiede di reinserirlo. Una volta effettuato l'inserimento e passati i controlli stampa a video una notifica di creazione del gruppo, sia sul client che l'ha creato, sia sul server (in formato "Nick" ha creato il gruppo "group").

**Join** - Permette di unirsi a un gruppo già esistente utilizzando il metodo joinGroup(). La struttura del metodo è molto simile a quella del metodo newGroup() e degli altri metodi. Controlla infatti tramite vari cicli che il gruppo a cui l'utente cerca di unirsi esista, e dopo di che stampa una notifica, sia sul client che sul server, in base all'esito del controllo. Una particolarità del metodo in questione è che in caso di esito positivo ai controlli, la notifica viene stampata sia sul client che si unisce al gruppo che agli altri client già presenti nel gruppo.

**Groups** - Visualizza l'elenco numerato dei gruppi memorizzati nella lista listaGroup

**Invite** - Permette all'utente di inserire il nome di un altro utente, che deve essere però necessariamente connesso, e quindi comparire nella lista _listaClient_, e di inserirlo nel proprio gruppo. 

**Quit** - L'utente può abbandonare il gruppo, senza influire sul gruppo stesso o su altri utenti connessi

**Help** - Stampa semplicemente sul client l'elenco dei comandi disponibili.

**Delete** - Elimina il gruppo, comportando anche una modifica di tutti gli altri client, che vengono scollegati dal gruppo in questione

**Exit** - Scollega il client richiamando il metodo Close della classe client. Stampa a video sul server un messaggio nel quale viene specificato il nome del client dal quale ci si è disconnessi.

##TRUCCHI##

Nei metodi "New", "Join" e "Invite", l'utente, inserendo una stringa vuota, può interrompere l'azione precedentemente iniziata.

##SCELTE##

Abbiamo scelto di lavorare con delle liste anzichè con dei semplici array perchè di più semplice manipolazione ed implementazione. Inoltre una lista e svincolata da una dimensione fissa e non espandibile, come invece è un array.