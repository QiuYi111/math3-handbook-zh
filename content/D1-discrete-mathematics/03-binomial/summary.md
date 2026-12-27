---
title: 本章小结
---

- 二项式系数$\binom{n}{k}$根据帕斯卡法则计算一个$n$元集的$k$元子集个数（@thm:choose-counts-subsets）。证明固定一个元素，并询问子集是否包含它。因此$\binom{n}{k} = n!/(k!\,(n-k)!)$，第$n$行的和为$2^n$（@cor:bin-row-sum）。
- 二项式系数有三种读法：一种是计数，一种是帕斯卡三角形中的一个数，另一种是$x^k$在$(1+x)^n$（@prop:bin-expansion）中的系数。每种读法都对应一种证明方法。
- 计数可以证明对称性（@prop:bin-symmetry）、曲棍球棒恒等式$\sum_{j=k}^{n}\binom{j}{k} = \binom{n+1}{k+1}$（@thm:hockey-stick）以及范德蒙恒等式$\sum_j \binom{m}{j}\binom{n}{k-j} = \binom{m+n}{k}$（@thm:vandermonde），平方和$\sum_j \binom{n}{j}^2 = \binom{2n}{n}$是其中一个特例。
- $x$的取值以及$(1 + x)^n$的导数给出交错和（@prop:bin-partial-alternating）与$\sum_k k\binom{n}{k} = n 2^{n-1}$（@prop:bin-moments）。一行二项式系数的权重集中在$n/2$附近，分布在一个宽度约为$\sqrt{n}$的窗口内。
- 每一行先上升到中间，再下降（@prop:bin-unimodal）。中心二项式系数$\binom{2n}{n}$（@def:central-binomial）介于$4^n/(2n+1)$与$4^n$（@prop:central-binomial-bounds）之间，约为$4^n/\sqrt{\pi n}$。
- 反射原理把从$A$到$B$且触及某条直线的格路，与从$A$的镜像点到$B$的所有格路一一对应（@def:lattice-path，@thm:reflection-principle）。它统计了位于对角线以下的格路数（@cor:bin-paths-below），并解决了选票问题：$A$以$(a - b)/(a + b)$的概率始终保持领先（@thm:ballot）。
- 模素数$p$时，$(1 + x)^p \equiv 1 + x^p$（@prop:bin-prime-row）。模2时，帕斯卡三角形以$2^j$行为一块重复出现（@prop:pascal-mod-2），第$n$行有$2^{s(n)}$个奇数项（@cor:bin-odd-entries）。由$n$和$k$的$p$进制各位数字，卢卡斯定理给出$\binom{n}{k}$模$p$的值（@thm:lucas）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\binom{n}{k}$ | 二项式系数，一个$n$元集的$k$元子集个数，当$k < 0$或$k > n$时为0 | @sec:two-meanings |
| $\binom{2n}{n}$ | 中心二项式系数 | @sec:central-binomial |
| $a \equiv b \pmod{n}$ | $a$ 和 $b$ 模 $n$ 同余；多项式同余指逐项系数同余 | @sec:binomial-mod-p |
