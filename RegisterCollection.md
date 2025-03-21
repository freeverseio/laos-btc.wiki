# RegisterCollection

The `RegisterCollection` command registers a new LAOS NFT collection on Bitcoin using OP_RETURN outputs.

## Output_0 Structure

**`OP_RETURN`** | **`OP_PUSHNUM_15`** | bitcoin_slice( **`BRC721_OP_REGISTER_COLLECTION`** | **`H160_ADDRESS`** | **`FLAGS_BYTE`** )

### Field Descriptions
- **`OP_RETURN`** (0x6a): Marks the output as non-spendable.
- **`OP_PUSHNUM_15`** (0x5f): Identifies BRC721 commands.
- **`BRC721_OP_REGISTER_COLLECTION`** (0x00): Identifies the `RegisterCollection` command.
- **`H160_ADDRESS`** (20 bytes): LAOS collection address.
- **`FLAGS_BYTE`** (1 byte): Configuration options.

### Flags Byte
```text
Bit Position:  7 6 5 4 3 2 1 0
Flag Meaning:  - - - - - - - R
```

- **Bit 0 (LSB)**: `R` - **Rebaseable Property** (1 = enabled, 0 = disabled)  
- **Bits 1-7**: Reserved for future protocol evolution (must be set to `0` for now)

## Example 

```text
0x6a5f1600abcffffffffffffffffffffffffffffffffffcba01
```

Breakdown:
- `0x6a`: OP_RETURN (non-spendable)
- `0x5f`: OP_PUSHNUM_15 (BRC721 identifier)
- _`0x16`: bitcoin slice size_
- `0x00`: RegisterCollection command
- `abcf...fcba`: Example `H160_ADDRESS` (20 bytes)
- `0x01`: Flags Byte (`Rebaseable` enabled)

## Validation Rules

1. Any additional bytes after the defined structure will be ignored.
