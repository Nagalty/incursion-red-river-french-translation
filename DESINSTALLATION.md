# Désinstallation — V1.1.0 JSON

1. Ferme complètement le jeu.
2. Ouvre `%LOCALAPPDATA%\Test_C\Saved\Translations\en`.
3. Compare les empreintes des fichiers avec `SHA256SUMS.txt` fourni à la racine de l’archive utilisée. Retire uniquement les fichiers `en_001.json` à `en_034.json` et `_Version.txt` qui correspondent exactement aux empreintes du pack.
4. Conserve `_Report.txt`, les fichiers `_Todo_*.json`, les fichiers d’autres packs et tout fichier dont l’origine est incertaine.
5. Si un fichier livré a été modifié ou si son empreinte ne correspond plus, préserve-le hors de `Translations` au lieu de le supprimer.
6. Supprime le dossier `en` uniquement s’il est vide.

Ce package n’installe aucun binaire du jeu, composant UE4SS, script Lua, PAK ou fichier de sauvegarde.
