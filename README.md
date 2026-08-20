# INN Poste — les installateurs

Ce dépôt ne contient **aucun code**. Il ne sert qu'à une chose : héberger les
installateurs d'INN Poste et le fichier que les postes déjà installés
interrogent pour savoir s'ils sont à jour.

Le code vit dans `JPITH/inn-dashboard`, sous `src-tauri/` et `poste/`.

## Pourquoi un dépôt séparé, et public

`inn-dashboard` est **privé**. Les fichiers attachés à la Release d'un dépôt
privé exigent un jeton GitHub pour être téléchargés — un salarié n'en a pas, et
l'application non plus au moment de se mettre à jour. Les installateurs y
seraient donc invisibles pour ceux à qui ils sont destinés.

Ce dépôt-ci est public, et il peut l'être sans rien exposer :

- un installateur ne contient **aucun secret** — l'adresse du serveur y est,
  comme dans n'importe quelle application, et rien d'autre ;
- installer l'application ne donne accès à rien : la première ouverture réclame
  un **code d'installation**, obtenu dans INN, valable une fois et trente
  minutes ;
- ce qui protège la mise à jour n'est pas le secret du fichier, c'est sa
  **signature**. Chaque poste porte la clé publique et refuse tout paquet signé
  autrement.

## Ce qu'on y trouve

| Fichier | Système |
|---|---|
| `.msi`, `.exe` | Windows |
| `.dmg` | macOS — un fichier par processeur, Apple Silicon et Intel |
| `.AppImage`, `.deb` | Linux |
| `latest.json` | ce que les postes installés lisent pour se mettre à jour |

`latest.json` est produit par le workflow **« Poste — installateurs »** de
`inn-dashboard`. Il n'est pas écrit à la main, et une Release en **brouillon**
ne le sert pas : `releases/latest/download/` ne résout que sur une Release
publiée.

## Installer

Prenez le fichier de votre système dans la [dernière
Release](https://github.com/JPITH/inn-poste-releases/releases/latest), puis
demandez votre code d'installation à votre responsable — ou depuis l'écran
Pointage d'INN.

⚠️ **Les binaires ne sont pas encore signés** au sens de Windows et macOS :
SmartScreen et Gatekeeper afficheront un avertissement à la première ouverture.
C'est le durcissement suivant. La signature de *mise à jour*, elle, est une
autre chose — elle existe, et c'est elle qui empêche qu'on remplace
l'application par autre chose.
