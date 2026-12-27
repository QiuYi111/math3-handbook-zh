---
title: 本章小结
---

- 离散谱是有限重数的孤立特征值的集合，本质谱是其余部分（@def:essp-discrete，@def:essp-essential）。$\lambda \in \sigma_{ess}$当且仅当每一个$E((\lambda - \varepsilon, \lambda + \varepsilon))$的秩为无穷（@prop:essp-characterization）。
- 韦伊准则：$\lambda \in \sigma_{ess}$当且仅当存在韦伊序列，或奇异序列（@thm:essp-weyl-criterion）。在较大尺度上截断的波会给出$\sigma_{ess}(H_0) = [0, \infty)$（@ex:essp-cutoff-waves）。
- 韦伊定理：预解式之差是紧算子，或者扰动是相对紧的，都不会改变$\sigma_{ess}$（@thm:essp-weyl）。紧预解式意味着$\sigma_{ess} = \emptyset$（@cor:essp-compact-resolvent）。
- 对于维度$n \le 3$中的$V \in L^2 + L^\infty_\varepsilon$，有$\sigma_{ess}(-\Delta + V) = [0, \infty)$，负谱由特征值组成，且这些特征值只能在$0$处聚集（@thm:essp-schrodinger）。趋于$\infty$的势给出紧预解式（@thm:essp-confining）。
- $\lambda \notin \sigma_{ess}(A)$当且仅当$A - \lambda$是从$D_A$到整个空间的Fredholm算子（@prop:essp-fredholm），这给出了韦伊定理的第二个证明。
- 周期雅可比矩阵经Floquet–Bloch分解后成为乘以$H(\theta)$的算子，其谱至多是$p$个能带的并集，即集合$|\Delta(E)| \le 2$（@thm:essp-floquet-bloch，@eq:essp-discriminant）。克罗尼格–彭尼模型满足能带条件@eq:essp-kronig-penney。
- 盒子模型中，低于$0$的特征值趋于稳定，高于$0$的特征值按$L^{-2}$的比例落入$[0, \infty)$；Sturm二分法求出这些特征值，判别式求出能带（@alg:essp-box-eigenvalues，@alg:essp-bands）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\sigma_d(A)$ | $A$的离散谱 | @sec:essp-parts |
| $\sigma_{ess}(A)$ | $A$的本谱 | @sec:essp-parts |
| $L^2 + L^\infty_\varepsilon$ | 是一个$V$函数加上一个有界于任意给定$\varepsilon$的$L^2$函数 | @sec:essp-schrodinger |
| $H(\theta)$ | 周期性雅可比算子在准动量 $\theta$ 处的 $p \times p$ 矩阵 | @sec:essp-periodic |
| $\Delta(E)$ | 周期雅可比算子的判别式，单周期monicromy的迹 | @sec:essp-periodic |
