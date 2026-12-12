# ADR 002 - CPU Architecture

## Context

picking the future cpu architecture

## Alternatives

- register based
    - similar to LC-3 in ECE 120
- accumulator based
    - seems to be really simple
    - seems a bit too simplistic
    - more complex code seems to need alot of memory reading/writing
- direct memory based
    - doesnt use any type of intermediatery
    - directly accesses memory all of the time

## Decision

- stack based architecture

## Rationale
- shorter instructions
    - dont have to encode registers or all that
- seemingly simpler datapath
    - everything goes to the stack
- similar to the RPN (reverse polish notation) I worked with before

## References

- Stack Computers: The New Wave

