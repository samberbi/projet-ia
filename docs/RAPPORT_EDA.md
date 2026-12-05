# EDA HumanForYou — développement exclusivement

Exécution UTC : 2026-12-05T14:55:53.592807+00:00. 3528 salariés, 1176 groupes ; aucune lecture analytique du test.

## Périmètre et source pédagogique

Le fichier WS_Exploratory_Data_Analysis_Etudiant.ipynb n'a pas été fourni ni retrouvé. L'utilisateur a précisé attendre la création du notebook HumanForYou : les notions demandées sont expliquées dans 05_EDA_HumanForYou.ipynb, sans prétendre avoir consulté le workshop officiel. Aucun document supplémentaire n'a été nécessaire.

## Cible et contexte

| attrition | libelle | salaries | groupes | proportion | pourcentage |
| --- | --- | --- | --- | --- | --- |
| 0 | Restants | 2958 | 986 | 0.8384353741496599 | 83.84353741496598 |
| 1 | Partants | 570 | 190 | 0.16156462585034015 | 16.156462585034014 |

Les ~15 % et ~4 000 salariés du contexte sont des estimations de l'énoncé ; les chiffres ci-dessus décrivent le sous-ensemble de développement généré. Ils ne sont pas un recensement réel de l'entreprise ni des résultats du test final.

## Description et variables constantes

| variable | valeur | effectif |
| --- | --- | --- |
| employee_count | 1 | 3528 |
| over_18 | Y | 3528 |
| standard_hours | 8.0 | 3528 |
| IncompletePunchCount | 0 | 3528 |

Les 38 caractéristiques sont couvertes par les tableaux. Les constantes sont documentées sans générer des histogrammes vides d'information. Moyenne, médiane, modes complets, variance/écart-type ddof=1, extrêmes, quartiles, IQR, asymétrie, fréquences et proportions sont exportés. Les codes ordinaux reçoivent des fréquences et ne sont pas traités comme des quantités métriques par principe.

## Associations descriptives et hypothèses

| variable | observation_confirmee_dans_developpement | hypothese | insuffisant | decision |
| --- | --- | --- | --- | --- |
| age | Moyenne partants−restants : -3.55317 années | Association professionnelle ou confusion à examiner | Pas de causalité, de performance ou de seuil d'utilité établi | Conserver comme candidat à comparer dans les plis groupés ; aucune sélection définitive |
| total_working_years | Moyenne partants−restants : -3.29097 années | Association professionnelle ou confusion à examiner | Pas de causalité, de performance ou de seuil d'utilité établi | Conserver comme candidat à comparer dans les plis groupés ; aucune sélection définitive |
| monthly_income | Moyenne partants−restants : -6740.45 INR/mois selon CESI | Association professionnelle ou confusion à examiner | Pas de causalité, de performance ou de seuil d'utilité établi | Conserver comme candidat à comparer dans les plis groupés ; aucune sélection définitive |
| years_at_company | Moyenne partants−restants : -2.17235 années | Association professionnelle ou confusion à examiner | Pas de causalité, de performance ou de seuil d'utilité établi | Conserver comme candidat à comparer dans les plis groupés ; aucune sélection définitive |
| years_with_current_manager | Moyenne partants−restants : -1.42194 années | Association professionnelle ou confusion à examiner | Pas de causalité, de performance ou de seuil d'utilité établi | Conserver comme candidat à comparer dans les plis groupés ; aucune sélection définitive |
| AverageDailyHours | Moyenne partants−restants : 0.774776 heures de présence | Association professionnelle ou confusion à examiner | Pas de causalité, de performance ou de seuil d'utilité établi | Conserver comme candidat à comparer dans les plis groupés ; aucune sélection définitive |
| StdDailyHours | Moyenne partants−restants : 0.000372702 heures de présence | Association professionnelle ou confusion à examiner | Pas de causalité, de performance ou de seuil d'utilité établi | Conserver comme candidat à comparer dans les plis groupés ; aucune sélection définitive |
| job_role | Taux de départ des catégories renseignées n≥30/g≥10 : 10.377–25.373 % | Différences de conditions, de carrière ou de sélection des réponses | Comparaison conditionnelle et validation prédictive nécessaires | Ne pas confondre association, causalité et importance prédictive |
| job_satisfaction | Taux de départ des catégories renseignées n≥30/g≥10 : 12.340–23.520 % | Différences de conditions, de carrière ou de sélection des réponses | Comparaison conditionnelle et validation prédictive nécessaires | Ne pas confondre association, causalité et importance prédictive |
| environment_satisfaction | Taux de départ des catégories renseignées n≥30/g≥10 : 13.556–26.034 % | Différences de conditions, de carrière ou de sélection des réponses | Comparaison conditionnelle et validation prédictive nécessaires | Ne pas confondre association, causalité et importance prédictive |
| work_life_balance | Taux de départ des catégories renseignées n≥30/g≥10 : 14.508–31.414 % | Différences de conditions, de carrière ou de sélection des réponses | Comparaison conditionnelle et validation prédictive nécessaires | Ne pas confondre association, causalité et importance prédictive |
| business_travel | Taux de départ des catégories renseignées n≥30/g≥10 : 7.438–24.312 % | Différences de conditions, de carrière ou de sélection des réponses | Comparaison conditionnelle et validation prédictive nécessaires | Ne pas confondre association, causalité et importance prédictive |
| training_times_last_year | Taux de départ des catégories renseignées n≥30/g≥10 : 8.163–17.903 % | Différences de conditions, de carrière ou de sélection des réponses | Comparaison conditionnelle et validation prédictive nécessaires | Ne pas confondre association, causalité et importance prédictive |
| job_involvement | Taux de départ des catégories renseignées n≥30/g≥10 : 15.044–21.875 % | Différences de conditions, de carrière ou de sélection des réponses | Comparaison conditionnelle et validation prédictive nécessaires | Ne pas confondre association, causalité et importance prédictive |

Ces lignes ne constituent pas un classement prédictif. Les petits coefficients ne prouvent pas une inutilité ; les fortes associations ne démontrent ni causalité ni robustesse hors validation. Les salaires hauts plausibles et les NA restent inchangés. Aucune sélection finale, imputation, transformation apprise ou modélisation n'est effectuée.

## Chi-deux et V de Cramér

| variable | groupes_utilises | groupes_exclus_manquants_ou_divergents | chi2 | ddl | attendu_min | p_brut | V_Cramer | test_realise | raison | p_Holm | seuil_exploratoire_alpha | sous_alpha_apres_Holm |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| business_travel | 1176 | 0 | 17.954438 | 2.0 | 19.54932 | 0.0001263 | 0.123561 | True | Attendus >=5 ; indépendance entre groupes supposée, non démontrée ; exploratoire | 0.001641 | 0.05 | True |
| department | 1176 | 0 | 8.61899 | 2.0 | 8.401361 | 0.01344 | 0.08561 | True | Attendus >=5 ; indépendance entre groupes supposée, non démontrée ; exploratoire | 0.121 | 0.05 | False |
| education | 1176 | 0 | 0.773995 | 4.0 | 6.139456 | 0.9419 | 0.025655 | True | Attendus >=5 ; indépendance entre groupes supposée, non démontrée ; exploratoire | 1 | 0.05 | False |
| education_field | 1176 | 0 | nan | nan | 3.392857 | Non calculé | nan | False | Effectif attendu <5 : chi-deux asymptotique et V non rapportés | Non calculé | 0.05 | False |
| gender | 1176 | 0 | 0.648044 | 1.0 | 74.965986 | 0.4208 | 0.023475 | True | Attendus >=5 ; indépendance entre groupes supposée, non démontrée ; exploratoire | 1 | 0.05 | False |
| job_level | 1176 | 0 | 1.00921 | 4.0 | 9.209184 | 0.9084 | 0.029295 | True | Attendus >=5 ; indépendance entre groupes supposée, non démontrée ; exploratoire | 1 | 0.05 | False |
| job_role | 1176 | 0 | 9.932404 | 8.0 | 7.108844 | 0.2698 | 0.091902 | True | Attendus >=5 ; indépendance entre groupes supposée, non démontrée ; exploratoire | 1 | 0.05 | False |
| marital_status | 1176 | 0 | 35.182428 | 2.0 | 41.037415 | 2.292e-08 | 0.172965 | True | Attendus >=5 ; indépendance entre groupes supposée, non démontrée ; exploratoire | 3.209e-07 | 0.05 | True |
| stock_option_level | 1176 | 0 | 1.161948 | 3.0 | 11.147959 | 0.7621 | 0.031433 | True | Attendus >=5 ; indépendance entre groupes supposée, non démontrée ; exploratoire | 1 | 0.05 | False |
| job_involvement | 1176 | 0 | 2.226869 | 3.0 | 10.340136 | 0.5267 | 0.043515 | True | Attendus >=5 ; indépendance entre groupes supposée, non démontrée ; exploratoire | 1 | 0.05 | False |
| performance_rating | 1176 | 0 | 1.458035 | 1.0 | 31.343537 | 0.2272 | 0.035211 | True | Attendus >=5 ; indépendance entre groupes supposée, non démontrée ; exploratoire | 1 | 0.05 | False |
| environment_satisfaction | 1158 | 18 | 18.883804 | 3.0 | 34.905009 | 0.0002889 | 0.1277 | True | Attendus >=5 ; indépendance entre groupes supposée, non démontrée ; exploratoire | 0.003467 | 0.05 | True |
| job_satisfaction | 1164 | 12 | 12.672467 | 3.0 | 35.234536 | 0.005401 | 0.104341 | True | Attendus >=5 ; indépendance entre groupes supposée, non démontrée ; exploratoire | 0.05401 | 0.05 | False |
| work_life_balance | 1146 | 30 | 13.011334 | 3.0 | 10.280105 | 0.004612 | 0.106554 | True | Attendus >=5 ; indépendance entre groupes supposée, non démontrée ; exploratoire | 0.05073 | 0.05 | False |
| training_times_last_year | 1176 | 0 | 5.553541 | 6.0 | 6.947279 | 0.475 | 0.06872 | True | Attendus >=5 ; indépendance entre groupes supposée, non démontrée ; exploratoire | 1 | 0.05 | False |

Les 3 528 lignes ne sont pas prises comme autant de preuves indépendantes. Chaque test catégoriel utilise une observation par groupe seulement si toutes ses copies ont la même valeur renseignée ; un groupe avec NA ou divergence est exclu pour cette variable, sans imputation entre copies. La cible doit être cohérente dans le groupe. Une indépendance résiduelle entre groupes est supposée, pas démontrée par les données générées.

Le chi-deux asymptotique sans correction de continuité n'est effectué que si chaque attendu est ≥5 et les deux classes présentes. Sinon, p-value et V restent non rapportés avec la raison. Holm corrige uniquement la famille des tests effectivement admissibles ; alpha 0,05 est exploratoire. Une p-value n'est ni la probabilité que l'hypothèse nulle soit vraie, ni une mesure d'importance pratique, ni un filtre automatique de variables. Le V décrit une taille d'association nominale, sans signe ni preuve causale.

## Redondance, multivarié et biais

Les corrélations Pearson/Spearman et leurs limites sont détaillées dans les commentaires des figures. Les matrices complètes, effectifs de paires et identités de badgeage sont conservés. Les analyses conditionnelles salaire/niveau, ancienneté/métier, présence/satisfaction et satisfaction/évolution cherchent une variation entre strates sans prétendre isoler tous les facteurs de confusion. Les cellules n<30 ou g<10 sont signalées comme descriptivement fragiles, pas testées par un seuil de significativité universel.

Aucun plafonnement réel de salaire n'est déduit d'un maximum ; un ratio borné à 0/1 n'est pas une troncature artificielle. L'absence des scores de performance 1/2 et la concentration de codes demandent une vérification du processus d'évaluation/génération. YearsSinceLastPromotion garde son ambiguïté promotion/augmentation ; formations en jours selon CESI, avec réserve sur le nom en occurrences.

## Registre des graphiques et commentaires

Chaque figure ci-dessous est suivie directement des cinq éléments demandés, calculés ou contextualisés à partir du développement. Les mêmes commentaires sont sous les images dans le notebook.

### Âge

![Âge](../results/figures/eda/uni_age.png)

1. Histogramme et boxplot de la même variable quantitative, hors NA.

2. Moyenne 36.69, médiane 35, Q1–Q3 30–43 années ; 0 signaux IQR. Coefficient d'asymétrie 0.447 (asymétrie modérée selon le coefficient). Maximum 60, observé 9 fois (0.26 %).

3. Des sous-populations de postes ou de carrière peuvent contribuer à la forme ; une accumulation au maximum peut être une borne naturelle ou une collecte plafonnée, à vérifier.

4. Atypiques ≠ erreurs ; aucune suppression. Un maximum observé ne prouve pas un plafonnement. Les seuils ±0,5 de skewness sont une aide de lecture, pas un test. Profils répétés et données générées.

5. Décrire les échelles et envisager des méthodes robustes ou transformations à valider dans les plis, sans en ajuster ici.

### Déplacements professionnels

![Déplacements professionnels](../results/figures/eda/uni_business_travel.png)

1. Countplot et fréquence relative sur tous les salariés de développement, NA inclus comme étiquette d'affichage.

2. Modalité la plus fréquente : Travel_Rarely (2511 salariés, 71.17 %). 0 NA, affichés séparément ; 3 modalités renseignées.

3. Une concentration peut refléter l'organisation ou le mécanisme de génération/évaluation ; elle ne démontre pas une cause de départ ni un effet plafond.

4. Codes ordinaux sans distances métriques certifiées. L'étiquette <Manquant> ne remplit pas les données. Petites modalités et profils répétés limitent les inférences.

5. Repérer modalités rares, codages et besoins d'explication ; le futur encodage sera appris dans les plis de développement.

### Département

![Département](../results/figures/eda/uni_department.png)

1. Countplot et fréquence relative sur tous les salariés de développement, NA inclus comme étiquette d'affichage.

2. Modalité la plus fréquente : Research & Development (2283 salariés, 64.71 %). 0 NA, affichés séparément ; 3 modalités renseignées.

3. Une concentration peut refléter l'organisation ou le mécanisme de génération/évaluation ; elle ne démontre pas une cause de départ ni un effet plafond.

4. Codes ordinaux sans distances métriques certifiées. L'étiquette <Manquant> ne remplit pas les données. Petites modalités et profils répétés limitent les inférences.

5. Repérer modalités rares, codages et besoins d'explication ; le futur encodage sera appris dans les plis de développement.

### Distance domicile/entreprise

![Distance domicile/entreprise](../results/figures/eda/uni_distance_from_home.png)

1. Histogramme et boxplot de la même variable quantitative, hors NA.

2. Moyenne 9.189, médiane 7, Q1–Q3 2–14 km selon CESI ; 0 signaux IQR. Coefficient d'asymétrie 0.929 (queue à droite). Maximum 29, observé 54 fois (1.53 %).

3. Des sous-populations de postes ou de carrière peuvent contribuer à la forme ; une accumulation au maximum peut être une borne naturelle ou une collecte plafonnée, à vérifier.

4. Atypiques ≠ erreurs ; aucune suppression. Un maximum observé ne prouve pas un plafonnement. Les seuils ±0,5 de skewness sont une aide de lecture, pas un test. Profils répétés et données générées.

5. Décrire les échelles et envisager des méthodes robustes ou transformations à valider dans les plis, sans en ajuster ici.

### Niveau d'études

![Niveau d'études](../results/figures/eda/uni_education.png)

1. Countplot et fréquence relative sur tous les salariés de développement, NA inclus comme étiquette d'affichage.

2. Modalité la plus fréquente : 3 (1389 salariés, 39.37 %). 0 NA, affichés séparément ; 5 modalités renseignées.

3. Une concentration peut refléter l'organisation ou le mécanisme de génération/évaluation ; elle ne démontre pas une cause de départ ni un effet plafond.

4. Codes ordinaux sans distances métriques certifiées. L'étiquette <Manquant> ne remplit pas les données. Petites modalités et profils répétés limitent les inférences.

5. Repérer modalités rares, codages et besoins d'explication ; le futur encodage sera appris dans les plis de développement.

### Domaine d'étude

![Domaine d'étude](../results/figures/eda/uni_education_field.png)

1. Countplot et fréquence relative sur tous les salariés de développement, NA inclus comme étiquette d'affichage.

2. Modalité la plus fréquente : Life Sciences (1443 salariés, 40.90 %). 0 NA, affichés séparément ; 6 modalités renseignées.

3. Une concentration peut refléter l'organisation ou le mécanisme de génération/évaluation ; elle ne démontre pas une cause de départ ni un effet plafond.

4. Codes ordinaux sans distances métriques certifiées. L'étiquette <Manquant> ne remplit pas les données. Petites modalités et profils répétés limitent les inférences.

5. Repérer modalités rares, codages et besoins d'explication ; le futur encodage sera appris dans les plis de développement.

### Sexe/genre déclaré

![Sexe/genre déclaré](../results/figures/eda/uni_gender.png)

1. Countplot et fréquence relative sur tous les salariés de développement, NA inclus comme étiquette d'affichage.

2. Modalité la plus fréquente : Male (2136 salariés, 60.54 %). 0 NA, affichés séparément ; 2 modalités renseignées.

3. Une concentration peut refléter l'organisation ou le mécanisme de génération/évaluation ; elle ne démontre pas une cause de départ ni un effet plafond.

4. Codes ordinaux sans distances métriques certifiées. L'étiquette <Manquant> ne remplit pas les données. Petites modalités et profils répétés limitent les inférences.

5. Repérer modalités rares, codages et besoins d'explication ; le futur encodage sera appris dans les plis de développement.

### Niveau hiérarchique

![Niveau hiérarchique](../results/figures/eda/uni_job_level.png)

1. Countplot et fréquence relative sur tous les salariés de développement, NA inclus comme étiquette d'affichage.

2. Modalité la plus fréquente : 1 (1332 salariés, 37.76 %). 0 NA, affichés séparément ; 5 modalités renseignées.

3. Une concentration peut refléter l'organisation ou le mécanisme de génération/évaluation ; elle ne démontre pas une cause de départ ni un effet plafond.

4. Codes ordinaux sans distances métriques certifiées. L'étiquette <Manquant> ne remplit pas les données. Petites modalités et profils répétés limitent les inférences.

5. Repérer modalités rares, codages et besoins d'explication ; le futur encodage sera appris dans les plis de développement.

### Métier

![Métier](../results/figures/eda/uni_job_role.png)

1. Countplot et fréquence relative sur tous les salariés de développement, NA inclus comme étiquette d'affichage.

2. Modalité la plus fréquente : Sales Executive (762 salariés, 21.60 %). 0 NA, affichés séparément ; 9 modalités renseignées.

3. Une concentration peut refléter l'organisation ou le mécanisme de génération/évaluation ; elle ne démontre pas une cause de départ ni un effet plafond.

4. Codes ordinaux sans distances métriques certifiées. L'étiquette <Manquant> ne remplit pas les données. Petites modalités et profils répétés limitent les inférences.

5. Repérer modalités rares, codages et besoins d'explication ; le futur encodage sera appris dans les plis de développement.

### Statut matrimonial

![Statut matrimonial](../results/figures/eda/uni_marital_status.png)

1. Countplot et fréquence relative sur tous les salariés de développement, NA inclus comme étiquette d'affichage.

2. Modalité la plus fréquente : Married (1608 salariés, 45.58 %). 0 NA, affichés séparément ; 3 modalités renseignées.

3. Une concentration peut refléter l'organisation ou le mécanisme de génération/évaluation ; elle ne démontre pas une cause de départ ni un effet plafond.

4. Codes ordinaux sans distances métriques certifiées. L'étiquette <Manquant> ne remplit pas les données. Petites modalités et profils répétés limitent les inférences.

5. Repérer modalités rares, codages et besoins d'explication ; le futur encodage sera appris dans les plis de développement.

### Salaire mensuel

![Salaire mensuel](../results/figures/eda/uni_monthly_income.png)

1. Histogramme et boxplot de la même variable quantitative, hors NA.

2. Moyenne 6.476e+04, médiane 4.908e+04, Q1–Q3 2.974e+04–8.384e+04 INR/mois selon CESI ; 261 signaux IQR. Coefficient d'asymétrie 1.381 (queue à droite). Maximum 1.994e+05, observé 3 fois (0.09 %).

3. Des sous-populations de postes ou de carrière peuvent contribuer à la forme ; une accumulation au maximum peut être une borne naturelle ou une collecte plafonnée, à vérifier.

4. Atypiques ≠ erreurs ; aucune suppression. Un maximum observé ne prouve pas un plafonnement. Les seuils ±0,5 de skewness sont une aide de lecture, pas un test. Profils répétés et données générées.

5. Décrire les échelles et envisager des méthodes robustes ou transformations à valider dans les plis, sans en ajuster ici.

### Entreprises précédentes

![Entreprises précédentes](../results/figures/eda/uni_num_companies_worked.png)

1. Histogramme et boxplot de la même variable quantitative, hors NA.

2. Moyenne 2.653, médiane 2, Q1–Q3 1–4 entreprises ; 123 signaux IQR. Coefficient d'asymétrie 1.062 (queue à droite). Maximum 9, observé 123 fois (3.50 %).

3. Des sous-populations de postes ou de carrière peuvent contribuer à la forme ; une accumulation au maximum peut être une borne naturelle ou une collecte plafonnée, à vérifier.

4. Atypiques ≠ erreurs ; aucune suppression. Un maximum observé ne prouve pas un plafonnement. Les seuils ±0,5 de skewness sont une aide de lecture, pas un test. Profils répétés et données générées.

5. Décrire les échelles et envisager des méthodes robustes ou transformations à valider dans les plis, sans en ajuster ici.

### Augmentation salariale

![Augmentation salariale](../results/figures/eda/uni_percent_salary_hike.png)

1. Histogramme et boxplot de la même variable quantitative, hors NA.

2. Moyenne 15.31, médiane 14, Q1–Q3 12–18 % ; 0 signaux IQR. Coefficient d'asymétrie 0.800 (queue à droite). Maximum 25, observé 51 fois (1.45 %).

3. Des sous-populations de postes ou de carrière peuvent contribuer à la forme ; une accumulation au maximum peut être une borne naturelle ou une collecte plafonnée, à vérifier.

4. Atypiques ≠ erreurs ; aucune suppression. Un maximum observé ne prouve pas un plafonnement. Les seuils ±0,5 de skewness sont une aide de lecture, pas un test. Profils répétés et données générées.

5. Décrire les échelles et envisager des méthodes robustes ou transformations à valider dans les plis, sans en ajuster ici.

### Niveau d'actions

![Niveau d'actions](../results/figures/eda/uni_stock_option_level.png)

1. Countplot et fréquence relative sur tous les salariés de développement, NA inclus comme étiquette d'affichage.

2. Modalité la plus fréquente : 0 (1494 salariés, 42.35 %). 0 NA, affichés séparément ; 4 modalités renseignées.

3. Une concentration peut refléter l'organisation ou le mécanisme de génération/évaluation ; elle ne démontre pas une cause de départ ni un effet plafond.

4. Codes ordinaux sans distances métriques certifiées. L'étiquette <Manquant> ne remplit pas les données. Petites modalités et profils répétés limitent les inférences.

5. Repérer modalités rares, codages et besoins d'explication ; le futur encodage sera appris dans les plis de développement.

### Expérience professionnelle

![Expérience professionnelle](../results/figures/eda/uni_total_working_years.png)

1. Histogramme et boxplot de la même variable quantitative, hors NA.

2. Moyenne 11.15, médiane 9, Q1–Q3 6–15 années ; 156 signaux IQR. Coefficient d'asymétrie 1.177 (queue à droite). Maximum 40, observé 6 fois (0.17 %).

3. Des sous-populations de postes ou de carrière peuvent contribuer à la forme ; une accumulation au maximum peut être une borne naturelle ou une collecte plafonnée, à vérifier.

4. Atypiques ≠ erreurs ; aucune suppression. Un maximum observé ne prouve pas un plafonnement. Les seuils ±0,5 de skewness sont une aide de lecture, pas un test. Profils répétés et données générées.

5. Décrire les échelles et envisager des méthodes robustes ou transformations à valider dans les plis, sans en ajuster ici.

### Formation en 2015

![Formation en 2015](../results/figures/eda/uni_training_times_last_year.png)

1. Histogramme et boxplot de la même variable quantitative, hors NA.

2. Moyenne 2.8, médiane 3, Q1–Q3 2–3 jours selon CESI (unité à confirmer) ; 579 signaux IQR. Coefficient d'asymétrie 0.539 (queue à droite). Maximum 6, observé 147 fois (4.17 %).

3. Des sous-populations de postes ou de carrière peuvent contribuer à la forme ; une accumulation au maximum peut être une borne naturelle ou une collecte plafonnée, à vérifier.

4. Atypiques ≠ erreurs ; aucune suppression. Un maximum observé ne prouve pas un plafonnement. Les seuils ±0,5 de skewness sont une aide de lecture, pas un test. Profils répétés et données générées.

5. Décrire les échelles et envisager des méthodes robustes ou transformations à valider dans les plis, sans en ajuster ici.

### Ancienneté

![Ancienneté](../results/figures/eda/uni_years_at_company.png)

1. Histogramme et boxplot de la même variable quantitative, hors NA.

2. Moyenne 6.99, médiane 5, Q1–Q3 3–9 années ; 240 signaux IQR. Coefficient d'asymétrie 1.822 (queue à droite). Maximum 40, observé 3 fois (0.09 %).

3. Des sous-populations de postes ou de carrière peuvent contribuer à la forme ; une accumulation au maximum peut être une borne naturelle ou une collecte plafonnée, à vérifier.

4. Atypiques ≠ erreurs ; aucune suppression. Un maximum observé ne prouve pas un plafonnement. Les seuils ±0,5 de skewness sont une aide de lecture, pas un test. Profils répétés et données générées.

5. Décrire les échelles et envisager des méthodes robustes ou transformations à valider dans les plis, sans en ajuster ici.

### Années depuis évolution (sens à confirmer)

![Années depuis évolution (sens à confirmer)](../results/figures/eda/uni_years_since_last_promotion.png)

1. Histogramme et boxplot de la même variable quantitative, hors NA.

2. Moyenne 2.189, médiane 1, Q1–Q3 0–3 années ; 252 signaux IQR. Coefficient d'asymétrie 2.006 (queue à droite). Maximum 15, observé 36 fois (1.02 %).

3. Des sous-populations de postes ou de carrière peuvent contribuer à la forme ; une accumulation au maximum peut être une borne naturelle ou une collecte plafonnée, à vérifier.

4. Atypiques ≠ erreurs ; aucune suppression. Un maximum observé ne prouve pas un plafonnement. Les seuils ±0,5 de skewness sont une aide de lecture, pas un test. Profils répétés et données générées.

5. Décrire les échelles et envisager des méthodes robustes ou transformations à valider dans les plis, sans en ajuster ici.

### Années avec le manager

![Années avec le manager](../results/figures/eda/uni_years_with_current_manager.png)

1. Histogramme et boxplot de la même variable quantitative, hors NA.

2. Moyenne 4.108, médiane 3, Q1–Q3 2–7 années ; 33 signaux IQR. Coefficient d'asymétrie 0.831 (queue à droite). Maximum 17, observé 18 fois (0.51 %).

3. Des sous-populations de postes ou de carrière peuvent contribuer à la forme ; une accumulation au maximum peut être une borne naturelle ou une collecte plafonnée, à vérifier.

4. Atypiques ≠ erreurs ; aucune suppression. Un maximum observé ne prouve pas un plafonnement. Les seuils ±0,5 de skewness sont une aide de lecture, pas un test. Profils répétés et données générées.

5. Décrire les échelles et envisager des méthodes robustes ou transformations à valider dans les plis, sans en ajuster ici.

### Implication évaluée

![Implication évaluée](../results/figures/eda/uni_job_involvement.png)

1. Countplot et fréquence relative sur tous les salariés de développement, NA inclus comme étiquette d'affichage.

2. Modalité la plus fréquente : 3 (2109 salariés, 59.78 %). 0 NA, affichés séparément ; 4 modalités renseignées.

3. Une concentration peut refléter l'organisation ou le mécanisme de génération/évaluation ; elle ne démontre pas une cause de départ ni un effet plafond.

4. Codes ordinaux sans distances métriques certifiées. L'étiquette <Manquant> ne remplit pas les données. Petites modalités et profils répétés limitent les inférences.

5. Repérer modalités rares, codages et besoins d'explication ; le futur encodage sera appris dans les plis de développement.

### Performance évaluée

![Performance évaluée](../results/figures/eda/uni_performance_rating.png)

1. Countplot et fréquence relative sur tous les salariés de développement, NA inclus comme étiquette d'affichage.

2. Modalité la plus fréquente : 3 (2946 salariés, 83.50 %). 0 NA, affichés séparément ; 2 modalités renseignées. Seules les notes 3 et 4 sont observées, malgré le domaine annoncé 1–4.

3. Une concentration peut refléter l'organisation ou le mécanisme de génération/évaluation ; elle ne démontre pas une cause de départ ni un effet plafond.

4. Codes ordinaux sans distances métriques certifiées. L'étiquette <Manquant> ne remplit pas les données. Petites modalités et profils répétés limitent les inférences.

5. Repérer modalités rares, codages et besoins d'explication ; le futur encodage sera appris dans les plis de développement.

### Satisfaction de l'environnement

![Satisfaction de l'environnement](../results/figures/eda/uni_environment_satisfaction.png)

1. Countplot et fréquence relative sur tous les salariés de développement, NA inclus comme étiquette d'affichage.

2. Modalité la plus fréquente : 3 (1081 salariés, 30.64 %). 19 NA, affichés séparément ; 4 modalités renseignées.

3. Une concentration peut refléter l'organisation ou le mécanisme de génération/évaluation ; elle ne démontre pas une cause de départ ni un effet plafond.

4. Codes ordinaux sans distances métriques certifiées. L'étiquette <Manquant> ne remplit pas les données. Petites modalités et profils répétés limitent les inférences.

5. Repérer modalités rares, codages et besoins d'explication ; le futur encodage sera appris dans les plis de développement.

### Satisfaction au travail

![Satisfaction au travail](../results/figures/eda/uni_job_satisfaction.png)

1. Countplot et fréquence relative sur tous les salariés de développement, NA inclus comme étiquette d'affichage.

2. Modalité la plus fréquente : 4 (1094 salariés, 31.01 %). 14 NA, affichés séparément ; 4 modalités renseignées.

3. Une concentration peut refléter l'organisation ou le mécanisme de génération/évaluation ; elle ne démontre pas une cause de départ ni un effet plafond.

4. Codes ordinaux sans distances métriques certifiées. L'étiquette <Manquant> ne remplit pas les données. Petites modalités et profils répétés limitent les inférences.

5. Repérer modalités rares, codages et besoins d'explication ; le futur encodage sera appris dans les plis de développement.

### Équilibre vie pro/privée

![Équilibre vie pro/privée](../results/figures/eda/uni_work_life_balance.png)

1. Countplot et fréquence relative sur tous les salariés de développement, NA inclus comme étiquette d'affichage.

2. Modalité la plus fréquente : 3 (2123 salariés, 60.18 %). 33 NA, affichés séparément ; 4 modalités renseignées.

3. Une concentration peut refléter l'organisation ou le mécanisme de génération/évaluation ; elle ne démontre pas une cause de départ ni un effet plafond.

4. Codes ordinaux sans distances métriques certifiées. L'étiquette <Manquant> ne remplit pas les données. Petites modalités et profils répétés limitent les inférences.

5. Repérer modalités rares, codages et besoins d'explication ; le futur encodage sera appris dans les plis de développement.

### Présence quotidienne moyenne

![Présence quotidienne moyenne](../results/figures/eda/uni_AverageDailyHours.png)

1. Histogramme et boxplot de la même variable quantitative, hors NA.

2. Moyenne 7.676, médiane 7.399, Q1–Q3 6.665–8.208 heures de présence ; 158 signaux IQR. Coefficient d'asymétrie 0.895 (queue à droite). Maximum 11.03, observé 1 fois (0.03 %).

3. Des sous-populations de postes ou de carrière peuvent contribuer à la forme ; une accumulation au maximum peut être une borne naturelle ou une collecte plafonnée, à vérifier.

4. Atypiques ≠ erreurs ; aucune suppression. Un maximum observé ne prouve pas un plafonnement. Les seuils ±0,5 de skewness sont une aide de lecture, pas un test. Profils répétés et données générées.

5. Décrire les échelles et envisager des méthodes robustes ou transformations à valider dans les plis, sans en ajuster ici.

### Présence quotidienne médiane

![Présence quotidienne médiane](../results/figures/eda/uni_MedianDailyHours.png)

1. Histogramme et boxplot de la même variable quantitative, hors NA.

2. Moyenne 7.676, médiane 7.401, Q1–Q3 6.658–8.223 heures de présence ; 147 signaux IQR. Coefficient d'asymétrie 0.895 (queue à droite). Maximum 11.05, observé 1 fois (0.03 %).

3. Des sous-populations de postes ou de carrière peuvent contribuer à la forme ; une accumulation au maximum peut être une borne naturelle ou une collecte plafonnée, à vérifier.

4. Atypiques ≠ erreurs ; aucune suppression. Un maximum observé ne prouve pas un plafonnement. Les seuils ±0,5 de skewness sont une aide de lecture, pas un test. Profils répétés et données générées.

5. Décrire les échelles et envisager des méthodes robustes ou transformations à valider dans les plis, sans en ajuster ici.

### Dispersion des durées

![Dispersion des durées](../results/figures/eda/uni_StdDailyHours.png)

1. Histogramme et boxplot de la même variable quantitative, hors NA.

2. Moyenne 0.2995, médiane 0.2995, Q1–Q3 0.2901–0.3087 heures de présence ; 19 signaux IQR. Coefficient d'asymétrie -0.021 (asymétrie modérée selon le coefficient). Maximum 0.3449, observé 1 fois (0.03 %).

3. Des sous-populations de postes ou de carrière peuvent contribuer à la forme ; une accumulation au maximum peut être une borne naturelle ou une collecte plafonnée, à vérifier.

4. Atypiques ≠ erreurs ; aucune suppression. Un maximum observé ne prouve pas un plafonnement. Les seuils ±0,5 de skewness sont une aide de lecture, pas un test. Profils répétés et données générées.

5. Décrire les échelles et envisager des méthodes robustes ou transformations à valider dans les plis, sans en ajuster ici.

### Présence minimale

![Présence minimale](../results/figures/eda/uni_MinDailyHours.png)

1. Histogramme et boxplot de la même variable quantitative, hors NA.

2. Moyenne 6.838, médiane 6.566, Q1–Q3 5.81–7.401 heures de présence ; 127 signaux IQR. Coefficient d'asymétrie 0.882 (queue à droite). Maximum 10.28, observé 1 fois (0.03 %).

3. Des sous-populations de postes ou de carrière peuvent contribuer à la forme ; une accumulation au maximum peut être une borne naturelle ou une collecte plafonnée, à vérifier.

4. Atypiques ≠ erreurs ; aucune suppression. Un maximum observé ne prouve pas un plafonnement. Les seuils ±0,5 de skewness sont une aide de lecture, pas un test. Profils répétés et données générées.

5. Décrire les échelles et envisager des méthodes robustes ou transformations à valider dans les plis, sans en ajuster ici.

### Présence maximale

![Présence maximale](../results/figures/eda/uni_MaxDailyHours.png)

1. Histogramme et boxplot de la même variable quantitative, hors NA.

2. Moyenne 8.517, médiane 8.241, Q1–Q3 7.514–9.086 heures de présence ; 144 signaux IQR. Coefficient d'asymétrie 0.886 (queue à droite). Maximum 12.09, observé 1 fois (0.03 %).

3. Des sous-populations de postes ou de carrière peuvent contribuer à la forme ; une accumulation au maximum peut être une borne naturelle ou une collecte plafonnée, à vérifier.

4. Atypiques ≠ erreurs ; aucune suppression. Un maximum observé ne prouve pas un plafonnement. Les seuils ±0,5 de skewness sont une aide de lecture, pas un test. Profils répétés et données générées.

5. Décrire les échelles et envisager des méthodes robustes ou transformations à valider dans les plis, sans en ajuster ici.

### Nombre de journées valides

![Nombre de journées valides](../results/figures/eda/uni_ValidDaysCount.png)

1. Histogramme et boxplot de la même variable quantitative, hors NA.

2. Moyenne 236.2, médiane 236, Q1–Q3 232–241 journées ; 0 signaux IQR. Coefficient d'asymétrie 0.004 (asymétrie modérée selon le coefficient). Maximum 248, observé 7 fois (0.20 %).

3. Des sous-populations de postes ou de carrière peuvent contribuer à la forme ; une accumulation au maximum peut être une borne naturelle ou une collecte plafonnée, à vérifier.

4. Atypiques ≠ erreurs ; aucune suppression. Un maximum observé ne prouve pas un plafonnement. Les seuils ±0,5 de skewness sont une aide de lecture, pas un test. Profils répétés et données générées.

5. Décrire les échelles et envisager des méthodes robustes ou transformations à valider dans les plis, sans en ajuster ici.

### Nombre de journées >9 h

![Nombre de journées >9 h](../results/figures/eda/uni_LongDaysCount.png)

1. Histogramme et boxplot de la même variable quantitative, hors NA.

2. Moyenne 42.64, médiane 0, Q1–Q3 0–1 journées ; 861 signaux IQR. Coefficient d'asymétrie 1.674 (queue à droite). Maximum 248, observé 7 fois (0.20 %).

3. Des sous-populations de postes ou de carrière peuvent contribuer à la forme ; une accumulation au maximum peut être une borne naturelle ou une collecte plafonnée, à vérifier.

4. Atypiques ≠ erreurs ; aucune suppression. Un maximum observé ne prouve pas un plafonnement. Les seuils ±0,5 de skewness sont une aide de lecture, pas un test. Profils répétés et données générées.

5. Décrire les échelles et envisager des méthodes robustes ou transformations à valider dans les plis, sans en ajuster ici.

### Proportion de journées >9 h

![Proportion de journées >9 h](../results/figures/eda/uni_LongDaysRatio.png)

1. Histogramme et boxplot de la même variable quantitative, hors NA.

2. Moyenne 0.1787, médiane 0, Q1–Q3 0–0.004353 proportion 0–1 ; 861 signaux IQR. Coefficient d'asymétrie 1.671 (queue à droite). Maximum 1, observé 379 fois (10.74 %).

3. Des sous-populations de postes ou de carrière peuvent contribuer à la forme ; une accumulation au maximum peut être une borne naturelle ou une collecte plafonnée, à vérifier.

4. Atypiques ≠ erreurs ; aucune suppression. Un maximum observé ne prouve pas un plafonnement. Les seuils ±0,5 de skewness sont une aide de lecture, pas un test. Profils répétés et données générées.

5. Décrire les échelles et envisager des méthodes robustes ou transformations à valider dans les plis, sans en ajuster ici.

### Heure moyenne d'arrivée

![Heure moyenne d'arrivée](../results/figures/eda/uni_AverageArrivalTime.png)

1. Histogramme et boxplot de la même variable quantitative, hors NA.

2. Moyenne 10, médiane 10, Q1–Q3 9.988–10.01 heures depuis minuit ; 39 signaux IQR. Coefficient d'asymétrie 0.005 (asymétrie modérée selon le coefficient). Maximum 10.08, observé 1 fois (0.03 %).

3. Des sous-populations de postes ou de carrière peuvent contribuer à la forme ; une accumulation au maximum peut être une borne naturelle ou une collecte plafonnée, à vérifier.

4. Atypiques ≠ erreurs ; aucune suppression. Un maximum observé ne prouve pas un plafonnement. Les seuils ±0,5 de skewness sont une aide de lecture, pas un test. Profils répétés et données générées.

5. Décrire les échelles et envisager des méthodes robustes ou transformations à valider dans les plis, sans en ajuster ici.

### Heure moyenne de départ

![Heure moyenne de départ](../results/figures/eda/uni_AverageDepartureTime.png)

1. Histogramme et boxplot de la même variable quantitative, hors NA.

2. Moyenne 17.68, médiane 17.4, Q1–Q3 16.66–18.22 heures depuis minuit ; 151 signaux IQR. Coefficient d'asymétrie 0.896 (queue à droite). Maximum 21.07, observé 1 fois (0.03 %).

3. Des sous-populations de postes ou de carrière peuvent contribuer à la forme ; une accumulation au maximum peut être une borne naturelle ou une collecte plafonnée, à vérifier.

4. Atypiques ≠ erreurs ; aucune suppression. Un maximum observé ne prouve pas un plafonnement. Les seuils ±0,5 de skewness sont une aide de lecture, pas un test. Profils répétés et données générées.

5. Décrire les échelles et envisager des méthodes robustes ou transformations à valider dans les plis, sans en ajuster ici.

### Déséquilibre de la cible

![Déséquilibre de la cible](../results/figures/eda/cible_developpement.png)

1. Répartition de la cible binaire dans le seul développement.

2. 2958 restants et 570 partants : 16.1565 % de départs, soit 1.1565 point(s) au-dessus des ~15 % du contexte.

3. Le contexte est une estimation d'entreprise et le développement un sous-ensemble de données générées ; l'écart peut venir de ce cadre et du tirage par groupes.

4. Ce n'est ni le taux du test ni un taux réel certifié de l'entreprise. Ne pas tester une égalité à 15 % comme si le contexte était une population de référence exacte.

5. Préparer des métriques précision/rappel/PR adaptées ; la classe majoritaire seule ne résout pas l'identification des départs.

### Âge / Attrition

![Âge / Attrition](../results/figures/eda/biv_age.png)

1. Boxplots et distributions normalisées séparément par classe ; les tailles de classe diffèrent.

2. Moyennes restants/partants : 37.264 / 33.711 années ; écart partants−restants -3.5532. Médianes 36 / 32. n=2958/570 renseignés.

3. Une différence peut dépendre du poste, de l'ancienneté, de l'âge ou d'autres conditions ; un chevauchement important reste compatible avec une association utile ou non linéaire.

4. Comparaison descriptive, sans test t naïf sur les copies. Pas d'effet causal ni d'importance pratique fixée sans contexte métier. NA exclus uniquement de ce graphique.

5. Formuler des hypothèses à vérifier par analyses conditionnelles et validation croisée groupée, sans supprimer une variable sur un seul graphique.

### Expérience professionnelle / Attrition

![Expérience professionnelle / Attrition](../results/figures/eda/biv_total_working_years.png)

1. Boxplots et distributions normalisées séparément par classe ; les tailles de classe diffèrent.

2. Moyennes restants/partants : 11.678 / 8.3873 années ; écart partants−restants -3.291. Médianes 10 / 7. n=2953/568 renseignés.

3. Une différence peut dépendre du poste, de l'ancienneté, de l'âge ou d'autres conditions ; un chevauchement important reste compatible avec une association utile ou non linéaire.

4. Comparaison descriptive, sans test t naïf sur les copies. Pas d'effet causal ni d'importance pratique fixée sans contexte métier. NA exclus uniquement de ce graphique.

5. Formuler des hypothèses à vérifier par analyses conditionnelles et validation croisée groupée, sans supprimer une variable sur un seul graphique.

### Salaire mensuel / Attrition

![Salaire mensuel / Attrition](../results/figures/eda/biv_monthly_income.png)

1. Boxplots et distributions normalisées séparément par classe ; les tailles de classe diffèrent.

2. Moyennes restants/partants : 65845 / 59104 INR/mois selon CESI ; écart partants−restants -6740.4. Médianes 49185 / 49040. n=2958/570 renseignés.

3. Une différence peut dépendre du poste, de l'ancienneté, de l'âge ou d'autres conditions ; un chevauchement important reste compatible avec une association utile ou non linéaire.

4. Comparaison descriptive, sans test t naïf sur les copies. Pas d'effet causal ni d'importance pratique fixée sans contexte métier. NA exclus uniquement de ce graphique.

5. Formuler des hypothèses à vérifier par analyses conditionnelles et validation croisée groupée, sans supprimer une variable sur un seul graphique.

### Ancienneté / Attrition

![Ancienneté / Attrition](../results/figures/eda/biv_years_at_company.png)

1. Boxplots et distributions normalisées séparément par classe ; les tailles de classe diffèrent.

2. Moyennes restants/partants : 7.3408 / 5.1684 années ; écart partants−restants -2.1723. Médianes 6 / 3. n=2958/570 renseignés.

3. Une différence peut dépendre du poste, de l'ancienneté, de l'âge ou d'autres conditions ; un chevauchement important reste compatible avec une association utile ou non linéaire.

4. Comparaison descriptive, sans test t naïf sur les copies. Pas d'effet causal ni d'importance pratique fixée sans contexte métier. NA exclus uniquement de ce graphique.

5. Formuler des hypothèses à vérifier par analyses conditionnelles et validation croisée groupée, sans supprimer une variable sur un seul graphique.

### Années avec le manager / Attrition

![Années avec le manager / Attrition](../results/figures/eda/biv_years_with_current_manager.png)

1. Boxplots et distributions normalisées séparément par classe ; les tailles de classe diffèrent.

2. Moyennes restants/partants : 4.3377 / 2.9158 années ; écart partants−restants -1.4219. Médianes 3 / 2. n=2958/570 renseignés.

3. Une différence peut dépendre du poste, de l'ancienneté, de l'âge ou d'autres conditions ; un chevauchement important reste compatible avec une association utile ou non linéaire.

4. Comparaison descriptive, sans test t naïf sur les copies. Pas d'effet causal ni d'importance pratique fixée sans contexte métier. NA exclus uniquement de ce graphique.

5. Formuler des hypothèses à vérifier par analyses conditionnelles et validation croisée groupée, sans supprimer une variable sur un seul graphique.

### Présence quotidienne moyenne / Attrition

![Présence quotidienne moyenne / Attrition](../results/figures/eda/biv_AverageDailyHours.png)

1. Boxplots et distributions normalisées séparément par classe ; les tailles de classe diffèrent.

2. Moyennes restants/partants : 7.5512 / 8.326 heures de présence ; écart partants−restants 0.77478. Médianes 7.3012 / 8.2005. n=2958/570 renseignés.

3. Une différence peut dépendre du poste, de l'ancienneté, de l'âge ou d'autres conditions ; un chevauchement important reste compatible avec une association utile ou non linéaire.

4. Comparaison descriptive, sans test t naïf sur les copies. Pas d'effet causal ni d'importance pratique fixée sans contexte métier. NA exclus uniquement de ce graphique.

5. Formuler des hypothèses à vérifier par analyses conditionnelles et validation croisée groupée, sans supprimer une variable sur un seul graphique.

### Dispersion des durées / Attrition

![Dispersion des durées / Attrition](../results/figures/eda/biv_StdDailyHours.png)

1. Boxplots et distributions normalisées séparément par classe ; les tailles de classe diffèrent.

2. Moyennes restants/partants : 0.29947 / 0.29984 heures de présence ; écart partants−restants 0.0003727. Médianes 0.29951 / 0.29947. n=2958/570 renseignés.

3. Une différence peut dépendre du poste, de l'ancienneté, de l'âge ou d'autres conditions ; un chevauchement important reste compatible avec une association utile ou non linéaire.

4. Comparaison descriptive, sans test t naïf sur les copies. Pas d'effet causal ni d'importance pratique fixée sans contexte métier. NA exclus uniquement de ce graphique.

5. Formuler des hypothèses à vérifier par analyses conditionnelles et validation croisée groupée, sans supprimer une variable sur un seul graphique.

### Métier / Attrition

![Métier / Attrition](../results/figures/eda/biv_job_role.png)

1. Taux de départ par catégorie : nombre de partants divisé par tous les salariés de cette catégorie, avec tailles et groupes distincts.

2. Parmi les catégories renseignées n≥30 et g≥10 : Manufacturing Director = 10.38% (n=318) ; Research Director = 25.37% (n=201). Les comptes exacts figurent sur chaque barre et dans le tableau.

3. Les écarts peuvent refléter conditions professionnelles, ancienneté ou évaluations ; ils motivent des analyses croisées, pas une action causale immédiate.

4. * = n<30 ou moins de 10 groupes, convention de prudence et non seuil de significativité. Pas d'intervalle naïf supposant les copies indépendantes ; NA affichés séparément. Les groupes peuvent apparaître dans plusieurs modalités si le manque diffère entre copies.

5. Prioriser des questions métier et examiner les associations au niveau des groupes ; les différences de taux ne sont pas des importances prédictives.

### Satisfaction au travail / Attrition

![Satisfaction au travail / Attrition](../results/figures/eda/biv_job_satisfaction.png)

1. Taux de départ par catégorie : nombre de partants divisé par tous les salariés de cette catégorie, avec tailles et groupes distincts.

2. Parmi les catégories renseignées n≥30 et g≥10 : 4 = 12.34% (n=1094) ; 1 = 23.52% (n=659). Les comptes exacts figurent sur chaque barre et dans le tableau.

3. Les écarts peuvent refléter conditions professionnelles, ancienneté ou évaluations ; ils motivent des analyses croisées, pas une action causale immédiate.

4. * = n<30 ou moins de 10 groupes, convention de prudence et non seuil de significativité. Pas d'intervalle naïf supposant les copies indépendantes ; NA affichés séparément. Les groupes peuvent apparaître dans plusieurs modalités si le manque diffère entre copies.

5. Prioriser des questions métier et examiner les associations au niveau des groupes ; les différences de taux ne sont pas des importances prédictives.

### Satisfaction de l'environnement / Attrition

![Satisfaction de l'environnement / Attrition](../results/figures/eda/biv_environment_satisfaction.png)

1. Taux de départ par catégorie : nombre de partants divisé par tous les salariés de cette catégorie, avec tailles et groupes distincts.

2. Parmi les catégories renseignées n≥30 et g≥10 : 4 = 13.56% (n=1077) ; 1 = 26.03% (n=653). Les comptes exacts figurent sur chaque barre et dans le tableau.

3. Les écarts peuvent refléter conditions professionnelles, ancienneté ou évaluations ; ils motivent des analyses croisées, pas une action causale immédiate.

4. * = n<30 ou moins de 10 groupes, convention de prudence et non seuil de significativité. Pas d'intervalle naïf supposant les copies indépendantes ; NA affichés séparément. Les groupes peuvent apparaître dans plusieurs modalités si le manque diffère entre copies.

5. Prioriser des questions métier et examiner les associations au niveau des groupes ; les différences de taux ne sont pas des importances prédictives.

### Équilibre vie pro/privée / Attrition

![Équilibre vie pro/privée / Attrition](../results/figures/eda/biv_work_life_balance.png)

1. Taux de départ par catégorie : nombre de partants divisé par tous les salariés de cette catégorie, avec tailles et groupes distincts.

2. Parmi les catégories renseignées n≥30 et g≥10 : 3 = 14.51% (n=2123) ; 1 = 31.41% (n=191). Les comptes exacts figurent sur chaque barre et dans le tableau.

3. Les écarts peuvent refléter conditions professionnelles, ancienneté ou évaluations ; ils motivent des analyses croisées, pas une action causale immédiate.

4. * = n<30 ou moins de 10 groupes, convention de prudence et non seuil de significativité. Pas d'intervalle naïf supposant les copies indépendantes ; NA affichés séparément. Les groupes peuvent apparaître dans plusieurs modalités si le manque diffère entre copies.

5. Prioriser des questions métier et examiner les associations au niveau des groupes ; les différences de taux ne sont pas des importances prédictives.

### Déplacements professionnels / Attrition

![Déplacements professionnels / Attrition](../results/figures/eda/biv_business_travel.png)

1. Taux de départ par catégorie : nombre de partants divisé par tous les salariés de cette catégorie, avec tailles et groupes distincts.

2. Parmi les catégories renseignées n≥30 et g≥10 : Non-Travel = 7.44% (n=363) ; Travel_Frequently = 24.31% (n=654). Les comptes exacts figurent sur chaque barre et dans le tableau.

3. Les écarts peuvent refléter conditions professionnelles, ancienneté ou évaluations ; ils motivent des analyses croisées, pas une action causale immédiate.

4. * = n<30 ou moins de 10 groupes, convention de prudence et non seuil de significativité. Pas d'intervalle naïf supposant les copies indépendantes ; NA affichés séparément. Les groupes peuvent apparaître dans plusieurs modalités si le manque diffère entre copies.

5. Prioriser des questions métier et examiner les associations au niveau des groupes ; les différences de taux ne sont pas des importances prédictives.

### Formation en 2015 / Attrition

![Formation en 2015 / Attrition](../results/figures/eda/biv_training_times_last_year.png)

1. Taux de départ par catégorie : nombre de partants divisé par tous les salariés de cette catégorie, avec tailles et groupes distincts.

2. Parmi les catégories renseignées n≥30 et g≥10 : 6 = 8.16% (n=147) ; 3 = 17.90% (n=1173). Les comptes exacts figurent sur chaque barre et dans le tableau.

3. Les écarts peuvent refléter conditions professionnelles, ancienneté ou évaluations ; ils motivent des analyses croisées, pas une action causale immédiate.

4. * = n<30 ou moins de 10 groupes, convention de prudence et non seuil de significativité. Pas d'intervalle naïf supposant les copies indépendantes ; NA affichés séparément. Les groupes peuvent apparaître dans plusieurs modalités si le manque diffère entre copies.

5. Prioriser des questions métier et examiner les associations au niveau des groupes ; les différences de taux ne sont pas des importances prédictives.

### Implication évaluée / Attrition

![Implication évaluée / Attrition](../results/figures/eda/biv_job_involvement.png)

1. Taux de départ par catégorie : nombre de partants divisé par tous les salariés de cette catégorie, avec tailles et groupes distincts.

2. Parmi les catégories renseignées n≥30 et g≥10 : 4 = 15.04% (n=339) ; 1 = 21.88% (n=192). Les comptes exacts figurent sur chaque barre et dans le tableau.

3. Les écarts peuvent refléter conditions professionnelles, ancienneté ou évaluations ; ils motivent des analyses croisées, pas une action causale immédiate.

4. * = n<30 ou moins de 10 groupes, convention de prudence et non seuil de significativité. Pas d'intervalle naïf supposant les copies indépendantes ; NA affichés séparément. Les groupes peuvent apparaître dans plusieurs modalités si le manque diffère entre copies.

5. Prioriser des questions métier et examiner les associations au niveau des groupes ; les différences de taux ne sont pas des importances prédictives.

### Pearson

![Pearson](../results/figures/eda/correlation_pearson.png)

1. Matrice ciblée ; Pearson mesure une relation linéaire, Spearman une relation monotone par rangs. La cible 0/1 n'est pas une caractéristique prédictive.

2. Plus grandes valeurs absolues du panneau : AverageDailyHours/AverageDepartureTime = 0.9999 ; LongDaysRatio/AverageDepartureTime = 0.8707 ; AverageDailyHours/LongDaysRatio = 0.8706. Matrice complète et effectifs exportés.

3. Certains résumés de présence ou d'ancienneté peuvent exprimer la même information ; une relation non linéaire ou conditionnelle peut échapper à un petit coefficient.

4. Pas de p-values naïves sur les clones ; NA exclus paire par paire. Deux décimales affichées, précision complète dans CSV. Corrélation ni causalité ni importance prédictive. Pas de variables nominales arbitrairement numérotées dans Pearson.

5. Préparer l'étude de redondance et les comparaisons de modèles, sans supprimer définitivement selon un seuil de corrélation.

### Spearman

![Spearman](../results/figures/eda/correlation_spearman.png)

1. Matrice ciblée ; Pearson mesure une relation linéaire, Spearman une relation monotone par rangs. La cible 0/1 n'est pas une caractéristique prédictive.

2. Plus grandes valeurs absolues du panneau : age/years_at_company = 0.2411 ; AverageDailyHours/attrition = 0.2085 ; years_at_company/attrition = -0.1876. Matrice complète et effectifs exportés.

3. Certains résumés de présence ou d'ancienneté peuvent exprimer la même information ; une relation non linéaire ou conditionnelle peut échapper à un petit coefficient.

4. Pas de p-values naïves sur les clones ; NA exclus paire par paire. Deux décimales affichées, précision complète dans CSV. Corrélation ni causalité ni importance prédictive. Pas de variables nominales arbitrairement numérotées dans Pearson.

5. Préparer l'étude de redondance et les comparaisons de modèles, sans supprimer définitivement selon un seuil de corrélation.

### Salaire et ancienneté

![Salaire et ancienneté](../results/figures/eda/scatter_salaire_anciennete.png)

1. Chaque point est une observation de développement ; couleur selon Attrition.

2. n=3528 points ; corrélation linéaire salaire/ancienneté r=0.0087. Des points peuvent se superposer lorsque les profils sont répétés.

3. Le poste, le niveau et d'autres composantes de rémunération peuvent modifier une relation globale.

4. La transparence des points ne supprime pas la dépendance des copies ; aucun lien salarial causal n'est établi.

5. Vérifier la forme et motiver une analyse stratifiée par niveau ou métier.

### Pairplot ciblé

![Pairplot ciblé](../results/figures/eda/pairplot_cible.png)

1. Trois quantités et la couleur de cible ; histogrammes diagonaux et nuages hors diagonale, ensemble de cas complets commun.

2. n=3528 salariés, trois variables seulement. Corrélations : salaire/présence -0.0340, ancienneté/présence -0.0113.

3. Plusieurs distributions ou interactions peuvent expliquer des nuages qui ne suivent pas une droite unique.

4. Aucune séparation visuelle n'est une performance validée. Copies superposées ; ni causalité ni sélection définitive.

5. Cibler les prochaines questions multivariées sans produire une grille illisible de toutes les paires.

### Salaire et départ selon le niveau hiérarchique

![Salaire et départ selon le niveau hiérarchique](../results/figures/eda/multi_monthly_income_job_level.png)

1. Distribution de monthly_income par job_level, avec la cible en couleur ; cas complets sur ces seuls champs.

2. 3528 salariés renseignés ; 5 strates comparables. Écart de médiane partants−restants selon les strates : minimum -15455, maximum 5240 INR/mois selon CESI. Les effectifs sont exportés pour chaque strate/classe.

3. La variation des écarts entre strates peut traduire confusion ou interaction ; elle motive une vérification plus structurée sur développement.

4. Stratifier sur une variable ne contrôle pas tous les facteurs. Petites strates, copies, NA et données générées. Aucune décomposition causale ni effet salarial démontré.

5. Distinguer tendance globale et profils de postes/carrière, sans convertir ces observations en politique RH automatique.

### Ancienneté et départ selon le métier

![Ancienneté et départ selon le métier](../results/figures/eda/multi_years_at_company_job_role.png)

1. Distribution de years_at_company par job_role, avec la cible en couleur ; cas complets sur ces seuls champs.

2. 3528 salariés renseignés ; 9 strates comparables. Écart de médiane partants−restants selon les strates : minimum -4, maximum -1 années. Les effectifs sont exportés pour chaque strate/classe.

3. La variation des écarts entre strates peut traduire confusion ou interaction ; elle motive une vérification plus structurée sur développement.

4. Stratifier sur une variable ne contrôle pas tous les facteurs. Petites strates, copies, NA et données générées. Aucune décomposition causale ni effet salarial démontré.

5. Distinguer tendance globale et profils de postes/carrière, sans convertir ces observations en politique RH automatique.

### Présence et départ selon la satisfaction

![Présence et départ selon la satisfaction](../results/figures/eda/multi_AverageDailyHours_job_satisfaction.png)

1. Distribution de AverageDailyHours par job_satisfaction, avec la cible en couleur ; cas complets sur ces seuls champs.

2. 3514 salariés renseignés ; 4 strates comparables. Écart de médiane partants−restants selon les strates : minimum 0.58761, maximum 1.3862 heures de présence. Les effectifs sont exportés pour chaque strate/classe.

3. La variation des écarts entre strates peut traduire confusion ou interaction ; elle motive une vérification plus structurée sur développement.

4. Stratifier sur une variable ne contrôle pas tous les facteurs. Petites strates, copies, NA et données générées. Aucune décomposition causale ni effet salarial démontré.

5. Distinguer tendance globale et profils de postes/carrière, sans convertir ces observations en politique RH automatique.

### Satisfaction et évolution professionnelle

![Satisfaction et évolution professionnelle](../results/figures/eda/multi_satisfaction_evolution.png)

1. Taux de départ croisant satisfaction et classes d'années depuis l'évolution ; chaque cellule affiche salariés et groupes.

2. 3514 salariés renseignés ; 16 cellules observées, dont 0 petites. Taux parmi cellules n≥30/g≥10 : 0.00 à 29.30 %. Aucun taux inventé pour une cellule vide.

3. Une relation entre satisfaction et départ peut varier selon l'évolution de carrière ; il faut aussi tenir compte de l'ancienneté et du métier.

4. L'intitulé YearsSinceLastPromotion reste ambigu. Classes d'années descriptives, pas une nouvelle variable finale. * signifie n<30 ou g<10, pas une significativité. Couleurs 0–100 %, annotations donnant les taux exacts.

5. Faire émerger des questions sur les parcours et évaluations, sans affirmer qu'une promotion ou augmentation causerait une réduction des départs.

## Suite

Les constats confirmés concernent seulement les distributions et associations calculées dans le développement. Les explications RH et facteurs de confusion restent des hypothèses ; causalité, utilité prédictive hors validation et raisons des NA ne sont pas établies. La prochaine étape devra évaluer des procédures et ensembles de variables par validation croisée groupée. Le test final reste réservé, les affectations immuables et les limites des explorations globales antérieures restent déclarées.
