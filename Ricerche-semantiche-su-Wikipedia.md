[&lsaquo; Pagina delle API](API)
***
Percorso: `./API/Semantic_data/`<br>
Tipo di accesso: `libero`

Usando queste API si richiamerà la classe [get_semantic_data](https://github.com/gubi/Ninuxoo-2.0/blob/master/common/include/classes/get_semantic_data.class.php) che consente di estrapolare alcuni dati da Wikipedia attraverso l'impiego di query semantiche.<br>
La classe effettua una ricerca usando le API ufficiali di Wikipedia, e con il primo risultato attinente effettua una query SPARQL su dbpedia, estrapolando così i relativi dati semantici. 

È possibile ricavare dati sui seguenti temi:
* Libri
* Album musicali
* Film
* Personaggi storici o di fama

### Fare una ricerca
#### Contesto
| **Operatore** | **Descrizione** | **URL** |
| :--- | :--- | :--- | :--- |
| `album` | Ricerca il titolo dell'album musicale indicato | <tt>./API/Semantic_data/?**album**=*titolo*</tt> |
| `book` | Ricerca il titolo del libro indicato | <tt>./API/Semantic_data/?**book**=*titolo*</tt> |
| `film` | Ricerca il titolo del film indicato | <tt>./API/Semantic_data/?**film**=*titolo*</tt> |
| `person` | Ricerca il nome dell'artista o personaggio indicato | <tt>./API/Semantic_data/?**person**=*titolo*</tt> |

Di default il risultato verrà esportato in formato `jsonp`

<br>

#### Cambiare il formato di esportazione
| **Operatore** | **Descrizione** | **URL** | **Note** |
| :--- | :--- | :--- | :--- | :--- |
| `array` | Visualizza la struttura dell'array | <tt>./API/Semantic_data/?contesto=titolo&**format**=*array*</tt> | |
| `json` | Esporta in json | <tt>./API/Semantic_data/?contesto=titolo&**format**=*json*</tt> | |
| `jsonp` | Esporta in json (leggibile) | <tt>./API/Semantic_data/?contesto=titolo&**format**=*jsonp*</tt> | *default* |
| `html` | Esporta in html | <tt>./API/Semantic_data/?contesto=titolo&**format**=*html*</tt> | |

**Nota**: è possibile aggiungere il parametro opzionale <tt>&**output**=*html*</tt> nel caso in cui si desideri che il testo <u>all'interno</u> della struttura sia pre-formattato in html.

<br>

### Debug
È possibile fare un debug della ricerca e dei risultati ottenuti aggiungendo semplicemente <tt>**debug**=*true*</tt>.<br>
L'output del debug somiglierà a quanto segue:
```text
Search result in Wikipedia: {PAGINA WIKIPEDIA - RISULTATO DELLA RICERCA}

dbpedia page: http://it.dbpedia.org/resource/{PAGINA WIKIPEDIA - RISULTATO DELLA RICERCA}

SPARQL ENDPOINT:
http://it.dbpedia.org/sparql

QUERY IN ENDPOINT:
http://it.dbpedia.org/sparql?query=PREFIX+dbo%3A+%3Chttp%3A%2F%2Fdbpedia.org%2Fontology%2F%3E%0APREFIX+dbp%3A+%3Chttp%3A%2F%2Fit.dbpedia.org%2Fproperty%2F%3E%0APREFIX+dbpp%3A+%3Chttp ...

SEMANTIC QUERY:
*********************************************************************************

PREFIX dbo: <http://dbpedia.org/ontology/>
PREFIX dbp: <http://it.dbpedia.org/property/>
PREFIX dbpp: <http://dbpedia.org/property/>
PREFIX dbr: <http://dbpedia.org/resource/>
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX dcterms: <http://purl.org/dc/terms/>
PREFIX event: <http://purl.org/NET/c4dm/event.owl#>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>
PREFIX mo: <http://purl.org/ontology/mo/>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX tl: <http://purl.org/NET/c4dm/timeline.owl#>
PREFIX xs: <http://www.w3.org/2001/XMLSchema#>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>

SELECT * WHERE {
	?item a ...
} LIMIT 1
*********************************************************************************

QUERY RESULT:
---------------------------------------------------------------------------------

EasyRdf_Sparql_Result Object
(
    [type:EasyRdf_Sparql_Result:private] => bindings
    [boolean:EasyRdf_Sparql_Result:private] => 
    [ordered:EasyRdf_Sparql_Result:private] => 
    [distinct:EasyRdf_Sparql_Result:private] => 
    [fields:EasyRdf_Sparql_Result:private] => Array
        (
            [0] => item
            ...


---------------------------------------------------------------------------------
Ninuxoo 2.0 Semantic query engine
Query generata automaticamente il 05/03/2014 alle 10:59:16
Tempo di esecuzione: 4.59286 secondi.
```

#### Cambiare l'output del debug
| **Operatore** | **Descrizione** | **URL** | **Note** |
| :--- | :--- | :--- | :--- | :--- |
| `array` | Visualizza la struttura dell'array | <tt>./API/Semantic_data/?contesto=titolo&**format**=*array*</tt> | *default* |