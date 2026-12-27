---
title: 本章小结
---

- $H^n(G, A)$和$H_n(G, A)$分别是取值在$A^G$上的不变量与取值在$A_G$上的共不变量的导出函子（@def:grco-cohomology，@def:grco-homology）。它们分别是$\operatorname{Ext}^n_{\mathbb{Z}[G]}(\mathbb{Z}, A)$和$\operatorname{Tor}_n^{\mathbb{Z}[G]}(\mathbb{Z}, A)$。一个$\mathbb{Z}$的投射分解可用来对所有的$A$计算它们。
- 杠分解对每个群都适用（@thm:grco-bar）。它给出余链$G^n \to A$，其微分是@eq:grco-cochain。
- 循环群的上同调具有周期$2$，在偶数度上为$A^G/NA$（@thm:grco-cyclic）。自由群在度数$1$以上没有上同调（@thm:grco-free）。
- $H^1(G, A)$计算$A$在$A \rtimes G$中补子群的共轭类（@thm:grco-complements）。$H^2(G, A)$计算由$A$以给定作用得到的$G$的扩张（@thm:grco-extensions）。
- 对有限群$G$，其阶$\lvert G \rvert$消去$H^n(G, A)$，对所有$n \geq 1$（@cor:grco-annihilate）。所以，一个有限群若模一个阿贝尔正规子群，且该子群的阶与指数互素，则可分裂，并且这些补子群彼此共轭（@thm:grco-schur-zassenhaus）。
- $H^n(G, \operatorname{Coind}_H^GB) \cong H^n(H, B)$（@thm:grco-shapiro）。对于有限指数的子群，$\operatorname{cor} \circ \operatorname{res} = [G : H]$（@thm:grco-cor-res）。因此，一个类是$0$，当且仅当它在每个素数对应的Sylow子群上是$0$（@cor:grco-sylow）。
- 杯积使$H^\ast(G, R)$成为一个分次环（@prop:grco-cup-rules），并且$H^\ast(C_n, \mathbb{Z}) = \mathbb{Z}[t]/(nt)$（@prop:grco-cyclic-ring）。
- 射有限群的上同调是其有限商的上同调的余极限（@thm:grco-profinite）。
- 对于有限的伽罗瓦扩张 $H^1(G, L^\times) = 0$（@thm:grco-hilbert-90），$H^n(G, L) = 0$对于 $n \geq 1$（@thm:grco-additive），和 $H^2(G, L^\times) \cong \operatorname{Br}(L/k)$（@thm:grco-brauer）。

## 记号表

| 记号 | 含义 | 节 |
| --- | --- | --- |
| $I_G$ | $G$ 的群环的增广理想 | @sec:grco-definition |
| $A^G$ | $G$-模$A$的不变量，即被$G$固定的元素 | @sec:grco-definition |
| $A_G$ | $G$模$A$的余不变量，即$G$在每个元素上都保持不变的最大的商模 | @sec:grco-definition |
| $H^n(G, A)$ | 一个群关于一个模的上同调 | @sec:grco-definition |
| $H_n(G, A)$ | 一个群的模值上同调 | @sec:grco-definition |
| $C^n(G, A)$ | 度数为$n$的余链群，从$G^n$到$A$的函数 | @sec:grco-definition |
| $N$ | 有限群的范数元素，其所有元素之和 | @sec:grco-cyclic |
| $\operatorname{res}$ | 一个群的类在子群上的限制 | @sec:grco-subgroups |
| $\operatorname{Coind}_H^G B$ | 从子群 $H$ 到 $G$ 的模块 $B$ 诱导出的余诱导模块 | @sec:grco-subgroups |
| $\operatorname{cor}$ | 从有限指数子群到群的核心限制 | @sec:grco-subgroups |
| $x \cup y$ | 两个余链或余类的杯积 | @sec:grco-cup |
| $\operatorname{Br}(L/k)$ | 兰兰所研究的$k$的布雷尔类群中$L$分裂的部分 | @sec:grco-brauer |
