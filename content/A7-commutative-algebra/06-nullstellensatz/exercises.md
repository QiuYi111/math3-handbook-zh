---
title: 练习
---

::: exercise exr:nlst-real-curve {level=1}
证明$(x^2 + y^2 + 1)$是$\mathbb{R}[x, y]$的一个真理想，且没有实零点。通过将$x^2 + y^2 + 1$视为$y$上关于$\mathbb{R}[x]$的多项式，可证其为素理想。
:::

::: exercise exr:nlst-real-line {level=1}
找出$\mathbb{R}[x]$中所有不形如$(x - a)$（其中$a \in \mathbb{R}$）的极大理想。每个这样的极大理想对应哪一对复数？
:::

::: exercise exr:nlst-parabola {level=1}
设$k$为无限域，$X \subseteq k^2$为抛物线$y = x^2$。证明$I(X) = (y - x^2)$，且证明$k[X] \cong k[x]$。在$k = \mathbb{F}_2$中哪一步失败？
:::

::: exercise exr:nlst-residue-fields {level=2}
分步证明@prop:nlst-residue-fields。

1. 设$B$在$k$上是有限型的，且$\mathfrak{n}$是极大理想。证明$B/\mathfrak{n}$是有限型的代数，并由此推出它是$k$的有限扩张。
2. 设$\varphi : A \to B$是$k$-代数同态。证明$A/\varphi^{-1}(\mathfrak{n})$是整环，且是$k$上的有限维向量空间。直接用乘以非零元素的方法证明这样的整环是域。
3. 对包含映射$\mathbb{R}[x] \to \mathbb{R}[x, y]$和$\mathfrak{n} = (x^2 + 1, y)$求$\varphi^{-1}(\mathfrak{n})$，并比较剩余域。
:::

::: exercise exr:nlst-varieties {level=2}
在$k$为代数闭域的情形下，分步证明@prop:nlst-varieties。

1. 证明：对每一个理想$J$，有$V(J) = V(\operatorname{rad}(J))$；且对每一个$X \subseteq k^n$，$I(X)$是素理想。
2. 证明$V$与$I$在根理想和根集上互为逆运算。
3. 对于代数簇$X$和$Y$，证明$I(X \cup Y) = I(X) \cap I(Y)$和$I(X \cap Y) = \operatorname{rad}(I(X) + I(Y))$。利用抛物线$y = x^2$和直线$y = 0$，说明为什么需要取根式。
4. 证明这些映射反转包含关系；$X$不可约当且仅当$I(X)$是素理想；并且点对应于极大理想。
:::

::: exercise exr:nlst-radical {level=2}
设$k$为一个域，$J = (x^2, y)$在$k[x, y]$中。证明$\operatorname{rad}(J) = (x, y)$，且$V(J)$是原点。证明$k[x, y]/J$在$k$上的维数为$2$，尽管$V(J)$只是一个点。
:::

::: exercise exr:nlst-hyperbola {level=2}
设$k$为域，$A = k[x, y]/(xy - 1)$。

1. 设$u = x + y$。证明$A$是$k[u]$上的有限代数，且$u$在$k$上是超越的。
2. 证明 $A$ 在 $k[x]$ 上不是有限的。
3. 设 $k = \mathbb{R}$。对于哪些实数 $u$，双曲线没有一点位于 $u$ 上方？为何这不与 @prop:nlst-projection 矛盾？
:::

::: exercise exr:nlst-rationals {level=2}
证明$\mathbb{Q}$不能作为环由有限多个元素生成。分别用生成元的分母和@prop:nlst-z-residue给出两种证明。
:::

::: exercise exr:nlst-plane-line {level=2}
设$A = k[x, y, z]/(xy, xz)$，即平面$x = 0$和直线$y = z = 0$所在的环。

1. 证明：每一个 $A$ 中极大素链都以 $(x)$ 或 $(y, z)$ 的类开始。
2. 证明以$(x)$开始的链长度为$2$，以$(y, z)$开始的链长度为$1$。
3. 求$A$的极大理想$(x, y - 1, z)$、$(x - 1, y, z)$和$(x, y, z)$的高度。
:::

::: exercise exr:nlst-zariski {level=3}
这是@thm:nlst-zariski的第二个证明，对$K = k[a_1, \dots, a_n]$的生成元个数$n$进行归纳。

1. 证明$n = 1$的情况。
2. 设$n \geq 2$。证明$K$是$k(a_1)$的有限扩张。因此，若$a_1$在$k$上是代数的，则定理成立。
3. 假设$a_1$在$k$上是超越的。证明存在非零的$f \in k[a_1]$，使得对每个$z \in K$，某个$f^N z$在$k[a_1]$上是整的。
4. 将第3部分用于$z = 1/g$，其中$g \in k[a_1]$不可约且不整除$f$。利用$k[a_1]$是整闭的，得出矛盾。
:::

::: exercise exr:nlst-strong {level=3}
不参考原文，由@thm:nlst-weak证明@thm:nlst-strong。

1. 设 $J = (f_1, \dots, f_m)$，且 $f \neq 0$在 $V(J)$上恒为零。证明 $f_1, \dots, f_m, 1 - tf$在 $k^{n+1}$中无公共零点。
2. 由证书推导出$f^N \in J$，并说明代换$t = 1/f$为何成立。
3. 对$\mathbb{C}[x, y]$中的$J = (x^2 + y^2, xy)$和$f = x + y$完成这一运算。
:::

::: exercise exr:nlst-normalization {level=3}
对无限域证明@thm:nlst-noether-normalization，并利用它。

1. 设非零的$g \in k[x_1, \dots, x_n]$满足$k$为无限域。对$n$进行归纳，证明存在$c \in k^n$使$g(c) \neq 0$成立。给出$\mathbb{F}_q$上一个非零多项式，它在$\mathbb{F}_q$的每个点处都为零。
2. 对$A = k[a_1, a_2]$进行归纳步骤，使用一个关系$f(a_1, a_2) = 0$。
3. 求$A = \mathbb{Q}[x, y, z]/(xyz - 1)$的一个正规化，以及$A$作为多项式环上的模的一个基。
:::

::: exercise exr:nlst-z-residue {level=3}
由扎里斯基引理证明@prop:nlst-z-residue，无需借助雅各布森环。设$L = \mathbb{Z}[a_1, \dots, a_n]$为一个域。

1. 假设$L$的特征为$p > 0$。证明$L$是有限的。
2. 假设$L$的特征为$0$。证明$L$是$\mathbb{Q}$的有限扩张，且存在一个整数$c \neq 0$，使得$L$在$\mathbb{Z}[1/c]$上是整的。
3. 从@prop:intx-field推导出矛盾。
:::

::: exercise exr:nlst-degree-three {level=3}
设$d \geq 2$，设$f_1 = x^d$、$f_2 = x z^{d-1} - y^d$、$f_3 = 1 - y z^{d-1}$在$k[x, y, z]$中。

1. 证明$f_1, f_2, f_3$在任意域上没有公共零点。
2. 找出使$f_2$和$f_3$都为零的曲线$(t^a, t^b, 1/t)$。
3. 证明对每个证书 $1 = g_1 f_1 + g_2 f_2 + g_3 f_3$ 都有 $\deg g_1 \geq d^3 - d$。比较 $\deg(g_1 f_1)$ 与 @eq:nlst-kollar。
:::

::: exercise exr:nlst-hilbert {level=4 source=hilbert1893}
希尔伯特用结式逐一消去变量，证明了他的定理。本题用这种方法证明@thm:nlst-weak的第2部分。它既不使用扎里斯基引理，也不使用整扩张。设$k$是代数闭域，$P = k[x_1, \dots, x_n]$和$P' = k[x_1, \dots, x_{n-1}]$。设$J \neq (0)$是$P$的真理想，并假设结论对$P'$成立。

1. 证明可以假设$J$含有多项式$g$，它关于$x_n$是首一的，关于$x_n$的次数为$e \geq 1$。证明$J' = J \cap P'$有一个零点$a' \in k^{n-1}$。
2. 设$f \in J$，写成$f = f_0 + f_1 x_n + \dots + f_s x_n^s$，其中$f_i \in P'$和$s \geq 1$，且允许$f_s = 0$。设$R \in P'$为$f$和$g$看成关于$x_n$的多项式时，次数分别为$s$和$e$的西尔维斯特矩阵的行列式（A5，@sec:splf-symmetric）。通过把其他各列的倍数加到最后一列上，证明$R \in J'$。
3. 假设作为关于$x_n$的多项式有$f(a', x_n) = 1$。证明$R(a') = \pm 1$，产生矛盾。
4. 由此推出：满足$f \in J$的多项式$f(a', x_n)$构成$k[x_n]$的真理想，并且$J$有零点。
:::

::: exercise exr:nlst-uncountable {level=4 source=goelpatilverma2018}
对于像$\mathbb{C}$这样的不可数域，零点定理有一个通过计数维数得到的简短证明。设$k$为不可数代数闭域，并对极大理想$\mathfrak{m}$设$K = k[x_1, \dots, x_n]/\mathfrak{m}$。

1. 证明$K$是$k$上的向量空间，且由可数集生成。
2. 假设$t \in K$不在$k$中。证明对$c \in k$的$1/(t - c)$在$k$上线性无关。
3. 推导出$K = k$，并证明@thm:nlst-weak的第一部分。
4. 这个论证在$\mathbb{Q}$的代数闭包上为什么会失效？
:::

::: exercise exr:nlst-compute {level=2 compute=true}
设$f = x^2 + y^2 - 1$和$g = x - 1$在$\mathbb{Q}[x, y]$中。利用@alg:nlst-certificate证明$y^2$属于$(f, g)$，并输出系数。寻找满足$N = 0, 1, \dots, 4$的$y = uf + vg$。然后证明$y \notin (f, g)$，因此对任何$N$都不存在证书，并求$V(f, g)$和$\operatorname{rad}(f, g)$。
:::

::: exercise exr:nlst-lean {level=2 lean=true}
在 Mathlib 中，多项式理想的零点集是`MvPolynomial.zeroLocus`。由`MvPolynomial.vanishingIdeal_zeroLocus_eq_radical`证明强零点定理，其形式带有$f$的幂。

```lean
import Mathlib

open MvPolynomial

example {k : Type*} [Field k] [IsAlgClosed k] {n : ℕ}
    (J : Ideal (MvPolynomial (Fin n) k)) (f : MvPolynomial (Fin n) k)
    (hf : ∀ a ∈ zeroLocus k J, aeval a f = 0) : ∃ m : ℕ, f ^ m ∈ J := by
  sorry
```
:::
