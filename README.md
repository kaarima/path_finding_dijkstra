# path finding with dijkstra

a robot finds the shortest path on a grid with Dijkstra. written in object-oriented Java, for a school OOP project.
it takes the shortest route. i took the scenic one.

## what's in it

all in `src/path_finding/`:

- `Graph.java`: the grid (0 = free, 1 = obstacle)
- `Node.java`: one cell, with its cost and where it came from
- `Dijkstra.java`: the actual algorithm
- `PathfindingAlgorithm.java`: the parent class, so you could plug in another algorithm
- `Robot.java`: the robot that follows the path
- `Renderable.java`, `Moveble.java`: interfaces (yes, "Moveble". it stays)
- `PathfindingException.java`: for when there's no way through
- `Main.java`: run this

the report (in french) is `rapport poo.pdf`.

## run

open it in Eclipse or IntelliJ and run `Main.java`. or:

```bash
javac -d bin src/module-info.java src/path_finding/*.java
java -p bin -m path_finding/path_finding.Main
```

it asks you where to go (x and y, between 0 and 4), then finds the way. in french, because that is how it was handed in.
