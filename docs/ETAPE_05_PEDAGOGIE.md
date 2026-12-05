# Comprendre les variables de badgeage — Étape 5

Cette étape transforme les deux tableaux de badgeages nettoyés de 2015 en une table annuelle par salarié. Elle n'utilise pas les valeurs d'Attrition, n'effectue pas d'imputation, ne fusionne pas les caractéristiques RH au jeu final et n'entraîne aucun modèle. Les empreintes des sources et des deux CSV nettoyés sont contrôlées avant calcul ; les originaux et les tables de nettoyage restent inchangés.

## 1. Exécuter et retrouver les livrables

Depuis `HumanForYou/` :

```powershell
.\.venv\Scripts\python.exe -m notebook notebooks/03_Feature_Engineering_Badgeages.ipynb
```

Choisir **Python (HumanForYou)** et exécuter depuis un noyau neuf. La commande `python src/verify_attendance.py`, avec le Python du venv, exécute le notebook, les tests et les contrôles de livraison. Le résultat réel est `docs/verification_etape_05.json`. Aucun paquet supplémentaire n'est nécessaire.

La table finale est `data/intermediate/employee_attendance_features.csv`, accompagnée de son schéma. Son manifeste est `docs/attendance_features_manifest.json`. Le rapport qualité est `docs/RAPPORT_BADGEAGES.md`. Les exemples, dictionnaire, statistiques et contrôles sont dans `results/metrics/badgeages/` ; les graphiques dans `results/figures/badgeages/`.

## 2. Format large et format long

En format large (**wide**), une ligne représente un salarié et chaque date possède une colonne. Les deux sources ont 4 410 lignes, une clé `employee_id` et 261 dates ISO. Le type de la clé reste une chaîne, cohérente avec le nettoyage. Les timestamps sont lus depuis leur représentation ISO pour réaliser une conversion explicite après changement de forme.

En format long (**long**), une ligne représente un salarié à une date. Une table contient donc trois informations principales : personne, date, horaire. C'est adapté à une jointure sur journée et à des contrôles ligne par ligne. Une longue table ne crée pas de nouvelles journées : elle réorganise les mêmes cellules.

`wide.melt(id_vars='employee_id', value_vars=dates, var_name='date', value_name='arrival')` conserve la clé, déplace les noms de colonnes dans `date` et leurs contenus dans `arrival`. Le notebook montre deux salariés sur trois dates réelles : les six lignes résultantes comprennent les NA du 1er janvier. Sans `dropna`, chaque table complète garde 4 410 × 261 = 1 151 010 lignes. La table longue reste en mémoire ; elle n'est pas exportée comme un fichier individuel immense sans besoin.

La conversion des en-têtes de date et celle des timestamps sont distinctes. La première vérifie `YYYY-MM-DD`. La seconde attend `YYYY-MM-DD HH:MM:SS`. Les chaînes présentes non convertibles ont un indicateur d'invalidité ; les NA restent manquants. La date d'un timestamp est ensuite confrontée à celle de la ligne. Aucun fuseau n'est fourni ni ajouté.

## 3. Pourquoi une clé composée

Une personne peut avoir 261 journées. Une jointure sur la personne seule produit toutes les combinaisons de ses entrées et sorties : 261 × 261 plutôt que 261. La date est donc une partie indispensable de la clé. Le notebook illustre l'erreur sur deux journées réelles d'un salarié : quatre combinaisons contre deux paires correctes, sans allouer ce produit sur l'année entière.

Avant la jointure, les clés sont vérifiées : identifiant/date renseignés et aucune répétition. `validate='one_to_one'` protège aussi la jointure. `how='outer'` conserve une clé présente d'un seul côté ; `indicator=True` distingue `left_only`, `right_only` et `both`.

L'indicateur de jointure ne dit pas qu'un horaire est connu. Les grilles wide contiennent toutes les clés même lorsque leurs cellules sont NA : `both` peut donc porter deux horaires manquants. Des drapeaux `arrival_present` et `departure_present` vérifient les valeurs avant parsing ; leur XOR indique un événement manquant d'un seul côté. Deux NA sont une paire sans événement, pas deux événements incomplets.

## 4. De la soustraction aux heures décimales

`departure - arrival` donne un timedelta. `.dt.total_seconds()/3600` convertit la différence en heures : 30 minutes valent 0,5 h, pas 0,30 h. Les valeurs originales restent intactes et `raw_duration_hours` sert au diagnostic.

`daily_hours` n'est renseigné que si les deux événements sont présents, convertibles, rattachés à la même date, sans convention de nuit incertaine et avec une durée strictement positive et au plus 24 h. La différence entre zéro et inconnu est essentielle : une paire manquante n'est jamais transformée en zéro heure.

Le code produit séparément les indicateurs de timestamp invalide, date incohérente, durée négative, nulle, supérieure à 24 h et poste de nuit potentiel. Ces comptes peuvent se recouvrir : une durée négative peut aussi évoquer un passage de minuit. Ils ne doivent pas être additionnés comme des journées disjointes.

Une sortie le lendemain à 06 h après une entrée à 22 h donne correctement une durée brute de huit heures si les dates le disent. Mais la convention de rattachement au jour/shift n'est pas documentée ici : le cas est signalé et exclu des premiers agrégats jusqu'à clarification. Une sortie à 06 h le même jour que l'entrée à 22 h reste une durée brute de −16 h ; ajouter automatiquement 24 h inventerait une correction. Aucun cas de nuit n'est présent dans les fichiers étudiés.

Douze dates sont entièrement sans badgeage. Cela peut refléter calendrier, fonctionnement ou collecte ; aucune cause n'est affirmée. Les 109 080 paires sans événements ne prouvent pas autant d'absences injustifiées. Les 1 041 930 paires valides décrivent des amplitudes de présence, ni des heures effectives de travail ni une productivité.

## 5. Agrégation : groupby et agg

`groupby('employee_id')` sépare les lignes par personne. `agg()` calcule plusieurs fonctions dans chaque groupe et nomme directement les colonnes de sortie. La personne reste présente même si toutes ses journées sont invalides ou manquantes : le regroupement porte sur toute la grille, pas seulement ses lignes valides.

La moyenne est la somme des durées connues divisée par leur nombre. La médiane est le centre des valeurs triées et résiste davantage à un extrême. Les minimum et maximum sont des extrêmes renseignés, non des remplacements de NA. L'écart-type échantillon vaut `sqrt(sum((x−moyenne)^2)/(n−1))` ; le choix `ddof=1` est explicite. Avec un seul jour, cet écart-type reste NA ; avec zéro jour valide, toutes les statistiques de durée restent NA.

`ValidDaysCount` compte les journées répondant aux règles, pas le nombre contractuel de jours travaillés. `IncompletePunchCount` compte les dates avec exactement un événement présent, en incluant les clés non appariées. Ces variables sont d'abord des contrôles de couverture et de collecte.

Le dictionnaire décrit les onze indicateurs demandés. Les noms CamelCase de ces nouvelles variables suivent la demande ; la clé reste `employee_id` et les anciennes tables nettoyées ne sont pas renommées. Un futur jeu de modélisation pourra appliquer une convention commune explicitement, sans modifier ces exports de référence.

## 6. Seuil et ratios

Une longue journée est ici une durée valide **strictement supérieure à 9 h**. Ce seuil est une convention descriptive décidée sans relation avec Attrition. Il n'est ni une règle de droit, ni la définition de l'entreprise, ni une preuve d'heures supplémentaires. La durée contractuelle de huit heures ne permet pas de mesurer les pauses ou les heures réellement rémunérées.

`LongDaysRatio = LongDaysCount / ValidDaysCount`. Le dénominateur n'est pas 261 : des journées sans durée connue ne peuvent être classées courtes. Pour zéro journée valide, le ratio reste NA. Un compte long nul signifie seulement « zéro journée valide observée au-delà du seuil », pas que toutes les journées inconnues étaient courtes.

Les seuils 8 h et 10 h sont examinés dans `sensibilite_seuil.csv`. Le ratio global de ce tableau est pondéré par journée : total des longues journées / total des paires valides. Ce n'est pas nécessairement la moyenne des ratios individuels. Ces contrôles de sensibilité ne deviennent pas une collection de nouveaux prédicteurs.

## 7. Moyennes des heures d'arrivée et de départ

Les timestamps sont décomposés en heures + minutes/60 + secondes/3600. Les colonnes moyennes restent numériques, en heures depuis minuit, pas sous la forme d'une chaîne `HH:MM`. Elles utilisent le même ensemble de journées valides que la durée moyenne. Les événements incomplets ne sont pas inclus dans une moyenne parallèle avec un autre dénominateur.

Le temps d'horloge est circulaire : moyenner 23 h et 1 h comme des nombres donne 12 h, résultat trompeur. Le code laisse donc une moyenne horaire inconnue si l'étendue observée d'une personne dépasse 12 h. Les plages observées dans ce jeu sont compatibles avec une moyenne linéaire ; aucun poste nocturne n'est affirmé. Pour d'autres données, il faudrait valider les shifts ou adopter une statistique circulaire, pas ajouter un fuseau ou une règle cachée.

## 8. Exemples réels et vérification indépendante

Les trois premiers salariés sont suivis depuis leurs tableaux wide. Les trois premières paires valides de chacun sont montrées avec les timestamps et leur différence. La moyenne et l'écart-type de ces trois exemples sont calculés explicitement ; ils ne sont pas confondus avec les agrégats annuels qui portent sur toutes les journées valides.

Un second calcul depuis les deux lignes wide originales du salarié vérifie la moyenne annuelle, la médiane, l'écart-type et le nombre de durées >9 h. Les exemples journaliers, annuels et le tableau de réconciliation sont exportés. Les tests synthétiques, quant à eux, emploient notamment deux durées de 8 et 10 h : moyenne/médiane 9, écart-type √2, un jour long, ratio 1/2. Ils ne sont jamais mélangés aux données réelles.

## 9. Redondance et rôle des indicateurs

Onze indicateurs sont calculés pour la traçabilité demandée, mais cela ne constitue pas une sélection de onze prédicteurs indépendants. `LongDaysCount = LongDaysRatio × ValidDaysCount`. Avec le même ensemble de journées et sans franchissement de minuit, `AverageDailyHours = AverageDepartureTime − AverageArrivalTime`. Moyenne et médiane sont souvent proches ; min/max dépendent aussi du nombre de jours observés.

Les corrélations présentées portent uniquement sur ces variables, sans cible. Les colonnes constantes sont exclues du calcul parce que leur variance est nulle, pas remplacées par une corrélation zéro. `IncompletePunchCount` est constant à zéro dans ce jeu.

Pour les comparaisons futures, le trio AverageDailyHours, StdDailyHours et LongDaysRatio est un point de départ compact ; les autres colonnes sont des diagnostics, contrôles ou résumés alternatifs. Leur inclusion définitive sera expérimentée sur le développement, avec et sans badgeages, sous le même protocole par groupes. Rien ne démontre encore une amélioration prédictive ou un lien causal avec le départ.

## 10. Code et tests

| Fonction | Instructions essentielles | Rôle |
|---|---|---|
| `wide_to_long` | `melt`, `to_datetime`, `duplicated(KEY)` | Transformer sans perdre les NA, parser et vérifier la clé composée |
| `match_and_compute` | `merge(outer, validate, indicator)`, XOR, `total_seconds`, `where` | Conserver les événements incomplets et exclure les durées non validées sans les remplir |
| `aggregate_attendance` | `groupby`, agrégations nommées, division après remplacement du dénominateur zéro par NA | Une ligne par salarié, conventions statistiques et ratios explicites |
| `feature_dictionary` | Définitions, unités, dénominateurs, rôles | Prévenir les confusions de mesure et la redondance |
| `AttendanceEngineering` | Hashes, lecture des deux seules tables, exports, contrôles indépendants | Reproductibilité sans interpréter la cible |
| `verify_attendance` | NotebookClient, Pytest, hashes et lecture PNG | Exécution complète réelle et contrôle des sources nettoyées comme des originaux |

L'opérateur `^` est un XOR : exactement un des deux événements est renseigné. `where(valid_day)` conserve une valeur uniquement si sa journée est validée, sinon elle reste inconnue. Les `fillna(False)` portent uniquement sur des indicateurs de présence issus de clés non appariées ; aucun horaire n'est rempli. Les comptes de booléens utilisent leur somme, True valant 1.

Les tests couvrent journée normale, entrée seule, sortie seule, deux NA, durée négative/nulle/>24 h, timestamp invalide, date différente, poste de nuit, une seule journée valide, seuil strict, clés décalées et dupliquées, maintien de toute la grille et absence de duplication annuelle. L'intégration vérifie les identifiants exportés, les sommes de jours valides, ratios et dépendances algébriques. Les résultats exécutés sont dans `verification_etape_05.json`.

Les avertissements Windows de démarrage Jupyter/ZeroMQ restent ceux déjà observés. Aucun échec des tests ne doit être masqué par l'affirmation qu'un notebook est théoriquement exécutable. Les deux graphiques sont aussi ouverts pour inspection visuelle, en complément de la lecture PNG automatisée.

## 11. Éthique, publication et questions du jury

Les paires absentes ou incomplètes ne prouvent pas une faute, une absence injustifiée ou une non-réponse volontaire. Un dispositif de collecte peut dépendre du poste, du calendrier ou d'un déplacement ; ces effets peuvent biaiser les statistiques. Les indicateurs ne doivent pas devenir un classement de productivité. L'origine générée des données et les profils RH répétés limitent la généralisation.

L'utilisateur a demandé un dépôt GitHub public. Le code, les notebooks, la documentation et les résultats calculés sont préparés pour publication, dont la table des onze indicateurs. Les sources brutes, tables de nettoyage complètes et le venv gardent leur exclusion de Git ; le README décrit leur collecte et leur reconstruction. Les notebooks et exemples publiés contiennent des extraits des données générées, conformément au périmètre public demandé. Aucun identifiant de connexion n'est enregistré dans le projet.

- **Pourquoi ne pas joindre seulement par salarié ?** Les dates seraient croisées entre elles ; la clé doit représenter une personne un jour précis.
- **Pourquoi garder les deux NA ?** Pour mesurer la couverture et conserver les personnes sans journée valide, sans fabriquer une durée.
- **Pourquoi un poste de nuit n'est-il pas simplement réparé ?** La convention de date/shift n'est pas connue ; le code signale le cas plutôt que de modifier les timestamps.
- **Pourquoi n−1 pour l'écart-type ?** Convention d'écart-type échantillon explicitée ; un seul jour ne suffit pas à ce calcul.
- **Pourquoi les onze indicateurs ne deviennent-ils pas onze prédicteurs ?** Plusieurs sont mathématiquement liés, constants ou liés à la collecte ; leurs apports devront être comparés.
- **Ces variables expliquent-elles déjà les départs ?** Aucune analyse de leur relation avec Attrition n'a été réalisée ici ; les modèles avec/sans viendront après les prochaines étapes.

Références : documentations officielles pandas melt et merge, et références de statistiques/qualité déjà annotées dans la bibliographie du projet.
