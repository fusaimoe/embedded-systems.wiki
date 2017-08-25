Si vuole realizzare un sistema embedded che implementa un gioco che chiamiamo hit-the-Light!

#### Componenti HW

* 3 led (L1, L2, L3) verdi + 1 led bianco (Lflash)
* 3 pulsanti tattili (T1, T2, T3), in corrispondenza dei led
* 1 potenziometro Pot

#### Comportamento del gioco

Inizialmente tutti i led Li sono spenti e il led Lflash pulsa, con un certo periodo. Il punteggio del giocatore P è inizializzato a zero.

Alla pressione del pulsante T1, parte il gioco: il led Lflash si spegne e i tre led devono accendersi a turno (prima L1, poi L2, poi L3, poi L2, poi L1, poi L2...) simulando il movimento di una luce, avanti e indietro.

La velocità con cui si “muove” la luce è regolata dal potenziometro Pot - la regolazione deve avvenire prima che parta il gioco.

L’animazione deve continuare per un certo tempo DTstop casuale, passato il quale l’animazione si ferma e il led corrispondente Lj rimane acceso per un certo DTthreashold.

A questo punto il giocatore deve reagire, premendo il tasto corrispondente Tj.

Se il pulsante non è premuto entro il tempo soglia DTthreashold  oppure se viene spinto un altro pulsante diverso da Tj, il gioco termina, inviando un messaggio sulla seriale “Game over - Punteggio finale: P”, dove P è il punteggio finale.

Se invece il pulsante viene premuto entro il tempo DTthreashold, allora Lflash viene acceso per 0.25 secondi  e il punteggio P del giocatore viene incrementato di (DTthreshold - DTreact), dove DTreact è il tempo impiegato dal giocatore per reagire (0 <= DTreact <= DTthreshold).

In questo caso il gioco procede con un nuovo turno, con DTthreashold dimezzato.

***

Realizzare il sistema su Arduino, implementando il programma in C/C++.  Per i parametri, utilizzare valori che si ritengono sensati a partire da valutazioni empiriche. Per tutti gli aspetti non specificati, fare le scelte che si credono più opportune.

***

La consegna consiste in un file compresso zip dal nome PSE1617_COGNOME_NOME_MATRICOLA.zip contenente una cartella di nome PSE1617_COGNOME_NOME_MATRICOLA, con all’interno:

* la cartella hit_the_light, contenente i sorgenti dello sketch Arduino hit_the_light 
* [facoltativo] schema del circuito realizzato con Fritzing (o Eagle)