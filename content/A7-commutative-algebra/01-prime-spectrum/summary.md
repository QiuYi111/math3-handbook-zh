---
title: 本章小结
---

- 素谱$\operatorname{Spec} A$是$A$（@def:prsp-spectrum）的所有素理想构成的集合。元素$f$在每个点$\mathfrak{p}$上都有一个值，它是$A/\mathfrak{p}$中的一个类。
- 幂零根是所有素理想的交（@thm:prsp-nilradical），所以$f$在每个点处取值为零，当且仅当它是幂零元。$I$的根是包含$I$的所有素理想的交（@cor:prsp-radical-primes）。
- 集合$V(I)$是 Zariski 拓扑的闭集（@def:prsp-zariski）。基本开集$D(f)$构成一个基。谱是准紧的（@prop:prsp-quasi-compact），环同态反向给出连续映射（@prop:prsp-functorial）。
- 映射$V$和$I$是根理想与闭集之间的互逆双射（@thm:prsp-correspondence）。点$\mathfrak{p}$的闭包是$V(\mathfrak{p})$，所以闭点就是极大理想。
- $A$的幂等元对应于$\operatorname{Spec} A$（@prop:prsp-idempotents）中的开集与闭集。
- 不可约闭集是形如$V(\mathfrak{p})$的集合，每个都有唯一的泛点$\mathfrak{p}$（@thm:prsp-irreducible）。不可约分支是形如$V(\mathfrak{p})$的集合，其中$\mathfrak{p}$取极小素理想（@cor:prsp-minimal-components）。
- 诺特环的谱是诺特空间（@prop:prsp-noetherian-space）。诺特空间有有限多个不可约分量（@thm:prsp-components），因此诺特环有有限多个极小素理想。
- 克鲁尔维数是素理想链的长度的上确界（@def:prsp-krull-dimension）。一个域的维数为$0$，$\mathbb{Z}$和$k[x]$的维数为$1$，$\mathbb{Z}[x]$的维数为$2$（@prop:prsp-dim-zx）。此外$\operatorname{ht}(\mathfrak{p}) + \dim A/\mathfrak{p} \le \dim A$（@prop:prsp-height-dim）。
- 一个谱是准紧致的且满足$T_0$，并且满足$T_1$当且仅当每个素理想都是极大的。Hochster定理刻画了哪些空间可以成为谱。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\operatorname{Spec} A$ | 一个环的素谱 $A$ | @sec:prsp-opening |
| $\operatorname{nil}(A)$ | $A$的幂零根 | @sec:prsp-radical |
| $\operatorname{rad}(I)$ | 理想的根 $I$ | @sec:prsp-radical |
| $V(I)$ | 包含$I$的素数，一个闭集 | @sec:prsp-zariski |
| $D(f)$ | 不包含 $f$的素数，一个基本开集 | @sec:prsp-zariski |
| $I(Y)$ | 集合$Y$中所有素理想的交集 | @sec:prsp-correspondence |
| $\overline{Y}$ | 点集$Y$的闭包 | @sec:prsp-correspondence |
| $\dim A$ | $A$的克鲁尔维数 | @sec:prsp-dimension |
| $\operatorname{ht}(\mathfrak{p})$ | 一个素理想的高度 | @sec:prsp-dimension |
