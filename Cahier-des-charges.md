# Cahier des charges : Gestionnaire de sites

## Contexte
### Information client 

Le client (Madame Géraldine Durant) travaille en tant que développeur web freelance pour des PMEs avec les technologies suivantes : 

* NodeJS & Django pour du développement backend
* Angular, VueJS et réact pour du développement frontend

### Besoin du client

Le client souhaite faciliter sa tâche d'administration des sites qu'elle fournit à ses propres clients afin de gagner du temps pour pouvoir prendre en charge d'autres clients et développer leurs sites.

### Prestataires du projet

* Le client (Madame Géraldine Durant)
* Moi-même (Mehdi Godefroid)
* Les différents hébergeurs des sites (si une API ou autre est utilisable)

## Fonctionnalité et objectifs

### But du projet

Le client cherche par dessus tout un gain de temps par rapport à la gestion de ses propres sites. Les différentes interfaces ainsi que la gestion par ligne de commandes doivent être le plus simplifiées et intuitives posssibles tout en permettant des tests efficaces sur les différents sites.

### Fonctionnalités

* Une interface principale reprenant l'état général de chacun des sites [!!!]
* Des tests génériques applicables à tous les sites [!!!]
* Une interface en ligne de commande permettant des tests plus approfondis sur les sites [!!!]
* La prise en compte de différents type de sites (statiques, CMS et dynamiques) [!!]
* La prise en compte de différents hébergeurs (les sites ne sont pas forcément sur un hébergement commun) [!!]
* La prise en compte de tests personnalisés pour chacun des sites [!]
* Notifications quant à un problème technique sur l'un des sites (possibilités : email, numéro de téléphones...) [!]

Légende : [!] = priorité faible, [!!] = priorité élevé, [!!!] = priorité très élevée

### Exigences techniques

* Le projet doit être réalisé à l'aide du langage Python
* Le projet est un projet Web 
* Le projet comporte une interface graphique
* Le projet comporte une 'interface' en ligne de commande
* Le projet doit être suffisamment intuitif
* Le niveau de sécurité doit être très élevé étant donné l'objectif du projet => une double authentification sera obligatoire

### MVP 

Le MVP du projet est un programme sous forme de lignes de commandes lui indiquant si un site est fonctionnel et dans le cas contraire, lui donner l'origine du problème.

## Gestion de projet et maintenance

### Gestion du projet

Le projet sera géré à l'aide de la méthode Scrum d'Agile. Tout d'abord les backlog du projet doivent être rédigés. Ils doivent être suffisamment clairs et servent de base à l'objectif du projet. Ensuite, ceux-ci seront regroupés par priorité/importance. Enfin, ils seront subdivisés en différentes tâches techniques réparties sur des sprints de 2 semaines pour aboutir à la finalisation de ceux-ci.

### Maintenance et mise à jour

Le client souhaite se charger lui-même de la maintenance et des mise à jours.