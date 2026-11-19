# Installation — V1.1.1 JSON

## Compatibilité

INCURSION: Red River, BuildID `26761568`. Laisse la langue du jeu sur `English` : le paquet utilise la culture JSON `en` pour afficher les traductions françaises.

## Téléchargement et destination

Télécharge l’archive V1.1.1 depuis [Nexus Mods](https://www.nexusmods.com/incursionredriver/mods/278), source principale du paquet.

Destination : `%LOCALAPPDATA%\Test_C\Saved\Translations\en`.

## Nouvelle installation

1. Ferme complètement le jeu.
2. Ouvre `%LOCALAPPDATA%\Test_C\Saved\Translations`.
3. Si un dossier `en` existe déjà, préserve-le entièrement hors de `Translations`. Ne fusionne pas à l’aveugle un autre pack utilisant cette culture. Arrête-toi si tu ne peux pas préserver l’existant ou si son origine est incertaine.
4. Depuis l’archive, copie `Translations\en` dans `Translations`. Le chemin final doit être `%LOCALAPPDATA%\Test_C\Saved\Translations\en`.
5. Dans les paramètres du jeu, laisse la langue sur `English`.
6. Démarre le jeu normalement.

## Mise à jour depuis la V1.1.0 JSON

1. Ferme le jeu et préserve le dossier `en` existant hors de `Translations`.
2. Vérifie les empreintes des fichiers du paquet avec `SHA256SUMS.txt`.
3. Remplace uniquement les fichiers `en_001.json` à `en_034.json` et `_Version.txt` appartenant à Nagalty French Translation.
4. Garde `_Report.txt`, les fichiers `_Todo_*.json`, les fichiers d’autres packs et tout fichier inconnu.
5. Laisse la langue du jeu sur `English`.

Le jeu peut créer des rapports et fichiers de diagnostic dans ce dossier. Ils ne font pas partie de la traduction et doivent être préservés.

Cette version n’exige ni UE4SS, ni FRTranslator, ni script Lua, ni PAK de localisation. Le PAK optionnel Welcome Operator est séparé, non inclus et non requis.
