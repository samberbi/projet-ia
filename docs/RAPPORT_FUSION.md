# Fusion HumanForYou et test final réservé

Exécution UTC : 2026-12-05T14:19:16.792994+00:00. Aucun prétraitement appris, aucune imputation statistique, aucun modèle.

## Correspondances et jointures

| source_ajoutee | lignes_avant | lignes_apres | colonnes_avant | colonnes_apres | salaries_uniques | correspondances_manquantes | attrition_identique | cardinalite |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| manager_survey_data.csv | 4410 | 4410 | 24 | 26 | 4410 | 0 | True | one_to_one |
| employee_survey_data.csv | 4410 | 4410 | 26 | 29 | 4410 | 0 | True | one_to_one |
| attendance | 4410 | 4410 | 29 | 40 | 4410 | 0 | True | one_to_one |

Référence : general_data.csv nettoyé. Trois LEFT JOIN un-à-un par employee_id ajoutent managers, satisfaction puis badgeages. Les ensembles de clés des quatre tables sont comparés par six jointures externes avant fusion. Les tableaux complets de correspondance restent locaux dans results/metrics/fusion/.

Le consolidé conserve 4410 salariés uniques et 40 colonnes ; sa cible textuelle et son ordre de référence sont inchangés. L'export demandé est data/processed/humanforyou_merged.csv. Les NA restent inconnus. Les exemples de réconciliation cellule par cellule concernent trois salariés de développement seulement.

## Versions A/B et X/y

A contient 27 caractéristiques RH/managers/satisfaction ; B contient les mêmes plus onze badgeages, soit 38. EmployeeID, cible, group_id et partition ne sont jamais des entrées X. La cible valide No/Yes est encodée 0/1 séparément, sans remplir une réponse inconnue. Les identifiants et groupes restent dans ids_and_groups.csv ; l'alignement des lignes est identique pour A, B et y.

Les constantes et variables personnelles restent dans les exports de préparation pour traçabilité, sans décision d'inclusion finale. Leur éventuelle exclusion, l'encodage des catégories et toutes les transformations apprises seront décidés sur le développement.

## Séparation retenue

| partition | salaries | groupes | cible_0 | cible_1 | pourcentage_depart_controle_stratification | colonnes_X_A | colonnes_X_B |
| --- | --- | --- | --- | --- | --- | --- | --- |
| development | 3528 | 1176 | 2958 | 570 | 16.15646 | 27 | 38 |
| final_test | 882 | 294 | 741 | 141 | 15.98639 | 27 | 38 |

Le split 80/20 stratifié s'applique aux 1 470 groupes de trois identifiés par l'audit, pas aux lignes. Les signatures SHA-256 utilisent les 22 caractéristiques complètes déjà fixées pendant l'audit, sans cible, identifiant, badgeage, imputation ou statistique de remplissage. Les classes sont contrôlées seulement après groupage pour stratifier ; aucune sous-division des groupes selon leur cible n'est autorisée. Les tailles égales rendent 20 % des groupes équivalents à 20 % des salariés.

Graine fixée à 42, aucun essai de graines. Les proportions de classe ci-dessus contrôlent uniquement la stratification ; ce ne sont ni performances ni critères de choix de modèle. Aucun groupe ni salarié n'est partagé. Les datasets A et B utilisent les mêmes fichiers d'affectation, pas deux tirages indépendants.

Les affectations, la politique, le fingerprint du consolidé et les hashes des exports sont figés dans data/processed/split_assignments.csv et split_manifest.json. Une réexécution recharge les affectations, sans relancer le tirage ; un changement de politique, de cohorte ou d'artefact bloque au lieu de redessiner le test. Ces fichiers et toutes les données traitées restent exclus de Git.

## Chronologie et fuites

| source | colonnes_dates | invalides | timestamps_hors_2015 | debut | fin |
| --- | --- | --- | --- | --- | --- |
| in_time.csv | 261 | 0 | 0 | 2015-01-02 08:52:38 | 2015-12-31 11:03:19 |
| out_time.csv | 261 | 0 | 0 | 2015-01-02 14:45:23 | 2015-12-31 21:56:13 |

Les dates et timestamps de badgeage sont tous vérifiés en 2015. Managers en février et enquête en juin 2015 : datation fournie par CESI. Les variables RH sont décrites comme une photographie 2015 par l'énoncé, mais n'ont pas de timestamp individuel de disponibilité : ce contrôle ne peut pas certifier indépendamment une extraction avant départ. Aucune colonne explicitement postérieure à 2015 n'est ajoutée comme prédicteur.

La cible 2016 est exclue des prédicteurs et des signatures de groupes. Les indicateurs de badgeage sont calculés sans cible. Les répétitions synthétiques sont maintenues dans une seule partition. Aucun imputeur, scaler, encodeur appris, sélection de variables, rééquilibrage, algorithme ou seuil n'est ajusté ici. La future validation croisée doit elle aussi respecter les groupes au sein du développement.

## Protection et limites du test

Le test est dans data/processed/final_test/. À partir de maintenant, il est réservé à l'évaluation finale d'une procédure figée. Les prochaines analyses utiliseront load_development() : cette fonction ne lit aucun fichier de test. Le consolidé complet est un artefact de traçabilité, pas le point d'entrée des prochaines EDA. Ne pas calculer des médianes, échelles, choix de variables ou scores de modèle sur le test.

Cette séparation assure l'absence de groupes communs ; elle n'est pas une validation externe ou temporelle sur une autre cohorte. L'audit global et des analyses descriptives ont déjà exposé le jeu auparavant : le test n'a pas été totalement inconnu depuis l'origine. L'isolement commence désormais ; cette limite doit être déclarée au jury, sans prétendre effacer les explorations passées.

Le notebook et le rapport ne montrent aucune ligne ni distribution de caractéristiques du test. Les exemples individuels sont limités au développement ; les affectations et données réservées ne sont pas publiées sur GitHub. La protection est méthodologique et appuyée par des empreintes, pas une prétendue interdiction d'accès système.

## Reprise

Notebook : notebooks/04_Fusion_Datasets.ipynb. Pédagogie : docs/ETAPE_06_PEDAGOGIE.md. Pour l'étape suivante, charger X_A, X_B, y et les identifiants/groupes via load_development(). Les schémas et colonnes des versions sont dans feature_sets.json. Tests et exécution datés : docs/verification_etape_06.json. Arrêt avant l'EDA de développement et le Machine Learning.
