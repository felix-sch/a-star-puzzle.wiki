# Problem
- Given nxn puzzle with random numbers
- need to be sorted in ascending order
- what is a valid move

# Background
- how does the a star algorithm work

# Approach
- approach must make use of a star algorithm
- reference to existing puzzle solving implementations
- what is different? moves and therefore heuristics
- for 3x3 there are 9 new steps after each state
- need of a puzzle object which can be used to represent moves and states
- need of an algorithm function which can deal with puzzles
- need of specific heuristics for this specific problem

# Implementation
- start with a puzzle class, can be initialized with array or csv file
- class outline and comments concerning functions
- algorithm implementation (why priority queues?)
- first simple heuristic (is field at the right place?)
- further heuristics and justification
- final class diagram

# Testing
The class `AStarTest` under `/test/AStarTest.java` uses the popular framework **JUnit** to ensure the following features:

* puzzle moves should work (How does the puzzle look like if I push a field into a row or column?)
* heuristics should be calculated correctly (Does a heuristic returns the assumed value?)
* A* should solve a puzzle (Does the determined solution equal the goal puzzle?)

A sample unit test for heuristics:

```java
@Test
public void heuristicsShouldBeCalculatedCorrectly() {
  Puzzle goal = Puzzle.createGoal(3);

  DistanceHeuristic dh = new DistanceHeuristic();
  PairHeuristic ph = new PairHeuristic(p.getSize());
  CombinedHeuristic ch = new CombinedHeuristic(dh, ph);

  assertEquals("Heuristic of goal state should be 0", 0, dh.calcHeuristic(goal));
  assertEquals("Heuristic of goal state should be 0", 0, ph.calcHeuristic(goal));
  assertEquals("Heuristic of goal state should be 0", 0, ch.calcHeuristic(goal));

  // ...
}
```

Merged commits on the master branch pass those tests.

# Profiling
A* makes use of heuristics to determine which state should be chosen next to continue calculations. So the algorithm highly depends on a good prediction of the current heuristic. In the following we introduce three basic heuristics as well as derive combinations of those and vary the weightings between them.

## Basic Heuristics
The **Distance Heuristic** calculates for every number in the puzzle the shortest distance from the current to the final goal position. All distances are summed up and form the heuristic of puzzle. 

A further improvement is to square each distance of a number to its destination before adding it to the sum of distances. We name this **Distance^2 Heuristic**. Thus short distances are valued better than longer ones which is logically correct, because a distance of 1 requires just one step to move the number to the desired position. But if another number has a high distance and there is a need of many further steps, this will possibly shift a lot of other numbers and destroy the whole puzzle - even if they are already many fields at the right position.

The **Pair Heuristic** initially calculates pairs of adjacent fields for each row and column of the sorted goal puzzle, e.g. for a 3x3 puzzle `(1,2), (2,3), ..., (1,4), (4,7)`. A puzzle of size `n` has `2n(n-1)` pairs. The heuristic of a random puzzle is the number of divergent pairs between the current and goal pairs. So the heuristic `h` of a puzzle is always `0 <= h <= 2n(n-1)`.

Finally, we introduce the **Combined Heuristic** which uses multiple basic heuristics and adds them depending on a given weighting, e.g. `1:1`, `1:2`, `3:1`. 

## Performance Tests
In order to establish a fair comparison between the heuristics, we don't compare the time the algorithm needed to solve a specific puzzle. Actually the tests were run on different systems (e.g. vServers with 2/7/10 vCPUs and 2/3/4 GB memory) which makes a big difference in the computation time. But we can **compare the number of closed states and the number of solution steps**. Those measurements don't depend on the used programming language, because Java is obviously not the best choice when it comes to performance tests. The closed list size shows, how many puzzle states have been already analyzed. So a low list size indicates a good performance of the algorithm and also a good prediction of the used heuristic - whereas the final number of calculated steps indicates the quality of the determined solution. 

Further statistics are based on the given implementation and make of use of the class `PerformanceTest` located at `/test/PerformanceTest.java`

- plot performance of distance vs. pair vs. combined (with different weightings) heuristics

# Conclusion
- A* is successful at solving puzzles
- heuristic x delivers the fasted solution
- heuristic y delivers the best solution