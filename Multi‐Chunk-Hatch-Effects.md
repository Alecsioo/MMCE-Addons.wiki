# Multi-Chunk Behaviour

Some requirements in **Modular Machinery Addons**, specifically those related to chunks, support **I/O** across a configurable chunk range. This means that certain requirements can be applied to multiple chunks, not just the chunk where the hatch is located.

## How It Works

When a hatch is configured to use multi-chunk behavior, it operates as follows:

1. **Chunk Range Determination**: Starting from the chunk where the hatch is placed, the system calculates the surrounding chunks within the defined range. The range is configurable through the mod's configuration options.

2. **All Chunks Must Be Loaded**: For multi-chunk behavior to work, **all chunks in the range must be loaded**. If any chunk within the range is unloaded, the hatch will not process any of the chunks.

3. **Splitting the Requirement**: Once all chunks are loaded, the system splits the required amount (as defined in the recipe) by the number of chunks in the range. This means the resource or action is evenly distributed across all chunks, and each chunk processes its allocated portion individually.

4. **Satisfying Limits**: If a specific requirement has upper or lower limits (e.g., a minimum amount of an item or energy), **all chunks must satisfy those limits for the hatch to function properly**. If any chunk fails to meet the requirements, the entire process will fail.

## Example Scenario

Consider a recipe where the hatch requires a total of 100 items to be processed. If the hatch is configured to work across 5 chunks:

- The total of 100 items is divided equally, with each chunk responsible for processing 20 items.
- If any chunk is unloaded or doesn't meet the required limit (e.g., it cannot handle 20 items), the hatch will not work, and the process will be halted.

## Notes

- Multi-chunk behavior is only applicable to certain requirements. Where applicable, this will be mentioned in the requirement documentation.
- All chunks in the specified range must be loaded, meaning they need to be in the active area of the game world.
- The chunk range is configurable, but keep in mind that larger ranges will demand more system resources.
- This behavior is useful for distributing large amounts of resources or actions across a larger area, without requiring the entire operation to happen in one chunk.

## Additional Information

If you have further questions about multi-chunk behavior or want to configure it for your setup, refer to the configuration section or visit the [GitHub repository](https://github.com/your-repo) for more details.
