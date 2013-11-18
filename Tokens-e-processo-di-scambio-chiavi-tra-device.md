***
I tokens sono principalmente delle chiavi di controllo che indicano ai device se concedere o meno l'uso delle API ad altri device.<br />

Grazie all'implementazione dei tokens è possibile mantenere un buon livello di privacy poiché implicano un complesso sistema di "amicizia" tra macchine, basato su scambio di chiavi [RSA](http://it.wikipedia.org/wiki/RSA) e cifratura [blowfish](http://it.wikipedia.org/wiki/Blowfish).

## Facciamo amicizia?
![Grafico sistema di funzionamento](http://iod.io/share/ninuxoo_token_system.png)

Il meccanismo di acquisizione della fiducia tra NAS Ninuxoo si basa sullo scambio reciproco delle chiavi pubbliche RSA, generate in automatico al momento dell'installazione.<br />
Possiamo paragonare il tutto a due persone che si conoscono e scambiano il numero di cellulare per la prima volta: il primo fa uno squillo al secondo, che poi si salva il numero.

Lo scambio avviene quindi in 3 fasi:

 1. **La macchina B comunica ad A di voler fare amicizia** *(dà il proprio numero di telefono)*<br />Per fare questo deve trasmettere la sua chiave pubblica ad A.<br />I dati vengono cifrati 2 volte con Blowfish: il primo livello contiene la data di inoltro, il secondo la chiave vera e propria.
 2. **A accetta e in cambio fornisce la propria chiave pubblica e un token per B** *(fa uno squillo, dando implicitamente il proprio numero)*<br />I dati vengono cifrati con la chiave pubblica appena fornita da B.<br />A aggiunge B fra i suoi *trusted* in forma di "knower" (conoscente) perché la sua identità deve essere ancora verificata.
 3. **B risponde con la sua chiave pubblica e il token per A** *(conferma che il numero di telefono è il suo)*<br />I dati vengono decifrati con la chiave privata di B.<br />B reinvia ad A la propria chiave pubblica appena fornita e decifrata da A.<br />B aggiunge A fra i suoi *trusted*.

A questo punto, A riceve la chiave pubblicata di B, decifrata per mezzo della propria chiave privata. Una volta confrontata con la precedente, A marca B come *trusted* in via definitiva ("D'accordo, salvo il numero")<br />B si è autenticato e quindi può entrare a far parte delle cerchie di A.

In questo modo sia A che B hanno a disosizione la chiave pubblica RSA e un token (generato dalla chiave) dell'altro.<br />
I device potranno così comunicare, ad esempio per una richiesta di ricerca locale.<br />
Ogni richiesta di API deve essere fornita con il token del richiedente, che viene confrontata tra i files *trusted*; in caso negativo la richiesta viene rigettata: è necessario fare prima amicizia!

Il processo di scambio chiavi, su illustrato ha scadenza temporale e deve avvenire entro 1 minuto.<br />In caso contrario il ciclo deve reiniziare daccapo. 

***
