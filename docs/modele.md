# Documentation du modèle

## Objectif

Le modèle estime la probabilité qu'un employé de TechNova Partners quitte l'entreprise. Les employés dont la probabilité dépasse le seuil de décision sont signalés aux RH pour un entretien. Le modèle sert à repérer les situations à risque : il montre des associations dans les données, pas des causes prouvées.

## Données

- 1 470 employés, issus de trois fichiers : SIRH, évaluations annuelles et sondage interne, joints sur l'identifiant de l'employé.
- 237 départs, soit 16 % : les classes sont déséquilibrées, l'accuracy n'est donc pas une bonne mesure.
- Nettoyage : suppression des colonnes constantes, correction des fautes de frappe, conversion du pourcentage d'augmentation en nombre.

## Variables

37 variables, calculées par `preparer_features` dans `app/preparation.py` :

- les données RH (revenu, ancienneté, expériences, satisfactions, évaluations, heures supplémentaires, formations, distance, niveau d'éducation, déplacements, participation au PEE, promotion) ;
- 4 variables créées : part de la carrière passée dans l'entreprise, part de l'ancienneté passée dans le poste actuel, nombre de satisfactions faibles (note de 1), durée moyenne passée chez chaque employeur ;
- le poste et le domaine d'études, encodés en colonnes 0/1.

Variables retirées :

- l'identifiant ;
- les variables redondantes (département, niveau hiérarchique, années dans le poste et sous le responsable actuel), trop corrélées à d'autres ;
- le genre, l'âge et le statut marital : ce ne sont pas des leviers d'action pour les RH, et les retirer ne réduit presque pas les performances.

## Algorithme

CatBoost avec pondération des classes (`auto_class_weights="Balanced"`), pour compenser le faible nombre de départs. Les hyperparamètres ont été choisis par une recherche aléatoire (25 combinaisons, validation croisée à 5 plis, critère : aire sous la courbe précision-rappel). Ils sont fixés dans `scripts/train.py` : profondeur 2, 761 itérations, `learning_rate` 0,025.

## Seuil de décision

Le seuil est fixé à 0,36. C'est celui qui maximise le score F2 sur les prédictions hors échantillon du jeu d'apprentissage : le F2 donne deux fois plus de poids au rappel qu'à la précision, car manquer un départ coûte plus cher qu'un entretien inutile. Le seuil n'est jamais choisi sur le jeu de test.

## Performances

Évaluation sur le jeu de test (294 employés, dont 47 départs), jamais utilisé pendant l'entraînement :

- rappel : 0,79 (37 départs détectés sur 47) ;
- précision : 0,32 (environ un employé signalé sur trois part réellement) ;
- aire sous la courbe précision-rappel : 0,54 (0,16 pour un modèle au hasard).

Ces résultats sont enregistrés dans `models/model_info.json` avec la version du modèle, sa date d'entraînement, son seuil et la liste de ses colonnes.

## Limites

- Les données sont une photographie à un instant donné : le modèle montre des associations, pas des causes.
- Le jeu de test est petit (47 départs) : un départ de plus ou de moins détecté fait varier le rappel d'environ 2 points.
- Avec ce seuil, 39 % des employés sont signalés : les RH doivent pouvoir mener ces entretiens. Un seuil plus élevé réduit le nombre d'alertes mais laisse passer plus de départs.

## Suivi en production

Chaque appel à `/predict` est enregistré dans la table `predictions` (données envoyées, probabilité, résultat, seuil, version du modèle). Le script `scripts/requetes.py` permet de suivre le nombre de prédictions, la part d'employés signalés et la probabilité moyenne. Une évolution forte de ces indicateurs peut signaler que les nouveaux employés ne ressemblent plus à ceux de l'entraînement.

## Protocole de mise à jour

Les nouveaux employés sont ajoutés dans la base avec la route `POST /employes`, sans réentraîner le modèle. Le modèle est mis à jour une fois par trimestre, ou plus tôt si au moins 200 nouveaux employés dont on connaît l'issue (partis ou restés) ont été ajoutés :

1. Créer une branche `feature/mise-a-jour-modele`.
2. Augmenter `VERSION_MODELE` dans `scripts/train.py` (par exemple 1.0.0 vers 1.1.0).
3. Réentraîner à partir de la base, avec les mêmes hyperparamètres : `uv run python -m scripts.train --base`.
4. Comparer les nouveaux résultats aux anciens : `git diff models/model_info.json`.
5. Si le rappel et l'aire sous la courbe précision-rappel sont au moins aussi bons, lancer les tests, puis committer le nouveau modèle et ouvrir une pull request. Sinon, garder le modèle en place (`git restore models`).
6. Après la fusion, poser un tag (par exemple `v1.1.0`) : le pipeline déploie la nouvelle version en production après validation.

La version du modèle étant enregistrée avec chaque prédiction, on sait toujours quel modèle a produit quel résultat.

Remarque : le jeu de test change quand les données s'enrichissent, la comparaison entre deux versions reste donc indicative.