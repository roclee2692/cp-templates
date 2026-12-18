# Competitive Programming Templates: English Study Guide

[Home](README.md) · [中文](README_CN.md) · [English](README_EN.md) · [Deutsch](README_DE.md) · [FAQ in Chinese](FAQ.md)

This six-week guide pairs C++ source, comments, and exercises to help you understand and adapt algorithms. The 40 C++ files include variants and demos. Stars indicate this guide's suggested study priorities, not measured contest frequency. Problem IDs are not accepted-submission records.

## Quick start

[Disjoint-set union](01_graph_basic/dsu.cpp): operation 1 unites sets; operation 2 queries membership. Use GNU g++ with libstdc++ because the file includes `bits/stdc++.h`.

```sh
g++ -std=c++17 -O2 -Wall -Wextra -pedantic 01_graph_basic/dsu.cpp -o /tmp/cp-dsu
printf '3 4\n2 1 3\n1 1 2\n1 2 3\n2 1 3\n' | /tmp/cp-dsu
```

```text
N
Y
```

This input passed on Linux with GNU g++ 14.2.0. Nothing was submitted to an online judge.

## Check the exercise interface first

| File | Exercise | Compatibility |
|---|---|---|
| [DSU](01_graph_basic/dsu.cpp) | [P3367](https://www.luogu.com.cn/problem/P3367) | The union/query interface matches; the sample passed locally. |
| [Dijkstra](01_graph_basic/dijkstra.cpp) | [P3371](https://www.luogu.com.cn/problem/P3371) | Nonnegative single-source shortest paths. The unreachable branch uses `(1<<31)-1`, which can overflow a signed `int` on ordinary 32-bit-int targets; do not treat the file as a portable drop-in submission. |
| [KMP](02_string/kmp.cpp) | [P3375](https://www.luogu.com.cn/problem/P3375) | The current entry point prints match positions only. The judge also requires a final line with the longest proper border of each pattern prefix. |
| [Topo sort](05_graph_advanced/topo_sort.cpp) | [P4017](https://www.luogu.com.cn/problem/P4017) | An extension: the file prints a topological order; the problem asks for path counts. |
| [Tarjan SCC](05_graph_advanced/tarjan.cpp) | [P3387](https://www.luogu.com.cn/problem/P3387) | An extension: SCC labels are a starting point; add vertex weights, condensation, and DAG path DP. |
| [Tree DP](06_dynamic_programming/tree_dp.cpp) | [P1352](https://www.luogu.com.cn/problem/P1352) | The recurrence is maximum-weight independent set on a tree; P2015 instead requires a rooted tree knapsack with an exact edge budget. |

[The 0-1 BFS file](01_graph_basic/01BFS.cpp) points to P6175 in its header, but that problem asks for a minimum cycle, not 0/1-weight shortest paths. [The Trie file](02_string/trie.cpp) currently runs a built-in demo.

## License

[MIT](LICENSE): retain the copyright and permission notices as required by the license. Attribution to the repository is appreciated.

## 📂 Complete Directory Structure

```
cp-templates/
├── 📁 01_graph_basic/              [Week 1: Graph Basics] 11 templates
│   ├── dijkstra.cpp               ⭐⭐⭐⭐⭐ Single-source shortest path (heap)
│   ├── spfa.cpp                   ⭐⭐⭐⭐  Negative weight shortest path
│   ├── bellman-ford.cpp           ⭐⭐⭐   Negative weight/cycle detection
│   ├── floyd.cpp                  ⭐⭐⭐⭐  All-pairs shortest path
│   ├── johnson.cpp                ⭐⭐    Mixed shortest path optimization
│   ├── dsu.cpp                    ⭐⭐⭐⭐⭐ Union-Find (path compression + rank)
│   ├── kruskal.cpp                ⭐⭐⭐⭐  Minimum Spanning Tree
│   ├── Prim堆优化版.cpp           ⭐⭐⭐   MST (dense graph)
│   ├── 01BFS.cpp                  ⭐⭐⭐   0-1 BFS
│   ├── 差分约束.cpp               ⭐⭐    Difference constraints
│
├── 📁 02_string/                   [Week 2: String Algorithms] 8 templates
│   ├── kmp.cpp                    ⭐⭐⭐⭐⭐ Single pattern matching
│   ├── string_hash.cpp            ⭐⭐⭐⭐⭐ String hashing (double hash)
│   ├── 字符串哈希.cpp             ⭐⭐⭐⭐  Hash (Chinese version)
│   ├── trie.cpp                   ⭐⭐⭐⭐  Trie (detailed comments)
│   ├── trie无详细注释版.cpp       ⭐⭐⭐⭐  Trie (streamlined)
│   ├── ac_automaton.cpp           ⭐⭐⭐⭐  AC Automaton (detailed)
│   ├── ac_automaton无详细注释版.cpp ⭐⭐⭐ AC Automaton (streamlined)
│   └── AC 自动机.cpp              ⭐⭐⭐⭐  Multi-pattern matching
│
├── 📁 03_data_structure/           [Week 3: Data Structures] 6 templates
│   ├── bit.cpp                    ⭐⭐⭐⭐⭐ Fenwick Tree (BIT)
│   ├── segment_tree.cpp           ⭐⭐⭐⭐⭐ Segment Tree (lazy propagation)
│   ├── lca.cpp                    ⭐⭐⭐⭐  LCA (binary lifting)
│   ├── persistent_segtree.cpp     ⭐⭐⭐   Persistent Segment Tree
│   ├── heavy_light_decomposition.cpp ⭐⭐⭐ Heavy-Light Decomposition
│   └── binary_search_answer.cpp   ⭐⭐⭐⭐  Binary search on answer
│
├── 📁 04_number_theory/            [Week 4: Number Theory] 6 templates
│   ├── fast_power.cpp             ⭐⭐⭐⭐⭐ Fast exponentiation
│   ├── exgcd.cpp                  ⭐⭐⭐⭐  Extended Euclidean
│   ├── crt.cpp                    ⭐⭐⭐   Chinese Remainder Theorem
│   ├── sieve_and_factorize.cpp    ⭐⭐⭐⭐  Prime sieve + factorization
│   ├── lucas.cpp                  ⭐⭐⭐   Lucas Theorem (combinatorics mod)
│   └── catalan.cpp                ⭐⭐    Catalan numbers
│
├── 📁 05_graph_advanced/           [Week 5: Advanced Graph] 5 templates
│   ├── topo_sort.cpp              ⭐⭐⭐⭐  Topological sort
│   ├── tarjan.cpp                 ⭐⭐⭐⭐  Strongly Connected Components
│   ├── bridge_and_cutpoint.cpp    ⭐⭐⭐   Bridges & Cut vertices
│   ├── dinic.cpp                  ⭐⭐⭐⭐  Maximum flow (Dinic)
│   └── mcmf.cpp                   ⭐⭐    Min-cost max-flow
│
├── 📁 06_dynamic_programming/      [Week 6: Dynamic Programming] 6 templates
│   ├── bitmask_dp.cpp             ⭐⭐⭐⭐⭐ Bitmask DP
│   ├── tree_dp.cpp                ⭐⭐⭐⭐  Tree DP
│   ├── matrix_power_dp.cpp        ⭐⭐⭐   Matrix exponentiation DP
│   ├── cdq_divide_conquer.cpp     ⭐⭐    CDQ divide & conquer
│   ├── convex_hull.cpp            ⭐⭐    Convex hull optimization
│
├── 📄 README.md                    Main entrance (bilingual navigation)
├── 📄 README_CN.md                 Complete Chinese guide
├── 📄 README_EN.md                 Complete English guide (this file)
├── 📄 FAQ.md                       Frequently Asked Questions
├── 📄 LICENSE                      MIT Open source license
└── 📄 .gitignore                   Git ignore config

Total: 40 C++ source files | 6 modules, including variants and demos
```

### Suggested study priorities (not measured contest frequency)
- ⭐⭐⭐⭐⭐ **Must-know**: Appears in almost every contest (Dijkstra, BIT, Fast Power, etc.)
- ⭐⭐⭐⭐ **High-frequency**: Essential for Div.2/Provincial (KMP, Segment Tree, Tarjan, etc.)
- ⭐⭐⭐ **Mid-frequency**: Common in advanced problems (Persistent Segtree, HLD, Lucas, etc.)
- ⭐⭐ **Low-frequency**: Specific scenarios (MCMF, Johnson, etc.)

---

## 📚 Learning Guide

### Study Process

1. **Detailed Version Study** (Week 1-3)
   - Open **detailed commented version** (e.g., `trie.cpp`)
   - Understand每line comment
   - Try blank-screen reproduction (write without looking)
   - Compare differences, understand common mistakes

2. **Streamlined Version Practice** (Week 4-6)
   - Use **streamlined version** (e.g., `trie无详细注释版.cpp`)
   - Quick copy-paste in contests
   - Check judge I/O and limits, run small and edge-case tests, then submit if appropriate

3. **Extended Application** (Every weekend)
   - Practice CF 1600-1900 difficulty problems
   - Identify which template to use
   - Modify parameters based on problem requirements

---

## 🎯 Recommended Learning Schedule

### Week 1: Graph Basics (Must-know Algorithms)
```
Day 1-2: dijkstra.cpp + dsu.cpp → Luogu P3371, P3367 (see P3371 unreachable sentinel caveat)
Day 3: spfa.cpp / bellman-ford.cpp; adapt road directions, test cases, and output for P3385
Day 4: floyd.cpp; P1119 requires time-dependent intermediate vertices and its own query wrapper
Day 5: kruskal.cpp → Luogu P3366
Day 6-7: CF 1600-1800 graph problems (shortest path + MST)
```

### Week 2: Strings (High-frequency Topics)
```
Day 1: kmp.cpp → Luogu P3375 (add the final border-length line)
Day 2: string_hash.cpp → Luogu P3370
Day 3: trie.cpp (built-in demo); P2580 needs judge I/O and query state
Day 4-5: ac_automaton.cpp → Luogu P3796
Day 6-7: CF string problems
```

### Week 3: Data Structures (Core Tools)
```
Day 1: bit.cpp → Luogu P3374
Day 2-3: segment_tree.cpp → Luogu P3372
Day 4: lca.cpp → Luogu P3379
Day 5: binary_search_answer.cpp → Mixed problems
Day 6-7: Tree problems practice
```

### Week 4: Number Theory (Essential Techniques)
```
Day 1: fast_power.cpp + exgcd.cpp → Luogu P1226, P1082
Day 2: crt.cpp → Luogu P1495
Day 3: sieve_and_factorize.cpp → Prime-related problems
Day 4: lucas.cpp → Luogu P3807
Day 5-7: CF number theory problems
```

### Week 5: Advanced Graph (Score Booster)
```
Day 1: topo_sort.cpp; extend it to count paths for P4017
Day 2-3: tarjan.cpp; add vertex weights, SCC condensation and DAG DP for P3387
Day 4: bridge_and_cutpoint.cpp → Luogu P3388
Day 5: dinic.cpp → Luogu P3376 (max flow)
Day 6-7: CF advanced graph problems
```

### Week 6: DP (Comprehensive Skills)
```
Day 1-2: bitmask_dp.cpp (demo entry point); P1879 needs its own judge I/O
Day 3: tree_dp.cpp → Luogu P1352; P2015 instead practices tree knapsack
Day 4: matrix_power_dp.cpp → CF DP problems
Day 5-7: Full mock contest (Lanqiao/CF Div.2)
```

---

## 💡 Pre-submission Checklist

Before every submission:

- [ ] **Data types**: int/long long match problem range?
- [ ] **Array size**: Allocated enough (usually n+7 or 2*n)?
- [ ] **Initialization**: dist[] / vis[] / dp[] correctly initialized?
- [ ] **Edge cases**: Handled n=0, n=1, etc.?
- [ ] **Time complexity**: Within limit (usually 10^8 operations)?
- [ ] **Space complexity**: Within memory limit (usually 256MB)?
- [ ] **Input/Output**: Format exactly matches problem?

---

## 🔗 Recommended Resources

### Online Judges
- **Luogu**: https://www.luogu.com.cn - Chinese problem set, rich templates
- **Codeforces**: https://codeforces.com - International contests, rated difficulty
- **Lanqiao**: https://www.lanqiao.cn - Chinese algorithm contests

### Learning Materials
- **OI Wiki**: https://oi-wiki.org - Algorithm encyclopedia
- **CP-Algorithms**: https://cp-algorithms.com - English algorithm tutorials
- **Competitive Programming** (book) - By Steven & Felix Halim

---

## 💭 Design Philosophy: "Learning Repository" vs "Practical Repository"

This library originated from my personal "learning repository" - containing various attempts, lengthy comments, numerous examples.

**I realized**: Learning repos are "broad", practical repos need to be "precise".

Thus created **cp-templates**:
- ✅ **Curated core**: Each algorithm keeps only 1-2 core implementations  
- ✅ **Detailed comments**: Every line written only after personal understanding
- ✅ **Practice-oriented**: Complete path from "understand" → "reproduce" → "apply"
- ✅ **Systematic improvement**: 6-week sprint with direction and rhythm

**Core Philosophy**:
> Competitive programming ultimately returns to "**practice**". Every algorithm must be writable within 24 hours, quickly identifiable and applicable in real contests. This library was created for this exact goal.

---

## 🙏 Acknowledgments

Thanks to **GitHub Copilot** for support in organization and documentation, helping refine scattered knowledge into a systematic learning plan.

Thanks to open source contributors, especially problem setters on Luogu and Codeforces, providing platforms for verification and practice.

Finally, thanks for your attention. Hope this library helps you go further in competitive programming 💪

---

**Good luck on your 6-week sprint! 🚀**
