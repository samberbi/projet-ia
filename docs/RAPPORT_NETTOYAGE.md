# Rapport comparatif — nettoyage structurel HumanForYou

Exécution : 2026-12-05T13:38:35.336646+00:00 (UTC). Sources identiques à celles auditées.

Aucune imputation statistique, suppression de salarié, fusion finale ou modélisation. Les corrections certaines se limitent à la représentation et aux types ; aucune valeur métier renseignée n'a changé.

## Avant / après

| fichier | lignes_avant | lignes_apres | colonnes_avant | colonnes_apres | salaries_avant | salaries_apres | manquants_avant | manquants_apres |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| general_data.csv | 4410 | 4410 | 24 | 24 | 4410 | 4410 | 28 | 28 |
| manager_survey_data.csv | 4410 | 4410 | 3 | 3 | 4410 | 4410 | 0 | 0 |
| employee_survey_data.csv | 4410 | 4410 | 4 | 4 | 4410 | 4410 | 83 | 83 |
| in_time.csv | 4410 | 4410 | 262 | 262 | 4410 | 4410 | 109080 | 109080 |
| out_time.csv | 4410 | 4410 | 262 | 262 | 4410 | 4410 | 109080 | 109080 |

Les cinq tables conservent chacune 4 410 salariés, leur ordre, leurs colonnes de métier et leurs manquants. Le contrôle compare aussi chaque colonne, chaque masque de manque et toutes les valeurs renseignées. Les six empreintes des sources sont inchangées. La relecture des CSV avec leur schéma reproduit exactement les types et les valeurs en mémoire.

## Opérations appliquées et absence de corrections inventées

| fichier | operation | colonnes | cellules_ou_lignes_concernees |
| --- | --- | --- | --- |
| employee_survey_data.csv | espaces | 4 | 0 |
| employee_survey_data.csv | nom_colonne | 4 | 17640 |
| employee_survey_data.csv | representation_manquante | 3 | 83 |
| employee_survey_data.csv | type | 3 | 13147 |
| general_data.csv | espaces | 24 | 0 |
| general_data.csv | nom_colonne | 24 | 105840 |
| general_data.csv | representation_manquante | 2 | 28 |
| general_data.csv | type | 15 | 66122 |
| in_time.csv | espaces | 262 | 0 |
| in_time.csv | nom_colonne | 1 | 4410 |
| in_time.csv | representation_manquante | 261 | 109080 |
| in_time.csv | type | 261 | 1041930 |
| manager_survey_data.csv | espaces | 3 | 0 |
| manager_survey_data.csv | nom_colonne | 3 | 13230 |
| manager_survey_data.csv | type | 2 | 8820 |
| out_time.csv | espaces | 262 | 0 |
| out_time.csv | nom_colonne | 1 | 4410 |
| out_time.csv | representation_manquante | 261 | 109080 |
| out_time.csv | type | 261 | 1041930 |

Le nombre de la dernière colonne compte des cellules ou des lignes par opération : les sommes se recouvrent et ne constituent pas un nombre de salariés distincts. `nom_colonne` compte les lignes auxquelles l'en-tête s'applique, sans changer leurs valeurs ; `type` compte les cellules renseignées converties.

- Noms : clé `employee_id` commune ; noms de variables en snake_case ; `YearsWithCurrManager` devient `years_with_current_manager`, alias confirmé dans l'audit. Les 261 dates ISO de chaque badgeage sont validées et conservées comme labels de colonnes.
- Types : identifiants et catégories en string ; comptages et scores en Int64 nullable ; montants, distances, pourcentages et durée contractuelle en Float64 nullable ; badgeages en datetime64[ns] sans fuseau inventé. Le schéma conserve le caractère ordinal des scores ; leur stockage entier ne suppose pas des distances égales.
- Espaces : retrait des espaces de bord prévu et contrôlé ; zéro valeur concernée dans les sources actuelles. Aucune variante catégorielle équivalente n'a été établie : aucun regroupement ni changement de casse n'est inventé.
- NA : le marqueur brut NA devient pd.NA/NaT en mémoire puis NA à l'export. Les absences existantes restent aux mêmes positions ; ce n'est pas une imputation.
- Doublons : zéro doublon complet et zéro identifiant contradictoire dans l'audit et les contrôles présents. Aucune suppression. La fonction réutilisable peut éliminer uniquement une ligne entièrement identique, identifiant compris, et bloque sur un identifiant contradictoire.
- Incohérences : zéro cellule manifestement invalide à remplacer dans cette cohorte. Les fonctions testées savent marquer une cellule invalide comme manquante en conservant sa valeur source et l'identifiant dans un journal ; les exports de cette cohorte refusent tout changement de valeur inattendu.
- Profils : les 1 470 noyaux RH répétés sont conservés avec leurs salariés et leurs badgeages différents. Le futur protocole devra maintenir ces groupes dans une seule partition ; aucune partition n'est créée ici.
- Ambiguïtés : les 24 cas Age=18/Over18=Y restent inchangés ; ni âge ni indicateur ne sont modifiés. Promotion/augmentation et jours/occurrences restent à clarifier. Les constantes sont conservées ; leur exclusion des prédicteurs sera une décision ultérieure.

## Traçabilité détaillée et exemples réels

`../results/metrics/nettoyage/journal_modifications.csv` décrit pour chaque opération le problème, les options, le choix, sa justification, le code, le compte, un exemple réel avant/après et les limites. Le journal utilise les chaînes brutes avant conversion ; `comparaison_colonnes.csv` utilise les types de la lecture d'audit comme référence, ce qui explique la différence de présentation initiale des nombres.

| fichier | colonne_source | operation | observations_concernees | exemple_reel_avant | exemple_reel_apres |
| --- | --- | --- | --- | --- | --- |
| general_data.csv | Age | nom_colonne | 4410 | Age | age |
| general_data.csv | Attrition | nom_colonne | 4410 | Attrition | attrition |
| general_data.csv | BusinessTravel | nom_colonne | 4410 | BusinessTravel | business_travel |
| general_data.csv | NumCompaniesWorked | representation_manquante | 19 | 'NA' | pd.NA puis NaT pour les horodatages ; NA à l'export |
| general_data.csv | TotalWorkingYears | representation_manquante | 9 | 'NA' | pd.NA puis NaT pour les horodatages ; NA à l'export |
| general_data.csv | Age | type | 4410 | '51' (string) | np.int64(51) (Int64) |
| general_data.csv | DistanceFromHome | type | 4410 | '6' (string) | np.float64(6.0) (Float64) |
| general_data.csv | Education | type | 4410 | '2' (string) | np.int64(2) (Int64) |
| employee_survey_data.csv | EnvironmentSatisfaction | representation_manquante | 25 | 'NA' | pd.NA puis NaT pour les horodatages ; NA à l'export |

Les fichiers `suppressions.csv` et `cellules_invalides.csv` contiennent leurs en-têtes et zéro cas réel. Aucun exemple de suppression ou de correction non observée n'est inventé.

## Atypiques conservés

| variable | atypiques_avant | atypiques_apres | q1 | q3 | borne_basse | borne_haute |
| --- | --- | --- | --- | --- | --- | --- |
| age | 0 | 0 | 30.0 | 43.0 | 10.5 | 62.5 |
| distance_from_home | 0 | 0 | 2.0 | 14.0 | -16.0 | 32.0 |
| monthly_income | 342 | 342 | 29110.0 | 83800.0 | -52925.0 | 165835.0 |
| num_companies_worked | 156 | 156 | 1.0 | 4.0 | -3.5 | 8.5 |
| percent_salary_hike | 0 | 0 | 12.0 | 18.0 | 3.0 | 27.0 |
| total_working_years | 189 | 189 | 6.0 | 15.0 | -7.5 | 28.5 |
| training_times_last_year | 714 | 714 | 2.0 | 3.0 | 0.5 | 4.5 |
| years_at_company | 312 | 312 | 3.0 | 9.0 | -6.0 | 18.0 |
| years_since_last_promotion | 321 | 321 | 0.0 | 3.0 | -4.5 | 7.5 |
| years_with_current_manager | 42 | 42 | 2.0 | 7.0 | -5.5 | 14.5 |

Les 342 salaires signalés par l'IQR restent présents et identiques. Les autres atypiques quantitatifs et toutes les amplitudes de badgeage restent aussi inchangés. Les quartiles calculés ici servent uniquement à vérifier les distributions, jamais à remplir les NA. Aucun Z-score n'est nécessaire pour prendre une décision supplémentaire ; aucune winsorisation, suppression ou borne salariale n'est appliquée.

## Stratégies d'imputation : décisions différées

La documentation `ETAPE_04_PEDAGOGIE.md` compare suppression, moyenne, médiane, mode, catégorie Non renseigné, indicateur, imputation par groupe, KNN et imputation prédictive. Point de départ envisagé : médiane pour les quantités et stratégie adaptée aux catégories/scores, à valider sur le développement. Aucun imputeur statistique n'est instancié ni ajusté ici. Les futurs paramètres seront appris sur l'apprentissage dans chaque pli, puis appliqués à la validation ou au test. Les horaires ne seront pas artificiellement remplis et une cible inconnue ne sera jamais inventée.

## Fichiers et reprise

Les cinq CSV nettoyés sont dans `data/intermediate/`, avec `schema_nettoyage.json` et `manifest_nettoyage.json`. Utiliser `load_intermediate()` de `src/clean_data.py` pour restaurer leurs types. CSV seul ne porte pas cette information. Le format reste large : aucune variable de présence ni table fusionnée n'est produite. Les exports sont locaux et ignorés par Git.

Le notebook `02_Nettoyage_Donnees.ipynb` et `ETAPE_04_PEDAGOGIE.md` expliquent les traitements et leurs limites. Les contrôles exécutés se trouvent dans `verification_etape_04.json`. Arrêt avant le Machine Learning et l'imputation statistique.
