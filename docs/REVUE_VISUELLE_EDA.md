# Revue visuelle EDA — 5 décembre 2026

Les 57 PNG ont été ouverts en cinq planches de douze figures maximum. Les axes, unités, légendes, proportions et effectifs restent lisibles à la taille native ; les graphiques longs utilisent des barres horizontales. Pearson/Spearman ont une échelle −1 à 1 ; la heatmap des taux a une échelle 0–100 % et indique n et g.

La première revue a révélé des taux multivariés négatifs ou trop faibles : débordement de sommes Int8 lors du produit par 100. La formule a été corrigée en flottants, les tableaux et figures régénérés, puis leurs taux vérifiés numériquement depuis les effectifs. La heatmap finale a été rouverte séparément : par exemple 80/273 donne 29,3 %, 12/110 donne 10,9 %, et 0/92 donne bien 0 %. Aucun pourcentage négatif conservé.

Les cinq commentaires sont immédiatement sous chaque image dans les sorties du notebook et dans le rapport ; un test contrôle les vrais séparateurs de paragraphes. Les p-values petites sont affichées avec chiffres significatifs. Les cellules inconnues restent masquées, sans faux zéro.

Les planches sont des fichiers de revue locaux non publiés ; les figures individuelles, le catalogue et le rapport sont versionnés. La revue ne transforme pas une observation descriptive en effet causal ou en preuve d’utilité prédictive.
