---
title: 练习
---

::: exercise exr:cdiv-line-function {level=1}
设$f = (t^2 - 1)/t^3$是$\mathbb{P}^1$上的函数。

1. 分别在$\operatorname{char} k \ne 2$和$\operatorname{char} k = 2$时，求$\operatorname{div} f$。
2. 哪些函数$g \in k(t)$的除子为$2\operatorname{div} f + [0] - [\infty]$？
:::

::: exercise exr:cdiv-line-spaces {level=1}
设$D$是$\mathbb{P}^1$上的除子。求$L(D)$的一组基，并证明$l(D) = \max(0, \deg D + 1)$。不要使用关于亏格的定理。
:::

::: exercise exr:cdiv-quintic {level=1}
设$C$是次数为$5$的光滑平面曲线，$H$是一条直线截面。由@thm:cdiv-plane-genus，亏格为$6$，且$2H$是典范除子。

1. 对所有$m \in \mathbb{Z}$，求$l(mH)$。分别用数微分形式和黎曼–罗赫定理两种方法。
2. 对每个$p \in C$，在$C$上构造一个次数为$4$的函数；该函数要以两条过$p$的直线为基础。
:::

::: exercise exr:cdiv-line-differentials {level=1}
设$t$为$\mathbb{P}^1$的坐标，无论特征如何。

1. 求$dt$的除子。证明$\mathbb{P}^1$上的每个非零有理微分都有极点。
2. 求所有仅在$0$、$1$和$\infty$处可能有极点、且这些极点至多是单极点的有理微分。
:::

::: exercise exr:cdiv-inequivalent {level=2}
设$C$是亏格为$g \ge 1$的光滑射影曲线。由@cor:cdiv-one-pole，$C$上的两个不同点绝不线性等价。但点的和与倍数可以等价。

1. 设$p, q, r$是$C$上三个不同的点，且$p + q \sim 2r$。证明$k(C)$是域$k(f)$的次数为$2$的扩张，并证明$r$是$f$的分歧点。
2. 设$\operatorname{char} k = 0$。设$p \ne q$是$C$上的点，且对某个$n \ge 1$有$np \sim nq$。取$f$使$\operatorname{div} f = np - nq$。证明$n \ge 2$。再证明：对映射$f$，所有点$s \ne p, q$上的$e_s - 1$之和为$2g$。
:::

::: exercise exr:cdiv-two-projections {level=2}
设$C$是射影曲线$y^2 = x^3 - x$，其中$\operatorname{char} k \ne 2$。函数$x$是次数为$2$的态射$C \to \mathbb{P}^1$，分支点为$0, 1, -1, \infty$，如@ex:cdiv-double-covering所示。

1. 函数$y$也是态射$C \to \mathbb{P}^1$。求它的次数、分支点和所有分歧指数。结果取决于$\operatorname{char} k = 3$是否成立。
2. 在特征$0$下，对$y$验证@eq:cdiv-hurwitz。在特征$3$下，它对$y$还成立吗？
:::

::: exercise exr:cdiv-bound {level=2}
证明@prop:cdiv-bound：如果$\deg D \ge -1$，那么$l(D) \le \deg D + 1$，并且对每个$D$，$l(D)$都是有限的。然后证明：如果$l(D) = \deg D + 1$对某个满足$\deg D \ge 1$的除子$D$成立，那么$C \cong \mathbb{P}^1$。
:::

::: exercise exr:cdiv-third-point {level=2}
1. 设$C$是曲线$y^2 = x^3 - x$，其中$\operatorname{char} k \ne 2$。设$q = (a, b)$是$C$上的点，且$a \ne 0$。求过$p = (0, 0)$和$q$的直线与曲线的第三个交点$r$。当$q$取何值时，有$r = q$？
2. 设$C$为任意光滑平面三次曲线。设$p, q \in C$，$r$是二者连线上的第三个交点；若$p = q$，则取切线。证明$|p + q|$恰好由这样的除子$p' + q'$组成：使得$p' + q' + r$是直线截面。
:::

::: exercise exr:cdiv-genus-two {level=2}
设$C$是一条亏格为$2$的曲线。

1. 证明$C$存在到$\mathbb{P}^1$的次数为$2$的态射。
2. 证明该映射唯一：若$f_1$和$f_2$是$C$上次数为$2$的函数，则存在$a, b, c, d \in k$，使$f_2 = (a + bf_1)/(c + df_1)$。
3. 它在特征$0$下有多少个分支点？
:::

::: exercise exr:cdiv-embedding {level=3}
证明@prop:cdiv-embedding。*提示：* 使用$L(D - p)$中而不在$L(D - p - q)$中的函数，以及@lem:cdiv-closed-embedding。
:::

::: exercise exr:cdiv-genus-one-cubic {level=3}
设$C$是亏格为$1$的曲线，$O \in C$。只使用这些数据$l(nO)$和第 8.7 节之前的结果。

1. 证明存在函数$x$和$y$，其极点仅位于$O$，阶数分别为$2$和$3$，且满足
$$ y^2 + a_1xy + a_3y = x^3 + a_2x^2 + a_4x + a_6 , \qquad a_i \in k . $$ {#eq:cdiv-weierstrass}
2. 证明$[1 : x : y]$是从$C$到由该方程定义的平面三次曲线的同构。
3. 设$\operatorname{char} k \ne 2$。证明$C$同构于曲线$y^2 = h(x)$的射影闭包，其中$h$是次数为$3$、只有单根的多项式。
:::

::: exercise exr:cdiv-cubic-classes {level=3}
设$C$是亏格为$1$的曲线，$O \in C$。

1. 证明$p \mapsto [p - O]$是从$C$到$\operatorname{Cl}^0(C)$的双射。因此$C$具有以$O$为零元的阿贝尔群结构。
2. 设$C$为光滑平面三次曲线，设$3O$为直线截除子。证明：在本群中$p + q + r = 0$成立，当且仅当除子$p + q + r$是直线截除子。
3. 设$C$由$y^2 = x^3 - x$给出，其中$\operatorname{char} k \ne 2$，且$O = [0 : 1 : 0]$。对$p = (a, b)$，求$-p$，并求所有满足$p + p = 0$的$p$。
:::

::: exercise exr:cdiv-lueroth {level=3}
设$C$和$C'$为光滑射影曲线，其亏格分别为$g$和$g'$。

1. 设$g \ge 1$。证明在任意特征下，都不存在次数为$1$的态射$C \to \mathbb{P}^1$。
2. 设$\operatorname{char} k = 0$，设$C \to C'$为非常值态射。证明$g \ge g'$。因此，不存在从$\mathbb{P}^1$到正亏格曲线的非常值态射。
3. 设$\operatorname{char} k = 0$，设$M$为域，且$k \subsetneq M \subseteq k(t)$。证明：对某个$s \in k(t)$，有$M = k(s)$。
:::

::: exercise exr:cdiv-gaps {level=3}
设$C$的亏格为$g$，且$p \in C$。称数$n \ge 1$是$p$处的*间隙*，如果$C$上不存在函数，它仅在$p$处有$n$阶极点，且没有其他极点。

1. 证明在$p$处恰好有$g$个间隙，且它们均不超过$2g - 1$。
2. 设$C$为光滑平面四次曲线。设$p$处的切线与$C$交于$p$，交点为$m \in \{ 2, 3, 4 \}$重。对每个$m$，求$p$处的间隙。
:::

::: exercise exr:cdiv-clifford {level=4 source=hartshorne1977}
设$K$是亏格为$g$的曲线上的典范除子。设$D$是一个满足$l(D) \ge 1$和$l(K - D) \ge 1$的除子。证明克利福德界$l(D) \le \frac{1}{2}\deg D + 1$。

1. 证明$([f], [f']) \mapsto [ff']$是从$\mathbb{P}^r \times \mathbb{P}^s$到$\mathbb{P}^{g - 1}$的态射，其中$r = l(D) - 1$，$s = l(K - D) - 1$。证明它的纤维有限。
2. 推出$l(D) + l(K - D) \le g + 1$，并证明该上界。
3. 设$\operatorname{char} k \ne 2$，设$C$为$y^2 = h(x)$的光滑模型，其中$h$的次数为$2m + 1 \ge 3$，且只有单根。证明：当$0 \le j \le m - 1$时，该上界对$D = 2jO$取等号。
:::

::: exercise exr:cdiv-tate {level=4 source=tate1968}
在本习题中，你将在任意特征下证明留数定理。设$V$是$k(C)$上的向量空间，$A \subseteq V$是$k$上的子空间。称$A$是*稳定的*，如果对所有$f \in k(C)$，$(fA + A)/A$在$k$上都是有限维的。选取一个$k$-线性投影$\pi : V \to A$，并对$a \in A$令$T_f(a) = \pi(fa)$。像为有限维的线性映射$X : A \to A$有迹：它就是$X$在任一包含该像的有限维子空间上的迹。

1. 证明$[T_f, T_g] = T_fT_g - T_gT_f$的像有限维。令$R_A(f, g) = \operatorname{Tr}[T_f, T_g]$，证明它与$\pi$无关。证明：对满足$\dim_k A'/A < \infty$的稳定$A \subseteq A'$，有$R_A = R_{A'}$。
2. 设$A$和$B$稳定。证明$A \cap B$和$A + B$也稳定，并且$R_A + R_B = R_{A \cap B} + R_{A + B}$。
3. 设$V = k(C)$，$A = \mathcal{O}_{C,p}$，设$t$为$p$处的统一化元。证明$R_A(f, g)$是$f \, dg/dt$的洛朗级数中$t^{-1}$的系数。*提示：* 先处理$f = t^i$和$g = t^j$。
4. 推出：在任意特征下，@def:cdiv-residue中的留数与$t$无关。
5. 设$V = \mathcal{R}$，$A = \mathcal{R}(0)$，$B = k(C)$。证明：对每个有理微分$\omega$，$\sum_p\operatorname{Res}_p\omega = 0$成立。
:::

::: exercise exr:cdiv-count-points {level=2 compute=true}
设$p > 3$为素数。对$a, b \in \mathbb{F}_p$，令$n(a, b)$为$y^2 = x^3 + ax + b$上坐标为$\mathbb{F}_p$中元素的点数，再加上点$O$。

1. 编写程序，对$\mathbb{F}_{13}$上所有这种形式的光滑三次曲线，求出$n(a, b)$。每个数各出现多少次？这些数与$p + 1 = 14$相差多远？
2. 证明：有$p^2 - p$对$(a, b)$给出光滑三次曲线。
3. 设$c \in \mathbb{F}_p$不是平方。证明$n(a, b) + n(c^2a, c^3b) = 2p + 2$。这对表格和平均值说明什么？
:::

::: exercise exr:cdiv-lean {level=2 lean=true}
设$R$是一个离散赋值环，其分式域为$M$，设$t$是一个统一生成元。证明每一个非零元素$f \in M$均可表示为$R$中的一个单位乘以$t^n$的幂，其中$n \in \mathbb{Z}$成立。然后用Lean证明之。在Mathlib中，统一生成元是不可约元素，而`IsDiscreteValuationRing.eq_unit_mul_pow_irreducible`处理`R`的元素。

```lean
import Mathlib.RingTheory.DiscreteValuationRing.Basic

example {R M : Type*} [CommRing R] [IsDomain R] [IsDiscreteValuationRing R]
    [Field M] [Algebra R M] [IsFractionRing R M] {t : R} (ht : Irreducible t)
    {f : M} (hf : f ≠ 0) :
    ∃ (n : ℤ) (u : Rˣ), f = algebraMap R M u * algebraMap R M t ^ n := by
  sorry
```
:::

## 说一说。

- 向朋友解释：为什么$y^2 = x^3 - x$上的函数不能只有一个单极点而没有其他极点？而直线上的函数却可以。
- 与小组讨论：这里把亏格定义为一种亏缺，定义为极部所满足条件的个数，也定义为微分空间的维数。计算给定曲线的亏格时，你会选哪一种定义？
- 用自己的话讲出主要思想：为什么在$L(D)$的维数公式中，会出现另一个函数空间$L(K - D)$？
- 项目：对若干小素数，取$\mathbb{F}_p$上的曲线$y^2 = x^5 + ax + b$，按@exr:cdiv-count-points的方法数出它们的点，并加上点$O$。这些曲线与$p + 1$的差距和三次曲线相比如何？
