## LISTA COMANDI 

**User** - E' un comando che serve per visualizzare la lista degli utenti connessi. Tramite la lista _listaClient_, dichiarata _static_ nella classe ServerTestoMultiThreaded, stampa tutti i nickname dei client connessi.

**New** - E' il comando da utilizzare per creare un nuovo gruppo. La sua implementazione prevede che una volta inserito il nome del gruppo, e controllato che NON esista già crea il gruppo, e lo aggiunge alla _listaGroup_ static su ServerTestoMultiThreaded.

**Join** - Serve per unirsi a un gruppo già esistente. L'utente inserisce il nome del gruppo al quale vuole unirsi, se viene trovato viene aggiunto al gruppo e viene inviata una notifica a tutti gli altri Client collegati sullo stesso gruppo.

**Groups** - E' il comando che va utilizzato nel caso si voglia avere la lista dei gruppi. Come nel caso User, attraverso lo scorrere di tutta la lista listGroup, stampa tutti i nomi dei gruppi

**Quit** - E' il comando con cui si esce dal gruppo, ma non dal progetto. La sua implementazione prevede anche qui l'utilizzare una lista e poi inviare una notifica a tutti gli altri utenti del gruppo

**Invite** - Con questo comando, si invita uno specifico utente, ricercato in base al nome, in un gruppo. La sua implementazione...

**Help** - Serve per conoscere la lista completa dei comandi.

**Exit** - A differenza del comando Quit, serve a uscire da tutto il programma. Azzera tutte le variabili, chiude la connessione e rimuove il Client sia dalla listaClient che dalla listaSocket
