***
## Dipendenze
Questo applicativo richiede:
##### Hardware
<table style="width: 100%;">
<tr><td><center><strong>NAS</strong></center></td><td rowspan="3"><center><small>oppure</small></center></td><td><center><strong>NAS + ARM</strong></center></td></td><td rowspan="3"><center><small>oppure</small></center></td><td><center><strong>ARM + HDD</strong></center></td></td></tr>
<tr><td width="150"><br /><center><img src="https://raw.github.com/gubi/Ninuxoo-Semantic-Decentralized/master/common/media/img/mainframe_64.png" alt="1 NAS" /></center><br /></td>
<td width="250"><center><img src="https://raw.github.com/gubi/Ninuxoo-Semantic-Decentralized/master/common/media/img/NAS_ARM.png" alt="NAS + ARM" /></center></td>
<td width="250"><center><img src="https://raw.github.com/gubi/Ninuxoo-Semantic-Decentralized/master/common/media/img/ARM_HDD.png" alt="ARM + HDD" /></center></td>
<tr>
<td><small>Un NAS singolo</small></td><td><small>Un device ARM che controlla il NAS<br />(NAS montato in maniera permanente)</small></td><td><small>Un device ARM con<br />Hard Disk capiente collegato</small></td></tr>
</table>

##### Software
* Condivisione SAMBA opportunamente configurata (almeno una directory in share)
* Server Apache installato
* PHP 5.3 o superiore installato
* OpenSSL
* Avahi daemon
* `sendmail` o `ssmtp` funzionante

****
### Prerequisiti
Per prima cosa è necessario installare tutto il necessario:
```Shell
$ apt-get install php5-common libapache2-mod-php5 php5-cli php5-curl php5-mcrypt openssl avahi-daemon avahi-utils 
```
quindi si può procedere scaricando e scompattando i sorgenti di questo repository:
```Shell
$ wget https://github.com/gubi/Ninuxoo-Semantic-Decentralized/archive/master.zip -O /var/www/temp.zip
$ unzip /var/www/temp.zip -d /var/www/
$ mv /var/www/Ninuxoo-Semantic-Decentralized-master/* /var/www/
$ rm -R /var/www/Ninuxoo-Semantic-Decentralized-master /var/www/temp.zip
```
Tutta l'operazione precedente in un comando solo:
```Shell
$ wget https://github.com/gubi/Ninuxoo-Semantic-Decentralized/archive/master.zip -O /var/www/temp.zip && unzip /var/www/temp.zip -d /var/www/ && mv /var/www/Ninuxoo-Semantic-Decentralized-master/* /var/www/ && rm -R /var/www/Ninuxoo-Semantic-Decentralized-master /var/www/temp.zip
```


Vi sono 2 modi quindi per installare la versione locale di Ninuxoo: attraverso l'installer o manualmente.

#### Installazione automatizzata
Semplicemente, basta richiamare la pagina principale dal proprio browser, inserendo l'indirizzo IP del proprio device nella barra degli indirizzi: un'interfaccia grafica provvederà a creare tutti i files di configurazione necessari.<br />
Per maggiori informazioni è possibile consultare la pagina relativa all'[installer dietro le quinte](Dietro le quinte dell'installer).

#### Installazione manuale
1. Generare una chiave RSA per far sì che tutte le comunicazioni asincrone vengano opportunamente cifrate:
```Shell
$ openssl genrsa -out rsa_2048_priv.pem 2048
$ openssl rsa -pubout -in rsa_2048_priv.pem -out rsa_2048_pub.pem
```
2. Creare e modificare il file [`common/include/conf/config.ini`](./config.ini), con tutti i dati necessari per il funzionamento.
3. Se si possiede una Stazione Meteorologica si vorrà fare in modo che i dati salvati nel database vengano acquisiti dall'interfaccia Meteo, quindi creare il file `common/include/conf/.db.conf` in questo modo:
```ini
[database]
host = "DATABASE HOST"
db_name = "DATABASE NAME"
username = "USERNAME"
password = "PASSWORD"
tables = "Meteo"
```
4. Lanciare quindi lo script [scan.php](./blob/master/scan.php) via terminale
```Shell
$ php scan.php
```
oppure via browser: [http://LOCALHOST/scan.php](http://LOCALHOST/scan.php)

Questo script controlla le condivisioni SAMBA specificate nel file `config.ini`, quindi avvia una scansione ricorsiva e salva il listato nella directory `API`, con il percorso indicato anch'esso nel file `config.ini`.

### Configurazione del crontab
Questo passo è necessario principalmente per chi ha scelto l'installazione manuale.<br />
Tuttavia, poiché l'installazione automatizzata non gode dei permessi di root, potrebbe essere comunque necessaria la creazione manuale del seguente cronjob:
```Shell
$ crontab -e
```
```cron
# Ninuxoo Local scan job
00 */6 * * * root /usr/bin/php /var/www/scan.php
```

## Annunciare il NAS via Avahi
Poiché (come sopra) l'installazione automatizzata non gode dei permessi di root, questo passo è necessario indipendentemente dal tipo di installazione scelto.

### Annunciare il servizio da installazione manuale

### Annunciare il servizio da installazione automatizzata
Copiare il file `common/include/conf/ninuxoo.service` - generato in fase di installazione - in `/etc/avahi/services/ninuxoo.service`:
```bash
$ sudo cp common/include/conf/ninuxoo.service /etc/avahi/services/ninuxoo.service
$ sudo reload avahi-daemon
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