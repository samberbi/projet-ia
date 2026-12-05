# Journal des décisions techniques

Date d'ouverture : 3 décembre 2026. Une décision proposée reste distincte d'une décision appliquée.

| ID | Décision | Justification et alternatives | Statut / contrôle |
|---|---|---|---|
| T001 | Classification binaire : No=0, Yes=1 | Cible définie par l'énoncé ; aucune cible de régression fournie | Adoptée au cadrage ; encodage non exécuté |
| T002 | Préserver les sources et traiter localement | Reproductibilité, protection et demande explicite ; travailler sur des copies si nécessaire | Appliquée : lectures seules |
| T003 | Conserver EmployeeID pour les jointures, l'exclure des prédicteurs | L'identifiant n'est pas une caractéristique métier généralisable | Adoptée ; pipeline à réaliser |
| T004 | Investiguer les profils répétés et séparer par groupes | Évite la présence de profils apparentés dans plusieurs partitions ; déduplication automatique prématurée | Principe adopté ; définition et vérification à réaliser sans utiliser la cible pour construire les groupes |
| T005 | Ajuster les transformations apprises dans chaque partition d'apprentissage | Évite que validation et test influencent imputation, échelle, sélection ou rééquilibrage | Adoptée ; tests de pipeline à prévoir |
| T006 | Déclarer l'exploration globale antérieure au test | Des associations avec la cible ont déjà été consultées ; un test totalement inconnu ne peut être revendiqué | Adoptée et documentée dans le cadrage |
| T007 | Ne pas utiliser l'exactitude comme seul critère | Une règle « reste » atteint déjà 83,88 % ; rappel et précision nécessaires | Adoptée ; métrique principale encore à décider |
| T008 | Retirer les constantes des prédicteurs | Aucun pouvoir discriminant dans ces données ; conserver la valeur contractuelle comme référence si utile | Prévue, non exécutée |

Pour les prochaines décisions, consigner date, problème, options, choix, arguments, conséquences, vérification et éventuelle révision. Ne pas réécrire silencieusement une décision abandonnée.

## Étape utilisateur 2 — 3 décembre 2026

| ID | Décision | Justification et alternatives | Statut / contrôle |
|---|---|---|---|
| T009 | Réutiliser Python, Git et VS Code existants ; installer les paquets dans un venv autonome | Évite les installations système inutiles et les conflits avec le Python global | Appliquée ; `include-system-site-packages=false` |
| T010 | Utiliser les fichiers déjà fournis, confirmés CESI par l'utilisateur | Les cinq URLs CESI, sujet compris, redirigent vers la connexion ; ni contournement ni substitution Kaggle | Appliquée ; déclaration précise dans l'inventaire ; nouveau téléchargement non vérifié |
| T011 | Conserver le ZIP et extraire ses membres à l'identique dans raw | Préserve la source reçue et permet une vérification exacte ; pas de réécriture CSV | Appliquée ; liste des membres, CRC, SHA-256 et test octet pour octet |
| T012 | Enregistrer le kernel avec `--prefix .venv` | Maintient le kernel dans le projet et évite une inscription globale périmée | Appliquée ; réenregistrement nécessaire après recréation du venv |
| T013 | Conserver le nom pandas `Unnamed: 0` à cette étape | L'en-tête brut est vide ; le nom est attribué par le lecteur, pas présent dans le CSV | Appliquée ; comparaison des lecteurs corrigée après un premier échec |
| T014 | Figer les versions directes et conserver un verrou complet Windows | Reproduction et suivi des mises à jour ; le verrou peut comporter des dépendances propres à Windows | Appliquée ; requirements et rapport de versions |
| T015 | Centraliser le suivi actif dans le dossier autonome HumanForYou | Évite la dépendance aux fichiers parents et pièces jointes temporaires | Appliquée ; journaux dans docs, état et plan à la racine |

## Étape utilisateur 3 — audit, horodatages dans la vérification

| ID | Décision | Justification et alternative | Statut / contrôle |
|---|---|---|---|
| T016 | Double lecture interprétée/brute pour les NA | Distingue `NA` réellement présent de `NaN`, `pd.NA` ou `NaT` créés en mémoire | Appliquée ; seul marqueur observé NA, aucune conversion de source |
| T017 | Exporter toutes les fréquences en CSV gzip | Évite un notebook contenant des millions de lignes ; ne tronque pas le calcul | Appliquée ; cinq exports, totaux de chaque colonne testés |
| T018 | Dictionnaire par occurrence, y compris chaque colonne-date | Couvre exactement les cinq sources sans masquer les centaines de champs temporels | Appliquée ; couverture des 555 occurrences testée |
| T019 | Noyaux de profils définis sur caractéristiques complètes, sans cible | Sépare les variations de manque des contradictions observées ; pas d'imputation entre copies | Appliquée en diagnostic ; 1 470 groupes de trois, 102 motifs de manque variables, zéro conflit renseigné |
| T020 | Conserver les salariés malgré les répétitions RH | Identifiants et badgeages distincts ; absence de preuve d'une ligne à supprimer | Appliquée ; recommandation future de découpage par groupes, pas de split exécuté |
| T021 | IQR seulement comme signal descriptif quantitatif | Les scores ordinaux n'ont pas d'écarts métriques certifiés ; atypique ne signifie pas erroné | Appliquée ; aucune suppression, troncature ou winsorisation |
| T022 | Isoler les vues temporelles d'audit | Parsing coercitif suivi d'un compte des échecs ; dernière sortie connue recherchée seulement pour le contrôle de chevauchement | Appliquée en mémoire ; aucun timestamp imputé dans raw ou processed |
| T023 | Conserver les ambiguïtés promotion/augmentation, jours/occurrences et Over18 | Les noms et le texte du sujet ne suffisent pas à arbitrer | Documentées ; clarification à décider avant traitement définitif |
| T024 | Ne pas inférer MCAR/MAR/MNAR à partir des seules heatmaps | Rareté des manquants, dépendance des profils et mécanisme non observé | Appliquée ; diagnostics descriptifs sans test naïf d'indépendance |

L'avertissement pandas relatif à `dayofweek` a été traité en utilisant `day_of_week`. Les résultats exécutés et la preuve de non-modification des originaux sont dans `verification_etape_03.json`.

## Étape utilisateur 4 — nettoyage structurel

| ID | Décision | Justification et alternative | Statut / contrôle |
|---|---|---|---|
| T025 | Noms snake_case, clé employee_id, alias years_with_current_manager | Unifie les cinq tables en préservant les ambiguïtés sémantiques ; dates ISO gardées comme labels | 33 renommages, aucun changement de valeur |
| T026 | Types nullables explicites, scores Int64 avec ordinalité documentée | Évite faux zéros et décimales de codes ; catégories en chaînes sans encodage de modèle | Schéma par colonne et relecture exacte testée |
| T027 | Pas de suppression sur ressemblances, blocage sur clé contradictoire | Les badgeages des profils RH répétés diffèrent ; aucune valeur vraie à choisir arbitrairement | Zéro suppression réelle ; fonctions testées sur cas synthétiques séparés |
| T028 | Reconnaître NA/vide et retirer uniquement les espaces de bord | Normalisation déterministe, pas d'estimation ; pas de rapprochement flou de catégories | Zéro espace à retirer et zéro variante attestée ; 218 271 NA normalisés en mémoire et conservés |
| T029 | Préserver atypiques, constantes et 24 cas Over18 | Aucune correction connue, pas de preuve justifiant une suppression/plafonnement | IQR et toutes les valeurs renseignées identiques |
| T030 | CSV plus schéma et manifeste plutôt qu'un nouveau moteur de stockage | Lisible, portable, dépendances inchangées ; CSV seul ne conserve pas les types | Cinq exports relus avec mêmes types et valeurs ; SHA-256 enregistrés |
| T031 | Apprendre les imputeurs uniquement dans le futur pipeline sur train | Prévient la fuite ; médiane quantitative envisagée, ordinal/catégoriel à décider | Aucune imputation statistique ni imputeur ajusté |
| T032 | Comparaison stricte de la cohorte audité/nettoyé | L'audit actuel ne justifie aucun changement de valeur métier | 31 tests passent ; export bloqué si changement inattendu de cohorte |

Les journaux par colonne comportent comptes et exemples réels. Les CSV de suppression et de cellules invalides sont vides de cas observés ; aucune action n'a été inventée. Les contrôles exécutés sont dans `verification_etape_04.json`.

## Étape 5 — badgeages et publication demandée

| ID | Décision | Justification | Contrôle |
|---|---|---|---|
| T033 | Melt sans supprimer les NA, clé employee_id + date | Conserver la grille et éviter des appariements entre dates différentes | 1 151 010 lignes par table, unicité et jointure un-à-un testées |
| T034 | Jointure outer et flags de présence distincts de l'indicateur de clé | both ne garantit pas deux timestamps connus | Tests de clés décalées et événements manquants |
| T035 | Durée connue uniquement sur paires valides, pas de zéro imputé | L'absence d'information n'est pas une durée nulle | Tests sans journée valide, événements incomplets et durées invalides |
| T036 | Seuil descriptif >9 h, ratio sur jours valides | Convention explicite sans cible ni définition d'heures supplémentaires | Sensibilité 8/10 h, test du seuil strict |
| T037 | Std ddof=1 ; moyenne d'horloge prudente | Moins de deux jours : std NA ; étendue >12 h : moyenne horaire non calculée | Cas manuel de deux jours et contrôle des plages réelles |
| T038 | Postes de nuit signalés, sans correction automatique de 24 h | Convention de rattachement non fournie | Cas de nuit testé ; zéro observé |
| T039 | Export de onze indicateurs, usage compact et diagnostics séparés | Redondances algébriques ; pas onze prédicteurs indépendants | Corrélations sans cible et dictionnaire des rôles |
| T040 | Publication publique sur demande explicite | L'utilisateur demande création GitHub et push ; données sources complètes toujours exclues | Voir PUBLICATION_GITHUB.md ; pas de push forcé |

## Étape utilisateur 6 — fusion et séparation

| ID | Décision | Justification | Contrôle |
|---|---|---|---|
| T041 | Référence RH et trois LEFT JOIN one_to_one par employee_id | Conserver la cohorte portant la cible ; ne pas dépendre de l'ordre | 4 410 lignes à chaque étape, colonnes 24→26→29→40, zéro non-appariement |
| T042 | Six jointures externes de diagnostic avant fusion | Comparer les ensembles, pas seulement les dimensions | Clés string présentes et uniques ; 4 410 both dans chaque paire |
| T043 | X_A 27 variables, X_B mêmes 27 +11, y/IDs/groupes séparés | Comparaison équitable ; empêcher la cible et les clés d'entrer dans X | Même masque de partition et égalité de la partie commune A/B |
| T044 | Groupes repris du noyau de 22 caractéristiques de l'audit | Répétitions synthétiques, sans cible ni ID dans les signatures | 1 470 groupes de trois, correspondance bijective avec l'audit |
| T045 | Split 80/20 stratifié au niveau des groupes, seed=42 | Tailles de groupes égales, labels cohérents ; pas de tirage naïf par lignes | Développement 3 528 / test 882 ; zéro groupe commun, aucun essai de graines |
| T046 | Affectations et exports figés avec fingerprints | Empêcher changement silencieux du test ou de ses artefacts | Réexécution sans nouveau tirage, modifications de politique/données bloquées |
| T047 | load_development comme entrée des étapes suivantes | Éviter de charger le test pour l'EDA et les prétraitements | Test automatique bloquant toute lecture de final_test par ce chargeur |
| T048 | Disponibilité 2015 vérifiée ou déclarée selon la source | Timestamps badgeages contrôlables ; RH sans horodatage individuel | Ledger temporel des 38 prédicteurs, limite de disponibilité explicitée |
| T049 | Conserver partitions et contrôles individuels locaux | Nouvelle consigne de réservation du test | data/processed et results/metrics/fusion non ajoutés à Git |

Une première erreur d'accès à une colonne d'agrégat `nunique` a été corrigée par l'accès explicite `labels['nunique']`, avant tout premier tirage. Les 58 tests et la réexécution du notebook sont consignés dans `verification_etape_06.json`.

## Étape utilisateur 7 — EDA de développement

| ID | Décision | Justification | Contrôle |
|---|---|---|---|
| T050 | Charger seulement load_development | Test réservé | Barrière read_csv pendant sept cellules ; empreintes traitées inchangées |
| T051 | Décrire 38 variables, constantes en tableau | Couverture sans figures inutiles | 57 figures, cinq commentaires chacune |
| T052 | Distinguer quantités et scores ordinaux | Éviter des intervalles métriques supposés | Fréquences, Spearman ; variance quantitative ddof=1 |
| T053 | Chi-deux par groupe complet/cohérent, attendus ≥5 | Ne pas tripler la preuve par les copies | 14 admissibles sur 15 ; test d’invariance aux copies |
| T054 | Holm sur les tests admissibles | Comparaisons multiples | Calcul manuel testé ; aucun filtre de variables |
| T055 | Matrices complètes, figures ciblées, analyses conditionnelles | Redondance et confusion | Identités badgeages et tableaux par strate exportés |
| T056 | Flottant avant 100×départs/n | Corriger les débordements Int8 multivariés | Tous les taux recalculés depuis les effectifs, bornés [0,100] |
| T057 | Tests EDA ciblés et noyau neuf | Éviter de relancer les audits globaux | 11 tests, 57 PNG valides, paragraphes Markdown vérifiés |

Aucune dépendance ajoutée. Le notebook applique les notions demandées sans prétendre avoir consulté le workshop absent. Erreurs de heatmap nullable, taux Int8 et séparateurs Markdown corrigées avant livraison et documentées dans la pédagogie.
