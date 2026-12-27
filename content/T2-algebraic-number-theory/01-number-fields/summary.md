---
title: 本章小结
---

- 数域$K$是$\mathbb{Q}$上次数为有限数$n$的域（@def:nfld-number-field）。它是某个不可约多项式$f$的$\mathbb{Q}[x]/(f)$，程序用模$f$的多项式在其中计算（@alg:nfld-arithmetic）。
- $K$的整数是$\mathbb{Z}[x]$中首一多项式在$K$中的根。它们构成环$\mathcal{O}_K$（@def:nfld-ring-of-integers），且$\alpha$属于这个环，当且仅当它的最小多项式具有整数系数（@prop:nfld-minimal-polynomial）。
- $\mathcal{O}_K \cap \mathbb{Q} = \mathbb{Z}$中，$K$的每个元素是$K$中的整数除以一个正整数，且$\mathcal{O}_K$的每个非零理想都包含一个正整数（@prop:nfld-fractions）。
- 对于平方自由数$d$，$\mathbb{Q}(\sqrt d)$的整数是：当$d \equiv 2, 3 \pmod 4$时为$\mathbb{Z}[\sqrt d]$，当$d \equiv 1 \pmod 4$时为$\mathbb{Z}[(1 + \sqrt d)/2]$（@ex:nfld-quadratic）。域$\mathbb{Q}(\sqrt[3]{10})$含有整数$(1 + \sqrt[3]{10} + \sqrt[3]{100})/3$（@ex:nfld-cbrt10）。
- $K$有$n$个到$\mathbb{C}$的嵌入，每个对应$f$的一个根（@prop:nfld-embeddings）。若实嵌入有$r_1$个，复共轭对有$r_2$对，则$r_1 + 2r_2 = n$（@def:nfld-signature）。
- $\mathcal{O}_K$是秩为$n$的自由阿贝尔群（@thm:nfld-integral-basis）。每个非零理想也是自由阿贝尔群，且其商有限（@cor:nfld-ideal-rank）。$\mathcal{O}_K$不一定存在由$1, \alpha, \dots, \alpha^{n-1}$构成的基（@def:nfld-power-basis）。
- $\alpha$的 house 是其各个共轭绝对值的最大值（@def:nfld-house）。次数至多为$n$且 house 至多为$B$的整数只有有限多个（@thm:nfld-bounded），@alg:nfld-bounded给出完整列表，不作舍入。
- 一个非零整数，其所有共轭都在闭单位圆盘内，则它是单位根（@thm:nfld-kronecker）。
- $K$中的单位根构成一个阶为偶数$w_K$的有限循环群，且$\varphi(w_K)$整除$n$（@prop:nfld-roots-of-unity）。在二次域中，当$\mathbb{Q}(i)$时$w_K = 4$，当$\mathbb{Q}(\sqrt{-3})$时$w_K = 6$，其他情形$w_K = 2$。

## 记号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mathcal{O}_K$ | $K$的整数环 | @sec:nfld-integers |
| $\sigma_i$ | 第$i$个将$K$嵌入$\mathbb{C}$的映射 | @sec:nfld-embeddings |
| $r_1$ | $K$的实嵌入个数 | @sec:nfld-embeddings |
| $r_2$ | 复嵌入对的数量 $K$ | @sec:nfld-embeddings |
| $\operatorname{house}(\alpha)$ | 共轭的$\alpha$的最大绝对值 | @sec:nfld-house |
| $\mu_K$ | 在$K$中的单位根群 | @sec:nfld-roots-of-unity |
| $w_K$ | 单位根在$K$中的个数 | @sec:nfld-roots-of-unity |
