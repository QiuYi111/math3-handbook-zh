---
title: 本章小结
---

- 一个击中井的包会分裂成一个传输包和一个反射包，最终两者都自由移动（@sec:scat-opening）。
- 波算子$\Omega_\pm$是$e^{itH} e^{-itH_0}$（@def:scat-wave-operator）的强极限。它们是保距变换，将$H_0$映射到$H$，且对$H_0 = -\Delta$而言，其像包含于$\mathcal{H}_{ac}(H)$（@thm:scat-intertwining）。
- 兰兰的方法从一个可积的$\lVert V e^{-itH_0} \varphi \rVert$（@thm:scat-cook）证明了存在性，而色散估计则对$V \in L^2(\mathbb{R}^3)$（@thm:scat-short-range）给出了存在性。库仑势需要修改的波算子。
- 完备性意味着 $\operatorname{ran} \Omega_\pm = \mathcal{H}_{ac}(H)$（@def:scat-complete）。它对迹类扰动（@thm:scat-kato-rosenblum）以及短程势（@thm:scat-agmon-kato-kuroda）成立。
- 散射算子 $S = \Omega_+^* \Omega_-$ 与 $H_0$（@prop:scat-commutes）可交换。
- 在一维情况下，Jost解定义了$t(k)$和$r(k)$（@def:scat-coefficients），满足$|r|^2 + |t|^2 = 1$（@prop:scat-unitarity）。点相互作用、方阱和反射less阱$-2 \operatorname{sech}^2 x$被精确求解。
- 共振是$t$在下半复平面的极点（@def:scat-resonance）。在实轴附近，它们表现为布里特-维格纳形式的峰值（@eq:scat-breit-wigner）。
- 转移矩阵计算$t$和$r$（@alg:scat-transfer），对$1/|t|^2$进行抛物线拟合可恢复极点（@alg:scat-breit-wigner）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $H_0$, $H$ | 自由算子 $-\Delta$ 和 $H_0 + V$ | @sec:scat-opening |
| $\Omega(t)$ | 算子 $e^{itH} e^{-itH_0}$ | @sec:scat-wave-operators |
| $\Omega_\pm$ | $(H, H_0)$ 的波算子 | @sec:scat-wave-operators |
| $\Omega^D_\pm$ | 多拉德（Dollard）修正的波算子 | @sec:scat-cook |
| $S$ | 散射算子 $\Omega_+^* \Omega_-$ | @sec:scat-scattering-operator |
| $S(\lambda)$ | 在能量 $\lambda$ 处的散射矩阵 | @sec:scat-scattering-operator |
| $f_\pm(x, k)$ | Jost 解 | @sec:scat-one-dimension |
| $W(f, g)$ | 韦朗斯基行列式 $f g' - f' g$ | @sec:scat-one-dimension |
| $t(k)$, $r(k)$ | 传输与反射系数 | @sec:scat-one-dimension |
| $E_r$, $\Gamma$ | 能量和共振的宽度 | @sec:scat-resonances |
