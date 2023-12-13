# Configurazione del Database per Liferay

Per far funzionare correttamente Liferay, è necessario un database da collegare al backend. In questa guida, spiegheremo come installare PostgreSQL e creare un database chiamato "lportal". Utilizzeremo anche DBeaver per la gestione del database.

Nota: Assicurati di avere i privilegi di amministratore sul tuo sistema.

## Passaggio 1: Installazione di PostgreSQL

**Windows**:
1. Vai al [sito ufficiale di PostgreSQL](https://www.postgresql.org/download/) e scarica l'installer per Windows.
2. Esegui l'installer e segui le istruzioni per completare l'installazione. Durante l'installazione, ti verrà chiesto di specificare una password per l'utente "postgres" (l'utente predefinito di PostgreSQL). Ricorda questa password, la utilizzerai successivamente.

## Passaggio 2: Creazione del Database "lportal"

1. Avvia il prompt di PostgreSQL con l'utente "postgres":
    ```
    psql -U postgres
    ```
2. Crea il database "lportal" eseguendo il seguente comando all'interno del prompt di PostgreSQL:
    ```
    CREATE DATABASE lportal;
    ```
3. Per visualizzare l'elenco dei database creati, esegui:
    ```
    \l
    ```
4. Esci dal prompt di PostgreSQL:
    ```
    \q
    ```

## Passaggio 3: Installazione di DBeaver

1. Vai al [sito ufficiale di DBeaver](https://dbeaver.io/download/) e scarica la versione appropriata per il tuo sistema operativo.
2. Esegui l'installer di DBeaver e segui le istruzioni per completare l'installazione.

## Passaggio 4: Connessione a PostgreSQL con DBeaver

1. Apri DBeaver.
2. Clicca su "Database" nella barra laterale sinistra e poi su "Nuova connessione database".
3. Seleziona "PostgreSQL" come tipo di database.
4. Configura la connessione inserendo le seguenti informazioni:
    - Host: localhost (se PostgreSQL è installato localmente)
    - Port: 5432 (porta predefinita di PostgreSQL)
    - Nome database: lportal (il nome del database che hai creato)
    - Nome utente: postgres (o l'utente che hai configurato durante l'installazione)
    - Password: la password dell'utente postgres
5. Clicca su "Testa la connessione" per verificare che la connessione funzioni correttamente, quindi fai clic su "Termina" per completare la configurazione.

Ora hai installato PostgreSQL con il database "lportal" e hai configurato DBeaver per connetterti a esso. Puoi utilizzare DBeaver per gestire il database e archiviare dati e configurazioni. Assicurati di configurare Liferay in modo che utilizzi correttamente il database PostgreSQL durante il processo di installazione o configurazione.