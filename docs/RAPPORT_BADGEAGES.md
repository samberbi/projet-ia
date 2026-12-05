# Feature engineering des badgeages — qualité et variables

Exécution UTC : 2026-12-05T13:57:37.255967+00:00. Seuil descriptif strict : >9 h. Aucun accès à Attrition, modèle ou imputation.

## Transformation et rapprochement

Deux tables larges de 4410 salariés × 261 dates donnent chacune 1151010 lignes via melt(). Les cellules NA sont conservées. La jointure externe sur employee_id + date, validée un-à-un, donne 1151010 paires de grille. Clés dupliquées : 0. Indicateur de jointure : {'both': 1151010, 'left_only': 0, 'right_only': 0}.

L'indicateur de jointure décrit la présence de la clé, pas celle d'un timestamp : une ligne both peut avoir deux NA. Les flags de présence identifient les événements incomplets. Joindre sur le salarié seul associerait chaque entrée aux sorties de toutes ses dates, créant un produit plusieurs-à-plusieurs. La démonstration du notebook utilise deux dates réelles, sans créer ce produit sur tout le jeu.

## Qualité des paires

| controle | nombre |
| --- | --- |
| valid_day_count | 1041930 |
| incomplete_count | 0 |
| no_punch_count | 109080 |
| invalid_timestamp_count | 0 |
| negative_duration_count | 0 |
| over_24_hours_count | 0 |
| zero_duration_count | 0 |
| possible_night_shift_count | 0 |
| date_mismatch_count | 0 |

Dates globalement sans badgeage : 2015-01-01, 2015-01-14, 2015-01-26, 2015-03-05, 2015-05-01, 2015-07-17, 2015-09-17, 2015-10-02, 2015-11-09, 2015-11-10, 2015-11-11, 2015-12-25. Les journées sans événement ne sont pas qualifiées d'absences injustifiées et leur durée ne devient pas zéro. Les postes de nuit potentiels sont signalés sans ajout automatique de 24 h ; ils seraient exclus des agrégats initiaux tant que la convention de rattachement n'est pas confirmée. Aucun cas n'est observé ici.

## Dictionnaire et dénominateurs

| variable | definition | unite | denominateur_ou_population | role_et_limites |
| --- | --- | --- | --- | --- |
| AverageDailyHours | Moyenne des amplitudes valides | heures décimales de présence | Journées valides | Candidat initial ; corrélé à la médiane et aux moyennes horaires |
| MedianDailyHours | Médiane des amplitudes valides | heures | Journées valides | Diagnostic robuste ; ne pas cumuler automatiquement avec la moyenne |
| StdDailyHours | Écart-type échantillon, ddof=1 | heures | n−1 ; NA si moins de deux jours valides | Candidat de dispersion ; pas un diagnostic de comportement individuel |
| MinDailyHours | Minimum valide | heures | Journées valides | Diagnostic ; sensible à la couverture et aux extrêmes |
| MaxDailyHours | Maximum valide | heures | Journées valides | Diagnostic ; sensible à la couverture et aux extrêmes |
| ValidDaysCount | Nombre de paires validées | journées salarié-date | Grille disponible | Qualité/couverture ; pas un nombre de jours contractuellement travaillés |
| IncompletePunchCount | Nombre de dates avec exactement un événement renseigné | journées à paire incomplète | Grille disponible, y compris clés non appariées | Qualité de collecte ; ne pas présenter comme faute ni classer une paire absente comme incomplète |
| LongDaysCount | Nombre de durées valides strictement supérieures à 9 h | journées | Journées valides | Diagnostic ; redondant avec ratio × nombre de jours valides |
| LongDaysRatio | LongDaysCount / ValidDaysCount | proportion 0 à 1 | Journées valides ; NA si zéro | Candidat descriptif ; seuil conventionnel, pas heures supplémentaires |
| AverageArrivalTime | Moyenne linéaire des heures d'arrivée sur paires valides | heures décimales depuis minuit | Même ensemble que AverageDailyHours | Diagnostic ; NA si étendue >12 h ; pas de fuseau connu |
| AverageDepartureTime | Moyenne linéaire des heures de départ sur paires valides | heures décimales depuis minuit | Même ensemble que AverageDailyHours | Diagnostic ; redondance algébrique avec arrivée et durée moyenne |

La moyenne, médiane, min et max excluent les durées inconnues ; l'écart-type échantillon utilise n−1 et reste NA si n<2. Sans jour valide, les durées et le ratio restent NA ; les comptes valent zéro comme dénombrements, sans transformer une durée inconnue en zéro.

Les heures moyennes d'arrivée/départ utilisent les mêmes journées valides, en heures depuis minuit. Une moyenne linéaire est laissée inconnue si l'étendue horaire d'un salarié dépasse 12 h, afin d'éviter un résultat trompeur autour de minuit. La source ne fournit pas de fuseau. Les paires de nuit nécessiteraient une convention et éventuellement une statistique circulaire distincte.

## Sensibilité du seuil et redondance

| seuil_strict_heures | longues_journees | denominateur_paires_valides | ratio_global_pondere_par_jour |
| --- | --- | --- | --- |
| 8.0 | 335835 | 1041930 | 0.32232 |
| 9.0 | 195372 | 1041930 | 0.18751 |
| 10.0 | 105344 | 1041930 | 0.101105 |

Le seuil de 9 h est un choix descriptif, pas une limite légale ni une preuve d'heures supplémentaires. Il n'est pas choisi selon une relation avec la cible. Les seuils 8/10 h sont des contrôles de sensibilité, pas des prédicteurs additionnels.

Les onze variables demandées sont exportées pour inspection. Le trio AverageDailyHours, StdDailyHours, LongDaysRatio constitue un point de départ compact à comparer ultérieurement, sans sélection définitive. Min/max/médiane et heures moyennes sont surtout diagnostiques. LongDaysCount = LongDaysRatio × ValidDaysCount ; sur les mêmes jours valides, AverageDailyHours = AverageDepartureTime − AverageArrivalTime. Ces dépendances interdisent de présenter toutes les colonnes comme des informations indépendantes. Constantes observées : IncompletePunchCount.

## Exemples réels et statistiques

Les tableaux exemples_reels_journaliers.csv, exemples_reels_agreges.csv et controles_exemples_depuis_wide.csv permettent de suivre trois salariés depuis leurs horaires jusqu'aux agrégats. Les trois jours affichés ne sont pas confondus avec l'année entière : l'agrégation porte sur toutes leurs paires valides. Une vérification indépendante depuis les tableaux larges confirme moyenne, médiane, écart-type et compte de longues journées.

Les statistiques descriptives, comptes de manque, corrélations sans cible et qualité par date sont dans results/metrics/badgeages/. Les graphiques sont dans results/figures/badgeages/. La table finale comporte [4410, 12], soit une clé et onze variables.

## Limites éthiques et suite

La présence n'est ni un temps de travail effectif, ni une mesure de productivité, ni une heure supplémentaire certifiée. Les comptes de qualité ne prouvent ni une faute ni une volonté de non-réponse : congés, déplacements, calendrier ou collecte peuvent intervenir. La disponibilité variable peut biaiser les moyennes et les ratios ; elle ne justifie pas un classement disciplinaire. Ne pas faire passer une erreur de collecte pour un trait du salarié.

Les profils RH répétés restent à regrouper dans les futurs découpages. L'apport prédictif sera évalué avec et sans badgeages sous le même protocole de validation, après les prochaines instructions. Aucune conclusion sur leur relation avec Attrition n'est produite ici. Les originaux et les exports nettoyés de l'étape 4 sont inchangés.
