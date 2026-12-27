---
title: 练习
---

::: exercise exr:divl-rational {level=1}
设$f = (z^2 - 1)/z$在$\mathbb{P}^1$上。

1. 求 $\operatorname{div} f$，并验证其次数为 $0$。
2. 求 $\operatorname{div}(df)$，并验证其次数为 $-2$。
:::

::: exercise exr:divl-equivalence {level=1}
1. 证明$\sim$是$\operatorname{Div}(X)$上的等价关系，并且$D \sim D'$与$E \sim E'$蕴含$D + E \sim D' + E'$。
2. 证明$D \geq 0$和$\deg D = 0$可推出$D = 0$。
:::

::: exercise exr:divl-sphere-space {level=1}
在$\mathbb{P}^1$中找出$L(D)$的一个基，并验证$l(D) = \deg D + 1$。

1. $D = 2 \infty$;
2. $D = [0] + [1]$;
3. $D = 3 \infty - 2 [1]$.
:::

::: exercise exr:divl-base-points {level=1}
设$X$是曲面$y^2 = x^5 - 1$。利用@eq:divl-genus-two-dimensions，对每个满足$0 \leq n \leq 6$的$n$，判断$\infty$是否为$|n \infty|$的基点。证明没有其他点是$|n \infty|$的基点。
:::

::: exercise exr:divl-sphere-bundle {level=1}
使用$\mathbb{P}^1$的覆盖$U_0 = \mathbb{C}$、$U_1 = \mathbb{P}^1 \setminus \{ 0 \}$，以及$w = 1/z$。

1. 证明$f_0 = z (z - 1)$和$f_1 = 1 - w$是$[0] + [1]$的局部方程，并且它们给出了$O(2)$的过渡函数。
2. 求线丛$O(2)$中截面$s_0 = z^2 + 1$、$s_0 = z$和$s_0 = 1$各自的除子。
:::

::: exercise exr:divl-torsion {level=2}
设$X$是曲面$y^2 = x^5 - 1$，且$P_+ = (0, i)$。

1. 证明 $\operatorname{div}(y - i) = 5 P_+ - 5 \infty$。
2. 证明$P_+ - \infty$在$\operatorname{Cl}^0(X)$中的类的阶为$5$。
3. 求$x - 1$和$dy$的因数。
:::

::: exercise exr:divl-degree-zero {level=2}
设$D$是紧黎曼曲面$X$上的一个次数为$0$的除子。

1. 证明：若$D$为主理想，则$l(D) = 1$；否则为$l(D) = 0$。
2. 设$K$是曲面$X$上的典范除子，其亏格为$1$。可推得$K$是主除子当且仅当$X$存在一个非零的全纯微分，且该微分无零点。
:::

::: exercise exr:divl-tensor {level=2}
设$D$和$E$是紧黎曼曲面上的除子。

1. 证明$O(D) \otimes O(E) \cong O(D + E)$，并在一个公共覆盖上给出局部方程。
2. 哪个双线性映射$L(D) \times L(E) \to L(D + E)$由截面的乘积给出？通过在$\mathbb{P}^1$上的一个例子说明，当$\deg D < 0$成立时，乘积未必张成$L(D + E)$。
:::

::: exercise exr:divl-torus-functions {level=2}
设 $X = \mathbb{C}/\Lambda$。

1. 根据$[0]$处极点的可能阶数，求$0 \leq n \leq 4$时的$l(n [0])$，不使用@prop:divl-torus-spaces。
2. 将$\wp^2$用$L(4 [0])$的基$1, \wp, \wp', \wp''$表示。
3. 设$a \neq b$是不同于$0$的点，且$a + b \neq 0$。把$L(3 [0])$中在$a$、$b$和$-(a + b)$处有单零点或二重零点的函数写成关于$\wp$和$\wp'$的行列式。
:::

::: exercise exr:divl-degree-two {level=2}
设$X = \mathbb{C}/\Lambda$，设$D$是$X$上一个次数为$2$的除子。

1. 证明$|D|$由所有满足$p + q = S(D)$的$[p] + [q]$组成。
2. 证明$|D|$无基点，并且$\varphi_D \colon X \to \mathbb{P}^1$的次数为$2$。
3. 求$\varphi_D$的分支点。
:::

::: exercise exr:divl-dimension-equality {level=3}
设$X$为一个紧致黎曼面，设$D$为一个次数为$d \geq 1$且具有$l(D) = d + 1$的除子。证明$X$与$\mathbb{P}^1$是双全纯等价的。先将次数降低到$1$。
:::

::: exercise exr:divl-trivial-bundle {level=3}
设$L$是紧黎曼曲面$X$上的全纯线丛。不使用@thm:divl-meromorphic-section。

1. 证明$L$平凡当且仅当它有一个无零点的全纯截面。
2. 证明$L$是平凡的，当且仅当$L$及其对偶$L^{-1}$都存在非零的全纯截面。
3. 证明从$L$到自身的每个同构都是乘以一个常数。
:::

::: exercise exr:divl-canonical-metric {level=3}
在$\mathbb{P}^1$上，用$|dz|^2 = (1 + |z|^2)^2$定义典范丛上的度量。

1. 证明这个度量可以延拓为$\infty$上的度量。
2. 直接计算积分@eq:divl-degree-curvature，并与$2g - 2$比较。
3. 不用积分@eq:divl-fs-disc，用圆盘上的斯托克斯定理计算$O(1)$上度量$h_0$的$\frac{i}{2 \pi} \int_{|z| < R} \Theta$。
:::

::: exercise exr:divl-quartic {level=3}
设 $X = \mathbb{C}/\Lambda$。

1. 证明$1, \wp, \wp', \wp^2$是$L(4 [0])$的一个基。
2. 证明$\varphi = (1 : \wp : \wp' : \wp^2)$是$X$到$\mathbb{P}^3$的嵌入，并求出$\varphi(0)$。
3. 证明像为两个二次曲面$X_0 X_3 = X_1^2$与$X_2^2 = 4 X_1 X_3 - g_2 X_0 X_1 - g_3 X_0^2$的交集。
:::

::: exercise exr:divl-dedekind-weber {level=4 source=dedekindweber1882}
Dedekind 与 Weber 从函数域复原了曲面的点。设$X$为曲面$y^2 = h(x)$，其中$h$的次数为$2g + 1$，$g \geq 1$，且根互不相同；设$M$为$X$上亚纯函数构成的域。域$M$的一个离散赋值是从$M \setminus \{ 0 \}$到$\mathbb{Z}$的满射$v$，满足$v(fg) = v(f) + v(g)$，当$f + g \neq 0$时$v(f + g) \geq \min(v(f), v(g))$，并且对常数$c \neq 0$有$v(c) = 0$。每个$\operatorname{ord}_p$都是这样一个离散赋值。

1. 设$v$是离散赋值，且$v(x) \geq 0$。证明$v(y) \geq 0$，并证明$I = \{ f \in \mathbb{C}[x, y] : f = 0 \text{ or } v(f) > 0 \}$恰好是$\mathbb{C}[x, y]$中在某个点$P \in X$处取零且$P \neq \infty$的函数组成的集合。
2. 证明每个满足$\operatorname{ord}_P f = 0$的$f \in M$都能写成商$q_1/q_2$，其中$q_1, q_2 \in \mathbb{C}[x, y]$，且$q_1(P) \neq 0$、$q_2(P) \neq 0$。由此推出$v = \operatorname{ord}_P$。
3. 证明$v(x) < 0$可得$v = \operatorname{ord}_\infty$。因此，$X$中的点对应于$M$的离散赋值。
:::

::: exercise exr:divl-brill-noether {level=4 source=brillnoether1874}
Brill 与 Noether 研究了比预期能移动更大族的点组。设$X$为紧黎曼面，$D = p_1 + \dots + p_d$，其中$d \geq 1$，各点互不相同。设$\omega_1, \dots, \omega_m$是$\Omega(X)$的一组基，$z_k$是以$p_k$为中心的坐标卡。在$p_k$附近将$\omega_i = w_i \, dz_k$写出，并写出$B_{ik} = w_i(p_k)$。

1. 设$f \in L(D)$在$1/z_k$附近，$p_k$处的系数为$c_k$。证明对每个$i$有$\sum_k B_{ik} c_k = 0$。
2. 由此推出$l(D) \leq d + 1 - \operatorname{rank} B$。
3. 设$X$是曲面$y^2 = x^5 - 1$，$D = p + q$，其中$p \neq q$，两点都不同于$\infty$。证明：若$x(p) = x(q)$，则$l(D) = 2$；否则$l(D) = 1$。
:::

::: exercise exr:divl-compute {level=2 compute=true}
使用包`divisors`，或自行编写程序进行$y^2 = x^5 - 1$。

1. 对$0 \leq n \leq 10$，打印$L(n \infty)$的一组基，并比较$l(n \infty)$与$n + 1 - g$，其中$g = 2$。对哪些$n$，这两个数不相同？
2. 打印$x$、$y$和$x - 1 + y$的除子，并验证它们的次数都是$0$。
:::

::: exercise exr:divl-lean {level=2 lean=true}
在 Mathlib 中，函数$f \colon \mathbb{C} \to \mathbb{C}$在集合$U$上的除子是`MeromorphicOn.divisor f U`。用 Lean 证明常数的除子是$0$，且常数因子$c \neq 0$不会改变除子。定理`MeromorphicOn.divisor_const`和`MeromorphicOn.divisor_const_smul`有助于证明。

```lean
import Mathlib.Analysis.Complex.Basic
import Mathlib.Analysis.Meromorphic.Divisor

open MeromorphicOn

example (c : ℂ) (U : Set ℂ) : divisor (fun _ : ℂ => c) U = 0 := by
  sorry

example (c : ℂ) (hc : c ≠ 0) (f : ℂ → ℂ) (U : Set ℂ) :
    divisor (c • f) U = divisor f U := by
  sorry
```
:::
