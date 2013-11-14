<small>[This Wiki in English](./wiki/Home (en\))</small>
***
## Semantic Decentralized Ninuxoo
<center>![Ninuxoo claim](https://raw.github.com/gubi/Ninuxoo-Semantic-Decentralized/master/common/media/img/ninuxoo_claim.png)</center>

Ninuxoo è un Motore di Ricerca e di Indicizzazione creato da [Clauz](https://github.com/cl4u2) per la [Rete Comunitaria inux](https://github.com/ninuxorg).

### Differenze con le altre versioni
La versione iniziale di Ninuxoo è sviluppata su un Server centrale che esplora la Rete Comunitaria in cerca di NAS da scansionare.<br />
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

### Automatic - via installer
Simply launch your `localhost` from browser, the installer will provide to create all config files.

### Manual installation
Then, create and edit a [`config.ini`](./blob/master/config.ini) file, which contains all data required to run.<br />
Once you have configured samba directories, you can launch [scan.php](./blob/master/scan.php) via terminal

```bash
$ php scan.php
```

or via browser: [http://LOCALHOST/scan.php](http://LOCALHOST/scan.php)

This script check samba directories specified in the `config.ini` file, then start a scan recursion and save the listing in the API folder also specified in the `config.ini`.

### Configure Cron
Add these lines to your crontab:
```bash
$ crontab -e
```
```cron
# Ninuxoo Local scan job
00 */6 * * * root /usr/bin/php /var/www/scan.php
```

## Notes
* The script [`scan.php`](https://github.com/gubi/Ninuxoo-Semantic-Decentralized/blob/master/scan.php) can be launched manually or via cron, as described above


### Note for the owner of the Main Server
If you want that your server checks remote NAS, just point the crawler to `config.ini` file for retrieve further instructions about listing output position.<br />
The script `scan.php` generates three files type of listing:
* `listing` (simple list)
* `listing.json` (JSON array)
* `listing.list` (INI array)

Choose one to parse as you like :)


## License
This is an Open Source Project.<br />
Feel free to edit and improve as you like.<br />
For further info, please see the [License](./blob/master/LICENSE) section.
