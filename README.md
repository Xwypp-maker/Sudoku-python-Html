# Sudoku : du premier clic à la victoire

Projet de l'atelier professionnel, réalisé en binôme par **Yakoshi** et **Xwypp**

Le projet propose le même jeu de Sudoku en **deux versions** :

| Version | Technologie | Fichier |
|---|---|---|
| Application de bureau | Python + Tkinter | `sudoku_tkinter_commente.py` |
| Page web | HTML + CSS + Python dans le navigateur (PyScript) | `Sudoku.html` |

Le joueur remplit une grille 9 × 9 (blocs de 3 × 3) en choisissant un chiffre, puis en cliquant sur une case vide. Le jeu propose trois niveaux de difficulté, des vies, des indices et des sons.

---

## Démarrage rapide

### Version Tkinter

1. Installer **Python 3.9 ou plus récent** (Tkinter est fourni avec Python sous Windows et macOS).
   Sous Linux : `sudo apt install python3-tk`.
2. Placer le fichier dans un dossier, puis lancer :

```bash
python sudoku_tkinter_commente.py
```

Au premier lancement, le programme crée tout seul :
- un dossier `sons/` contenant les effets sonores (fichiers WAV générés par le code) ;
- un fichier `solutions_utilisees.txt` qui mémorise les grilles déjà jouées.

> Les sons ne fonctionnent que sous **Windows** (module `winsound`). Sur les autres systèmes, le jeu fonctionne sans son.

### Version web

1. Ouvrir `Sudoku.html` dans un navigateur récent (double-clic).
2. Attendre quelques secondes au premier chargement : PyScript doit se télécharger.

> Une **connexion Internet est nécessaire**, car PyScript est chargé depuis `pyscript.net`.

---

## Comment jouer

1. Sur l'accueil, cliquer sur le bouton de difficulté pour changer de niveau, puis sur **Jouer**.
2. Lire les règles, cocher « J'ai lu et compris les règles », puis **Continuer**.
3. Choisir un chiffre de 1 à 9 (sur la version web, on peut aussi appuyer sur la touche du clavier).
4. Cliquer sur une case vide :
   - **bonne réponse** : le chiffre apparaît en vert et la case est verrouillée ;
   - **mauvaise réponse** : la case reste vide et le joueur perd une vie.
5. Le bouton **Indice** remplit une case au hasard avec le bon chiffre (affiché en bleu).
6. La partie est **gagnée** quand toutes les cases vides sont remplies, **perdue** à zéro vie.
7. L'écran de fin permet de choisir la difficulté suivante, de rejouer ou de revenir au menu.

### Règles du Sudoku

Chaque chiffre de 1 à 9 doit apparaître **une seule fois** par ligne, par colonne et par bloc de 3 × 3. Les chiffres présents au départ ne sont pas modifiables.

### Niveaux de difficulté

| Niveau | Cases masquées | Vies | Indices |
|---|---|---|---|
| Facile | 30 | 10 | 9 |
| Moyen | 40 | 5 | 6 |
| Difficile | 51 | 3 | 3 |

Les indices se bloquent quand il reste autant de cases vides que d'indices : le joueur doit alors finir lui-même.

---

## Comment ça marche

1. **Préparer** : une grille complète valide est mélangée (chiffres renommés, lignes, colonnes et bandes permutées) pour obtenir une nouvelle solution à chaque partie. Puis des cases sont masquées au hasard selon le niveau.
2. **Interagir** : le joueur sélectionne un chiffre, puis clique sur une case vide.
3. **Vérifier** : le chiffre choisi est comparé à la solution mémorisée. Une erreur retire une vie, une bonne réponse remplit et verrouille la case.

Le programme est organisé en quatre écrans : **accueil**, **règles**, **jeu**, **fin**.

---

## Contenu du dossier

```
.
├── sudoku_tkinter_commente.py   # version Tkinter (commentée)
├── Sudoku.html                  # version web (HTML, CSS, Python/PyScript)
├── solutions_utilisees.txt      # historique des grilles générées (créé par le programme)
├── sons/                        # effets sonores WAV (créé par le programme, Windows)
├── README.md                    # ce fichier
├── Rapport de tests             # document séparé, avec captures d'écran
└── PROJET_SUDOKU.pptx           # diaporama de présentation
└── Source Utilisé				    # Source d'inspiration pour faire le sudoku
```

---

## Tests

Les tests ont été réalisés par le second membre du binôme, avec des captures d'écran. Les cas vérifiés sont : la navigation entre les écrans, la bonne réponse, la mauvaise réponse, l'indice et la fin de partie. Les résultats obtenus sont détaillés dans le **rapport de tests** (document séparé).

---

## Limites connues

- **Unicité de la solution non vérifiée.** Les cases sont masquées au hasard, sans contrôler que la grille obtenue a une seule solution. Le programme compare chaque réponse à la solution mémorisée : un chiffre logiquement valide mais différent peut donc être refusé et coûter une vie.
- Les sons ne fonctionnent que sous Windows (version Tkinter).
- La version web nécessite une connexion Internet.
- Le fichier `solutions_utilisees.txt` grossit à chaque partie lancée.

---

## Organisation du projet

Aucun planning formel (tableau de tâches) n'a été établi : la communication entre les deux membres a été difficile et les disponibilités en dehors des séances étaient limitées. Le travail s'est réparti de fait :

| Tâche | Réalisée par |
|---|---|
| Code (version Tkinter et version web), recherches | [DÉVELOPPEUR] |
| Tests et captures d'écran | [TESTEUR] |
| Diaporama (présentation du projet, difficultés rencontrées) | [TESTEUR] |

---

## Sources et aide utilisée

**Tutoriel vidéo.** Le principe de base du programme Tkinter (choisir un chiffre dans une barre, cliquer sur une case, comparer avec la solution, afficher le chiffre juste en vert) est inspiré d'un tutoriel YouTube de Sudoku en Tkinter : https://www.youtube.com/watch?v=QBubnJQ94hU

**Ce qui a été ajouté ensuite** : l'écran des règles avec validation, les trois niveaux, les vies, les indices, la génération d'une nouvelle grille à chaque partie par permutations, l'historique des grilles, les sons, l'écran de fin avec choix de la prochaine difficulté, et la version web.

**Intelligence artificielle.** Le code a été écrit par [DÉVELOPPEUR]. Il s'est fait aider par un assistant IA (GitHub Copilot dans Visual Studio Code) pour des coups de main ponctuels : corriger certains bugs (cœurs, alignement de la grille, indices), ajouter le bouton Rejouer et les sons. [DÉVELOPPEUR] a ensuite relu, adapté et testé ces propositions.

**Documentation et références techniques.** Chaque référence correspond à un élément réellement présent dans le code.

*Règles du jeu*
- [Sudoku.com, règles pour débutants](https://sudoku.com/fr/comment-jouer/regles-de-sudoku-pour-les-debutants-complets/) : résumé des règles affiché sur l'écran des règles (version Tkinter).

*Python et Tkinter*
- [Python, les classes](https://docs.python.org/fr/3.14/tutorial/classes.html) : la classe `SudokuApp` et ses attributs (`self.lives`, `self.player_cells`…).
- [Python, `property`](https://docs.python.org/fr/3/library/functions.html#property) : la propriété `difficulty`.
- [Python, module `tkinter`](https://docs.python.org/fr/3.12/library/tkinter.html) et [`tkinter.messagebox`](https://docs.python.org/fr/3/library/tkinter.messagebox.html) : fenêtre, widgets, boîte d'erreur.
- [TkDocs, Basic Widgets](https://tkdocs.com/tutorial/widgets.html) : boutons, case à cocher, variable associée.
- [TkDocs, Grid Geometry Manager](https://tkdocs.com/tutorial/grid.html) : placement des 81 cases avec `grid()`, `sticky`, `padx`, `pady`.
- [Python, module `random`](https://docs.python.org/fr/3/library/random.html) : mélange des chiffres, lignes et colonnes, choix des cases masquées et des indices.
- [Python, module `pathlib`](https://docs.python.org/fr/3/library/pathlib.html) : chemins du dossier `sons/` et de `solutions_utilisees.txt`.
- [Python, modules `wave`](https://docs.python.org/fr/3/library/wave.html), [`struct`](https://docs.python.org/fr/3/library/struct.html) et [`math`](https://docs.python.org/fr/3/library/math.html) : génération des fichiers WAV (sinusoïdes, échantillons 16 bits).
- [Python, module `winsound`](https://docs.python.org/fr/3/library/winsound.html) : lecture des sons sous Windows.

*Web (HTML, CSS, PyScript)*
- [MDN, attributs universels HTML](https://developer.mozilla.org/fr/docs/Web/HTML/Reference/Global_attributes) : `id`, `class`, `hidden`, `data-action`.
- [MDN, attribut `disabled`](https://developer.mozilla.org/fr/docs/Web/HTML/Reference/Attributes/disabled) : bouton « Continuer » désactivé tant que les règles ne sont pas cochées.
- [MDN, `aria-live`](https://developer.mozilla.org/fr/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-live) et [`aria-pressed`](https://developer.mozilla.org/fr/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-pressed) : annonces pour lecteur d'écran, bouton de difficulté sélectionné.
- [MDN, grilles CSS](https://developer.mozilla.org/fr/docs/Web/CSS/Guides/Grid_layout/Basic_concepts) : plateau 9 × 9 avec `repeat(9, 1fr)`.
- [PyScript, événements](https://docs.pyscript.net/2026.1.1/user-guide/events/) : décorateur `@when` qui relie un clic à une fonction Python.


## Auteurs

Yakoshi et Xwypp
