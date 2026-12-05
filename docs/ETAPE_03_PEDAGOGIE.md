# Comprendre l'audit HumanForYou — Étape 3

Ce document accompagne `notebooks/01_Audit_Donnees.ipynb`, le dictionnaire et `RAPPORT_AUDIT.md`. Les chiffres cités sont calculés sur les sources locales ; les tableaux exhaustifs se trouvent dans `results/metrics/audit/`. Les données originales ne sont pas modifiées.

## 1. Ce que l'audit cherche à résoudre

Une analyse peut être techniquement exécutable tout en répondant à la mauvaise question : identifiant traité comme un nombre, score ordinal traité comme une distance, présence confondue avec temps de travail, ou profils clonés partagés entre apprentissage et test. L'audit vérifie donc structure, sens, complétude, correspondance des individus, plausibilité et dépendances.

Ce travail ne décide pas encore comment remplacer les valeurs manquantes ni quelles lignes supprimer. Une transformation de diagnostic en mémoire n'est pas une correction de la source. Le rapport distingue les erreurs de format, les incohérences potentielles, les valeurs atypiques et les ambiguïtés de définition.

## 2. Organisation et reproduction

Depuis la racine du projet, lancer l'interface :

```powershell
.\.venv\Scripts\python.exe -m notebook notebooks/01_Audit_Donnees.ipynb
```

Choisir **Python (HumanForYou)** puis redémarrer et exécuter toutes les cellules. Pour exécuter le même audit sans interface, avec vérifications :

```powershell
.\.venv\Scripts\python.exe src/verify_audit.py
```

La commande complète réexécute les cellules dans un noyau neuf, sauvegarde le notebook avec ses résultats, lance tous les tests et vérifie les fichiers PNG ainsi que les SHA-256 des sources. `src/audit_data.py` peut aussi être exécuté seul pour régénérer les tableaux et figures, sans les sorties du notebook. `src/build_audit_notebook.py` sert à reconstruire la structure pédagogique du notebook ; il efface ses sorties en le reconstruisant : ne l'utiliser que pour modifier sa structure puis le réexécuter.

Les modules réutilisables évitent de copier la même logique dans les tests et plusieurs notebooks. Le notebook expose les appels, résultats, explications et code source repliable. La consolidation finale dans `HumanForYou_Final.ipynb` interviendra à la fin du projet, conformément au plan.

## 3. Lire la structure et les statistiques

Un **DataFrame** est un tableau pandas. `df.shape` est un couple `(lignes, colonnes)`. L'en-tête n'est pas une observation. `df.head()` montre les cinq premières lignes pour comprendre l'organisation ; il ne prouve rien sur les lignes suivantes. Les calculs de l'audit utilisent toutes les lignes, même lorsque l'affichage est replié ou limité à un aperçu.

`df.info(verbose=True, show_counts=True, memory_usage='deep')` affiche une ligne par variable : son nom, le nombre de valeurs non manquantes et son type informatique. L'option `verbose` empêche le résumé des 262 colonnes de badgeage. Le paramètre `deep` tient compte de la mémoire des chaînes ; ce n'est pas une mesure du pic mémoire du processus, qui contient aussi des copies et des figures.

`df.dtypes` indique comment chaque colonne est stockée. Dans le tableau de structure, ce type est obtenu par `str(series.dtype)`, l'équivalent colonne par colonne. `series.count()` compte les valeurs renseignées, `series.isna().sum()` les manquantes et `series.nunique(dropna=True)` les valeurs distinctes renseignées. Un taux de manque est `100 * manquants / lignes` ; il n'utilise pas le nombre de valeurs uniques comme dénominateur.

`series.value_counts(dropna=False)` associe à chaque valeur son effectif. Le paramètre `dropna=False` conserve la catégorie manquante. Pour les horaires, plusieurs milliers de valeurs peuvent être distinctes dans une seule colonne : la totalité est exportée dans les fichiers compressés `*_value_counts.csv.gz`. Chaque ligne d'export indique la variable, la valeur, un indicateur de manque, l'effectif et le pourcentage des lignes. Le lecteur standard `csv` écrit ces résultats ; aucune bibliothèque supplémentaire n'est nécessaire.

`df.describe(include='all').T` calcule un résumé puis transpose le tableau pour avoir une variable par ligne. Pour les nombres, `count` ignore les manquants ; `mean` est la moyenne ; `std` l'écart-type ; `min` et `max` les extrêmes ; `25%`, `50%`, `75%` les quartiles et la médiane. Pour les textes, `unique` est le nombre de modalités, `top` une modalité de fréquence maximale et `freq` sa fréquence. En cas d'ex æquo, `top` n'identifie pas nécessairement un choix unique. Les cellules sans sens pour un type restent vides dans le résumé.

La **moyenne** additionne les valeurs puis divise par leur effectif. La **médiane** partage la série triée en deux et résiste mieux à quelques extrêmes. L'**écart-type** mesure la dispersion dans l'unité de la variable ; pandas utilise une variance divisée par `n−1` par défaut (`ddof=1`). Les **quantiles** repèrent des positions dans la distribution. L'interpolation linéaire de pandas peut donner un quartile décimal même si toutes les observations sont entières.

Les horodatages sont d'abord lus comme chaînes. Leur `describe()` est donc catégoriel. L'audit temporel fournit séparément des statistiques d'heures en secondes depuis minuit, puis des amplitudes en heures. Cette séparation évite de présenter des statistiques numériques inexistantes sur du texte.

## 4. Comprendre le dictionnaire

Le dictionnaire contient 555 occurrences : 24 colonnes RH, 3 d'évaluation, 4 d'enquête et 2 × 262 pour les badgeages. Une même variable `EmployeeID` apparaît dans plusieurs fichiers ; chaque occurrence est décrite. Chacune des 522 colonnes-dates possède aussi sa propre ligne, pas seulement une description générique.

| Type statistique | Signification | Exemple et conséquence |
|---|---|---|
| Quantitative discrète | Comptage ou valeur à pas discrets | Années révolues, nombre d'entreprises |
| Quantitative continue | Quantité mesurable, éventuellement enregistrée arrondie | Distance en km entiers, montant monétaire, durée |
| Catégorielle nominale | Modalités sans ordre naturel | Département, métier ; pas de distance numérique entre codes |
| Catégorielle ordinale | Niveaux ordonnés, distances inconnues | Satisfaction 1 à 4 ; l'écart 1→2 n'est pas certifié égal à 3→4 |
| Binaire | Deux états définis pour l'indicateur | Attrition No/Yes ; EmployeeCount booléen |
| Temporelle | Date ou horodatage | Badgeage daté ; chronologie à contrôler |
| Identifiant | Clé permettant de relier des enregistrements | EmployeeID : joindre les tables, pas apprendre un ordre de salariés |

Un type informatique entier ne suffit pas à classer statistiquement une variable. De même, `Gender` a deux modalités observées, mais reste décrit comme une variable nominale : ce jeu ne définit pas un référentiel universel du sexe ou du genre. La fréquence des déplacements a un ordre qualitatif, sans distance calibrée entre ses catégories.

Les valeurs autorisées viennent de l'énoncé lorsqu'elles y figurent. Pour le département, le métier ou les niveaux d'actions, les modalités observées ne prouvent pas qu'une autre modalité serait interdite. Le dictionnaire l'indique. Chaque ligne inclut signification, unité, type statistique, type informatique, domaine, intérêt potentiel, risque éthique et anomalies ou limites.

Quatre réserves doivent rester visibles :

- `YearsSinceLastPromotion` : promotion dans le nom, dernière augmentation individuelle dans l'énoncé. Ne pas renommer silencieusement ni construire une recommandation causale sur un sens non confirmé.
- `TrainingTimesLastYear` : occurrences dans le nom, jours dans la définition CESI. L'unité retenue est celle du sujet, avec réserve.
- `YearsWithCurrManager` : nom présent dans le CSV, alors que le sujet emploie `YearsWithCurrentManager`.
- `MonthlyIncome` : INR mensuels selon CESI ; aucune division par dix ou correction fondée sur un autre jeu de données n'est justifiée ici.

## 5. Valeurs manquantes : du texte brut aux hypothèses

Une seconde lecture désactive la reconnaissance automatique des manquants : `pd.read_csv(..., dtype='string', keep_default_na=False, na_filter=False)`. Elle permet de voir la chaîne exacte avant interprétation. Les représentations candidates comprennent cellules vides, espaces seuls et marqueurs usuels, mais l'audit n'affirme pas qu'ils sont tous présents.

Dans les fichiers actuels, le seul marqueur de valeur manquante détecté est le texte **`NA`** : 111 occurrences RH/enquêtes et 109 080 dans chacun des deux fichiers de badgeage. Aucune cellule vide, chaîne `NaN`, ou autre marqueur candidat n'a été observé parmi les valeurs. L'en-tête vide de l'identifiant est une question de colonne, pas une donnée manquante d'un salarié.

Après lecture, pandas utilise selon le type `NaN`, `pd.NA` ou `NaT` : cela ne signifie pas que ces mots figuraient dans le CSV. `isna()` teste ces manquants en mémoire ; `fillna(False)` dans une **condition de contrôle** permet de ne pas signaler une violation dont les données nécessaires manquent. Cela n'impute jamais la colonne source.

Les 111 cellules RH/enquêtes concernent 110 salariés ; une seule personne a deux champs manquants, `TotalWorkingYears` et `WorkLifeBalance`. Les corrélations hors diagonale des indicatrices de manque vont ici d'environ −0,007 à 0,050. Cela décrit des cooccurrences rares ; ce n'est pas une preuve de manque aléatoire.

Les matrices Missingno utilisent toutes les observations, sans échantillonnage. Le noir/gris indique les valeurs présentes et le blanc les manquantes ; la résolution d'image ne permet pas toujours de distinguer chaque point isolé parmi 4 410 lignes, d'où les tableaux exacts. Les barres montrent la complétude. La heatmap montre la corrélation des indicatrices de manque, pas la corrélation des scores de satisfaction.

La corrélation **phi** est ici la corrélation de Pearson de deux variables 0/1 : 1 si la valeur manque, 0 sinon. Un résultat près de 1 signale une absence souvent simultanée ; près de −1 une alternance ; près de 0 peu de relation linéaire détectée. Une colonne toujours vide ou toujours pleine a une variance nulle : sa corrélation n'est pas définie, et on ne la remplace pas par zéro. Les 12 dates entièrement manquantes sont donc écartées uniquement de la corrélation entre dates.

**MCAR, MAR et MNAR sont des hypothèses sur la probabilité du manque**, pas des étiquettes obtenues automatiquement par Missingno. Les définitions et limites sont dans le notebook et le rapport. Pour l'enquête volontaire, un oubli sans lien avec la satisfaction, une organisation liée à des caractéristiques observables ou une réticence liée à une satisfaction non exprimée restent des explications possibles. Pour les badgeages, calendrier, déplacements ou panne peuvent jouer ; aucun n'est démontré. Il faut des informations supplémentaires et éventuellement des analyses de sensibilité pour avancer.

Les taux de manque sont comparés aux variables observées `Department`, `Gender` et `BusinessTravel`. Les effectifs sont toujours fournis. Pas de test de significativité automatique : rares manquants, nombreuses comparaisons et profils répliqués compliqueraient l'interprétation. L'étude descriptive n'identifie pas à elle seule le mécanisme de manque.

## 6. Identifier les répétitions sans supprimer de salariés

`duplicated()` compte les occurrences au-delà de la première. `duplicated(keep=False)` compte toutes les lignes participant à une répétition. Ces deux nombres répondent à des questions différentes. Les doublons de lignes complètes incluent l'identifiant et sont distincts des profils identiques avec d'autres identifiants.

Les identifiants sont présents, uniques et concordants dans les cinq tables. Les comparaisons utilisent des ensembles et leurs différences dans les deux sens. Une jointure ne peut être validée seulement parce qu'elle réussit : `validate='one_to_one'` impose la cardinalité attendue et empêche une multiplication silencieuse des lignes.

Pour le diagnostic RH, on joint les trois tables en mémoire. Les 27 caractéristiques hors cible et identifiant donnent 1 573 profils stricts : 2 837 occurrences excédentaires et 4 306 salariés dans des profils répétés. En utilisant seulement les 22 caractéristiques intégralement renseignées, on obtient 1 470 noyaux de trois lignes. Les cinq autres variables ne présentent aucune contradiction de valeur renseignée au sein d'un noyau ; 102 noyaux diffèrent par leur motif de manque. Les informations ne sont pas complétées d'une copie à l'autre.

La cible `Attrition` est exclue lors de la construction des groupes. On vérifie ensuite qu'elle est identique dans chacun d'eux : utiliser la réponse pour former les groupes aurait caché d'éventuelles contradictions et introduit une dépendance méthodologique à la cible. La recherche exhaustive entre noyaux distincts ne trouve aucune paire différant sur au plus un champ ; elle ne prétend pas couvrir tous les sens possibles de proximité numérique.

Les lignes d'entrée, de sortie, les masques de manque et les séries d'amplitudes ont des empreintes différentes entre les trois membres de chaque groupe RH. L'empreinte pandas sert de diagnostic rapide ; elle n'est pas un hash cryptographique de provenance. Ces différences de badgeage n'effacent pas la duplication des caractéristiques RH. Elles confortent l'absence de suppression automatique des individus.

Le risque de fuite est calculé théoriquement pour un partage aléatoire illustratif, sans créer d'ensembles. Avec trois membres et 20 % de test, un groupe a 48 % de chances d'être partagé sous affectation indépendante ; une ligne déjà au test a 96 % de chances d'avoir un autre membre dans l'apprentissage. Les observations ne doivent pas être traitées comme 4 410 profils RH indépendants. La recommandation est de fixer plus tard un protocole par groupes, sans supprimer les personnes ni utiliser la cible pour former ces groupes.

## 7. Règles métier, atypiques et gravité

Le code sépare la condition (`mask`), son effectif (`mask.sum()`), sa nature, sa gravité et la recommandation. Les identifiants de tous les cas non nuls sont exportés. Une condition manquante n'est pas déclarée vraie par défaut. Les règles de format comptent les valeurs renseignées non convertibles ; les manquants restent dans leurs propres comptes.

Les contrôles portent sur : types numériques, valeurs négatives, granularité entière, domaines explicitement annoncés, âge plausible, salaire positif, contrat quotidien, ancienneté/expérience, durée avec le manager, temps depuis l'événement de carrière et âge/expérience. La borne d'âge 120 est une convention de plausibilité, pas une limite d'emploi légale. Une expérience commencée avant 18 ans n'est pas une erreur prouvée ; ce signal est présenté séparément.

Les scores, niveaux hiérarchiques et labels de cible observés sont dans les plages contrôlées. Aucun âge impossible selon la convention d'audit, salaire non positif ou désaccord entre ancienneté et expérience n'est relevé. Le seul contrôle métier non nul concerne **24 salariés de 18 ans ayant Over18=Y** : une convention `>=18` expliquerait le cas, tandis que la lecture stricte du nom `>18` le contredit. Il faut clarifier, pas modifier ces salariés.

`EmployeeCount=1`, `Over18=Y` et `StandardHours=8` sont constants. Le futur modèle ne peut distinguer les salariés grâce à ces colonnes ; le contrat de huit heures peut rester une référence descriptive, sans assimiler tout dépassement de présence à des heures supplémentaires rémunérées.

La méthode IQR est appliquée aux variables quantitatives sélectionnées, pas aux identifiants ni automatiquement aux codes ordinaux. Elle signale notamment 342 revenus mensuels et 714 valeurs de formation. Pour la formation, zéro jour peut parfaitement être réel : un point atypique n'est pas une saisie erronée. Les comptes concernent des lignes répliquées et ne représentent pas autant de profils indépendants.

La gravité **critique pour la validation** concerne les répétitions, car elles peuvent rendre un test trompeur. Une ambiguïté sémantique élevée peut rendre une interprétation RH incorrecte sans que les nombres soient mal saisis. Une valeur IQR est « à examiner », et non classée automatiquement comme erreur grave. Le registre donne toujours le fichier, le compte, son unité, le dénominateur, l'impact, plusieurs options et la recommandation.

## 8. Contrôles temporels et lecture des graphiques

Une table de badgeage contient 4 410 clés et 261 dates de lundi à vendredi en 2015. Les 104 dates de week-end ne sont pas des colonnes manquantes : elles ne font pas partie de la grille. Le calendrier opérationnel réel reste inconnu. Les identifiants sont alignés avant soustraction ; on ne suppose pas que l'ordre des lignes suffirait.

Les chaînes renseignées sont contrôlées par une expression régulière de format puis converties avec un format explicite. Un format correct ne garantit pas une date valide, d'où les deux contrôles. Les valeurs renseignées devenant `NaT` sont comptées. La date de chaque timestamp est comparée au nom de sa colonne. Aucune correction n'est faite après `errors='coerce'` : ces objets restent des vues de diagnostic.

Les entrées et sorties manquantes concordent exactement. Il y a 109 080 valeurs `NA` par fichier, soit 9,4769 % des 1 151 010 cellules hors identifiant. Douze dates manquent pour tout le monde, soit 52 920 paires salarié-date ; les 56 160 autres paires absentes concernent les autres dates. Les deux fichiers décrivent les mêmes paires : additionner leurs manquants ne donne pas un nombre de journées supplémentaires.

La courbe calendaire montre les pics de dates entièrement manquantes. Ils suggèrent un processus commun de calendrier ou de collecte, sans démontrer la cause. La matrice de corrélation des 249 dates à variance non nulle montre surtout la diagonale ; cette faible relation entre dates ne prouve pas MCAR. Les matrices d'entrée et sortie sont identiques en termes de présence, pas en termes d'heure.

Les 1 041 930 paires valides ont une amplitude moyenne de 7,7086 h, de 4,7269 à 12,0886 h. Aucune entrée isolée, sortie isolée, chaîne invalide, date incohérente, durée nulle/négative/supérieure à 24 h ou chevauchement avec la sortie du précédent jour renseigné n'a été trouvé. L'IQR signale 13 334 paires au-delà de ses bornes : elles ne sont pas supprimées. L'histogramme présente toutes les amplitudes, le boxplot leurs quartiles et extrêmes.

Pour les statistiques par date, heure/minute/seconde sont converties en secondes depuis minuit. Pour les amplitudes, la différence en secondes est divisée par 3 600. Aucun fuseau n'est indiqué et aucune localisation automatique n'est appliquée. Les pauses, le travail à distance et l'activité réelle ne sont pas mesurés : ces durées ne sont pas une preuve de productivité.

## 9. Guide du code, bloc par bloc

| Bloc | Fonctions et instructions clés | Rôle et choix |
|---|---|---|
| Initialisation | `@dataclass`, `__post_init__`, `load_raw_tables`, `hashlib.sha256` | Regrouper le contexte ; charger et vérifier les sources avant calcul |
| Export | `save`, `to_csv`, `figure`, `savefig` | Écrire uniquement dans les sorties, jamais dans raw ; garder les figures PNG |
| Structure | `head`, `shape`, `info`, `describe`, `dtype`, `count`, `nunique`, `value_counts` | Parcourir chaque fichier puis chaque colonne ; produire tous les uniques en flux compressé |
| Chaînes brutes | `read_csv(na_filter=False)`, `str.strip`, `value_counts` | Rechercher les marqueurs sans les convertir ; conserver leur représentation exacte avec `repr` |
| Dictionnaire | `FIELDS`, `build_dictionary`, `to_html` | Séparer spécification métier et observations ; une ligne par occurrence de colonne |
| Identifiants | `set`, différence d'ensembles, `is_unique`, `duplicated` | Identifier manques, répétitions et correspondances sans supprimer de lignes |
| Profils | `merge(validate='one_to_one')`, `groupby`, `ngroup`, `nunique` | Groupe construit sans cible ; contrôle des autres champs ensuite ; aucune imputation |
| Proximité | comparaison NumPy par blocs, `sum(axis=2)` | Compter exactement les champs différents sans allouer un énorme tableau pour tous les couples |
| Manquants | `isna`, `corr`, produit matriciel `T.dot`, `value_counts` | Corrélations d'indicatrices, cooccurrences et motifs ; aucune inférence causale |
| Graphiques | `missingno.matrix/bar/heatmap`, `seaborn.boxplot/heatmap` | Utiliser les données complètes ; adapter les libellés à la lisibilité |
| Règles | `pd.to_numeric(errors='coerce')`, `isin`, comparaisons, `fillna(False)` | Compter formats et violations ; un manque n'est pas un faux salaire ou un faux score |
| IQR | `quantile([.25,.75])`, comparaisons strictes | Décrire les queues sans supprimer les points ; tester sur un exemple indépendant |
| Temps | `set_index`, `reindex`, `to_datetime`, `dt.normalize`, `dt.total_seconds` | Aligner les personnes, contrôler les dates et calculer des amplitudes d'audit |
| Chevauchement | `ffill(axis=1).shift(1,axis=1)` sur une copie | Retrouver la dernière sortie renseignée pour comparer la prochaine entrée ; aucune sortie manquante n'est imputée dans la source |
| Finalisation | recomputation des SHA-256, `json.dumps`, rapport généré | Prouver l'intégrité et éviter la recopie manuelle des chiffres dans le rapport |
| Vérification | `NotebookClient`, `nbformat.validate`, `subprocess.run`, Pytest | Exécuter réellement toutes les cellules dans un noyau neuf, puis contrôler les invariants |

Dans une expression comme `s.notna() & numeric.isna()`, `&` combine deux conditions ligne par ligne : seule une valeur présente mais non convertible est un problème de format. `~condition` inverse un masque. `loc[mask, colonne]` choisit les lignes signalées. `axis=1` indique un parcours des colonnes dans chaque ligne ; `axis=0` agrège les lignes. `reset_index()` transforme une clé d'agrégation en colonne d'export sans réécrire la source.

## 10. Tests et erreurs réellement rencontrées

Le test IQR utilise une petite série indépendante avec un extrême connu, des quartiles attendus et un manquant ; il vérifie aussi que l'entrée reste identique. Le test de proximité utilise 40 lignes pour traverser la frontière des blocs de 32 et vérifie toutes les paires attendues, sans auto-paires ni doubles comptes. Ces tests ne se contentent pas de répéter les sorties du code.

Les tests d'intégration vérifient que le dictionnaire couvre exactement toutes les colonnes, que les fréquences complètes totalisent l'effectif de chaque colonne, que tous les groupes rendent compte de tous les salariés sans utiliser la cible, que les paires de badgeage se réconcilient et que tous les cas de règles non nulles possèdent leurs détails. Ils complètent les douze contrôles de l'étape 2. La suite comporte **23 tests** ; le résultat final daté est dans `verification_etape_03.json` et le XML correspondant dans `results/metrics/`.

Une première exécution de l'audit a émis un avertissement pandas : `DatetimeIndex.dayofweek` est déprécié dans la version installée. Le code utilise maintenant `day_of_week`. Les premiers calculs n'étaient pas invalides ; la modification améliore la compatibilité. Les avertissements Windows de lancement Jupyter/ZeroMQ déjà documentés à l'étape 2 peuvent réapparaître ; ils n'impliquent pas un échec des cellules.

Les treize figures sont inspectées visuellement : titres, axes, unités, nombres de points et lisibilité des repères. La lecture PNG automatisée ne suffit pas à prouver leur qualité visuelle. Le notebook doit afficher ses résultats sans cellule en erreur, même si certains tableaux sont placés dans des blocs repliables pour la lisibilité.

## 11. Limites, éthique et décisions différées

Les données générées ne démontrent pas un phénomène causal réel. Les profils ne sont pas indépendants. L'audit global a exposé les caractéristiques de tout le jeu avant le futur test : cette limite reste déclarée. Les taux par groupes personnels sont des diagnostics descriptifs et ne justifient aucune décision individuelle. Les badgeages ne doivent pas devenir une mesure disciplinaire de productivité.

Les fichiers bruts et les exports par salarié restent locaux et ignorés par Git. Le notebook exécuté contient les premières observations et des résumés demandés : il peut donc contenir des extraits de données, même si les CSV sources ne sont pas suivis par Git. Le dépôt reste local, sans diffusion ; avant un partage, revoir explicitement ces sorties. Aucun nouveau service externe n'a reçu les données.

Restent à décider : convention Over18, sens de promotion/augmentation, unité de formation, calendrier d'ouverture, traitement des NA, variables retenues et protocole de groupes. Aucun de ces choix n'est appliqué comme nettoyage dans cette étape.

## 12. Questions du jury et réponses

- **Pourquoi ne pas supprimer les doublons ?** Des identifiants distincts peuvent désigner des salariés distincts. Les répétitions RH imposent un protocole de groupes ; elles ne prouvent pas que l'un des salariés doit disparaître.
- **Pourquoi les badgeages différents ne suffisent-ils pas à rendre le split aléatoire valide ?** Le modèle peut encore reconnaître les caractéristiques RH clonées et leur cible commune. La dépendance persiste sur une partie majeure des entrées.
- **Pourquoi ne pas imputer une copie depuis une autre ?** Cela imposerait une hypothèse sur la nature des répétitions et pourrait introduire une fuite entre futurs ensembles. L'audit observe, il ne complète pas.
- **Pourquoi 555 lignes de dictionnaire et 29 colonnes après jointure RH ?** Le dictionnaire compte chaque occurrence dans les cinq sources, tandis que la jointure RH réunit trois tables et partage leur clé. Les badgeages ont chacun 262 colonnes.
- **Pourquoi une date entièrement manquante n'est-elle pas appelée un jour férié ?** Aucun calendrier de fonctionnement n'a été fourni. Plusieurs explications sont possibles.
- **Pourquoi des valeurs IQR peuvent-elles être normales ?** La méthode décrit une distribution ; une rémunération élevée ou zéro formation peuvent être légitimes. Elle ne connaît pas la réalité métier.
- **Avez-vous démontré MCAR ?** Non. Les diagnostics observés ne suffisent pas à identifier le mécanisme, et les profils répétés compliquent l'inférence.
- **Pourquoi conserver les résultats nuls des contrôles ?** Ils montrent ce qui a été vérifié et sur quel dénominateur, sans donner une garantie générale sur les données.
- **Quelle est la prochaine étape ?** Décider et documenter le nettoyage après lecture de l'audit et instructions de l'utilisateur. Ne rien appliquer automatiquement maintenant.

Les sources méthodologiques primaires et officielles sont annotées dans `BIBLIOGRAPHIE.md` ; le rapport contient aussi leurs liens.
