# Moduli OSGi (Open Service Gateway initiative)
Liferay è stato ideato per sfruttare al massimo i moduli OSGi e la loro dinamicità. 

Questi moduli OSGi, anche detti bundle, sono dei programmi indipendenti con un loro ciclo di vita. Vengono eseguiti all'interno di un ambiente di runtime OSGi chiamato **Container**.

Liferay utilizza generalmente tre tipi di moduli:
1. **Modulo API**:  definisce i contratti e le interfacce.
2. **Modulo Service**: implementa concretamente le funzioni dell'interfaccia.
3. **Modulo Client**: che utilizza l'API.

**Importante**: Puoi trovare un approfondimento sugli OSGi [qui](https://github.com/CeruleanReflections/liferaydemo/wiki/OSGi).

## Ciclo di vita di un bundle
OSGi è una piattaforma dinamica per la quale ogni bundle può essere installato, avviato, aggiornato, fermato e disinstallato in ogni momento durante la sua esecuzione.

Di conseguenza, un bundle può trovarsi in uno dei seguenti stati una volta lanciato:
1. **INSTALLED**: Il bundle è stato correttamente installato ma alcune delle sue dipendenze non sono ancora state soddisfatte. Il bundle necessita di dipendenze che non sono ancora state esportate da altri bundle. 
2. **RESOLVED**: Tutte le dipendenze sono state soddisfatte ed il bundle è pronto per essere avviato. Questa fase viene saltata se al momento dell'installazione, tutte le dipendenze del bundle sono già soddisfatte.
3. **STARTING**: È uno stato di passaggio. Il bundle entra in questo stato dopo che le sue dipendenze sono state risolte.
4. **ACTIVE**: Il bundle è in esecuzione e le sue funzionalità sono disponibili.
5. **STOPPING**: È uno stato di passaggio in cui il bundle si trova dopo essere stato stoppato.
6. **UNINSTALLED**: Il bundle è stato rimosso dal container OSGi.

**Importante**: È possibile vedere lo stato di un qualsiasi modulo dalla Gogo Shell di Liferay.


## Contenuto di un bundle
Ogni bundle è composto da un file JAR, che contiene le classi Java e il codice dei nostri moduli, e un **MANIFEST.MF** che contiene delle informazioni OSGi specifiche. Le informazioni inserite all'interno del MANIFEST.MF vengono estrapolate da un file di descrizione del bundle chiamato **bnd.bnd**. 

Ogni bundle ha un identificatore univoco formato dal **Bundle-SymbolicName** e dal **Bundle-Name**. 

Le informazioni contenute all'interno del file **bnd.bnd** sono le seguenti:
- **Bundle-SymbolicName**: viene generalmente scelto utilizzando la convenzione per i nomi dei package di Java, al fine di garantire l'univocità del bundle ed evitare conflitti.
- **Bundle-Name**: il nome del bundle.
- **Bundle-Version**: generalmente nel formato x.x.x.x, indica la versione attuale del bundle.
- **Export-Package**: specifica che il package è visibile e può essere utilizzato da altri bundle.

# Creazione di un modulo con IntelliJ IDEA
## Creazione di un modulo API
È possibile creare un modulo API nel nostro progetto Liferay direttamente dall'interfaccia di IntelliJ. Sarà sufficiente andare su File -> New... -> Module... -> Liferay -> Liferay Modules e selezionare Next. Nella finestra che si aprirà, dovremo scegliere **api** e completare i campi richiesti.

Nell'interfaccia API il nostro obiettivo è quello di definire le funzionalità che potremo svolgere all'interno del nostro portlet.
**Attenzione**: L'interfaccia, in quanto tale, rappresenta solamente lo scheletro di funzionamento del portlet. Le funzioni verranno implementate dal Service.

## Creazione di un modulo Service
È possibile creare un modulo Service nel nostro progetto Liferay dall'interfaccia di IntelliJ. Basterà andare su File -> New... -> Module... -> Liferay -> Liferay Modules e cliccare Next. Nella nuova schermata, dovremo scegliere Service specificando nel campo **Service Name** l'API che il nostro Service andrà ad implementare. Una volta selezionate tutte le altre impostazioni, sarà necessario aggiungere una dipendenza al file **build.gradle** del modulo Service appena creato, aggiungendo la seguente stringa:
`compileOnly project(":modules:nome-api")`, sostituendo opportunamente.

**Attenzione**: È importante accertarsi che il **service** specificato nelle property del nostro modulo punti correttamente all'API che vogliamo implementare. 


## Creazione di un modulo Client