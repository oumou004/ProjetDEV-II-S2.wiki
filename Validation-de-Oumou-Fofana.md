# Validation de Oumou Fofana

Rédiger un cahier des charges fonctionnel
## 1. Séance 1 — Cahier des charges
Quelles parties du cahier des charges avez-vous rédigées ?
Les avez-vous relues, complétées et corrigées ?
(Contenu et qualité suffisants.)

Concevoir et modéliser une solution sur base d’un cahier des charges
## 2. Séance 1 — Diagramme UML
À quelles parties du diagramme de classes avez-vous collaboré ?
(Contenu et qualité suffisants.)

Écrire une application Python, en suivant les bonnes pratiques de programmation
## 3. Séance 1 — Base OO
Principes orienté-objet : définir, instancier et utiliser.
→  lien GitHub correspondant.

(https://github.com/oumou004/ProjetDEV-II-S2/blob/main/app.py)

[ligne 99](https://github.com/oumou004/ProjetDEV-II-S2/blob/main/screens/menu.py)

## 4. Séance 2 — @property
@property : utilisation des getters et setters.
→ lien GitHub correspondant.

[de 193 à 211](https://github.com/oumou004/ProjetDEV-II-S2/blob/main/classes/quiz.py)


## 5. Séance 2 — Containers
Structures de données en Python (listes, dictionnaires, ensembles, tuples…).
→ lien GitHub correspondant.

https://github.com/oumou004/ProjetDEV-II-S2/blob/main/classes/quiz.py

## 6. Séance 2 — Exception
Définir votre propre exception, l’utiliser à bon escient, la lancer et l’attraper.
→ lien GitHub correspondant.

[ligne 4,9,48,58,73,88....](https://github.com/oumou004/ProjetDEV-II-S2/blob/main/classes/user.py)

## 7. Séance 2 — Avancé
### Utilisation d’au moins trois fonctionnalités parmi :

expressions régulières
filtres et maps
fonctions lambda
générateurs (hors property)
décorateurs
→ Ajouter trois liens GitHub correspondant.
Valider le code produit
## 8. Séance 3 — Spécifications et tests unitaires
**Deux spécifications bien rédigées.**

* test 1 Quiz.user_answer

PRE : Le quiz possède une question courante avec plusieurs réponses, dont une réponse correcte. Le score initial est de 0.

POST : Lorsque l'utilisateur fournit l'identifiant de la bonne réponse, la méthode retourne True et le score est augmenté de 1.

* test 2 Question.add_question

PRE : La base de données est accessible et le sujet ainsi que le statut utilisés existent. Le texte de la question est fourni.

POST : Une nouvelle question est enregistrée dans la base de données. La méthode retourne son identifiant et la question peut être retrouvée à partir de celui-ci.

###  Deux tests unitaires pertinents.

[2 tests unitaires](https://github.com/oumou004/ProjetDEV-II-S2/commit/9d1133279fe7cdbbe4a4e7e0443f7381eb7f441e)
## 9. Séance 3 — Participation
Expliquer votre apport dans le projet :

en pratique
dans l’organisation
## 10. Séance 3 — Git
Expliquer votre usage de Git :

format de noms de commits
nombre de commits
utilisation de branches
autres éléments pertinents
## Bonus
### Lister et expliquer, avec liens github, les éléments valorisants, par exemple:

Quantité de travail exceptionnelle
Qualité du travail remarquable
Concepts avancés bien utilisés
Réalisation particulièrement intéressante → ajouter lien GitHub
Explications claires et structurées
Description sous forme de User Story
### Exemples supplémentaires possibles :
Application communiquant via des sockets
Application exploitant une base de données
Architecture de type MVW (Model-View-Whatever) avec plusieurs interfaces synchrones
Programmation concurrente
Packaging complet d’une application (exécutable autonome)
Mise en place d’un système de logs adéquat
Workflow collaboratif Git (branches parallèles)
Automatisation d’étapes DevOps (CI/CD)
Pipeline avec GitHub Actions
Script automatisant des tâches système
...