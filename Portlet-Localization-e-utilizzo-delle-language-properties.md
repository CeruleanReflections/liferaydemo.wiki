# Portlet Localization e utilizzo delle language properties
Con Liferay, è molto semplice eseguire la traduzione del nostro portlet in varie lingue. 
La traduzione delle componenti avviene attraverso delle **Language keys**, parole chiave che possiamo usare per denominare degli elementi dell'interfaccia del nostro portlet in maniera univoca. Ogni qualvolta utilizzeremo una di quelle parole chiave, Liferay andrà a cercare all'interno del file **Language.properties** attualmente attivo, la stringa assegnata a quella specifica parola chiave. L'insieme dei file Language.properties di un modulo è detto **Resource Bundle** ed è visibile, a meno che diversamente specificato, all'interno del modulo stesso.

Il file **Language.properties** si trova in `resources/content/Language.properties`. È opportuno creare un diverso file per ogni linguaggio in cui intendiamo tradurre il nostro portlet. Il nome convenzionalmente assegnato ai file di traduzione è `Language_xx.properties` dove al posto di "xx" andremo ad inserire l'abbreviativo della lingua selezionata. Nel caso dell'italiano avremmo `Language_it.properties`.

**Attenzione**: Liferay ha dei livelli diversi di precedenza per quanto riguarda il nome mostrato a schermo degli elementi dell'interfaccia del portlet. Di base, il nome mostrato sarà uguale a quello del componente in **lowercase**. Nel caso in cui venga assegnata una label specifica al componente, questa prende la precedenza sul nome della variabile. Se si utilizza una **language key**, questa sovrascriverà il nome mostrato a schermo indipendentemente dal contenuto di nome e label.


#### Esempio
`<liferay-ui:search-container-column-text name="languagekey-name"value="${object.name}" />`

Nel codice mostrato sopra, stiamo dicendo a Liferay che per dare il nome alla colonna di testo, e conseguentemente mostrare a schermo quel nome, dovrà andare a cercare all'interno del file **Language.properties** una voce denominata languagekey-name.
Nel file Language.properties attivo avremo una semplice assegnazione:
`languagekey-name = nomeScelto`

A questo punto, ogni qualvolta richiameremo la **key** languagekey-name, Liferay mostrerà a schermo il nome contenuto all'interno del Language.properties.

**Attenzione**: È buona pratica definire in anticipo, qualora possibile, il nome delle componenti che si prevede dovranno essere tradotte in modo da compilare un Language.properties sufficientemente completo. Ciò riduce drasticamente la complessità della traduzione del nostro portlet, che verrà delegata, in sostanza, ad una copia adeguatamente tradotta del file Language.properties redatto originariamente.

La convenzione per la compilazione delle language key prevede che queste siano scritte in lowercase e staccate da un "-". È opportuno dare nomi specifici alle key al fine di evitare possibili conflitti.
```
oggetto-nome = Nome Oggetto    
oggetto-descrizione = Descrizione Oggetto
oggetto-id = ID Oggetto
oggetto-parametri = Parametri Oggetto #{0} "{1}"
```
L'ultima riga dell'esempio sopra, mostra come passare dei parametri alla nostra key. Per attivarli, una volta richiamata la key nel file .JSP, sarà sufficiente passare i parametri attraverso il comando **arguments**

`arguments="<%= new Object[]{oggetto.getParametro1(), oggetto.getParametro2()} %>"`

## Rendere globale il Resource Bundle
Nel caso in cui avessimo necessità di esportare e rendere visibile il Resource Bundle di un modulo agli altri, sarà sufficiente inserire all'interno del file **bnd.bnd** del modulo che contiene il bundle il seguente codice:
```
 Provide-Capability:\
   liferay.language.resources;\
      resource.bundle.base.name="content.Language";\
      service.ranking:Long="1"
```

Il **service.ranking** è un valore assegnato al bundle che gli conferisce priorità rispetto ad altri bundle con valori di priorità più bassi. Se più bundle utilizzano la stessa language key, sarà quello con il service ranking più alto ad avere la precedenza.
**Importante**: I bundle base di Liferay hanno sempre ranking impostato a -1. Se se ne genera uno custom, che ha naturalmente valore 1, questo ha la precedenza.