# 竞赛编程模板库：中文学习指南

[首页](README.md) · [中文](README_CN.md) · [English](README_EN.md) · [Deutsch](README_DE.md) · [FAQ](FAQ.md)

这是一份六周学习路线：用 C++ 源码、注释和配套练习，从理解算法走到独立应用。40 个 C++ 源文件包括演示和不同实现。星级是本指南的学习建议，不是统计得到的考频；配套题号也不是通过记录。

## 快速开始

[并查集](01_graph_basic/dsu.cpp)：1 合并、2 查询。使用带 libstdc++ 的 GNU g++（源码包含 `bits/stdc++.h`）。

```sh
g++ -std=c++17 -O2 -Wall -Wextra -pedantic 01_graph_basic/dsu.cpp -o /tmp/cp-dsu
printf '3 4\n2 1 3\n1 1 2\n1 2 3\n2 1 3\n' | /tmp/cp-dsu
```

```text
N
Y
```

该输入已在 Linux / GNU g++ 14.2.0 通过，未提交在线评测。

## 先核对题目适配

| 文件 | 练习题 | 兼容性 |
|---|---|---|
| [DSU](01_graph_basic/dsu.cpp) | [P3367](https://www.luogu.com.cn/problem/P3367) | 合并与查询的输入输出匹配，例子在本地通过。 |
| [Dijkstra](01_graph_basic/dijkstra.cpp) | [P3371](https://www.luogu.com.cn/problem/P3371) | 非负权单源最短路；不可达分支的 `(1<<31)-1` 在常见 32 位 `int` 上存在有符号溢出，不能把它当作可移植模板直接提交。 |
| [KMP](02_string/kmp.cpp) | [P3375](https://www.luogu.com.cn/problem/P3375) | 当前只输出匹配位置；该题还要求最后一行输出模式串各前缀的最长真 border 长度。 |
| [Topo sort](05_graph_advanced/topo_sort.cpp) | [P4017](https://www.luogu.com.cn/problem/P4017) | 拓扑序只是基础；该题要求统计路径数。 |
| [Tarjan SCC](05_graph_advanced/tarjan.cpp) | [P3387](https://www.luogu.com.cn/problem/P3387) | SCC 标号只是基础；该题还要处理点权、缩点并作 DAG 路径 DP。 |
| [Tree DP](06_dynamic_programming/tree_dp.cpp) | [P1352](https://www.luogu.com.cn/problem/P1352) | 当前递推对应树上最大权独立集；P2015 的限边数树形背包不是同一题。 |

[0-1 BFS 文件](01_graph_basic/01BFS.cpp)的 P6175 注释不是同题：P6175 求无向图最小环，而文件演示 0/1 权最短路。[Trie 文件](02_string/trie.cpp)的当前入口运行内置例子。

## 许可证

采用 [MIT 许可证](LICENSE)：复制或分发时保留许可证要求的版权和许可声明。欢迎注明来源。

## 📂 完整目录结构

```
cp-templates/
├── 📁 01_graph_basic/              【Week 1: 图论基础】11 个模板
│   ├── dijkstra.cpp               ⭐⭐⭐⭐⭐ 单源最短路（堆优化）
│   ├── spfa.cpp                   ⭐⭐⭐⭐  负权图最短路
│   ├── bellman-ford.cpp           ⭐⭐⭐   负权/判负环
│   ├── floyd.cpp                  ⭐⭐⭐⭐  全对最短路
│   ├── johnson.cpp                ⭐⭐    混合最短路优化
│   ├── dsu.cpp                    ⭐⭐⭐⭐⭐ 并查集（路径压缩+按秩合并）
│   ├── kruskal.cpp                ⭐⭐⭐⭐  最小生成树
│   ├── Prim堆优化版.cpp           ⭐⭐⭐   最小生成树（稠密图）
│   ├── 01BFS.cpp                  ⭐⭐⭐   0-1 边权最短路
│   ├── 差分约束.cpp               ⭐⭐    不等式组求解
│
├── 📁 02_string/                   【Week 2: 字符串算法】8 个模板
│   ├── kmp.cpp                    ⭐⭐⭐⭐⭐ 单模式串匹配
│   ├── string_hash.cpp            ⭐⭐⭐⭐⭐ 字符串哈希（双哈希）
│   ├── 字符串哈希.cpp             ⭐⭐⭐⭐  哈希中文版
│   ├── trie.cpp                   ⭐⭐⭐⭐  字典树（详细注释）
│   ├── trie无详细注释版.cpp       ⭐⭐⭐⭐  字典树（精简版）
│   ├── ac_automaton.cpp           ⭐⭐⭐⭐  AC 自动机（详细）
│   ├── ac_automaton无详细注释版.cpp ⭐⭐⭐ AC 自动机（精简）
│   └── AC 自动机.cpp              ⭐⭐⭐⭐  多模式串匹配
│
├── 📁 03_data_structure/           【Week 3: 数据结构】6 个模板
│   ├── bit.cpp                    ⭐⭐⭐⭐⭐ 树状数组（单点/区间）
│   ├── segment_tree.cpp           ⭐⭐⭐⭐⭐ 线段树（懒标记）
│   ├── lca.cpp                    ⭐⭐⭐⭐  最近公共祖先（倍增）
│   ├── persistent_segtree.cpp     ⭐⭐⭐   可持久化线段树（主席树）
│   ├── heavy_light_decomposition.cpp ⭐⭐⭐ 树链剖分
│   └── binary_search_answer.cpp   ⭐⭐⭐⭐  二分答案
│
├── 📁 04_number_theory/            【Week 4: 数论】6 个模板
│   ├── fast_power.cpp             ⭐⭐⭐⭐⭐ 快速幂
│   ├── exgcd.cpp                  ⭐⭐⭐⭐  扩展欧几里得
│   ├── crt.cpp                    ⭐⭐⭐   中国剩余定理
│   ├── sieve_and_factorize.cpp    ⭐⭐⭐⭐  素数筛+因数分解
│   ├── lucas.cpp                  ⭐⭐⭐   Lucas 定理（组合数取模）
│   └── catalan.cpp                ⭐⭐    Catalan 数
│
├── 📁 05_graph_advanced/           【Week 5: 图论进阶】5 个模板
│   ├── topo_sort.cpp              ⭐⭐⭐⭐  拓扑排序
│   ├── tarjan.cpp                 ⭐⭐⭐⭐  强连通分量（SCC）
│   ├── bridge_and_cutpoint.cpp    ⭐⭐⭐   桥与割点
│   ├── dinic.cpp                  ⭐⭐⭐⭐  最大流（Dinic 算法）
│   └── mcmf.cpp                   ⭐⭐    最小费用最大流
│
├── 📁 06_dynamic_programming/      【Week 6: 动态规划】6 个模板
│   ├── bitmask_dp.cpp             ⭐⭐⭐⭐⭐ 状态压缩 DP
│   ├── tree_dp.cpp                ⭐⭐⭐⭐  树形 DP
│   ├── matrix_power_dp.cpp        ⭐⭐⭐   矩阵快速幂优化 DP
│   ├── cdq_divide_conquer.cpp     ⭐⭐    CDQ 分治
│   ├── convex_hull.cpp            ⭐⭐    凸包优化 DP
│
├── 📄 README.md                    主入口（中英导航）
├── 📄 README_CN.md                 中文完整学习指南（本文件）
├── 📄 README_EN.md                 English Guide
├── 📄 FAQ.md                       常见问题解答
├── 📄 LICENSE                      MIT 开源许可证
└── 📄 .gitignore                   Git 忽略配置

总计：40 个 C++ 源文件 | 6 个模块（含变体与演示）
```

### 学习优先级（非考频统计）
- ⭐⭐⭐⭐⭐ **必考**：几乎每场竞赛都会出现（Dijkstra, BIT, 快速幂等）
- ⭐⭐⭐⭐ **高频**：Div.2/蓝桥省赛必备（KMP, 线段树, Tarjan等）
- ⭐⭐⭐ **中频**：进阶题目常见（主席树, HLD, Lucas等）
- ⭐⭐ **低频**：特定场景使用（MCMF, Johnson等）

---

## 📚 每周学习内容详解

### 第 1 周：图论基础 (Week 1)
**文件夹**：`01_graph_basic/` | **11 个模板**

| 模板 | 文件 | 核心考点 | 竞赛频率 | 难度 |
|------|------|---------|---------|------|
| Dijkstra（堆优化） | `dijkstra.cpp` | 单源最短路 | ⭐⭐⭐⭐⭐ | ⭐⭐ |
| SPFA（队列） | `spfa.cpp` | 负权最短路 | ⭐⭐⭐⭐ | ⭐⭐ |
| Bellman-Ford | `bellman-ford.cpp` | 负环检测 | ⭐⭐⭐ | ⭐⭐ |
| Floyd | `floyd.cpp` | 全对最短路 | ⭐⭐⭐⭐ | ⭐⭐ |
| Johnson | `johnson.cpp` | 混合最短路 | ⭐⭐ | ⭐⭐⭐ |
| 并查集（DSU） | `dsu.cpp` | 连通性判断 | ⭐⭐⭐⭐⭐ | ⭐ |
| Kruskal | `kruskal.cpp` | 最小生成树 | ⭐⭐⭐⭐ | ⭐⭐ |
| Prim 堆优化 | `Prim堆优化版.cpp` | 稠密图 MST | ⭐⭐⭐ | ⭐⭐ |
| 01-BFS | `01BFS.cpp` | 0-1 边权 | ⭐⭐⭐ | ⭐⭐ |
| 差分约束 | `差分约束.cpp` | 不等式组 | ⭐⭐ | ⭐⭐⭐ |

**模板题推荐**：
- 洛谷 P3371（Dijkstra，留意上文的不可达分支）
- 洛谷 P3385（负环练习；需按题意补双向道路、测试组与输出格式）
- 洛谷 P3367（并查集）
- 洛谷 P3366（Kruskal/Prim）

---

### 第 2 周：字符串算法 (Week 2)
**文件夹**：`02_string/` | **8 个模板**

| 模板 | 文件 | 核心考点 | 竞赛频率 | 难度 |
|------|------|---------|---------|------|
| KMP | `kmp.cpp` | 单模式匹配 | ⭐⭐⭐⭐⭐ | ⭐⭐ |
| 字符串哈希 | `string_hash.cpp` | 快速比对 | ⭐⭐⭐⭐⭐ | ⭐⭐ |
| 字符串哈希（中文） | `字符串哈希.cpp` | 双哈希防碰撞 | ⭐⭐⭐⭐ | ⭐⭐ |
| Trie（详细版） | `trie.cpp` | 字典树 | ⭐⭐⭐⭐ | ⭐⭐ |
| Trie（精简版） | `trie无详细注释版.cpp` | 比赛用 | ⭐⭐⭐⭐ | ⭐⭐ |
| AC 自动机（详细） | `ac_automaton.cpp` | 多模式匹配 | ⭐⭐⭐⭐ | ⭐⭐⭐ |
| AC 自动机（精简） | `ac_automaton无详细注释版.cpp` | 比赛用 | ⭐⭐⭐ | ⭐⭐⭐ |
| AC 自动机（中文） | `AC 自动机.cpp` | Fail 树 | ⭐⭐⭐⭐ | ⭐⭐⭐ |

**模板题推荐**：
- 洛谷 P3375（KMP，需补最后一行 border 长度）
- 洛谷 P3370（字符串哈希）
- 洛谷 P2580（Trie 应用练习；当前文件的入口为内置演示）
- 洛谷 P3796（AC 自动机）

---

### 第 3 周：数据结构 (Week 3)
**文件夹**：`03_data_structure/` | **6 个模板**

| 模板 | 文件 | 核心考点 | 竞赛频率 | 难度 |
|------|------|---------|---------|------|
| 树状数组（BIT） | `bit.cpp` | 单点/区间修改 | ⭐⭐⭐⭐⭐ | ⭐⭐ |
| 线段树 | `segment_tree.cpp` | 懒标记 | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ |
| LCA 倍增 | `lca.cpp` | 树上查询 | ⭐⭐⭐⭐ | ⭐⭐⭐ |
| 主席树 | `persistent_segtree.cpp` | 可持久化 | ⭐⭐⭐ | ⭐⭐⭐⭐ |
| 树链剖分（HLD） | `heavy_light_decomposition.cpp` | 树上路径 | ⭐⭐⭐ | ⭐⭐⭐⭐ |
| 二分答案 | `binary_search_answer.cpp` | 最优化 | ⭐⭐⭐⭐ | ⭐⭐ |

**模板题推荐**：
- 洛谷 P3374（树状数组）
- 洛谷 P3372（线段树）
- 洛谷 P3379（LCA）
- 洛谷 P3834（主席树）

---

### 第 4 周：数论 (Week 4)
**文件夹**：`04_number_theory/` | **6 个模板**

| 模板 | 文件 | 核心考点 | 竞赛频率 | 难度 |
|------|------|---------|---------|------|
| 快速幂 | `fast_power.cpp` | 幂运算 | ⭐⭐⭐⭐⭐ | ⭐ |
| 扩展欧几里得 | `exgcd.cpp` | 线性同余 | ⭐⭐⭐⭐ | ⭐⭐ |
| 中国剩余定理 | `crt.cpp` | 同余方程组 | ⭐⭐⭐ | ⭐⭐ |
| 素数筛+分解 | `sieve_and_factorize.cpp` | 质因数 | ⭐⭐⭐⭐ | ⭐⭐ |
| Lucas 定理 | `lucas.cpp` | 组合数取模 | ⭐⭐⭐ | ⭐⭐⭐ |
| Catalan 数 | `catalan.cpp` | 组合计数 | ⭐⭐ | ⭐⭐ |

**模板题推荐**：
- 洛谷 P1226（快速幂）
- 洛谷 P1082（扩展欧几里得）
- 洛谷 P1495（CRT）
- 洛谷 P3807（Lucas）

---

### 第 5 周：图论进阶 (Week 5)
**文件夹**：`05_graph_advanced/` | **5 个模板**

| 模板 | 文件 | 核心考点 | 竞赛频率 | 难度 |
|------|------|---------|---------|------|
| 拓扑排序 | `topo_sort.cpp` | DAG 排序 | ⭐⭐⭐⭐ | ⭐⭐ |
| Tarjan（SCC） | `tarjan.cpp` | 强连通分量 | ⭐⭐⭐⭐ | ⭐⭐⭐ |
| 桥与割点 | `bridge_and_cutpoint.cpp` | 连通性 | ⭐⭐⭐ | ⭐⭐⭐ |
| Dinic | `dinic.cpp` | 最大流 | ⭐⭐⭐⭐ | ⭐⭐⭐ |
| MCMF | `mcmf.cpp` | 费用流 | ⭐⭐ | ⭐⭐⭐⭐ |

**模板题推荐**：
- 洛谷 P4017（进阶：拓扑序上的路径计数）
- 洛谷 P3387（进阶：SCC 缩点后的带权路径）
- 洛谷 P3388（割点）
- 洛谷 P3376（最大流）

---

### 第 6 周：动态规划 (Week 6)
**文件夹**：`06_dynamic_programming/` | **6 个模板**

| 模板 | 文件 | 核心考点 | 竞赛频率 | 难度 |
|------|------|---------|---------|------|
| 状压 DP | `bitmask_dp.cpp` | 集合状态 | ⭐⭐⭐⭐⭐ | ⭐⭐ |
| 树形 DP | `tree_dp.cpp` | 树上 DP | ⭐⭐⭐⭐ | ⭐⭐⭐ |
| 矩阵快速幂 DP | `matrix_power_dp.cpp` | 线性递推 | ⭐⭐⭐ | ⭐⭐⭐ |
| CDQ 分治 | `cdq_divide_conquer.cpp` | 三维偏序 | ⭐⭐ | ⭐⭐⭐⭐ |
| 凸包优化 DP | `convex_hull.cpp` | 斜率优化 | ⭐⭐ | ⭐⭐⭐⭐ |

**模板题推荐**：
- 洛谷 P1879（状压 DP 练习；当前文件是演示入口）
- 洛谷 P1352（当前树形 DP）；P2015 是限边数树形背包，需另写状态
- CF 题目（矩阵 DP）

---

## 📚 使用指南

###学习流程

1. **详细版学习**（Week 1-3）
   - 打开**详细注释版**代码（如 `trie.cpp`）
   - 逐行理解每个注释的含义
   - 尝试空屏复现（不看代码，自己写一遍）
   - 对比差异，理解易错点

2. **精简版实战**（Week 4-6）
   - 使用**精简版**代码（如 `trie无详细注释版.cpp`）
   - 在比赛中快速复制粘贴
   - 核对题目 I/O 与约束，用样例和边界测试验证，再按需提交

3. **延展应用**（每周末）
   - CF 1600-1900 分题练习
   - 识别题目使用哪个模板
   - 根据题目要求修改参数

---

## 🎯 推荐学习顺序

### Week 1: 图论基础（必考算法）
```
Day 1-2: dijkstra.cpp + dsu.cpp → 洛谷 P3371, P3367（P3371 见不可达分支说明）
Day 3: spfa.cpp / bellman-ford.cpp；P3385 需适配题目输入输出
Day 4: floyd.cpp；P1119 要按修复时间逐步开放中转点，需另写输入与查询处理
Day 5: kruskal.cpp → 洛谷 P3366
Day 6-7: CF 1600-1800 分图论题（最短路+MST综合）
```

### Week 2: 字符串（高频考点）
```
Day 1: kmp.cpp → 洛谷 P3375（补 border 输出）
Day 2: string_hash.cpp → 洛谷 P3370
Day 3: trie.cpp（内置演示）；P2580 要加入读入和查询状态
Day 4-5: ac_automaton.cpp → 洛谷 P3796
Day 6-7: CF 字符串专题
```

### Week 3: 数据结构（核心工具）
```
Day 1: bit.cpp → 洛谷 P3374
Day 2-3: segment_tree.cpp → 洛谷 P3372
Day 4: lca.cpp → 洛谷 P3379
Day 5: binary_search_answer.cpp → 综合题
Day 6-7: 树上问题综合练习
```

### Week 4: 数论（必备技巧）
```
Day 1: fast_power.cpp + exgcd.cpp → 洛谷 P1226, P1082
Day 2: crt.cpp → 洛谷 P1495
Day 3: sieve_and_factorize.cpp → 素数相关题
Day 4: lucas.cpp → 洛谷 P3807
Day 5-7: CF 数论专题
```

### Week 5: 图论进阶（提分关键）
```
Day 1: topo_sort.cpp；P4017 扩展为路径计数
Day 2-3: tarjan.cpp；P3387 扩展为带权缩点和 DAG DP
Day 4: bridge_and_cutpoint.cpp → 洛谷 P3388
Day 5: dinic.cpp → 洛谷 P3376（最大流）
Day 6-7: CF 图论综合题
```

### Week 6: DP（综合能力）
```
Day 1-2: bitmask_dp.cpp（当前入口是演示）；P1879 需独立实现读入与输出
Day 3: tree_dp.cpp → 洛谷 P1352；P2015 另练树形背包
Day 4: matrix_power_dp.cpp → CF DP题
Day 5-7: 完整模拟赛（蓝桥真题/CF Div.2）
```

---

## 💡 代码提交前检查清单

每次提交前，请检查：

- [ ] **数据类型**：int/long long 是否匹配题目范围？
- [ ] **数组大小**：是否开够（通常 n+7 或 2*n）？
- [ ] **初始化**：dist[] / vis[] / dp[] 是否正确初始化？
- [ ] **边界条件**：n=0, n=1 等特殊情况是否处理？
- [ ] **时间复杂度**：是否在题目限制内（通常 10^8 操作内）？
- [ ] **空间复杂度**：是否超出内存限制（通常 256MB）？
- [ ] **输入输出**：格式是否与题目完全一致？

---

## 📊 学习进度追踪

在学完每个模板后打 ✅：

**Week 1: 图论基础**
- [ ] Dijkstra（堆优化）
- [ ] SPFA / Bellman-Ford  
- [ ] Floyd
- [ ] 并查集（DSU）
- [ ] Kruskal / Prim
- [ ] 01-BFS / 差分约束（选学）

**Week 2: 字符串**
- [ ] KMP
- [ ] 字符串哈希
- [ ] Trie  
- [ ] AC 自动机

**Week 3: 数据结构**
- [ ] 树状数组（BIT）
- [ ] 线段树
- [ ] LCA（倍增）
- [ ] 主席树（选学）
- [ ] 树链剖分（选学）
- [ ] 二分答案

**Week 4: 数论**
- [ ] 快速幂
- [ ] 扩展欧几里得
- [ ] 中国剩余定理
- [ ] 素数筛+分解
- [ ] Lucas 定理
- [ ] Catalan 数（选学）

**Week 5: 图论进阶**
- [ ] 拓扑排序
- [ ] Tarjan（SCC）
- [ ] 桥与割点
- [ ] 最大流（Dinic）
- [ ] 费用流（选学）

**Week 6: 动态规划**
- [ ] 状压 DP
- [ ] 树形 DP
- [ ] 矩阵快速幂 DP
- [ ] CDQ 分治（选学）
- [ ] 凸包优化（选学）

---

## 🔗 推荐资源

### 在线评测平台
- **洛谷**：https://www.luogu.com.cn - 中文题库，模板题丰富
- **Codeforces**：https://codeforces.com - 国际竞赛，难度分级
- **蓝桥杯**：https://www.lanqiao.cn - 国内算法竞赛

### 学习资料
- **OI Wiki**：https://oi-wiki.org - 算法百科全书
- **CP-Algorithms**：https://cp-algorithms.com - 英文算法教程
- **算法竞赛进阶指南**（书籍）- 李煜东著

---

## 💭 设计理念："学习库" vs "实战库"

这个库源自我的个人"学习库"——包含各种尝试、冗长注释、大量示例的知识积累。

**后来我意识到**：学习库很"宽泛"，实战库需要"精准"。

因此创建了 **cp-templates**：
- ✅ **精选核心**：每个算法只保留最核心的1-2个实现  
- ✅ **注释详尽**：每一行都是亲自学习后理解才写入
- ✅ **实战导向**：从"理解"→"复现"→"应用"的完整路径
- ✅ **系统提升**：6周冲刺，有方向、有节奏

**核心理念**：
> 竞赛编程最终要回归"**实战**"。每个算法都要能在24小时内快速写出，在真实竞赛中快速识别和应用。这个库就是为了这个目标而生。

---

## 🙏 致谢

感谢 **GitHub Copilot** 在组织、文档化方面的支持，帮助我将散落的知识片段整理成系统学习方案。

感谢开源社区的贡献者，特别是洛谷、Codeforces 平台的出题者，提供了验证和实践的舞台。

最后，感谢你的关注。希望这个库能帮助你在竞赛编程之路上走得更远 💪

---

**祝你 6 周冲刺成功！🚀**
