---
title: 本章小结
---

- $H^q(\mathfrak{g}, M) = \operatorname{Ext}^q_{U(\mathfrak{g})}(k, M)$是由交错映射构成的Chevalley-Eilenberg复形的上同调。当$q > \dim \mathfrak{g}$时（@thm:lieh-resolution，@cor:lieh-vanishing），它为$0$。
- $H^0$是不变元构成的空间，$H^1$是导子模去内导子所得的空间，$H^2$对阿贝尔扩张进行分类（@prop:lieh-h1，@thm:lieh-extensions）。
- 一个中心元素在 $k$ 上是 $0$，且在 $M$ 上可逆，会消去上同调（@lem:lieh-central）。因此，在特征为 $0$ 的情况下，$H^1 = H^2 = 0$ 对 $\mathfrak{sl}_2$ 成立，且所有有限维模都是完全可约的（@thm:lieh-whitehead，@cor:lieh-reducible）。
- $HH^n(A, M) = \operatorname{Ext}^n_{A^e}(A, M)$（@thm:lieh-ext）。$A$可分，当且仅当这些群对所有$M$和$n \geq 1$都为$0$（@thm:lieh-separable）。
- $HH^2$对平方为零的扩张和一阶变形进行分类，其障碍在$HH^3$中（@thm:lieh-square-zero，@thm:lieh-deformation，@thm:lieh-obstruction）。
- 若$A/\operatorname{rad} A$可分，则它是$A$的一个子代数（@thm:lieh-wedderburn）。在$\mathbb{C}$上，李代数的根也有同样的性质（@thm:lieh-levi）。
- 多项式环的Hochschild同调由微分形式组成（@thm:lieh-polynomial）。对于$k[x]/(x^2)$，它不终止（@prop:lieh-dual-numbers）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $U(\mathfrak{g})$, $\varepsilon$ | 包络代数及其增广映射 | @sec:lieh-lie |
| $M^{\mathfrak{g}}$ | 模的不变量 | @sec:lieh-complex |
| $H^q(\mathfrak{g}, M)$, $C^q(\mathfrak{g}, M)$ | 李代数上同调及其上链 | @sec:lieh-complex |
| $\mathfrak{b}$, $\mathfrak{h}$, $\mathfrak{sl}_2$, $V(m)$ | 例子 | @sec:lieh-lie |
| $c$ | Casimir元素 | @sec:lieh-lie |
| $A^e$ | 包络代数 $A \otimes_k A^{\mathrm{op}}$ | @sec:lieh-hochschild |
| $HH^n(A, M)$, $b$ | Hochschild上同调及其微分 | @sec:lieh-hochschild |
| $HH_n(A, M)$ | Hochschild同调 | @sec:lieh-forms |
| $A[t]/(t^2)$, $m_1$ | 一阶变形及其余循环 | @sec:lieh-deformation |
