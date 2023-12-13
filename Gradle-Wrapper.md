# Gradle Wrapper

**Il "Gradle Wrapper"** è uno strumento che viene utilizzato per automatizzare il processo di gestione delle versioni di Gradle, un sistema di build molto utilizzato nel mondo dello sviluppo software. Il Gradle Wrapper è incluso in molti progetti, inclusi quelli generati con Liferay, per garantire una versione specifica di Gradle per l'uso all'interno del progetto stesso.

Di seguito sono elencati i componenti e le funzionalità del Gradle Wrapper:

1. **Script di Avvio Gradle**: Il cuore del Gradle Wrapper è uno script di avvio chiamato `gradlew` su sistemi Unix/Linux o `gradlew.bat` su Windows. Questi script vengono eseguiti per avviare il processo di build di Gradle all'interno del tuo progetto.

2. **Wrapper Properties**: Il Gradle Wrapper include un file chiamato `gradle-wrapper.properties`, che definisce la versione di Gradle da utilizzare per il progetto. Questo file contiene informazioni sulle distribuzioni di Gradle, come l'URL da cui scaricare la versione specifica e l'hash del file per la verifica dell'integrità.

3. **Distribuzione di Gradle**: Il Gradle Wrapper scarica automaticamente la distribuzione di Gradle specificata nel file `gradle-wrapper.properties` se non è già presente nel tuo sistema. Questo significa che non è necessario avere Gradle installato globalmente sul tuo computer per eseguire il build del progetto; il Wrapper gestisce tutto in modo autonomo.

4. **Directory Gradle Wrapper**: All'interno del tuo progetto, troverai una directory chiamata `.gradle/wrapper` che contiene tutti i file necessari per il funzionamento del Gradle Wrapper, inclusi il wrapper script, il file properties e la distribuzione di Gradle.

Il Gradle Wrapper è utile perché assicura che tutti i membri del tuo team utilizzino la stessa versione di Gradle senza doverlo installare manualmente in ogni ambiente di sviluppo. Inoltre, contribuisce a garantire la coerenza del processo di build tra diversi ambienti di sviluppo e semplifica notevolmente la configurazione del progetto. Quando si avvia il build o altre attività Gradle all'interno del tuo progetto, il Gradle Wrapper si occupa automaticamente di scaricare e utilizzare la versione specificata di Gradle per eseguire l'operazione desiderata.
