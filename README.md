# Seven algorithms in C++17

Radix sort, union-find, topological sort, minimum spanning trees, a maze generator, Huffman codes and optimal binary
search trees. Seven small programs, one file each. Each solves a built-in example and prints the result.

This is coursework: CE 224, Advanced Algorithms and Data Structures, Fort Lewis College, spring 2025. I published it in
April 2026. The programs are exercises, not a library.

## Build and run

Needs a C++17 compiler and CMake 3.20 or newer.

```bash
git clone https://github.com/Janga786/cpp-algorithms-portfolio.git
cd cpp-algorithms-portfolio
cmake -S . -B build
cmake --build build
ctest --test-dir build    # runs every program and checks what it prints
./build/kruskal_mst
```

One file is enough too:

```bash
g++ -std=c++17 -O2 kruskal-mst/kruskal_mst.cpp -o kruskal_mst
```

CTest compares the output of six programs with the known answer. The Huffman table comes out differently with another
standard library, so there it only checks that the program ends normally. These checks cover the built-in examples and
nothing else. CI does the same with g++ and clang++, and once more with the address and undefined-behavior sanitizers.

## The programs

Start with `kruskal_mst.cpp`: two algorithms that work differently and must agree.

- [`kruskal_mst`](kruskal-mst/kruskal_mst.cpp): the cheapest set of edges that connects every node of a graph (a minimum
  spanning tree), found twice. Kruskal sorts the edges and uses union-find, O(E log E). Prim grows one tree with a heap,
  O(E log V). Both get weight 40 on the same ten-node graph.
- [`disjoint_sets`](radix-sort-and-disjoint-sets/disjoint_sets.cpp): keeps track of which items are in the same group.
  It merges two groups, and it answers whether two items share one. This is union-find with path compression and union
  by rank, in one array: a negative entry is a root and holds its rank, any other entry is the index of the parent.
- [`radix_sort`](radix-sort-and-disjoint-sets/radix_sort.cpp): sorts integers digit by digit, lowest digit first, with
  a stable counting sort. O(d(n + 10)) for d digits.
- [`topological_sort`](topological-sort/topological_sort.cpp): puts 28 courses in an order that respects their
  prerequisites (Kahn's algorithm). O((V + E) log V), because the graph is a `std::map` with text keys.
- [`maze`](maze-generator-union-find/maze.cpp): a 5 by 5 maze with exactly one path between any two cells. It shuffles
  the walls and removes each one that joins two separate regions. The maze is different on every run.
- [`huffman`](huffman-coding/huffman.cpp): gives frequent characters short codes and rare ones longer codes, so a text
  needs fewer bits. Builds the code with a heap. Prints the code table and the encoded text as the characters 0 and 1.
- [`optimal_bst`](optimal-bst/optimal_bst.cpp): how cheap an average lookup in a binary search tree can get, when it is
  known how often each of the ten keys is looked up. Dynamic programming, O(N³). Prints the cost, 2.7, not the tree.

## Known issues

The built-in examples do not run into the wrong answers below.

- `radix_sort` can lose values when the largest one is 1,000,000,000 or more, because the digit divisor is an `int` and
  the last `place *= 10` (line 51) overflows it.
- `radix_sort` does not take negative numbers: `{5, 3, -1}` gives `3, 5, 0`. Its own check only asks whether the result
  is in order, so it would not notice lost values.
- `topological_sort` does not report a cycle. It returns a list with courses missing.
- `kruskal` and `prim` do not report a graph in two pieces. They return part of a tree, and not the same part. `prim`
  with no nodes crashes.
- `optimal_bst` uses 1,000,000 as infinity, so larger weights give a wrong cost.
- `huffman` gives an empty code for a text with only one kind of character, and an empty text is undefined behavior. It
  never frees its tree.
- `-Wall -Wextra` gives seven warnings, all about comparing signed and unsigned numbers.

## License

[MIT](LICENSE)
