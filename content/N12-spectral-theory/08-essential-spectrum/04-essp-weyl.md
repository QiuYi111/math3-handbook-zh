---
title: 韦伊定理
---

紧算子把弱收敛到零的序列映射为按范数收敛到零的序列（@prop:fred-weak-to-norm）。因此，紧扰动对$(A - \lambda) x_n$的改变只是沿奇异韦伊序列趋于$0$的项，从而保持本质谱不变。对于无界$A$，该扰动只需相对于$A$是紧的。

::: definition def:essp-relatively-compact (相对紧扰动)
设$A$为自伴算子，$B$为满足$D(A) \subset D(B)$的算子。如果$B (A - i)^{-1}$是紧算子，就称$B$是$A$的**相对紧扰动**，或称它相对于$A$是相对紧的。
:::

于是由@prop:fred-ideal的第2部分可知，对每个$z \in \rho(A)$，$B (A - z)^{-1}$都是紧算子。下文将不再说明这一点，因为$B (A - z)^{-1} = B (A - i)^{-1} \cdot (A - i)(A - z)^{-1}$且$(A - i)(A - z)^{-1} = I + (z - i)(A - z)^{-1}$是有界的。因此，紧算子$B$是相对紧的。

::: theorem thm:essp-weyl (韦伊关于本质谱的定理)
1. 设$A$和$C$为自伴算子，$(A - i)^{-1} - (C - i)^{-1}$为紧算子。则$\sigma_{ess}(C) = \sigma_{ess}(A)$。
2. 设$A$为自伴算子，$B$相对于$A$是相对紧的，$C = A + B$是在$D(A)$上的自伴算子。则$\sigma_{ess}(C) = \sigma_{ess}(A)$。
:::

这就是**韦伊关于本质谱的定理**[@weyl1909]。

::: proof
*第一部分。*假设对$A$和$C$是对称的，所以只需证明$\sigma_{ess}(A) \subset \sigma_{ess}(C)$。设$\lambda \in \sigma_{ess}(A)$，设$(x_n)$是$\lambda$（@thm:essp-weyl-criterion）的一个韦伊序列，并设$K = (A - i)^{-1} - (C - i)^{-1}$。对$x \in D(A)$，
$$ (A - i)^{-1} x - \frac{x}{\lambda - i} = \frac{1}{\lambda - i} (A - i)^{-1} (\lambda - A) x , $$
又有$\lVert (A - i)^{-1} \rVert \le 1$，所以$\lVert (A - i)^{-1} x_n - (\lambda - i)^{-1} x_n \rVert \le \lVert (A - \lambda) x_n \rVert \to 0$。另外，由@prop:fred-weak-to-norm得$K x_n \to 0$。令$y_n = (C - i)^{-1} x_n \in D(C)$。于是
$$ y_n - \frac{x_n}{\lambda - i} = \Big( (A - i)^{-1} x_n - \frac{x_n}{\lambda - i} \Big) - K x_n \to 0 , \qquad (C - \lambda) y_n = x_n - (\lambda - i) y_n \to 0 . $$
所以$\lVert y_n \rVert \to |\lambda - i|^{-1} > 0$。而且，因为对每个$w$都有$\langle w, y_n \rangle = \langle ((C - i)^{-1})^* w, x_n \rangle \to 0$，所以$y_n \rightharpoonup 0$。当$n$很大时，向量$z_n = y_n / \lVert y_n \rVert$构成$C$和$\lambda$的奇异韦伊序列，而由@thm:essp-weyl-criterion可知$\lambda \in \sigma_{ess}(C)$。

*第二部分。*对$y \in \mathcal{H}$，令$x = (A - i)^{-1} y \in D(A) = D(C)$。则$(C - i) x - (A - i) x = B x$，再应用$(C - i)^{-1}$可得
$$ (A - i)^{-1} y - (C - i)^{-1} y = (C - i)^{-1} B (A - i)^{-1} y . $$ {#eq:essp-resolvent-difference}
右边是一个有界算子乘以一个紧算子，因此第1部分适用。
:::

离散谱可以完全改变：紧算子$B$可以在$\sigma_{ess}$之外增加、移除和移动特征值（@fig:essp-weyl）。

::: figure fig:essp-weyl {fig=n12-essp-weyl width=0.95}
自由雅可比算子$(A u)(n) = u(n + 1) + u(n - 1)$在$\ell^2(\mathbb{Z})$和$A + B$上的谱，以及三个有限秩算子$B$（即$B = -2 \delta_0$、$B = 3 \delta_0 - 3 \delta_{10}$和$B = -\delta_0 - \delta_1$）的谱：其中$\delta_m$是$\{m\}$的指示函数乘法算子。每一行的本征谱为$[-2, 2]$（粗线表示）。其外部的本征值不同：$-2\sqrt2$，然后是两个接近$\pm \sqrt{13}$的本征值，再然后是一个本征值$-\frac52$。
:::

::: corollary cor:essp-compact-resolvent (紧预解式)
设$A$是无限维空间中的自伴算子。则$A$具有紧预解式，当且仅当$\sigma_{ess}(A) = \emptyset$。特别地，若$A$具有紧预解式，且$B$如@thm:essp-weyl第2部分所述，则$A + B$具有紧预解式。
:::

证明是@exr:essp-compact-resolvent。对于逆命题，区间$[-N, N]$与$\sigma(A)$只交于有限个点，因此$(A - i)^{-1} E([-N, N])$的秩有限。其余部分的范数为$\lVert (A - i)^{-1} E(\mathbb{R} \setminus [-N, N]) \rVert \le \sup_{|t| > N} |t - i|^{-1} = (1 + N^2)^{-1/2}$，所以$(A - i)^{-1}$是有限秩算子的范数极限，由@prop:fred-ideal的第1部分可知它是紧算子。

::: example ex:essp-diagonal-weyl (一个紧对角算子)
设$A e_n = \frac1n e_n$如@ex:essp-parts所示。则$A$是紧算子：单位球的像与它在$e_1, \ldots, e_N$上的截断像相差不超过$\frac{1}{N + 1}$，而后者是维度为$N$的空间中的有界集，因此完全有界。所以$A = 0 + A$是零算子的紧扰动。在无限维空间上，零算子有重数为无穷的特征值$0$，故$\sigma_{ess}(0) = \{0\}$，而@thm:essp-weyl又给出$\sigma_{ess}(A) = \{0\}$。同样的论证表明，对每个紧自伴算子$T$（@exr:essp-compact），都有$\sigma_{ess}(T) = \{0\}$。
:::

::: check chk:essp-weyl
1. 设$A$自伴，$B$有界且自伴。$A + B$为什么在$D(A)$上自伴？若$B$是有限秩的，为什么@thm:essp-weyl的第2部分适用？
2. 在@fig:essp-weyl中，势能$-2\delta_0$给出特征值$-2\sqrt2$，对应的特征向量为$u(n) = r^{|n|}$。求$r$。
:::
