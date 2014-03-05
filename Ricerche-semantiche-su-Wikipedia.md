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
| `album` | Ricerca il titolo dell'album musicale indicato  | <tt>./API/Semantic_data/?**album**=*titolo*</tt> |
| `book` | Ricerca il titolo del libro indicato  | <tt>./API/Semantic_data/?**book**=*titolo*</tt> |
| `film` | Ricerca il titolo del film indicato  | <tt>./API/Semantic_data/?**film**=*titolo*</tt> |
| `person` | Ricerca il nome dell'artista o personaggio indicato  | <tt>./API/Semantic_data/?**person**=*titolo*</tt> |

Di default verrà riportato il risultato in formato `json`

#### Cambiare il formato di output
| **Operatore** | **Descrizione** | **URL** |
| :--- | :--- | :--- | :--- |
| `array` | Visualizza la struttura dell'array  | <tt>./API/Semantic_data/?**album**=*titolo*</tt> |
| `json` | Ricerca il titolo del libro indicato  | <tt>./API/Semantic_data/?**book**=*titolo*</tt> |
| `html` | Ricerca il nome dell'artista o personaggio indicato  | <tt>./API/Semantic_data/?**person**=*titolo*</tt> |