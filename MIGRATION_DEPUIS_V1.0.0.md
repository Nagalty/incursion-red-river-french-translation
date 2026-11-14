# Migration de la V1.0.0 vers la V1.1.0 JSON

La V1.0.0 utilisait FRTranslator sous UE4SS et deux PAK de traduction. La V1.1.0 utilise les JSON officiels dans `%LOCALAPPDATA%\Test_C\Saved\Translations\en`. Ne charge pas les deux architectures simultanément.

## Avant la migration

1. Ferme le jeu.
2. Vérifie les fichiers V1.0.0 avec le manifeste de cette release et préserve les sources nécessaires au retour arrière.
3. Désactive réversiblement uniquement ces PAK de traduction en ajoutant, par exemple, l’extension `.pak.disabled` :
   - `pakchunk997-NagaltyFrenchAlphaWatermark_P.pak`
   - `pakchunk999-NagaltyFrenchBatch11_P.pak`
4. Désactive uniquement FRTranslator en déplaçant son dossier hors de `ue4ss\Mods`. Ne supprime pas UE4SS ni son chargeur partagé : d’autres mods peuvent en dépendre.
5. Si un autre PAK LOCRES de traduction est installé, identifie-le avec le manifeste de son propre pack et désactive seulement ce fichier personnalisé. Ne touche jamais aux PAK officiels.
6. Si `%LOCALAPPDATA%\Test_C\Saved\Translations\en` existe, préserve-le hors du répertoire actif avant d’installer la V1.1.0.
7. Suis [les instructions d’installation](INSTALLATION.md).

## Retour à la V1.0.0

Ferme le jeu. Retire uniquement les fichiers V1.1.0 dont les empreintes correspondent à `SHA256SUMS.txt`, puis restaure les noms d’origine des PAK préservés et le dossier FRTranslator. Vérifie les empreintes restaurées. Laisse UE4SS et les mods sans rapport avec cette traduction intacts.

Le PAK Welcome Operator est un complément indépendant : il n’est inclus dans aucun des deux packages et doit être géré séparément.
