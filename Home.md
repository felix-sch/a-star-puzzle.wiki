# Documentation

## Problem
- Given nxn puzzle with random numbers
- need to be sorted in ascending order
- what is a valid move

## Background
- how does the a star algorithm work

## Approach
- approach must make use of a star algorithm
- reference to existing puzzle solving implementations
- what is different? moves and therefore heuristics
- for 3x3 there are 9 new steps after each state
- need of a puzzle object which can be used to represent moves and states
- need of an algorithm function which can deal with puzzles
- need of specific heuristics for this specific problem

## Implementation
- start with a puzzle class, can be initialized with array or csv file
- class outline and comments concerning functions
- algorithm implementation (why priority queues?)
- first simple heuristic (is field at the right place?)
- further heuristics and justification
- final class diagram

## Testing
- Unit tests ensure the correct functioning of methods
- 3x3 puzzle can be solved

## Evaluation of heuristics
- plot performance of distance vs. pair vs. combined (with different weightings) heuristics

## Conclusion
