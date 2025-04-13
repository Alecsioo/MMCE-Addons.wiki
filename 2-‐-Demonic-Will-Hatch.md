# Demonic Will Input and Output Hatches

The **Demonic Will Input** and **Output Hatches** in **Modular Machinery Addons** are enhanced versions of the corresponding hatches found in **MMCE**. These hatches support multi-chunk behaviour.

## Features

### Demonic Will Types
The following are the available types:

- **DEFAULT**
- **CORROSIVE**
- **DESTRUCTIVE**
- **VENGEFUL**
- **STEADFAST**

These types are referenced in recipes when defining the required Demonic Will for input or output.

### Recipe JSON Example

You can define recipes for Demonic Will hatches in JSON format. Below is an example of how to define an **Output Hatch** using a multi-chunk configuration:

```json
{
    "type": "modularmachineryaddons:willmultichunk",
    "will-type": "default", 
    "io-type": "output",
    "maxPerChunk": 20000,
    "amount": 1000,
    "chunkRange": 1
}
```
# Demonic Will Input and Output Hatches

In this recipe:

- **`will-type`**: Specifies the type of Demonic Will (e.g., `default`, `corrosive`, etc.).
- **`io-type`**: Specifies whether this hatch is an `input` or `output`.
- **`maxPerChunk`**: The maximum amount of Demonic Will per chunk in **output mode** (must be a positive number).
- **`amount`**: The total amount of Demonic Will to process.
- **`chunkRange`**: The range of chunks the hatch can operate over (defaults to `0`, which means only the chunk the hatch is in will be affected). This must be a positive number.

### Optional Fields

- **`minPerChunk`** (Input mode only): The minimum amount of Demonic Will per chunk (must be a positive number). Used in **input mode** to prevent a hatch from going below a set limit when inputting a given will type.
- **`maxPerChunk`** (Output mode only): The maximum amount of Demonic Will per chunk (must be a positive number). Used in **output mode** to prevent a hatch from going above a set limit when outputting a given will type.

### Multi-Chunk Behavior

The **Demonic Will Input and Output Hatches** support **multi-chunk behavior**. This means the hatch can apply its requirements across multiple chunks in the world. If multiple chunks are involved, the total required amount of Demonic Will is split across the chunks.

- **All chunks must be loaded** for the hatch to operate. If any chunk in the range is unloaded, the hatch will not function.
- The required amount is distributed evenly across all loaded chunks in the specified range.
- If a requirement (e.g., a limit) is applied, all chunks must satisfy it for the hatch to work.

### ZS Integration

In **ZenScript (ZS)**, you can use multiple overloads for adding **Demonic Will Input** and **Output** to your recipes.

Here’s an example of how to use the ZenScript methods for adding Demonic Will requirements:

#### Input Example:

```zenscript
import mods.modularmachinery.RecipeBuilder;

val primer = RecipeBuilder.newBuilder("someUniqueRecipeName", "someMachineRegistryName", recipeTime);
primer.addWillInput(1, 1000, 100, 20000, "default");
```

Where all the possible methods are defined:
```@ZenMethod
    public static RecipePrimer addWillInput(RecipePrimer primer, int chunkRange, int amount, int minPerChunk, int maxPerChunk, String willType) {
        return addRequirement(primer, () -> RequirementWillMultiChunk.from(IOType.INPUT, chunkRange, amount, minPerChunk, maxPerChunk, willType));
    }

    @ZenMethod
    public static RecipePrimer addWillInput(RecipePrimer primer, int amount, int minPerChunk, int maxPerChunk, String willType) {
        return addWillInput(primer, 0, amount, minPerChunk, maxPerChunk, willType);
    }

    @ZenMethod
    public static RecipePrimer addWillInput(RecipePrimer primer, int amount, String willType) {
        return addWillInput(primer, 0, amount, 0, Integer.MAX_VALUE, willType);
    }

    @ZenMethod
    public static RecipePrimer addWillOutput(RecipePrimer primer, int chunkRange, int amount, int minPerChunk, int maxPerChunk, String willType) {
        return addRequirement(primer, () -> RequirementWillMultiChunk.from(IOType.OUTPUT, chunkRange, amount, minPerChunk, maxPerChunk, willType));
    }

    @ZenMethod
    public static RecipePrimer addWillOutput(RecipePrimer primer, int amount, int minPerChunk, int maxPerChunk, String willType) {
        return addWillOutput(primer, 0, amount, minPerChunk, maxPerChunk, willType);
    }

    @ZenMethod
    public static RecipePrimer addWillOutput(RecipePrimer primer, int amount, String willType) {
        return addWillOutput(primer, 0, amount, 0, Integer.MAX_VALUE, willType);
    }
```

For example, if you want to use the last one you would do:
`primer.addWillOutput(10, "default")`