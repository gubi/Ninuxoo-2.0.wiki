***
## Dipendenze
Questo applicativo richiede:
##### Hardware
* Un NAS

oppure

* Un device ARM che lo controlla (NAS montato in maniera permanente)

oppure

* un device ARM con Hard Disk capiente collegato

##### Software
* Condivisione SAMBA opportunamente configurata (almeno una directory in share)
* Server Apache installato
* PHP 5.3 o superiore installato
* OpenSSL installato

****
### Prerequisito
Per prima cosa è necessario scaricare e scompattare i sorgenti di questo repository:
```shell
$ git clone git@github.com:gubi/Ninuxoo-Semantic-Decentralized.git
```

Vi sono 2 modi quindi per installare la versione Locale di Ninuxoo: attraverso l'installer o manualmente.

### Installazione automatizzata
Semplicemente, basta richiamare la Pagina Principale dal proprio browser: un'interfaccia grafica provvederà a creare tutti i files di configurazione necessari.<br />
Per maggiori informazioni è possibile consultare la pagina relativa all'[installer dietro le quinte](Dietro le quinte dell'installer).

### Installazione manuale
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

### Configurazione del crontab
Questo passo è necessario per chi ha scelto l'installazione manuale.<br />
Non godendo dei permessi di root, l'installazione automatizzata potrebbe aver bisogno della creazione manuale del seguente cronjob:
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