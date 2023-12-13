# Guida alla Configurazione e all'Avvio di Liferay Community Edition in Locale

Liferay è una piattaforma open-source per la creazione di portali web e applicazioni web. Questa guida ti guiderà attraverso i passaggi per configurare e avviare la versione community di Liferay sul tuo sistema locale.

## Prerequisiti

- **Java Development Kit (JDK):** Assicurati di avere installato una versione compatibile di JDK sul tuo sistema. Liferay 7.4 richiede JDK 8 o JDK 11, altre versioni potrebbero essere incompatibili.

- **Database:** È necessario disporre di un database per Liferay. In questa guida, useremo PostgreSQL. Assicurati di aver creato un database vuoto chiamato "lportal" nel tuo database PostgreSQL.

## Passaggi

1. **Download di Liferay Community Edition**

   Visita il sito ufficiale di Liferay [https://www.liferay.com/it/downloads-community](https://www.liferay.com/it/downloads-community) e scarica la versione Community Edition (CE) di Liferay nel formato "bundle con Tomcat".

2. **Estrazione del File Scaricato**

   Una volta completato il download, estrai il contenuto del file scaricato in una directory di tua scelta sul tuo sistema.

3. **Avvio di Tomcat**

   Nella directory in cui hai estratto Liferay, troverai una cartella chiamata "tomcat-<version>". Accedi a questa cartella e avvia Tomcat eseguendo `startup.bat` (su Windows) o `startup.sh` (su Linux/Mac).

   ```shell
   $ cd liferay-ce-7.3.x-ga<n>/tomcat-<version>/bin
   $ startup.bat 
   ```

4. **Configurazione Iniziale**

   Dopo aver avviato Tomcat, apri il tuo browser web e visita `http://localhost:8080`. Sarai reindirizzato alla pagina di configurazione iniziale di Liferay.

   - Seleziona la lingua preferita e fai clic su "Continua".
   - Accetta i termini di utilizzo e fai clic su "Continua".
   - Configura la connessione al database:
     - Tipo di database: PostgreSQL
     - Host: localhost
     - Porta: 5432 (o la porta del tuo database PostgreSQL)
     - Nome database: lportal
     - Nome utente: il tuo nome utente del database
     - Password: la tua password del database
     - Fai clic su "Connetti".

5. **Verifica**

   Dopo aver completato la configurazione, verrai reindirizzato alla dashboard di Liferay. Assicurati che Liferay sia stato configurato correttamente e che tutte le tabelle siano state create nel tuo database. Dovrebbe essere necessario un restart, quindi procedi allo shutdown di tomcat con l'esecuzione di shutdown.bat.

Ora sei pronto per iniziare a utilizzare Liferay Community Edition sul tuo sistema locale.

**Nota:** Per accedere alla console di amministrazione di Liferay, utilizza le seguenti credenziali di amministratore predefinite:
- Nome utente: `test@liferay.com`
- Password: `test`

**Importante:** Assicurati di cambiare la password dell'amministratore predefinito non appena ti connetti per la prima volta.
