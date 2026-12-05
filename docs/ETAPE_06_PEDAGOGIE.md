# Fusion, construction des versions A/B et réservation du test — Étape 6

Cette étape rassemble les sources nettoyées, prépare X/y et fixe une seule séparation de référence pour les deux versions expérimentales. Elle n'ajuste aucun imputeur, scaler, sélection de variables ou modèle. Les sources sont identiques aux fichiers des étapes précédentes, vérifiées par SHA-256.

## 1. Exécution et fichiers

Depuis la racine du projet :

```powershell
.\.venv\Scripts\python.exe -m notebook notebooks/04_Fusion_Datasets.ipynb
```

Choisir **Python (HumanForYou)**, redémarrer le kernel et exécuter dans l'ordre. `python src/verify_merging.py`, avec le Python du venv, exécute le notebook dans un noyau neuf et la suite complète de tests. La réexécution conserve les affectations existantes : elle ne remet pas le test en jeu.

```text
data/processed/
├── humanforyou_merged.csv       Consolidé de traçabilité, pas entrée de la future EDA
├── feature_sets.json           Colonnes et types des ensembles A/B
├── split_assignments.csv       Identifiants, groupes et partition, local
├── split_manifest.json         Politique et empreintes figées, local
├── development/
│   ├── X_A.csv                 27 caractéristiques
│   ├── X_B.csv                 38 caractéristiques
│   ├── y.csv                   Cible 0/1 séparée
│   └── ids_and_groups.csv      Contrôles, jamais des prédicteurs
└── final_test/
    ├── X_A.csv
    ├── X_B.csv
    ├── y.csv
    ├── ids_and_groups.csv
    └── README.md               Consignes de réservation
```

Tout ce dossier reste exclu de Git, de même que les contrôles individuels de `results/metrics/fusion/`. Les rapports publiables ne contiennent que des bilans et des exemples issus du développement. Les comptes de classe servent à contrôler la stratification, pas à sélectionner un modèle.

## 2. Comprendre les quatre jointures

Une jointure associe des lignes portant la même clé. Les quatre sources annuelles utilisent `employee_id` de type chaîne. L'identifiant détermine l'appariement ; l'ordre physique des lignes ne doit jouer aucun rôle.

| Jointure | Fonctionnement | Conséquence concrète |
|---|---|---|
| INNER | Intersection des clés | Une personne sans enquête serait retirée du dataset, même si les RH et sa cible sont disponibles |
| LEFT | Toutes les clés de gauche et leurs informations correspondantes | Avec les RH à gauche, conserve la cohorte à prédire ; une source absente produit des valeurs inconnues dans les colonnes ajoutées |
| RIGHT | Toutes les clés de droite | Avec une enquête à droite, pourrait ajouter une personne sans cible RH ; aucune cible ne doit être inventée |
| FULL OUTER | Union des clés | Détecte les personnes propres à chaque source ; adapté à l'audit, puis décision explicite sur la cohorte |

Dans les sources complètes actuelles, les ensembles de clés concordent ; les quatre modes donneraient donc les mêmes personnes. Pour comprendre leurs différences, le notebook utilise des **sous-ensembles réels de développement** : deux personnes à gauche, les deux dernières de trois personnes à droite. Les absences de cet exemple sont dues au sous-échantillonnage pédagogique, pas à un défaut réel des sources.

`indicator=True` ou un nom d'indicateur produit `left_only`, `right_only`, `both`. Une valeur manquante de satisfaction dans une ligne `both` reste une non-réponse, pas une absence d'appariement. Le nombre de correspondances manquantes et le nombre de cellules NA répondent à deux questions différentes.

## 3. Cardinalité : pourquoi compter avant de joindre

**One-to-One** : une seule ligne pour une clé de chaque côté. C'est le cas des quatre tables annuelles ; `validate='one_to_one'` impose cette propriété. Une clé répétée provoquerait une erreur plutôt que de multiplier les lignes sans avertissement.

**One-to-Many** : une ligne RH correspond à plusieurs lignes journalières de badgeage. Joindre directement les RH aux 261 dates répéterait la cible du salarié jusqu'à 261 fois et changerait l'unité d'observation. L'étape 5 a agrégé les journées avant cette fusion annuelle.

**Many-to-Many** : plusieurs entrées et plusieurs sorties pour la même personne, si la date n'est pas utilisée, donnent toutes les combinaisons entre dates. Ce risque a été évité à l'étape 5 par la clé personne+date. Une jointure n'est pas un alignement de lignes ni une concaténation horizontale d'index supposés identiques.

La taille attendue doit être contrôlée même après utilisation de `validate` : identité des clés, conservation de la cible et contenu réel doivent aussi être vérifiés.

## 4. Audit des clés réellement effectué

Les quatre tables ont 4 410 identifiants de type `string`, tous renseignés, non vides et uniques. Six jointures externes comparent toutes les paires de sources : leurs ensembles sont identiques, avec 4 410 `both` et zéro clé propre à un seul côté.

Les fichiers locaux `audit_cles.csv`, `audit_correspondances.csv` et `identifiants_non_apparies.csv` enregistrent ces résultats. Le dernier possède un en-tête et zéro cas réel ; aucun défaut de correspondance n'a été inventé. Deux sources de même taille pourraient en général contenir des clés différentes, d'où ces comparaisons explicites.

Le lecteur utilise les schémas du nettoyage et des badgeages pour restaurer les types ; il n'impute pas. Les clés sont explicitement des chaînes, même si leur contenu ressemble à un entier. Les empreintes des quatre CSV d'entrée sont vérifiées par rapport à leurs manifestes ; les originaux sont aussi contrôlés.

## 5. Fusion principale et contrôle des valeurs

La référence est `general_data.csv` nettoyé : 4 410 lignes et 24 colonnes. Le premier LEFT JOIN ajoute les deux colonnes manager : 26 colonnes. Le second ajoute trois scores d'enquête : 29. Le troisième ajoute les onze indicateurs de badgeage : 40. À chaque étape, on garde 4 410 lignes et 4 410 identifiants uniques, sans correspondance manquante.

Le code refuse une collision de nom hors clé, au lieu d'accepter des suffixes `_x`/`_y` dont le sens serait incertain. Il compare la cible et les identifiants avant/après cellule par cellule, dans l'ordre de la référence. Les NA existants restent tels quels.

Pour trois salariés **du développement**, chaque valeur fusionnée est confrontée à sa source : RH, manager, enquête et badgeage. Ce contrôle porte sur l'ensemble des cellules de ces exemples, pas sur la simple apparence des cinq premières lignes. Le tableau de réconciliation reste local et l'aperçu du notebook ne concerne aucune personne du test.

Le consolidé complet est sauvegardé dans `data/processed/humanforyou_merged.csv` avec la cible textuelle d'origine, à des fins de traçabilité. Sa présence n'autorise pas à reprendre une EDA globale après réservation du test. La cible numérique des expériences est séparée dans les fichiers `y.csv`.

## 6. Préparer A, B, X, y et les identifiants

**A** contient 27 variables RH, manager et satisfaction, sans identifiant ni cible. **B** contient les mêmes 27, plus les onze indicateurs de badgeage, soit 38. Il n'y a pas de filtre de salariés propre à l'une des versions. Une cellule manquante n'entraîne pas une exclusion qui changerait leur population de comparaison.

`encode_target()` vérifie que toutes les réponses sont renseignées et appartiennent exactement à No/Yes, puis applique No→0 et Yes→1. Une réponse inconnue déclenche un blocage ; elle ne devient pas zéro. Le stockage `Int8` conserve ce petit code entier sans créer d'échelle continue de réponse.

`employee_id`, `group_id` et `partition` restent des contrôles et ne sont jamais dans X. Les lignes de X_A, X_B, y et ids_and_groups correspondent par position ; elles sont exportées avec le même masque et protégées par des empreintes. Si un futur code mélangeait séparément l'ordre des fichiers, il casserait cet alignement ; conserver les contrôles et ne jamais trier les matrices isolément.

Les constantes et les variables personnelles sont présentes dans les exports de préparation pour conserver la traçabilité. Cela n'est ni une sélection finale de prédicteurs, ni une décision d'utiliser genre, âge ou statut matrimonial sans réflexion éthique. Les décisions d'inclusion, de redondance, d'encodage et de prétraitement se feront sur le développement.

## 7. Chronologie : ce qui est vérifié et ce qui reste déclaré

Les deux fichiers de badgeage sont parcourus : en-têtes et timestamps correspondent à 2015, aucun timestamp non convertible ou hors année n'est relevé. Les indicateurs annuels découlent de ces données et du seuil descriptif fixé sans cible.

Les évaluations sont datées de février 2015 et les réponses de satisfaction de juin 2015 selon le sujet. Les données RH sont décrites comme une photographie de 2015, mais ne possèdent pas d'horodatage de disponibilité propre à chaque champ. Aucune variable explicitement postérieure à 2015 ne sert de prédicteur ; néanmoins, le code ne peut pas certifier indépendamment que l'extraction RH n'a jamais été mise à jour après un départ. Cette limite figure dans le registre de provenance temporelle des 38 prédicteurs.

Les sources n'indiquent pas les dates exactes des départs de 2016 : la cible reste celle annoncée par CESI. Ce projet ne constitue donc pas une validation sur une cohorte future observée ni une démonstration causale.

## 8. Choisir le découpage : pourquoi stratifier les groupes

Le split de référence est 80/20 stratifié : maintenir approximativement la proportion de départs dans chaque ensemble tout en réservant une partie à l'évaluation finale. Un tirage stratifié **par lignes** serait pourtant inadapté ici : des copies de profils synthétiques pourraient se répartir entre apprentissage et test et permettre une mémorisation.

On reprend le noyau des **22 caractéristiques intégralement renseignées déjà fixé durant l'audit**. On ne choisit pas un nouveau noyau en regardant les performances. Ni identifiant, ni cible, ni badgeages, ni imputation ne participent à la signature de groupe. Une sérialisation ordonnée et un SHA-256 donnent des identifiants stables. La partition de profils obtenue est comparée à celle de l'audit : chaque ancien groupe correspond à exactement un nouveau groupe et réciproquement.

Les 1 470 groupes contiennent tous trois personnes. La cible est contrôlée **après formation** : aucune contradiction interne. Un groupe contradictoire entraînerait une révision de la méthode, pas sa division selon y. La stratification utilise ensuite un seul label par groupe avec `train_test_split`, `test_size=0.20`, `random_state=42`, `stratify=labels_groupes`.

Comme tous les groupes ont la même taille, 20 % des groupes font exactement 20 % des salariés. Pour des groupes inégaux, cette équivalence ne serait pas garantie ; le code bloque dans cette situation, au lieu de prétendre respecter exactement 80/20. La méthode actuelle est adaptée aux groupes effectivement audités.

| Ensemble | Salariés | Groupes | No / 0 | Yes / 1 | Taux de départ, contrôle de stratification |
|---|---:|---:|---:|---:|---:|
| Développement | 3 528 | 1 176 | 2 958 | 570 | 16,1565 % |
| Test final | 882 | 294 | 741 | 141 | 15,9864 % |

La stratification est approximative parce que les groupes sont indivisibles ; on ne peut pas attribuer 47,4 groupes positifs au test. Ces comptes ne sont pas des performances et ne servent pas à choisir un algorithme. Aucune recherche de graines n'a été effectuée. A et B réutilisent exactement ces mêmes affectations, y compris dans leurs fichiers d'identifiants.

## 9. Verrouiller les données et charger uniquement le développement

`split_assignments.csv` enregistre chaque personne, son groupe et sa partition. `split_manifest.json` fixe la graine, la fraction, la stratégie, les colonnes de signature, le fingerprint du consolidé et les empreintes des exports. Un changement de politique ou de données bloque le traitement plutôt que de choisir un nouveau test. Une réexécution charge les affectations, sans rappeler le tirage.

`locked_csv()` crée un fichier la première fois et compare ensuite ses octets ; il n'écrase jamais une version figée différente. Les empreintes détectent aussi les modifications ou fichiers manquants avant réutilisation. Les tests démontrent que le tirage n'est pas relancé même lorsque la fonction de tirage est remplacée par une fonction qui échouerait.

Pour l'EDA et le futur prétraitement :

```python
from merge_datasets import load_development
X_A, X_B, y, controls = load_development(ROOT)
```

Cette fonction ne lit aucun fichier de `final_test/`. Les contrôles fournissent l'identifiant et le groupe pour les plis de validation ; ils ne sont pas ajoutés aux prédicteurs. Le prochain notebook devra repartir de ce point d'entrée, pas du consolidé complet. Les anciens notebooks globaux sont des traces historiques : ne pas les réutiliser comme EDA guidant les modèles après réservation.

La protection est méthodologique, appuyée par des contrôles d'intégrité et l'exclusion Git, pas une prétendue impossibilité d'ouvrir les fichiers sur le PC. Le test reste réservé pour évaluer une seule procédure figée après sélection : ni variables, ni imputations, ni standardisation, ni algorithme, ni hyperparamètres, ni seuil ne seront ajustés dessus.

Les étapes précédentes ont déjà audité et exploré le jeu globalement, et certaines sorties ont été publiées. Il est impossible d'affirmer rétroactivement que le test a été totalement aveugle depuis le début. Les groupes sont disjoints et l'isolement commence maintenant ; l'absence de recouvrement ne prouve pas une indépendance statistique universelle des données générées.

## 10. Code, bloc par bloc

| Fonction | Instructions essentielles | Objectif et limite |
|---|---|---|
| `validate_key` | contrôle de type, `isna`, vide, `duplicated` | Refuser une clé ambiguë avant jointure, y compris les clés nulles qui pourraient se rapprocher dans pandas |
| `left_join_checked` | `merge(how='left', validate='one_to_one', indicator=...)` | Conserver la cohorte ; contrôler ordre, taille et cible ; refuser les collisions |
| `encode_target` | `isin`, `map`, `astype('Int8')` | Mapping strict sans réponse inconnue inventée |
| `create_groups` | sélection fixe, sérialisation, SHA-256 | Groupe sans cible ni clé ; aucune imputation entre copies |
| `split_groups` | label et taille par groupe, split stratifié | Garder chaque groupe indivisible ; vérifier les hypothèses actuelles |
| `freeze_assignments` | politique, fingerprints, relecture des affectations | Réutiliser les mêmes partitions, bloquer les changements silencieux |
| `locked_csv` | écriture binaire initiale, comparaison ultérieure | Conserver exactement les exports figés ; CSV de NA explicite et fins de ligne stables |
| `DatasetMerging` | manifestes, correspondances, LEFT successifs, chronologie, exports | Orchestration sans modèle ni transformation statistique apprise |
| `load_development` | quatre fichiers development seulement, hashes et types | Point d'entrée des futures analyses sans lecture du test |
| `verify_merging` | noyau neuf, tests et snapshots avant/après | Vérifier que la réexécution ne change pas les sources ni le test existant |

`isin()` vérifie l'appartenance à un ensemble ; `isdisjoint()` vérifie qu'aucun élément n'est commun. `assert_series_equal()` compare les clés/cibles réellement conservées ; `assert_frame_equal()` vérifie notamment que X_A égale exactement la partie commune de X_B. Le paramètre `sort=False` de merge garde l'ordre de référence, qui est en plus contrôlé explicitement.

## 11. Tests, erreur rencontrée et contrôles réels

Les 13 nouveaux cas couvrent cible inconnue, jointure sur sources réordonnées et correspondance manquante, clés dupliquées/nulles/vides, collision de noms, groupe sans cible/ID, séparation reproductible et disjointe, contradiction de cible dans un groupe, refus d'écraser un export, réutilisation sans nouveau tirage, changement de graine/dataset bloqué et chargement de développement sans lecture du test.

La première exécution a rencontré une erreur Python : une colonne d'agrégat nommée `nunique` était appelée par notation point, ce qui désignait la méthode pandas et non la colonne. L'accès a été corrigé en `labels['nunique']`. L'erreur est survenue avant le premier tirage et avant la création des affectations : aucune graine ni partition n'a été changée en fonction d'un résultat. Les avertissements Windows de lancement Jupyter/ZeroMQ restent ceux déjà connus.

Résultat réel : **7 cellules de code exécutées sans erreur**, **58 tests réussis**, sources brutes et intermédiaires inchangées, affectations et exports existants inchangés après réexécution. Les contrôles d'intégrité peuvent lire des octets et comptes de constitution du test ; ils n'effectuent ni analyse des caractéristiques du test ni comparaison de modèles.

## 12. Questions du jury

- **Pourquoi choisir LEFT plutôt qu'INNER ?** La cohorte RH et sa cible sont la référence ; un manque d'enquête ne doit pas exclure une personne automatiquement.
- **Comment éviter de joindre selon l'ordre ?** Clé explicite, cardinalité validée et test avec la source volontairement réordonnée.
- **Pourquoi deux populations expérimentales ?** Ce sont deux ensembles de colonnes, pas deux populations : mêmes salariés, mêmes y, groupes et partitions ; seule l'information de badgeage diffère.
- **Pourquoi la stratification ne crée-t-elle pas les groupes ?** Les signatures sont calculées sans y. La cible sert ensuite à équilibrer l'affectation de groupes déjà définis.
- **882 salariés de test sont-ils 882 profils indépendants ?** Ils correspondent à 294 groupes de profils ; les répétitions et l'origine générée limitent l'interprétation de l'effectif.
- **Le test est-il totalement aveugle ?** Non depuis l'origine : des analyses globales ont précédé sa réservation. Il est désormais isolé pour éviter une nouvelle contamination par la sélection.
- **Pourquoi ne pas calculer la médiane maintenant ?** L'imputation sera ajustée seulement sur les partitions d'apprentissage de développement ; aucun paramètre de remplissage n'est appris sur le consolidé.
- **Que faire ensuite ?** EDA guidant les choix uniquement sur développement, puis pipeline et validation par groupes selon les prochaines instructions. Pas de modèle dans cette étape.

Les références officielles de jointures et séparation sont annotées dans la bibliographie du projet. Aucun nouveau logiciel n'a été installé.
