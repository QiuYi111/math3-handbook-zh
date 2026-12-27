---
title: 答案与解法
---

## 自我检测

::: answer chk:lieh-opening
1. $t$在$(a \ast b) \ast c$中的系数是$m_1(a, b)c + m_1(ab, c)$。在$a \ast (b \ast c)$中是$a\,m_1(b, c) + m_1(a, bc)$。差值是@eq:lieh-opening-cocycle。
2. 对于$t < 0$。则$x^2 - t$无实根。对于$t > 0$，代数运算为$\mathbb{R} \times \mathbb{R}$，而对于$t = 0$，它有$x^2 = 0$。
3. 一个双线性映射是$m_1(a, b) = abm$，其中$m = m_1(1, 1)$。取$\varphi(a) = am$。则@eq:lieh-opening-coboundary是$abm - abm + abm = abm$。
:::

::: answer chk:lieh-lie
1. 这个和是十二个由$a, b, c$的乘积加上括号、按某种顺序得到的结果。六种顺序各出现两次，符号相反。
2. 由$yx = xy - y = (x - 1)y$得$yx^2 = (x - 1)^2y = x^2y - 2xy + y$。
3. 设$xm = \lambda(x)m$。由@eq:lieh-module和$\lambda([x, y]) = \lambda(x)\lambda(y) - \lambda(y)\lambda(x) = 0$可知，每个这样的$\lambda$都给出一个模。对于$\mathfrak{b}$，这是$\lambda(y) = 0$在任意$\lambda(x)$下的情形，模为$k_\lambda$。对于$\mathfrak{sl}_2$，当$2 \neq 0$时，括号张成一切，因此$\lambda = 0$。
:::

::: answer chk:lieh-complex
1. $d(1 \otimes x \wedge y) = x \otimes y - y \otimes x - 1 \otimes [x, y]$. 下一个 $d$ 在 $U$ 中给出 $xy - yx - [x, y] = 0$。
2. 由@eq:lieh-low$(df)(e, f', h) = -f(h, h) + f([e, h], f') - f([f', h], e)$可知，其中$f'$是$\mathfrak{sl}_2$的基元。这是$0 - 2f(e, f') - 2f(f', e) = 0$。
3. 它是$1$。所有微分都是$0$，而$C^n$具有维度$1$。
:::

::: answer chk:lieh-low
1. 取$x \mapsto x$，$y \mapsto 0$，$z \mapsto z$。内导数的取值都落在$kz$中，因此这个导数不是内导数。
2. 对于平凡作用，答案是肯定的，因为由@ex:lieh-affine可得$H^2(\mathfrak{b}, k) = 0$。
3. 一个基元$x$上的截面$s$是同态，因为$[s(x), s(x)] = 0$。导数由任意$f(x) \in M$给出。所以$H^1(\mathfrak{g}, M) = M/xM$。
:::

::: answer chk:lieh-whitehead
1. 这里$e = E_{12}$、$f = E_{21}$和$h = E_{11} - E_{22}$。所以$ef + fe = 1$和$h^2 = 1$，以及$c = \tfrac32 = \tfrac12 \cdot 1 \cdot 3$。
2. 由@cor:lieh-reducible$M$是若干单模的和。平凡模的和为$M^{\mathfrak{sl}_2}$，其余模没有上同调。
3. 它利用了$\lambda, \lambda + 2, \lambda + 4, \dots$不同，$m + 1 \neq 0$，以及$m(m + 2) \neq 0$来说明$m \geq 1$。
:::

::: answer chk:lieh-hochschild
1. $(b^2m)(a, a') = a(a'm - ma') - (aa'm - maa') + (am - ma)a' = 0$.
2. 度$0$由所有$f$在$af = fa$上的$a$构成。这些是$A$-模的同态。
3. 对于$e = (1, 0)$，得到$D(e) = 2eD(e)$。在每个因式中，这等于$d = 2d$或$d = 0$。所以$D(e) = 0$，且$D(1) = 0$。因此$HH^1(k \times k) = 0$。
:::

::: answer chk:lieh-deformation
1. 积为 $(m, a)(n, b) = (mb + an, ab)$。它具有结合性，因为 $M$ 是双模，且 $(0, 1)$ 是单位元。
2. 乘积$a \ast b = ab + tm_1(a, b)$具有结合性且无其他项。因此它是一个形式变形，带有$m_i = 0$，用于$i \geq 2$。
3. $HH^2(k) = 0$，因此所有形式都等价于$k[t]/(t^2)$的乘积。
:::

::: answer chk:lieh-forms
1. 交换子张成$kE_{12}$。所以$\dim HH_0 = 2$。
2. 形式$a_0\,da_1$映射到$a_0 \otimes a_1$的类。
3. 这里 $x^2 - 1 = (x - 1)^2$。因此代数同构于 $k[x]/(x^2)$，所有维度都是 $2$。
:::

::: answer chk:lieh-semisimple
1. $\mathfrak{r}$是数量矩阵的集合，且$\mathfrak{s} = \mathfrak{sl}_n$。
2. 不对。对每个$v \in \mathfrak{r}$，满足$a \in \mathfrak{s}$的元素$a + [a, v]$构成另一个具有同样性质的子代数。
:::

## 练习题

::: solution exr:lieh-abelian
@eq:lieh-ce中的两个和都是$0$。因此$H^q(\mathfrak{g}, k) = C^q(\mathfrak{g}, k)$的维数为$\binom{n}{q}$。
:::

::: solution exr:lieh-d-squared
放入$f = dm$，所以$f(x) = xm$。然后$(df)(x, y) = x(ym) - y(xm) - [x, y]m = 0$由@eq:lieh-module得出。$df$的第三项带有括号。若去掉括号，求和结果仅为$0$，当且仅当$x$与$y$的运算可交换。
:::

::: solution exr:lieh-center
设$m$与所有矩阵可交换。对$l \neq j$和$m_{jj} = m_{ii}$，由$E_{ij}m = mE_{ij}$得到$m_{jl} = 0$。因此$m$是数量矩阵，且$HH^0(M_n(k)) = k$。
:::

::: solution exr:lieh-kxk
我们有 $e' \ast e' = e + t(\alpha + \beta e) + 2te(\gamma + \delta e) = e + t(\alpha + (\beta + 2\gamma + 2\delta)e)$。当 $\gamma = \alpha$ 和 $\delta = -\beta - 2\alpha$ 时，这等于 $e'$。具有 $1 \mapsto 1$ 和 $e \mapsto e'$ 的映射是從乘積空間 $m_1 = 0$ 到 $\ast$ 的等價映射。
:::

::: solution exr:lieh-commutator
对所有矩阵，括号的迹都为$0$。又对$i \neq j$和$E_{ii} - E_{jj} = [E_{ij}, E_{ji}]$有$E_{ij} = [E_{ii}, E_{ij}]$。因此括号张成迹为$0$的矩阵，且$\dim H^1 = 1$。在第二个代数中，当$l - i \geq 2$时$[E_{ij}, E_{jl}] = E_{il}$，而每个这样的$E_{il}$都是括号。所以$\dim H^1 = n - 1$，等于$E_{i,i+1}$的个数。
:::

::: solution exr:lieh-inner
设 $a = E_{rs}$。由于 $aD(E_{i1}) = D(aE_{i1}) - D(a)E_{i1}$，得
$$ ab = \sum_i D(E_{rs}E_{i1})E_{1i} - D(a)\sum_i E_{i1}E_{1i} = D(E_{r1})E_{1s} - D(a) . $$
又有$ba = \sum_i D(E_{i1})E_{1i}E_{rs} = D(E_{r1})E_{1s}$。因此$ba - ab = D(a)$。导子为模去中心后的$M_n(k)$，维数为$n^2 - 1$。
:::

::: solution exr:lieh-euler
有限维复形的上同调维数的交错和等于其各项维数的交错和。因此当$n \geq 1$时它等于$\dim M \cdot \sum_q (-1)^q\binom{n}{q} = \dim M \cdot (1 - 1)^n = 0$。
:::

::: solution exr:lieh-affine
设$w$是$k_1$的一组基。取满足$f(x, y) = w$的上循环。则$[x, w] = w$，$[y, w] = 0$，$[x, y] = y + w$。若存在分裂，则$s(x) = x + \beta w$，$s(y) = y + \alpha w$。但$[s(x), s(y)] = y + w + \alpha w$不是$s(y)$。所以不存在分裂。
:::

::: solution exr:lieh-trace
如同@exr:lieh-commutator所述，空间$[A, A]$是迹映射的核。迹映射满射到$k$，因此$HH_0(M_n(k)) \cong k$。对于$k[G]$，元素$gh - hg$张成$[A, A]$。结合$u = gh$，得到$u - g^{-1}ug$。所以$HH_0(k[G])$对$G$的每个共轭类恰有一个基元。
:::

::: solution exr:lieh-product
设$C = A \times B$。则$C^e$是环$A^e$，$B^e$，$A \otimes B^{\mathrm{op}}$和$B \otimes A^{\mathrm{op}}$的乘积。乘积环上的模是各因子上模的乘积，而$\operatorname{Ext}$在每个因子上分别计算。模$C$在第一个因子上是$A$，在第二个因子上是$B$，在其余两个因子上是$0$。
:::

::: solution exr:lieh-truncated
这里$A^e = k[x, y]/(x^m, y^m)$的维数为$m^2$。令$v = \sum_{i=0}^{m-1} x^iy^{m-1-i}$，于是$(x - y)v = x^m - y^m = 0$。商$A^e/(x - y) = A$的维数为$m$，所以$x - y$的核的维数为$m$。它包含$(v)$。由于$xv = yv$，理想$(v)$由$y^jv$张成，且这些在$j < m$下线性无关，因为$x^{m-1}$在$y^jv$中的系数是$y^j$。所以$x - y$的核是$(v)$。$v$的核的维数为$m^2 - m$，且包含维数相同的$(x - y)$。因此$\cdots \xrightarrow{v} A^e \xrightarrow{x - y} A^e \to A$是一个消解。在$A$上，元素$x - y$的作用是$0$，$v$的作用是$mx^{m-1}$。

若$m \neq 0$在$k$中，则$mx^{m-1}$的核为$(x)$，维数为$m - 1$，像的维数为$1$。因此维数依次为$m, m - 1, m - 1, \dots$。若$m = 0$在$k$中，所有维数都是$m$。所以所有维数相等当且仅当$k$的特征整除$m$。
:::

::: solution exr:lieh-obstructed
设$D$和$E$是$S$的导子，且$f(a, b) = D(a)E(b)$。则
$$ (bf)(a, b, c) = aD(b)E(c) - D(ab)E(c) + D(a)E(bc) - D(a)E(b)c = 0 . $$
映射$m_1$是两个这样的映射之和，因为$y\,\partial/\partial y$是导子。令$\{a, b\} = m_1(a, b) - m_1(b, a)$。则$\{x, y\} = 1$，$\{y, z\} = y$，$\{x, z\} = 0$。

设$\ast$是模$t^3$的结合乘积，其一阶项为此$m_1$。交换子$[a, b] = a \ast b - b \ast a$满足雅可比恒等式。由于$[a, b] = t\{a, b\} + t^2(\cdots)$，比较$t^2$的系数即得到$\{\ ,\ \}$的雅可比恒等式。但
$$ \{\{x, y\}, z\} + \{\{y, z\}, x\} + \{\{z, x\}, y\} = \{1, z\} + \{y, x\} + 0 = -1 . $$
矛盾。
:::

::: solution exr:lieh-char-p
在特征$p$下，有$e(v^p) = pu v^{p-1} = 0$，也有$e(u^p) = 0$。同样，$f$和$h$在$u^p$和$v^p$上的作用均为$0$。因此$W$是平凡的。假设$V = W \oplus W'$有子模$W'$。记$u^{p-1}v = w + w'$。则$ew' = e(u^{p-1}v) - ew = u^p$。所以$u^p \in W' \cap W = 0$，矛盾。由@cor:lieh-reducible的证明可得$H^1(\mathfrak{sl}_2, \operatorname{Hom}_k(V/W, W)) \neq 0$。
:::

::: solution exr:lieh-morita
设$B = M_r(A)$。对$A$-双模$M$，定义一个$B$-双模$M_r(M)$，其中的元素是元素在$M$中的矩阵。对$B$-双模$N$，定义一个$A$-双模$E_{11}NE_{11}$。由于$\sum_i E_{i1}E_{1i} = 1$，$N$中的元素由其分量$E_{1i}nE_{j1} \in E_{11}NE_{11}$给定。所以这两个函子互为逆等价。它们是正合的，保持投射模，且把$A$映到$B$。因此$\operatorname{Ext}^n_{A^e}(A, A) \cong \operatorname{Ext}^n_{B^e}(B, B)$。
:::

::: solution exr:lieh-poisson
在每个变量上都是导子的映射$\{a, b\}$为$\sum_{i,j} \{x_i, x_j\}\,\partial_ia\,\partial_jb$。它是映射$D(a)E(b)$之和，因此由@exr:lieh-obstructed的解，它是上循环。若所有$c_{ij} = \{x_i, x_j\}$都是常数，令$\mu$为$S$的乘积，并令$P = \sum c_{ij}\,\partial_i \otimes \partial_j$作用在$S \otimes S$上。令$a \ast b = \mu\exp(\tfrac{t}{2}P)(a \otimes b)$。算子$\partial_i$彼此交换且都是导子，因此$(a \ast b) \ast c$和$a \ast (b \ast c)$都等于$\exp(\tfrac{t}{2}(P_{12} + P_{13} + P_{23}))(a \otimes b \otimes c)$三个因子的乘积，其中$P_{rs}$作用于因子$r$和$s$。对于一般括号，该定理说明可选取$m_2, m_3, \dots$，使每个障碍类都为$0$。由@exr:lieh-obstructed的解，雅可比恒等式是第一步的必要条件。
:::

::: solution exr:lieh-happel
这些关系把每个词化为$1$，$x$，$y$或$yx$的倍数。这些元素线性无关，这一点可由左乘在该基张成的空间上的矩阵看出。设$J$为理想$(x, y)$。它是幂零的，且$A/J = k$。假设$k$有有限投射分解。$A$上的有限维投射模是自由模，且我们可以取分解为极小分解，满足$d(P_n) \subseteq JP_{n-1}$。设$P_n \neq 0$为最后一项。由于$k$不是投射模，$n \geq 1$。对于$s = yx$，有$sJ = 0$，因此对$P_n$的基元素$e$有$d(se) = sd(e) = 0$。这与$d$的单射性矛盾。因此整体维数为无穷。

元素$1$和$yx$是中心的。对$m = \alpha x + \beta y$，得到$my - ym = -\alpha(q + 1)yx$和$xm - mx = -\beta(q + 1)yx$。由于$q \neq -1$，这只在$\alpha = \beta = 0$时为$0$。因此$\dim HH^0(A) = 2$。

本文中的例子就是这个代数$A$。作者证明了$HH^n(A)$在$n = 0, 1, 2$时的维数为$2$、$2$和$1$，并且在$n \geq 3$时为$0$。因此上同调终止，但$A$的全局维数是无限的。
:::

::: solution exr:lieh-nilpotent
$q = 0, \dots, 4$时的维数在四个域上都相同。

| 代数 | $\dim H^q(\mathfrak{g}, k)$ |
| --- | --- |
| 阿贝尔 | 1, 4, 6, 4, 1 |
| $\mathfrak{h} \oplus k$ | 1, 3, 4, 3, 1 |
| $[x, y] = z$, $[x, z] = w$ | 1, 2, 2, 2, 1 |

$q$和$4 - q$的数值一致。带符号的和为$0$，如@exr:lieh-euler所示。
:::

::: solution exr:lieh-lean
子模`maxTrivSubmodule`的一个元素是不变元素。对于$x \in \mathfrak{g}$，我们有$x f(m) = f(xm) = f(0) = 0$，证明分为三个步骤。

```lean
import Mathlib

variable {R L M N : Type*} [CommRing R] [LieRing L] [LieAlgebra R L]
  [AddCommGroup M] [Module R M] [LieRingModule L M] [LieModule R L M]
  [AddCommGroup N] [Module R N] [LieRingModule L N] [LieModule R L N]

theorem map_invariants (f : M →ₗ⁅R,L⁆ N) {m : M}
    (hm : m ∈ LieModule.maxTrivSubmodule R L M) :
    f m ∈ LieModule.maxTrivSubmodule R L N := by
  rw [LieModule.mem_maxTrivSubmodule] at hm ⊢
  intro x
  rw [← LieModuleHom.map_lie, hm x, map_zero]
```
:::
