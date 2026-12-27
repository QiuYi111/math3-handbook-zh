---
title: 差分约束
---

任务计划规定了诸如“任务 2 最多在任务 1 开始后 3 小时开始”和“任务 4 至少在任务 2 开始前 3 小时开始”的规则。用$x_i$表示任务$i$的开始时间，这些规则写成$x_2 - x_1 \le 3$和$x_4 - x_2 \le -3$。**差分约束系统**是未知数$x_1, \dots, x_n$的有限个不等式$x_j - x_i \le b$，其中 b 是实数$b$。若$x$是一个解，则对任意常数$c$，$x + c$也是解，因为差值不变。

约束图中，每个未知数对应一个顶点$v_i$，每个约束$x_j - x_i \le b$对应一条权值为$b$的弧$(v_i, v_j)$，另外增加一个顶点$v_0$，从该顶点到每个$v_i$都有一条权值为0的弧$(v_0, v_i)$。不等式$x_j \le x_i + b$就是三角不等式$\delta(v_0, v_j) \le \delta(v_0, v_i) + w(v_i, v_j)$的形式，这就是全部思路。

::: proposition prop:gra-difference-constraints (差分约束与负环) {lean="none: this library has only one direction, that a solution rules out a negative cycle, not the converse"}
差分约束有解，当且仅当它的约束图中没有负环。此时$x_i = \delta(v_0, v_i)$就是一个解，来自$v_0$的贝尔曼-福特算法可以找到它，或者报告不存在解，处理$m$个约束需要$O(n(n + m))$步。
:::

::: proof
设图中没有负环。顶点$v_0$能到达所有顶点，因此每个$\delta(v_0, v_i)$都是有限的。对每个约束$x_j - x_i \le b$，到$v_i$的一条最短路再加上弧$(v_i, v_j)$，就构成一条到$v_j$的路径，所以$\delta(v_0, v_j) \le \delta(v_0, v_i) + b$。于是$x_i = \delta(v_0, v_i)$满足所有约束。

设$C = (v_{i_0}, v_{i_1}, \dots, v_{i_k} = v_{i_0})$是一个负环。它不经过$v_0$，因为没有弧进入$v_0$。它的每条弧都是约束$x_{i_t} - x_{i_{t-1}} \le b_t$。对任意$x$，把这$k$个不等式相加。左边之和为0，右边之和为$w(C) < 0$。所以没有$x$能同时满足它们。约束图有$n + 1$个顶点、$m + n$条弧，所以由@thm:gra-bellman-ford即可得到这个界。
:::

@fig:gra-difference-constraints展示了四个未知数上的五个约束。贝尔曼-福特算法得到$x = (-3, 0, -2, -3)$，每个约束都成立，其中四个取等号。如果把最后一个上界$-3$降到$-4$，环$v_1, v_2, v_4, v_1$的权重就是$3 - 4 + 0 = -1$。事实上，把$x_2 - x_1 \le 3$、$x_4 - x_2 \le -4$和$x_1 - x_4 \le 0$相加得到$0 \le -1$，所以这个系统无解。Go 包中的函数`SolveDifference`构建图并运行`BellmanFord`。它的测试检查解的每个约束，并在随机系统上把结果与 Floyd-Warshall 算法的结果比较。

::: figure fig:gra-difference-constraints {fig=d12-gra-difference-constraints width=0.9}
左：约束$x_2 - x_1 \le 3$、$x_3 - x_2 \le -2$、$x_4 - x_3 \le 1$、$x_1 - x_4 \le 0$和$x_4 - x_2 \le -3$。右：约束图，额外的顶点$v_0$及其权值为0的弧用虚线表示。每个顶点$v_i$上标着$\delta(v_0, v_i)$，即解$x = (-3, 0, -2, -3)$。
:::

形式为$x_i \le b$或$x_i \ge b$的约束也适用：它们写成$x_i - x_0 \le b$和$x_0 - x_i \le -b$，并多一个未知数$x_0$，再把解平移，使$x_0 = 0$。线性规划允许一般的线性不等式。差分系统是最短路能解决的特殊情形，而 C7 讨论一般情形。

::: check chk:gra-difference-constraints
1. 写出$x_2 - x_1 \le 1$、$x_3 - x_2 \le 1$、$x_1 - x_3 \le -3$的约束图。该系统有解吗？
2. 哪个@fig:gra-difference-constraints的解满足$x_2 = 10$？
:::
