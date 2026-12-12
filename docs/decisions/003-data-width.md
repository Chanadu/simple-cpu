# ADR 003 - Data Width

## Context

how big the data bus is going to be, how big the stack width is and all that, how many bits is the ALU gonna use and all that

## Alternatives

- 8 bits
    - is very simple
    - I think complexity would be introduced early with multi-word numbers
    - anything above 255 would be a problem to work with early
    - even with like 2s complement, I would only have -128 to 127
        - very small range
- 32 bits
    - goes up to 2.1M 
    - I dont think I'll have much use for numebrs past the 32K
    - doesn't really fit the minimal complexity goal if I have to handle stuff that big
- 64 bits
    - thats like really big
    - no real use for those extra bits
    - this cpu aint gonna do that much
- custom (not power of 2)
    - Seems like its gonna be alot of work for working with other system and like data packing and other stuff like that
    - it feels like might as well just move up to the next power of 2
        - move from like 12 -> 16 or smth

## Decision

16 bits (2 bytes)

## Rationale

- seems like a good middle ground of avoiding multi-byte numbers while still being a small data width

## References

- Stack Computer: the new wave
    - chapter 8.2: 8.2 16-BIT VERSUS 32-BIT HARDWARE
    - obv its not too relevant for the present day, but the logic makes sense for trying to make smth simple
