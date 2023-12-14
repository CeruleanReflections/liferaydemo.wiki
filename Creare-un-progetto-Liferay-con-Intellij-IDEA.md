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
4. Prima di lanciare il server, è opportuno assicurarsi che le impostazioni di configurazione iniziali siano attive. Per farlo sarà sufficiente aprire il file **bundles/portal-setup-wizard.properties** con un doppio click e cambiare `setup.wizard.enabled=false` in `setup.wizard.enabled=true. 
5. Possiamo ora lanciare il server selezionandolo dalla lista **"Run/Debug Configurations"** di Intellij IDEA.
6. Una volta lanciato il server, sarà possibile visualizzare la pagina iniziale di Liferay utilizzando un browser e andando all'indirizzo `localhost:8080`.

## Prima configurazione

Una volta aperta la pagina `localhost:8080` dovremo completare la configurazione iniziale di Liferay inserendo gli opportuni dati. Una volta fatto, basterà cliccare sul pulsante **Finish Configuration**.

**Importante**: Questi dati verranno salvati nel file **bundles/portal-setup-wizard.properties**.

## Impostare PostgreSQL per la gestione dei database


