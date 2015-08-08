# FastSurvival configuration help

## Generation

FastSurvival enables you to improve Minecraft's natural generation, adding blocks and ores in the underground.

```yaml
generator:
  # Enables or disable the improved generation
  enabled: true
  
  # Generation rules
  rules:
  - material: DIAMOND_ORE # Block type to add
    data: 0 # (optional) the data value of the block to add
    perChunk: 4 # Number of clusters to add per chunk
    minY: 0 # minimal ore spawn Y
    maxY: 64 # maximal ore spawn Y
    clusterSize: 5 # generated ore cluster size
    deleteOthers: false # When true, natural blocks of this type are replaced with stone
```

## Improved Drops

```yaml
lootReplacer:
  # Enable or disable
  enabled: true
  rules:
  # Category 1 : Replace loot
  - sourceMaterial: CACTUS # The material to replace
    targetMaterial: LOG # The replacement material
  # Category 2 : replace and/or multiply amount
  - sourceMaterial: DIAMOND # The material to replace
    targetMaterial: DIAMOND # The replacement material
    targetMutltiplier: 2 # Multiply amount per
  # Category 3 : replace with a probability
  - sourceMaterial: SAPLING # The material to replace
    targetMaterial: APPLE # The replacement material
    targetProbability: 0.1 # Only one item in ten will be replaced (10%)
```

## Improved entities loots

```yaml
entitiesDrops:
  # Enable or disable the feature
  enabled: true
  rules:
  # Type 1 : repair stuff
  - entityType: SKELETON # Entity type
    material: BOW # material to repair
    type: repair
  # Type 2 : add loots
  - entityType: PIG # Entity type
    material: LEATHER # material to add
    type: add
    randomMin: 1 # Minimum stack size
    randomMax: 6 # Maximum stack size
```

## Nether Forteress Generation

This feature "generates" nether fortresses into the overworld. These fortresses are Schematics, loaded from files dropped into the `FastSurvival/schematics/` folder. Some schematics are already bundled with the plugin, so you don't need to download anything more to play.

```yaml
netherGen:
  enabled: true
  probability: 0.01 # Probability for a nether fortress to be generated in a chunk
  log: false # When enabled, the server prints total generation time for each fortress. May be usefull if you think the generation cause lags
```

## Misc improvements

```yaml
# Replace wooden tools crafts with stone tools
higherCrafts: true

# When breaking a log, the whole tree is broken
fasterTrees: true

# The obsidian is broken faster
fasterObisidian: true

# All ores can be mined with any tool
stoneBreaksAll: true

# Update automatically
# When enabled, the plugin will check every hour for updates.
# If updates are found, the plugin will upload itself and reload the server.
# When disabled, the plugin check for updates at load and warn operators on join.
# You can update using /update
autoUpdate: false
```