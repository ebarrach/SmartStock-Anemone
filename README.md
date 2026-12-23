# SmartStock-Anemone

[![Qodana sur main](https://github.com/ebarrach/SmartStock-Anemone/actions/workflows/qodana_code_quality.yml/badge.svg)](https://github.com/ebarrach/SmartStock-Anemone/actions/workflows/qodana_code_quality.yml)

SmartStock-Anemone est un atelier pour explorer deux comportements de [SmartStock](https://github.com/ebarrach/SmartStock), une armoire de consommables médicaux. Comment rapprocher une pesée et un scan lors d’un retrait ? Comment une mesure de température devient-elle une consigne de ventilation ? L’atelier exécute les modèles Bach avec Anemone JLAMP24 et affiche le contenu du Blackboard après chaque pas.

[Démarrage](#démarrage-sous-windows) · [Scénarios](#deux-scénarios-à-essayer) · [Appels au moteur](code/anemone-visualizer/JLAMP24_TOOLS.md) · [Rapport Anemone (LaTeX)](SmartStock_RapportAnemone.tex) · [Tests](#tests) · [Contribuer](CONTRIBUTING.md) · [Licence](LICENSE)

## Ce que contient l’atelier

| Vue | Ce qu’on peut y faire |
| --- | --- |
| Démonstrations | Injecter une pesée, un scan ou une mesure dans les scénarios préparés et suivre l’exécution. |
| Création de scénarios | Modifier les définitions et l’agent, les valider et lancer un pas ou une séquence bornée. |
| Blackboard interactif | Déposer ou retirer des termes, filtrer l’affichage et ouvrir les outils dans le même espace de travail. |

Le Blackboard interactif donne accès aux agents interactif et autonome, aux définitions, au Model Checker et au Rule Checker. Les outils d’un espace partagent son Blackboard. L’éditeur de scénarios, les autres espaces et les démonstrations ont leurs propres contextes. Les brouillons de l’atelier restent disponibles pendant la navigation de la page, jusqu’à son rechargement.

## Démarrage sous Windows

Il faut un JDK 8 (`java` et `javac` dans le `PATH`), sbt, PowerShell et un navigateur récent. La compilation Scala.js sous JDK 8 émet un avertissement de dépréciation. Node.js et npm servent aux tests.

Le lanceur cherche JLAMP24 dans [`code/Anémone/`](code/Anémone/README.md), au chemin `code/Anémone/root-assembly-0.1.0-SNAPSHOT.jar`. On peut indiquer une autre copie avec `-AnemoneJar` ou la variable `ANEMONE_JAR`. Le panneau **Diagnostic moteur** affiche le `CodeSource` des classes réellement chargées.

Les commandes suivantes partent de la racine du dépôt.

```powershell
Set-Location code/anemone-visualizer
sbt fastLinkJS
powershell -NoProfile -ExecutionPolicy Bypass -File .\bridge\start.ps1 -Port 8095
```

Ouvrir <http://127.0.0.1:8095/>. Pour lancer une autre instance, choisir un port libre. `Ctrl+C` ou le bouton **Quitter** arrête l’instance concernée. Le lanceur place les classes Java compilées dans un dossier propre au port.

## Deux scénarios à essayer

### Retirer une boîte de compresses

Dans la démo **Stock**, déclencher la pesée, puis avancer jusqu’à l’attente du scan. Ajouter le DataMatrix et reprendre l’exécution. En partant de 40 unités, le modèle de cette démo aboutit à `stock(compresse,39)` et à `retrait_confirme(compresse)`. Le Blackboard permet de regarder à quel pas la confirmation apparaît.

### Changer la consigne à 27 °C

Dans **Création de scénarios**, charger **Régulation thermique**, valider et exécuter. Avec les définitions fournies, l’agent dépose une mesure à 27 °C et la séquence produit `ventilation(75)`. Dans le champ **Définitions**, remplacer `fan(t270)=75.` par `fan(t270)=60.`. Conserver le même agent, valider de nouveau et relancer. Le Blackboard doit alors contenir `ventilation(60)`.

Ces deux manipulations portent sur les modèles Bach de l’atelier. Elles documentent le retrait simulé et la consigne calculée dans le Blackboard.

## Architecture

```mermaid
flowchart TD
    UI["Interface Scala.js et Laminar"] -->|"HTTP"| Bridge["Bridge JVM"]
    Bridge --> Editor["Éditeur de scénarios"]
    Bridge --> Workshop["Blackboard interactif"]
    Bridge --> Demos["Démonstrations"]
    Editor --> Engine["Anemone JLAMP24"]
    Workshop --> Engine
    Demos --> Engine
    Bridge -.->|"Instantanés SSE des vues concernées"| UI
```

Dans l’éditeur, le bridge charge les définitions analysées par `parse_prgm` et construit l’arbre de l’agent avec `parse_agent`. Il enregistre le contexte quand les analyses réussissent. À l’exécution, `ABSimulExec.run_one()` avance sur cet arbre. L’interface reçoit ensuite le Blackboard et l’agent restant. Le Workbench utilise son propre client typé et sa propre façade. Le détail des routes et des appels est dans le [guide des outils JLAMP24](code/anemone-visualizer/JLAMP24_TOOLS.md).

| Emplacement | Contenu |
| --- | --- |
| [`src/main/scala/smartstock/`](code/anemone-visualizer/src/main/scala/smartstock/) | Navigation, vues Laminar et client du Workbench. |
| [`bridge/`](code/anemone-visualizer/bridge/) | Lancement, serveur local, sessions et façades JVM. |
| [`anemone-scenarios/`](code/anemone-visualizer/anemone-scenarios/) | Agents et définitions Bach pour le stock et la température. |
| [`experiments/`](code/anemone-visualizer/experiments/) | Tests, sources Demo et fixtures des contrôleurs historiques. |
| [`structure.txt`](structure.txt) | Arborescence détaillée du dépôt. |

## Tests

Lancer une instance dédiée sur `8096` avec la commande de démarrage et le port correspondant. Exécuter les commandes de test dans un autre terminal, depuis la racine du dépôt.

```powershell
Set-Location code/anemone-visualizer
npm.cmd ci --ignore-scripts
$env:SMARTSTOCK_URL = 'http://127.0.0.1:8096'
npm.cmd run test:all
```

Le dernier test de la suite demande l’arrêt de l’instance désignée par `SMARTSTOCK_URL`. Pour les vérifications sans serveur ni JVM Anemone, utiliser `npm.cmd run test:offline`. Cette commande couvre les sources Demo, les fichiers de référence et les chemins du dépôt. Les suites qui contrôlent les traces, les règles et l’exécution native se servent du JAR JLAMP24.

Le [workflow Qodana](https://github.com/ebarrach/SmartStock-Anemone/actions/workflows/qodana_code_quality.yml) porte sur l’analyse statique. Le badge renvoie à GitHub Actions, où le workflow est actuellement désactivé. Les tests de l’atelier se lancent avec les commandes ci-dessus.

## Contribution et droits

Les règles de contribution sont dans [CONTRIBUTING.md](CONTRIBUTING.md). Le fichier [LICENSE](LICENSE) reprend celui du projet SmartStock. Le moteur JLAMP24 et les ressources tierces conservent leurs mentions propres. Voir la [notice JLAMP24](code/anemone-visualizer/JLAMP24_NOTICE.md) et le [dossier du moteur](code/Anémone/README.md).
