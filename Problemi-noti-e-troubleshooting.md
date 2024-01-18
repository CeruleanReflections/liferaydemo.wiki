# Problemi noti e troubleshooting

### Errori legati alla mancanza di librerie o classi tra i file .jsp
Liferay utilizza dei file .jsp per la visualizzazione dei moduli web. Ogni modulo web ha un suo file init.jsp che specifica le librerie importate.
È necessario importare all'interno del file init.jsp le classi e le interfacce di cui utilizziamo i metodi tramite il comando **<%@ page import="com.esempio" %>.

**Esempio:**
`<%@ page import="com.scuola.corso.api.Corso" %>`

Alcuni moduli possono utilizzare diversi file .jsp. E' possibile importare il file init.jsp in modo da avere accesso a tutte le librerie e funzioni già importate nel file init.jsp inserendo il seguente codice in cima al nuovo file .jsp che abbiamo creato: `<%@ include file="init.jsp" %>`

### Errori legati alla visibilità delle variabili nei file .jsp
Nel caso in cui si richieda l'accesso ad una variabile privata di una classe tramite file .jsp, è necessario dichiarare dei metodi di accesso pubblici alle variabili (getter).

### Errori legati alla visualizzazione degli elementi nei file .jsp
Per poter visualizzare le date (Date) all'interno delle tabelle è necessario includere `<%@ taglib prefix="fmt" uri="http://java.sun.com/jsp/jstl/fmt" %>` all'interno del file init.jsp.

### Errori legati al ciclo di vita dei moduli gestiti da Gradle.

1. Liferay consente di vedere a runtime i cambiamenti apportati durante la compilazione nel caso in cui la struttura delle classi non viene toccata. È sempre, comunque, consigliato effettuare una **Clean** e di eseguire nuovamente una **Build** per avere un processo più pulito.

2. Una volta effettuato il **Deploy** dei moduli con Liferay, questi vengono salvati all'interno della cartella **bundles/osgi/modules**. 
In alcuni casi, che ad oggi non sono molto chiari, Liferay continuerà a caricare i moduli da questa cartella ignorando eventuali nuovi deploy per moduli con lo stesso numero versione di quelli presenti all'interno della cartella stessa. Ciò può comportare diversi errori non notabili dall'interno dell'ambiente di sviluppo. La cartella **modules** potrebbe contenere una vecchia versione di un modulo, incompleta o non aggiornata e ciò potrebbe portare a problemi di compatibilità durante l'esecuzione. Generalmente, utilizzare il task Gradle **Clean** elimina le build e i moduli di cui è stato effettuato il deploy. Può però capitare che uno di questi moduli sfugga al task e non venga cancellato, obbligandoci ad una cancellazione manuale del modulo rimasto nella cartella modules.

**Esempio**: **NoSuchMethodError** è un errore che si può incontrare nel caso in cui sia rimasta una vecchia versione di un modulo nella cartella modules, la quale non contiene un metodo aggiunto in una versione del modulo successiva a quella effettivamente contenuta nella cartella e deployata.



