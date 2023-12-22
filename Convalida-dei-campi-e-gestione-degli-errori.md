## Gestione degli errori
È importante implementare un adeguato sistema per la gestione degli errori nella nostra applicazione. Liferay fornisce una classe **SessionErrors** per gestire gli errori che potrebbero verificarsi durante l'utilizzo dell'applicazione.

La logica relativa alla gestione degli errori deve essere gestita dai **controller**. In Liferay i controller vengono generalmente implementati come **MVC Action Command**. Di conseguenza, deleghiamo a loro il compito di verificare e rispondere alla presenza di eventuali errori.

È possibile aggiungere degli errori agli errori di sessione attraverso diversi metodi add, come ad esempio `add(PortletRequest portletRequest, String key)` che lega un errore ad uno specifico nome o `add(PortletRequest portletRequest, Class<?> clazz)` che lega un errore ad una specifica classe di eccezioni.

La visualizzazione a schermo degli errori è invece delegata al comando `<liferay-ui:error` che mostra l'errore a schermo se questi è presente all'interno dei nostri errori di sessione.

#### Gestione errori tramite Key
`<liferay-ui:error key="errorKey" message="error-language-key" />`

Il valore di **key** altri non è che un valore da noi assegnato che identifica un problema. Se il nostro programma ha bisogno che una determinata condizione sia verificata, possiamo aggiungere agli errori di sessione una parola chiave che rappresenta il caso in cui quella verifica fallisca come `SessionErrors.add(actionRequest, "stringaNonValida");` o `SessionErrors.add(actionRequest, "soloCifre");`.

Per quanto riguarda il campo **message**, questo è il messaggio che comparirà a schermo, presente all'interno del file **Language.properties** (per approfondire sulla localizzazione, clicca [qui](https://github.com/CeruleanReflections/liferaydemo/wiki/Localizzazione)).

L'errore verrà mostrato a schermo nella posizione in cui abbiamo inserito il codice `<liferay-ui:error.../>`, come ,ad esempio, sopra o sotto una tabella o un'immagine.

**Importante**: Liferay utilizza delle notifiche di base per indicare il successo o il fallimento delle operazioni che, se non disattivate, compariranno insieme ai messaggi di errori generati da noi. È possibile disattivare i messaggi di errore di default di Liferay tramite il metodo `hideDefaultErrorMessage(actionRequest);`. È inoltre possibile disabilitare i messaggi di successo di default aggiungendo la seguente **property** al nostro portlet `javax.portlet.init-param.add-process-action-success-action=false`.