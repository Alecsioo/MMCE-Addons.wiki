
# Flux and Vis Hatches

The flux and Vis Hatches offer multiblocks the capability to have the two **Thaumcraft** chunk resources integrate into your recipes. 

The flux hatch has 3 variants, the input and output respectively, and the scrubber, allowing you to just remove flux from the surrounding chunk/s. While the Vis hatch only has a input and output version.

## Recipe JSON Example

```json
// FLUX
{
    "type": "modularmachineryaddons:flux",
    "io-type": "output",
    "amount": 1000,
    "chunkRange": 2
}

// VIS
{
    "type": "modularmachineryaddons:vis",
    "io-type": "output",
    "amount": 1000,
    "chunkRange": 2
}
```
 In this recipe:
- **type**: Specifies the type of hatch as `flux`, or 'vis' for the second one.
- **io-type**: Specifies whether the flux hatch is an `input` or `output`. In this example, it is set to `output`.
- **amount**: Defines how much flux is being transferred (in this case, 1000 units).
- **chunkRange**: Defines the range of chunks the flux hatch will affect. In this case, it affects chunks within a range of 2.

### Multi-Chunk Behavior

The flux and vis Input and Output Hatches support multi-chunk behavior. This means the hatch can apply its requirements across multiple chunks in the world. If multiple chunks are involved, the total required amount of flux or vis Will is split across the chunks.

    All chunks must be loaded for the hatch to operate. If any chunk in the range is unloaded, the hatch will not function.
    The required amount is distributed evenly across all loaded chunks in the specified range.
    If a requirement (e.g., a limit) is applied, all chunks must satisfy it for the hatch to work.


## ZS Integration

In **ZenScript (ZS)**, you can use multiple overloads for adding Flux or Vis Input and Output to your recipes using the following:

```
// FLUX
>>> PLACE CODE HERE <<<

// VIS
>>> PLACE CODE HERE <<<

```
("Primer" being whatever you want to name the val, of course.)

Here’s an example of how to use the ZenScript methods for adding flux and Vis

```

import mods.modularmachinery.RecipeBuilder;

val primer = >>CODE HERE ... PLACE CODE FOR BOTH FLUX AND VIS? <<

```
