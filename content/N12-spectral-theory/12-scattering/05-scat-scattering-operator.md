---
title: 散射算子
---

设$\Omega_\pm$存在。状态$\psi = \Omega_- \varphi_-$在远古时期的行为如同$e^{-itH_0} \varphi_-$。若$\psi \in \operatorname{ran} \Omega_+$也成立，则$\psi = \Omega_+ \varphi_+$具有$\varphi_+ = \Omega_+^* \psi$，因为$\Omega_+^* \Omega_+ = I$，且$\psi$在遥远未来的行为如同$e^{-itH_0} \varphi_+$。映射$\varphi_- \mapsto \varphi_+$是实验所测量的内容：入射的自由态会变为出射的自由态。

::: definition def:scat-scattering-operator (散射算子)
**散射算子**的配对 $(H, H_0)$是 $S = \Omega_+^* \Omega_-$。
:::

$S$是一个收缩算子，因为$\Omega_+^*$和$\Omega_-$都是。它由$H$构建而成，但作用于自由态，且与自由运动对易。

::: proposition prop:scat-commutes (散射算子与$H_0$可交换)
$e^{isH_0} S = S e^{isH_0}$ 对所有 $s \in \mathbb{R}$ 成立。如果 $\operatorname{ran} \Omega_+ = \operatorname{ran} \Omega_-$，特别是如果 $\Omega_\pm$ 完整，那么 $S$ 是幺正的。
:::

::: proof
由@thm:scat-intertwining的第2部分及$-s$、$e^{-isH} \Omega_+ = \Omega_+ e^{-isH_0}$，并利用伴随关系可得$\Omega_+^* e^{isH} = e^{isH_0} \Omega_+^*$。所以
$$ e^{isH_0} S = \Omega_+^* e^{isH} \Omega_- = \Omega_+^* \Omega_- e^{isH_0} = S e^{isH_0} . $$
对于等距变换 $\Omega$，$\Omega \Omega^*$ 是到 $\operatorname{ran} \Omega$ 上的正交投影 $P$：它是自伴随的，满足 $(\Omega \Omega^*)^2 = \Omega \Omega^*$，且保持 $\Omega \varphi$ 不变。设 $P_\pm$ 为到 $\operatorname{ran} \Omega_\pm$ 上的投影。则
$$ S^* S = \Omega_-^* P_+ \Omega_- , \qquad S S^* = \Omega_+^* P_- \Omega_+ . $$
如果区间相等，$P_+ \Omega_- = \Omega_-$和$P_- \Omega_+ = \Omega_+$，那么$S^* S = \Omega_-^* \Omega_- = I$和$S S^* = I$。
:::

所以$S$将$D(H_0)$映射到自身，并与$H_0$的每一个谱投影相交换（@exr:scat-commutes）。在$H_0$（@thm:spub-multiplication-form）的乘积形式中，它对每种能量分别作用。对于$H_0 = -\Delta$在$\mathbb{R}^3$上的傅里叶变换，可将$L^2(\mathbb{R}^3)$表示为能量$\lambda = 4\pi^2 |\xi|^2$上的函数，其值位于$L^2$中的方向球面上。然后$S$在每个$\lambda$上通过作用于$L^2(S^2)$的算子$S(\lambda)$来实现，该算子即为**散射矩阵**[@yafaev1992]。在一维情况下，能量$k^2$处的空间由$e^{ikx}$和$e^{-ikx}$张成，而$S(k)$是一个$2 \times 2$矩阵，其元素是下一节中所述的透射与反射系数[@teschl2014]。其幺正性包含$|r|^2 + |t|^2 = 1$，我们直接证明这一点。

::: check chk:scat-scattering-operator
1. 证明 $\lVert S \rVert \le 1$ 和 $S^* = \Omega_-^* \Omega_+$。
2. $S$是什么，如果$\Omega_+ = \Omega_-$？
:::
