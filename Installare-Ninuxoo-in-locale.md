***
# Requisiti
Questo applicativo richiede:
#### Hardware
<table style="width: 100%;">
<tr><td><center><strong>NAS</strong></center></td><td rowspan="3"><center><small>oppure</small></center></td><td><center><strong>NAS + ARM</strong></center></td></td><td rowspan="3"><center><small>oppure</small></center></td><td><center><strong>ARM + HDD</strong></center></td></td></tr>
<tr><td width="150"><br /><center><img src="https://raw.github.com/gubi/Ninuxoo-2.0/master/common/media/img/mainframe_64.png" alt="1 NAS" /></center><br /></td>
<td width="250"><center><img src="https://raw.github.com/gubi/Ninuxoo-2.0/master/common/media/img/NAS_ARM.png" alt="NAS + ARM" /></center></td>
<td width="250"><center><img src="https://raw.github.com/gubi/Ninuxoo-2.0/master/common/media/img/ARM_HDD.png" alt="ARM + HDD" /></center></td>
<tr>
<td><small>Un NAS singolo</small></td><td><small>Un device ARM che controlla il NAS<br />(NAS montato in maniera permanente)</small></td><td><small>Un device ARM con<br />Hard Disk capiente collegato</small></td></tr>
</table>

#### Software
* Server Apache installato
* PHP 5.3 o superiore installato
* OpenSSL
* Avahi daemon
* `sendmail` o `ssmtp` funzionante

****
# Prerequisiti
Per prima cosa è necessario installare tutto il necessario:
```Shell
$ apt-get install php5-common php5-json libapache2-mod-php5 php5-cli php5-curl php5-mcrypt openssl avahi-daemon avahi-utils id3v2 epub-utils graphicsmagick-imagemagick-compat lame
```
quindi si può procedere scaricando e scompattando i sorgenti di questo repository:
```Shell
$ git clone git@github.com:gubi/Ninuxoo-2.0.git /var/www/
```
Da notare che è consentito il cloning solo nelle directory vuote. Per maggiori info visitare la [documentazione di git](http://git-scm.com/docs/git-clone#_options)


# Installazione di Ninuxoo
Semplicemente, basta richiamare la pagina principale dal proprio browser, inserendo l'indirizzo IP del proprio device nella barra degli indirizzi: un'interfaccia grafica provvederà a creare tutti i files di configurazione necessari.<br />
Per maggiori informazioni è possibile consultare la pagina relativa all'[installer dietro le quinte](Dietro le quinte dell'installer).

# Passi successivi
## Permessi dei files e delle directory
Gli script dovrebbero provvedere alla assegnazione dei giusti permessi a files e directory, tuttavia potrebbe capitare che una volta installato il tutto non è possibile effettuare il login o che le modifiche alle impostazioni non abbiano effetto. In tal caso si hanno problemi coi permessi e si può risolvere semplicemente dando i permessi in scrittura a tutta la directory `common`, compresi tutti i files contenuti.

Sono anche stati testati permessi `777` a tutta la directory `/var/www/` senza riscontrare falle nella sicurezza.

## Configurazione del crontab
Poiché l'installazione automatizzata non gode dei permessi di root, potrebbe essere comunque necessaria la creazione manuale del seguente cronjob:
```Shell
$ crontab -e
```
```cron
# Ninuxoo Local scan job
00 */6 * * * root /usr/bin/php /var/www/scan.php
```

## Annunciare il NAS via Avahi
Poiché (come sopra) l'installazione automatizzata non gode dei permessi di root, questo passo è necessario indipendentemente dal tipo di installazione scelto.

Copiare il file `common/include/conf/ninuxoo.service` - generato in fase di installazione - in `/etc/avahi/services/ninuxoo.service`:
```bash
$ sudo cp common/include/conf/ninuxoo.service /etc/avahi/services/ninuxoo.service
$ sudo reload avahi-daemon
```

## Note
* Lo script [`scan.php`](https://github.com/gubi/Ninuxoo-2.0/blob/master/scan.php) può essere lanciato manaualmente o via cron, come descritto sopra.