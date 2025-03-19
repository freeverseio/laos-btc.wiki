```markdown
# RegisterOwnership

The `RegisterOwnership` command registers ownership of token slots for a LAOS NFT collection on Bitcoin using OP_RETURN outputs.

## Command Structure

```text
OP_RETURN | OP_15 | BRC721_OP_REGISTER_OWNERSHIP | COLLECTION_ID | SLOTS_BUNDLES
```

### Field Descriptions

- **`OP_RETURN`** (0x6a): Marks the output as non-spendable.
- **`OP_15`** (0x5f): Identifies BRC721 commands.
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

> **Note:** All values after the RegisterOwnership command are encoded in LEB128 format.

## Examples

### Example 1: Collection ID "5:7" with multiple bundles and ranges

```text
0x6a5f0105070203101102050808012022
```

Breakdown:
- `0x6a`: OP_RETURN
- `0x5f`: OP_15 (BRC721 identifier)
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

### Example 2: Collection ID "200:7" with same bundles structure

```text
0x6a5f01C801070203101102050808012022
```

Breakdown:
- `0x6a`: OP_RETURN
- `0x5f`: OP_15 (BRC721 identifier)
- `0x01`: RegisterOwnership command
- `0xC801`: Collection block (200) in LEB128
- `0x07`: Collection tx index (7) in LEB128
- Rest of the encoding is identical to Example 1

## Validation Rules

1. The collection ID must reference a valid, previously registered BRC-721 collection.
2. Each slot can only be registered once.
3. The transaction must be authorized by the owner of the collection or a delegate.
4. The ranges must be valid (start ≤ end).
5. Any additional bytes after the defined structure will be ignored.

## Notes

- LEB128 encoding provides compact representation for numeric values
- Each range is inclusive (both start and end values are included in the range)
- Bundle structure allows efficient grouping of non-contiguous token ranges
```


The `RegisterOwnership` command registers ownership of token slots for a LAOS NFT collection on Bitcoin using OP_RETURN outputs.

## Command Structure output[0]
```text
OP_RETURN | OP_15 | BRC721_OP_REGISTER_OWNERSHIP | COLLECTION_ID | SLOTS_BUNDLES
```

### Field Descriptions
- **`OP_RETURN`** (0x6a): Marks the output as non-spendable.
- **`OP_15`** (0x5f): Identifies BRC721 commands.
- **`BRC721_OP_REGISTER_OWNERSHIP`** (0x01): Identifies the `RegisterOwnership` command.
- **`COLLECTION_ID`**: LEB128 encoded collection identifier consisting of:
  - Block number 
  - Transaction index 
- **`SLOTS_BUNDLES`**: LEB128 encoded slot bundles:
  - Number of bundles 
  - For each bundle:
    - Number of ranges in bundle 
    - For each range:
      - Start value
      - End value 

### example with Collection id "5:7" bundle0 [10..11][2..5][8], bundle1[0x20 .. 0x22]
```0x6a (OP_RETURN) | 5f (OP_15) | 01 (BRC_REG_OWEN) | 05 (coll_id_block) | 07 ( coll_id_tx ) | 02 (bundle count) | 03 (interval count) | 10 | 11 | 02 | 05 | 08 | 08 | 01 (interval count) | 20 | 22 | skip ......```


`0x6a5f0105070203101102050808012022`

### example with Collection id "200:7" bundle0 [10..11][2..5][8], bundle1[0x20 .. 0x22]
```0x6a (OP_RETURN) | 5f (OP_15) | 01 (BRC_REG_OWEN) | C801(coll_id_block) | 07 ( coll_id_tx ) | 02 (bundle count) | 03 (interval count) | 10 | 11 | 02 | 05 | 08 | 08 | 01 (interval count) | 20 | 22 | skip ......```


`0x6a5f01C801070203101102050808012022`
 


N bunder | R0 n intervals LEB128 | I0start (LEB128) | I0end (LEB128) | (1 number let's speak) |
|R1 n intervar .....
|RN-1 n internals

[1 bundle] [1..3][14..22][23] ... 
[2 bundle] [
--------------------------
all together => slot_bundles

utxo1 -> receiver


## Example

A RegisterOwnership command for collection 300:1 with two bundles:
1. Token IDs 0-3 and 4-10, assigned to mrEqurom3cKudH7FaDrF3j1DJePLcjAU3m
2. Max u128 value token ID, assigned to initial owner (bcrt1p...)

```
OP_RETURN | OP_15 | 0x01 | [300,1] | [2,2,0,3,4,10,1,340282366920938463463374607431768211455,340282366920938463463374607431768211455]
```

Let's break down this example SLOTS_BUNDLES field:
```
[2,2,0,3,4,10,1,340282366920938463463374607431768211455,340282366920938463463374607431768211455]
```

This field uses a nested LEB128 encoding structure:

1. `2` - The total number of slot bundles (in this case, two bundles)

2. First bundle details:
   - `2` - Number of ranges in this first bundle
   - `0,3` - First range: from token ID 0 to token ID 3 (inclusive)
   - `4,10` - Second range: from token ID 4 to token ID 10 (inclusive)
   
   This first bundle assigns token IDs 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, and 10 to the address specified as the recipient (mrEqurom3cKudH7FaDrF3j1DJePLcjAU3m).

3. Second bundle details:
   - `1` - Number of ranges in this second bundle
   - `340282366920938463463374607431768211455,340282366920938463463374607431768211455` - A single token ID (the maximum possible u128 value, 2^128-1)
   
   This second bundle assigns token ID 2^128-1 to the initial owner address (bcrt1pswcsgefgmts0esvgvw0hx3w3xf68ce8yf9tmsgu5ltlj5kmrcjlqd402f3).


## Validation Rules
1. The collection ID must reference a valid, previously registered collection
2. Slot ranges must not overlap within the same slots bundle
3. A transaction may contain multiple RegisterOwnership outputs
4. The recipient of each output becomes the owner of the specified token slots
5. If no recipient is specified, the initial_owner address is used
