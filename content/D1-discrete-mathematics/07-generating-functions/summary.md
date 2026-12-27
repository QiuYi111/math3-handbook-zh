---
title: 本章小结
---

- 形式幂级数$A(x) = \sum a_n x^n$是具有多项式运算规则的序列（@def:formal-power-series）。乘积是卷积$c_n = \sum_k a_k b_{n-k}$（@prop:convolution-product）。一个序列的普通生成函数是其对应的级数（@def:ordinary-generating-function），而$[x^n] A(x)$是其$x^n$的系数。
- 一个级数存在逆元当且仅当它的常数项不为 0（@prop:gf-inverse）。几何级数给出 $\frac{1}{1 - x} = \sum x^n$（@thm:geometric-series-formal），而 $\frac{1}{(1 - cx)^k}$的系数是 $\binom{n + k - 1}{k - 1} c^n$（@prop:gf-negative-powers）。仅代入常数项为 0 的级数（@pit:gf-substitute）。
- 一个数列满足常系数线性递推，当且仅当它的级数是$P(x)/Q(x)$，其中$Q(x) = 1 - c_1 x - \dots - c_k x^k$（@thm:gf-rational）。部分分式分解得到$a_n$（@rem:gf-partial-fractions）。用面值为$d_1, \dots, d_m$的硬币付款的方法数的级数是$\prod_i \frac{1}{1 - x^{d_i}}$（@prop:gf-change）。
- 卡塔兰数满足$C_{n+1} = \sum_k C_k C_{n-k}$（@def:catalan-number）。它们的级数满足$C(x) = 1 + x C(x)^2$（@prop:gf-catalan-equation），由此得到$C_n = \frac{1}{n + 1} \binom{2n}{n}$（@thm:catalan-formula）。卡塔兰数计数二叉树、Dyck 路径（@prop:gf-dyck-count）、括号化以及凸多边形的三角剖分（@prop:gf-triangulations）。
- $n$的整数分拆是若干正整数组成的非递增列表，其和为$n$（@def:integer-partition），$p(n)$是这类分拆的个数。欧拉乘积给出$\sum p(n) x^n = \prod_{k \ge 1} \frac{1}{1 - x^k}$（@thm:euler-partition-product）。分成奇数部分的分拆与分成互不相同部分的分拆一样多（@thm:odd-equals-distinct），可用级数或格莱舍双射证明。
- @alg:partition-numbers计算$p(0), \dots, p(n)$，约需$n^2/2$次加法，每次处理欧拉乘积的一个因子。数$p(n)$的增长如$\exp(\pi \sqrt{2n/3})$，相差一个阶为$1/n$的因子。
- $(a_n)$的指数生成函数是$\sum a_n \frac{x^n}{n!}$（@def:exponential-generating-function）。两个指数生成函数相乘，计数把带标号集合分成两部分、每部分各带一种结构的方法（@prop:gf-binomial-convolution）。级数$E(x) = \sum \frac{x^n}{n!}$满足$E(ax) E(bx) = E((a + b) x)$（@prop:gf-exp-add）。它给出错排的级数$\frac{E(-x)}{1 - x}$以及满射的级数（@prop:gf-surjection-egf）。
- 没有标号的对象（如硬币和分拆）用普通级数；有标号的对象（如排列和集合划分）用指数级数。借助N1中的工具，收敛半径为正的级数是一个函数，而半径说明其系数增长得多快。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $[x^n]$ | 形式幂级数中$x^n$的系数，作为$[x^n] A(x)$ | @sec:formal-power-series |
| $C_n$ | 布拉格数 $C_n$，具有 $n$ 个节点的二叉树的个数 | @sec:catalan-numbers |
| $p(n)$ | $n$的整数分拆个数，为 $p(n)$ | @sec:integer-partitions |
| $E(x)$ | 指数级数，即$x^n/n!$除以$n$的和 | @sec:exponential-gf |
