# Come funziona?

In questa sezione spiegherò i due aspetti principali del codice JS: la gestione degli utenti e il funzionamento del gioco in sé.

### Gestione degli utenti
Per gestire i dati degli utenti ho usato una tecnica simile ai vettori di structure in C#. Ho creato un vettore vuoto che poi ho popolato con degli oggetti di JS che rappresentano i dati degli utenti quali:
* username
* password
* tempo di gioco (timePlayed)
* partite giocate (gamesPlayed)
* punteggio totale (totalScore)
* punteggio medio (avgScore)

_PS: in verità non è una buona idea gestire le credenziali utente in questa maniera, ma va bene lo stesso dato che sono accessibili solo in locale sulla macchina_
Per assegnare un oggetto ad un vettore in JS si fa così:

` 
people[uc] = {username: usernameTemp, password: passwordTemp, timePlayed: 0, gamesPlayed: 0, totalScore: 0, avgScore: 0};
`

in alternativa si può anche usare il metodo .push per aggiunge qualcosa al fondo del vettore.
Per poi accedere ad una qualsiasi proprietà di un oggetto nel vettore basta digitare vettore[index].proprietàOggetto, per esempio:

`
greetings.innerHTML = "hello " + people[lpc].username;
`