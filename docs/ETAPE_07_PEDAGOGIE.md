# Étape 7 — comprendre et reproduire l’EDA

Travail du 5 décembre 2026. Notebook : `notebooks/05_EDA_HumanForYou.ipynb`. Rapport illustré complet : `RAPPORT_EDA.md`. Calculs réutilisables : `src/eda_analysis.py`. Les références officielles consultées sont annotées dans `BIBLIOGRAPHIE.md` (S021–S026). Le workshop CESI nommé n’a pas été fourni ; ce notebook applique les notions demandées et ne prétend pas reproduire un support officiel consulté.

## Données et protection du test

`DevelopmentEDA(ROOT)` appelle uniquement `load_development(ROOT)`. Il charge A (27 caractéristiques), B (38), y et les clés de contrôle du développement : **3 528 salariés, 1 176 groupes**. Chaque groupe possède trois profils RH répétés, sans que leurs badgeages soient nécessairement identiques. Identifiants et groupes servent aux contrôles, jamais comme prédicteurs. Les 38 variables de B sont décrites ; les quatre constantes reçoivent un tableau sans graphique inutile.

Le vérificateur exécute les sept cellules de code dans un noyau neuf et intercepte `pandas.read_csv` : une lecture de `final_test`, des sources brutes, des intermédiaires ou du consolidé complet provoque une erreur. Les empreintes binaires des fichiers traités sont comparées avant/après, sans calcul statistique sur le test. Cette barrière contrôle cette exécution ; elle ne constitue pas une permission Windows. Le test a déjà été exposé lors des audits globaux historiques : il n’est pas rétroactivement aveugle. L’EDA actuelle respecte son isolement prospectif.

## Statistiques descriptives et code

| Notion | Sens et code utilisé | Prudence |
|---|---|---|
| Moyenne | Somme / nombre de valeurs connues ; `s.mean()` | Sensible aux extrêmes ; dénominateur variable si NA |
| Médiane, Q2 | Valeur centrale de la série triée ; `s.median()` | Décrit le centre, sans résumer toute la distribution |
| Mode | Valeur(s) la/les plus fréquente(s) ; `s.mode()` | Toutes les valeurs peuvent être ex æquo ; aucun mode dominant si mesures toutes uniques |
| Variance | Somme des écarts à la moyenne au carré / (n−1) ; `s.var(ddof=1)` | Unité au carré, convention échantillon ; copies non indépendantes |
| Écart-type | Racine de la variance ; `s.std(ddof=1)` | Unité d’origine, ne suppose pas à lui seul une distribution normale |
| Minimum/maximum | `s.min()`, `s.max()` | Extrêmes observés, pas limites métier certaines |
| Quartiles | `s.quantile([.25,.5,.75])` | Interpolation linéaire pandas explicitée ; d’autres conventions existent |
| IQR | Q3−Q1 | Dispersion des 50 % centraux |
| Signal IQR | Valeur sous Q1−1,5×IQR ou au-dessus de Q3+1,5×IQR | Signal descriptif ; aucune suppression ni preuve d’erreur |
| Fréquence/proportion | `value_counts()` puis division par l’effectif annoncé | Les catégories NA affichées sont incluses dans le dénominateur de la population |
| Asymétrie | `s.skew()`, coefficient de Fisher ajusté | Signe positif : queue à droite ; des modes multiples peuvent rendre ce résumé insuffisant |

`quantitative_stats()` retire les NA uniquement du calcul courant, sans modifier les données. Il exporte moyenne, médiane, variance, écart-type, extrêmes, quartiles, IQR, asymétrie et signaux IQR. Le fichier des modes complets évite de masquer les ex æquo ; le tableau principal ne montre qu’un aperçu. Les niveaux d’études, satisfaction ou performance sont ordinaux : leurs codes ne garantissent pas des intervalles égaux. Ils sont décrits par fréquences et par rangs lorsque pertinent.

Exemple indépendant vérifié : `[1, 2, 2, 5, NA]` donne n=4, moyenne=2,5, médiane=2, mode=2, variance=3, écart-type=√3, Q1=1,75, Q3=2,75, IQR=1. Les données originales de cet exemple restent inchangées.

## Lire les graphiques

Un histogramme répartit les valeurs dans des intervalles ; sa forme dépend aussi des bornes choisies. Le boxplot montre médiane, quartiles et moustaches à 1,5 IQR : les points extérieurs peuvent être plausibles. Les salaires élevés sont conservés. Une distribution asymétrique peut donner une moyenne différente de la médiane ; aucune transformation logarithmique apprise n’est décidée ici.

Les countplots comparent des effectifs de catégories, avec n et pourcentages. Pour les codes ordonnés, l’ordre est conservé. Les NA reçoivent une étiquette grise d’affichage, sans imputation. Un maximum répété n’est pas une preuve de plafonnement ; un ratio limité à [0,1] possède une borne naturelle. Les performances observées uniquement en 3/4 posent une question sur la génération ou l’évaluation, sans justification pour inventer les niveaux 1/2.

Les distributions comparées sont normalisées dans chaque classe afin que la classe majoritaire ne domine pas mécaniquement le dessin. Les taux utilisent **départs de la catégorie / effectif de cette catégorie**. `departure_rates()` fournit aussi le nombre de départs, restants et groupes distincts. Les g ne doivent pas être additionnés entre catégories : un groupe peut être présent dans plusieurs cellules si certaines copies ont des NA ou des mesures différentes.

Exemple réel : déplacements fréquents, 159 départs / 654 salariés = **24,31 %**, contre 27/363 = **7,44 %** sans déplacements. Cela décrit une association et ne démontre pas l’effet d’une politique de déplacement. Le repère n<30 ou g<10 signale seulement des cellules descriptivement fragiles, sans valeur de seuil statistique universel.

## Corrélations, contingences et indépendance

`DataFrame.corr(method='pearson')` mesure les relations linéaires ; avec une cible 0/1, le coefficient décrit un contraste standardisé entre les classes. `method='spearman'` utilise les rangs et décrit une relation monotone, adaptée aussi aux scores ordonnés. Les deux coefficients vont de −1 à 1, sans démontrer une causalité. Les NA sont exclus paire par paire ; les effectifs de paires sont exportés. Une faible corrélation peut masquer une relation non linéaire, une interaction ou un effet conditionnel.

Les heatmaps sont limitées à des variables lisibles ; les matrices complètes sont en CSV. Le scatter plot salaire/ancienneté et le pairplot ciblé de trois variables montrent chevauchements et sous-populations. Les points répétés se superposent : leur apparence ne mesure pas une précision indépendante.

La **multicolinéarité** est la redondance entre prédicteurs. Sur développement, la corrélation moyenne/médiane de présence est proche de 0,99994. Deux identités sont vérifiées à l’arrondi flottant près : moyenne de présence = départ moyen − arrivée moyenne sur les mêmes paires ; nombre de longues journées = proportion × journées valides. Le repère |r|≥0,8 sert à documenter, pas à sélectionner définitivement. Plusieurs variantes devront être comparées dans les plis de validation.

Le chi-deux compare une table observée O aux effectifs attendus E sous indépendance, avec somme `(O−E)²/E`. Les degrés de liberté sont `(lignes−1)×(colonnes−1)`. Le **V de Cramér** vaut `sqrt(chi2/(n×min(r−1,c−1)))` : taille d’association nominale entre 0 et 1, sans signe. Il ne mesure pas une variation causale de probabilité.

Les copies synthétiques ne doivent pas tripler artificiellement la preuve. `grouped_categorical_test()` conserve une seule observation par groupe **complet et cohérent pour la variable testée**, sans combler les NA depuis une autre copie. Les exclusions sont comptées, et peuvent biaiser les groupes analysés si la non-réponse est informative. L’indépendance entre groupes reste supposée, non démontrée. Tous les attendus doivent être ≥5 selon la règle conservatrice choisie ; sinon p et V ne sont pas rapportés. Le domaine d’études est ainsi non testé, plutôt que regroupé arbitrairement pour obtenir un résultat.

Une p-value indique la compatibilité d’un résultat aussi extrême avec le modèle nul ; elle n’est pas la probabilité que le modèle nul soit vrai. Holm trie les p-values, les multiplie par le nombre décroissant de tests restants, impose une suite croissante puis plafonne à 1. La correction porte ici sur **14 tests admissibles** parmi 15 candidats, à alpha exploratoire 0,05. Déplacements, satisfaction de l’environnement et statut matrimonial passent ce repère. Satisfaction au travail (p ajusté ≈0,0540) et équilibre vie pro/privée (≈0,0507) ne le passent pas ; cela ne prouve aucune absence d’intérêt. Ces résultats dépendent des données générées et ne constituent aucun filtre de sélection.

Il faut distinguer **association** (variation conjointe), **significativité** (résultat d’un test sous hypothèses), **importance pratique** (ampleur dans les unités métier) et **causalité** (effet d’une intervention identifié par un protocole adapté). Aucune des trois premières ne suffit à établir la dernière.

## Résultats réellement observés et analyses multivariées

La cible du développement contient 2 958 restants et 570 partants, soit **16,16 %** de départs. Les ~15 % du sujet sont un ordre de grandeur contextuel ; l’écart de +1,16 point ne constitue pas un diagnostic d’évolution d’une entreprise réelle.

| Indicateur | Restants | Partants | Lecture limitée au développement |
|---|---:|---:|---|
| Ancienneté moyenne (années) | 7,34 | 5,17 | Départs associés à une ancienneté plus faible ; carrière et postes à examiner |
| Salaire moyen (INR/mois selon CESI) | 65 844,92 | 59 104,47 | Écart de moyenne ; médianes beaucoup plus proches |
| Salaire médian | 49 185 | 49 040 | L’écart de moyenne ne représente pas un décalage uniforme |
| Présence quotidienne moyenne (h) | 7,551 | 8,326 | +0,775 h chez les partants ; pas une mesure de travail effectif ni un effet causal |
| Dispersion quotidienne moyenne, StdDailyHours (h) | 0,29947 | 0,29984 | Très faible écart agrégé ; aucune conclusion d’inutilité prédictive |

Les comparaisons salaire/niveau, ancienneté/métier et présence/satisfaction donnent des tableaux par strate et classe. Au niveau hiérarchique 1, la médiane salariale des partants est de 49 000 contre 46 170 chez les restants ; au niveau 3, elle est de 34 525 contre 49 980. Les directions varient donc selon la strate : une explication globale « faible salaire = départ » est insuffisante. Les petites strates et autres variables restent à considérer.

Le croisement satisfaction/évolution de carrière affiche les taux avec n et g. Les classes 0, 1–3, 4–5, 6+ sont descriptives ; elles ne deviennent pas des prédicteurs sélectionnés. YearsSinceLastPromotion conserve l’ambiguïté promotion/augmentation de l’énoncé. Les seuils de présence ≤8, >8–9 et >9 h sont des conventions déjà documentées, sans recherche de seuil maximisant une association.

Un **facteur de confusion** peut contribuer à la fois au prédicteur et au départ ; une **interaction** signifie que la relation dépend du contexte. Stratifier aide à repérer ces possibilités, sans contrôler toutes les causes ni identifier un effet. Les constats numériques sont confirmés dans cet échantillon ; conditions de travail, parcours et sélection des réponses sont des hypothèses ; causalité, raisons des NA et performances futures restent insuffisamment renseignées.

## Code, contrôles et problèmes rencontrés

Les méthodes de `DevelopmentEDA` correspondent aux sections du notebook : `descriptives_and_univariate`, `target_analysis`, `bivariate`, `associations`, `multivariate`, `finalize`. Les fonctions difficiles sont affichables sous chaque étape via `inspect.getsource()`. `record()` exporte une figure et ses cinq commentaires ; `show_figures()` affiche l’image puis immédiatement représentation, observation, hypothèse, limites et utilité. Les mêmes contenus figurent dans le rapport, et les données de tracé sont exportées en tableaux.

Deux problèmes de calcul/tracé ont été corrigés avant livraison : la heatmap refusait le tableau nullable converti implicitement en objets ; seule la copie de tracé passe en flottants ordinaires, avec cellules inconnues toujours NA. Surtout, multiplier des sommes restées en Int8 par 100 produisait des débordements dans les taux multivariés. Toutes les formules convertissent désormais explicitement les départs en flottants avant multiplication. Un test recalcule chaque taux exporté depuis ses comptes et impose [0,100]. L’affichage Markdown a également été corrigé pour produire de vrais paragraphes sous les images. Les p-values sont affichées avec chiffres significatifs, sans arrondir une petite valeur à zéro.

**11 tests ciblés réussis**, sept cellules exécutées dans un noyau neuf sous barrière de lecture, 57 PNG décodables et 57 séries de cinq commentaires. Les tests portent sur un exemple de statistiques vérifiable à la main, les dénominateurs, Holm, le chi-deux et V d’une contingence connue, l’invariance à la répétition des copies, les attendus faibles, les groupes incomplets, la heatmap, les lectures autorisées, les commentaires et les taux exportés. Les anciens audits globaux ne sont pas relancés pour cette EDA. Les avertissements Windows/Jupyter de transport et de boucle événementielle n’ont pas empêché l’exécution ; ils restent consignés dans la sortie de commande.

Reproduction depuis la racine :

```powershell
.\.venv\Scripts\python.exe -m notebook notebooks/05_EDA_HumanForYou.ipynb
# Sélectionner Python (HumanForYou), puis redémarrer et tout exécuter.
# Ou exécution automatisée et tests ciblés :
.\.venv\Scripts\python.exe src/verify_eda.py
```

Les CSV traités et partitions doivent déjà exister localement, après les étapes précédentes. Aucun nouveau logiciel ni bibliothèque n’a été ajouté. Les 57 figures scientifiques standard sont exportables ; les planches de revue restent locales. `verification_etape_07.json` conserve les preuves d’exécution et d’intégrité.

## Éthique, limites et suite

Le statut matrimonial, le sexe/genre et l’âge peuvent être descriptivement associés à la cible sans être des critères légitimes d’action RH ou de scoring. Les badgeages ne mesurent ni productivité ni heures supplémentaires ; les réponses manquantes peuvent refléter un processus de collecte. Aucune observation ne justifie une sanction, un suivi individuel ou une décision automatique. Les choix de variables personnelles et d’indicateurs de non-réponse restent à justifier et à comparer sur développement.

L’étape suivante pourra construire des pipelines appris dans chaque pli de validation groupée, puis comparer A/B sur les mêmes plis. Cette EDA ne choisit ni variables finales, ni modèle, ni hyperparamètres, ni seuil de classification. Aucun imputeur, scaler ou modèle n’a été ajusté.

Questions de jury : pourquoi une p-value faible ne prouve-t-elle pas un effet RH ? Pourquoi conserver StdDailyHours malgré un faible écart ? Pourquoi 1 176 unités pour les tests et 3 528 salariés pour les distributions ? Les réponses se trouvent dans les distinctions entre association/causalité, effet marginal/prédiction et copies/indépendance explicitées ci-dessus.
