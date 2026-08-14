# Cahier des charges

## 1. Contexte et définition du problème

### Contexte

Le client est une personne qui prépare le permis de conduire théorique. Pour mémoriser les différentes notions, il utilise actuellement des cartes de révision papier. Cette méthode lui permet d'apprendre les informations importantes, mais elle montre rapidement ses limites lorsque le nombre de cartes augmente.

Le projet consiste à concevoir une application de bureau, utilisable sans connexion Internet, permettant au client de créer, organiser et réviser ses cartes de manière plus efficace.

### Définition du problème

Lors des différents échanges avec le client, plusieurs difficultés sont apparues.

Le client éprouve des difficultés à mémoriser les informations sur le long terme. Certaines réponses sont retenues quelques jours seulement avant d'être oubliées. Il confond également certains éléments très similaires, notamment des panneaux de signalisation.

Lorsque le nombre de cartes devient important, il ne sait plus quelles cartes revoir en priorité. Il perd alors du temps à choisir les cartes plutôt qu'à réviser.

Le client apprécie également les supports illustrés. La présence d'images lui permet de mieux reconnaître certains panneaux et facilite sa mémorisation.

Enfin, les erreurs répétées peuvent être décourageantes. Le client souhaite donc pouvoir constater sa progression afin de rester motivé tout au long de son apprentissage.

---
## 2. Objectifs du projet

### Objectif principal

Développer une application de bureau hors ligne, nommée Feu Vert, permettant au client de créer, organiser et réviser efficacement des cartes de mémorisation afin d'améliorer son apprentissage du permis de conduire théorique.

### Objectifs secondaires

Afin d'atteindre cet objectif principal, l'application devra permettre de :

- créer, modifier et supprimer des cartes de révision ;
- organiser les cartes par thèmes afin de retrouver facilement les sujets à travailler ;
- ajouter des images aux cartes pour faciliter la mémorisation des panneaux et des situations de conduite ;
- classer les cartes selon leur niveau de maîtrise (Fragile, En cours, Acquise) afin d'adapter leur fréquence de révision ;
- proposer des séances de révision ciblées selon les thèmes ou les cartes les moins maîtrisées ;
- permettre au client de suivre sa progression au fil du temps afin de maintenir sa motivation ;
- offrir une interface simple, intuitive et agréable à utiliser, adaptée à une utilisation quotidienne ;
- fonctionner entièrement sans connexion Internet.

---

## 3. Périmètre et limites

Le projet Feu Vert consiste à développer une application de bureau permettant à un utilisateur de créer, organiser et réviser des cartes de mémorisation dans le cadre de la préparation du permis théorique.

L'application permettra notamment de :

- créer, modifier et supprimer des cartes de révision ;
- organiser les cartes par thèmes ;
- ajouter des images aux cartes ;
- classer les cartes selon leur niveau de maîtrise (Fragile, En cours, Acquise) ;
- lancer des séances de révision par thème ou selon les cartes à revoir en priorité ;
- suivre sa progression au fil des révisions ;
- fonctionner entièrement sans connexion Internet.
- Limites du projet

Le projet ne prévoit pas :

- de version mobile ou web ;
- de création de comptes utilisateurs ;
- de synchronisation des données entre plusieurs appareils ;
- de partage des cartes avec d'autres utilisateurs ;
- de mode multijoueur ;
- de préparation d'autres examens que le permis théorique (dans cette première version).

### Utilisateur concerné

L'application est destinée à une seule personne souhaitant préparer le permis théorique de manière autonome sur son ordinateur.

---

## 4. Fonctionnalités attendues

### Fonctionnalités principales (obligatoires)

Fonctionnalité | Utilisateur | Résultat attendu
-- | -- | --
Créer une carte | Utilisateur | Ajouter une nouvelle question avec sa réponse.
Modifier une carte | Utilisateur | Corriger ou compléter une carte existante.
Supprimer une carte | Utilisateur | Retirer une carte devenue inutile.
Ajouter une image | Utilisateur | Associer une image à une carte pour faciliter la mémorisation.
Organiser les cartes par thème | Utilisateur | Retrouver facilement un sujet de révision.
Rechercher une carte | Utilisateur | Accéder rapidement à une carte précise.
Choisir un thème de révision | Utilisateur | Réviser uniquement un sujet particulier.
Modifier le niveau de maîtrise | Utilisateur | Classer une carte comme Fragile, En cours ou Acquise.
Réviser les cartes | Utilisateur | Répondre aux questions et consulter les réponses.
Prioriser les cartes fragiles | Utilisateur | Voir revenir plus souvent les cartes les moins maîtrisées.
Consulter sa progression | Utilisateur | Visualiser l'évolution de son apprentissage.
Sauvegarder les données | Utilisateur | Conserver automatiquement les cartes et la progression.

### Fonctionnalités secondaires (optionnelles)

Fonctionnalité | Utilisateur | Résultat attendu
-- | -- | --
Ajouter des notes personnelles | Utilisateur | Compléter une carte avec des astuces de mémorisation.
Ajouter des favoris | Utilisateur | Retrouver rapidement certaines cartes importantes.
Mélanger l'ordre des questions | Utilisateur | Éviter de mémoriser toujours la même séquence.
Statistiques détaillées | Utilisateur | Identifier les thèmes les plus difficiles.
Récompenses ou badges | Utilisateur | Encourager la motivation au fil des révisions.
Historique des révisions | Utilisateur | Consulter les séances précédentes.
Importer ou exporter les cartes | Utilisateur | Sauvegarder ou transférer ses cartes.
Choisir un thème de couleur | Utilisateur | Personnaliser l'apparence de l'application.

## 5. Contraintes techniques et autres
Langage de programmation : Python 3.13 (compatible Python ≥ 3.10).
Architecture : Programmation orientée objet (POO) avec une séparation entre les classes métier, l'accès aux données et les interfaces utilisateur.
### Interfaces utilisateur :
- une interface en mode terminal développée avec Textual ;
- une interface graphique développée soit avec PySide6, soit avec Tkinter (le choix définitif sera effectué ultérieurement).
Base de données : SQLite.
### Bibliothèques principales :
- sqlite3
- textual
- PySide6 ou tkinter
- bcrypt
- random
- datetime
- pathlib
- unittest
### Outils de développement :
- PyCharm
- Git/GitHub
- SQLiteStudio
### Contraintes de performance :
- Les deux interfaces devront utiliser la même logique métier et la même base de données.
- Les opérations courantes (connexion, chargement d'un quiz, affichage des résultats) devront être exécutées en moins d'une seconde sur un ordinateur standard.
### Contraintes de maintenance :
- Le code devra être modulaire afin que les deux interfaces partagent les mêmes classes métier.
- Les modifications de la logique applicative ne devront pas nécessiter de réécrire les interfaces.
- Les principales fonctionnalités seront couvertes par des tests unitaires.
### Contraintes académiques :
Respect des exigences du cours Dev2 : POO, encapsulation, héritage, exceptions, décorateurs, fonctions lambda, conteneurs et tests unitaires.

## 6. Données, stockage et intégration

L'application utilise une base de données SQLite pour stocker toutes les informations nécessaires à son fonctionnement.

Les principales données enregistrées sont :

- les utilisateurs ;
- les sujets du permis théorique ;
- les questions ;
- les réponses possibles ;
- le statut de chaque question (Fragile, En cours, Acquise) ;
- les résultats des parties.

Les données sont stockées dans une base relationnelle SQLite (database.db).

Les formats utilisés sont :

- SQLite (.db) pour les données persistantes ;
- Images (.png, .jpg) pour illustrer certaines questions si nécessaire.

L'application fonctionne entièrement en local et ne nécessite aucune connexion Internet ni intégration avec un service externe.

## 3. Périmètre et limites

Le projet Feu Vert consiste à développer une application de bureau permettant à un utilisateur de créer, organiser et réviser des cartes de mémorisation dans le cadre de la préparation du permis théorique.

L'application permettra notamment de :

- créer, modifier et supprimer des cartes de révision ;
- organiser les cartes par thèmes ;
- ajouter des images aux cartes ;
- classer les cartes selon leur niveau de maîtrise (Fragile, En cours, Acquise) ;
- lancer des séances de révision par thème ou selon les cartes à revoir en priorité ;
- suivre sa progression au fil des révisions ;
- fonctionner entièrement sans connexion Internet.
- Limites du projet

Le projet ne prévoit pas :

- de version mobile ou web ;
- de création de comptes utilisateurs ;
- de synchronisation des données entre plusieurs appareils ;
- de partage des cartes avec d'autres utilisateurs ;
- de mode multijoueur ;
- de préparation d'autres examens que le permis théorique (dans cette première version).

### Utilisateur concerné

L'application est destinée à une seule personne souhaitant préparer le permis théorique de manière autonome sur son ordinateur.

---

## 4. Fonctionnalités attendues

### Fonctionnalités principales (obligatoires)

Fonctionnalité | Utilisateur | Résultat attendu
-- | -- | --
Créer une carte | Utilisateur | Ajouter une nouvelle question avec sa réponse.
Modifier une carte | Utilisateur | Corriger ou compléter une carte existante.
Supprimer une carte | Utilisateur | Retirer une carte devenue inutile.
Ajouter une image | Utilisateur | Associer une image à une carte pour faciliter la mémorisation.
Organiser les cartes par thème | Utilisateur | Retrouver facilement un sujet de révision.
Rechercher une carte | Utilisateur | Accéder rapidement à une carte précise.
Choisir un thème de révision | Utilisateur | Réviser uniquement un sujet particulier.
Modifier le niveau de maîtrise | Utilisateur | Classer une carte comme Fragile, En cours ou Acquise.
Réviser les cartes | Utilisateur | Répondre aux questions et consulter les réponses.
Prioriser les cartes fragiles | Utilisateur | Voir revenir plus souvent les cartes les moins maîtrisées.
Consulter sa progression | Utilisateur | Visualiser l'évolution de son apprentissage.
Sauvegarder les données | Utilisateur | Conserver automatiquement les cartes et la progression.

### Fonctionnalités secondaires (optionnelles)

Fonctionnalité | Utilisateur | Résultat attendu
-- | -- | --
Ajouter des notes personnelles | Utilisateur | Compléter une carte avec des astuces de mémorisation.
Ajouter des favoris | Utilisateur | Retrouver rapidement certaines cartes importantes.
Mélanger l'ordre des questions | Utilisateur | Éviter de mémoriser toujours la même séquence.
Statistiques détaillées | Utilisateur | Identifier les thèmes les plus difficiles.
Récompenses ou badges | Utilisateur | Encourager la motivation au fil des révisions.
Historique des révisions | Utilisateur | Consulter les séances précédentes.
Importer ou exporter les cartes | Utilisateur | Sauvegarder ou transférer ses cartes.
Choisir un thème de couleur | Utilisateur | Personnaliser l'apparence de l'application.

