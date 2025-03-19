# RegisterCollection

The `RegisterCollection` command registers a new LAOS NFT collection on Bitcoin using OP_RETURN outputs.

## Output_0 Structure

```text
OP_RETURN | OP_15 | BRC721_OP_SIZE | BRC721_OP_REGISTER_COLLECTION | H160_ADDRESS | FLAGS_BYTE
```

### Field Descriptions
- **`OP_RETURN`** (0x6a): Marks the output as non-spendable.
- **`OP_15`** (0x5f): Identifies BRC721 commands.
- **`BRC721_OP_SIZE`**: LEB128-encoded size of the remaining data in bytes.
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
- `0x5f`: OP_15 (BRC721 identifier)
- `0x16`: Size of remaining data (22 bytes) in LEB128
- `0x00`: RegisterCollection command
- `abcf...fcba`: Example `H160_ADDRESS` (20 bytes)
- `0x01`: Flags Byte (`Rebaseable` enabled)

## Validation Rules

1. Any additional bytes after the defined structure will be ignored.
