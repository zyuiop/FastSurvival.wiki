# Aide à la configuration de FastSurvival

## Génération

FastSurvival permet d'améliorer la génération naturelle en ajoutant de nombreux blocs dans le sous sol.

```yaml
generator:
  # Active ou désactive la génération améliorée
  enabled: true
  
  # Règles de génération
  rules:
  - material: DIAMOND_ORE # Bloc à ajouter
    data: 0 # (facultatif) data du block
    perChunk: 4 # Nombre de clusters à ajouter dans chaque chunk
    minY: 0 # altitude de génération minimale
    maxY: 64 # altitude de génération maximale
    clusterSize: 5 # taille des clusters générés
    deleteOthers: false # Lorsque cette option est activée, les autres blocs du type sont remplacés par de la STONE.
```

## Amélioration des loots

Permet de remplacer de l'IRON ORE par de l'IRON INGOT *2, par exemple

```yaml
lootReplacer:
  # Activer ou désactiver
  enabled: true
  rules:
  # Règle de catégorie 1 : remplacer simplement le loot
  - sourceMaterial: CACTUS # Source
    targetMaterial: LOG # Remplacé par
  # Catégorie 2 : replacer et/ou multiplier
  - sourceMaterial: DIAMOND # Source
    targetMaterial: DIAMOND # Remplacé par
    targetMutltiplier: 2 # multiplié par
  # Catégorie 3 : remplacer avec une certaine probabilité
  - sourceMaterial: SAPLING # Source
    targetMaterial: APPLE # remplacé par
    targetProbability: 0.1 # avec une probabilité de
```

## Amélioration des drops des entités

```yaml
entitiesDrops:
  # Activer ou désactiver
  enabled: true
  rules:
  # Type 1 : répare du stuff
  - entityType: SKELETON # Entité
    material: BOW # Item
    type: repair # type = repair
  # Type 2 : ajoute des loots
  - entityType: PIG # Entité
    material: LEATHER # Loot a ajouter
    type: add # type = add
    randomMin: 1 # Minimum par stack
    randomMax: 6 # Maximum par stack
```

## Génération de Nether

Cette fonctionnalité permet de "générer" des forteresses du nether dans l'overworld.
Ces forteresses sont des schématics fournies dans le dossier `FastSurvival/schematics`. Le plugin vient également avec un certain nombre de schematics.

```yaml
netherGen:
  enabled: true # Activer la génération de nethers
  probability: 0.01 # Probabilité de génération d'un nether dans un chunk
  log: false # true affiche les temps de génération de chaque nether
```

## Améliorations individuelles

```yaml
# Remplacer les crafts d'outils en bois par de la pierre
higherCrafts: true

# Casser les arbres totalement en cassant une buche
fasterTrees: true # The trees break completely

# Casser l'obsidienne plus vite
fasterObisidian: true # Obsidian can be broken faster

# Tous les outils cassent tous les minerais et les lootent
stoneBreaksAll: true # Any pickaxe can mine anything as if it was a diamond pickaxe

# Mettre à jour automatiquement
# Attention, une mise à jour automatique RELOAD le serveur.
# Si vous voulez contrôler les mises à jour, utilisez la commande /update et n'activez pas cette option
autoUpdate: false # update the plugin automatically
```