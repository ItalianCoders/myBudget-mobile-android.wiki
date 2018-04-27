I movimenti pianificati rappresentano tutti quei movimenti che vengono creati automaticamente ad una frequenza specifica scelta dall'utente.
La loro configurazione è accessibile dal menu principale alla voce "Pianificati" della sezione "Movimenti".

<a href="images/scheduled_movements.png" target="_blank"><img align="left" src="images/scheduled_movements.png" height=300></a>
## Lista movimenti pianificati

In questa sezione vengono elencati tutte le configurazioni dei movimenti pianificati presenti.

Ogni scheda elenca tutte le proprietà configurate e il colore di sfondo indica se il movimento generato rappresenta un'entrata (verde) o una spesa (rosso).

La action presente nella toolbar con simbolo **+** consente di creare una nuova configurazione mentre selezionandone una esistente dalla lista potremo modificarla.

Per ricaricare le informazioni visualizzate è sufficiente eseguire uno swipe verso il basso sulla lista.

<hr>

<a href="images/scheduled_movement_settings.png" target="_blank"><img align="left" src="images/scheduled_movement_settings.png" height=300></a>
## Dettaglio movimento pianificato

Creando una nuova configurazione o modificandone una esistente verrà aperta la sezione di creazione/modifica consentendo all'utente di impostare i seguenti dati:

**Nome**: obbligatorio, nome del movimento pianificato

**Descrizione**: descrizione del movimento pianificato

**Data iniziale**: obbligatoria, rappresenta la data nella quale i movimenti pianificati inizieranno ad essere generati

**Data finale**: se presente indica la data in cui i movimenti pianificati non verranno più generati. Qualora non fosse presente i movimenti continueranno ad essere generati in base alla frequenza indicata.

**Frequenza**: intervallo di tempo che determina la generazione dei movimenti

**Tipo movimento**: indica il tipo di movimento generato (entrata, uscita o entrambi)

**Categoria**: Filtrata in base alla scelta del tipo movimento rappresenta la categoria che verrà associata al movimento generato

**Importo**: obbligatorio, importo (in valore positivo) da associare al movimento generato

Il salvataggio dei parametri sarà effettuato dall'azione ![notifications](images/save.png) mentre solo se si stà editando una configurazione esistente sarà visibile l'azione ![notifications](images/delete.png) per la cancellazione.
