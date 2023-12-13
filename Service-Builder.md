# Service Builder

In Liferay, un **"service builder module"** è un modulo che consente di generare automaticamente il codice sorgente per la gestione dei dati, della loro persistenza, del caching e delle operazioni di base su tabelle di database **(CRUD)**. Questo modulo semplifica notevolmente lo sviluppo di applicazioni basate su Liferay, consentendo agli sviluppatori di definire l'architettura dati del proprio progetto in un file XML chiamato **"service.xml"** e poi generare automaticamente il codice sorgente per la persistenza dei dati, i servizi, i finder e molto altro.

**Nota**: è possibile utilizzarlo senza persistenza per creare, ad esempio, web services.

## Features del Service Builder
- Persistence layer basato su **Hibernate**
- Dependency Injection basata su **OSGi Declarative Services (DS)**

## Tipico workflow per realizzare il Service Builder
1. Definire entità e finders nel service.xml
2. Run del buildService task
3. Modifica delle classi di implementazione
4. Run del buildService task
5. Sviluppo dell'app

## Quando eseguire la build del service.xml
- Se il file è stato modificato
- Se le signature dei metodi delle classi di implementazione sono state modificate

## Best practices per l'implementazione delle CRUD

Liferay raccomanda di creare le CRUD con le seguenti convenzioni:
- `{entity}ServiceImpl.add(userId, groupId,{all entity fields},{serviceContext});`
  - returns created {entity}
- `{entity}ServiceImpl.update({primaryKey},{all entity fields},{serviceContext});`
  - returns updated {entity}
- `{entity}ServiceImpl.delete({primaryKey});`
  - returns deleted {entity}

## Configurazione service.xml

Ora, esaminiamo il significato del codice fornito nel file **"service.xml"** di un **"service builder module"** di Liferay:

```xml
<service-builder dependency-injector="ds" package-path="com.sample.gradebook">
    <namespace>Gradebook</namespace>
    <entity name="Assignment">
        <!-- PK fields -->
        <column name="assignmentId" primary="true" type="long"></column>

        <!-- Group instance -->
        <column name="groupId" type="long"></column>

        <!-- Audit fields -->
        <column name="companyId" type="long"></column>
        <column name="userId" type="long"></column>
        <column name="userName" type="String"></column>
        <column name="createDate" type="Date"></column>
        <column name="modifiedDate" type="Date"></column>
        <column name="dueDate" type="Date"></column>
        <column name="title" type="String"></column>
        <column name="description" type="String"></column>

        <!-- Order -->
        <order by="asc">
            <order-column name="title" />
        </order>

        <!-- Finders -->
        <finder return-type="Collection" name="GroupId">
            <finder-column name="groupId"></finder-column>
        </finder>

        <!-- Reference to Group etity service-->
        <reference entity="Group" package-path="com.liferay.portal"></reference>
        
        <!-- Entity service needed for the integration to Asset framework -->
        <reference entity="AssetEntry" package-path="com.liferay.portlet.asset"></reference>
        <reference entity="AssetLink" package-path="com.liferay.portlet.asset"></reference>
        <reference entity="AssetTag" package-path="com.liferay.portlet.asset"></reference>
    </entity>
    
    <!-- Exception -->
    <exceptions>
    	<exception>AssignmentValidation</exception>
    </exceptions>
</service-builder>
```
Questo frammento di "service.xml" definisce l'entità "Assignment" che rappresenta una tabella del database. Ecco cosa significa ciascun elemento all'interno di questo file:

- `<service-builder>`: Questo elemento inizia la definizione del service builder. La dichiarazione "dependency-injector" indica che viene utilizzato Dependency Injection 
  (in genere "ds" per DataSource) per l'accesso al database. "package-path" specifica il package in cui verranno generati i servizi e le classi correlate.

- `<namespace>`: Questo elemento specifica il namespace del servizio, che è "Gradebook" in questo caso. Questo namespace verrà utilizzato nelle classi generate.

- `<entity>`: Questo elemento definisce un'entità, che corrisponde a una tabella del database. In questo caso, viene definita l'entità "Assignment".

- `<column>`: Gli elementi `<column>` definiscono i campi della tabella. Ogni `<column>` specifica il nome, il tipo e altre informazioni sul campo, come se sia una chiave primaria ("primary") o meno.

- `<order>`: Questo elemento specifica l'ordinamento predefinito dei dati. In questo caso, i dati verranno ordinati in modo ascendente in base al campo "title".

- `<finder>`: Questo elemento definisce un metodo di ricerca personalizzato che può essere utilizzato per cercare dati nell'entità. In questo caso, viene definito un finder chiamato "GroupId" 
   che accetta un parametro "groupId" e restituisce una collezione di risultati.
   

- `<reference entity="Group" package-path="com.sample.portal"></reference>`: Questo riferimento indica che l'entità "Group" è necessaria come parte dell'integrazione del servizio. 
  L'entità "Group" fa parte del pacchetto "com.sample.portal". Questo potrebbe essere utilizzato per collegare o associare entità o dati specifici dell'entità "Group" con l'entità 
  principale del tuo servizio, ad esempio "Assignment" se hai definito un servizio di gestione degli incarichi.

- `<reference entity="AssetEntry" package-path="com.sample.portlet.asset"></reference>`: Questo riferimento indica che l'entità "AssetEntry" è necessaria per l'integrazione con il 
  framework Asset. L'entità "AssetEntry" è parte del pacchetto "com.sample.portlet.asset". AssetEntry è una parte chiave del framework Asset di Liferay e viene utilizzata per rappresentare 
  un elemento di contenuto in Liferay che può essere etichettato e categorizzato.

- `<reference entity="AssetLink" package-path="com.sample.portlet.asset"></reference>`: Questo riferimento indica che l'entità **"AssetLink"** è necessaria per l'integrazione con il framework **Asset**. 
  L'entità **"AssetLink"** è parte del pacchetto "com.sample.portlet.asset". AssetLink è utilizzata per creare collegamenti tra elementi di contenuto, consentendo, ad esempio, di creare collegamenti 
  tra diverse risorse.

- `<reference entity="AssetTag" package-path="com.sample.portlet.asset"></reference>`: Questo riferimento indica che l'entità **"AssetTag"** è necessaria per l'integrazione con il framework Asset. 
  L'entità "AssetTag" è parte del pacchetto "com.sample.portlet.asset". AssetTag è utilizzata per rappresentare le etichette associate agli elementi di contenuto e per consentire la categorizzazione dei contenuti.

In breve, questi riferimenti indicano che il servizio o l'entità principale che stai definendo nel tuo progetto Liferay ha delle dipendenze da altre entità, come "Group", "AssetEntry", 
"AssetLink" e "AssetTag", che sono necessarie per il corretto funzionamento dell'integrazione con il framework Asset di Liferay. Questo è un esempio di come Liferay semplifica l'integrazione tra le diverse parti della sua piattaforma e consente di gestire facilmente la gestione dei dati e dei contenuti.

- `<exceptions><exception>AssignmentValidation</exception></exceptions>`: serve per definire le eccezioni personalizzate associate all'entità (o modello) specificata nell'`<entity>` del tuo servizio. In questo caso, l'entità in questione è "Assignment".

  - `<exceptions>`: Questo elemento racchiude le dichiarazioni delle eccezioni personalizzate associate all'entità. Le eccezioni personalizzate sono utilizzate per gestire situazioni eccezionali o errori specifici che possono verificarsi durante le operazioni sulle entità (ad esempio, durante l'inserimento o l'aggiornamento dei dati).

  - `<exception>`: Questo elemento all'interno di `<exceptions>` definisce una specifica eccezione personalizzata. Nel tuo caso, l'eccezione personalizzata è chiamata "AssignmentValidation". Questo nome è generalmente definito dallo sviluppatore e può essere utilizzato successivamente nel codice sorgente per catturare e gestire errori specifici legati all'entità "Assignment".

Quindi, quando si utilizza il Service Builder di Liferay per generare il codice sorgente Java, questo blocco di dichiarazione delle eccezioni personalizzate genera una classe di eccezione associata all'entità "Assignment" chiamata **"AssignmentValidationException"**. Questa classe di eccezione può quindi essere utilizzata nel codice Java per catturare e gestire specifici errori di convalida o eccezioni che possono verificarsi durante le operazioni relative alle assegnazioni.

In generale, il file "service.xml" viene utilizzato dal Gradle Wrapper di Liferay per generare automaticamente il codice sorgente Java per la persistenza dei dati, i servizi, le classi di query 
e altro ancora in base a questa definizione. Questo semplifica notevolmente lo sviluppo di applicazioni Liferay personalizzate che richiedono la gestione dei dati persistenti.