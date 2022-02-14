# Planification

## Diagramme de Gantt

```mermaid
 gantt
    dateFormat  DD-MM-YY
    axisFormat  %d-%m
    title Planning projet Développement web

    section Analyse
    Démarrage du projet : a1, 27-01-22, 08-02-22
    Cahier des charges : a2, 27-01-22, 08-02-22
    Maquettes V1 : a3, 27-01-22, 24-02-22
    Planification : a4, 08-02-22, 16-02-22
    Diagramme de base de données : a5, 08-02-22, 16-02-22

    section Implementations primaires

    Système de connexion/inscription : b1, 23-02-22, 16-03-22
    Générateur de formulaire : b2, 23-02-22, 16-03-22
    Création de programme : b3, 23-02-22, 16-03-22
    CRUD programme : after b3, 7d
    Peupler DB : b4, 16-03-22, 02-04-22
    Visualisation des données : b5, 30-03-22, 11-04-22
    Page d'accueil : b6, 30-03-22, 11-04-22

    section Implémentation secondaire

    Créer des graphiques grâce aux données  : c1, 30-03-22, 11-04-22
    Template d'exercices : c2,
```