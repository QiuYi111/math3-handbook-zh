---
title: 本章小结
---

- $\mathfrak{g}$的每个子代数$\mathfrak{h}$恰属于一个连通李子群，即由$\exp \mathfrak{h}$生成的群（@thm:lcor-subgroup）。取值于$G$中该子群的光滑映射，作为映入该子群的映射也是光滑的（@lem:lcor-leaf）。
- 连通李群的万有覆叠群是李群。投影的核是离散的中心子群，同构于$\pi_1(G)$（@thm:lcor-universal-cover-group）。所以$\pi_1(G)$是阿贝尔群（@prop:lcor-pi1-abelian）。
- 若$G$单连通，则每个代数同态可积分为唯一的群同态（@thm:lcor-integrate）。对连通的$G$，它可积分当且仅当其在$\widetilde G$上的积分在$\pi_1(G)$上平凡（@cor:lcor-descend）。
- 每个有限维实李代数都是某个单连通李群的李代数（@thm:lcor-lie-third）。证明在中心为$0$时和可解代数情形下是完整的，其他情形使用阿多定理。
- 具有同一个李代数的连通群，都是单连通群对离散中心子群的商（@cor:lcor-equivalence）。
- $\mathrm{Spin}(n)$分别是$SU(2)$，$SU(2) \times SU(2)$，$Sp(2)$和$SU(4)$，对应$n = 3, 4, 5, 6$。$SL(2, \mathbb{C})$覆盖$SO(1, 3)_0$（@thm:lcor-low-rank）。
- $SL(2, \mathbb{R})$的万有覆叠群不是矩阵群（@thm:lcor-not-matrix）。
- $SU(n)$与$SL(n, \mathbb{C})$有相同的表示，连续和全纯的都是（@prop:lcor-unitary-trick）。
- 旋转路径可逐段提升（@alg:lcor-lift）。极分解中因子的角度给出$SL(2, \mathbb{R})$中的绕数（@alg:lcor-winding）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mathcal{D}^{\mathfrak{h}}$ | 子代数$\mathfrak{h}$的左不变分布 | @sec:lcor-subgroups |
| $\widetilde{G}$ | $G$的万有覆叠群 | @sec:lcor-universal-cover |
| $\widetilde{F}$ | 万有覆叠群上的同态的积分 | @sec:lcor-integrate |
| $\operatorname{Aut}(G)$ | $G$的自同构群 | @sec:lcor-third |
| $\mathrm{Spin}(n)$ | 自旋群，$SO(n)$的万有覆叠群 | @sec:lcor-spin |
| $\varphi_{\mathbb{C}}$ | $\varphi$的复线性扩张 | @sec:lcor-not-matrix |
| $V_m$ | 两个变量的$m$次齐次多项式，$SU(2)$的$m + 1$维表示 | @sec:lcor-unitary-trick |
| $\sigma(A)$ | 对应旋转$A$、实部为正的单位四元数 | @sec:lcor-computing |
| $w(\gamma)$ | 闭路径在$SL(2, \mathbb{R})$中的绕数 | @sec:lcor-computing |
