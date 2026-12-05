# Journal des expérimentations Machine Learning

Ouvert le 3 décembre 2026.

**Aucune expérimentation ML n'a été réalisée. Aucun modèle n'a été entraîné, évalué ou sélectionné.** Les statistiques descriptives du pré-audit ne sont pas des performances de modèle.

Ce journal sera rempli à partir des étapes d'entraînement autorisées. Avant le premier essai, enregistrer le protocole : version et empreintes des données, groupes, partitions, graine, validation, métriques et règle de sélection. Le test réservé ne servira pas à choisir les essais.

## Fiche à remplir pour chaque essai réel

- Identifiant et date :
- Question ou hypothèse :
- Source du code et versions des bibliothèques :
- Jeu de données, variables et version :
- Groupes et partitions utilisés :
- Prétraitement et lieu de son ajustement :
- Modèle, hyperparamètres et graine :
- Méthode de validation :
- Métriques observées et variabilité :
- Seuil et méthode de sélection du seuil :
- Temps d'exécution et environnement :
- Contrôles de fuite et vérifications :
- Erreurs rencontrées et résolution :
- Interprétation, limites et décision :
- Emplacement des sorties reproductibles :

Conserver les essais moins bons et les échecs utiles. Une amélioration n'est affirmée qu'après une comparaison équitable sous le même protocole. Le résultat final sur le test doit être clairement distingué des scores de développement.

## Point d'étape — 3 décembre 2026, collecte et environnement

Toujours aucune expérimentation ML. Les tests utilisent des exemples artificiels pour vérifier des fonctions, sans entraîner un modèle. Le XML des tests dans `results/metrics/` n'est pas une métrique prédictive. Le notebook de collecte n'effectue que les imports, contrôles de versions et d'intégrité, et l'affichage des dimensions.

## Étape utilisateur 3 — audit terminé

Aucun modèle entraîné, aucune partition sauvegardée et aucune optimisation. Les calculs illustratifs de risque de fuite (48 % de groupes partagés et 96 % de lignes test avec un membre en apprentissage pour des groupes de trois à 20 % de test sous affectation indépendante) sont des probabilités théoriques, pas des métriques ML. Les statistiques globales de qualité et les sorties d'audit ne constituent pas une expérimentation prédictive.

## Étape utilisateur 4 — nettoyage structurel

Aucun modèle ni imputeur statistique entraîné. Les types, noms et NA sont harmonisés de façon déterministe ; les quartiles IQR calculés servent uniquement au contrôle descriptif et ne remplissent aucune cellule. Le choix d'un imputeur futur et ses paramètres restent à valider sur les données de développement, avec apprentissage dans chaque pli et respect des groupes de profils.

## Étape 5 — feature engineering

Onze indicateurs de présence calculés sans interpréter la cible. Seuil >9 h fixé comme convention descriptive, sensibilité 8/10 h seulement ; pas de sélection par performance. Le futur essai avec/sans badgeages devra utiliser les mêmes partitions par groupes et métriques, sans sélectionner les variables sur le test. Aucun modèle ni score prédictif produit à cette étape.

## Étape utilisateur 6 — protocole de comparaison figé

Versions A/B préparées avec 27/38 caractéristiques, y et clés séparés. Split commun 80/20 par groupes stratifiés, graine 42 : 3 528 salariés / 1 176 groupes en développement, 882 / 294 au test. Affectations enregistrées localement et verrouillées ; pas de recherche de graines ou de score comparatif. Les taux de cible affichés sont des contrôles de stratification, pas des performances.

Aucun modèle, imputeur, scaler ou sélection de variables appris. Les prochaines expériences utiliseront exclusivement load_development() et une validation croisée respectant les groupes ; le test attendra l'évaluation finale d'une procédure figée. Les analyses globales antérieures restent une limite déclarée.

## Étape utilisateur 7 — hypothèses exploratoires, aucune expérience ML

EDA sur développement seulement. Les écarts d’ancienneté, satisfaction, déplacements et présence sont descriptifs. Les fortes corrélations et identités de badgeage motivent des variantes compactes à comparer, sans suppression définitive. Le faible écart marginal de StdDailyHours ne démontre pas son inutilité prédictive.

Quatorze tests catégoriels admissibles sont groupés et corrigés par Holm ; aucun score prédictif ni choix automatique. Le statut matrimonial associé n’est pas pour autant éthiquement admissible. Les prochains pipelines devront être appris dans chaque pli groupé ; A/B utiliseront les mêmes plis. Aucun modèle, imputeur, scaler, hyperparamètre ou seuil choisi ou ajusté. Test non lu pour l’analyse.
