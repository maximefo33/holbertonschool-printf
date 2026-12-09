# JOURNAL DE BORD — PROJET COLLABORATIF `_printf`

**Période : du 24 novembre 2026 à décembre 2026**

**Projet :** Recréation de la fonction standard `printf` en langage C  
**Formation :** Holberton School  
**Équipe :** Maxime Fonchy, Quentin Gaillard et Hugo Loison  
**Dépôt GitHub :** `holbertonschool-printf`

---

# 1. Présentation du projet

Dans le cadre de leur formation à Holberton School, Maxime Fonchy, Quentin Gaillard et Hugo Loison travaillent sur un projet collaboratif dont l'objectif est de recréer la fonction standard `printf` en langage C.

Ce projet représente une occasion de mettre en pratique les connaissances acquises pendant la formation, mais également de découvrir le fonctionnement d'un travail de groupe dans un environnement de développement collaboratif.

L'équipe doit apprendre à s'organiser, à répartir les tâches, à échanger ses idées et à prendre des décisions collectivement.

Au-delà du résultat technique, ce projet permet également à chaque membre de développer ses capacités de communication, d'entraide et de collaboration.

Le suivi technique du projet, notamment le code source et ses différentes évolutions, est disponible sur le dépôt GitHub commun. Ce journal de bord a pour objectif de retracer principalement notre organisation, nos échanges, nos décisions et notre expérience de travail en équipe.

# 2. Mise en place du projet — 24 novembre 2026

Nous avons commencé notre projet en mettant en place un dépôt commun sur GitHub afin de centraliser notre travail et de faciliter les échanges entre les différents membres.

Chaque membre a procédé au clonage du dépôt sur sa machine locale afin de pouvoir travailler dans son propre environnement de développement.

Nous avons également commencé à rédiger le fichier `README.md` pour présenter notre projet et définir ses grandes lignes.

## 2.1. Organisation initiale du dépôt

Les premiers travaux ont porté sur la mise en place des éléments communs du projet ainsi que sur la création d'une branche Git dédiée appelée `main-h`.

L'objectif était de pouvoir travailler sur cette partie indépendamment de la branche principale.

Une fois cette première étape terminée, la branche a été poussée sur GitHub.

La création d'une Pull Request pour intégrer les modifications dans la branche principale a été envisagée, mais l'équipe a préféré attendre avant de procéder à cette fusion.

La priorité était alors de commencer le travail et de définir plus précisément notre organisation collective.

# 3. Évolution de l'équipe et répartition du travail

Au départ, Maxime et Quentin étaient les deux membres travaillant ensemble sur le projet.

Un troisième étudiant, Hugo, les a ensuite rejoints. L'équipe s'est donc constituée autour de trois membres :

- Maxime Fonchy.
- Quentin Gaillard.
- Hugo Loison.

Après cette évolution, les premières tâches ont été réparties entre les membres afin que chacun puisse avancer sur une partie du projet.

Maxime a pris en charge une première partie du travail liée à l'affichage des entiers.

Quentin s'est occupé de deux autres parties concernant l'affichage des caractères et des chaînes de caractères.

Hugo a commencé à travailler sur la gestion du symbole `%`.

Chacun a ainsi pu avancer de son côté avant de partager ses premières contributions sur le dépôt GitHub commun.

Cette première répartition a permis à l'équipe de commencer à travailler individuellement tout en construisant progressivement un projet commun.

# 4. Mise en commun des premières contributions sur GitHub — 25 novembre 2026

Le 25 novembre, Maxime et Quentin ont poussé leurs premières avancées respectives sur le dépôt GitHub commun.

Cette étape a permis de commencer à réunir le travail réalisé individuellement et de réfléchir à la meilleure manière d'organiser les contributions.

| Membre | Contribution initiale |
|---|---|
| Maxime | Travail sur l'affichage des entiers |
| Quentin | Travail sur l'affichage des caractères et des chaînes |
| Hugo | Début du travail sur l'affichage du symbole `%` |

La mise en commun de ces premières contributions a marqué une première étape importante dans la collaboration.

Elle nous a également amenés à réfléchir à la manière dont nous souhaitions organiser notre travail pour la suite du projet.

# 5. Réflexion sur notre organisation — 25 novembre 2026

Après avoir avancé individuellement sur leurs premières tâches, les membres de l'équipe ont commencé à se poser des questions sur la manière d'organiser le projet.

Une première réflexion a notamment concerné le découpage des fichiers.

Les membres n'avaient pas nécessairement adopté la même organisation au départ. L'équipe a donc pris le temps de discuter des différentes possibilités afin de trouver une solution commune.

## 5.1. Discussion sur l'organisation

Deux possibilités ont été envisagées :

- Conserver un fichier distinct pour chaque fonctionnalité.
- Regrouper les différentes fonctionnalités dans un seul fichier commun.

Cette question a donné lieu à plusieurs échanges, car les membres n'avaient pas nécessairement la même vision de l'organisation idéale.

Après discussion, l'équipe a finalement décidé de regrouper les différentes fonctions spécialisées dans un fichier commun appelé `fonctions.c`.

Cette décision correspondait à la préférence de l'équipe, qui souhaitait centraliser les fonctions.

Maxime aurait personnellement privilégié un fichier par fonctionnalité. Selon son avis, cette organisation permettait de mieux séparer les responsabilités et de conserver une structure plus claire.

Cependant, l'équipe a préféré retenir une organisation centralisée.

Maxime a donc accepté ce choix collectif. Cette discussion illustre également l'importance des compromis dans un projet collaboratif : chacun peut défendre sa vision, mais les décisions finales doivent permettre à l'ensemble du groupe d'avancer.

## 5.2. Recherche d'une organisation commune

L'équipe a également réfléchi à la manière de mieux organiser les éléments partagés entre les différents membres.

Les discussions ont permis de définir une organisation commune, avec l'objectif que chacun puisse retrouver facilement les éléments nécessaires et comprendre le fonctionnement général du projet.

Les membres ont estimé qu'il était important de privilégier une organisation compréhensible par tous plutôt que de conserver plusieurs méthodes de travail différentes.

Cette réflexion a permis de poser des bases communes pour la suite du projet.

# 6. Organisation du travail avec Git et GitHub

En parallèle du développement, les membres de l'équipe ont commencé à réfléchir à leur manière de collaborer sur GitHub.

Le travail avec une branche par fonctionnalité a notamment été envisagé.

L'idée était que chaque membre puisse travailler sur sa propre branche, effectuer ses modifications, puis les partager avec le reste de l'équipe avant leur intégration dans la branche principale.

L'utilisation des Pull Requests a également été abordée afin de pouvoir vérifier les modifications avant leur fusion.

Cette organisation permettrait de mieux suivre les contributions de chacun et de conserver un dépôt commun propre.

L'équipe a également pris conscience de l'importance de communiquer régulièrement sur les modifications effectuées afin que chacun puisse suivre l'évolution du projet.

GitHub est ainsi devenu notre espace commun pour centraliser le travail et conserver une trace des différentes contributions.

# 7. Organisation du travail collaboratif — 26 novembre 2026

À l'approche du développement de la partie principale du projet, les membres ont également réfléchi à la meilleure manière de travailler ensemble.

L'utilisation de VS Code Live Share avait été envisagée pour partager l'environnement de développement et suivre les modifications en direct.

Finalement, l'équipe a adopté une méthode de travail différente.

Pendant cette phase, Maxime était le seul à écrire directement le code.

De leur côté, Quentin et Hugo participaient activement à la réflexion.

Les trois membres effectuaient leurs propres recherches. Chacun pouvait proposer ses idées, partager ses pistes et apporter des éléments de compréhension au reste de l'équipe.

L'avancement reposait donc sur un travail collectif de réflexion et de recherche. Les membres confrontaient leurs points de vue, discutaient des différentes possibilités et cherchaient ensemble les solutions adaptées.

Même si Maxime était le seul à écrire le code, Quentin et Hugo participaient pleinement aux recherches et à la compréhension de la logique du programme.

Les décisions ne reposaient donc pas uniquement sur la personne qui avait le clavier.

Cette organisation a permis à chacun de contribuer au projet selon sa manière de travailler, tout en conservant une réflexion commune.

# 8. Avancement du projet et dynamique de l'équipe

Dans l'ensemble, l'équipe a très bien avancé sur le projet.

Les trois membres ont réussi à travailler ensemble, à mettre en commun leurs contributions et à trouver une organisation collective.

La collaboration entre Maxime, Quentin et Hugo s'est très bien déroulée.

L'ambiance au sein du groupe a été particulièrement positive. Les échanges ont été agréables et les trois membres ont entretenu une très bonne entente tout au long du projet.

Les membres n'ont pas toujours eu les mêmes avis concernant les choix d'organisation ou la manière de procéder, mais ils ont pris le temps d'en discuter.

Selon l'avis de Maxime, c'est aussi ce qui a rendu ce projet intéressant. Il ne s'agissait pas uniquement de produire un résultat technique, mais également d'apprendre à travailler avec d'autres personnes, à écouter leurs propositions et à accepter de faire des compromis.

Maxime se dit très satisfait de la progression du groupe et de la bonne ambiance de travail.

# 9. Fin du projet et préparation de la soutenance — Décembre 2026

L'équipe a désormais terminé le projet `_printf`.

Après plusieurs journées de travail, de recherches, de discussions et de collaboration, les trois membres sont arrivés au terme du développement.

Le travail de programmation est terminé. Les seules modifications encore effectuées concernent des détails de contexte, de présentation et de rédaction. Il ne s'agit donc plus de nouvelles fonctionnalités ni de modifications liées au développement du programme.

L'équipe est maintenant concentrée sur la préparation de sa soutenance, prévue le vendredi 11 décembre 2026.

Cette dernière étape consiste à préparer la présentation du travail réalisé et à être capables d'expliquer le déroulement du projet, l'organisation adoptée, les choix collectifs ainsi que les différentes étapes de la collaboration.

Il est également important que chaque membre puisse présenter sa contribution personnelle et expliquer ce qu'il a retenu de cette expérience.

Cette soutenance sera l'occasion de revenir sur le parcours de l'équipe, de présenter le résultat du travail commun et de montrer ce que les trois membres ont appris en travaillant ensemble.

## 9.1. Bilan final de l'expérience collective

Au terme de ce projet, l'équipe a réussi à mener le travail à son terme dans une très bonne dynamique.

Cette expérience a permis aux trois membres de découvrir différentes manières de travailler ensemble, de confronter leurs idées et de prendre des décisions collectives.

Les discussions autour de l'organisation ont notamment montré qu'il n'était pas nécessaire d'avoir exactement les mêmes préférences pour parvenir à travailler efficacement ensemble.

Chacun a pu apporter sa contribution, défendre ses idées et participer à la progression du groupe.

La bonne entente entre les membres a également joué un rôle important dans le déroulement du projet.

**Le projet est désormais terminé. L'équipe se concentre sur la préparation de la soutenance afin de pouvoir présenter le travail accompli et revenir sur cette expérience collaborative.**