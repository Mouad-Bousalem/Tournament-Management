# Tournament Management — Gestion de tournoi de football

Application Java (Bases de Données Avancées) permettant de gérer un tournoi de football de bout en bout : création du tournoi, gestion des équipes, génération automatique des tours, saisie des résultats et classement final.

## Résumé

L'utilisateur crée un tournoi, saisit un nombre pair d'équipes, ajoute autant de tours que nécessaire pour terminer le tournoi correctement, puis saisit le résultat de chaque match. L'application calcule automatiquement le classement final des équipes selon les matchs gagnés.

## Fonctionnalités

1. **Enregistrement des équipes**
2. **Génération automatique des tours**, en évitant que deux mêmes équipes se rejouent
3. **Saisie des scores** match par match
4. **Vue plein écran** pour diffuser les matchs et résultats sur un second écran (projecteur), tout en continuant à saisir sur le PC principal

## Problématique

Comment créer un tournoi ? Comment enregistrer les équipes ? Comment générer les tours ? Comment afficher les résultats et le classement ? Comment alterner entre l'affichage normal et le plein écran ?

## Modélisation

**Modèle Conceptuel de Données (MCD)** :

![MCD](mcd-modele-conceptuel.png)

**Modèle Logique de Données (MLD)** :

![MLD](mld-modele-logique.png)

Entités principales : `Tournoi`, `Equipe`, `Tours`, `Match`, avec les associations `Participe`, `Joue` et `Composé`.

## Aperçu de l'application

**Création d'un tournoi et gestion des équipes** :

![Création du tournoi](creation-tournoi.png)

**Saisie des matchs** (par tour, avec scores) :

![Saisie des matchs](saisie-matchs.png)

**Affichage plein écran** — derniers scores et classement général en temps réel :

![Affichage plein écran](affichage-plein-ecran.png)

## Déroulement type

1. Créer un nouveau tournoi et le nommer
2. Ajouter les équipes participantes (noms personnalisés)
3. Générer les tours (un tour ne peut être ajouté que si le précédent est terminé)
4. Saisir les scores de chaque match
5. Consulter le classement automatique (basé sur la différence de buts et les matchs gagnés)

## Conclusion

Le projet répond avec succès à l'ensemble des besoins définis dans la problématique : création et gestion de tournoi, génération des tours, saisie des résultats, classement et diffusion en plein écran.

## Auteurs

- Mouad Bousalem

**Encadré par** : Prof. Hamid Hrimech
**Année universitaire** : 2021/2022 — ENSA Berrechid, Université Hassan 1er
