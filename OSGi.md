# OSGi (Open Service Gateway initiative)
OSGi è un framework Java per lo sviluppo ed il deploy di librerie e programmi software modulari. Fornisce un framework Java generico, sicuro e controllato che supporta il deploy di applicazioni chiamate **bundle**. Il framework si occupa dell'installazione e l'aggiornamento dei bundle in maniera dinamica e scalabile tramite una gestione attenta e dettagliata delle dipendenze tra bundle e servizi.

### Bundle OSGi
Sono dei file JAR composti da classi Java, dei file MANIFEST.MF, che descrivono i componenti del bundle, ed eventuali risorse. I bundle sono **l'unità di sviluppo** degli OSGi. I bundle possono nascondere o condividere package attraverso il **manifest**. Il file manifest contiene le seguenti informazioni:
* **Manifest-Version**: Numero di versione del file manifest.
* **Bundle-ManifestVersion**: Indica se il bundle segue le regole di questa specifica. (1 di Default)
* **Bundle-Name**: È un nome comprensibile per il bundle.
* **Bundle-SymbolicName**: È un nome che identifica in maniera univoca il bundle ed è un campo obbligatorio. In genere, viene scelto utilizzando la convenzione per i nomi dei package in Java.
* **Bundle-Version**: Descrive la versione del bundle e permette a diverse versioni dello stesso bundle di essere attive in contemporanea sulla stessa istanza del framework. È generalmente nel formato x.x.x.x.
* **Bundle-Activator**: Notifica al bundle i cambiamenti del ciclo di vita.
* **Import-Package**: Dichiara le dipendenze esterne necessarie al bundle che verranno risolte dal Framework OSGi. È possibile dichiarare versioni specifiche dei package.
* **Export-Package**: Dichiara le dipendenze che il bundle rende visibile all'esterno. Se un package non è dichiarato in questo header, sarà visibile esclusivamente al bundle stesso.

### Struttura a strati del framework OSGi
Le funzionalità del framework sono divise in vari strati:
* **Sicurezza/Security**: Si basa sulla sicurezza di Java andando a coprire alcuni vuoti lasciati aperti dall'implementazione standard della sicurezza Java. Definisce un formato sicuro di packaging e le interazioni a runtime con lo strato di sicurezza di Java.
* **Moduli/Module**: Definisce un modello di modularizzazione per Java. Contiene un insieme di regole rigide sulla condivisione e l'omissione dei package tra bundle. Questo strato può essere utilizzato indipendentemente dallo strato Life Cycle, che fornisce al un API per la gestione dei bundle, o Service, che fornisce un modello di comunicazione per i bundle. 
* **Ciclo vitale/Life Cycle**: Fornisce un API che gestisce il ciclo vitale dei bundle. Definisce come i bundle vengono avviati, terminati, installati, aggiornati o disinstallati. Fornisce inoltre una **API degli eventi** che permette ad un bundle di gestione di controllare le operazioni del framework OSGi. **Necessita dello strato Module**. Viene approfondito [qui](https://github.com/CeruleanReflections/liferaydemo/wiki/OSGi#life-cycleciclo-di-vita-dei-bundle).
* **Servizio/Service**: Fornisce un modello di programmazione consistente, dinamico e conciso per gli sviluppatori di bundle, volto a semplificare lo sviluppo ed il deploy dei **service bundle** attraverso il disaccoppiamento della specifica dall'implementazione. Questo permette agli sviluppatori di vincolarsi ai servizi semplicemente tramite le specifiche di interfaccia, spostando a run-time la selezione dell'implementazione più adeguata a seconda della situazione. Il framework usa questo strato per fornire un meccanismo di estensione detto **hooks**. Gli **hooks** sono servizi che vengono usati dal framework per fornire ulteriori funzionalità. È imperativo avere delle interfacce consistenti in modo da assicurare che le componenti software possono essere scambiate e collegate senza intaccare la stabilità del sistema. Il framework permette ai bundle di selezionare a run-time un'implementazione disponibile attraverso il **service registry**. I bundle possono registrare nuovi servizi, ricevere notifiche sullo stato dei servizi, o cercare servizi esistenti per adattarsi alle capacità del dispositivo attuale. Questa caratteristica del framework fornisce un'elevata dinamicità nella gestione dei bundle, permettendo l'aggiornamento, l'installazione e la modifica degli stessi senza necessità di riavvio del sistema.

## Life Cycle/Ciclo di vita dei bundle
