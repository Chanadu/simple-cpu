# ADR 004 - Memory Addressability

## Context

how many bits each address referneeces

## Alternatives

- byte (8 bits)
    - like lc3 does byte addressing with 16 bit data width
    - each address has to be even
    - makes string addressing easier
    - makes arrays and pointers and stack stuff a bit more computational bc of the 2*i instead of i
- nibble (4 bits)
    - works best with decimal values
    - like calculator tpye htings
- bit
    - makes bitmasks and flags super easy
    - reduces effectivity a lot
- \>16 bits
    - seems kinda pointless

## Decision

16-bits / word-addressability

## Rationale

- with 16 bit addressability, there is no sub address stuff
- makes the math for arrays and the stack pointers super easy

## References

- Chapter 11.8 - Essentials of Computer Architecture - Douglas Comer
    - byte vs word addressability
