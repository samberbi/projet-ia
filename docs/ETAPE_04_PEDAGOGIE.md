# Comprendre le nettoyage structurel — HumanForYou

Cette étape part du rapport d'audit enregistré et des mêmes sources, vérifiées par SHA-256. Elle produit `02_Nettoyage_Donnees.ipynb`, cinq tables intermédiaires, leur schéma de lecture, un manifeste et un rapport comparatif. Elle n'effectue aucun entraînement ni imputation statistique.

## 1. Problème et limites de l'étape

Nettoyer ne signifie pas remplir tous les trous ou supprimer toutes les valeurs inhabituelles. Le besoin immédiat est d'obtenir des noms cohérents, des clés communes et des valeurs correctement typées, sans changer une information dont la valeur vraie n'est pas connue. L'audit ne fournit aucune justification pour supprimer un salarié, plafonner un salaire ou inventer une heure de badgeage.

On distingue **représentation** et **information métier**. La chaîne `"51"` convertie en entier 51 exprime le même âge. La chaîne d'horodatage convertie en date Python exprime le même instant local non zoné. Remplacer un NA par 51 serait une autre opération : une imputation, interdite à cette étape.

## 2. Reproduire le travail

Depuis la racine `HumanForYou` :

```powershell
.\.venv\Scripts\python.exe -m notebook notebooks/02_Nettoyage_Donnees.ipynb
```

Sélectionner **Python (HumanForYou)**, redémarrer puis exécuter toutes les cellules. Pour exécuter le notebook et les tests sans interface :

```powershell
.\.venv\Scripts\python.exe src/verify_cleaning.py
```

Les sorties de contrôle sont dans `results/metrics/nettoyage/`, les deux figures dans `results/figures/nettoyage/`, et le résultat exécuté dans `docs/verification_etape_04.json`. Les données sont dans `data/intermediate/`. Les sources `data/raw/` ne sont jamais réécrites. Aucune nouvelle bibliothèque n'a été nécessaire.

## 3. Harmoniser les noms et les clés

La convention **snake_case** utilise des minuscules et des underscores : `MonthlyIncome` devient `monthly_income`. Le même identifiant devient `employee_id` dans les cinq tables, y compris les deux colonnes dont l'en-tête brut était vide et que pandas appelait `Unnamed: 0`.

`canonical_name()` découpe les frontières de mots avec des expressions régulières, mais traite les alias connus explicitement. `YearsWithCurrManager` et le nom du sujet `YearsWithCurrentManager` correspondent à `years_with_current_manager`. `Over18` devient `over_18` sans résoudre son sens. `YearsSinceLastPromotion` devient `years_since_last_promotion`, sans être rebaptisé « augmentation ».

Les 261 en-têtes de date de chaque badgeage restent ISO `YYYY-MM-DD`. Ce sont les coordonnées d'une grille temporelle, pas 261 variables de métier à renommer en identifiants Python. Leur validité est contrôlée. Transformer le format large en format long serait un autre choix, non nécessaire ici.

Si deux anciens noms aboutissaient au même nouveau nom, le traitement bloquerait : il ne fusionne pas silencieusement deux colonnes. Les identifiants restent du texte et ne passent jamais par un flottant ; leur rôle est une clé, pas une quantité. Les identifiants actuels correspondent à des entiers positifs sous forme de chaînes. Une clé manquante ou non conforme bloque l'export, sans attribution d'une identité fictive.

Le journal détaille 33 changements de noms de colonnes ; les 522 labels de date sont conservés. Le compte associé au renommage indique les lignes auxquelles l'en-tête s'applique : il ne signifie pas que leurs valeurs ont changé et ne doit pas être additionné comme un nombre de salariés distincts.

## 4. Convertir les types sans imputer

| Groupe de variables | Type retenu | Justification et limite |
|---|---|---|
| Clés et catégories textuelles | `string` | Préserve les libellés et le rôle de clé ; aucun encodage de modèle |
| Comptages, années entières et scores | `Int64` nullable | Entiers avec `pd.NA`, sans créer de faux zéro ; les scores restent statistiquement ordinaux |
| Revenu, distance, pourcentage et durée contractuelle | `Float64` nullable | Représente des quantités pouvant comporter des fractions, même si les valeurs actuelles sont entières |
| Horodatages de badgeage | `datetime64[ns]` | Conversion explicite et vérifiée ; manque représenté par `NaT`, aucun fuseau ajouté |

La majuscule de `Int64` distingue le type nullable pandas du type NumPy `int64`, qui ne peut pas porter `pd.NA`. La même distinction s'applique à `Float64`. Une valeur manquante ne devient ni 0 ni −1. Les scores 1 à 4 restent entiers ; leur type statistique ordinal est documenté dans le dictionnaire et le schéma. On n'affirme pas que la distance entre 1 et 2 égale celle entre 3 et 4.

`pd.to_numeric(errors='coerce')` permet de repérer un texte renseigné non convertible : le code compare sa présence initiale au résultat. Les valeurs non finies, négatives ou hors d'un domaine certain sont aussi repérées. Pour un comptage attendu entier, une fraction inattendue serait signalée ; pour les montants ou distances, un nombre décimal reste autorisé. Les conversions réelles de cette cohorte ne concernent aucune valeur invalide.

`pd.to_datetime(..., format='%Y-%m-%d %H:%M:%S', errors='coerce')` utilise un format explicite. Le code vérifie en plus la forme de la chaîne et l'égalité entre sa date et l'en-tête. Un échec ne passe pas inaperçu : la valeur source et la personne sont journalisées avant de marquer la cellule manquante. Une date inconnue n'est pas reconstruite à partir d'un autre jour. Dans les sources présentes, zéro conversion temporelle échoue.

Les horodatages ne portent pas de fuseau. Le code n'applique ni le fuseau Windows, ni celui de l'Inde par déduction. La précision à la seconde est conservée malgré le stockage en nanosecondes ; aucune fraction de seconde n'est inventée dans les exports.

## 5. Espaces, catégories et représentations de manque

`Series.str.strip()` retire seulement les espaces au début et à la fin. Une fusion fondée sur une distance de texte pourrait effacer une différence réelle ; une conversion générale en minuscules modifierait tous les libellés sans nécessité. Aucune des deux méthodes n'est employée. Les sources actuelles ne contiennent aucun espace de bord à corriger et aucune variante catégorielle équivalente attestée à regrouper : les comptes sont donc zéro, explicitement documentés.

Le lecteur brut utilise `dtype='string'`, `na_filter=False` et `keep_default_na=False` pour observer les chaînes avant interprétation. Le jeu audité utilise `NA`. La règle déterministe reconnaît `NA` et la cellule vide, après retrait des espaces de bord. Elle ne déclare pas que toutes les conventions de manque imaginables sont réellement présentes.

`mask(condition, pd.NA)` normalise la représentation ; il ne remplace pas une inconnue par une valeur calculée. Les timestamps portent ensuite `NaT`. À l'export, tous ces manquants sont écrits `NA`. Les 111 cellules RH/enquêtes et 109 080 cellules de chaque badgeage gardent leurs positions exactes. Le masque de manque avant/après est comparé colonne par colonne.

Les catégories ne sont ni regroupées ni encodées. Les domaines explicites contrôlés sont ceux de l'audit : cible No/Yes, fréquence de déplacement, statut matrimonial annoncé, scores et niveaux. Aucun nouveau référentiel exclusif de genre, de métier ou de diplôme n'est inventé à partir du seul échantillon. Les tableaux de catégories avant/après vérifient les fréquences réelles.

## 6. Doublons, contradictions et suppressions

`duplicated(keep='first')` ne marque une ligne supprimable que lorsque tous les champs, **identifiant compris**, sont identiques à ceux d'une première occurrence. Le journal de suppression conserve le fichier, le numéro de ligne CSV, la clé et le motif. Les numéros tiennent compte de la ligne d'en-tête : la première observation du CSV est la ligne 2.

Après ce contrôle, une même clé portant des informations différentes fait lever une erreur. Prendre le premier, le dernier, la moyenne ou le mode imposerait un choix non justifié ; il faut revenir à la source. La fonction réutilisable est testée sur ces situations artificielles, mais aucun de ces cas n'est présent dans les fichiers HumanForYou. Les sorties de suppression ont donc un en-tête et zéro ligne, pas une suppression inventée pour « montrer » du nettoyage.

Les caractéristiques RH répétées ne constituent pas un doublon de personne démontré : 1 470 noyaux de trois profils existent, mais leurs identifiants et badgeages diffèrent. Tous restent présents. La dépendance statistique impose un futur protocole de groupes ; elle ne justifie pas de supprimer automatiquement deux personnes sur trois. Aucun regroupement statistique n'est recalculé à partir de la cible et aucune partition n'est créée ici.

Le comparateur de cohorte est volontairement strict : les sources étant identiques à l'audit sans doublon ni valeur invalide avérée, tout changement de ligne ou de valeur métier inattendu bloque la publication. Les fonctions élémentaires sont testables sur des cas synthétiques ; une nouvelle version de données nécessiterait un nouvel audit et une validation explicite des changements, pas l'assouplissement silencieux des assertions.

## 7. Règles métier et ambiguïtés conservées

Le nettoyage vérifie les domaines numériques et les relations âge/expérience/ancienneté/manager utilisées dans l'audit. Pour une cellule manifestement invalide sans valeur vraie connue, la stratégie prévue est de garder la personne, conserver la valeur source dans un journal et marquer seulement la cellule manquante. Aucun cas réel ne nécessite cette intervention ici.

Un désaccord entre deux champs ne permet pas de savoir lequel serait faux. Les relations sont donc réévaluées et les cas signalés pour vérification, sans choisir arbitrairement une valeur. Le seul signal non nul actuel demeure `age=18` avec `over_18=Y` pour 24 salariés. La différence entre `>18` et `>=18` est une convention à clarifier, pas une preuve permettant de changer leur âge.

`YearsSinceLastPromotion` conserve l'ambiguïté promotion/augmentation. `TrainingTimesLastYear` reste associé aux jours annoncés par CESI avec réserve sur les occurrences. Les salaires restent en INR/mois selon le sujet : aucune division par dix, conversion de devise ou comparaison à une autre version Kaggle n'est appliquée.

Les constantes `employee_count`, `over_18` et `standard_hours` ne sont pas supprimées des tables intermédiaires. Il s'agit de nettoyer les sources, pas encore de sélectionner les prédicteurs. `standard_hours` peut rester une référence contractuelle sans transformer une amplitude de présence en heure supplémentaire rémunérée.

## 8. Atypiques : pourquoi les conserver

Les quartiles et les comptes IQR sont recalculés uniquement pour comparer les distributions avant/après : `IQR = Q3−Q1`, bornes `Q1−1,5×IQR` et `Q3+1,5×IQR`. Ces statistiques ne servent jamais à remplir les NA. Les 342 salaires atypiques, et tous les autres points signalés, restent inchangés. Le boxplot avant/après montre la même distribution.

Une winsorisation remplacerait les extrêmes par des bornes ; un plafonnement détruirait aussi une partie des valeurs. Aucun de ces choix n'est justifié par le seul audit. Le Z-score, distance à la moyenne exprimée en écarts-types, pourrait être un diagnostic supplémentaire, mais il est sensible à la forme de distribution et aux extrêmes. Il n'est pas nécessaire pour une décision nouvelle ici et n'est pas appliqué automatiquement.

Les badgeages sont convertis sans changer les timestamps renseignés : les amplitudes de présence et leurs atypiques restent donc exactement conservés. On n'impute pas leurs trous et on ne transforme pas une paire absente en zéro heure de travail.

## 9. Stratégies possibles pour les manquants — aucune appliquée ici

| Stratégie | Principe | Intérêt possible | Limites et conditions pour HumanForYou |
|---|---|---|---|
| Suppression de lignes | Retirer les observations incomplètes | Simple si les exclusions sont justifiées | Perte de salariés et risque de biais ; pas justifiée par un faible pourcentage seul, jamais automatique ici |
| Suppression de colonnes | Retirer une variable trop incomplète ou inutile | Réduit les entrées | Peut perdre une information utile ; constantes et calendrier relèvent d'une décision documentée ultérieure |
| Moyenne | Remplacer par la moyenne des valeurs d'apprentissage | Référence pour certaines quantités | Sensible aux extrêmes, réduit la variance ; ne convient pas aux catégories |
| Médiane | Remplacer par le quantile central de l'apprentissage | Point de départ envisagé pour quantités, moins sensible aux extrêmes | Réduit aussi la variabilité et ne résout pas un biais MNAR ; aucune médiane de remplissage calculée ici |
| Mode | Remplacer par la modalité la plus fréquente dans l'apprentissage | Candidat pour catégories ou scores ordinaux | Renforce la majorité ; ex æquo et biais à gérer dans le pipeline |
| Catégorie Non renseigné | Garder le manque comme catégorie explicite | Distingue manque et réponse pour une variable nominale | Ne pas créer un faux score 5 dans une échelle 1–4 ; choix à valider |
| Indicateur de manque | Ajouter un booléen indiquant le manque | Peut préserver le signal de non-réponse | Peut apprendre un processus de collecte ou des biais ; aucun indicateur prédictif ajouté à ce stade |
| Imputation par groupe | Estimer une médiane ou un mode par sous-groupe | Utilise un contexte justifié | Effectifs faibles, groupes absents et repli à prévoir ; paramètres appris sur train, jamais à partir du test ni de la cible |
| KNN Imputer | Utiliser des voisins selon une distance sur les variables disponibles | Peut exploiter des ressemblances multivariées | Distance, échelle et type des variables importants ; apprentissage et normalisation uniquement sur train ; pas d'imputation des badgeages |
| Imputation prédictive | Estimer une variable manquante à partir d'autres variables | Utilise des associations multivariées | Modèle d'imputation à valider, hypothèses et coûts ; jamais la cible à inventer, ni ajustement sur l'ensemble du jeu |

L'intention initiale est une médiane pour les variables quantitatives et une stratégie justifiée pour les nominales et ordinales. Une médiane de scores peut produire 2,5 : ce n'est pas un code autorisé. Le mode ou une autre méthode ordinale devra être évalué plutôt que d'arrondir silencieusement.

Plus tard, les imputeurs feront partie d'un **pipeline**, séquence qui apprend les paramètres sur le train et les applique aux données de validation/test. En validation croisée, cet apprentissage sera refait dans chaque pli et respectera les groupes de profils. Apprendre une médiane, un mode, une distribution de groupe, des voisins ou un modèle à partir du test exposerait des informations indisponibles lors de l'entraînement.

La cible n'est pas une variable à imputer. Si elle était inconnue, la ligne serait inutilisable pour apprendre sa réponse, tout en pouvant rester dans des analyses descriptives appropriées. Les horaires manquants ne sont pas artificiellement reconstruits. Aucune de ces stratégies n'est instanciée, ajustée ou appliquée dans ce notebook.

## 10. Lecture du code, bloc par bloc

| Bloc | Code et fonctions | Explication |
|---|---|---|
| Initialisation | `Cleaning`, `hashes`, lecture de `synthese_audit.json` | Comparer les six sources à l'audit avant toute modification ; travailler sur de nouvelles tables |
| Noms | `canonical_name`, `re.sub`, `rename` | Règles déterministes et alias connus ; validation des labels ISO ; refus des collisions |
| Normalisation lexicale | `astype('string')`, `str.strip`, `mask` | Rendre les chaînes comparables, observer chaque modification, reconnaître les NA attestés |
| Conversions | `to_numeric`, `to_datetime`, `astype` | Passer aux types explicites, repérer les échecs renseignés, préserver les NA |
| Valeurs invalides | `invalidate`, masques booléens | Journal avec valeur source et personne ; pas de valeur vraie inventée ; aucune cellule réelle concernée ici |
| Identifiants et doublons | `resolve_duplicates`, `duplicated` | Supprimer seulement les copies entièrement identiques ; bloquer les contradictions et conserver les profils de salariés différents |
| Comparaison | `compare`, `isna`, `nunique`, `array_equal` | Vérifier toutes les colonnes, pas seulement dimensions et premiers exemples ; comparer les valeurs sans confondre format et sens |
| Relations | `validate_relations` | Rejouer les contraintes et journaliser les réserves non résolues sans corriger arbitrairement |
| Export | `to_csv(na_rep='NA', date_format=...)` | Écrire seulement dans intermediate, avec conventions explicites et sans index supplémentaire |
| Schéma et reprise | `load_intermediate`, `assert_frame_equal` | Restaurer les types perdus par CSV et comparer exactement le résultat relu au tableau en mémoire |
| Figures | `iqr_summary`, `boxplot`, barres avant/après | Démontrer que les atypiques et manquants sont conservés, pas les transformer |
| Vérification | `NotebookClient`, Pytest, hashes et lecture PNG | Exécuter le notebook dans un noyau neuf, tester fonctions et exports, prouver l'intégrité |

`source.notna() & parsed.isna()` signifie « la cellule était renseignée mais la conversion échoue ». `&` combine les conditions ligne à ligne ; `|` accepte l'une ou l'autre ; `~` inverse une condition. `fillna(False)` utilisé dans un masque indique seulement qu'une violation ne peut être affirmée sur une valeur absente ; il ne remplit pas la donnée.

Le journal contient les problèmes, méthodes possibles, décisions, nombres, exemples réels, code et limites pour chaque colonne/opération. Il travaille à partir des chaînes brutes ; le tableau comparatif utilise les types de la lecture d'audit comme état initial. Ce sont deux vues d'une même source, pas une contradiction. Pour les opérations sans cas observé, l'exemple indique explicitement qu'il n'y a pas de valeur modifiée.

## 11. Fichiers de sortie et contrôles

Les cinq CSV nettoyés conservent les noms de fichiers d'origine à l'intérieur de `data/intermediate/` et leur forme large. Les noms de colonnes, eux, sont harmonisés. `schema_nettoyage.json` porte les types, alias de provenance et indicateurs d'ordinalité. `manifest_nettoyage.json` porte dimensions, tailles, hashes, absence d'imputation, absence de suppression et succès de la relecture typée.

CSV reste portable et consultable sans installer un nouveau moteur de stockage, mais il ne conserve pas les types. Copier seulement les CSV et laisser pandas réinférer les colonnes ferait perdre cette garantie. Il faut garder le schéma et utiliser `load_intermediate(ROOT)`.

Les contrôles comparent les dimensions et salariés de chaque table, tous les noms/types, les modalités, leurs effectifs, les comptes et positions des NA, toutes les valeurs renseignées et les atypiques IQR. La relecture vérifie valeurs **et** types, y compris les colonnes de dates entièrement manquantes. Les six sources sont rehachées à la fin.

Les tests nouveaux vérifient aussi des cas synthétiques : nom en collision, espaces à retirer, entier nullable, salaire élevé préservé, cible inconnue non imputée, cellule invalide sans suppression de personne, date de badgeage erronée, doublon exact, identifiant contradictoire et profils similaires conservés. Ces exemples artificiels restent dans les tests ; ils ne sont pas mélangés aux données HumanForYou.

Les avertissements Windows de lancement Jupyter/ZeroMQ peuvent réapparaître comme aux étapes précédentes. Les erreurs éventuelles et le résultat réel des tests sont dans `verification_etape_04.json`, pas remplacés par une affirmation d'exécution théorique. La lecture PNG automatique est complétée par l'inspection visuelle des deux figures.

Résultat réel de la livraison : **7 cellules de code exécutées sans erreur**, **31 tests réussis**, relecture typée exacte et six originaux inchangés. L'exécution complète a pris **65,67 secondes** sur ce PC ; ce n'est pas une promesse de durée ni une mesure énergétique. Les avertissements Windows/ZeroMQ de lancement déjà connus ont été émis, sans échec ; aucune nouvelle bibliothèque ni modification système n'a été nécessaire.

Les deux PNG ont été ouverts et examinés : boxplots salariaux identiques, axes en INR/mois selon CESI, barres de manquants avant/après concordantes, séparation des échelles RH et badgeages pour ne pas écraser les petits comptes. Aucun graphique n'est cassé ou tronqué.

## 12. Questions possibles du jury

- **Pourquoi ne pas utiliser la médiane maintenant ?** Son estimation doit rester dans le futur pipeline d'apprentissage pour éviter d'utiliser le test ; l'étape actuelle est déterministe et structurelle.
- **Est-ce que calculer l'IQR est déjà imputer ?** Non : ces quartiles servent à vérifier une distribution, aucune cellule n'est remplie avec eux.
- **Pourquoi toutes les lignes restent-elles présentes ?** Aucun doublon complet ni erreur nécessitant la suppression d'une personne n'a été confirmé. Des caractéristiques similaires ne prouvent pas une identité de personne.
- **Pourquoi ne pas corriger Over18 pour les 18 ans ?** La convention >18 contre >=18 n'est pas résolue ; aucune valeur vraie différente n'est connue.
- **Pourquoi ne pas convertir Attrition en 0/1 ?** Le mapping sera explicite au moment de préparer la cible ; il n'est pas nécessaire pour ce nettoyage structurel. Les libellés No/Yes sont conservés et contrôlés.
- **Pourquoi des scores en Int64 plutôt qu'en nombres décimaux ?** Les notes sont des codes entiers ordonnés ; Int64 les conserve avec des NA. Le schéma indique leur ordinalité et ne les déclare pas continus.
- **Pourquoi ne pas supprimer les salaires atypiques ?** Les bornes IQR décrivent la distribution ; elles ne prouvent pas une erreur de rémunération.
- **Comment prouver que les exports sont corrects ?** Comparaison de toutes les valeurs/masks, relecture avec le schéma, égalité exacte des types et empreintes des sources inchangées.
- **Qu'est-ce qui reste à faire ?** Feature engineering des badgeages, fusion, découpage par groupes, EDA de développement, pipeline et modèles selon les prochaines instructions ; aucune de ces étapes ne démarre ici.

Les références officielles utilisées sont ajoutées à la bibliographie évolutive. Les données restent locales, les exports individuels ignorés par Git et les extraits du notebook à revoir avant toute diffusion.
