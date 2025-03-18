# RegisterOwnership Command Specification

The `RegisterOwnership` command registers ownership of token slots for a LAOS NFT collection on Bitcoin using OP_RETURN outputs.

## Command Structure
```text
OP_RETURN | OP_15 | BRC721_OP_REGISTER_OWNERSHIP | COLLECTION_ID | SLOTS_BUNDLES
```

### Field Descriptions
- **`OP_RETURN`** (0x6a): Marks the output as non-spendable.
- **`OP_15`** (0x5f): Identifies BRC721 commands.
- **`BRC721_OP_REGISTER_OWNERSHIP`** (0x01): Identifies the `RegisterOwnership` command.
- **`COLLECTION_ID`**: LEB128 encoded collection identifier consisting of:
  - Block number (LEB128 encoded)
  - Transaction index (LEB128 encoded)
- **`SLOTS_BUNDLES`**: LEB128 encoded slot bundles:
  - Number of bundles (LEB128 encoded)
  - For each bundle:
    - Number of ranges in bundle (LEB128 encoded)
    - For each range:
      - Start value (LEB128 encoded)
      - End value (LEB128 encoded)

### Input YAML Format
RegisterOwnership commands are typically specified in YAML files with the following structure:

```yaml
collection_id: <BLOCK>:<TX>
initial_owner: <BITCOIN_ADDRESS>
outputs:
  - slots_bundle: [[<START_1>, <END_1>], [<START_2>, <END_2>], ...]
    recipient: <BITCOIN_ADDRESS>  
  - slots_bundle: [[<START_3>]]   # Single value range
    # No recipient means initial_owner is used
```

- **`collection_id`**: The collection identifier in format `<BLOCK>:<TX>`
- **`initial_owner`**: Default recipient Bitcoin address
- **`outputs`**: List of slot bundles to register
  - **`slots_bundle`**: List of ranges, each specified as `[start, end]` or `[single_value]`
  - **`recipient`**: Optional Bitcoin address for this bundle (defaults to initial_owner)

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
