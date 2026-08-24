Page principale du projet
Pour chacun des points, expliquer ce que vous avez réalisé et compléter de manière adéquate.

Infos
Membres du groupe   
Étudiant 1 — Jeremie Nsenda  
Étudiant 2 — Oumou Fofana

Sujet du groupe Décrire brièvement le sujet du projet

Validations individuelles [Validation Jeremie Nsenda](https://github.com/oumou004/ProjetDEV-II-S2/wiki/Validation-de-Jeremie-Nsenda)  
Validations individuelles [Validation Oumou Fofana](https://github.com/oumou004/ProjetDEV-II-S2/wiki/Validation-de-Oumou-Fofana)


### Usage de l'ia dans le projet

L’IA a été utilisée pour améliorer la classe `DatabaseManager` afin de rendre la gestion de la base de données plus robuste, claire et maintenable. Des exceptions métier ont été ajoutées pour gérer les erreurs SQLite de manière structurée. Un système de gestion des transactions avec `commit()` et `rollback()` a également été mis en place afin d’éviter les états incohérents en cas d’erreur. Les opérations SQLite ont été encapsulées dans des méthodes dédiées afin de centraliser la gestion des erreurs. Enfin, l’IA a également contribué à la rédaction de commentaires et de docstrings afin de faciliter la compréhension et la maintenance du code.


Projet
1. Rédiger un cahier des charges fonctionnel  
1.1 Cahier des Charges  
Exprime un besoin client de manière claire et précise.

[Lien vers le cahier des charges](https://github.com/oumou004/ProjetDEV-II-S2/wiki/Cahier-des-charges)

Fournir le texte de la conversation réalisée avec le chatbot ! Intégrer la conversation utilisée pour élaborer le cahier des charges. Il y un bouton "partager en haut à gauche de la page de chat qui permet de télécharger la conversation. → [Échange avec le bot](https://chatgpt.com/share/6a3bff3b-bf44-83eb-bf9b-4f2e39baa91a)

## 2. Réaliser une application
2. Concevoir et modéliser une solution sur base d’un cahier des charges

2.1 Diagrammes de classes

(++) Les diagrammes UML sont corrects et répondent au besoin.

<img width="1535" height="1024" alt="UML 01_37_55" src="https://github.com/user-attachments/assets/b41e6624-0b05-4387-9295-503ee08ad184" />   

<img width="3616" height="2092" alt="Database_v4" src="https://github.com/user-attachments/assets/5974cf40-fb12-4ee7-948b-797eed4eb308" />   

2.2 EPIC / User stories

(+) L’application est découpée en EPIC et User Stories.

[lien vers les us](https://github.com/oumou004/ProjetDEV-II-S2/wiki/User-Stories)

### 2.3 Application obtenue (+++)

**Feu Vert** est une application d'entraînement au code de la route belge. L'utilisateur crée un compte, choisit une matière et répond à des questions à choix multiples illustrées par les panneaux officiels ; chaque réponse est corrigée et expliquée.

Ce qui est livré :

- Un quiz complet avec score, correction immédiate et explication de la bonne réponse — [`classes/quiz.py`](https://github.com/oumou004/ProjetDEV-II-S2/blob/main/classes/quiz.py)
- Une banque de ~250 images de panneaux réels classées en 7 catégories (danger, priorité, interdiction, obligation, indication, arrêt & stationnement, additionnels) — [`images/`](https://github.com/oumou004/ProjetDEV-II-S2/tree/main/images)
- Comptes utilisateurs avec inscription, connexion et session persistante d'une exécution à l'autre — [`classes/user.py`](https://github.com/oumou004/ProjetDEV-II-S2/blob/main/classes/user.py), [`classes/session.py`](https://github.com/oumou004/ProjetDEV-II-S2/blob/main/classes/session.py)
- Un back-office de gestion du contenu (ajouter / modifier / supprimer sujets, questions, réponses, statuts) — [`screens/setting.py`](https://github.com/oumou004/ProjetDEV-II-S2/blob/main/screens/setting.py), [`views/setting.py`](https://github.com/oumou004/ProjetDEV-II-S2/blob/main/views/setting.py)

**Au-delà du besoin :** l'application existe en **deux interfaces complètes** partageant exactement le même moteur métier — une interface console (Textual) et une interface graphique (Tkinter). Les deux partagent une identité visuelle « terminal vert » cohérente (thème sombre `#050805` / vert `#00ff66`), et l'écran d'accueil console utilise `pyfiglet` pour le logo ASCII.

---

## 3. Écrire une application Python en suivant les bonnes pratiques

### 3.1 Bonnes pratiques (+)

- **Style PEP8** : `snake_case` pour les variables et fonctions, `PascalCase` pour les classes, attributs privés préfixés par `_`, imports groupés en tête de fichier.
- **Noms explicites** : `get_answers_by_question`, `check_username_exists`, `reject_edit_of_unknown_subject` — le nom dit ce que fait la fonction.
- **Docstrings** sur les classes et méthodes, avec section `Args:` quand c'est utile — voir [`classes/database_manager.py`](https://github.com/oumou004/ProjetDEV-II-S2/blob/main/classes/database_manager.py)
- **Encapsulation** : accès en lecture via `@property` (`quiz.score`, `session.is_connected`, `session.current_user`) plutôt qu'attributs publics.
- **Exceptions métier dédiées** plutôt que des codes de retour : `DatabaseError`, `TransactionError`, `AuthenticationError`, `UserNotFoundError`.
- **Structures de contrôle claires** : sorties anticipées (`return` en début de fonction), pas d'imbrication profonde, gestion d'erreur par `try/except` ciblé.
- **Séparation des responsabilités** : le métier dans [`classes/`](https://github.com/oumou004/ProjetDEV-II-S2/tree/main/classes), l'affichage dans [`screens/`](https://github.com/oumou004/ProjetDEV-II-S2/tree/main/screens) et [`views/`](https://github.com/oumou004/ProjetDEV-II-S2/tree/main/views). Aucune requête SQL n'est écrite dans une vue.
- **Un décorateur `@transactional`** factorise le commit/rollback au lieu de le répéter dans chaque méthode.
- **`.gitignore`** propre : `venv/`, `__pycache__/`, `*.db` ne sont pas versionnés — [`.gitignore`](https://github.com/oumou004/ProjetDEV-II-S2/blob/main/.gitignore)

### 3.2 IDE et Linter (+)

Le projet est développé sous **PyCharm**, dont la configuration est versionnée dans le dépôt : [`.idea/`](https://github.com/oumou004/ProjetDEV-II-S2/tree/main/.idea)

- Profil d'inspection du projet : [`.idea/inspectionProfiles/Project_Default.xml`](https://github.com/oumou004/ProjetDEV-II-S2/blob/main/.idea/inspectionProfiles/Project_Default.xml)
- L'inspection **PEP 8 coding style violation** est active : les avertissements de style apparaissent directement dans l'éditeur pendant l'écriture du code.
- Interpréteur et racine de sources configurés dans [`.idea/misc.xml`](https://github.com/oumou004/ProjetDEV-II-S2/blob/main/.idea/misc.xml) et [`.idea/ProjetDEV-II-S2.iml`](https://github.com/oumou004/ProjetDEV-II-S2/blob/main/.idea/ProjetDEV-II-S2.iml)

### 3.3 MVP (+)

Oui. Le MVP a été la **version console minimale** : se connecter, lancer un quiz, répondre, voir son score.

Périmètre du MVP :

| Inclus dans le MVP | Ajouté après |
|---|---|
| Base SQLite + `DatabaseManager` | Interface graphique Tkinter |
| Connexion / inscription | Back-office de gestion du contenu |
| Boucle de quiz + score | Images des panneaux |
| Interface console Textual | Sauvegarde de session JSON, explications de réponses |

Point d'entrée du MVP : [`main.py`](https://github.com/oumou004/ProjetDEV-II-S2/blob/main/main.py) → [`app.py`](https://github.com/oumou004/ProjetDEV-II-S2/blob/main/app.py)

### 3.4 Interface console (+++)

Interface en ligne de commande construite avec **Textual**, lancée par :

```bash
python main.py
```

- [`app.py`](https://github.com/oumou004/ProjetDEV-II-S2/blob/main/app.py) — la classe `QuizApp` enregistre les écrans et monte le menu
- [`screens/menu.py`](https://github.com/oumou004/ProjetDEV-II-S2/blob/main/screens/menu.py) — menu d'accueil
- [`screens/login.py`](https://github.com/oumou004/ProjetDEV-II-S2/blob/main/screens/login.py) — connexion / inscription
- [`screens/quiz.py`](https://github.com/oumou004/ProjetDEV-II-S2/blob/main/screens/quiz.py) — déroulement du quiz
- [`screens/setting.py`](https://github.com/oumou004/ProjetDEV-II-S2/blob/main/screens/setting.py) — gestion du contenu

Navigation entièrement au clavier, écrans documentés, messages d'erreur affichés à l'utilisateur en clair (identifiants invalides, champ vide, sujet inexistant…).

### 3.5 Cohérence (+)

Chaque classe du diagramme de classes correspond à un fichier de [`classes/`](https://github.com/oumou004/ProjetDEV-II-S2/tree/main/classes) :

| Classe du diagramme | Fichier | Rôle |
|---|---|---|
| `User` | [`classes/user.py`](https://github.com/oumou004/ProjetDEV-II-S2/blob/main/classes/user.py) | Inscription, authentification |
| `Session` | [`classes/session.py`](https://github.com/oumou004/ProjetDEV-II-S2/blob/main/classes/session.py) | Utilisateur connecté, persistance JSON |
| `Quiz` | [`classes/quiz.py`](https://github.com/oumou004/ProjetDEV-II-S2/blob/main/classes/quiz.py) | Tirage des questions, correction, score |
| `Game` | [`classes/game.py`](https://github.com/oumou004/ProjetDEV-II-S2/blob/main/classes/game.py) | Paramètres et déroulement d'une partie |
| `Question` | [`classes/question.py`](https://github.com/oumou004/ProjetDEV-II-S2/blob/main/classes/question.py) | CRUD des questions |
| `Answer` | [`classes/answer.py`](https://github.com/oumou004/ProjetDEV-II-S2/blob/main/classes/answer.py) | CRUD des propositions et explications |
| `Subject` | [`classes/subject.py`](https://github.com/oumou004/ProjetDEV-II-S2/blob/main/classes/subject.py) | Matières (catégories de panneaux) |
| `Status` | [`classes/status.py`](https://github.com/oumou004/ProjetDEV-II-S2/blob/main/classes/status.py) | Niveau de maîtrise d'une question |
| `DatabaseManager` | [`classes/database_manager.py`](https://github.com/oumou004/ProjetDEV-II-S2/blob/main/classes/database_manager.py) | Connexion SQLite, transactions |

Les relations du diagramme se retrouvent dans le code : `Quiz` compose `Question` et `Answer`, `Session` compose `User`, et toutes les classes de données héritent du comportement d'accès fourni par `DatabaseManager`.

### 3.6 Interface GUI (+++)

Interface graphique **Tkinter**, lancée par :

```bash
python gui.py
```

- [`gui.py`](https://github.com/oumou004/ProjetDEV-II-S2/blob/main/gui.py) — fenêtre principale `App`, thème global, routage entre les pages
- [`views/login.py`](https://github.com/oumou004/ProjetDEV-II-S2/blob/main/views/login.py) — formulaire de connexion / inscription avec validation
- [`views/menu.py`](https://github.com/oumou004/ProjetDEV-II-S2/blob/main/views/menu.py) — menu principal
- [`views/quiz.py`](https://github.com/oumou004/ProjetDEV-II-S2/blob/main/views/quiz.py) — quiz avec affichage de l'image du panneau
- [`views/setting.py`](https://github.com/oumou004/ProjetDEV-II-S2/blob/main/views/setting.py) — gestion du contenu

Ergonomie : mise en page par zones (`Frame`) et par `pack`, thème `ttk` « clam » personnalisé, fenêtre 900×600, police et couleurs cohérentes sur toute l'application, listes déroulantes pour les choix, messages d'erreur affichés sous le champ concerné. **Les deux interfaces appellent exactement le même code métier** — aucune logique n'est dupliquée entre `screens/` et `views/`.

### 3.7 Fichiers (++)

Trois types de manipulation de fichiers :

1. **JSON** — la session utilisateur est écrite et relue dans `data/session.json` (`json.load` / `json.dump`, encodage UTF-8, création du dossier parent si absent) : [`classes/session.py`](https://github.com/oumou004/ProjetDEV-II-S2/blob/main/classes/session.py)
2. **Base de données SQLite** — `database.db`, chemin résolu avec `pathlib.Path` relativement à la racine du projet, connexion encapsulée dans un gestionnaire de contexte (`__enter__` / `__exit__`) : [`classes/database_manager.py`](https://github.com/oumou004/ProjetDEV-II-S2/blob/main/classes/database_manager.py)
3. **Images** — les visuels des panneaux sont chargés depuis le disque avec `PIL.Image.open` au moment de l'affichage de la question : [`views/quiz.py`](https://github.com/oumou004/ProjetDEV-II-S2/blob/main/views/quiz.py)

### 3.8 Qualité (+++)

- **Transactions sûres** : le décorateur `@transactional` valide la transaction en cas de succès et fait un `rollback` à la moindre exception — aucune insertion partielle ne peut rester en base.
- **Gestion de contexte** : `with DatabaseManager() as db:` garantit la fermeture de la connexion, même en cas d'erreur.
- **Erreurs typées** : les erreurs SQLite brutes sont converties en `DatabaseError` / `TransactionError`, et les erreurs d'authentification en `AuthenticationError` / `UserNotFoundError`. Les interfaces attrapent ces exceptions et affichent un message clair au lieu de planter.
- **Règles métier vérifiées** : une question a exactement 3 propositions dont exactement 1 correcte ; toute autre combinaison est refusée (et c'est testé).
- **Validation des entrées** : champs vides, doublons de nom d'utilisateur et identifiants inexistants sont contrôlés avant d'atteindre la base.
- **Requêtes paramétrées** (`?`) partout : pas de concaténation de chaînes SQL, donc pas d'injection SQL possible.

---

## 4. Valider le code produit

### 4.1 Testing (++)

**Politique de tests.** Nous testons en priorité la couche métier et l'accès aux données, c'est-à-dire ce qui peut corrompre les données de l'utilisateur. Chaque test vérifie deux spécifications : les données d'entrée et leurs types attendus, puis le résultat attendu, **y compris la réaction en cas de valeur invalide**. Les tests créent leurs propres données temporaires et les suppriment à la fin, afin de ne jamais altérer les données permanentes de l'application. Les dépendances externes sont remplacées par des `Mock` quand la base n'est pas le sujet du test.

**Tests écrits** — 7 tests unitaires avec `unittest` :

| Fichier | Tests |
|---|---|
| [`classes/test/test_answer.py`](https://github.com/oumou004/ProjetDEV-II-S2/blob/main/classes/test/test_answer.py) | `test_add_three_answers_with_one_correct_answer`, `test_reject_answers_when_the_number_of_propositions_is_invalid`, `test_reject_answers_when_there_is_not_exactly_one_correct_answer`, `test_edit_and_delete_answer` |
| [`classes/test/test_subject.py`](https://github.com/oumou004/ProjetDEV-II-S2/blob/main/classes/test/test_subject.py) | `test_add_find_and_remove_subject`, `test_edit_subject`, `test_reject_edit_of_unknown_subject` |
| [`tests/test_question.py`](https://github.com/oumou004/ProjetDEV-II-S2/blob/main/tests/test_question.py) | `test_add_question` |
| [`tests/test_quiz.py`](https://github.com/oumou004/ProjetDEV-II-S2/blob/main/tests/test_quiz.py) | `test_user_answer_correcte` (avec `Mock`) |

Les spécifications détaillées de chaque test (entrées, types, données acceptées, données refusées et réaction attendue) sont documentées dans le [README du dépôt](https://github.com/oumou004/ProjetDEV-II-S2/blob/main/README.md#spécifications-des-tests-unitaires).

**Exécuter les tests :**

```bash
python -m unittest discover -s classes/test -p "test_*.py"
python -m unittest discover -s tests -p "test_*.py"
```

**Code coverage :**

```bash
pip install coverage
coverage run -m unittest discover -s classes/test -p "test_*.py"
coverage report -m
coverage html   # rapport détaillé dans htmlcov/index.html
```

> Couverture mesurée : **…​ %** sur le paquet `classes/` — *(à compléter avec le chiffre obtenu)*.
> Les interfaces (`screens/`, `views/`, `gui.py`) ne sont pas couvertes par des tests automatisés ; elles ont été validées par des tests manuels de bout en bout.

**Ce qui reste à couvrir** (identifié et assumé) : la suppression d'une réponse ou d'un sujet inexistant, et la validation de type sur les noms de sujets.

---

## 5. Comprendre et participer à l'organisation d'un projet informatique

### 5.1 Projet (++)

| Étape | Réalisé | Ce que nous avons fait | Ce que nous n'avons pas fait |
|---|:---:|---|---|
| **Analyse** | ✅ | Choix du sujet (entraînement au code de la route), identification des utilisateurs et des besoins, rédaction des fonctionnalités attendues, collecte des panneaux officiels et de leurs catégories | Pas d'entretien avec de vrais utilisateurs finaux ni de cahier des charges formel signé |
| **Planning** | ✅ | Répartition des tâches entre les membres du groupe et suivi via Git — voir [`documentation/FeuVert_Repartition_Git.pdf`](https://github.com/oumou004/ProjetDEV-II-S2/blob/main/documentation/FeuVert_Repartition_Git.pdf) | Pas de diagramme de Gantt ni d'estimation chiffrée des délais par tâche |
| **Design** | ✅ | Diagramme de classes, modèle de la base de données (utilisateurs, sujets, questions, réponses, statuts), maquette des écrans et choix de l'identité visuelle | Pas de maquettes haute-fidélité ni de diagrammes de séquence |
| **Développement** | ✅ | MVP console, puis couche métier complète (`classes/`), puis les deux interfaces (`screens/` et `views/`), avec Git et des branches pour le travail en parallèle | Pas d'intégration continue (GitHub Actions) ni de revue de code formalisée par pull request |
| **Testing** | ✅ | 7 tests unitaires `unittest`, spécifications écrites pour chaque test, tests manuels des deux interfaces, mesure de couverture | Pas de tests d'intégration automatisés ni de tests d'interface ; couverture partielle (voir 4.1) |
| **Déploiement** | ⚠️ | Code publié sur GitHub, installation documentée (`python main.py` / `python gui.py`), dépendances identifiées, `.gitignore` évitant de versionner la base et l'environnement | Pas de `requirements.txt` figé, pas d'exécutable packagé (PyInstaller) ni de release GitHub versionnée |
| **Maintenance** | ⚠️ | Correction des bugs remontés pendant le développement, code structuré pour être repris (métier séparé de l'affichage, docstrings) | Pas de suivi des bugs via les *Issues* GitHub, pas de journal des versions (CHANGELOG) |
| **Évaluation** | ✅ | Relecture du code au regard de la grille, bilan des points forts et des manques ci-dessus, présentation du projet — voir [`documentation/FeuVert_Presentation.pptx`](https://github.com/oumou004/ProjetDEV-II-S2/blob/main/documentation/FeuVert_Presentation.pptx) | Pas de retour d'utilisateurs externes ni de mesure de satisfaction |

---

*Dernière mise à jour : 24 août 2026*
