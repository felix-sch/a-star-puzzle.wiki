# Problem
The **puzzle** of size `5x5` has `25` fields with different numbers. There is an additional free field with another number outside the puzzle. Given a puzzle with random numbers, you have to sort those line by line in an **ascending order** by pushing a free field into a row or column of the puzzle. Valid moves are: The free field can be pushed into a row or column. Thus all fields in this row or column are shifted by one position, which is causing the last field on the opposite side to fall out of the puzzle frame. You can repeat this step with the new free field until all numbers are sorted.

# Background
We are going to use the A* (A star) algorithm to find solutions for random puzzle of size `nxn`. This algorithm gets applied in shortest path findings and there exist a lot of good resources which explain the A* algorithm in detail, e.g. [Introduction to A*](http://theory.stanford.edu/~amitp/GameProgramming/AStarComparison.html) (from Dijkstra to A*). 

# Approach
The implementation must make use of the A* algorithm to determine a solution. This [A* algorithm tutorial](http://heyes-jones.com/astar.php) already describes how to solve an 8 puzzle. We are faced with the challenge to adjust the basic moves and states of the puzzle with our given rules and develop heuristics, which are able to deliver solutions even for `5x5` puzzles in an acceptable time. For the moment we reduce the problem to a `2x2` puzzle:

```
1 3
0 4 Last field: 2
```

We call a whole puzzle with each field at a specific position a **state**. We are now able to push the free field `2` from any side into the puzzle - in total there are `8` possible moves to transform this puzzle into a new state. The following figure visualizes that all valid moves span a tree of states:

![Tree of puzzle states](http://i.imgur.com/ZGUYhbA.png)

In general, the implementation has to generate from one state the next `8 ` new states which are possible by valid moves. New states are collected in a sorted list depending on the heuristic of each state. The heuristic indicates how well a puzzle state is already solved. The algorithm can choose the best next state and continues this process, until the current state equals the goal state:

```
1 2
3 4 Last field: 0
```

Finally, we apply this to a `5x5` puzzle which results in `20` possible moves after a current state. Therefore there is a need of heuristics, which are able give a good prediction to avoid a never ending list of `20^n` unvisited states.

# Implementation
The implementation is realized in Java which is an object-oriented programming language. So we start by creating a **Puzzle class**:

```java
class Puzzle {
  private int[][] numbers;
  private int lastNum, steps, heuristic, size;
  private Puzzle parent;

  public Puzzle(int[][] numbers, int lastNum);
  public Puzzle(int[][] numbers, int lastNum, Puzzle parent);
  public static Puzzle createGoal(int size);
  public static Puzzle fromFile(File file);
  // getters and setters ...
  public boolean isSolved();
  public Puzzle shiftLeft(int row);
  public Puzzle shiftRight(int row);
  public Puzzle shiftUp(int col);
  public Puzzle shiftDown(int col);
  private int[][] copyArray(int[][] array);
}
```

The actual A* algorithm is encapsulated in the **AStar class** which basically contains one static method:

```java
class AStar {
  public static Puzzle calcShortestPath(Puzzle start, IHeuristic h) { /* ... */ }
}
```

`calcShortestPath` takes a start puzzle which is going to be solved. At runtime decisions are made on the basis of the given heuristic, which implements the **interface IHeuristic**:

```java
interface IHeuristic {
  public int calcHeuristic(Puzzle p);
}
```

A first simple heuristic calculation checks, if every field is at its right position - if not, the puzzle's heuristic is increased by `1`. Since this heuristic might be suitable for puzzles of size `2x2` or `3x3`, we are striving for more efficient heuristics. Those are going to be described in point [Profiling: Basic Heuristics](#basic-heuristics). The code sample of the simple heuristic:

```java
class SimpleHeuristic implements IHeuristic {
  public int calcHeuristic(Puzzle p) {
    int heuristic = 0;

    for (int i=0; i<p.getSize(); i++) 
      for (int j=0; i<p.getSize(); j++)
        if (p.getNumbers()[i][j] != i*p.getSize()+j+1)
          heuristic++;

    return heuristic;
  }
}
```

For the moment, we are able to create and move puzzles and calculate the heuristic of each puzzle. Now we are going into the details of the **core method** `Astar.calcShortestPath(Puzzle p, IHeuristic h)`. The high-level pseudo code of the algorithm:

```bash
function calcShortestPath(puzzle, heuristic):
  openList = [puzzle]

  while openList.size > 0:
    current = openList.pullFirst
    closedList.add(current)

    if current.isSolved()
      return current

    for neighbor in getNeighbors(current):
      if closedList.contains(neighbor)
        continue

      neighbor.heuristic = heuristic.calcHeuristic(neighbor)

      if openList.contains(neighbor)
        openList.replace(existing, neighbor)
      else
        openList.add(neighbor)

    openList.sort()

  return null
``` 

The algorithm iterates as long as there are still puzzle states in the open list. The open list gets filled with so called **neighbors**. If you push the free field into any row or column, a new state is created. Therefore the new state is a neighbor of the current puzzle. All new neighbors have the current puzzle as parent, because they were created *through* the parent state. 

We calculate for every neighbor the heuristic and add it to the open list, if it is not already in the closed list. If the neighbor is already in the open list and has a lower heuristic as the existing element, it gets **replaced**.

After adding each iteration the new neighbors to the open list, we sort the open list. Thus we can choose for the next iteration the puzzle state, with the **lowest heuristic**. 

Due to performance improvements the open list is realized with Java's **PriorityQueue**, which guarantees a sorted list based on the sum of the puzzle's heuristic and number of steps after adding an element to the queue:

```java
private static PriorityQueue<Puzzle> open = new PriorityQueue<Puzzle>(10,
  new Comparator<Puzzle>() {
    @Override
    public int compare(Puzzle p1, Puzzle p2) {
      return p1.getSteps() + p1.getHeuristic() - (p2.getSteps() + p2.getHeuristic());
    }
  });
```

The final class diagram is visualized in the following figure (getters and setters are left out for readablity):

![Class diagram](http://i.imgur.com/6LXt5NX.png)

# Testing
The class `AStarTest` under `/test/AStarTest.java` uses the popular framework **JUnit** to ensure the following features:

* How does the puzzle look like if I push a field into a row or column? **Puzzle moves should work.**
* Does a heuristic returns the assumed value? **Heuristics should be calculated correctly.**
* Does the determined solution equal the goal puzzle? **A* should solve a puzzle.**

A sample unit test for heuristics:

```java
@Test
public void heuristicsShouldBeCalculatedCorrectly() {
  Puzzle p = new Puzzle(new int[][] {{9,3,4}, {6,5,0}, {7,2,8}}, 1);

  IHeuristc dh = new DistanceHeuristic();
  IHeuristc ph = new PairHeuristic(p.getSize());
  IHeuristc ch = new CombinedHeuristic(dh, ph);

  assertEquals("Distance heuristic should be 12", 12, dh.calcHeuristic(p));
  assertEquals("Pair heuristic should be 12", 12, ph.calcHeuristic(p));
  assertEquals("Combined heuristic should be 24", 24, ch.calcHeuristic(p));

  // further tests
}
```

Merged commits on the master branch pass those tests.

# Profiling
A* makes use of heuristics to determine which state should be chosen next to continue calculations. So the algorithm highly depends on a good prediction of the current heuristic. In the following we introduce three basic heuristics as well as derive combinations of those and vary the weightings between them.

## Basic Heuristics
The **Distance Heuristic** calculates for every number in the puzzle the shortest distance from the current to the final goal position. All distances are summed up and form the heuristic of the puzzle. This is a variant of the [Manhatten Distance](http://theory.stanford.edu/~amitp/GameProgramming/Heuristics.html#heuristics-for-grid-maps) with an extra calculation for movements which are exceeding the puzzle frame. Sample pseudo code of the Manhatten Distance with scale factor `D`:

```bash
function heuristic(node) =
    dx = abs(node.x - goal.x)
    dy = abs(node.y - goal.y)
    return D * (dx + dy)
```

A further improvement is to square each distance of a number to its destination before adding it to the sum of distances. We name this **Distance^2 Heuristic**. Thus short distances are valued better than longer ones which is logically correct, because a distance of `1` requires just one step to move the number to the desired position. But if another number has a high distance and there is a need of many further steps, this will possibly shift a lot of other numbers and destroy the whole puzzle - even if there are already many fields at the right position.

The **Pair Heuristic** initially calculates pairs of adjacent fields for each row and column of the sorted goal puzzle, e.g. for a `3x3` puzzle `(1,2), (2,3), ..., (1,4), (4,7)`. A puzzle of size `n` has `2n(n-1)` pairs. The heuristic of a random puzzle is the number of divergent pairs between the current and goal pairs. So the heuristic `h` of a puzzle is always `0 <= h <= 2n(n-1)`.

Finally, we introduce the **Combined Heuristic** which uses multiple basic heuristics and adds them depending on a given weighting, e.g. `1:1`, `1:2`, `3:1`. 

## Performance Tests
In order to establish a fair comparison between the heuristics, we don't compare the time the algorithm needed to solve a specific puzzle. Actually the tests were run on different systems (e.g. vServers with 2/7/10 vCPUs and 2/3/4 GB memory) which makes a big difference in the computation time. But we can **compare the number of closed states and the number of solution steps**. Those measurements don't depend on the used programming language, because Java is obviously not the best choice when it comes to performance tests. The closed list size shows, how many puzzle states have been already analyzed. So a low list size indicates a good performance of the algorithm and also a good prediction of the used heuristic - whereas the final number of calculated steps indicates the quality of the determined solution. 

Further statistics are based on the given implementation and make use of the class `PerformanceTest` located at `/test/PerformanceTest.java`

- plot performance of distance vs. pair vs. combined (with different weightings) heuristics

# Conclusion
- A* is successful at solving puzzles
- heuristic x delivers the fasted solution
- heuristic y delivers the best solution