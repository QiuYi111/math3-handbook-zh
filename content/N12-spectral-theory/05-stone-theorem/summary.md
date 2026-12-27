---
title: 本章小结
---

- 自由热过程和薛定谔演化是函数$e^{-tH}$和$e^{-itH}$的$H = -\Delta$（@eq:ston-free-groups，@ex:ston-free-gaussian）。
- $f(A)$在实数$f$上恰好有界当且仅当$\lVert f \rVert_{E, \infty} < \infty$、$g(f(A)) = (g \circ f)(A)$成立，且逐点收敛极限给出强极限（@prop:ston-calculus-rules）。$f(A)$的谱是$f$的$E$-本质范围（@prop:ston-spectral-mapping）。
- 对于$A \ge 0$，$n$的隐式欧拉步长$(1 + \frac tn A)^{-n}$在范数下一致收敛到$e^{-tA}$，关于$t$和$A$（@prop:ston-euler）。一个乘子$m(-\Delta)$有界当且仅当$m$在勒贝格零测集外有界（@prop:ston-multiplier），且$A^s$是热算子的积分（@prop:ston-fractional）。
- 一个强连续酉群具有生成元，定义为$i A x = \lim_{t \to 0} (U(t) x - x)/t$（@def:ston-unitary-group，@def:ston-generator）。对于自伴算子$A$，$e^{itA}$是一个这样的群，其生成元为$A$（@prop:ston-exp，@ex:ston-translations，@ex:ston-rotations）。
- Stone定理：每一个强连续的酉群都是关于唯一一个自伴算子$e^{itA}$的$A$，且其解析算子是该群的拉普拉斯变换（@thm:ston-stone, @eq:ston-resolvent-laplace）。
- $D(A)$的一个稠密子空间在$e^{itA}$下不变，则称为核（@thm:ston-core）。因此$\mathcal{S}$是$-\Delta$以及扩张生成元的核，这些扩张对$-\Delta$和齐次势函数（@prop:ston-dilation）进行缩放。
- 维纳定理：$|\langle x, e^{-itA} x \rangle|^2$的时间平均趋向于$\mu_x$的原子平方和（@thm:ston-wiener）。在$\mathcal{H}_{ac}$上，幅度趋向于$0$（@prop:ston-ac-decay）。
- RAGE定理：紧算子仅在极小比例的时间内观测到$\mathcal{H}_c$的状态，且在$\mathcal{H}_{pp}$中的轨道是预紧的（@thm:ston-rage）。一个束缚态为一的势阱同时表现出这两种行为（@ex:ston-sech-well）。
- Trotter乘积公式将$e^{it(A + B)}$表示为当$A + B$在$D(A) \cap D(B)$上是自伴算子（@thm:ston-trotter）时，$(e^{itA/n} e^{itB/n})^n$的强极限。误差来自对易子，其阶为$1/n$，而对称乘积的误差阶为$1/n^2$（@eq:ston-lie-error）。
- 分裂步方法利用快速傅里叶变换计算$e^{-itH}$，保持离散范数，阶为$1$或$2$（@alg:ston-split-step，@eq:ston-lie-strang）。纯点测度的时间平均是sinc项的和（@alg:ston-time-mean）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $e^{itA}$ | 自伴算子$A$的酉群，函数$e^{it \lambda}$ of $A$ | @sec:ston-groups |
| $e^{-tA}$ | 正自伴算子的热半群 $A$ | @sec:ston-calculus |
| $\mathcal{H}_c$ | 自伴算子的连续子空间，$\mathcal{H}_{pp}$的正交补空间 | @sec:ston-rage |
