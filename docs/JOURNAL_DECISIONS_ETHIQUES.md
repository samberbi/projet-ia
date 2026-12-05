# Journal des décisions éthiques

Date d'ouverture : 3 décembre 2026. Les décisions ci-dessous sont des engagements de cadrage ; leur mise en œuvre sera vérifiée au fil du projet.

| ID | Enjeu | Décision ou question | Contrôle prévu / état |
|---|---|---|---|
| E001 | Confidentialité et gouvernance | Traitement local ; aucune diffusion inutile des données | Sources uniquement lues localement à ce stade |
| E002 | Autonomie humaine | Orienter les résultats vers la prévention ; aucune décision individuelle défavorable automatisée | Vérifier les recommandations et la présentation finale |
| E003 | Équité | Justifier séparément l'usage de l'âge, du genre et de la situation matrimoniale pour prédire ou auditer | Choix encore ouvert ; examiner les écarts avec effectifs et incertitude |
| E004 | Transparence | Distinguer association, prédiction et causalité ; annoncer l'origine générée des données | Mention intégrée au cadrage ; vérifier les conclusions |
| E005 | Respect de la vie privée | Ne pas interpréter les badgeages manquants comme des fautes ni la présence comme une productivité | Vérifier les noms des variables, les traitements et les commentaires |
| E006 | Robustesse et responsabilité | Signaler les répétitions et l'exposition préalable aux données ; ne pas gonfler les performances | Protocole de séparation et limites à vérifier avant entraînement |
| E007 | Durabilité | Modèles simples en référence, expériences limitées et temps mesurés | Aucun entraînement lancé ; ne pas inventer de mesure carbone |

Cette grille s'appuie sur les sept exigences citées dans l'énoncé. Le référentiel ALTAI lui-même n'a pas encore été consulté dans ce projet. Aucune discussion d'équipe ni validation collective n'est inventée : lorsqu'un arbitrage collectif aura lieu, consigner les positions réellement exprimées et la décision prise.

## Étape utilisateur 2 — 3 décembre 2026

| ID | Enjeu | Décision appliquée | Preuve ou limite |
|---|---|---|---|
| E008 | Provenance et transparence | Déclarer le blocage d'authentification et la confirmation CESI donnée par l'utilisateur | L'inventaire ne revendique pas un téléchargement officiel automatique réussi |
| E009 | Minimisation de diffusion | Exclure les données et environnements de Git ; aucun dépôt distant | `.gitignore` ; aucun envoi à Kaggle ou autre service |
| E010 | Exactitude des traces | Distinguer date de collecte locale et date inconnue du téléchargement initial | Horodatages UTC explicites ; aucune date d'origine inventée |
| E011 | Sobriété technique | Conserver les logiciels déjà présents ; ne pas installer SHAP ni Imbalanced-learn | Installation limitée au venv et aux dépendances nécessaires |

Le dossier de travail se trouve dans l'espace OneDrive préexistant de l'utilisateur. La synchronisation OneDrive n'a pas été modifiée et n'est pas assimilée à une garantie d'absence de synchronisation distante.

## Étape utilisateur 3 — audit

| ID | Enjeu | Décision appliquée | Preuve ou limite |
|---|---|---|---|
| E012 | Préserver les individus | Ne pas supprimer des salariés distincts au motif de caractéristiques identiques | Badgeages distincts ; diagnostic par groupes sans suppression |
| E013 | Éviter une lecture disciplinaire | Appeler sortie−entrée « amplitude de présence » ; ne pas transformer NA en absence injustifiée | Rapport, dictionnaire et figures ; causes inconnues |
| E014 | Ne pas inventer le mécanisme du manque | Distinguer constat, hypothèse MCAR/MAR/MNAR et preuve manquante | Aucun mécanisme proclamé vrai ; aucune imputation |
| E015 | Partage des résultats | Les notebooks exécutés contiennent les premières observations et des résumés demandés | Les CSV bruts et exports individuels sont ignorés par Git, mais le notebook suivi contient des extraits ; dépôt local sans diffusion, revue nécessaire avant partage |
| E016 | Prudence sur l'âge | Les 24 cas Age=18 et Over18=Y signalent une convention à clarifier | Aucune correction automatique et aucune conclusion juridique |
| E017 | Validité de l'évaluation | Déclarer que l'audit global et l'exploration antérieure ont exposé l'ensemble du jeu | Futur test non présenté comme inconnu depuis l'origine ; pas d'optimisation à cette étape |

Les taux de manque selon le genre et l'organisation servent uniquement au diagnostic descriptif. Les profils répliqués et petits effectifs ne justifient pas une interprétation causale ni une politique ciblant un groupe personnel.

## Étape utilisateur 4 — nettoyage structurel

| ID | Enjeu | Décision appliquée | Preuve ou limite |
|---|---|---|---|
| E018 | Représentation fidèle des personnes | Conserver tous les salariés ; une valeur manquante ou des caractéristiques similaires ne justifient pas une exclusion | 4 410 salariés par table, zéro suppression |
| E019 | Absence de vérité inventée | Ne pas arbitrer Over18, promotion/augmentation ou jours/occurrences sans preuve | Points de vigilance conservés et documentés |
| E020 | Valeurs financières et surveillance | Conserver les hauts salaires plausibles et ne pas remplir les badgeages | Valeurs renseignées et masques de manque identiques avant/après |
| E021 | Validité de l'évaluation | Différer moyenne, médiane, mode, KNN et imputation prédictive aux plis d'apprentissage | Aucune statistique utilisée pour remplacer un NA, aucune cible imputée |
| E022 | Protection des exports | Garder les cinq tables intermédiaires et journaux individuels locaux, ignorés par Git | Le notebook contient les exemples demandés ; revue nécessaire avant partage, aucun dépôt distant |

## Étape 5 — badgeages et demande de publication

| ID | Enjeu | Décision | Limite |
|---|---|---|---|
| E023 | Surveillance | Les mesures décrivent la présence et la qualité de collecte, pas le travail effectif ni la productivité | Pas de classement disciplinaire ni d'absence injustifiée inférée |
| E024 | Biais de couverture | ValidDaysCount et IncompletePunchCount sont d'abord des contrôles de qualité | Le manque peut dépendre du poste, du calendrier ou de la collecte |
| E025 | Non-invention | Durées et ratios sans jour valide restent inconnus ; pas d'ajout automatique de 24 h | Les postes de nuit exigeraient une convention confirmée |
| E026 | Publication publique | L'utilisateur autorise explicitement le dépôt public et le push des travaux | Les sorties calculées et exemples sont inclus ; sources complètes et venv restent exclus ; périmètre documenté |

Cette instruction de publication modifie le périmètre de partage précédemment local. Elle ne constitue pas une autorisation d'inventer une licence sur les sources ou une conclusion prédictive. La construction des variables n'interprète pas Attrition et ne change pas les originaux.

## Étape utilisateur 6 — réservation du test

| ID | Enjeu | Décision | Limite |
|---|---|---|---|
| E027 | Comparaison loyale | Même cohorte, y, groupes et split pour A/B | Aucun score de modèle utilisé pour déterminer la séparation |
| E028 | Présentation honnête du test | Déclarer les audits/explorations globales antérieurs | Le test n'est pas rétroactivement aveugle ni une cohorte externe |
| E029 | Protection prospective | Aucun exemple individuel de test affiché ; partitions et affectations restent locales | Protection méthodologique et hashes, pas une interdiction d'accès Windows |
| E030 | Non-invention de la réponse | Cible manquante/inattendue bloque ; aucun remplissage | No/Yes seulement, y séparé des X |
| E031 | Temporalité et transparence | Distinguer timestamps 2015 vérifiés et photographie RH déclarée | Disponibilité individuelle RH non certifiable indépendamment |
| E032 | Groupes et variables personnelles | Signatures sans cible ; variables personnelles non validées d'office comme prédicteurs | Leur inclusion finale sera justifiée sur développement avec évaluation éthique |

Le partage public du code et des rapports ne s'étend pas aux nouvelles partitions ni aux identifiants de test. Les seuls exemples individuels du notebook de fusion appartiennent au développement. Aucune conclusion causale ni discrimination de salarié n'est produite.

## Étape utilisateur 7 — interprétation de l’EDA

| ID | Enjeu | Décision | Limite |
|---|---|---|---|
| E033 | Test réservé | Aucune valeur de test utilisée dans l’EDA | Audits historiques globaux déclarés |
| E034 | Copies synthétiques | Tests par groupe cohérent | Indépendance entre groupes supposée |
| E035 | Variables personnelles | Âge, genre et statut matrimonial décrits sans légitimer leur scoring | Significativité ne vaut pas justification éthique |
| E036 | Badgeage | Présence sans assimilation à productivité ou travail effectif | Aucune action punitive ni score individuel |
| E037 | Interprétation | Distinguer association, significativité, importance et causalité | Pas de sélection définitive ni de conclusion causale |
| E038 | Publication | Exports EDA du développement dans le périmètre autorisé | Partitions et données complètes toujours locales |

Les groupes avec NA sont exclus des seuls tests correspondants sans imputation. Une sélection informative des répondants reste possible. Les constats ne justifient aucune intervention individuelle.
