---
title: 本章小结
---

- 群$G$在集合$X$上的作用是一个规则$g \cdot x$，满足$e \cdot x = x$和$g \cdot (h \cdot x) = (gh) \cdot x$（@def:act-action）。作用等同于一个同态$G \to S_X$；当这个同态是一一的时，称为忠实作用。
- 轨道$G \cdot x$构成$X$的一个划分。稳定子$G_x$是一个子群，且$G_{g \cdot x} = g G_x g^{-1}$。只有一个轨道的作用是传递的。
- 轨道-稳定子定理：$|G \cdot x| = [G : G_x]$，所以$|G| = |G \cdot x| \cdot |G_x|$（@thm:act-orbit-stabilizer）。立方体有$6 \cdot 4 = 24$种旋转，它们作用于四条对角线的方式为$S_4$。
- 凯莱定理：每个阶为$n$的群都是$S_n$的一个子群，这通过该群在自身上的左乘作用实现。一个指数为$n$的子群在陪集上的作用给出到$S_n$的同态，因此，指数为整除$|G|$的最小素数的子群是正规子群。
- 在共轭作用下，轨道是共轭类，其大小为$|\operatorname{cl}(x)| = [G : C_G(x)]$，一个子群$H$有$[G : N_G(H)]$个共轭元素。类方程为$|G| = |Z(G)| + \sum [G : C_G(x_i)]$。
- 一个$p$-群作用于$X$时满足$|X| \equiv |X^P| \pmod p$。因此，除$\{e\}$外的任何$p$-群的中心都不同于$\{e\}$，并且所有阶为$p^2$的群都是阿贝尔群。
- 伯恩赛德引理：轨道的个数等于不动点个数的平均值（@thm:act-burnside）。它数出2×2方格的6种着色、六个珠子两种颜色的14种项链，以及立方体面的10种二着色。
- 柯西定理：如果素数$p$整除$|G|$，那么$G$有一个阶为$p$的元素（@thm:act-cauchy）。证明让$\mathbb{Z}/p$作用在乘积为$e$的$p$-元组上。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $G \cdot x$ | $x$的轨道 | @sec:act-orbits |
| $G_x$ | $x$的稳定子 | @sec:act-orbits |
| $X^g$ | $g$的不动点 | @sec:act-orbits |
| $X^G$ | 每个$G$中的元素都不动的点 | @sec:act-orbits |
| $\operatorname{cl}(x)$ | $x$的共轭类 | @sec:act-class-equation |
| $C_G(x)$ | $x$的中心化子 | @sec:act-class-equation |
| $N_G(H)$ | 子群 $H$ 的正规化子 | @sec:act-class-equation |
