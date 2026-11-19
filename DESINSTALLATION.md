# Désinstallation — V1.1.1 JSON

1. Ferme complètement le jeu.
2. Ouvre `%LOCALAPPDATA%\Test_C\Saved\Translations\en`.
3. Compare les fichiers avec les empreintes de `SHA256SUMS.txt` (les chemins des fichiers du paquet sont relatifs à `Translations/en`).
4. Retire uniquement `en_001.json` à `en_034.json` et `_Version.txt` appartenant à Nagalty French Translation et dont les empreintes correspondent.
5. Si une empreinte diffère, préserve le fichier et ne le supprime pas automatiquement.
6. Garde `_Report.txt`, les fichiers `_Todo_*.json`, les fichiers d’autres packs et tout fichier dont l’origine est incertaine.
7. Supprime le dossier `en` uniquement s’il est vide.

Ce paquet n’installe aucun binaire, composant UE4SS, script Lua, PAK ni fichier de sauvegarde.
