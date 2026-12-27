---
title: 练习
---

::: exercise exr:lrmg-zeta-five {level=1}
求$\mathbb{Q}_5(\zeta_5)$在$\mathbb{Q}_5$上的分歧群以及赫尔布拉德函数。对任一素数$p$，再对$\mathbb{Q}_p(\zeta_p)$求同样的分歧群和赫尔布拉德函数。
:::

::: exercise exr:lrmg-sqrt-three {level=1}
求$\mathbb{Q}_3(\sqrt3)$相对于$\mathbb{Q}_3$的分歧断点。然后证明：当$p$为奇数时，$\mathbb{Q}_p$的每个分歧二次扩张的断点都是$0$。
:::

::: exercise exr:lrmg-phi-nine {level=1}
计算 $\varphi_{L/K}(u)$ 对应 $L = \mathbb{Q}_3(\zeta_9)$、$K = \mathbb{Q}_3$ 和 $u = 0, 1, 2, 3$ 的值。计算 $\psi_{L/K}(v)$ 对应 $v = 1, 2$ 的值。绘制图形。
:::

::: exercise exr:lrmg-norms-unramified {level=1}
求$\mathbb{Q}_2(\sqrt5)$作为平方类的并集所构成的范群。$2$是否为范？给出一个范为$-1$的元素。
:::

::: exercise exr:lrmg-subgroup-upper {level=2}
设$G$是$\mathbb{Q}_3(\zeta_9)$在$\mathbb{Q}_3$上的群，并设$H$是它阶为$3$的子群。对所有$v \geq -1$求$H^v$和$H \cap G^v$。对于哪些$v$，它们不相等？然后求$\mathbb{Q}_3(\zeta_9)$的三次子域的断点。
:::

::: exercise exr:lrmg-biquadratic {level=2}
1. 求$\mathbb{Q}_2(\sqrt2, \sqrt3)$的二次子域的上界和下界。
2. 同样地做$\mathbb{Q}_2(\sqrt2, \sqrt5)$。
3. 设$L/K$的群是$\mathbb{Z}/2 \times \mathbb{Z}/2$。证明$L$中$K$的三个二次扩张的三个断点中，最大的两个相等。
:::

::: exercise exr:lrmg-tame {level=2}
证明$L/K$是良性的，当且仅当$G_1 = 1$。然后证明$L^{G_1}$是$K$的良性扩张，并包含$K$在$L$中的每一个良性扩张。
:::

::: exercise exr:lrmg-artin-schreier {level=2}
设$K = \mathbb{F}_p((t))$、$L = K(y)$满足$y^p - y = t^{-1}$。由@prop:kumm-artin-schreier可知，$L/K$的自同构把$y$映为满足$a \in \mathbb{F}_p$的$y + a$。证明$L/K$是完全分歧的，次数为$p$，$\frac1y$是一致化元，断点为$1$。再把$t^{-1}$换成$t^{-m}$，其中$m \geq 1$与$p$互素，并证明断点为$m$。
:::

::: exercise exr:lrmg-a5-s4 {level=2}
1. 证明$A_5$不是局部域上某个多项式的伽罗瓦群。
2. 设$S_4$是$\mathbb{Q}_p$的某个扩张的伽罗瓦群。证明$p = 2$，并求$G_0$和$G_1$。
3. 证明$x^4 + 2x + 2$在$\mathbb{Q}_2$上的伽罗瓦群是$S_4$。用$y = x_1x_2 + x_3x_4$表示根$x_1, \dots, x_4$。它们是$y^3 - 8y - 4$的根，两个多项式的判别式都是$1616 = 16 \cdot 101$。
:::

::: exercise exr:lrmg-psi-whole {level=2}
证明：若$v \geq -1$是整数，则$\psi_{L/K}(v)$是整数。举一个例子，其中$u$是整数，而$\varphi_{L/K}(u)$不是整数。证明$\psi_{L/K}$是凸函数。
:::

::: exercise exr:lrmg-norm-squares {level=2}
证明：二次扩张$L/K$的范群包含$K^{\times2}$；若$K$的特征不等于$2$，则它包含$L = K(\sqrt d)$中的$-d$。求$\mathbb{Q}_2(i)$的范群。$\mathbb{Q}_2$中哪些奇整数是两个平方数之和？
:::

::: exercise exr:lrmg-commutator {level=3}
设$\sigma \in G_i$和$\tau \in G_j$满足$i, j \geq 1$。证明$\sigma\tau\sigma^{-1}\tau^{-1} \in G_{i + j}$。更精确地说，证明：对固定的一致化元，
$$ \theta_{i + j}(\sigma\tau\sigma^{-1}\tau^{-1}) = (j - i)\,\theta_i(\sigma)\theta_j(\tau) . $$
提示：写出 $\sigma(\Pi) = \Pi(1 + a)$ 和 $\tau(\Pi) = \Pi(1 + b)$，并将 $\sigma\tau(\Pi)$ 与 $\tau\sigma(\Pi)$ 相比较。
:::

::: exercise exr:lrmg-breaks-congruent {level=3}
设$k$的特征为$p > 0$。证明下标编号中任意两个断点$i, j \geq 1$模$p$同余。对$\mathbb{Q}_p(\zeta_{p^n})$验证这一点。提示：取$j$的最大断点，并用@exr:lrmg-commutator。
:::

::: exercise exr:lrmg-quaternion {level=3}
设$L/K$是完全分歧的伽罗瓦扩张，其群是四元数群$\{\pm1, \pm i, \pm j, \pm k\}$。假设$G_1 = G$、$G_2 = G_3 = \{\pm1\}$和$G_4 = 1$。

1. 计算上标断点。为什么这不与@thm:lrmg-hasse-arf矛盾？
2. 求$K$与$L$之间、在$K$上为伽罗瓦扩张的域的断点。
3. 证明$K$的剩余域至少有$4$个元素。
:::

::: exercise exr:lrmg-norm-tame {level=3}
设$L/K$是局部域的循环扩张，完全分歧且为驯分歧，次数为$e$；设$q$是$k$中元素的个数。按@lem:lrmg-norm-filtration中的方式，逐层描述范映射$U_L \to U_K$。由此断定$[K^\times : N_{L/K}(L^\times)] = e$。
:::

::: exercise exr:lrmg-hasse-arf {level=4 source=hasse1930}
设$L/K$为一个伽罗瓦扩张，其伽罗瓦群为$G$，设$p > 0$为$k$的特征，且设$m = \lvert G_0/G_1 \rvert$。

1. 设$t \geq 1$是下标编号中的一个断点。证明$m$整除$t$。提示：对$\sigma \in G_0$中的$\tau \in G_t$，计算$\theta_t(\sigma\tau\sigma^{-1})$。
2. 证明：若$G_1$的阶整除$p^2$，则所有上标断点都是整数。
3. 若$G_1$是阶为$p^3$的循环群，论证在哪里中断？
:::

::: exercise exr:lrmg-small-degrees {level=2 compute=true}
计算$\mathbb{Q}_2$和$\mathbb{Q}_3$的所有二次及三次伽罗瓦扩张的断点。对$\mathbb{Q}_3$的分歧三次扩张，取系数在$0$到$26$之间的艾森斯坦多项式$x^3 + ax^2 + bx + c$，保留判别式为平方的那些。然后根据@eq:lrmg-polygon-points证明你观察到的结果。
:::

::: exercise exr:lrmg-lean-inertia {level=1 lean=true}
在 Mathlib 中，`A.decompositionSubgroup K`是`L`在`K`上的自同构中把赋值环`A`映到自身的那些，`A.inertiaSubgroup K`是其中的惯性群。证明惯性群是正规子群。

```lean
import Mathlib.RingTheory.Valuation.RamificationGroup

example (K : Type*) {L : Type*} [Field K] [Field L] [Algebra K L]
    (A : ValuationSubring L) : (A.inertiaSubgroup K).Normal := by
  sorry
```

对于高阶群，证明主要步骤：若$g$对理想$I$模同余且该群映射到自身，则每个$g$的共轭也满足此性质。

```lean
import Mathlib.RingTheory.Valuation.RamificationGroup

example {G R : Type*} [Group G] [CommRing R] [MulSemiringAction G R] (I : Ideal R)
    (hI : ∀ g : G, ∀ x ∈ I, g • x ∈ I) (g h : G) (hg : ∀ x : R, g • x - x ∈ I) (x : R) :
    (h * g * h⁻¹) • x - x ∈ I := by
  sorry
```
:::

::: lean exr:lrmg-lean-inertia
:::

## 谈谈它

- 两个扩张可以有相同的群、相同的$e$和相同的$f$，但断点不同。断点能告诉你关于域的算术的什么信息，而群不能？
- 下标编号适用于子群，上标编号适用于商群。是否存在一种编号同时适用于两者？试着用$\mathbb{Q}_2(\zeta_8)$找出原因。
- 教它：用 @fig:lrmg-opening 中的 $x^4 + 1$ 的四个根，向朋友解释一个自同构比另一个更接近恒等自同构是什么意思。
- 项目：在$\mathbb{Q}_2$上选五个次数为$4$的艾森斯坦多项式。用程序画出它们的分歧多边形。其中哪些可能属于某个伽罗瓦扩张？
