Dotzip has various classes that house utility methods for Fabric Datagen. These Classes are named as `(DatagenObject)Utils`.

## Configured Features
ConfiguredFeaturesUtils contains only registry methods for simple convinience

```java
public class ConfiguredFeaturesUtils {
     public static RegistryKey<ConfiguredFeature<?, ?>> registerKey(String mod_id, String name) {
        return RegistryKey.of(RegistryKeys.CONFIGURED_FEATURE, new Identifier(mod_id, name));
    }
    public static <FC extends FeatureConfig, F extends Feature<FC>> void register(Registerable<ConfiguredFeature<?, ?>> context, RegistryKey<ConfiguredFeature<?, ?>> key, F feature, FC configuration) {
        context.register(key, new ConfiguredFeature<>(feature, configuration));
    }
}
```
These are method for easily registering configured features

## Loot Tables
LootTableUtils contains a utility method to add drops to blocks from a `List`
```java
public class LootTableUtils extends FabricBlockLootTableProvider {
    public void singleBlockLootTableFromList(List<Block> blocks) {
        for(Block block : blocks) {
            if (block instanceof SlabBlock) {
                addDrop(block, slabDrops(block));
            } else if (block instanceof DoorBlock) {
                addDrop(block, doorDrops(block));
            } else {
                addDrop(block);
            }
        }
    }
}
```
## Placed Features
PlacedFeaturesUtils is similar to ConfiguredFeaturesUtils in that it only contains registry methods
```java
public class PlacedFeaturesUtils{
    public static RegistryKey<PlacedFeature> registerKey(String mod_id, String name) {
        return RegistryKey.of(RegistryKeys.PLACED_FEATURE, new Identifier(mod_id, name));
    }
    public static void register(Registerable<PlacedFeature> context, RegistryKey<PlacedFeature> key, RegistryEntry<ConfiguredFeature<?, ?>> configuration, List<PlacementModifier> modifiers) {
        context.register(key, new PlacedFeature(configuration, List.copyOf(modifiers)));
    }
}
```

## Recipes
RecipeUtils has one utility method for registering a wood set
```java
public class RecipeUtils extends FabricRecipeProvider {
    private RecipeUtils(FabricDataOutput output) {
        super(output);
    }
    public static void offerWoodSet(Consumer<RecipeJsonProvider> consumer, String modid, Ingredient woodIngredient, Block planks, SlabBlock slab, PressurePlateBlock pressurePlateBlock, ButtonBlock buttonBlock, DoorBlock doorBlock, FenceBlock fenceBlock, FenceGateBlock fenceGateBlock, StairsBlock stairsBlock, TrapdoorBlock trapdoorBlock) {
        offerSlabRecipe(consumer, RecipeCategory.DECORATIONS, slab, planks);
        offerPressurePlateRecipe(consumer, pressurePlateBlock, planks);
        offerShapelessRecipe(consumer, buttonBlock, planks, modid, 1);
        createDoorRecipe(doorBlock, woodIngredient).criterion(hasItem(Items.OAK_PLANKS), conditionsFromTag(ItemTags.WOODEN_DOORS)).offerTo(consumer);
        createFenceRecipe(fenceBlock, woodIngredient).criterion(hasItem(Items.OAK_PLANKS), conditionsFromTag(ItemTags.WOODEN_FENCES)).offerTo(consumer);
        createFenceGateRecipe(fenceGateBlock, woodIngredient).criterion(hasItem(Items.OAK_PLANKS), conditionsFromTag(ItemTags.FENCE_GATES)).offerTo(consumer);
        createStairsRecipe(stairsBlock, woodIngredient).criterion(hasItem(Items.OAK_PLANKS), conditionsFromTag(ItemTags.WOODEN_STAIRS)).offerTo(consumer);
        createTrapdoorRecipe(trapdoorBlock, woodIngredient).criterion(hasItem(Items.OAK_PLANKS), conditionsFromTag(ItemTags.WOODEN_TRAPDOORS)).offerTo(consumer);
    }

    @Override
    public void generate(Consumer<RecipeJsonProvider> consumer) {

    }
}
```