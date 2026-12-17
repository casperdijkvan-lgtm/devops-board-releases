# DevOps Board

Downloads van DevOps Board, een Mac-app voor het Azure DevOps-board. Deze repository bevat alleen de releases.

## Installeren

1. Download **DevOpsBoard.dmg** bij de [nieuwste release](https://github.com/casperdijkvan-lgtm/devops-board-releases/releases/latest). (DevOpsBoard.zip is voor de automatische updates; die heb je niet nodig.)
2. Open de DMG en sleep **DevOps Board.app** naar de map Programma's in hetzelfde venster.
3. Open de app. macOS blokkeert hem de eerste keer, want hij is niet door Apple ondertekend: ga naar Systeeminstellingen → Privacy en beveiliging en kies **Open toch**.
4. Vul bij Instellingen (⌘,) je organisatie, project, team en board in, en een Azure DevOps-token.
   Maak het token in Azure DevOps via User settings → Personal access tokens, voor je organisatie, met alleen de scope **Work Items: Read & write**. Meer heeft de app niet nodig.

## Updates

De app zoekt zelf elk uur naar een nieuwe versie, en ook als je Instellingen opent, en vraagt of hij die mag installeren. Zelf zoeken kan via DevOps Board → Zoek naar updates…
