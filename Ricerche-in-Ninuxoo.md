[&lsaquo; Elenco delle API](API)
***
Questa pagina è stata tradotta dalle [API ufficiali di Ninuxoo](https://github.com/ninuxorg/ninuxoo/blob/master/JsonAPI.md)

### Operazioni per la ricerca
| **Operatore** |  **Descrizione** | **URL** | ***NOTE*** |
| :--- | :--- | :--- | :--- |
| `exactquery` | Ricerca esattamente una stringa (ossia eseguendo un AND tra le parole) nella *querystring*.<br />Il parametro opzionale `ip` restringe la ricerca ad un certo indirizzo IP.<br />Il parametro opzionale `filetype` restringe la ricerca ad un certo tipo di file o estensione. | /json.cgi?op=**exactquery**&q=`querystring`&ip=`IP address`&filetype=`extension` ||
| `orquery` | Trova le parole di una stringa nella *querystring*.<br />Il parametro opzionale `ip` restringe la ricerca ad un certo indirizzo IP.<br />Il parametro opzionale `filetype` restringe la ricerca ad un certo tipo di file o estensione. | /json.cgi?op=**orquery**&q=`querystring`&ip=`IP address`&filetype=`extension` ||
| `likequery` | Cerca i risultati con parole simili a quelle indicate in `querystring`, limitando le somiglianze a non più di quelle indicate in `word limit`.<br />Il parametro opzionale `ip` restringe la ricerca ad un certo indirizzo IP.<br />Il parametro opzionale `filetype` restringe la ricerca ad un certo tipo di file o estensione. | /json.cgi?op=**likequery**&q=`querystring`&words=`word limit`&ip=`IP address`&filetype=`extension` ||
| `query` | Ricerca applicando in ordine gli operatori exactquery, orquery e likequery, prova ad ottenere almeno il numero di risultati indicati in `nresults`.<br />Il parametro opzionale `ip` restringe la ricerca ad un certo indirizzo IP.<br />Il parametro opzionale `filetype` restringe la ricerca ad un certo tipo di file o estensione. | /json.cgi?op=**query**&q=`querystring`&nresults=`nresults`&ip=`IP address`&filetype=`extension` | Il valore di default per `nresults` è `200` |
| `whatsnew` | Riporta le risorse che sono state scansionate di recente, prova ad ottenere almeno il numero di risultati indicati in `nresults` ma non più di quelli | /json.cgi?op=**whatsnew**&nresults=`nresults` | Il valore di default per `nresults` è `200` |
| `serverlist` | Riporta la lista dei Ninuxoo locali trovati | /json.cgi?op=**serverlist** ||

#### Altre operazioni
| **Operatore** |  **Descrizione** | **URL** |
| :--- | :--- | :--- | :--- |
| `resourcestats` | Riporta il numero di risultati attualmente indicizzati dal Motore di Ricerca | /json.cgi?op=**resourcestats** |
| `serverstats` | Riporta il numero totale dei Ninuxoo attualmente in uso dal Motore di Ricerca | /json.cgi?op=**serverstats** |

#### Altre operazioni sui risultati
| **Operatore** |  **Descrizione** |
| :--- | :--- |
| `responsen` | Numero di risposte |
| `response` | Descrizione delle risposte |
| `result` | Risultati |

***

### Risultati delle ricerche
| **Operatore** |  **Valori** *o* **Descrizione** |
| :--- | :--- |
| `response number` |  `200` = *OK*<br />`400` = *Bad request*<br />`418` = *I'm a teapot*<br />`500` = *Server error*<br />`501` = *Not implemented* |
| `response description` | *Descrizione testuale della risorsa* |
| `number of result labels` | *Numero di set di risultati trovati* |
| `search time` | *Tempo, in secondi, impiegato dalla ricerca* |
| `results label` | *Il tipo di ricerca che ha prodotto i seguenti risultati* |
| `exact result flag` | `true` = *`exact` result*<br />`false` = *`or` o `like` result* |
| `number of results` | *Numero di risorse nell'oggetto `resources`* |
| `label` | *Il percorso (parziale) sul server locale* |
| `hierarchy rank` | *Il livello di gerarchia degli alberi.* |
| `resource URI` | *L'URI completo della risorsa (permalink)* |
| `file name` | *Il nome del file* |
| `file type` | *Il tipo di file* |

***

#### Esempio di struttura del risultato
```jsonp
{
    responsen: <numero di risposte>,
    response: <descrizione delle risposte>,
    q: <termini di ricerca>,
    nresults: <numero di risultati>,
	nlabels: <numero di termini trovati>,
	searchtime: <tempo impiegato>,
    results: [
               {
               resultlabel: <risultato per il termine>,
               exactresult: <exact result flag>,
               nresults: <numero di risultati>,
               resourcetrie: {
                           label: <label>,
                           rank: <gerarchia>,
                           resources: [
                                {
                                    uri: <URI della risorsa (con hash)>,
                                    filename: <nome del file>,
                                    filetype: <tipo di file>
                                },
                                {
                                    uri: <resource URI>,
                                    filename: <nome del file>,
                                    filetype: <tipo di file>
                                },
                                ...
                           ],
                           children: [
                                {
                                    label: <label>,
                                    rank: <gerarchia>,
                                    resources [
                                       ...
                                    ],
                                    children: [
                                       ...
                                    ]
                                },
                                {
                                    label: <label>,
                                    rank: <gerarchia>,
                                    resources {
                                       ...
                                    },
                                    children: {
                                       ...
                                    }
                                },
                                ...
                           ]
               }
         },
         {
               resultlabel: <risultato per il termine>,
               exactresult: <exact result flag>,
               nresults: <numero di risultati>,
               resourcetrie: {
                      ...
               }
         },
         ...
    ]
}
```
