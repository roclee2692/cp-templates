# CP Templates · 竞赛编程模板库

[中文](README_CN.md) · [English](README_EN.md) · [Deutsch](README_DE.md) · [FAQ（中文）](FAQ.md)

按六周组织的 C++ 竞赛编程学习库。当前有 **40 个 C++ 源文件**，分为 **6 个模块**；不同实现和演示文件也计入，不等于 40 种算法或 40 道已通过的题。

A six-week C++ practice library for competitive programming: **40 source files across six modules**, including variants and demos. Problem IDs are practice references, not accepted-submission records.

## 模块 / Modules

| 模块 | 文件数 | 例子 |
|---|---:|---|
| [基础图论](01_graph_basic/) | 10 | Dijkstra, DSU, Kruskal |
| [字符串](02_string/) | 8 | KMP, Trie, Aho–Corasick |
| [数据结构](03_data_structure/) | 6 | Fenwick tree, segment tree, LCA |
| [数论](04_number_theory/) | 6 | CRT, extended Euclid, sieve |
| [进阶图论](05_graph_advanced/) | 5 | SCC, topological sort, flow |
| [动态规划](06_dynamic_programming/) | 5 | Tree DP, bitmask DP, matrix powers |

## 快速开始 / Quick start

用 GNU g++ 编译 [并查集示例](01_graph_basic/dsu.cpp)。它使用 libstdc++ 的 `bits/stdc++.h`；其他标准库不一定提供。操作 1 合并集合，操作 2 查询两个元素是否同组。

```sh
g++ -std=c++17 -O2 -Wall -Wextra -pedantic 01_graph_basic/dsu.cpp -o /tmp/cp-dsu
printf '3 4\n2 1 3\n1 1 2\n1 2 3\n2 1 3\n' | /tmp/cp-dsu
```

```text
N
Y
```

已用 Linux GNU g++ 14.2.0 跑通上述输入，未提交在线评测。开始练习可用 [洛谷 P3367](https://www.luogu.com.cn/problem/P3367)。其他文件可能是演示，或只包含解题核心，提交前先核对输入、输出和约束。

## 练习题与实现 / Practice and implementation

| 文件 | 练习题 | 兼容性 |
|---|---|---|
| [DSU](01_graph_basic/dsu.cpp) | [P3367](https://www.luogu.com.cn/problem/P3367) | 合并与查询的输入输出匹配，例子在本地通过。 |
| [Dijkstra](01_graph_basic/dijkstra.cpp) | [P3371](https://www.luogu.com.cn/problem/P3371) | 非负权单源最短路；不可达分支的 `(1<<31)-1` 在常见 32 位 `int` 上存在有符号溢出，不能把它当作可移植模板直接提交。 |
| [KMP](02_string/kmp.cpp) | [P3375](https://www.luogu.com.cn/problem/P3375) | 当前只输出匹配位置；该题还要求最后一行输出模式串各前缀的最长真 border 长度。 |
| [Topo sort](05_graph_advanced/topo_sort.cpp) | [P4017](https://www.luogu.com.cn/problem/P4017) | 拓扑序只是基础；该题要求统计路径数。 |
| [Tarjan SCC](05_graph_advanced/tarjan.cpp) | [P3387](https://www.luogu.com.cn/problem/P3387) | SCC 标号只是基础；该题还要处理点权、缩点并作 DAG 路径 DP。 |
| [Tree DP](06_dynamic_programming/tree_dp.cpp) | [P1352](https://www.luogu.com.cn/problem/P1352) | 当前递推对应树上最大权独立集；P2015 的限边数树形背包不是同一题。 |

[0-1 BFS 文件](01_graph_basic/01BFS.cpp)的 P6175 注释不是同题：P6175 求无向图最小环，而文件演示 0/1 权最短路。[Trie 文件](02_string/trie.cpp)的当前入口运行内置例子。

中文和英文长指南保留六周学习路径、变体和提交前检查。源代码注释以中文为主。

## 许可证 / License

[MIT](LICENSE)。原项目与社区致谢见[中文长指南](README_CN.md)和[英文长指南](README_EN.md)。
