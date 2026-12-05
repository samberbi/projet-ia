# Plan de réalisation — HumanForYou

Mis à jour après l’EDA ; horodatage dans `docs/verification_etape_07.json`.

Le cadrage et les étapes utilisateur 2 à 7 sont réalisés, y compris la séparation par groupes demandée avec la fusion. Chaque étape met à jour `ETAT_PROJET.md` et les journaux concernés. Les prochaines analyses utilisent exclusivement le développement ; aucun calendrier n'est inventé en l'absence de date de soutenance.

| Étape | Travaux prévus | Critère de fin | Statut |
|---|---|---|---|
| 1. Cadrage et environnement | Formaliser objectifs, périmètre et protocole ; inventorier ensuite l'environnement et les versions | Cadrage disponible et environnement reproductible vérifié | Réalisé : venv, dépendances figées, kernel et notebook |
| 2. Collecte | Vérifier les sources, organiser les copies de travail, tracer leur origine et leurs empreintes | Cinq sources accessibles, originaux inchangés | Réalisé avec fichiers fournis confirmés CESI ; téléchargement direct bloqué par authentification |
| 3. Audit | Types, identifiants, valeurs manquantes, domaines, cohérences et profils répétés | Rapport et contrôles reproductibles sur les cinq sources | Réalisé : notebook exécuté, 555 lignes de dictionnaire, 82 règles, 13 figures, 23 tests réussis |
| 4. Nettoyage | Définir les règles déterministes ; traiter noms, formats et anomalies avérées | Règles justifiées, nombre de lignes suivi, aucune correction arbitraire | Réalisé : cinq tables intermédiaires, schéma et manifeste ; 4 410 salariés conservés par table ; 31 tests réussis ; aucune imputation statistique |
| 5. Variables de badgeage | Apparier entrées/sorties, vérifier dates et durées, agréger par salarié | Calculs vérifiés sur des cas représentatifs ; unités et limites documentées | Réalisé : table 4 410 × 12, notebook exécuté, 45 tests ; aucune conclusion sur Attrition |
| 6. Fusion | Joindre les tables par identifiant et auditer les cardinalités | Une ligne par identifiant retenu ; pertes et doublons expliqués | Réalisé : 4 410 × 40, trois LEFT JOIN un-à-un sans perte ni multiplication, 58 tests réussis |
| 7. Développement et test | Définir les groupes sans la cible ; réserver le test ; fixer la validation | Groupes disjoints et protocole enregistré avant entraînement | Split final figé dans l'étape utilisateur 6 : 3 528/882 salariés, 1 176/294 groupes, graine 42 ; validation croisée de développement à préciser |
| 8. EDA | Étudier distributions et associations sur le développement ; préparer les hypothèses | Graphiques commentés, effectifs et limites visibles | Réalisé : 38 variables, 57 figures commentées, tests groupés/Holm, 11 tests ; développement seul, exposition historique déclarée |
| 9. Prétraitement | Construire les pipelines et choisir l'imputation et l'encodage | Ajustement réservé à l'apprentissage, y compris dans chaque pli | À faire |
| 10. Modèles initiaux | Référence naïve, modèle interprétable et modèles complémentaires justifiés | Comparaisons sous un protocole commun | En attente d'instructions |
| 11. Évaluation | Analyser erreurs, métriques, seuils et variabilité sur le développement | Compromis métier explicite, résultats vérifiables | À faire |
| 12. Optimisation | Expériences ciblées sur variables, hyperparamètres et seuil | Chaque essai a une hypothèse, un résultat et une décision | À faire |
| 13. Sélection et test final | Figer le choix puis évaluer sur le test réservé | Résultats finaux séparés des résultats de sélection | À faire |
| 14. Interprétation | Expliquer le modèle et la stabilité des facteurs | Associations distinguées des effets causaux | À faire |
| 15. Recommandations RH | Relier les observations à des actions envisageables et à leur validation | Pistes concrètes, limites et indicateurs de suivi | À faire |
| 16. Éthique et durabilité | Consolider les décisions suivies pendant toutes les étapes | Document argumenté et points de contrôle explicites | Journal ouvert ; travail transversal |
| 17. Bibliographie | Consulter, vérifier et annoter les sources au fil du projet | Références réellement utilisées, apports et licences tracés | Registre initial ouvert |
| 18. Notebook final | Consolider code, explications et résultats dans HumanForYou_Final.ipynb | Exécution complète depuis un noyau neuf, sorties cohérentes | À faire |
| 19. Soutenance | Construire le récit de 20 minutes et préparer les questions | Présentation chronométrée et choix défendables | À faire |

## Dépendances et contrôles transversaux

La décision sur les profils répétés précède la séparation des données. Les traitements qui apprennent des valeurs dans les données, notamment l'imputation, attendent cette séparation. Les étapes 4 à 6 ne doivent donc pas apprendre de paramètres sur l'ensemble des salariés.

L'éthique, les sources et les explications pédagogiques sont suivies dès le début, même si leurs documents finaux sont consolidés aux étapes 16 à 18. Les noms des algorithmes, les budgets de calcul et les métriques prioritaires seront arrêtés lors des étapes correspondantes, avec leur justification.

## Structure pédagogique de chaque étape

1. Question traitée et résultat attendu.
2. Notions expliquées en français simple.
3. Méthodes envisageables, choix retenu et justification.
4. Code commenté, fonctions utilisées et explication des passages difficiles.
5. Résultats effectivement calculés et lecture des tableaux ou graphiques.
6. Contrôles effectués et erreurs rencontrées ; indiquer « aucune » si nécessaire.
7. Limites et implications éthiques.
8. Questions possibles du jury et réponses fondées sur le travail réalisé.

## Questions de cadrage pour le jury

- **Pourquoi une classification supervisée ?** La cible possède deux modalités connues dans les données historiques ; on cherche à estimer cette cible à partir des caractéristiques disponibles auparavant.
- **Pourquoi réserver un test ?** Il sert à évaluer la procédure figée sur des observations non utilisées pour l'ajuster. L'exploration globale déjà effectuée devra toutefois être déclarée.
- **Pourquoi séparer par groupes ?** Des profils répétés pourraient permettre à un modèle de retrouver dans le test ce qu'il a déjà vu pendant l'apprentissage.
- **Pourquoi ne pas utiliser seulement l'exactitude ?** Les non-départs sont majoritaires ; une règle constante obtient déjà 83,88 % sans identifier un seul départ.
- **Peut-on affirmer qu'une faible satisfaction cause un départ ?** Non. Une association observée ne suffit pas à isoler un effet causal ni à garantir l'effet d'une action RH.
