# Contribuer à SmartStock-Anemone

SmartStock-Anemone est un projet universitaire de l’Université de Namur. Pour signaler un problème ou proposer une amélioration, ouvre une issue en décrivant le scénario, le résultat attendu et le résultat observé.

## Proposer une modification

1. Crée une branche à partir de `main`.
2. Fais une modification ciblée et respecte les conventions du module concerné.
3. Lance les vérifications pertinentes décrites dans le [README](README.md#tests).
4. Mets à jour la documentation si la manipulation change.
5. Ouvre une pull request vers `main` et indique les vérifications effectuées.

## Reproduire un cas Anemone

Pour un problème de scénario, joins le texte des définitions et de l’agent, le Blackboard initial et les étapes nécessaires pour retrouver le résultat. Si une trace est disponible, indique la formule utilisée ainsi que l’état obtenu au rejeu.

Précise si les vérifications utilisent JLAMP24 ou les sources Demo hors ligne. Les chemins du mode natif doivent appeler le parseur et le moteur JLAMP24. Utilise une instance de test dédiée, car `test:all` ferme l’instance cible en fin de suite.

## Droits et ressources externes

Publie uniquement les sources et ressources que tu es autorisé à fournir. Conserve les mentions exigées par les composants tiers et consulte la [notice JLAMP24](code/anemone-visualizer/JLAMP24_NOTICE.md) avant de modifier les éléments liés au moteur. Garde les clés, les données personnelles, les sorties de compilation, les notes locales et les copies supplémentaires du JAR hors des contributions.
