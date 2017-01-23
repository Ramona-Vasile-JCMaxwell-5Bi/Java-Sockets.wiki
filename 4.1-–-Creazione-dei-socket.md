1) Client e server creano i loro rispettivi socket, e il server lo pone in ascolto su una porta.
Dato che il server può creare più connessioni con client diversi (ma anche con lo stesso), ha bisogno di una coda per gestire le varie richieste.

![primo punto](https://fortyzone.it/wp-content/uploads/2015/04/stream-socket-connessione.png)