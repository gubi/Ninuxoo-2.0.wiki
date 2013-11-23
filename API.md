***
Questa pagina è stata tradotta dalle [API ufficiali di Ninuxoo](https://github.com/ninuxorg/ninuxoo/blob/master/JsonAPI.md)

## Ninuxoo JSON API

### Operazioni per la ricerca
| **Operatore** |  **Descrizione** | **URL** | ***NOTE*** |
| :--- | :--- | :--- | :--- |
| `exactquery` | Ricerca esattamente una stringa (ossia eseguendo un AND tra le parole) nella *querystring*.<br />Il parametro opzionale `ip` restringe la ricerca ad un certo indirizzo IP.<br />Il parametro opzionale `filetype` restringe la ricerca ad un certo tipo di file o estensione. | /json.cgi?op=**exactquery**&q=`querystring`&ip=`IP address`&filetype=`extension` ||
| `orquery` | Trova le parole di una stringa nella *querystring*.<br />Il parametro opzionale `ip` restringe la ricerca ad un certo indirizzo IP.<br />Il parametro opzionale `filetype` restringe la ricerca ad un certo tipo di file o estensione. | /json.cgi?op=**orquery**&q=`querystring`&ip=`IP address`&filetype=`extension` ||
| `likequery` | Cerca i risultati con parole simili a quelle indicate in `querystring`, limitando le somiglianze a non più di quelle indicate in `word limit`.<br />Il parametro opzionale `ip` restringe la ricerca ad un certo indirizzo IP.<br />Il parametro opzionale `filetype` restringe la ricerca ad un certo tipo di file o estensione. | /json.cgi?op=**likequery**&q=`querystring`&words=`word limit`&ip=`IP address`&filetype=`extension` ||
| `query` | Ricerca applicando in ordine gli operatori exactquery, orquery e likequery, prova ad ottenere almeno il numero di risultati indicati in `nresults`.<br />Il parametro opzionale `ip` restringe la ricerca ad un certo indirizzo IP.<br />Il parametro opzionale `filetype` restringe la ricerca ad un certo tipo di file o estensione. | /json.cgi?op=**query**&q=`querystring`&nresults=`nresults`&ip=`IP address`&filetype=`extension` | Default value of `nresults` is `200` |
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
| `response description` | *Textual description of the response* |
| `number of result labels` | *Number of set of results found* |
| `search time` | *Time, in seconds, needed to perform the search* |
| `results label` | *The search term or terms that yield to the following results* |
| `exact result flag` | `true` = *`exact` result*<br />`false` = *`or` or `like` result* |
| `number of results` | *Number of resources in the `resources` object* |
| `label` | *The (partial) path on the server* |
| `hierarchy rank` | *The level of the trie's hierarchy.*<br />`2` = *Server's IP/hostname*<br />`1` = *Other protocols (e.g. "smb:")* |
| `resource URI` | *The resource's complete URI* |
| `file name` | *The resource's file name* |
| `file type` | *The resource's file type* |

***

#### Example
```jsonp
{
    responsen: <response number>,
    response: <response description>,
    q: <search terms>,
    nresults: <number of results>,
	nlabels: <number of result labels>,
	searchtime: <search time>,
    results: [
               {
               resultlabel: <results label>,
               exactresult: <exact result flag>,
               nresults: <number of results>,
               resourcetrie: {
                           label: <label>,
                           rank: <hierarchy rank>,
                           resources: [
                                {
                                    uri: <resource URI>,
                                    filename: <file name>,
                                    filetype: <file type>
                                },
                                {
                                    uri: <resource URI>,
                                    filename: <file name>,
                                    filetype: <file type>
                                },
                                ...
                           ],
                           children: [
                                {
                                    label: <label>,
                                    rank: <hierarchy rank>,
                                    resources [
                                       ...
                                    ],
                                    children: [
                                       ...
                                    ]
                                },
                                {
                                    label: <label>,
                                    rank: <hierarchy rank>,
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
               resultlabel: <results label>,
               exactresult: <exact result flag>,
               nresults: <number of results>,
               resourcetrie: {
                      ...
               }
         },
         ...
    ]
}
```

