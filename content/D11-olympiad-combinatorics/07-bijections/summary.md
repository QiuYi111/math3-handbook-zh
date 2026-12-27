---
title: 本章小结
---

- 双射证明两个集合大小相同，而一个 $k$ 对 1 的映射证明 $\lvert A \rvert = k \lvert B \rvert$。把 $n$ 分成 $k$ 个部分的分拆，与 $n$ 个点之间 $k - 1$ 个间隙的选取一一对应（@ex:bij-compositions）。在 IMO 2008 的灯问题中，一个 $2^{k-n}$ 对 1 的映射可直接得出 $N = 2^{k-n} M$，而不必计算 $N$ 或 $M$（@prop:bij-lamps）。
- Dyck 路、二叉树、括号化和三角剖分是同一个对象的四种形式。以多边形底边为边的那个三角形是树的根，对角线对应括号化中的乘积。
- 围绕圆周的整数都不超过 1，且和为$k \ge 1$时，恰好有$k$个好的起始位置（@thm:bij-cycle-lemma）。所以，有$a$个$+1$和$b$个$-1$的$\frac{a - b}{a + b} \binom{a+b}{a}$个词只有正的（非零）部分和（@prop:bij-good-words），并且$C_n = \binom{2n+1}{n}/(2n + 1)$（@ex:bij-catalan-rotation）。
- 一个在其不动点之外反转符号的对合，使带符号的和中只剩下不动点的贡献（@lem:bij-involution）。翻转一个元素可证明二项式系数的交错和（@ex:bij-partial-alternating），翻转最小下标可证明容斥原理及 $D_n$ 的公式。
- 按经过 $n$ 的循环的长度分成两类错排，得到 $D_n = (n - 1)(D_{n-1} + D_{n-2})$（@prop:bij-derangement-recurrence）。
- 用数的 $k$ 进制数位来拆开部分、合并相等的部分，这给出了不含能被 $k$ 整除的部分的划分，与每个部分出现不到 $k$ 次的划分之间的双射（@thm:bij-glaisher）。
- 富兰克林在图的底边与斜边之间的移动，是定义在互异部分划分上的符号反转对合。只有五边形数 $j (3j \mp 1)/2$ 的划分逃过这一移动，所以 $e(n) - o(n)$ 等于 $(-1)^j$ 或 0（@thm:bij-pentagonal）。
- 单射证明一个不等式，而值域之外的集合使不等式严格成立。把第一个数移到它的配对数旁边，可证明 IMO 1989 中大多数排列具有性质 P（@prop:bij-imo1989）。
- 平移把一个集合分成若干轨道。当每个轨道有 $p$ 个元素且恰含一个好元素时，计数就是一个除法。由此得到 IMO 1995 中的 $\frac1p \bigl( \binom{2p}{p} - 2 \bigr) + 2$ 个子集（@prop:bij-imo1995）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $e(n)$ | $n$ 分成偶数个互异部分的分拆数 | @sec:bij-partitions |
| $o(n)$ | $n$ 分成奇数个互异部分的分拆数 | @sec:bij-partitions |
