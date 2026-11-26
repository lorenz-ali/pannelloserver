# Risposte – Il pannello dei server

## Sfida blackout

**1. Se il file dati-blackout.js avesse sette server, cosa si vedrebbe nella griglia? E se ne avesse cinque?**  
La griglia è scritta manualmente con gli indici da `servers[0]` a `servers[5]`: con sette server verrebbero mostrati soltanto i primi sei. Con cinque server, il riferimento a `servers[5]` sarebbe `undefined` e `SchedaServer` potrebbe generare un errore, perché si aspetta un oggetto server.

**2. Quale idea della settimana 7 spiega perché non è stato necessario toccare i componenti?**  
Il flusso unidirezionale dei dati tramite props: i dati vengono importati da `App` e passati ai componenti figli. Modificando la fonte dei dati, i componenti ricevono i nuovi valori e renderizzano di conseguenza, senza dover essere modificati.

## Tre domande sul flusso dei dati

**1. Il pulsante «Riavvia».**  
Non si dovrebbe modificare direttamente `server.online` dentro `SchedaServer`, perché il componente riceve il server tramite props e non deve mutare i dati ricevuti. I dati sono importati e utilizzati in `App`, che è il componente da cui vengono distribuiti ai figli. Per gestire un cambiamento interattivo servirebbe uno stato React, ad esempio `useState`, e una funzione di aggiornamento da passare al componente.

**2. Lo stato calcolato due volte.**  
La griglia e il riepilogo usano la stessa funzione `statoServer` e gli stessi dati, con identiche soglie e condizioni. Pertanto il numero di server critici calcolato con `contaPerStato` deve corrispondere al numero di schede con stato critico. Se i risultati differissero, ci sarebbe un errore nel codice o nei dati.

**3. Chi riceve cosa.**  
`BadgeStato` riceve soltanto la stringa `stato`, perché deve mostrare e colorare un'etichetta, non ha bisogno dell'intero server. Passando solo ciò che gli serve, il componente è più semplice, indipendente e riutilizzabile.
