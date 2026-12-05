# Rapport d'audit — HumanForYou

Audit terminé à 2026-12-05T13:21:50.656471+00:00 (horodatage UTC réel). Aucun nettoyage, aucune imputation définitive, aucune suppression et aucun entraînement.

Les chiffres sont générés à partir des fichiers locaux fournis et confirmés CESI par l'utilisateur. Les contrôles SHA-256 avant/après garantissent leur intégrité pendant l'audit. Le sujet reste disponible sous la forme du texte transmis, pas d'un nouveau téléchargement authentifié.

## 1. Structure et couverture

| fichier | lignes | colonnes | memoire_octets_deep_index_inclus | cellules_manquantes | lignes_avec_manquant | doublons_lignes_excedentaires | lignes_participant_doublon_complet |
| --- | --- | --- | --- | --- | --- | --- | --- |
| general_data.csv | 4410 | 24 | 2814624 | 28 | 28 | 0 | 0 |
| manager_survey_data.csv | 4410 | 3 | 303315 | 0 | 0 | 0 | 0 |
| employee_survey_data.csv | 4410 | 4 | 338595 | 83 | 83 | 0 | 0 |
| in_time.csv | 4410 | 262 | 77192475 | 109080 | 4410 | 0 | 0 |
| out_time.csv | 4410 | 262 | 77192475 | 109080 | 4410 | 0 | 0 |

Les 555 occurrences de colonnes sont décrites dans `DICTIONNAIRE_DONNEES.html` et `../results/metrics/audit/dictionnaire_complet.csv`. Les en-têtes des badgeages sont vides pour l'identifiant ; pandas leur attribue `Unnamed: 0`. Les 522 colonnes-dates sont décrites individuellement. Les types informatiques proviennent de la lecture, les types statistiques du sens métier.

Chaque fichier dispose d'un `*_info.txt`, `*_head.csv`, `*_describe.csv` et `*_value_counts.csv.gz`. Ces derniers contiennent toutes les valeurs uniques avec leurs fréquences, y compris la catégorie manquante ; aucun échantillonnage du calcul n'est pratiqué. Le notebook limite seulement certains affichages de haute cardinalité et renvoie aux exports complets.

## 2. Identifiants et profils répétés

| fichier | cle_lue | identifiants_manquants | identifiants_distincts | identifiants_repetes_excedentaires | lignes_id_repetes | ids_non_entiers_positifs |
| --- | --- | --- | --- | --- | --- | --- |
| general_data.csv | EmployeeID | 0 | 4410 | 0 | 0 | 0 |
| manager_survey_data.csv | EmployeeID | 0 | 4410 | 0 | 0 | 0 |
| employee_survey_data.csv | EmployeeID | 0 | 4410 | 0 | 0 | 0 |
| in_time.csv | Unnamed: 0 | 0 | 4410 | 0 | 0 | 0 |
| out_time.csv | Unnamed: 0 | 0 | 4410 | 0 | 0 | 0 |

Les vingt comparaisons orientées d'identifiants entre paires de fichiers sont exportées dans `identifiants_inter_fichiers.csv`. Les doublons complets incluent l'identifiant ; les profils sans identifiant sont comptés séparément. Un doublon excédentaire compte seulement les occurrences au-delà de la première ; les lignes participantes comptent aussi la première.

La jointure de diagnostic des trois tables RH/enquêtes, en mémoire et validée un-à-un, contient 4410 lignes et 29 colonnes. Sans identifiant ni cible : **1573 profils stricts**, **2837 occurrences excédentaires** et **4306 salariés dans des profils strictement répétés**. Les manquants sont comparés comme motifs de manque, pas imputés.

Le noyau des caractéristiques intégralement renseignées, construit sans la cible, donne **1470 groupes**, avec les tailles {'3': 1470}. Champs exclus du noyau parce qu'incomplets : NumCompaniesWorked, TotalWorkingYears, EnvironmentSatisfaction, JobSatisfaction, WorkLifeBalance. Il y a **0 groupe(s)** avec des valeurs renseignées divergentes parmi les autres champs et **102 groupe(s)** dont les motifs de manque diffèrent. La cible a été vérifiée seulement après construction : 0 groupe(s) avec des cibles différentes.

La recherche exhaustive de noyaux distincts différant sur au plus un champ trouve **0 paire(s)**. Cette distance de Hamming compte des champs différents ; elle ne prouve pas que tous les profils numériquement proches ont été trouvés et ne mesure pas une distance salariale ou d'âge. L'examen des différences de manque au sein des noyaux traite les profils presque identiques pertinents ici.

La comparaison complémentaire des badgeages au sein des groupes RH donne :

- 0 groupes à empreinte de lignes d'entrée identique ; 0 pour les sorties.
- 0 groupes à empreinte de masque de manque identique ; 0 à empreinte d'amplitudes identique.
Ces empreintes pandas servent au diagnostic et ne sont pas des preuves cryptographiques. Des badgeages différents ne rendent pas indépendants des profils RH clonés. Ne supprimer aucun salarié distinct automatiquement.

### Risque de fuite

| fraction_test_illustrative | proportion_attendue_groupes_partages | groupes_partages_attendus | probabilite_voisin_apprentissage_pour_ligne_test |
| --- | --- | --- | --- |
| 0.1 | 0.26999999999999996 | 396.9 | 0.9899999999999999 |
| 0.2 | 0.47999999999999976 | 705.5999999999997 | 0.9599999999999996 |
| 0.3 | 0.6299999999999999 | 926.0999999999999 | 0.91 |

Pour un groupe de taille k et une affectation indépendante au test de probabilité t, la probabilité de partage est `1 − t^k − (1−t)^k`. Pour une ligne déjà au test, la probabilité qu'au moins un autre membre soit dans l'apprentissage est `1 − t^(k−1)`. À 20 % de test et k=3, ces valeurs sont 48 % et 96 %. Ce sont des calculs théoriques illustratifs, pas des performances et pas un découpage réellement effectué ; l'affectation indépendante approxime un split de taille fixée. Recommandation : futurs découpages par groupes, définition figée sans cible, et examen de la dépendance des observations.

## 3. Valeurs manquantes

| fichier | variable | manquants | pourcentage_manquant | representations_manquantes_brutes |
| --- | --- | --- | --- | --- |
| general_data.csv | NumCompaniesWorked | 19 | 0.43083900226757366 | 'NA' |
| general_data.csv | TotalWorkingYears | 9 | 0.20408163265306123 | 'NA' |
| employee_survey_data.csv | EnvironmentSatisfaction | 25 | 0.5668934240362812 | 'NA' |
| employee_survey_data.csv | JobSatisfaction | 20 | 0.45351473922902497 | 'NA' |
| employee_survey_data.csv | WorkLifeBalance | 38 | 0.8616780045351473 | 'NA' |

Au total dans les tables RH/enquêtes : **111 cellules**, **110 salariés** et **1 salarié(s)** avec plusieurs champs manquants. Les représentations lexicales sont contrôlées avec une seconde lecture sans reconnaissance de NA (`representations_manquantes.csv`). Les indicatrices de manque, leurs corrélations phi, cooccurrences, motifs et taux par variables observées sont exportés. Les tableaux de taux sont descriptifs : peu de manquants et profils répliqués, donc aucune p-value naïve fondée sur l'indépendance de 4 410 personnes.

MCAR signifie que la probabilité de manque ne dépend pas des valeurs observées ou non observées. MAR suppose qu'une dépendance aux valeurs observées suffit à expliquer cette probabilité, conditionnellement à ces valeurs. MNAR laisse une dépendance aux valeurs non observées après conditionnement. Une corrélation de manque ou son absence ne permet pas de choisir avec certitude le mécanisme. Pour les enquêtes volontaires, non-réponse aléatoire, conditions d'organisation observables ou autocensure liée à la satisfaction non observée sont des hypothèses possibles, pas des faits. Pour l'expérience, une omission de saisie ou un processus lié au parcours sont possibles, sans preuve. L'absence simultanée de toutes les personnes à certaines dates suggère une structure calendaire à vérifier ; elle n'établit ni un congé ni un jour férié.

Les matrices Missingno utilisent toutes les lignes. Les graphiques temporels montrent toutes les dates avec des repères mensuels pour rester lisibles. Les colonnes toujours pleines ou toujours vides n'ont pas de corrélation de manque définie ; elles sont exclues seulement de ces calculs, pas des fichiers. Entrées et sorties ont des masques identiques ; la corrélation de manque entre dates est donc présentée une fois, pour les deux.

## 4. Règles métier et atypiques

82 règles de format, domaine ou plausibilité sont détaillées dans `controles_metier.csv`. 81 ne signalent aucune observation ; les autres sont présentées ci-dessous et dans le registre. Les bornes de plausibilité sont des conventions d'audit, pas des seuils juridiques. Les domaines seulement observés ne sont pas présentés comme des référentiels autorisés.

| regle | description | observations_affectees | nature |
| --- | --- | --- | --- |
| OVER18_STRICT | Over18=Y avec Age<=18 : ambiguïté >18 ou >=18 | 24 | ambiguïté sémantique |

L'ambiguïté `YearsSinceLastPromotion` est conservée : dernière augmentation individuelle dans l'énoncé, promotion dans le nom. Le salaire reste en INR/mois selon CESI sans conversion arbitraire. `TrainingTimesLastYear` reste défini en jours selon CESI avec réserve. `YearsWithCurrManager` correspond au nom raccourci réellement présent ; `Department` n'est pas défini dans la liste RH du texte transmis.

Pour chaque variable quantitative retenue, Q1 et Q3 sont les quantiles à 25 % et 75 %, calculés par interpolation linéaire pandas. `IQR = Q3 − Q1`. On signale les valeurs strictement hors `[Q1 − 1,5×IQR ; Q3 + 1,5×IQR]`. Ce sont des signaux de distribution, pas une preuve d'erreur. Les scores ordinaux et identifiants ne sont pas soumis à un automatisme IQR ; leurs codes ne sont pas des distances quantitatives fiables. Les boxplots utilisent les mêmes bornes ; les moustaches atteignent les valeurs observées dans ces bornes.

| fichier | variable | n | q1 | mediane | q3 | iqr | borne_basse | borne_haute | atypiques |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| general_data.csv | Age | 4410 | 30.0 | 36.0 | 43.0 | 13.0 | 10.5 | 62.5 | 0 |
| general_data.csv | DistanceFromHome | 4410 | 2.0 | 7.0 | 14.0 | 12.0 | -16.0 | 32.0 | 0 |
| general_data.csv | MonthlyIncome | 4410 | 29110.0 | 49190.0 | 83800.0 | 54690.0 | -52925.0 | 165835.0 | 342 |
| general_data.csv | NumCompaniesWorked | 4391 | 1.0 | 2.0 | 4.0 | 3.0 | -3.5 | 8.5 | 156 |
| general_data.csv | PercentSalaryHike | 4410 | 12.0 | 14.0 | 18.0 | 6.0 | 3.0 | 27.0 | 0 |
| general_data.csv | TotalWorkingYears | 4401 | 6.0 | 10.0 | 15.0 | 9.0 | -7.5 | 28.5 | 189 |
| general_data.csv | TrainingTimesLastYear | 4410 | 2.0 | 3.0 | 3.0 | 1.0 | 0.5 | 4.5 | 714 |
| general_data.csv | YearsAtCompany | 4410 | 3.0 | 5.0 | 9.0 | 6.0 | -6.0 | 18.0 | 312 |
| general_data.csv | YearsSinceLastPromotion | 4410 | 0.0 | 1.0 | 3.0 | 3.0 | -4.5 | 7.5 | 321 |
| general_data.csv | YearsWithCurrManager | 4410 | 2.0 | 3.0 | 7.0 | 5.0 | -5.5 | 14.5 | 42 |

## 5. Badgeages

Chaque fichier contient 4410 identifiants et **261 dates**, du 2015-01-01 au 2015-12-31. Toutes les colonnes correspondent aux jours lundi-vendredi de l'année 2015 ; dates de week-end : 0, jours lundi-vendredi manquants dans les en-têtes : 0. Cela décrit la grille des fichiers, sans présumer du calendrier réel de travail.

Dates entièrement vides dans les deux fichiers : 2015-01-01, 2015-01-14, 2015-01-26, 2015-03-05, 2015-05-01, 2015-07-17, 2015-09-17, 2015-10-02, 2015-11-09, 2015-11-10, 2015-11-11, 2015-12-25.

Chaque fichier comporte **109080 cellules manquantes sur 1151010**, soit **9.4769 %** hors identifiant. Les deux fichiers ont des masques de manque identiques. Les dates entièrement vides expliquent 52920 paires salarié-date absentes ; les autres dates en expliquent 56160. Ce sont des paires, pas des jours d'absence prouvés. Ne pas additionner les deux fichiers comme deux ensembles de journées distinctes.

Entrées sans sortie : **0** ; sorties sans entrée : **0** ; horodatages non convertibles : **0** ; formats non conformes : **0** ; désaccord entre date et colonne : **0** ; durées négatives : **0** ; durées nulles : **0** ; durées >24 h : **0** ; chevauchements avec la sortie du précédent jour renseigné : **0**.

Les **1041930 paires valides** donnent une amplitude moyenne de **7.7086 h**, un minimum de **4.7269 h** et un maximum de **12.0886 h**. Le signal IQR concerne **13334 paires**. L'amplitude sortie−entrée ne mesure pas le travail effectif, les pauses, la productivité ou les heures supplémentaires rémunérées. Aucun fuseau n'est fourni ; aucun fuseau du PC n'est appliqué.

## 6. Registre complet des anomalies et recommandations

Les comptes portent sur des unités différentes et se recouvrent : ne pas les additionner pour obtenir un nombre global de salariés affectés. « Critique » décrit le risque pour la validation, pas une certitude de donnée erronée. Les ambiguïtés de dictionnaire concernent toutes les lignes de la variable mais ne sont pas des erreurs individuelles prouvées.

### P01 — Répétitions artificielles compatibles avec des profils clonés ; groupes construits sans Attrition

- Fichier : trois CSV RH/enquêtes.
- Compte réel : **4410 salariés appartenant à un noyau répété** ; dénominateur : 4410.
- Gravité : Critique pour la validation.
- Impact : Mémorisation possible si des profils apparentés sont répartis entre apprentissage et test ; effectif indépendant surestimé.
- Méthodes possibles : Groupes de validation ; conserver et pondérer ; étude de sensibilité après examen des badgeages.
- Recommandation : Conserver les salariés et réserver les futurs ensembles par groupes ; aucune suppression automatique.

### M_NumCompaniesWorked — Valeurs manquantes de NumCompaniesWorked

- Fichier : general_data.csv.
- Compte réel : **19 salariés / cellules dans cette colonne** ; dénominateur : 4410.
- Gravité : Modérée.
- Impact : Information incomplète et risque de biais de non-réponse.
- Méthodes possibles : Conserver NA ; indicateur de manque ; imputation ajustée sur apprentissage ; analyse de sensibilité.
- Recommandation : Conserver à ce stade ; définir plus tard le traitement dans les plis d'apprentissage, sans présumer MCAR.

### M_TotalWorkingYears — Valeurs manquantes de TotalWorkingYears

- Fichier : general_data.csv.
- Compte réel : **9 salariés / cellules dans cette colonne** ; dénominateur : 4410.
- Gravité : Modérée.
- Impact : Information incomplète et risque de biais de non-réponse.
- Méthodes possibles : Conserver NA ; indicateur de manque ; imputation ajustée sur apprentissage ; analyse de sensibilité.
- Recommandation : Conserver à ce stade ; définir plus tard le traitement dans les plis d'apprentissage, sans présumer MCAR.

### M_EnvironmentSatisfaction — Valeurs manquantes de EnvironmentSatisfaction

- Fichier : employee_survey_data.csv.
- Compte réel : **25 salariés / cellules dans cette colonne** ; dénominateur : 4410.
- Gravité : Modérée.
- Impact : Information incomplète et risque de biais de non-réponse.
- Méthodes possibles : Conserver NA ; indicateur de manque ; imputation ajustée sur apprentissage ; analyse de sensibilité.
- Recommandation : Conserver à ce stade ; définir plus tard le traitement dans les plis d'apprentissage, sans présumer MCAR.

### M_JobSatisfaction — Valeurs manquantes de JobSatisfaction

- Fichier : employee_survey_data.csv.
- Compte réel : **20 salariés / cellules dans cette colonne** ; dénominateur : 4410.
- Gravité : Modérée.
- Impact : Information incomplète et risque de biais de non-réponse.
- Méthodes possibles : Conserver NA ; indicateur de manque ; imputation ajustée sur apprentissage ; analyse de sensibilité.
- Recommandation : Conserver à ce stade ; définir plus tard le traitement dans les plis d'apprentissage, sans présumer MCAR.

### M_WorkLifeBalance — Valeurs manquantes de WorkLifeBalance

- Fichier : employee_survey_data.csv.
- Compte réel : **38 salariés / cellules dans cette colonne** ; dénominateur : 4410.
- Gravité : Modérée.
- Impact : Information incomplète et risque de biais de non-réponse.
- Méthodes possibles : Conserver NA ; indicateur de manque ; imputation ajustée sur apprentissage ; analyse de sensibilité.
- Recommandation : Conserver à ce stade ; définir plus tard le traitement dans les plis d'apprentissage, sans présumer MCAR.

### OVER18_STRICT — Over18=Y avec Age<=18 : ambiguïté >18 ou >=18

- Fichier : general_data.csv.
- Compte réel : **24 salariés pour cette règle** ; dénominateur : 4410.
- Gravité : Modérée.
- Impact : Interprétation ou calcul potentiellement erroné ; non assimilé automatiquement à une erreur de saisie.
- Méthodes possibles : Vérification métier ; conservation avec indicateur ; correction seulement après preuve.
- Recommandation : Clarifier la convention ; ne pas changer Age ou Over18 sans preuve.

### C_EmployeeCount — EmployeeCount constante à 1

- Fichier : general_data.csv.
- Compte réel : **4410 salariés portant la constante** ; dénominateur : 4410.
- Gravité : Faible.
- Impact : Aucun pouvoir discriminant dans cet échantillon.
- Méthodes possibles : Conserver pour traçabilité ; écarter des prédicteurs plus tard.
- Recommandation : Ne rien supprimer ici ; garder StandardHours comme référence contractuelle.

### C_Over18 — Over18 constante à Y

- Fichier : general_data.csv.
- Compte réel : **4410 salariés portant la constante** ; dénominateur : 4410.
- Gravité : Faible.
- Impact : Aucun pouvoir discriminant dans cet échantillon.
- Méthodes possibles : Conserver pour traçabilité ; écarter des prédicteurs plus tard.
- Recommandation : Ne rien supprimer ici ; garder StandardHours comme référence contractuelle.

### C_StandardHours — StandardHours constante à 8

- Fichier : general_data.csv.
- Compte réel : **4410 salariés portant la constante** ; dénominateur : 4410.
- Gravité : Faible.
- Impact : Aucun pouvoir discriminant dans cet échantillon.
- Méthodes possibles : Conserver pour traçabilité ; écarter des prédicteurs plus tard.
- Recommandation : Ne rien supprimer ici ; garder StandardHours comme référence contractuelle.

### S_PROMOTION — YearsSinceLastPromotion : promotion selon le nom, augmentation individuelle selon CESI

- Fichier : general_data.csv.
- Compte réel : **4410 lignes dont la variable est sémantiquement ambiguë** ; dénominateur : 4410.
- Gravité : Élevée (interprétation).
- Impact : Recommandation RH fondée sur un sens éventuellement faux.
- Méthodes possibles : Clarification CESI ; garder les deux interprétations en réserve.
- Recommandation : Conserver le nom et l'ambiguïté ; ne pas renommer en augmentation ou promotion résolue.

### S_FORMATION — TrainingTimesLastYear : nom en occurrences, unité annoncée en jours

- Fichier : general_data.csv.
- Compte réel : **4410 lignes dont l'unité reste à confirmer** ; dénominateur : 4410.
- Gravité : Modérée.
- Impact : Confusion de quantité de formation.
- Méthodes possibles : Documenter l'unité annoncée et demander confirmation.
- Recommandation : Retenir jours selon CESI avec réserve explicite.

### S_PERFORMANCE — PerformanceRating contient seulement 3 et 4 ; 1 et 2 autorisés mais non observés

- Fichier : manager_survey_data.csv.
- Compte réel : **4410 évaluations dans la distribution observée** ; dénominateur : 4410.
- Gravité : Modérée.
- Impact : Variabilité limitée et possible biais d'évaluation.
- Méthodes possibles : Vérifier le générateur et le processus d'évaluation.
- Recommandation : Conserver ; ne pas inventer de scores 1 ou 2.

### S_DEPARTMENT — Department présent mais absent du dictionnaire RH transmis

- Fichier : general_data.csv.
- Compte réel : **4410 lignes de la colonne non définie dans l'énoncé** ; dénominateur : 4410.
- Gravité : Faible.
- Impact : Définition fondée sur le nom et les modalités, pas une spécification complète.
- Méthodes possibles : Demander un référentiel.
- Recommandation : Documenter la définition inférée et les catégories observées.

### IQR_MonthlyIncome — MonthlyIncome : valeurs au-delà des bornes Q1−1,5×IQR et Q3+1,5×IQR

- Fichier : general_data.csv.
- Compte réel : **342 valeurs / salariés de cette colonne** ; dénominateur : 4410.
- Gravité : À examiner, pas erreur avérée.
- Impact : Sensibilité de certains modèles à l'échelle et aux queues de distribution.
- Méthodes possibles : Conserver ; transformation future ; méthode robuste ; vérification source.
- Recommandation : Aucune suppression ou winsorisation automatique ; interpréter avec l'unité et le contexte.

### IQR_NumCompaniesWorked — NumCompaniesWorked : valeurs au-delà des bornes Q1−1,5×IQR et Q3+1,5×IQR

- Fichier : general_data.csv.
- Compte réel : **156 valeurs / salariés de cette colonne** ; dénominateur : 4391.
- Gravité : À examiner, pas erreur avérée.
- Impact : Sensibilité de certains modèles à l'échelle et aux queues de distribution.
- Méthodes possibles : Conserver ; transformation future ; méthode robuste ; vérification source.
- Recommandation : Aucune suppression ou winsorisation automatique ; interpréter avec l'unité et le contexte.

### IQR_TotalWorkingYears — TotalWorkingYears : valeurs au-delà des bornes Q1−1,5×IQR et Q3+1,5×IQR

- Fichier : general_data.csv.
- Compte réel : **189 valeurs / salariés de cette colonne** ; dénominateur : 4401.
- Gravité : À examiner, pas erreur avérée.
- Impact : Sensibilité de certains modèles à l'échelle et aux queues de distribution.
- Méthodes possibles : Conserver ; transformation future ; méthode robuste ; vérification source.
- Recommandation : Aucune suppression ou winsorisation automatique ; interpréter avec l'unité et le contexte.

### IQR_TrainingTimesLastYear — TrainingTimesLastYear : valeurs au-delà des bornes Q1−1,5×IQR et Q3+1,5×IQR

- Fichier : general_data.csv.
- Compte réel : **714 valeurs / salariés de cette colonne** ; dénominateur : 4410.
- Gravité : À examiner, pas erreur avérée.
- Impact : Sensibilité de certains modèles à l'échelle et aux queues de distribution.
- Méthodes possibles : Conserver ; transformation future ; méthode robuste ; vérification source.
- Recommandation : Aucune suppression ou winsorisation automatique ; interpréter avec l'unité et le contexte.

### IQR_YearsAtCompany — YearsAtCompany : valeurs au-delà des bornes Q1−1,5×IQR et Q3+1,5×IQR

- Fichier : general_data.csv.
- Compte réel : **312 valeurs / salariés de cette colonne** ; dénominateur : 4410.
- Gravité : À examiner, pas erreur avérée.
- Impact : Sensibilité de certains modèles à l'échelle et aux queues de distribution.
- Méthodes possibles : Conserver ; transformation future ; méthode robuste ; vérification source.
- Recommandation : Aucune suppression ou winsorisation automatique ; interpréter avec l'unité et le contexte.

### IQR_YearsSinceLastPromotion — YearsSinceLastPromotion : valeurs au-delà des bornes Q1−1,5×IQR et Q3+1,5×IQR

- Fichier : general_data.csv.
- Compte réel : **321 valeurs / salariés de cette colonne** ; dénominateur : 4410.
- Gravité : À examiner, pas erreur avérée.
- Impact : Sensibilité de certains modèles à l'échelle et aux queues de distribution.
- Méthodes possibles : Conserver ; transformation future ; méthode robuste ; vérification source.
- Recommandation : Aucune suppression ou winsorisation automatique ; interpréter avec l'unité et le contexte.

### IQR_YearsWithCurrManager — YearsWithCurrManager : valeurs au-delà des bornes Q1−1,5×IQR et Q3+1,5×IQR

- Fichier : general_data.csv.
- Compte réel : **42 valeurs / salariés de cette colonne** ; dénominateur : 4410.
- Gravité : À examiner, pas erreur avérée.
- Impact : Sensibilité de certains modèles à l'échelle et aux queues de distribution.
- Méthodes possibles : Conserver ; transformation future ; méthode robuste ; vérification source.
- Recommandation : Aucune suppression ou winsorisation automatique ; interpréter avec l'unité et le contexte.

### B_CALENDRIER — Journées sans aucun badgeage

- Fichier : in_time.csv et out_time.csv.
- Compte réel : **12 dates entièrement vides dans les deux fichiers** ; dénominateur : 261.
- Gravité : Modérée.
- Impact : Absence structurelle/calendaire possible ; faux taux d'absence si comptées sans distinction.
- Méthodes possibles : Calendrier métier ; isoler les dates globalement vides ; conserver les sources.
- Recommandation : Conserver ; demander le calendrier d'ouverture, sans affirmer qu'il s'agit de jours fériés.

### B_AUTRES_MANQUANTS — Absences de paires hors journées entièrement vides

- Fichier : in_time.csv et out_time.csv.
- Compte réel : **56160 paires salarié-date absentes hors dates globalement vides** ; dénominateur : 1098090.
- Gravité : Modérée.
- Impact : Cause inconnue : congé, déplacement, non-présence, problème technique ou génération.
- Méthodes possibles : Conserver NA ; calendrier/justificatifs métier ; indicateurs futurs avec prudence.
- Recommandation : Ne pas remplacer par zéro heure et ne pas qualifier d'absence injustifiée.

### B_ENTETE — pandas attribue automatiquement Unnamed: 0 à la première colonne

- Fichier : in_time.csv et out_time.csv.
- Compte réel : **2 en-têtes d'identifiant vides** ; dénominateur : 2.
- Gravité : Faible.
- Impact : Jointure incorrecte si ce nom est ignoré.
- Méthodes possibles : Renommage explicite ultérieur, conservant la trace du nom brut.
- Recommandation : Ne pas renommer les sources ; définir une règle de lecture future.

### B_IQR — Amplitudes de présence au-delà des bornes IQR

- Fichier : in_time.csv et out_time.csv.
- Compte réel : **13334 paires salarié-date atypiques selon IQR** ; dénominateur : 1041930.
- Gravité : À examiner, pas erreur avérée.
- Impact : Présence longue possible ; ne mesure ni pauses ni productivité.
- Méthodes possibles : Vérifier le contexte ; conserver ; analyses robustes.
- Recommandation : Aucune troncature automatique.

## 7. Contrôles de livraison et arrêt

Empreintes avant/après identiques pour les six fichiers bruts. Aucune imputation, suppression, réécriture des originaux, sélection de variables, séparation ou modélisation n'est effectuée. Les tables jointes et conversions de dates servent uniquement à l'audit en mémoire. Les sorties par salarié restent locales et ignorées par Git. Le protocole de test final devra déclarer l'audit global et l'exploration antérieure déjà réalisés.

Le notebook `../notebooks/01_Audit_Donnees.ipynb` expose les étapes et les explications ; `ETAPE_03_PEDAGOGIE.md` détaille le code, les limites et les questions du jury. La vérification exécutée est consignée dans `verification_etape_03.json`.

## Références

- [pandas : describe](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.describe.html) : statistiques et limites selon les types.
- [Missingno, documentation du projet](https://github.com/ResidentMario/missingno) : matrices et corrélations de manque.
- [NIST : valeurs atypiques et boxplots](https://www.itl.nist.gov/div898/handbook/prc/section1/prc16.htm) : quartiles et bornes IQR.
- [S. van Buuren : MCAR, MAR, MNAR](https://stefvanbuuren.name/fimd/sec-MCAR.html) : mécanismes de manque, hypothèses et limites.
- [scikit-learn : fuites de données](https://scikit-learn.org/stable/common_pitfalls.html#data-leakage) : séparation entre apprentissage et évaluation.
Consultées le 3 décembre 2026. Les annotations figurent dans la bibliographie du projet.
