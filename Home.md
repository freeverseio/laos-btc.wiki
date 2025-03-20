# LAOS-BTC Wiki: BRC721 Protocol

Welcome to the LAOS-BTC wiki! This documentation covers the BRC721 protocol, a standard for Non-Fungible Tokens (NFTs) on Bitcoin.

## Protocol Overview

The BRC721 protocol enables the creation and management of NFT collections on Bitcoin. It uses OP_RETURN outputs with a specific structure to encode operations related to NFT collections.

### Protocol Identifier

All BRC721 protocol commands start with:
- **`OP_RETURN`** (0x6a): Marks the output as non-spendable
- **`OP_15`** (0x5f): Identifies this as a BRC721 protocol command

Following these identifiers, each command includes a specific operation code and operation-specific data.

### Core Operations

The BRC721 protocol currently supports the following core operations:

| Operation Code | Name | Description |
|----------------|------|-------------|
| 0x00 | RegisterCollection | Creates a new NFT collection |
| 0x01 | RegisterOwnership | Assigns ownership of token slots |

### Command Structure

Each BRC721 command follows this general structure:

```
OP_RETURN | OP_15 | OPERATION_CODE | OPERATION_SPECIFIC_DATA
``` 


## Protocol Features

- **Collection Registration**: Define new NFT collections with specific properties
- **Token Ownership**: Register and transfer ownership of token slots
- **Range-Based Token Management**: Efficiently manage groups of tokens using ranges
- **Rebaseable Collections**: Optional feature allowing collection rebasing

## Getting Started

To learn more about specific operations:
- [RegisterCollection](RegisterCollection.md): Create new NFT collections
- [RegisterOwnership](RegisterOwnership.md): Assign token ownership

For technical implementations and tools, please refer to the LAOS-BTC GitHub repositories.