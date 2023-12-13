# Come Configurare la JDK per Liferay

## Passo 1: Scarica JDK 8 o JDK 11
È consigliato scaricare JDK 8 per l'installazione di Liferay. Puoi trovare la versione più recente della JDK 8 [qui](https://www.oracle.com/it/java/technologies/javase/javase8u211-later-archive-downloads.html) o la versione più recente della JDK 11 [qui](https://www.oracle.com/it/java/technologies/javase/jdk11-archive-downloads.html).

## Passo 2: Installa JDK
Dopo aver scaricato JDK 8 o 11, esegui il programma di installazione e segui le istruzioni per completare l'installazione.

## Passo 3: Configurazione

### 3.1 Crea la variabile d'ambiente `JAVA_HOME`
- Crea una variabile d'ambiente chiamata `JAVA_HOME`.
- Fai in modo che `JAVA_HOME` punti alla directory di installazione di JDK 8 o 11. Ad esempio, `C:\Program Files\Java\jdk-1.8`.

#### Istruzioni per Windows:
1. Fai clic con il tasto destro su "Questo PC" o "Computer" sul desktop o nel menu Start e seleziona "Proprietà" (o "Gestione computer" seguito da "Proprietà di sistema" in alcune versioni di Windows).
2. Nella finestra delle proprietà del sistema, vai alla scheda "Avanzate" o "Impostazioni di sistema avanzate" e fai clic su "Variabili d'ambiente".
3. Nella sezione "Variabili di sistema", cerca la variabile `JAVA_HOME` nella lista. Se non esiste, puoi crearla facendo clic su "Nuova".
4. Assegna il percorso corretto di JDK a `JAVA_HOME`.

## Passo 4: Verifica

- Apri il prompt dei comandi (cmd) e esegui il comando "java -version". Dovresti visualizzare qualcosa di simile a quanto segue:

```
java version "1.8.0_xxx"
Java(TM) SE Runtime Environment (build 1.8.0_xxx-bxx)
Java HotSpot(TM) 64-Bit Server VM (build 25.xxx-bxx, mixed mode)
```

- Apri il prompt dei comandi (cmd) e esegui il comando "javac -version". Dovresti visualizzare qualcosa di simile a quanto segue:

```
javac 1.8.0_292
```

Ora hai configurato correttamente la JDK per l'ambiente di sviluppo di Liferay.

**Nota:** Assicurati di utilizzare la versione di JDK consigliata per la tua installazione di Liferay. Le versioni di JDK successive potrebbero non essere compatibili.