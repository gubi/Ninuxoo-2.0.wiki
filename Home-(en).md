<small>[Leggi in Italiano](https://github.com/gubi/Ninuxoo-2.0/wiki)</small>
***
<h1 align="center">Semantic Decentralized Ninuxoo</h1>
<p align="center">
<img alt="Ninuxoo claim" src="https://raw.github.com/gubi/Ninuxoo-Semantic-Decentralized/master/common/media/img/ninuxoo_claim.png"><br />
</p>
Beta version
<br/>
<hr />
<br/>

## .preamble
### What is Ninuxoo
[Ninuxoo](http://ninux.org/NinuXoo) is a local search engine and file indexer made by [Clauz](https://github.com/cl4u2) for the [Ninux Wireless Community Network](https://github.com/ninuxorg)

<br />

### What's the difference with previous versions
The [first Ninuxoo](https://github.com/cl4u2/ninuxoo) version is a centralized Server application, which widely explore an indexed Wireless Comunity Network (IPV4 blocks `192.168/16`, `172.16/12`  and `10/8`), searching (machine-by-machine) resources to scan.<br />
**This application is very useful and stimulate neighbors/community relations, also between rural areas.**<br />**Great Job!**<br />
<br />

But there's a little problem:<br /> it's very very energy expensive, after pressing `RETURN` your local machine will look like a local Nuclear Reactor Core...<br />

<p align="center">
<img width="460" height="300" src="https://memegenerator.net/img/instances/65063901/burn-it-you-should-burn-the-server.jpg">
</p>

<br />

Not sustainable when a Network contains a lot of resources to scan periodicly...

<br />

## Semantic Decentralized Ninuxoo
### Working principle
This Ninuxoo version is a decentralized approach to solve this issue...
Most NAS devices have a preinstalled Server software that can easily provide their tree-list on-demand.<br />
Therefore, why not leave them this "tiring" work?

In this way, remote servers can periodically scan itself and export the tree-list in [API directory](https://github.com/gubi/Ninuxoo-Semantic-Decentralized/blob/master/API), so the Main Server will need only to load a simple text file:<br />
**stop scanning remote directories, just agreed machines to share their indexes!**<br />
<br />
Obviously, decentralized owners are also encouraged to install and use their local Ninuxoo version, because:<br />
1. Is a personal, local network search and archive engine
2. Is customizable with plugins like a local Meteo map, which works also with Meteo Station sensors (`UPDATE 2021-02-19` - "and also with smart devices")...
3. Resources through network can share resources though their-self, with a basic RSA key-pairing (`UPDATE 2021-02-19` - "can now exchange through crypto-coins")<br />
   See [the Tokens and keys description (in italian)](https://github.com/gubi/Ninuxoo-2.0/wiki/Tokens-e-processo-di-scambio-chiavi-tra-device)
   ![Grafico sistema di funzionamento](https://raw.github.com/gubi/Ninuxoo-Semantic-Decentralized/master/common/media/img/ninuxoo_token_system.png)

<br />
<hr />
<br />

# Documentation

## Istalling and configuring
First you need to clone this repo:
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
