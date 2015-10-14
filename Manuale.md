![](http://www.ol3.eu/images/logo2.png)

Associazione
OL3 - Innovation Technologies
via Michele Imperiali ,177
Francavilla Fontana (BR)

www.ol3.eu
info@ol3.eu

cell +39 333 4798667
tel +39 0831 1706079






AllertaCittadini
Soluzione software Open Source per l’allerta della popolazione in caso di calamità naturale


Manuale di installazione ed utilizzo


Premessa
Con in progetto MESIST la nostra associazione ha approfondito l'esigenza di dotare la Pubblica Amministrazione (dotazione obbligatoria secondo la legge ) di uno strumento che vada a soddisfare uno dei punti imposti dalla Protezione Civile nella Pianificazione di Emergenza : l'allertamento della popolazione.

I recenti fatti (20/09/2015) che hanno interessato la provincia di Brindisi con ingenti danni causati da grandine e allagamenti nei comuni di Francavilla Fontana, Oria e Latiano ci hanno sollecitato il passaggio da "Progetto" a "Prodotto".
Grazie a gli strumenti messi a disposizione dall' Open Source, in primis per questo progetto Telegram, abbiamo costruito AllertaCittadini.

AllertaCittadini è una applicazione sviluppata in Open Source (qui tutto il codice sorgente) che consente di inviare un messaggio istantaneo ad un grande numero di contatti.

E' disponibile su Android, iPhone e iPad, Windows Phone ma anche su PC, Mac e Linux. L'associazione OL3 l'ha implementata e installata sul proprio server e la mette a disposizione di chiunque la volesse utilizzare.

Dichiarazione di responsabilità
AllertaCittadini viene distribuito sotto forma di codice sorgente aperto disponibile su Github sotto licenza GNU GPL-2+ (GNU General Public License versione 2 o superiore). Il software viene fornito così com'è e non è offerto alcun tipo di garanzia. Chiunque può derivare il progetto, modificarlo e distribuirlo purchè il nuovo progetto derivato sia rilasciato sotto la stessa licenza GNU GPL-2+.

L’invio del messaggio è demandanto a Telegram. L’affidabilità del servizio di recapito del messaggio è da attribuirsi ai servizi di Telegram e non all’Associazione OL3 che ne usa il servizio. 

La notifica del messaggio di allerta avverrà solo se il dispositivo destinatario è collegato alla rete dati.

Sarà responsabilità e cura dell’Amministrazione promuoverne l’uso e garantirne l’affidabilità e la tempestività in caso di calamità.

L’Associazione OL3 non si fa carico di garanzie sul funzionamento del sistema, non si fa carico di garanzie sulla notifica dei messaggi, non si fa carico di come le credenziali di accesso al servizio, implementato su protocollo sicuro (https), verranno gestite dall’Amministrazione.


Introduzione
Il sistema implementato si basa su Telegram.
Telegram è una applicazione libera, senza costi di utilizzo, per la messaggistica istantanea (tipo WhatsApp).
Una volta installato Telegram sul proprio, smartphone o PC, lo si potrà utilizzare con i propri contatti proprio come un qualunque programma di messaggistica.
Il sistema implementato da OL3 prevede la sottoscrizione, da parte dell’utente/cittadino, ad un servizio specifico di Allerta per città. Il servizio viene implementato da OL3 su richiesta dello specifico Comune e fornito in maniera del tutto gratuita sulla base del lavoro volontario dei suoi soci.
Una volta implementato il servizio OL3 fornisce al Sindaco del Comune richiedente le credenziali per inviare i messaggi in caso di calamità.
Quando il Sindaco, o un suo incaricato di fiducia, invierà il messaggio di “Allerta” questo verrà notificato su tutti i dispositivi dei sottoscrittori raggiungibili in quel momento dai servizi di Telegram.

Configurazione
Per dotarsi del servizio basta compilare il modulo, fornito dall’Associazione OL3, disponibile a questo indirizzo:

http://goo.gl/forms/FBMDbU0cpY

Sarà cura dei soci di OL3 contattare l’Amministrazione a stretto giro per concordare l’implementazione del servizio.

Installazione
Il sistema AllertaCittadini richiede che l’utente/cittadino segua questa semplice procedura:

1) Installi Telegram sul proprio smartphone cercando l’app apposita all’installazione:











Android
Apple
Windows Phone
Mac/Win/Linux PC

2) Una volta installato Telegram si deve cercare, fra i contatti di questo “@Allerta” seguito dal nome della propria città (sotto l’esempio per Oria):
















3) “Toccare” il contatto trovato e poi “toccare” sul bottone “Avvia” sotto:

















4) Si sarà così inviato il comando “/Start” che avvia la procedura di sottoscrizione:
















5) Attendere qualche minuto per ricevere il messaggio di registrazione al servizio:
















Utilizzo
Nel momento in cui la Protezione Civile o altro ente abilitato fornisce l’informazione relativa all’allerta al Sindaco della propria Città questo può direttamente, o mediante personale di sua fiducia, inviare l’allerta a tutti i sottoscrittori del servizio in maniera rapida.

1) Mediante il servizio, offerto dall’Associazione OL3 - Innovation Technologies, con accesso riservato si ha la possibilità di lanciare l’allerta, toccando o cliccando il bottone relativo all’allerta relativa (nell’immagine relativa al prototipo testato sono abilitati tutti i bottoni, nel caso reale il Sindaco vedrà solo i bottoni relativi al suo comune):










2) Il sistema risponderà con il numero di cittadini ai quali si sta inviando il messaggio:

























Messaggio di allerta

I Cittadini riceveranno, dal contatto relativo al servizio al quale si sono sottoscritti, il messaggio:
