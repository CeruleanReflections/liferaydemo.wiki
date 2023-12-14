# Come creare un progetto Liferay Gradle con Intellij IDEA

**Importante:** Assicurati di aver installato il Plugin Liferay per Intellij IDEA come spiegato [qui](https://github.com/CeruleanReflections/liferaydemo/wiki/Installazione-IDE#installazione-del-plugin-liferay-per-intellij-idea).

## Creazione del progetto

1. Dal menù File, seleziona New -> Project.
2. Se il plugin è stato installato correttamente, nel menù a sinistra comparirà una nuova categoria chiamata "Liferay". Potremo creare due tipi di workspace: un Liferay Gradle Workspace o un Liferay Maven Workspace. Seleziona **Liferay Gradle Workspace**.
3. Nella schermata che si apre, completa i campi richiesti e seleziona il percorso in cui verrà salvato il progetto. Come **Product Version** seleziona **"Portal-7.4-gaXXX"** dal menù a tendina. Le versioni DXP di Liferay necessitano di una licenza. 
4. Una volta completata la scelta, clicca su "Create".

Questo processo genererà i file di base di un progetto Liferay.

**Attenzione:** Se hai bisogno di una versione specifica di Liferay Portal puoi selezionare quella di cui hai bisogno dal menù a tendina spuntando **"Show All Product Versions"**. Se decidi di non cambiare versione, nota che spuntare questa opzione seleziona in automatico la prima voce del menù a tendina, che potrebbe essere una versione DXP. Di conseguenza, assicurati di selezionare nuovamente la versione di Liferay Portal che avevi scelto.

## Installazione del Bundle per il Server Liferay tramite Gradle.

Terminato il processo di setup iniziale del progetto, avremo bisogno di un server Liferay. Potremo ottenerne uno lanciando uno script Gradle come indicato di seguito.

1. Apri la finestra Gradle di Intellij. Nelle "Tasks" saranno disponibili diversi script divisi in varie categorie. Apri la cartella **"bundle"** presente nelle Tasks ed esegui il task chiamato **"initBundle"** con un doppio click.
2. Al termine dell'installazione, lo script avrà generato una cartella **"bundles"** contenente tutto il necessario per un'istanza funzionante di Liferay.

## Lanciare il server Liferay

Una volta terminata l'installazione del bundle, possiamo lanciare il nostro server Liferay.

1. Dal menù Run di Intellij, clicca sulla voce Edit Configurations.
2. Clicca sull'icona col simbolo + e seleziona **"Liferay Server"** dalla finestra che si apre.
3. Se non è già spuntato, spunta l'opzione **"Developer Mode(portal-developer.properties)"** quindi clicca su OK.
4. Prima di lanciare il server, è opportuno assicurarsi che le impostazioni di configurazione iniziali siano attive. Per farlo sarà sufficiente aprire il file **bundles/portal-setup-wizard.properties** con un doppio click e cambiare `setup.wizard.enabled=false` in `setup.wizard.enabled=true`. 
5. Possiamo ora lanciare il server selezionandolo dalla lista **"Run/Debug Configurations"** di Intellij IDEA.
6. Una volta lanciato il server, sarà possibile visualizzare la pagina iniziale di Liferay utilizzando un browser e andando all'indirizzo `localhost:8080`.

## Impostare PostgreSQL per la gestione dei database
È possibile impostare PostgreSQL per gestire i database Liferay in modo molto semplice. 

1. Innanzitutto, assicuriamoci di aver installato PostgreSQL e creato il nostro database come indicato [qui](https://github.com/CeruleanReflections/liferaydemo/wiki/Configurazione-PostgreSQL-e-DBeaver).
2. Ci basterà ora segnalare a Liferay di utilizzare PostgreSQL per la gestione dei database. Per farlo, sarà sufficiente inserire all'interno del file **bundles/portal-ext.properties** il seguente codice: 

```properties
# PostgreSQL
#
jdbc.default.driverClassName=org.postgresql.Driver
jdbc.default.url=jdbc:postgresql://localhost/nomeDatabase?useUnicode=true&characterEncoding=UTF-8&useFastDateParsing=false
jdbc.default.username=nomeUtente
jdbc.default.password=password
```
**Importante:** **nomeUtente**, **password** e **nomeDatabase** sono quelli che avete impostato durante la vostra configurazione di PostgreSQL.

Siamo ora pronti a lanciare il server e procedere alla prima configurazione del portale Liferay.

**Nota**: Una volta lanciato il server, il terminale ci segnalerà il corretto funzionamento di PostgreSQL con la seguente linea:

`YYYY-MM-DD HH:mm:ss.xxx INFO  [main][DialectDetector:144] Using dialect org.hibernate.dialect.PostgreSQL10Dialect for PostgreSQL 16.1`

## Prima configurazione

Una volta aperta la pagina `localhost:8080` dovremo completare la configurazione iniziale di Liferay inserendo gli opportuni dati. Una volta fatto, basterà cliccare sul pulsante **Finish Configuration**. Accettiamo i termini di utilizzo cliccando sul pulsante **I Agree**.

Dovremo ora impostare una password. La password non ha dei requisiti specifici per cui è consigliato usarne una semplice in fase di test. Nell'ultima schermata, dovremo impostare una domanda per il recupero della password precedentemente impostata.

Una volta terminata la configurazione, ci troveremo sulla pagina iniziale del nostro server Liferay. Se avremo completato la procedura di configurazione, saremo già connessi come amministratore. 

**Importante**: Alcuni di questi dati verranno salvati nel file **bundles/portal-setup-wizard.properties**.