---
title: 练习
---

::: exercise exr:kill-b2 {level=1}
在基$E_{11}$、$E_{22}$、$E_{12}$下，写出$\operatorname{ad} E_{11}$、$\operatorname{ad} E_{22}$和$\operatorname{ad} E_{12}$在$\mathfrak{b}_2$上的矩阵。由这些矩阵计算$\kappa$，并与@ex:kill-b2比较。$\operatorname{rad} \kappa = \operatorname{Rad} \mathfrak{b}_2$是否成立？
:::

::: exercise exr:kill-heisenberg {level=1}
1. 证明对每个幂零李代数都有$\kappa = 0$，例如$\mathfrak{n}_3$。
2. 设$L$在$\mathbb{C}$上有基$t, u, v$，且$[t, u] = u$、$[t, v] = iv$、$[u, v] = 0$。证明$\kappa = 0$，但$L$不是幂零的。
:::

::: exercise exr:kill-so3 {level=1}
设$L = k^3$，以叉积为括号。当$k$的特征不为$2$时，这就是$\mathfrak{so}_3$。用$u \times (v \times w) = v(u \cdot w) - w(u \cdot v)$证明$\kappa(u, v) = -2\, u \cdot v$。求在基$e_1, e_2, e_3$下的行列式。
:::

::: exercise exr:kill-invariant {level=2}
设$k$的特征为$0$，设$(\ ,\ )$是定义在$\mathfrak{sl}_2$上的任意不变双线性形式。证明它等于$c\kappa$与$c = \tfrac14(e, f)$。因此它是对称的。求$c$，其中$k^2$的迹形式为该值。
:::

::: exercise exr:kill-perp {level=2}
设$(\ ,\ )$是定义在$L$上的非退化对称不变双线性形式。

1. 证明$[L, L]^{\perp} = Z(L)$。在特征为$0$时，对$\mathfrak{gl}_n$上的$\operatorname{tr}(xy)$检验这一点。
2. 设$U$是$h$和$e$在域$\mathbb{C}$上的$\mathfrak{sl}_2$中的张成。求$\kappa$的$U^{\perp}$。它是理想吗？
:::

::: exercise exr:kill-sl-n {level=2}
这是@prop:kill-sl-n第二部分的第二个证明，其中$\mathbb{C}$。

1. 对于对角矩阵$x \in \mathfrak{sl}_n$，求$\operatorname{ad} x$的特征值，并证明$\kappa(x, x) = 2n\operatorname{tr}(x^2)$。
2. 对每一个有$n$个不同特征值的$x \in \mathfrak{sl}_n$证明这一点，然后对每一个$x$证明这一点。由此推出该命题。
:::

::: exercise exr:kill-gl-n {level=2}
求$\kappa$在$\mathfrak{gl}_n$上的根基：先在特征为$0$的域上，再在特征为奇素数$p$的域上，最后在特征为$2$的域上。何时有$\mathfrak{gl}_n = \mathfrak{sl}_n \oplus kI$？
:::

::: exercise exr:kill-real-forms {level=2}
1. 证明：$\kappa$在$\mathfrak{sl}_n(\mathbb{R})$（其中$n \ge 2$）上的符号差为$(\tfrac12n(n + 1) - 1, \tfrac12n(n - 1))$。
2. 给出$\mathfrak{sl}_2(\mathbb{R}) \not\cong \mathfrak{so}_3$的第二个证明：两者中只有一个有维数为$2$的子代数。
:::

::: exercise exr:kill-affine {level=2}
设 $k \subseteq \mathbb{C}$。设 $L$为具有左上角块 $3 \times 3$的 $a \in \mathfrak{sl}_2$矩阵，其在位置 $(1, 3)$ 和 $(2, 3)$处有列块 $v \in k^2$，其余位置为零。证明当 $x$ 和 $y$具有块 $a$ 和 $b$时，$\kappa(x, y) = 5\operatorname{tr}(ab)$成立。证明 $\operatorname{rad} \kappa = \operatorname{Rad} L$的维数为 $2$，且 $[L, L] = L$成立。
:::

::: exercise exr:kill-compute-sl3 {level=2 compute=true}
用 Go 函数`StructureConstants`和`Gram`求$\kappa$在$\mathfrak{sl}_3$上的矩阵，基为@ex:kill-sl3。验证它就是$6\operatorname{tr}(xy)$，行列式为$-5038848$。它的秩模$2$、$3$、$5$各是多少？
:::

::: exercise exr:kill-lean {level=2 lean=true}
在 Mathlib 中，`killingForm K L`就是$\kappa$，而`LieAlgebra.derivedSeries K L 1`就是$[L, L]$。用`LieAlgebra.isSolvable_of_killingForm_apply_lie_eq_zero`证明@cor:kill-solvable-killing。

```lean
import Mathlib

example (K L : Type*) [Field K] [CharZero K] [LieRing L] [LieAlgebra K L]
    [FiniteDimensional K L]
    (h : ∀ x : L, ∀ y ∈ LieAlgebra.derivedSeries K L 1, killingForm K L x y = 0) :
    LieAlgebra.IsSolvable L := by
  sorry
```
:::

::: exercise exr:kill-char-two {level=3}
设$K$为特征$2$的域。则$\mathfrak{sl}_3$上的$\kappa = 0$。证明$\mathfrak{sl}_3$是半单的。提示：设$x \neq 0$属于一个交换理想。证明对所有$y$有$[x^2, y] = 0$，然后$x^2 = 0$，再用共轭把$x$变换成$E_{12}$。
:::

::: exercise exr:kill-trace-lemma {level=3}
1. 证明@lem:kill-trace-lemma，把$\operatorname{diag}(f(a_1), \dots, f(a_m))$换成$y = \operatorname{diag}(\overline{a_1}, \dots, \overline{a_m})$。
2. 证明该引理对定义在$\mathbb{C}$的子域$k$上的向量空间$V$也成立。
:::

::: exercise exr:kill-simple-ideals {level=3}
设$L$在$k \subseteq \mathbb{C}$上是半单的，令$S$为$L$的所有单理想之和。给出@thm:kill-simple-ideals的第二个证明：证明$S^{\perp} = 0$，并且单理想之和是直和。
:::

::: exercise exr:kill-classical {level=3}
这是在$\mathbb{C}$上求@prop:kill-classical中常数的第二种方法。

1. 在$\mathfrak{so}_n$中（其中$n \ge 3$），令$M_{ab} = E_{ba} - E_{ab}$。证明$\kappa(M_{12}, M_{12}) = -2(n - 2)$。证明：当$\{a, b\} \neq \{c, d\}$时$\kappa(M_{ab}, M_{cd}) = 0$，可通过用对角符号矩阵作共轭来证明。由此推出第 1 部分。
2. 在$\mathfrak{sp}_{2n}$中令$x = \operatorname{diag}(t_1, \dots, t_n, -t_1, \dots, -t_n)$。由$\operatorname{ad} x$的特征值求$\kappa(x, x)$。
:::

::: exercise exr:kill-derivations-inner {level=3}
设$L$在$k \subseteq \mathbb{C}$上是半单的。

1. 设$D \in \operatorname{Der} L$。证明存在某个$d \in L$，使得对所有$x$都有$\kappa(d, x) = \operatorname{tr}(D \operatorname{ad} x)$。令$E = D - \operatorname{ad} d$，并证明对所有$x$和$y$有$\kappa(Ex, y) = 0$。因此$D = \operatorname{ad} d$。
2. 设$L$是李代数$M$的一个理想，设$C$是所有满足$[m, L] = 0$的$m \in M$的集合。证明$M = L \oplus C$。
:::

::: exercise exr:kill-char-poly {level=4 source=killing1888}
设$L$在$\mathbb{C}$上的维数为$d$，记$\det(T - \operatorname{ad} x) = \sum_i c_i(x)T^{d - i}$。若对所有的$x, y \in L$，$\frac{d}{ds}P(x + s[y, x])$在$s = 0$处的值都是$0$，则称$L$上的多项式$P$是不变的。

1. 证明每个$c_i$都是不变量，并且当$L = [L, L]$时$c_2(x) = -\tfrac12\kappa(x, x)$成立。
2. 在$\mathfrak{sl}_3$上定义$\det(T - x) = T^3 + pT - q$。证明$c_2 = 6p$、$c_4 = 9p^2$和$c_6 = 4p^3 + 27q^2$。证明$c_2$和$c_6$代数无关。
:::

::: exercise exr:kill-cartan-thesis {level=4 source=cartan1894}
设$L \neq 0$是任意域上的李代数，且$\kappa$非退化。

1. 证明：对$L$的每个理想$I$，$I \cap I^{\perp}$都是交换理想，因而是$0$。
2. 证明卡坦定理：$L$是若干单理想之直和。
3. 与第 4.6 节比较。那里的哪一步需要特征$0$？
:::
