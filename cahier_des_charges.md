# Cahier des charges

## Introduction

Pour notre projet de développement web de 3ème année en Bachelor Développement logiciel et multimédia, nous devons réaliser un projet par groupe de 3 étudiants. Pour ce faire, nous avons choisi de développer une application de gestion de programme sportif.
Le projet a pour but le suivi de la progression dans une activité sportive. L'application permettra sera basé sur un suivi de progression en musculation mais son usage peut être adapté pour convenir à d'autres activités physiques.

L'application doit permettre à un utilisateur de se connecter, de créer son propre programme de musculation grâce à un générateur de programme. Ce programme est ensuite disponible pour être utilisé durant les entrainements pour être remplit au fur et à mesure de sa progression.

Le formulaire est composé de différentes section qui correspondent aux exercices du programme. L'utilisateur renseignera dans chaque section le poids utilisé et/ou le nombre de répétition pour la série appropriée.
Il est ensuite possible de consulter les données brutes, par exercices et par date. Un graphique peut être généré pour visualiser la progression à partir de ces données.

### Maquette

[WIP](https://www.figma.com/proto/CMtpy4fP3wooO0dBo7LcPw/FitTracker?node-id=2%3A3&scaling=min-zoom&page-id=0%3A1&hide-ui=1)


## Technique

### Langages

* Langage de programmation : Django(Python)
* JavaScript
* SQL
* PhpMyAdmin comme SGBD

### Objectifs

#### Objectifs primaires

- Système de connexion/inscription;
- Création d'un générateur de formulaire pour un utilisateur connecté;
- Pouvoir créer un programme;
- Pouvoir faire les actions CRUD sur un programme;
- Pouvoir insérer des valeurs dans un programme et les enregistrer;
- Pouvoir visualiser les données brutes.


#### Objectifs secondaires

- Pouvoir créer des graphiques à partir des données brutes, éventuellement pouvoir les exporter en fichier images.