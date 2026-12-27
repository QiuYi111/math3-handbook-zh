---
title: 本章小结
---

- 余向量场在每个点@def:tlie-covector-field处指定一个余向量$\omega_p \in T_p^*M$。微分$df$就是余向量场，一个微分通过检验@eq:tlie-closed。光滑映射可以把余向量场拉回，余向量场的线积分遵循@def:tlie-line-integral的规则。$\mathbb{R}^2 \setminus \{0\}$上的角形式通过检验，却仍不是微分（@prop:tlie-angle-form）。
- 在$T_pM$上的协变$k$张量构成张量丛$T^kT^*M$，其分量变换遵循@eq:tlie-change-of-components。张量场是该丛的一个截面（@def:tlie-tensor-field），光滑映射可以将张量场拉回。
- 黎曼度量是一个光滑的对称$2$阶张量场，且在每个点处正定（@def:tlie-riemannian-metric）。浸入可以把度量拉回为度量（@prop:tlie-induced-metric）。$S^2$的球面度量在球极投影坐标下为$4(du^2 + dv^2)/(1 + u^2 + v^2)^2$（@prop:tlie-round-metric）。环面既带有平直度量，也带有旋转环面的度量。
- 每个流形都有黎曼度量，可以用单位分解把局部度量拼接而成（@thm:tlie-metric-exists）。
- 度量给出曲线长度（@def:tlie-length）和黎曼距离（@def:tlie-riemannian-distance）。该距离是一个度量，它给出流形的拓扑（@thm:tlie-distance-metrizes）。在球面$S^2$上，它就是夹角$\arccos(p \cdot q)$。
- 等距变换保持度量（@def:tlie-isometry）。正交变换是$S^2$的等距变换。
- 音乐同构借助度量进行降阶与升阶。梯度$\operatorname{grad} f = (df)^\sharp$的分量为@eq:tlie-gradient-coordinates（@def:tlie-gradient）。在$\mathbb{R}^N$的子流形上，它是欧几里得梯度（@prop:tlie-gradient-height）的投影。直立环面的高度函数的梯度有四个零点。
- 李导数$\mathcal{L}_X A$是$X$的流的拉回$\theta_t^* A$在$t = 0$处的导数（@def:tlie-lie-derivative）。对函数，它是$Xf$；对向量场，它是括号$[X, Y]$（@thm:tlie-lie-bracket）。
- 乘积法则与公式@eq:tlie-lie-formula可不用流计算李导数（@prop:tlie-product-rule），也可得$\mathcal{L}_X df = d(Xf)$（@prop:tlie-lie-d）。张量场在流下不变，当且仅当它的李导数为$0$（@thm:tlie-invariance）。
- 基灵场是满足$\mathcal{L}_X g = 0$的场（@def:tlie-killing），且基灵场构成李代数。在$\mathbb{R}^n$上，它们是形如$A\mathbf{x} + \mathbf{b}$的场，其中$A$反对称（@prop:tlie-killing-plane）。在球面$S^2$上，它们是旋转场$V_{\mathbf{a}}$（@thm:tlie-killing-sphere）。平直环面有两个独立的基灵场，旋转环面有一个（@ex:tlie-killing-tori）。
- G3的第一基本形式是该曲面的诱导度量，而绝妙定理说明高斯曲率是度量的函数（@sec:tlie-link-g3）。
- 由计算机计算，曲线长度来自辛普森公式（@alg:tlie-length），度量的李导数来自公式或来自流（@alg:tlie-lie-derivative）。

## 符号表

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mathfrak{X}^*(M)$ | 流形$M$上光滑余向量场构成的向量空间 | @sec:tlie-covectors |
| $T^k(V^*)$ | 向量空间$V$上的协变$k$-张量构成的向量空间 | @sec:tlie-tensor-bundles |
| $T^kT^*M$ | $M$的切空间上那丛协变$k$-张量 | @sec:tlie-tensor-bundles |
| $F^*A$ | 光滑映射$F$对协变张量场$A$的拉回 | @sec:tlie-tensor-bundles |
| $\langle v, w \rangle_g$ | 切空间上的黎曼度量$g$的内积 | @sec:tlie-metrics |
| $\lvert v \rvert_g$ | 切向量在度量 $g$ 下的长度 | @sec:tlie-metrics |
| $L_g(\gamma)$ | 在度量$g$下分段光滑曲线$\gamma$的长度 | @sec:tlie-metrics |
| $d_g(p, q)$ | 度量$g$的黎曼距离 | @sec:tlie-metrics |
| $v^\flat$ | 由$v$降阶得到的余向量$g(v, \cdot)$ | @sec:tlie-gradient |
| $\omega^\sharp$ | 由提升余向量$\omega$得到的切向量 | @sec:tlie-gradient |
| $\operatorname{grad} f$ | 兰兰在黎曼流形上$f$的梯度 | @sec:tlie-gradient |
| $\theta_t^*$ | 向量场流动对张量场的拉回 | @sec:tlie-lie-derivative |
| $\mathcal{L}_X$ | 沿向量场 $X$ 的李导数 | @sec:tlie-lie-derivative |
