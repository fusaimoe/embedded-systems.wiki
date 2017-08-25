Si vuole realizzare un sistema embedded automotive-like, composto da due sottosistemi che comunicano via Bluetooth (*)

* sottosistema DisplayCore C su Android
* sottosistema Transducers T su Arduino

(*) nel caso in cui si usi l’emulatore per Android, implementare la comunicazione via interfaccia seriale.

#### Il sottosistema T è equipaggiato di

* sensore prossimità (ad ultrasuoni) P
* sensore di contatto (pulsante tattile), T1
* 1 led verde L1
* 1 led rosso L2
* 1 servo motore M1

Il sottosistema T si presuppone sia montato sul retro del veicolo, mentre il sottosistema C si presuppone sia parte del sottosistema con cui può interagire il pilota.

#### Funzionalità richieste

Quando l’auto è accesa, in movimento:

* Deve essere acceso L1
* Se il sistema rileva che c’è un veicolo ad una distanza d al di sotto di una certa distanza soglia Dmax, allora su C compare la scritta “Presenza veicolo - distanza: d”
* Nel caso in cui la distanza d  sia inferiore ad una soglia Dmin, allora deve essere acceso L2 
* Nel caso in cui si rilevi un contatto (mediante sensore T1), su C deve essere notificato il messaggio “contatto” e deve comparire un’opportuna UI per regolare un meccanismo con cui si attua un certo effetto sul mondo fisico (es: di difesa nei confronti di chi è responsabile del contatto). Questo in T è rappresentato dalla posizione di M1: 0 gradi quando il meccanismo è chiuso/non attivato, 180 gradi quando il meccanismo è attivo/totalmente aperto (effetto massimo).

Quando l’auto è spenta, in modalità parcheggio:

* Deve essere  fatto pulsare  L1
* Se il sistema rileva che c’è stato un contatto (mediante T1), deve accendersi per 2 secondi L2  e il sistema: 
* deve memorizzare la posizione geografica in cui c’è stato il contatto - per poterle opportunamente visualizzare sul dispositivo (ad esempio su una mappa)
* se in C è specificata una modalità “notifica”, allora deve essere inviata una mail (ad un indirizzo configurabile).

Quando l’auto è spenta, non in modalità parcheggio i led L1 ed L2 devono essere spenti e nessun rilevamento deve essere fatto.

La modalità di funzionamento dell’auto (accesa in movimento, spenta in parcheggio, spenta non in parcheggio) può essere specificata da C, con opportuna UI.  [Facoltativo] In alternativa, il rilevamento della modalità avviene in modo  parzialmente automatico, a partire dal valore dei sensori (accelerometro). 

***

Realizzare il sistema su Android + Arduino collegati via Bluetooth (o seriale, nel caso si usi l’emulatore).  Per i parametri, utilizzare valori che si ritengono sensati a partire da valutazioni empiriche. Per tutti gli aspetti non specificati, fare le scelte che si credono più opportune.

***

La consegna consiste in un file compresso zip dal nome PSE1617_COGNOME_NOME_MATRICOLA.zip contenente una cartella di nome PSE1617_COGNOME_NOME_MATRICOLA, con all’interno:
* la cartella arduino, contenente folder smart_car con all'interno i sorgenti dello sketch Arduino smart_car
* la cartella android, contente il progetto SmartCar 
* breve descrizione dell'architettura e funzionamento del sistema