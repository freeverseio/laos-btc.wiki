The `RegisterOwnership` command registers ownership of token slots for a LAOS NFT collection on Bitcoin using OP_RETURN outputs.

## Output_0 Structure

**`OP_RETURN`** | **`OP_PUSHNUM_15`** | bitcoin_slice( **`BRC721_OP_REGISTER_OWNERSHIP`** | **`COLLECTION_ID`** | **`SLOTS_BUNDLES`** )

### Field Descriptions

- **`OP_RETURN`** (0x6a): Marks the output as non-spendable.
- **`OP_PUSHNUM_15`** (0x5f): Identifies BRC721 commands.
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

## Examples

```text
0x6a5f0f01C801070203101102050808012022
```

Breakdown:
- `0x6a`: OP_RETURN
- `0x5f`: OP_PUSHNUM_15 
- _`0x0f`: bitcoin slice size_
- `0x01`: RegisterOwnership command
- `0xC801`: Collection block (200) in LEB128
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

## Syntax Validation Rules

If any of the following syntax checks fail, the transaction is completely disregarded:

1. Slot ranges must be valid (start ≤ end).
1. Slot ranges must not overlap, either within a bundle or across multiple bundles. In other words, each registered slot must belong to only one bundle.
1. `Output_0` must not contain any additional bytes beyond the defined structure.
1. The number of outputs in the transaction, including Output_0, must be ≥ `(Number of bundles + 1)`

## Transaction Input Validation Rules

If any of the following syntax checks fail, the transaction is completely disregarded:

1. The transaction must contain at least one input, namely Input_0.
1. This input must be a P2TR input (other schemes are not supported in v1). For later reference, we define its lock-script as `P2TR-lock-script`.

## State-Related Validation Rules

1. The collection ID must reference a valid, previously registered BRC-721 collection.
1. All slots registered in this TX must be new: none can have been registered in any previous TX. 

## Token ID and Ownership Assignment

1. The lock-script of each of UTXO determines the owner of all NFTs contained in that UTXO.
1. The tokenID assigned to each NFT in each UTXO is:
```
initOwner = RIPEMD-160(SHA-256( P2TR-lock-script ))
tokenId = concat( slot, initOwner )
```

## Order assignment

Within each output UTXO, all registered NFTs inherit a natural left-to-right order. For example, if a UTXO has the following slot ranges in the OP_RETURN output: `[10,11][3,4]`, the resulting order is `10,11,3,4`.

More precisely, since a token is uniquely identified by the pair (BitcoinCollectionId, tokenID), the sorting follows:

| UTXO index | tokenId |
|---------------|---------------|
| 0        | `BitcoinCollectionID : concat(10, h160(input0-signer))` |
| 1        | `BitcoinCollectionID : concat(11, h160(input0-signer))` |
| 3        | `BitcoinCollectionID : concat(3, h160(input0-signer))` |
| 4        | `BitcoinCollectionID : concat(4, h160(input0-signer))` |

Although after a register ownership transaction all `BitcoinCollectionID` values and all `h160(input0-signer)` values remain the same, this will not necessarily be the case after mix transactions.