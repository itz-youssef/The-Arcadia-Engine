# Arcadia Engine | Algorithms for an MMORPG Backend

A Cairo University CS321 team project exploring core algorithms behind game backend services. The repository implements data structures, optimization, graph navigation and scheduling as a C++ library with a student test runner.

## What it implements

- Player lookup through double hashing; ranked leaderboard via a skip list; auction records via a red-black tree.
- Inventory: partition loot, 0/1 knapsack and string-decoding counts using dynamic programming.
- World navigation: reachability, network-cost optimization and shortest-path aggregation.
- Server task scheduling using a greedy cooldown strategy.

## Source layout

- [`ArcadiaEngine.h`](ArcadiaEngine.h) — Public subsystem contracts.
- [`ArcadiaEngine.cpp`](ArcadiaEngine.cpp) — Integrated implementation.
- [`main_test_students.cpp`](main_test_students.cpp) — Tests for the four subsystems.
- [`Inventory_System.cpp`](Inventory_System.cpp) — Standalone inventory exercises.
- [`navigator.cpp`](navigator.cpp) — Graph algorithm examples.
- [`Red-Black-Tree.cpp`](Red-Black-Tree.cpp) — Standalone red-black tree implementation.

## Getting started

Compile the integrated library and student test runner:

```bash
g++ -std=c++17 ArcadiaEngine.cpp main_test_students.cpp -o arcadia_tests
./arcadia_tests
```

Keep standalone exercise files out of this build.

## Scope and limitations

An algorithmic library, not a shipped multiplayer game or network server. Test results depend on the implementation and supplied fixtures; no production scalability or latency measurements are claimed.

**Team:** Youssef Yasser Elsayed Hamed, Hesham Mohammed Koutp, SeifEldeen Hassan, AbdelRahman Mohammed and Jihad Shaban.
