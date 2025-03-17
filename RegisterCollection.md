
### Byte Structure for Flags
```text
Bit Position:  7 6 5 4 3 2 1 0
Flag Meaning:  - - - - - - - R
```

- **Bit 0 (LSB)**: `R` - **Rebaseable Property** (1 = enabled, 0 = disabled)  
- **Bits 1-7**: Reserved for future protocol evolution (must be set to `0` for now)

### Example Usage
- **`00000001`** = Rebaseable enabled  
- **`00000000`** = Rebaseable disabled  
- **`10000001`** = Reserved bits set with rebaseable enabled (not valid yet, reserved for future)

