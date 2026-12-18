# CP Templates · C++ für Programmierwettbewerbe

[Start](README.md) · [中文](README_CN.md) · [English](README_EN.md) · [Deutsch](README_DE.md) · [FAQ auf Chinesisch](FAQ.md)

Eine in sechs Lernwochen gegliederte Sammlung für Competitive Programming. Sie enthält **40 C++-Quelldateien in sechs Modulen**, darunter Varianten und Demos. Die Zahl bezeichnet Dateien, nicht unabhängige Algorithmen oder vom Online-Judge akzeptierte Lösungen. Die Kommentare im Quellcode sind überwiegend auf Chinesisch.

## Module

| Modul | Dateien | Beispiele |
|---|---:|---|
| [Grundlagen der Graphentheorie](01_graph_basic/) | 10 | Dijkstra, DSU, Kruskal |
| [Zeichenketten](02_string/) | 8 | KMP, Trie, Aho–Corasick |
| [Datenstrukturen](03_data_structure/) | 6 | Fenwick tree, segment tree, LCA |
| [Zahlentheorie](04_number_theory/) | 6 | CRT, extended Euclid, sieve |
| [Fortgeschrittene Graphalgorithmen](05_graph_advanced/) | 5 | SCC, topological sort, flow |
| [Dynamische Programmierung](06_dynamic_programming/) | 5 | Tree DP, bitmask DP, matrix powers |

## Schnellstart: Disjoint-Set Union

[Dieses Beispiel](01_graph_basic/dsu.cpp) verwendet GNU g++ und den libstdc++-Header `bits/stdc++.h`. Operation 1 vereinigt zwei Mengen; Operation 2 prüft, ob zwei Elemente derselben Menge angehören.

```sh
g++ -std=c++17 -O2 -Wall -Wextra -pedantic 01_graph_basic/dsu.cpp -o /tmp/cp-dsu
printf '3 4\n2 1 3\n1 1 2\n1 2 3\n2 1 3\n' | /tmp/cp-dsu
```

```text
N
Y
```

Der obige Test lief unter Linux mit GNU g++ 14.2.0. Es wurde nichts beim Online-Judge eingereicht.

## Übungsaufgaben und Grenzen

| Datei | Aufgabe | Was ist zu beachten? |
|---|---|---|
| [DSU](01_graph_basic/dsu.cpp) | [P3367](https://www.luogu.com.cn/problem/P3367) | Ein- und Ausgabe für Vereinigung und Abfrage passen; das Beispiel lief lokal. |
| [Dijkstra](01_graph_basic/dijkstra.cpp) | [P3371](https://www.luogu.com.cn/problem/P3371) | Kürzeste Wege ab einem Startknoten bei nichtnegativen Gewichten. Für unerreichbare Knoten kann `(1<<31)-1` bei üblichem 32-Bit-`int` überlaufen; die Datei ist keine portable Einreichung ohne Anpassung. |
| [KMP](02_string/kmp.cpp) | [P3375](https://www.luogu.com.cn/problem/P3375) | Die Datei gibt nur Trefferpositionen aus. Die Aufgabe verlangt zusätzlich eine letzte Zeile mit den Längen der längsten echten Ränder aller Musterpräfixe. |
| [Topo sort](05_graph_advanced/topo_sort.cpp) | [P4017](https://www.luogu.com.cn/problem/P4017) | Eine Erweiterung: Die Datei gibt eine topologische Reihenfolge aus; die Aufgabe verlangt die Anzahl der Pfade. |
| [Tarjan SCC](05_graph_advanced/tarjan.cpp) | [P3387](https://www.luogu.com.cn/problem/P3387) | Eine Erweiterung: Nach der SCC-Zuordnung folgen Knotengewichte, der Kondensationsgraph und Pfad-DP. |
| [Tree DP](06_dynamic_programming/tree_dp.cpp) | [P1352](https://www.luogu.com.cn/problem/P1352) | Die Rekurrenz löst die maximale gewichtete unabhängige Menge im Baum; P2015 ist dagegen ein Baum-Knapsack mit vorgegebener Kantenzahl. |

[Die Datei zu 0-1 BFS](01_graph_basic/01BFS.cpp) verweist auf P6175. Dort wird jedoch ein kürzester Zyklus gesucht, nicht ein kürzester Weg bei 0/1-Kantengewichten. [Die Trie-Datei](02_string/trie.cpp) startet ein eingebautes Beispiel.

Erst den Algorithmus verstehen, dann eine kleine Eingabe ausführen. Vor der Abgabe Ein- und Ausgabe, Randfälle und Größenlimits der Aufgabenstellung prüfen. Den vollständigen Wochenplan und die Checklisten gibt es auf [Chinesisch](README_CN.md) und [Englisch](README_EN.md).

## Lizenz

[MIT-Lizenz](LICENSE). Die Danksagungen stehen in den beiden ausführlichen Fassungen.
