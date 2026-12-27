---
title: 算子作为乘法运算
---

本节中$U$是希尔伯特空间$H$的一个酉算子。对于定义在标准空间上的系统，这意味着$T$是可逆的（@prop:mps-koopman）。我们从一个向量及其所有像向量开始。

::: definition def:kpm-cyclic (循环子空间)
设$U$是$H$上的酉算子，且$f \in H$。由$f$生成的**酉算子的循环子空间**$U$，是向量$U^n f$（其中$n \in \mathbb{Z}$）的闭线性包$Z(f)$。
:::

::: proposition prop:kpm-cyclic (一个循环子空间)
设$U$是希尔伯特空间$H$上的酉算子，且$f \in H$。存在唯一的酉映射$W : Z(f) \to L^2(\mathbb{T}, \sigma_f)$，使得对所有$n \in \mathbb{Z}$都有$W(U^n f) = e_n$成立。它对所有$\varphi \in L^2(\sigma_f)$满足$W U W^{-1} \varphi = e_1 \varphi$。若$h \in Z(f)$且$\varphi = Wh$，则$\sigma_h$关于$\sigma_f$的密度为$\lvert \varphi \rvert^2$。
:::

::: proof
对于$j, k \in \mathbb{Z}$，我们有$\langle U^j f, U^k f \rangle = \hat\sigma_f(j - k) = \int e_j \overline{e_k} \, d\sigma_f$。因此$\sum c_j U^j f \mapsto \sum c_j e_j$在有限和上有良好定义并保持范数，且可唯一延拓为$Z(f)$上的等距映射$W$。其值域是闭的，且包含所有三角多项式。这些三角多项式在$C(\mathbb{T})$（@cor:sw-trigonometric）中一致稠密，而后者在$L^2(\sigma_f)$（@thm:rmk-cc-dense）中稠密。因此$W$是满射。

我们有 $W U (U^n f) = e_{n+1} = e_1 \cdot W(U^n f)$，由线性性和连续性可知，对每个 $h \in Z(f)$都有 $WUh = e_1 Wh$。然后得到 $\langle U^n h, h \rangle = \int e_n \lvert \varphi \rvert^2 \, d\sigma_f$，这就是最后的结论。
:::

在@fig:kpm-cyclic中，两边的内积相同。如果$U$仅是等距映射，证明对$U^n f$成立，且具有$n \ge 0$。其值域则是$e_n$与$n \ge 0$的闭包张成空间，可能小于$L^2(\sigma_f)$。

::: figure fig:kpm-cyclic {fig=n16-kpm-cyclic width=0.95}
函数$f = 1_{[1]} - \frac16$在@ex:kpm-markov的马尔可夫移位上的映射$W$。左图：一条路径上$f$$Uf$$U^2f$的值。右图：它们在$L^2(\sigma_f)$（实部）中的像$1$$e_1$$e_2$，灰色表示$\sigma_f$的密度。
:::

## 几个向量

回想一下，$\nu \ll \sigma$表示$\sigma$的每一个零测集都是$\nu$的零测集，而$\nu \perp \sigma$表示对一个贝尔集$B$有$\nu(\mathbb{T} \setminus B) = \sigma(B) = 0$。

::: lemma lem:kpm-sums (正交循环子空间)
设$U$在$H$上是幺正的，且设$f, g \in H$满足$g \perp Z(f)$。

1. $Z(f) \perp Z(g)$，且$\sigma_{f+g} = \sigma_f + \sigma_g$。同样，若$h = \sum_j h_j$收敛且空间$Z(h_j)$两两正交，则$\sigma_h = \sum_j \sigma_{h_j}$。
2. 如果 $\sigma_f \perp \sigma_g$，那么 $Z(f + g) = Z(f) \oplus Z(g)$。
:::

::: proof
1. 我们有 $\langle U^j f, U^k g \rangle = \langle U^{j-k}f, g \rangle = 0$。因此，$\langle U^n h, h \rangle$中的交叉项消失，且 $\langle U^n h, h \rangle = \sum_j \langle U^n h_j, h_j \rangle$成立。质量 $\lVert h_j \rVert^2$之和为 $\lVert h \rVert^2$，所以 $\sum_j \sigma_{h_j}$是一个有限测度，其系数来自 $\sigma_h$。
2. 设$W_f$和$W_g$是@prop:kpm-cyclic中的映射。对$\varphi \in L^2(\sigma_f + \sigma_g)$，令$V\varphi = W_f^{-1}\varphi + W_g^{-1}\varphi$。则$\lVert V\varphi \rVert^2 = \int \lvert \varphi \rvert^2 \, d\sigma_f + \int \lvert \varphi \rvert^2 \, d\sigma_g$，所以$V$是等距映射。它把$e_n$映到$U^n(f + g)$，所以其值域为$Z(f + g)$。选取$B$满足$\sigma_f(\mathbb{T} \setminus B) = \sigma_g(B) = 0$。则$V1_B = f$。所以$Z(f + g)$包含$f$和$g$，从而也包含它们生成的$Z(f) \oplus Z(g)$。另一包含关系成立，因为$f + g \in Z(f) \oplus Z(g)$。
:::

::: definition def:kpm-maximal (最大谱型)
设$U$是$H$上的酉算子。若向量$f \in H$满足对所有$h \in H$都有$\sigma_h \ll \sigma_f$，则称它具有最大型。$U$的**最大谱型**就是$\mathbb{T}$上那些与$\sigma_f$具有相同零测集的测度所属的类。
:::

这个类对所有最大型向量都相同。

::: lemma lem:kpm-maximal (最大类型向量)
设$U$是可分希尔伯特空间$H$上的酉算子。对每个$h \in H$，都存在一个最大型向量$f$，满足$h \in Z(f)$。
:::

::: proof
*一个向量。*设$d_1, d_2, \dots$在$H$中稠密。设$h_1 = d_1$，并对$j \ge 2$令$h_j$为$d_j$减去其在$K_j = Z(h_1) \oplus \dots \oplus Z(h_{j-1})$上的投影。由@lem:kpm-sums知，空间$Z(h_j)$两两正交。它们之和包含每个$d_j$，所以其闭包为$H$。选取数$c_j > 0$使$f_0 = \sum c_j h_j$收敛。令$h = \sum k_j$，且$k_j \in Z(h_j)$。由@lem:kpm-sums和@prop:kpm-cyclic可得$\sigma_h = \sum \sigma_{k_j}$，使$\sigma_{k_j} \ll \sigma_{h_j}$，并且$\sigma_{f_0} = \sum c_j^2 \sigma_{h_j}$。因此$\sigma_h \ll \sigma_{f_0}$。

*给定$h$。*写出$f_0 = p + g$，其中$p \in Z(h)$，且$g \perp Z(h)$。由@thm:radn-lebesgue-decomposition可知，存在博雷尔集$B$，满足$\sigma_h(B) = 0$，并使得$1_{\mathbb{T} \setminus B} \, \sigma_g \ll \sigma_h$。令$g' \in Z(g)$为$L^2(\sigma_g)$中像为$1_B$的向量，因此$\sigma_{g'} = 1_B \, \sigma_g$。令$f = h + g'$。测度$\sigma_h$与$\sigma_{g'}$互相奇异，所以由@lem:kpm-sums的第2部分得$h \in Z(f)$。由第1部分得$\sigma_f = \sigma_h + 1_B \, \sigma_g$。$\sigma_f$的零测集是$\sigma_h$的零测集，从而也是$\sigma_p$和$1_{\mathbb{T} \setminus B} \, \sigma_g$的零测集，因此也是$1_B \, \sigma_g$的零测集。所以它也是$\sigma_{f_0} = \sigma_p + \sigma_g$的零测集。因此$f$为最大型。
:::

::: theorem thm:kpm-spectral-theorem (酉算子作为乘法运算)
设$U$是可分希尔伯特空间$H \ne 0$上的幺正算子。存在向量$f_1, f_2, \dots$属于$H$，其中一些向量可能是$0$，且
$$ H = Z(f_1) \oplus Z(f_2) \oplus \cdots , \qquad \sigma_{f_1} \gg \sigma_{f_2} \gg \sigma_{f_3} \gg \cdots . $$ {#eq:kpm-spectral-theorem}
所以$U$与$\bigoplus_n L^2(\mathbb{T}, \sigma_{f_n})$上的算子$(\varphi_n) \mapsto (e_1 \varphi_n)$酉等价。
:::

::: proof
设$d_1, d_2, \dots$在$H$和$H_1 = H$中是稠密的。假设我们有$f_1, \dots, f_{n-1}$，其循环子空间两两正交。设$H_n$为$Z(f_1) \oplus \dots \oplus Z(f_{n-1})$的正交补空间。算子$U$和$U^{-1}$保持该空间，因此$U$在$H_n$上是酉算子。设$P_n$为投影到$H_n$上的算子。由@lem:kpm-maximal对$H_n$及向量$P_n d_n$可知，在$H_n$中存在一个最大型的$f_n \in H_n$，且满足$P_n d_n \in Z(f_n)$。

向量$d_n - P_n d_n$属于$Z(f_1) \oplus \dots \oplus Z(f_{n-1})$，$P_n d_n$属于$Z(f_n)$。所以所有$Z(f_n)$的闭和包含每个$d_n$，它等于$H$。向量$f_{n+1}$属于$H_{n+1} \subseteq H_n$，且$f_n$在$H_n$中为最大型。所以$\sigma_{f_{n+1}} \ll \sigma_{f_n}$。最后一个结论对每个$f_n$都是@prop:kpm-cyclic。
:::

测度$\sigma_{f_n}$的类只依赖于$U$。奎费莱克著作的第2章给出了证明[@queffelec2010]，而本章没有证明用到这一点。所以两个酉算子酉等价，当且仅当它们的类列表相同。反之，设$\sigma$和$\tau$具有相同的零测集。乘以密度$\frac{d\sigma}{d\tau}$的平方根，是从$L^2(\sigma)$到$L^2(\tau)$的酉映射，并且它与乘以$e_1$可交换。该定理适用于每个可逆标准系统，因为此时$L^2(\mu)$可分（@thm:rmk-cc-dense，@cor:sw-separable）。

::: example ex:kpm-rotation-spectrum (旋转)
设$\alpha$为无理数，且$f = \sum_k 2^{-\lvert k \rvert} e_k$。则$\sigma_f = \sum_k 4^{-\lvert k \rvert} \delta_{k\alpha}$，且点$k\alpha$互不相同。点$k\alpha$在$L^2(\sigma_f)$中的指示函数属于$2^{-\lvert k \rvert}e_k$，所以一个循环子空间就够了：$Z(f) = L^2(\mathbb{T})$。对$\alpha = \frac14$，特征值$1, i, -1, -i$的特征空间为无限维。此时所有$\sigma_{f_n}$都具有$\delta_0 + \delta_{1/4} + \delta_{1/2} + \delta_{3/4}$的零测集。
:::

::: check chk:kpm-cyclic
1. 设$H = \mathbb{C}^2$和$U = \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}$。求一个向量$f$，使$Z(f) = H$，并求它的大小$\sigma_f$。
2. 在$\mathbb{C}^2$上，对$U = 1$是否存在这样的向量？求@thm:kpm-spectral-theorem的大小。
3. @thm:kpm-spectral-theorem的证明中，哪里用到了$H$是可分的这一条件？
:::
