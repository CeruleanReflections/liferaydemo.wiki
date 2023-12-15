# Gogo Shell
Liferay utilizza un'architettura modulare per la quale le applicazioni vengono deployate come bundle OSGi all'interno di un container OSGi che ne gestisce il ciclo vitale. 

**Gogo Shell** ci fornisce la possibilità di interagire con questi bundle attraverso dei comandi che ci permettono di ispezionarne lo stato, installare e disinstallare nuovi bundle e molto altro ancora. È possibile accedere alla Gogo Shell direttamente dal pannello di controllo del portale web di Liferay lanciato su localhost. 

**Importante**: Al momento del deploy, Liferay assegna un ID al bundle che è appena stato deployato.

Qui di seguito, vengono elencati alcuni importanti comandi per la Shell.

- `lb`: mostra la lista dei bundle correntemente in deploy. Questa lista include sia i bundle base di Liferay sia quelli custom che abbiamo sviluppato. È possibile filtrare la lista dei risultati aggiungendo il nome del bundle che stiamo cercando.
- `scr:info nomeComponente`: fornisce informazioni utili sul componente che stiamo analizzando come la sua descrizione, i suoi servizi, le sue reference, etc. Fornisce anche informazioni diagnostiche sul componente relative ad eventuali problemi nella sua attivazione, mancanza di determinate dipendenze, etc.
- `start BundleID` e `stop BundleID`: utili per avviare e fermare il bundle con l'ID specificato.
- `diag BundleID`: fornisce informazioni diagnostiche sul perchè il bundle richiesto non stia funzionando.

