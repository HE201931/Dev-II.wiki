# Cahier des charges : Gestionnaire de sites

## Contexte
### Information client 

Le client (Monsieur Patrick Sébastien) est un chef d'entreprise de distribution souhaitant déléguer l'implémentation d'une application bureau permettant de gérer ses stocks à partir des ordinateurs de son entreprise à l'aide des technologies suivantes : 

* Flask pour gérer les données des stocks 
* Tkinter pour l'interface à l'aide de python

### Besoin du client

Le client souhaite faciliter la centralisation de ses stocks afin de passer sur du numérique et gagner du temps pour effectuer d'autres tâches plus importantes.

### Prestataires du projet

* Le client (Monsieur Patrick Sébastien)
* Moi-même (Mehdi Godefroid)
* L'équipe de développement de l'entreprise du client

## Fonctionnalité et objectifs

### But du projet

Le client cherche par dessus tout un gain de temps par rapport à la gestion de ses stocks. L'interface doit être simple, intuitive et bien documentée pour permettre aux employés de l'entreprise une prise en main rapide et efficace.

### Fonctionnalités

* Une interface principale reprenant les stocks [!!!]
* Afficher en premier les produits dont le stock arrive à terme [!!]
* Pouvoir filtrer les produits sur leurs types (alimentaire, bricolage...)[!!]
* Toutes les opérations CRUD pour pouvoir manipuler les données (ajouter, supprimer, modifier et lire) [!!!]
* Un filtre spécial pour le stock alimentaire afin d'afficher les aliments dont la date de péremption est proche [!!]
* Notifications lors de l'ajout d'un nouveau produit [!]

Légende : [!] = priorité faible, [!!] = priorité élevé, [!!!] = priorité très élevée

### Exigences techniques

* Le projet doit être réalisé à l'aide du langage Python
* Le projet est une application de bureau
* Le projet comporte des filtres sur les données
* Le projet comporte une base de données 
* Le projet doit être suffisamment intuitif pour la prise en main des employés
* Le projet doit comporter une bonne documentation pour l'équipe de développement
* Le projet comporte un manuel d'utilisation pour les employés

### MVP 

Le MVP du projet est un programme sous forme d'interface graphique permettant d'afficher à les produits situés dans la base de données.

## Gestion de projet et maintenance

### Gestion du projet

Le projet sera géré à l'aide de la méthode Scrum d'Agile. Tout d'abord les backlog du projet doivent être rédigés. Ils doivent être suffisamment clairs et servent de base à l'objectif du projet. Ensuite, ceux-ci seront regroupés par priorité/importance. Enfin, ils seront subdivisés en différentes tâches techniques réparties sur des sprints de 2 semaines pour aboutir à la finalisation de ceux-ci. Une réunion est prévue tous les lundis avec l'équipe de développement du client et une implémentation concrète d'une fonctionnalité est attendue toutes les 2 semaines.

### Maintenance et mise à jour

Le client souhaite que je reste de disponible en cas de soucis et en soutien à l'équipe de développement en cas d'implémentation d'une nouvelle fonctionnalité.