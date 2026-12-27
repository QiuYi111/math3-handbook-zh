---
title: 本章小结
---

- 设$X$是紧集，$Z \subseteq N$是闭子集，且满足$\dim X + \dim Z = \dim N$。$\# g^{-1}(Z)$的奇偶性对所有与$f$横截同伦的横截$g$都相同。它是数$I_2(f, Z)$（@def:mint-intersection-number，@thm:mint-homotopy）。
- 若$X = \partial W$，其中$W$紧致，且$f$可以延拓到$W$，则$I_2(f, Z) = 0$（@thm:mint-boundary）。若$\dim X \geq 1$且$f$同伦于常值映射，则该数也是$0$（@lem:mint-constant）。
- 在环面上，类$(a, b)$和类$(c, d)$的闭路相交数为$ad - bc$模$2$，这对任意整数都成立（@prop:mint-torus-loops）。
- 对于点$Z = \{y\}$，该数是$\deg_2 f$。恒等映射的次数是$1$，所以正维无边界闭流形不可缩（@prop:mint-degree，@prop:mint-contractible）。
- 数$S \cdot S$计算法丛的一个截面的零点。曲面中的闭曲线是单侧的，当且仅当$C \cdot C = 1$（@lem:mint-sections，@prop:mint-one-sided）。
- 在$\mathbb{R}P^n$中，维数互补的线性子空间相交数为$1$；具有非退化公共零点的$n$个多项式有$d_1 \cdots d_n$个公共零点，模$2$（@prop:mint-projective，@prop:mint-bezout）。
- $W_2(f, \mathbf{y})$是与从$\mathbf{y}$出发、沿几乎所有方向的射线相交次数的奇偶性（@prop:mint-winding）。
- 单连通流形中的连通超曲面若是闭子集，就把流形恰好分成两部分，且它可定向（@thm:mint-separation）。
- 奇映射$S^n \to S^n$满足$\deg_2 f = 1$。所以$S^n$上的$n$个奇函数有公共零点，且存在一个超平面平分$\mathbb{R}^n$中的$n$个有界集（@thm:mint-odd-map，@cor:mint-common-zero，@cor:mint-ham-sandwich）。
- 沿$(1, \varepsilon, \varepsilon^2)$推一下，射线检验就对整数坐标精确了（@alg:mint-ray-parity）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $I_2(f, Z)$ | 映射$f$与子流形$Z$的交数模 2 | @sec:mint-number |
| $S \cdot Z$ | 紧子流形$S$的包含映射的交数，模 2 | @sec:mint-number |
| $\deg_2 f$ | 连续映射的模 2 次数 | @sec:mint-degree |
| $W_2(f, \mathbf{y})$ | $f$绕一点的绕数模 2 | @sec:mint-separation |
