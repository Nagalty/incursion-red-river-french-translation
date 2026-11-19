# Migration de la V1.0.0 vers la V1.1.1 JSON

La V1.0.0 utilisait FRTranslator sous UE4SS et des PAK de traduction. La V1.1.1 utilise les fichiers JSON officiels dans `%LOCALAPPDATA%\Test_C\Saved\Translations\en`. Ne charge pas simultanément les deux architectures de traduction.

## Avant la migration

1. Ferme le jeu.
2. Vérifie les fichiers de la V1.0.0 avec le manifeste de cette version et préserve les sources nécessaires au retour arrière.
3. Désactive de façon réversible uniquement les PAK de traduction de la V1.0.0 identifiés dans son manifeste, par exemple en ajoutant `.pak.disabled` :
   - `pakchunk997-NagaltyFrenchAlphaWatermark_P.pak` ;
   - `pakchunk999-NagaltyFrenchBatch11_P.pak`.
4. Désactive FRTranslator en déplaçant son dossier hors de `ue4ss\Mods`. Ne supprime pas le chargeur UE4SS partagé si un autre mod l’utilise.
5. Si un PAK LOCRES de traduction distinct est installé, identifie-le avec le manifeste qui lui correspond et désactive seulement ce fichier personnalisé. Ne touche jamais aux PAK officiels.
6. Le PAK optionnel Welcome Operator est indépendant ; il n’est ni inclus ni nécessaire. Gère-le séparément.
7. Préserve tout dossier `%LOCALAPPDATA%\Test_C\Saved\Translations\en` existant hors du chemin actif. Ne fusionne pas les packs à l’aveugle.
8. Installe la V1.1.1 en suivant [les instructions d’installation](INSTALLATION.md).

## Retour à la V1.0.0

Ferme le jeu. Retire uniquement les JSON et `_Version.txt` de la V1.1.1 dont les empreintes correspondent à son manifeste. Restaure ensuite les PAK et le dossier FRTranslator préservés, puis vérifie leurs empreintes avec le manifeste de la V1.0.0. Laisse UE4SS et les autres mods sans rapport avec cette traduction intacts.
