# Problemi noti e troubleshooting

### Errori legati alla mancanza di librerie o classi tra i file .jsp
Liferay utilizza dei file .jsp per la visualizzazione dei moduli web. Ogni modulo web ha un suo file init.jsp che specifica le librerie importate.
È necessario importare all'interno del file init.jsp le classi e le interfacce di cui utilizziamo i metodi tramite il comando **<%@ page import="com.esempio" %>.

**Esempio:**
`<%@ page import="com.scuola.corso.api.Corso" %>`

Alcuni moduli web possono utilizzare diversi file .jsp. E' possibile importare il file init.jsp in modo da avere accesso a tutte le librerie e funzioni già importate nel file init.jsp inserendo il seguente codice in cima al nuovo file .jsp che abbiamo creato: `<%@ include file="init.jsp" %>`

### Errori legati alla visibilità delle variabili
I file .jsp possono includere classi ma ciò non consente loro di vederne le variabili private. Nel caso in cui si richieda l'accesso ad una variabile privata di una classe, il compilatore genera un errore e il file nostro modulo web smette di funzionare.

**Importante**: È necessario dichiarare dei metodi di accesso pubblici alle variabili in modo da permettere ai file .jsp dei moduli di poterle vedere.

### Errori legati alle Tasks Gradle di Liferay
1. Liferay include diverse Tasks utili per semplificare e automatizzare il lavoro di testing e scrittura del codice. È comunque importante tenere a mente che queste Tasks non sono infallibili e potrebbero creare errori e problemi. 

2. Liferay consente di vedere i cambiamenti apportati durante la compilazione se la struttura delle classi non viene toccata. È sempre, comunque, consigliato di effettuare una **Clean** e di eseguire nuovamente una **Build** per avere un processo più pulito.

3. Una volta effettuato il **Deploy** dei moduli con Liferay, questi vengono salvati all'interno della cartella **bundles/osgi/modules**. Liferay continuerà a caricare i moduli da questa cartella ignorando eventuali nuovi deploy per moduli con lo stesso nome di quelli presenti all'interno della cartella stessa. Ciò può comportare diversi errori non notabili dall'interno dell'ambiente di sviluppo. La cartella **modules** potrebbe contenere una vecchia versione di un modulo, incompleta o non aggiornata e ciò potrebbe portare a problemi di compatibilità durante l'esecuzione. Generalmente, utilizzare la Tasks Gradle **Clean** elimina le build e i moduli di cui è stato effettuato il deploy. Può però capitare che uno di questi moduli sfugga alla task e non venga cancellato, obbligandoci ad una cancellazione manuale del modulo rimasto nella cartella modules.

**Esempio**: **NoSuchMethodError** è un errore comune che si può incontrare nel caso in cui sia rimasta una vecchia versione di un modulo nella cartella modules.



