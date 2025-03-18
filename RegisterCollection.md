# RegisterCollection 

## Introduction
The `RegisterCollection` command registers a new NFT collection on Bitcoin using OP_RETURN outputs.

## Command Structure
```text
OP_RETURN | OP_15 | BRC721_OP_REGISTER_COLLECTION | H160_ADDRESS | FLAGS_BYTE
``` 

### Field Descriptions
- **`OP_RETURN`** (0x6a): Marks the output as non-spendable.
- **`OP_15`** (0x5f): Identifies BRC721 commands.
- **`BRC721_OP_REGISTER_COLLECTION`** (0x00): Identifies the `RegisterCollection` command.
- **`H160_ADDRESS`** (20 bytes): Controller's address.
- **`FLAGS_BYTE`** (1 byte): Configuration options.

### Byte Structure for Flags
```text
Bit Position:  7 6 5 4 3 2 1 0
Flag Meaning:  - - - - - - - R
```

### Flags Byte


- **Bit 0 (LSB)**: `R` - **Rebaseable Property** (1 = enabled, 0 = disabled)  
- **Bits 1-7**: Reserved for future protocol evolution (must be set to `0` for now)

## Example 

`0x6a5f00abcffffffffffffffffffffffffffffffffffcba01`


### Explanation
- `0x6a` = OP_RETURN (non-spendable)
- `0x5f` = OP_15 (BRC721 identifier)
- `0x00` = RegisterCollection command
- `abcf...fcba` = Example `H160_ADDRESS`
- `0x01` = Flags Byte (`Rebaseable` enabled)

## Validation Rules

1. Any additional bytes after the defined structure will be ignored.
