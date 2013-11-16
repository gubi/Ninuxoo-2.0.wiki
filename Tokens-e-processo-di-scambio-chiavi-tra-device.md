***
I tokens sono principalmente delle chiavi di controllo che indicano ai device se concedere o meno l'uso delle API ad altre macchine (altre versioni di Ninuxoo).<br />

Grazie all'implementazione dei tokens è possibile mantenere un buon livello di privacy poiché implicano un complesso sistema di "amicizia" tra macchine, basato su scambio di chiavi [RSA](http://it.wikipedia.org/wiki/RSA) e cifratura [blowfish](http://it.wikipedia.org/wiki/Blowfish).

Il motivo per cui è stato scelto di non usare direttamente RSA per la cifratura delle stesse comunicazioni è da imputarsi alla necessità per alcuni sistemi di dover installare le [librerie OpenSSL di php](http://us3.php.net/manual/it/book.openssl.php).<br />
Tuttavia, eseguendo direttamente comandi shell sarebbe stato talvolta necessario lavorare su files e non su variabili GET.<br />

L'algoritmo Blowfish è abbastanza veloce e si presta comunque molto bene allo scopo, consentendo anche soluzioni più originali...

## Facciamo amicizia?
Il meccanismo di acquisizione della fiducia tra NAS Ninuxoo si basa sullo scambio reciproco delle chiavi pubbliche RSA, generate in automatico al momento dell'installazione.<br />
Possiamo paragonare il tutto a due persone che si conoscono e scambiano il numero di cellulare per la prima volta: il primo fa uno squillo al secondo, che si salva il numero.

Lo scambio avviene quindi in 2 fasi, in cui vengono stabilite 3 connessioni:

 1. **La macchina B comunica ad A di voler fare amicizia** *(dà proprio numero di telefono)*<br />Per fare questo deve trasmettere la sua chiave pubblica ad A.<br />I dati vengono cifrati con una password valida 1 minuto.<br />
 2. **A accetta e in cambio fornisce la propria chiave pubblica e un token per B** *(fa uno squillo, dando implicitamente il proprio numero)*<br />I dati vengono cifrati con l'hash sha1 della chiave pubblica di B.<br />A aggiunge B fra i suoi *trusted* ma in forma di "knower", ovvero crea un file con il suo indirizzo IP e la sua chiave pubblica il cui nome è il token per le comunicazioni con lui, ma la sua identità deve essere ancora verificata.
 3. **B risponde con il token per A** *(conferma che il numero di telefono è il suo)*<br />I dati vengono cifrati con l'hash sha1 della chiave pubblica di A.<br />B aggiunge A fra i suoi *trusted*: crea un file con il suo indirizzo IP e la sua chiave pubblica il cui nome è il token per le comunicazioni con lui.
 4. **A marca B come *trusted* in via definitiva** *(d'accordo, salva il numero)*<br />B si è autenticato e quindi può entrare a far parte delle cerchie di A.

A questo punto tra i device potranno avere luogo comunicazioni, quali ad esempio una richiesta di ricerca locale.<br />
Ogni richiesta di API deve essere fornita con il token del richiedente, che viene confrontata tra i files *trusted*; in caso negativo la richiesta viene rigettata: è necessario fare prima amicizia!

***
