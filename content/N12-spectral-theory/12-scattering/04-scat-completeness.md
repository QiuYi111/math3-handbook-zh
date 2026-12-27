---
title: 渐近完备性
---

由@thm:scat-intertwining可知，状态$\Omega_\pm \varphi$位于$\mathcal{H}_{ac}(H)$之中。关于@sec:scat-opening的问题是，每一个这样的状态是否都属于此种类型。

::: definition def:scat-complete (渐近完备性)
设$H_0$的谱完全是绝对连续的，且$\Omega_\pm$存在。若$\operatorname{ran} \Omega_+ = \operatorname{ran} \Omega_- = \mathcal{H}_{ac}(H)$成立，则它们是完备的。这一性质称为**渐近完备性**。
:::

存在性是关于自由运动的陈述，Cook的方法仅需$e^{-itH_0}$的估计。完备性是关于$H$每一个状态的陈述，且要困难得多。有三个定理给出它，我们不加证明地陈述如下。

::: theorem thm:scat-kato-rosenblum (Kato和Rosenblum)
设$H_0$具有纯绝对连续谱，且$H - H_0$有界且为迹类（@def:cst-trace-class）。则$\Omega_\pm(H, H_0)$存在且完备。
:::

证明通过预解式比较$H$和$H_0$，并利用迹类算子足够小，以保持$\mathcal{H}_{ac}$。该定理的一般形式是：只要$A - B$是迹类的，$\operatorname*{s-lim}_{t \to \pm \infty} e^{itA} e^{-itB} P_{ac}(B)$就存在[@kato1957; @rosenblum1957]。假设是对称的，所以对算子对$(H_0, H)$也成立，而@exr:scat-chain-rule中的链式法则把它转化为完备性。该定理不适用于$-\Delta + V$，因为乘法算子除非是$0$，否则绝不紧致。

::: theorem thm:scat-agmon-kato-kuroda (Agmon、Kato和Kuroda)
设$V$是实值的，且$|V(x)| \le C (1 + |x|)^{-\beta}$在$\mathbb{R}^n$上满足$\beta > 1$。则$\Omega_\pm(-\Delta + V, -\Delta)$存在且完备，且$-\Delta + V$没有奇异连续谱。
:::

证明在正实轴附近的加权空间中研究预解式$R_H(\lambda \pm i0)$[@agmon1975; @reedsimon1979]。Enss则给出了用时间方法证明完备性的工作[@enss1978]。他把$\mathcal{H}_c(H)$的一个态在相空间中分解为出射部分和入射部分。在出射部分，$V$很小，自由运动与真实运动接近；入射部分有自由的过去。RAGE定理（@thm:ston-rage）给出态远离原点的时刻。

有了RAGE，完备性有一个直观的含义。假设$\Omega_\pm$完备且$\mathcal{H}_{sc}(H) = 0$。由@thm:spbd-spectral-subspaces，
$$ \mathcal{H} = \mathcal{H}_{pp}(H) \oplus \operatorname{ran} \Omega_+ = \mathcal{H}_{pp}(H) \oplus \operatorname{ran} \Omega_- . $$
所以每个状态都是$\psi = \psi_b + \Omega_+ \varphi_+$，其中$\psi_b$是束缚态的总和，其运动在有界区域内保持，误差很小，且
$$ \lVert e^{-itH} \psi - e^{-itH} \psi_b - e^{-itH_0} \varphi_+ \rVert \to 0 \qquad (t \to \infty) . $$
每个态都是束缚态加上散射态，除此之外不会再发生别的事情。对于势阱 $-2 \operatorname{sech}^2 x$ 的 @ex:ston-sech-well，这一点是本章中得出的事实。由 @thm:scat-agmon-kato-kuroda、$\mathcal{H}_c = \mathcal{H}_{ac} = \operatorname{ran} \Omega_\pm$ 和 $\mathcal{H}_{pp}$ 张成的空间由 $\operatorname{sech} x$ 张成，因为 $-1$ 是唯一的本征值且是单重的（@prop:scat-sech-bound-state）。

::: check chk:scat-completeness
1. 设$\Omega_\pm$是完备的，且$H$没有特征值，也没有奇异连续谱。$\Omega_\pm$是酉算子吗？
2. 为何Kato-Rosenblum定理不能应用于$-\Delta + V$？
:::
