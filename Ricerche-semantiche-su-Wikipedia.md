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
* Cose o oggetti

### Fare una ricerca
#### Contesto
| **Operatore** | **Descrizione** | **URL** |
| :--- | :--- | :--- | :--- |
| `album` | Ricerca il titolo dell'album musicale indicato | <tt>./API/Semantic_data/?**album**=*titolo*</tt> |
| `book` | Ricerca il titolo del libro indicato | <tt>./API/Semantic_data/?**book**=*titolo*</tt> |
| `film` | Ricerca il titolo del film indicato | <tt>./API/Semantic_data/?**film**=*titolo*</tt> |
| `person` | Ricerca il nome dell'artista o personaggio | <tt>./API/Semantic_data/?**person**=*titolo*</tt> |
| `thing` | Ricerca il nome di un oggetto o di una cosa | <tt>./API/Semantic_data/?**person**=*titolo*</tt> |

Nota: le query di ricerca possono essere concatenate.<br>
Di default il risultato verrà esportato in formato `json`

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
È possibile fare un debug della ricerca e dei risultati ottenuti aggiungendo semplicemente <tt>**debug**=*true*</tt>.

#### Cambiare l'output del debug
| **Operatore** | **Descrizione** | **URL** | **Note** |
| :--- | :--- | :--- | :--- | :--- |
| `array` | Visualizza solo i risultati semantici sotto forma di array | <tt>./API/Semantic_data/?contesto=titolo&debug=true&**output**=*array*</tt> | |
| `object` | Visualizza solo i risultati semantici sotto forma di oggetto | <tt>./API/Semantic_data/?contesto=titolo&debug=true&**output**=*object*</tt> | |
| `all` | Visualizza i risultati semantici sia sotto forma di oggetto che di array | <tt>./API/Semantic_data/?contesto=titolo&debug=true&**output**=*all*</tt> | *default* |

### Usare la classe di codice
Seguire il seguente esempio:
```php
require_once("get_semantic_data.class.php");
$semantic_data = new semantic_data();
	// As example
	$semantic_data->output("html");
	$semantic_data->format("array");
$semantic_data->thing(rawurldecode($_GET["thing"]));
// Set "false" if you want the output in a variable or nothing if you want to print to screen directly
$result = $semantic_data->export(false);
```