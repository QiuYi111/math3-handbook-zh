---
title: 练习
---

::: exercise exr:pbw-ef2 {level=1}
使用$U(\mathfrak{sl}_2)$的PBW基来表示另一种顺序$e < h < f$。将其写成$f^2e$的形式。用@eq:pbw-eff验证结果。
:::

::: exercise exr:pbw-dims {level=1}
证明对$p = 0, \dots, 5$，有$\dim U_p(\mathfrak{sl}_2)$等于$1, 4, 10, 20, 35, 56$。$56$个单项式中，有多少个不包含$h$？
:::

::: exercise exr:pbw-abelian {level=1}
设$L$是阿贝尔的。从定义出发证明$U(L) = S(L)$。反之，证明若$U(L)$是交换的，则$L$是阿贝尔的。
:::

::: exercise exr:pbw-affine {level=2}
设$k$的特征为$0$，设$L$以$x, y$为基，且满足$[x, y] = y$。证明$U(L)$的中心是$k$。
:::

::: exercise exr:pbw-weyl-quotient {level=2}
设$H$是以$p, q, z$为基、且$z$为中心元的海森堡代数，其中$[p, q] = z$。在特征$0$下，证明$U(H)/(z - 1) \cong A_1(k)$，其中$p \mapsto \partial$，$q \mapsto x$。由此推出：当$k = \mathbb{C}$时，$z$在$H$的每个有限维模上的作用都是幂零映射。
:::

::: exercise exr:pbw-modules {level=2}
1. 不使用万有性质证明@prop:pbw-modules：设$T(L)$作用在$V$上，并证明$J$通过$0$作用。
2. 设$V$是$L$-模，且$v \in V$。证明包含$v$的最小子模是$U(L)v$，并且对某个左理想$I$，它同构于$U(L)/I$。对于$L = \mathfrak{sl}_2(\mathbb{C})$，求$I$的生成元，其中$v_0$是$V(1)$的本原向量。
:::

::: exercise exr:pbw-surjection {level=2}
设代数$A$由子空间$V$生成，且对所有$v, w \in V$都有$vw - wv \in k + V$。按$V$中元素乘积的长度对$A$进行滤过。证明$\operatorname{gr} A$是$S(V)$的商。在特征不为$2$时，求$A = M_2(k)$在$V = \mathfrak{sl}_2(k)$情形下的$\operatorname{gr} A$。
:::

::: exercise exr:pbw-efk {level=2}
证明$[e, f^k] = kf^{k-1}(h - k + 1)$在$U(\mathfrak{sl}_2)$中无需使用归纳法：首先证明对每个多项式$g$成立$g(h)f = fg(h - 2)$，然后利用$[e, f^k] = \sum_{i=0}^{k-1} f^i[e, f]f^{k-1-i}$。
:::

::: exercise exr:pbw-e2f {level=2}
1. 证明$U(\mathfrak{sl}_2)$存在反自同构$\tau$，满足$\tau(e) = f$、$\tau(f) = e$和$\tau(h) = h$。
2. 由@exr:pbw-efk推导出$e^kf - fe^k$的规则，并与@eq:pbw-eef比较。
:::

::: exercise exr:pbw-products {level=2}
设$\Delta \colon U(L) \to U(L) \otimes U(L)$是满足$\Delta(x) = x \otimes 1 + 1 \otimes x$的同态，对所有$x \in L$成立。

1. 证明$\Delta$存在，且$u \in U(L)$作用于$V \otimes W$的方式为$\Delta(u)$。
2. 求 $\Delta(x^m)$。在特征 $0$下，设 $x_1, \dots, x_n$是 $L$的一个基，定义 $\Delta'(u) = \Delta(u) - u \otimes 1 - 1 \otimes u$。证明 $\Delta'(u) = 0$当且仅当 $u \in L$。
:::

::: exercise exr:pbw-compute-sl3 {level=2 compute=true}
使用兰兰和本的函数`Count`和`Rewrite`。求出$U(\mathfrak{sl}_3)$中次数不超过$m = 0, \dots, 4$的有序单项式的个数，并与$\binom{m+8}{8}$比较。然后验证重写$x_ix_jx_l$的两种方式（先处理左边一对，或先处理右边一对）对所有$8^3$组基元素都得到一致结果。
:::

::: exercise exr:pbw-lean {level=2 lean=true}
在 Mathlib 中，结合环的括号可通过下面的命令行`attribute [local instance]`启用。用`LieHom.map_lie`和`Ring.lie_def`证明@eq:pbw-iota。

```lean
import Mathlib

attribute [local instance 100] LieRing.ofAssociativeRing

example (K L : Type*) [Field K] [LieRing L] [LieAlgebra K L] (x y : L) :
    UniversalEnvelopingAlgebra.ι K ⁅x, y⁆ =
      UniversalEnvelopingAlgebra.ι K x * UniversalEnvelopingAlgebra.ι K y -
        UniversalEnvelopingAlgebra.ι K y * UniversalEnvelopingAlgebra.ι K x := by
  sorry
```
:::

::: exercise exr:pbw-module-on-s {level=3}
1. 对于带$f < h < e$的$\mathfrak{sl}_2$，在@lem:pbw-module-on-s的模中计算$e \cdot z_f$、$e \cdot z_f^2$和$h \cdot z_f$。
2. 设$L$为一个带有双线性反对称括号的向量空间。假设双线性映射$L \times S(L) \to S(L)$满足$x \cdot 1 = x$和$x \cdot (y \cdot s) - y \cdot (x \cdot s) = [x, y] \cdot s$。证明$L$是一个李代数。
:::

::: exercise exr:pbw-center-sl2 {level=3}
这是@prop:pbw-center-sl2的第二个证明，适用于任一特征为$0$的域。对于$x \in \mathfrak{sl}_2$，令$D_x$为$S = k[f, h, e]$的导子，满足$D_x(y) = [x, y]$，其中$y \in \mathfrak{sl}_2$。

1. 证明$U(\mathfrak{sl}_2)$中中心元的首项被$D_e$和$D_h$消去。
2. 证明被$D_e$和$D_h$消去的多项式是$w = 2fe + \tfrac12h^2$的多项式。
3. 由此推出中心是$k[c]$。
:::

::: exercise exr:pbw-witt {level=3}
设$X$有$n$个元素。

1. 若一个词不是较短词$v^r$的幂（$r \ge 2$），则称它为本原词。证明$m\ell_m$是长度为$m$的本原词的个数。因此，$\ell_m$计算了这些本原词在旋转意义下的个数。
2. 列出$n = 2$和$m \le 4$的这些类，并检验$2, 1, 2, 3$。由此推出：对$n \ge 2$，有$\ell_m > 0$；对素数$q$，有$n^q \equiv n$模$q$成立。
:::

::: exercise exr:pbw-no-zero-divisors {level=3}
设 $L \neq 0$。

1. 证明$U(L)$中只有非零标量具有双边逆元。
2. 证明当$\dim L = n$有限时，$U(L)$没有零因子，这是第二种方法：先将PBW基的指数向量$(a_1, \dots, a_n)$按和排序，再按字典序排序，然后相乘最大项。
:::

::: exercise exr:pbw-poincare {level=4 source=poincare1900a}
设$k$的特征为$0$。若$T^m(L)$中的元素在所有因子的置换下保持不变，则称它为对称的。设$\Sigma \subseteq T(L)$为所有次数的对称元素张成的空间。

1. 证明$\Sigma$由幂$x^m$（$x \in L$）张成。
2. 证明每个$t \in T(L)$模$J$都同余于$\Sigma$中的一个元素。不使用本章的任何定理。
3. 用PBW定理证明该元素是唯一的。求出$t = ef$在$T(\mathfrak{sl}_2)$中的表达式。
:::

::: exercise exr:pbw-witt-construction {level=4 source=witt1937a}
设$L$有一个基，其索引集是全序集。设$A$是向量空间，以索引序列$i_1 \le i_2 \le \dots \le i_p$为基，其中$p \ge 0$。我们称这些序列为递增的。本题给出PBW定理的另一种证明：存在一个线性映射$\sigma \colon T(L) \to A$，它将每个递增词映为其对应的序列，并满足
$$ \sigma(u \otimes x \otimes y \otimes v) - \sigma(u \otimes y \otimes x \otimes v) = \sigma(u \otimes [x, y] \otimes v) . $$

1. 证明这样的映射$\sigma$可推出该定理。
2. 对次数作归纳，构造$\sigma$。利用这样一个事实：$S_m$由对换$s_i = (i\ i{+}1)$生成，满足关系$s_i^2 = 1$和$s_is_j = s_js_i$（对$|i - j| \ge 2$），以及$s_is_{i+1}s_i = s_{i+1}s_is_{i+1}$。
:::
