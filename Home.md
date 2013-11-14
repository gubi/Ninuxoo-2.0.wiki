<small>[This Wiki in English](./wiki/Home (en\))</small>
***
## Semantic Decentralized Ninuxoo
<center>![Ninuxoo claim](https://raw.github.com/gubi/Ninuxoo-Semantic-Decentralized/master/common/media/img/ninuxoo_claim.png)</center>


### Differenze con le altre versioni
Ninuxoo è un Motore di Ricerca e di Indicizzazione originariamente creato da [Clauz](https://github.com/cl4u2) per la [Rete Comunitaria inux](https://github.com/ninuxorg), ed è sviluppata su un Server centrale che esplora la Rete Comunitaria in cerca di NAS da scansionare.<br />
Questo la rende molto utile ma molto dispendiosa in termini di risorse impiegate e non sostenibile quando la Rete inizia a contare molti nodi e NAS che devono essere scansionati.<br />
Inoltre l'utente non ha la possibilità - al di là della semplice condivisione SAMBA - di poter scegliere cosa rendere ricercabile, e infine, se il server principale su cui funziona Ninuxoo ha problemi tutto il servizio decade.<br />
Questo è il primo approccio verso la necessaria decentralizzazione per risolvere questi problemi...


### Princìpi di funzionamento
Molti NAS hanno preinstallato un software Server, il ché li rende attivi e raggiungibili attraverso un browser qualunque presso il loro indirizzo IP.<br />
Questo fattore può già risolvere un grande problema: la scansione dei files.<br />
Perciò, perché non lasciare che si occupino di questo compito altrimenti stressante?

Seguendo questo principio, i Server locali scansionano ognuno le proprie directory condivise, quindi ne possono esportare una lista ad albero nella directory [`API`](https://github.com/gubi/Ninuxoo-Semantic-Decentralized/blob/master/API), così facendo al Server Principale non resta altro che caricare e interpretare un semplice file di testo: basta ricorsività remote!<br />
Naturalmente, i proprietari dei NAS decentralizzati sono incentivati anche dal fatto che, in fin dei conti, si tratta pur sempre di un Motore di Ricerca "personale", oltre che un pretesto per ospitare servizi molto utili, quali l'interfaccia Meteo.<br />
Quest'ultima funziona anche se non si è dotati di una Stazione Meteo vera e propria poiché acquisisce i dati dal servizio [OpenWeatherMap](http://openweathermap.org/).


###  Installazione e configurazione
Per prima cosa abbiamo bisogno di scaricare e scompattare i sorgenti di questo repository:
```bash
$ git clone git@github.com:gubi/Ninuxoo-Semantic-Decentralized.git
```

Vi sono 2 modi quindi per installare la versione Locale di Ninuxoo: attraverso l'installer o manualmente.


### Automatica - attraverso l'installer
Semplicemente, basta richiamare la Pagina principale dal proprio browser: un'interfaccia grafica provvederà a creare tutti i files di configurazione necessari.<br />
Per maggiori informazioni è possibile consultare la pagina "[l'installer dietro le quinte](Dietro le quinte dell'installer).


### Manualmente
1. Generare una chiave RSA per far sì che tutte le comunicazioni asincrone vengano opportunamente cifrate:
```shell
$ openssl genrsa -out rsa_2048_priv.pem 2048
$ openssl rsa -pubout -in rsa_2048_priv.pem -out rsa_2048_pub.pem
```
2. Creare una condivisione samba con almeno una directory in share, quindi creare e modificare il file [`config.ini`](./blob/master/config.ini), con tutti i dati necessari per il funzionamento.
3. Se si possiede una Stazione Meteorologica si vorrà fare in modo che i dati salvati nel database vengano acquisiti dall'interfaccia Meteo, quindi creare il file `common/include/conf/.db.conf` in questo modo:
```ini
[database]";
host = "DATABASE HOST"
db_name = "DATABASE NAME"
username = "USERNAME"
password = "PASSWORD"
tables = "Meteo"
```
4. Lanciare quindi lo script [scan.php](./blob/master/scan.php) via terminale
```shell
$ php scan.php
```
oppure via browser: [http://LOCALHOST/scan.php](http://LOCALHOST/scan.php)

Questo script controlla le condivisioni SAMBA specificate nel file `config.ini`, quindi avvia una scansione ricorsiva e salva il listato nella directory `API`, con il percorso indicato anch'esso nel file `config.ini`.


### Configure Cron
Questo passo è necessario per chi ha scelto l'installazione manuale.<br />
Non godendo dei permessi di root, l'installazione automatica potrebbe aver bisogno della creazione manuale del seguente cronjob:
```shell
$ crontab -e
```
```cron
# Ninuxoo Local scan job
00 */6 * * * root /usr/bin/php /var/www/scan.php
```

## Note
* Lo script [`scan.php`](https://github.com/gubi/Ninuxoo-Semantic-Decentralized/blob/master/scan.php) può essere lanciato manaualmente o via cron, come descritto sopra.

### Note per i gestori del Server Principale
Se si vuole che il Server controlli i listati dei NAS remoti, basterà far puntare il crawler verso il file `config.ini` per acquisire maggiori informazioni relative al NAS e ai suoi posizionamenti (per esempio sul percorso relativo ai listati delle condivisioni samba).<br />
Lo script `scan.php` genera 3 tipi di listati:
* `listing` (listato semplice)
* `listing.json` (Array JSON)
* `listing.list` (Array in forma INI)

Scegliere quindi il formato preferito per il suo parsing ;)


## Licenza
Questo è un Progetto Open Source.<br />
Sentitevi liberi di modificarlo e migliorarlo come preferite.<br />
Per maggiori informazioni, consultare la [Licenza](./blob/master/LICENSE) con cui è stato rilasciato.
