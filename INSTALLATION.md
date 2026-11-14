# Installation — V1.1.0 JSON

## Prérequis

INCURSION: Red River, BuildID de référence `26610539`. Le jeu doit rester réglé sur `English` : les fichiers JSON de la culture anglaise affichent les valeurs françaises.

## Archive à télécharger

`NagaltyFrenchTranslation-IRR-1.1.0-JSON.zip`

## Destination

`%LOCALAPPDATA%\Test_C\Saved\Translations\en`

## Procédure

1. Ferme complètement le jeu.
2. Ouvre `%LOCALAPPDATA%\Test_C\Saved\Translations`.
3. Si un dossier `en` existe déjà, ne fusionne pas les fichiers et ne les écrase pas. Copie ou déplace le dossier entier hors de `Translations`, puis vérifie qu’il est préservé. Si tu ne peux pas le préserver, arrête l’installation.
4. Depuis l’archive, copie le dossier `Translations\en` dans `Translations`. Le chemin final doit être `%LOCALAPPDATA%\Test_C\Saved\Translations\en`.
5. Dans les paramètres du jeu, laisse la langue sur `English`. Ne sélectionne pas Français.
6. Lance le jeu normalement. Le jeu peut créer `_Report.txt` et `_Todo_*.json` ; ce sont des diagnostics, pas des fichiers du pack.

Ce package ne requiert ni UE4SS, ni FRTranslator, ni PAK. N’installe pas deux packs qui ciblent la culture `en` sans avoir préservé l’autre pack et décidé lequel doit être chargé.

Si tu viens de la V1.0.0, suis d’abord [le guide de migration](MIGRATION_DEPUIS_V1.0.0.md).
