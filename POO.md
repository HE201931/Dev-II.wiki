# Diagramme de base

+-------------------------+
|       ServerSocket      |
+-------------------------+
| - socket: socket        |
|-------------------------|
| + start_server(): void        |
| + handle_client(socket): void |
| + close_server(): void  	|
+-------------------------+

+-------------------------+
|       ClientSocket      |
+-------------------------+
| - socket: socket        |	
|-------------------------|
| + connect_to_server(): void 	|
| + send_data(data): void       |
| + receive_data(): void   	|
| + handle_data(data): void   	|
| + close_connection(): void	|
+-------------------------+

![UML](https://github.com/HE201931/Dev-II/assets/71380301/2a0af347-6805-4d1a-ae6f-8c2e0118ad0b)

## Méthode client

### Méthode connect_to_server() :

* Pre   : Aucune.
* Post  : La connexion avec le serveur est établie avec succès.
* Raise : Peut lever une exception en cas d'échec de la connexion.

### Méthode send_data(data) : 

* Pre   : La connexion avec le serveur est établie.
* Post  : Les données ont été envoyées avec succès au serveur.
* Raise : Peut lever une exception en cas d'échec de l'envoi de données ou de connexion perdue.

### Méthode receive_data() :

* Pre   : La connexion avec le serveur est établie.
* Post  : Les données ont été reçues avec succès du serveur.
* Raise : Peut lever une exception en cas d'échec de la réception de données ou de connexion perdue.

### Méthode handle_data(data) :

* Pre   : Les données à traiter sont valides (non nulles, de format attendu, etc.).
* Post  : Les données ont été traitées avec succès.
* Raise : Peut lever une exception en cas de données invalides ou d'échec du traitement.

### Méthode close_connection() :

* Pre   : La connexion avec le serveur est établie.
* Post  : La connexion avec le serveur est fermée avec succès.
* Raise : Peut lever une exception en cas d'échec de fermeture de la connexion.

## Méthode serveur

### Méthode start_server() :

* Pre   : Aucune.
* Post  : Le serveur a été démarré avec succès et est à l'écoute des connexions entrantes.
* Raise : Peut lever une exception en cas d'échec du démarrage du serveur.

### Méthode handle_client(socket) :

* Pre   : La connexion avec le client (socket) est établie.
* Post  : Le serveur a traité les données du client avec succès.
* Raise : Peut lever une exception en cas d'échec du traitement des données ou de la connexion avec le client.

### Méthode close_server() :
        
* Pre   : Le serveur est en cours d'exécution.
* Post  : Le serveur a été fermé avec succès.
* Raise : Peut lever une exception en cas d'échec de la fermeture du serveur.