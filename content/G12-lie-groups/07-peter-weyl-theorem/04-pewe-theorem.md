---
title: 彼得-韦伊定理
---

到目前为止，我们还不知道紧群是否除了平凡表示之外还有不可约表示。算子$T_k$的特征子空间将提供这些表示。首先我们证明，这样的特征子空间中的每一个函数都是矩阵系数。

::: lemma lem:pewe-finite (有限维的函数空间) {lean="none: this library has not stated it yet"}
设$F$是$G$上连续函数构成的有限维空间，且对所有$a \in G$都有$R_aF \subseteq F$。则每个$f \in F$都是$G$在$F$上的一个表示的矩阵系数。
:::

::: proof
映射$a \mapsto R_ah$在最大范数下连续，因此$a \mapsto R_a|_F$是一个表示。它在$L^2(G)$的内积下是酉的，该内积在连续函数上正定。线性泛函$h \mapsto h(e)$在$F$上满足：对某个$v \in F$，有$h(e) = \langle v, h \rangle$。因此
$$ f(g) = (R_gf)(e) = \langle v, R_gf \rangle . $$ {#eq:pewe-evaluation}
:::

对于紧群，**彼得-韦伊定理**有三个部分。

::: theorem thm:pewe-peter-weyl (彼得和魏尔) {lean="none: the proof needs the spectral theorem for compact self-adjoint operators, which Mathlib does not have"}
设$G$是紧群。

1. $\mathcal{R}(G)$在最大范数下稠密于$C(G)$。
2. $\mathcal{R}(G)$在$L^2(G)$中稠密。
3. 对$G$中每个$g \ne e$，存在$G$的一个不可约表示，使$g$在其中不表现为恒等变换。
:::

::: proof
1\. 设$f \in C(G)$，$\varepsilon > 0$。由@lem:pewe-narrow，存在连续的实$k$，满足$k(g^{-1}) = k(g)$和$\lVert k * f - f \rVert_\infty \le \varepsilon$。算子$T_k$是紧的且自伴（@lem:pewe-compact）。设$\lambda_1, \lambda_2, \dots$是它除$0$以外的不同特征值，个数有限或无限，对应的特征空间为$E_1, E_2, \dots$。由@thm:cst-spectral，每个$E_j$都是有限维的，并且
$$ f = f_0 + \sum_j f_j , \qquad T_kf_0 = 0 , \quad f_j \in E_j , $$ {#eq:pewe-expansion}
其中级数在$L^2(G)$处收敛。

空间$E_j$由连续函数组成，因为$f_j = \lambda_j^{-1}\,k * f_j$。它在每个$R_a$下不变，因为$T_k$与$R_a$可交换。所以由@lem:pewe-finite得$E_j \subseteq \mathcal{R}(G)$。

设 $s_n = f_0 + f_1 + \dots + f_n$。则 $T_ks_n = \lambda_1f_1 + \dots + \lambda_nf_n$ 属于 $\mathcal{R}(G)$。我们并不声称 $s_n$ 一致收敛。但@prop:pewe-convolution的第1部分给出
$$ \lVert k * f - T_ks_n \rVert_\infty = \lVert k * (f - s_n) \rVert_\infty \le \lVert k \rVert\,\lVert f - s_n \rVert \to 0 . $$
所以当$n$充分大时，$\lVert f - T_ks_n \rVert_\infty \le 2\varepsilon$。如果只有有限多个特征值，就取最后一项$s_n$。

2．由@thm:rmk-cc-dense知$C(G)$在$L^2(G)$中稠密，且$\lVert \cdot \rVert \le \lVert \cdot \rVert_\infty$。

3\. 假设$g$在每个不可约表示上都作为恒等元作用。那么它在每个表示上都如此，并且对所有$\varphi \in \mathcal{R}(G)$有$\varphi(g) = \varphi(e)$。由第 1 部分，对所有$f \in C(G)$得到$f(g) = f(e)$。到$e$的距离是连续函数，所以$g = e$。
:::

每个代表函数都是不可约表示系数之和。所以$\mathcal{R}(G)$是所有$\mathcal{M}(V)$（$V \in \widehat G$）的空间之和。由@thm:pewe-orthogonality知，这些空间两两正交。第2部分说明它们的和在$L^2(G)$（@fig:pewe-blocks）中稠密。

::: figure fig:pewe-blocks {fig=g12-pewe-blocks width=0.95}
空间$L^2(G)$，画成一系列方块：每个$V \in \widehat G$对应一个方块，边长为$d_V$。方块中的小方格是函数$\sqrt{d_V} \, \langle e_i, ge_j \rangle$。上图：$G = U(1)$。下图：$G = SU(2)$，其中含$V_0, V_1, V_2, V_3, \dots$。
:::

::: example ex:pewe-circle-theorem (圆)
对于$G = U(1)$，代表函数是三角多项式（@ex:pewe-circle-coefficients）。因此该定理说明，它们在周期为$2\pi$的连续函数中稠密，在$L^2$中也稠密。这就是魏尔斯特拉斯定理（@cor:sw-trigonometric），也是函数$e^{imt}$（@thm:hilb-trig-complete）完备的原因。
:::

::: example ex:pewe-p-adic ($p$进整数)
对于$a \in \mathbb{Z}$和$n \ge 0$，映射$x \mapsto e^{2\pi iax/p^n}$是同态$\mathbb{Z}_p \to U(1)$，其中$x$对$p^n$取模计数。这些函数张成在子群$p^n\mathbb{Z}_p$的各个陪集上取常值的函数。这些就是全部不可约表示，因为若还有一个，它就会与一个稠密子空间正交。$\mathbb{Z}_p$的每个表示都在某个$p^n\mathbb{Z}_p$上平凡。
:::

::: remark rem:pewe-matrix-groups (矩阵群)
设$G$是$U(n)$的闭子群。矩阵$g$的元素是$\mathbb{C}^n$的系数，而且它们能分离$G$中的点。由@prop:pewe-algebra知$\mathcal{R}(G)$是含常数和共轭的代数。因此由@thm:sw-complex立刻得到第1部分。我们的证明不需要给定矩阵。
:::

::: check chk:pewe-theorem
1. 证明中在何处用到了排除特征值$0$这一点？
2. 设$G$是无穷群。证明$G$有无穷多个两两不同构的不可约表示。
3. 设$f \in C(G)$与所有矩阵系数正交。$f$是什么？
:::
