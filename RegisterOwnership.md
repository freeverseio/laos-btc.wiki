The `RegisterOwnership` command registers ownership of token slots for a LAOS NFT collection on Bitcoin using OP_RETURN outputs.

## Command Structure

**`OP_RETURN`** | **`OP_15`** | bitcoin_script_slice( **`BRC721_OP_REGISTER_OWNERSHIP`** | **`COLLECTION_ID`** | **`SLOTS_BUNDLES`** )

### Field Descriptions

- **`OP_RETURN`** (0x6a): Marks the output as non-spendable.
- **`OP_15`** (0x5f): Identifies BRC721 commands.
- **`BRC721_OP_SIZE`**: LEB128-encoded size of the remaining data in bytes.
- **`BRC721_OP_REGISTER_OWNERSHIP`** (0x01): Identifies the `RegisterOwnership` command.
- **`COLLECTION_ID`**: LEB128-encoded collection identifier consisting of:
  - Block number (height where collection was registered)
  - Transaction index within that block
- **`SLOTS_BUNDLES`**: LEB128-encoded token slot ranges:
  - Number of bundles
  - For each bundle:
    - Number of ranges in bundle
    - For each range:
      - Start value (inclusive)
      - End value (inclusive)

> **Note:** All values after the OP_15 are encoded in LEB128 format.

## Examples

### Example 1

```text
0x6a5f0d0105070203101102050808012022
```

Breakdown:
- `0x6a`: OP_RETURN
- `0x5f`: OP_15 (BRC721 identifier)
- `0x0d`: Size of remaining data (14 bytes) in LEB128
- `0x01`: RegisterOwnership command
- `0x05`: Collection block (5) in LEB128
- `0x07`: Collection tx index (7) in LEB128
- `0x02`: Bundle count (2) in LEB128
- First bundle:
  - `0x03`: Range count (3) in LEB128
  - `0x10, 0x11`: Range 1 (16-17) in LEB128
  - `0x02, 0x05`: Range 2 (2-5) in LEB128
  - `0x08, 0x08`: Range 3 (8-8) in LEB128
- Second bundle:
  - `0x01`: Range count (1) in LEB128
  - `0x20, 0x22`: Range 1 (32-34) in LEB128

### Example 2

```text
0x6a5f0e01C801070203101102050808012022
```

Breakdown:
- `0x6a`: OP_RETURN
- `0x5f`: OP_15 (BRC721 identifier)
- `0x0e`: Size of remaining data (15 bytes) in LEB128
- `0x01`: RegisterOwnership command
- `0xC801`: Collection block (200) in LEB128
- `0x07`: Collection tx index (7) in LEB128
- Rest of the encoding is identical to Example 1

## Validation Rules

1. The collection ID must reference a valid, previously registered BRC-721 collection.
2. Slot ranges must not overlap within the same slots bundle
3. The transaction must be authorized by the owner of the collection or a delegate.
4. The ranges must be valid (start ≤ end).
5. If no recipient is specified, the initial_owner address is used
6. The recipient of each output becomes the owner of the specified token slots
7. Any additional bytes after the defined structure will be ignored.


