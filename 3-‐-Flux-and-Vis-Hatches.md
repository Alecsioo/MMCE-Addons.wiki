
# Flux and Vis Hatches Details

## Flux Hatch

Flux hatches are used to I/O Thaumcraft Flux. They can be defined as follows:

```json
{
    "type": "modularmachineryaddons:flux",
    "io-type": "output",
    "amount": 1000,
    "chunkRange": 2
}
```

### Explanation:
- **type**: Specifies the type of hatch as `flux`.
- **io-type**: Specifies whether the flux hatch is an `input` or `output`. In this example, it is set to `output`.
- **amount**: Defines how much flux is being transferred (in this case, 1000 units).
- **chunkRange**: Defines the range of chunks the flux hatch will affect. In this case, it affects chunks within a range of 2.

### ZenScript Example for Flux:

```zen
@ZenMethod
public static RecipePrimer addFluxInput(RecipePrimer primer, float amount, int chunkRange) {
    return addRequirement(primer, () -> RequirementFlux.from(IOType.INPUT, chunkRange, amount));
}

@ZenMethod
public static RecipePrimer addFluxInput(RecipePrimer primer, float amount) {
    return addFluxInput(primer, amount, 0);
}

@ZenMethod
public static RecipePrimer addFluxOutput(RecipePrimer primer, float amount, int chunkRange) {
    return addRequirement(primer, () -> RequirementFlux.from(IOType.OUTPUT, chunkRange, amount));
}

@ZenMethod
public static RecipePrimer addFluxOutput(RecipePrimer primer, float amount) {
    return addFluxOutput(primer, amount, 0);
}
```

- **addFluxInput**: Adds a flux input requirement with a specified amount and chunk range.
- **addFluxOutput**: Adds a flux output requirement with a specified amount and chunk range.
- The second version of the methods allows you to omit the chunk range, defaulting it to 0.

---

## Vis Hatch

Vis hatches are used for Thaumcraft Vis I/O. They can be defined as follows:

```json
{
    "type": "modularmachineryaddons:vis",
    "io-type": "input",
    "amount": 50,
    "chunkRange": 1
}
```

### Explanation:
- **type**: Specifies the type of hatch as `vis`.
- **io-type**: Specifies whether the vis hatch is an `input` or `output`. In this example, it is set to `input`.
- **amount**: Defines how much vis is being transferred (in this case, 50 units).
- **chunkRange**: Defines the range of chunks the vis hatch will affect. In this case, it affects chunks within a range of 1.

### ZenScript Example for Vis:

```zen
@ZenMethod
public static RecipePrimer addVisInput(RecipePrimer primer, float amount, int chunkRange) {
    return addRequirement(primer, () -> RequirementVis.from(IOType.INPUT, chunkRange, amount));
}

@ZenMethod
public static RecipePrimer addVisInput(RecipePrimer primer, float amount) {
    return addVisInput(primer, amount, 0);
}

@ZenMethod
public static RecipePrimer addVisOutput(RecipePrimer primer, float amount, int chunkRange) {
    return addRequirement(primer, () -> RequirementVis.from(IOType.OUTPUT, chunkRange, amount));
}

@ZenMethod
public static RecipePrimer addVisOutput(RecipePrimer primer, float amount) {
    return addVisOutput(primer, amount, 0);
}
```

- **addVisInput**: Adds a vis input requirement with a specified amount and chunk range.
- **addVisOutput**: Adds a vis output requirement with a specified amount and chunk range.
- The second version of the methods allows you to omit the chunk range, defaulting it to 0.
