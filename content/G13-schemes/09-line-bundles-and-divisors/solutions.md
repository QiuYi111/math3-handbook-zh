---
title: 答案与解法
---

## 自测

::: answer chk:lbd-opening
1. 我们有$w\bar{w} = 6$。在$D(3)$上，数$3$是单位，所以它生成该理想，而该理想在那里就是整个环。在$D(2)$上我们有$3 = w\bar{w}/2$，所以$w$生成它。这两个生成元满足$w = (w/3) \cdot 3$。在$D(6)$上，元素$w/3$是单位，因为$w$整除$6$。
2. 在$D(s)$上，我们有$a = (sa)/s \in (b)$，所以$I_s = (b)$。这是自由的，因为$b \neq 0$，且$A$是整环。同样地，在$D(t)$上有$I_t = (a)$。集合$D(s)$和$D(t)$覆盖$\operatorname{Spec} A$，因为$s + t = 1$。
3. 集合$D(x)$和$D(y)$未能覆盖整个平面。原点缺失，此时理想需两个生成元。
4. 在$D(3)$上，截面$w$是基，所以它在那里没有零点。在$D(2)$上，基是$2$，且$w = (w/2) \cdot 2$。所以$w$不能生成$\widetilde{P}$的地方，恰好是$D(2)$中包含$w$的那些素点。由于$A/(w) = \mathbb{Z}/6$，有两个素点包含$w$，即$(2, w)$和$(3, w)$。其中只有$(3, w)$位于$D(2)$中。
:::

::: answer chk:lbd-picard
1. 态射$\mathcal{O}_X \to \mathcal{L}$、$a \mapsto as$在茎上是满射。秩为$1$的自由模的一个生成元是基。因此，该态射在茎上是双射。
2. 这个函数在$U_1$上是单位，我们可以用它改变基$e_1$。所以该层是$\mathcal{O}(2)$。由$s_0 = -t^2s_1$和$s_1 \in \mathbb{Q}[t^{-1}]$可知，截面就是数对，其中关于$t$的多项式$s_0$的次数至多为$2$。它们构成一个维数为$3$的空间。
3. 两个群都是$0$。空间$\operatorname{Spec}\mathbb{Z}/12$由两个开点组成，可逆层在每个点的附近都是自由的。这就在整个空间上给出了一组基。第二个环是局部环。
4. $\mathcal{O}(3)$的截面$x_0^3, x_1^3$是$x_0, x_1$的拉回，转移函数$t$变成$t^3$。所以$f^\ast\mathcal{O}(1) = \mathcal{O}(3)$，而$f^\ast$是乘以$3$。
:::

::: answer chk:lbd-height-one
1. 我们有$\mathbb{Z} = \bigcap_p \mathbb{Z}_{(p)}$，因为一个最简分数属于所有这些环，当且仅当没有素数整除它的分母。数$1/5$属于所有这些环，唯独不属于$\mathbb{Z}_{(5)}$。
2. 环$\mathbb{Z}[x]$是正规的，素理想$(5, x)$的高是$2$。所以环$\mathbb{Z}[x]$是如此。
3. 仿射直线上的闭点余维为1。函数$1/t$在$t = 0$之外是正则的，但不能延拓。
4. $xy$在$A/yA$中的类不是$0$，因为$x \notin A$。$xy$与$x^2$、$x^3$、$y$和$xy$的乘积分别是$x^3 \cdot y$、$x^4 \cdot y$、$xy \cdot y$和$x^2y \cdot y$。它们全部属于$yA$。因此，这个类的消去理想是极大理想$(x^2, x^3, y, xy)$。
:::

::: answer chk:lbd-weil
1. 它是$2V_+(y) - V_+(x) - V_+(x - z)$，并且$2 - 1 - 1 = 0$。
2. 它是$V(x - 2) + V(x + 2) - V(2) - V(3)$。四个元素是$\mathbb{Z}[x]$的素元。
3. 直线的余维数是$2$，所以$\operatorname{Cl}(U) = \mathbb{Z}$。在第二种情况中，各分支的类是$1$和$2$，且$\operatorname{Cl}(U) = \mathbb{Z}/(1, 2) = 0$。
4. 这个函数$\ell^2/F$。它在$\mathbb{P}^2_k$上的除数是$2V_+(\ell) - V_+(F)$。
:::

::: answer chk:lbd-cartier
1. 设$t = x_1/x_0$，$s = 1/t$。方程在$U_0$上是$t - 1$，在$U_1$上是$s - 1$。在重叠部分$(t - 1)/(s - 1) = -t$上，它是一个单位。该层是$\mathcal{O}(1)$。
2. 它是$t^{-n}k[t]$。
3. 只有$x + y$。元素$x$和$y$是零因子，因为$xy = 0$。若$(x + y)g = 0$，则$g$在两条直线上都是$0$，而环是约化的，所以$g = 0$。
4. $Z(x_0)$是一条直线。$Z(x_0x_1^2)$是这条直线与双线$x_1^2 = 0$的并。它在每个满足$x_1 = 0$的点处都不约化。这也包括两条直线的交点：在那里取仿射坐标$a, b$，环是$k[a, b]/(ab^2)$，$ab$是幂零元，而不是$0$。
:::

::: answer chk:lbd-factorial
1. 取$M = V(v, w)$，由对称性有$\operatorname{div} v = 2M$，以及$\operatorname{div} w = L + M$。所以两边都是$2L + 2M$。
2. 该点是顶点。在其他点处，$L$由一个方程给出。张量积在顶点处的纤维维数是$2 \cdot 2 = 4$。所以它不是可逆层，尽管$2L$是卡特耶除子。$2L$的理想是$(u)$。张量积在坐标环中的像是$(u, w)^2 = u \cdot (u, v, w)$，在顶点处这比$(u)$小。
3. $\operatorname{Pic}(\mathbb{A}^n_k)$是$\operatorname{Cl}(\mathbb{A}^n_k) = 0$的子群。顶点的余维是$2$，所以$\operatorname{Cl}(X \setminus \{\text{vertex}\}) = \operatorname{Cl}(X) = \mathbb{Z}/2$。在顶点之外，局部环是正则的，因而是唯一分解整环。所以$\operatorname{Pic}$和$\operatorname{Cl}$在那里一致。也可以直接看出，因为$A_u = k[u, u^{-1}, w]$和$A_v = k[v, v^{-1}, w]$有唯一分解。
4. 极大理想$\mathfrak{m} = (t^2, t^3)$的$\mathfrak{m}/\mathfrak{m}^2$维数为$2$，所以它不是主理想。环$A$是整环，所以$t^2$和$t^3$不是零因子。环$A/t^2A$有基$1, t^3$，$A/t^3A$有基$1, t^2, t^4$。所以维数分别是$2$和$3$。
:::

::: answer chk:lbd-maps
1. 它是$(x_0 : x_1) \mapsto (x_0^2 : x_0x_1 : x_1^2)$，是到二次曲线$y_0y_2 = y_1^2$上的闭浸入。$y_0 - y_2$的拉回是$x_0^2 - x_1^2 = (x_0 - x_1)(x_0 + x_1)$。所以该除子是$(1 : 1) + (1 : -1)$。在特征$2$中，它是$2(1 : 1)$。
2. 对恒等映射取$(\mathcal{O}(1); x_0, \dots, x_n)$。对常值映射取$(\mathcal{O}_X; 1, 0, \dots, 0)$。
3. 条件是$\gcd(f, g) = 1$。两个映射完全相同，当且仅当$(f', g') = \pm(f, g)$，因为$\pm 1$是$\mathcal{O}$的自同构。
4. 一组基是$x_0x_1, x_0x_2, x_1x_2$。它们同时为零的地方，正是至少两个坐标为$0$的地方。所以基点就是这三个给定的点。
:::

::: answer chk:lbd-ample
1. 在仿射概形上，每个准凝聚层都是全局生成的。所以$\mathcal{O}_X$是丰沛的。它也是非常丰沛的：存在闭浸入$X \to \mathbb{A}^N_k = U_0 \subset \mathbb{P}^N_k$，且$\mathcal{O}(1)$在$U_0$上是平凡的。
2. 第一个论断是凝聚层$\mathcal{M}$的定义。对于$\mathcal{F} = \mathcal{O}_X$，当$n$足够大时，层$\mathcal{L}^n$是全局生成的。取一个$n$同时用于两者。则$\mathcal{M} \cong (\mathcal{L}^n \otimes \mathcal{M}) \otimes (\mathcal{L}^n)^{-1}$。
3. 它表明$X$是诺特环，且每个$B_i$关于$A$都有有限个生成元。若没有这一条件，则需要无穷多个截面$t_{ij}$。
4. 对所有$d$成立。该概形是一个点，所以$\mathcal{O}(d) \cong \mathcal{O}$。
:::

::: answer chk:lbd-blow-up
1. 第一个理想是$(p, pq) = (p)$，第三个是$(pq)$。这两个态射都经过爆破。第二个理想$(p, q^2)$在原点处不是主理想，因为$p$和$q^2$在$(p, q^2)/(p, q)(p, q^2)$中线性无关。
2. 理想$(x)$是幂零的，因此吹胀是空的。
3. 证明用到$T \setminus f^{-1}(Z)$，此时它是空集。对于$T = \operatorname{Spec} k$以及平面的原点，$E$的每个有理点都给出一个态射$g$，满足$b \circ g = f$。
4. 理想是$(t, t(t + 1)) = (t)$，所以$s = t + 1$。提升是$t \mapsto (x, s) = (t, t + 1)$。在$t = 0$处，它是$E$中的点$s = 1$，即切线$y = x$的方向。
:::

::: answer chk:lbd-computing
1. 该形式在$\mathbb{F}_2$上不可约，所以次数是$2$。函数$(x_0^2 + x_0x_1 + x_1^2)/x_0^2$以该点为零点，阶数为$1$，并在$(0 : 1)$处有阶数为$2$的极点。
2. 设 $P_{\pm} = (\pm 1, 0)$。则 $\operatorname{div} y = P + P_+ + P_- - 3Q$。至于 $x$，$\operatorname{div}(x - 1) = 2P_+ - 2Q$，因此第二个除数是 $2P_+ - 2P$。
3. $U$的环是$k[t_1, t_1^{-1}, \dots, t_n, t_n^{-1}]$，伴随$t_i = x_i/x_0$，其单位是常数乘以单项式。这些行是$\epsilon_i - \epsilon_0$，其中$i = 1, \dots, n$，而$\epsilon_0, \dots, \epsilon_n$是$\mathbb{Z}^{n + 1}$的标准基。商环是$\mathbb{Z}$，由坐标之和确定。
4. 各元素的最大公因数是$2$，行列式是$-8$。因此该群是$\mathbb{Z}/2 \oplus \mathbb{Z}/4$。
:::

## 练习题

::: solution exr:lbd-number
除子是$2(2) + (3) - (5) - (7)$。除子是$0$恰好是在$\pm 1$时，即$\mathbb{Z}$中的单位。
:::

::: solution exr:lbd-line-function
除数是 $(0 : 1) + (1 : 0) - 2(1 : -1)$。三个点在每一特征上均不同。次数是 $1 + 1 - 2 = 0$。
:::

::: solution exr:lbd-cubic
在$\deg : \operatorname{Cl}(\mathbb{P}^2_k) \cong \mathbb{Z}$下，类是$3$。如果$\ell_i$是$L_i$的方程，那么$\operatorname{div}(F/(\ell_1\ell_2\ell_3)) = C - L_1 - L_2 - L_3$。
:::

::: solution exr:lbd-two-lines
直线的类是$1$，由@prop:lbd-open可知，类群是$\mathbb{Z}/(1, 1) = 0$。一个单位$f$在$\mathbb{P}^2_k$上有除式$aL_1 + bL_2$，具有$a + b = 0$。所以$f$和$(\ell_1/\ell_2)^a$有相同的除式，它们的商是一个常数。单位是$c(\ell_1/\ell_2)^a$，具有$c \in k^\times$和$a \in \mathbb{Z}$。
:::

::: solution exr:lbd-square
1. 我们有$P^2 = (4, 2w, w^2)$和$w^2 = -4 + 2\sqrt{-5} = 2(-2 + \sqrt{-5})$。所以$P^2 = 2 \cdot (2, w, -2 + \sqrt{-5})$。第二个理想包含$w - (-2 + \sqrt{-5}) = 3$和$2$，所以它包含$1$。因此$P^2 = (2)$。
2. 我们有 $g^2 = w^2/4 = (-2 + \sqrt{-5})/2$。数 $v_2 = 2$ 是 $D(2)$ 上的单位。元素 $v_3 = -2 + \sqrt{-5}$ 是 $D(3)$ 上的单位，因为 $v_3 \cdot (-2 - \sqrt{-5}) = 9$。由 @prop:lbd-transition 可知，这再次意味着 $\widetilde{P} \otimes \widetilde{P}$ 是平凡的。
:::

::: solution exr:lbd-quadric-class
设$X$为乘积$F_1 = \{\infty\} \times \mathbb{P}^1_k$与$F_2 = \mathbb{P}^1_k \times \{\infty\}$。概形$X$被四个平面覆盖，并且是整的。$F_1 \cup F_2$的补集是平面$\operatorname{Spec} k[s, t]$。其类群是$0$，其单位是常数。由@prop:lbd-class-open得$\operatorname{Cl}(X) = \mathbb{Z}F_1 \oplus \mathbb{Z}F_2$。

对角线$\Delta$是平面上的$s = t$。函数$s - t$沿$F_1$有$1$阶极点：取$s' = 1/s$时它是$(1 - s't)/s'$，并且$1 - s't$不在$F_1$上处处消失。$F_2$也一样。所以$\operatorname{div}(s - t) = \Delta - F_1 - F_2$，并且$\Delta$的类是$(1, 1)$。
:::

::: solution exr:lbd-open-affine-space
由@prop:lbd-open可知，映射$\operatorname{Cl}(\mathbb{A}^n_k) = 0 \to \operatorname{Cl}(U)$是满射。由@thm:lbd-factorial可知，$\operatorname{Pic}(U)$是$\operatorname{Cl}(U)$的一个子群。对于闭子方案，该结论不成立。在$\mathbb{A}^3_k$中的二次锥的类群为$\mathbb{Z}/2$。

皮卡群也可能不同于$0$。设$\operatorname{char} k \neq 2$，$g = x^3 - x$。环$A = k[x, y]/(y^2 - g)$是维数为$1$的正规整环（@exr:mph-normal-double-cover），因此是戴德金整环。于是极大理想$(x, y)$是可逆的。假设$a + by$，其中$a, b \in k[x]$，并且它们生成它。那么$A/(a + by)$在$k$上的维数是$1$。这个维数是乘以$a + by$的行列式$a^2 - b^2g$的次数。但$a^2$的次数是偶数，而$b^2g$的次数是至少为$3$的奇数，或者是$0$。所以次数是偶数或至少为$3$，矛盾。
:::

::: solution exr:lbd-two-sections
$x_0^2$和$x_1^2$生成$\mathcal{O}(2)$，因为它们是$U_0$和$U_1$上的基。该态射是$(x_0 : x_1) \mapsto (x_0^2 : x_1^2)$，在$U_0$上它对应映射$t \mapsto t^2$。环$k[t]$在$k[t^2]$上整，所以$U_0 \to U_0$是满射。$U_1$也一样。像是$\mathbb{P}^1_k$。

$x_0^2$和$x_0x_1$在$(0 : 1)$处同时为零，因此不生成。在这个基点之外，它们给出$(x_0^2 : x_0x_1) = (x_0 : x_1)$。这是从$U_0$到$U_0$的包含。它延拓为$\mathbb{P}^1_k$的恒等映射，而该恒等映射属于另一族$(\mathcal{O}(1); x_0, x_1)$。对于$x_0x_1$和$x_1^2$，交换坐标。
:::

::: solution exr:lbd-segre
设$\mathcal{O}(1, 1) = p^\ast\mathcal{O}(1) \otimes q^\ast\mathcal{O}(1)$为乘积上的线丛。它的截面$x_iy_j$生成它，因为$x_iy_j$是$U_i \times U_j$上的基。塞格嵌入在那里由商式$(x_ky_l)/(x_iy_j)$给出。由@thm:lbd-maps，它是该族的态射，并且$\mathcal{O}(1)$的拉回是$\mathcal{O}(1, 1)$。同样，韦罗内塞嵌入是由$\mathcal{O}(d)$上所有次数为$d$的单项式给出的态射。所以$\mathcal{O}(1)$的拉回是$\mathcal{O}(d)$。

超平面$\sum_e c_ez_e = 0$的拉回是形式$\sum_e c_ex^e$的零概形。这个形式不是$0$，因为单项式线性无关。每个次数为$d$的形式$F \neq 0$都会出现。所以这些拉回都是类$d$的有效除子。
:::

::: solution exr:lbd-random-functions
1. 函数`Zeros`在`examples/G13/divisors`中按次数顺序用所有首一多项式去除一个多项式。因此它找到的每个除子都是不可约的。在$\infty$处的阶是$\deg g - \deg f$。测试`TestLine`把各点的阶乘以次数相加，并对所有点对得到$0$。
2. 在$\mathbb{F}_2$上，设$f/g = 1/(t^2 + t + 1)$。在一个次数为$2$的点处，阶是$-1$，在$\infty$处阶是$2$。它们的和是$1$。
3. 对于固定的$a \in \mathbb{F}_p$，从这些多项式的空间到$\mathbb{F}_p$的映射$f \mapsto f(a)$是线性的，并且是满射。所以所有$f$的$1/p$部分在$a$处为零。对$p$个元素$a$求和得到$1$。在测试中，不加多项式$0$，对$p = 2, 3, 5$的均值分别是$0.970$、$0.965$和$0.995$。
:::

::: solution exr:lbd-lean
在Mathlib中，序是`IsDiscreteValuationRing.addVal R`，一个取值于`ℕ∞`的加法赋值。第一个证明是库中的引理。

```lean
import Mathlib.RingTheory.DiscreteValuationRing.Basic

open IsDiscreteValuationRing

example {R : Type*} [CommRing R] [IsDomain R] [IsDiscreteValuationRing R]
    (a b : R) : addVal R (a * b) = addVal R a + addVal R b :=
  addVal_mul

example {R : Type*} [CommRing R] [IsDomain R] [IsDiscreteValuationRing R]
    {a b ϖ : R} (hϖ : Irreducible ϖ) (ha : a ≠ 0) (hb : b ≠ 0) :
    addVal R (a * b) = addVal R a + addVal R b := by
  obtain ⟨m, u, rfl⟩ := eq_unit_mul_pow_irreducible ha hϖ
  obtain ⟨n, v, rfl⟩ := eq_unit_mul_pow_irreducible hb hϖ
  have h : (u : R) * ϖ ^ m * (v * ϖ ^ n) = ((u * v : Rˣ) : R) * ϖ ^ (m + n) := by
    push_cast; ring
  rw [h, addVal_def' (u * v) hϖ, addVal_def' u hϖ, addVal_def' v hϖ]
  push_cast; rfl
```

第二个证明是纸上的证明：$a = u\varpi^m$和$b = v\varpi^n$得到$ab = uv\varpi^{m + n}$。如果$a$或$b$是$0$，则两边都是$\infty$。
:::

::: solution exr:lbd-cone-n
1. 在$A$中，我们可以用$w^n$代替$uv$。所以满足$i, c \geq 0$的元素$u^iw^c$和$v^iw^c$生成$A$。我们把每个满足$c \geq n$的$w^c$写成$(uv)^qw^r$，所以满足$0 \leq r < n$的元素$u^av^bw^r$生成$A$。它们的像是$s^{na + r}t^{nb + r}$。对于不同的$(a, b, r)$，这些单项式不同，因为$r$是$s$的指数模$n$的余数，然后$a$和$b$就确定了。所以这个映射是单射。像由满足$a \equiv b \pmod n$的单项式$s^at^b$的组合组成。
2. 给$s^at^b$在$\mathbb{Z}/n$中赋次数$a - b$。这使$k[s, t]$成为分次环，而$A$是它的次数为$0$的部分。设$f$在$A$的分式域中，且在$A$上整。那么$f$在$k[s, t]$上整，所以$f \in k[s, t]$。写$f = g/h$，其中$g, h \in A$，$h \neq 0$。对于$f$的部分$f_i$，方程$hf = g$给出$i \neq 0$时的$hf_i = 0$。所以$i \ne 0$时$f_i = 0$，并且$f \in A$。特征不起作用。
3. 环$A/(u, w)$是$k[v]$，所以$\mathfrak{p} = (u, w)$是素理想。它在$(u)$上极小，因为$w^n = uv$。所以$L = V(\mathfrak{p})$是素除子，并且它是$V(u)$中唯一的素除子。在$A_{\mathfrak{p}}$中，元素$v$是单位，并且$u = w^n/v$。所以$w$生成极大理想，即$v_L(w) = 1$和$v_L(u) = n$。因此$\operatorname{div} u = nL$，由对称性得$\operatorname{div} v = nM$。由$n\operatorname{div} w = \operatorname{div} u + \operatorname{div} v$得到$\operatorname{div} w = L + M$。

   在$D(w)$上，元素$u$是单位，因为它整除$w^n$，并且$v = w^n/u$。所以$A_w = k[u, u^{-1}, w, w^{-1}]$是唯一分解整环，其单位是$cu^aw^b$。由@prop:lbd-class-open，$\operatorname{Cl}(\operatorname{Spec} A)$是$\mathbb{Z}L \oplus \mathbb{Z}M$模$nL$和$L + M$。到$\mathbb{Z}/n$的同态$aL + bM \mapsto a - b$是满射。它的核由$nL$和$L + M$生成，因为$aL + bM = (a - b)L + b(L + M)$。所以该群是$\mathbb{Z}/n$。
:::

::: solution exr:lbd-ample-quadric
设$a, b \geq 0$。$x_0^a, x_1^a$与$y_0^b, y_1^b$的乘积生成$\mathcal{O}(a, b)$。反之，设$\mathcal{O}(a, b)$是全局生成的。它在有理点$x$处的闭子概形$\{x\} \times \mathbb{P}^1_k$上的限制是$\mathcal{O}(b)$，并且是全局生成的。所以$b \geq 0$，由对称性得$a \geq 0$。

设$a, b > 0$。韦罗内塞嵌入$\mathbb{P}^1_k \to \mathbb{P}^a_k$和$\mathbb{P}^1_k \to \mathbb{P}^b_k$给出乘积的闭浸入。接着作塞格嵌入。由@exr:lbd-segre，$\mathcal{O}(1)$在复合映射下的拉回是$\mathcal{O}(a, b)$。所以$\mathcal{O}(a, b)$相对于$k$是非常丰沛的，并且由@thm:lbd-ample是丰沛的。

设$\mathcal{O}(a, b)$是丰沛的。由@lem:lbd-ample-rules，到$\{x\} \times \mathbb{P}^1_k$的限制$\mathcal{O}(b)$是丰沛的。所以由@ex:lbd-ample-pn得$b > 0$，由对称性得$a > 0$。
:::

::: hint exr:lbd-cusp
常值层$k(t)$的两个子层之间的同构是乘以一个函数$f$。它在$\mathbb{P}^1_k$中除$t = 0$以外的点处必须满足什么，在$c$处又必须满足什么？对于第3部分，把$\mathcal{L}$嵌入$\nu_\ast\nu^\ast\mathcal{L}$，并使用单位上的同态$g \mapsto g'(0)/g(0)$。
:::

::: solution exr:lbd-cusp
1. 在$D_+(z)$上，环$C$是$k[x, y]/(y^2 - x^3) \cong k[t^2, t^3]$。在$D_+(y)$上，曲线是$z = x^3$，是一条坐标为$x = 1/t$的直线。点$C$中具有$y = 0$的点有$x = 0$，因此$D_+(y) \cap C = C \setminus \{c\}$，且$\nu$是其上的同构。环$\mathcal{O}_{C, c}$由具有$f/h$且满足$f, h \in k[t^2, t^3]$与$h(0) \neq 0$的元素构成。于是$f'(0) = h'(0) = 0$，故$(f/h)'(0) = 0$。反之，设$g = f/h$具有$f, h \in k[t]$，$h(0) = 1$和$g'(0) = 0$。将$f$和$h$乘以$1 - h'(0)t$。新的$h$没有一次项，新的$f = gh$也没有一次项。因此两者均属于$k[t^2, t^3]$。
2. 该方案$C$是整的，并且在$P_a$处是正则的。因此$P_a$是一个有效的卡特利尔除子，且$\nu^\ast\mathcal{O}_C(P_a) \cong \mathcal{O}_{\mathbb{P}^1}([a])$，其中$[a]$是点$t = a$的除子。同构$\mathcal{O}_C(P_a) \to \mathcal{O}_C(P_b)$是乘以某个$f \in k(t)^\times$的结果。在除$c$以外的点上，$f$在$\mathbb{P}^1_k$上的除子是点$a$减去点$b$，加上点$0$的倍数。在$c$处，两个层都是$\mathcal{O}_{C, c}$，因此$f$是$\mathcal{O}_{C, c}$的一个单位，且$0$不出现。所以对于$a \neq b$，有$f = \lambda(t - a)/(t - b)$，其中省略了一个含$\infty$的因子。于是得到$f'(0)/f(0) = -1/a + 1/b$，其中包含$1/\infty = 0$。这并非$0$对于$a \ne b$，这与$f \in \mathcal{O}_{C, c}$矛盾。

   兰兰的层$\mathcal{O}_C(P_a)$具有度数$1$。因此，度数是从$\operatorname{Pic}(C)$到$\mathbb{Z}$的同态。$\mathcal{O}_C(P_1) \otimes \mathcal{O}_C(P_\infty)^\vee$的类在其核中，且不是$0$。从$\mathbb{Z}$到$\mathbb{Z}$的同态是单射。所以$\operatorname{Pic}(C) \not\cong \mathbb{Z}$。这同样适用于$k = \mathbb{F}_2$。
3. 令$\mathcal{L}$的次数为$0$，并固定同构$\nu^\ast\mathcal{L} \cong \mathcal{O}_{\mathbb{P}^1}$。将单射$\mathcal{O}_C \to \nu_\ast\mathcal{O}_{\mathbb{P}^1}$与$\mathcal{L}$作张量积，得到嵌入$\mathcal{L}$到$\nu_\ast\nu^\ast\mathcal{L} \cong \nu_\ast\mathcal{O}_{\mathbb{P}^1}$的映射。在$c$之外它的像就是全部。在$c$处像为$g\mathcal{O}_{C, c}$，且$g$在$R$上生成模$R = k[t]_{(t)}$。因此$g$是$R$的一个单位，且在$\mathcal{O}_{C, c}$的单位元意义下唯一。另一个同构$\nu^\ast\mathcal{L} \cong \mathcal{O}$使$g$相差一个常数。反之，每个$g$的单位元$R$都给出这样一个层。单位元的乘积属于张量积。因此该次数的核是$R^\times/\mathcal{O}_{C, c}^\times$。由乘积求导法则，映射$g \mapsto g'(0)/g(0)$是$R^\times \to k$的同态。由$g = 1 + \beta t$可知它是满射，由第 1 部分可知其核为$\mathcal{O}_{C, c}^\times$。
:::

::: solution exr:lbd-point-ideal
1. 设$\mathfrak{m}$是$k[x, y]$的一个极大理想。它的高度为$2$。若$\mathfrak{m}$可逆，则$\mathfrak{m}$在$\mathfrak{m}$处的局部化中会生成一个主理想。由@thm:kpit-principal可知，其高度至多为$1$。
2. 该方案$\widetilde{X}$被两个平面所覆盖。因此它是整的且局部是拟素的，以及$\operatorname{Pic} = \operatorname{Cl}$。除子$E$是$\mathbb{P}^1_k$，它是整的。$E$的补集是不含原点的平面。其类群是$0$，其单位是常数。由@prop:lbd-class-open可知，该群是$\mathbb{Z}E$且无关系。
3. 设$C$由$f = f_m + f_{m + 1} + \cdots$给出，其形式为$f_i$，次数为$i$和$f_m \neq 0$，$m \geq 1$。在区域$y = sx$上，拉回为$x^m(f_m(1, s) + xf_{m + 1}(1, s) + \cdots)$，且$f_m(1, s) \neq 0$。因此$b^{-1}(C) = mE + C'$，且$C'$不包含$E$。条件为$m = 1$：$f$的线性部分不是$0$。这些是原点处正则的曲线。
:::

::: hint exr:lbd-constant-maps
哪些层$\mathcal{O}(d)$是可能的用于$\varphi^\ast\mathcal{O}(1)$？需要多少个方程来描述$\mathbb{P}^n_k$中的空集？
:::

::: solution exr:lbd-constant-maps
我们有 $\varphi^\ast\mathcal{O}(1) \cong \mathcal{O}(d)$ 对于某个 $d \in \mathbb{Z}$（@cor:lbd-pic-pn）。坐标的形式拉回是关于 $S = k[x_0, \dots, x_n]$ 的度数为 $d$ 的形式 $F_0, \dots, F_m$，且它们生成 $\mathcal{O}(d)$。因此 $d \geq 0$。

假设$d > 0$。$\mathbb{P}^n_k$中的任意一点都不是$F_i$的公共零点。由@lem:prj-radical可知，每个$x_j$的幂包含于$I = (F_0, \dots, F_m)$。由于$I \subseteq S_+ = (x_0, \dots, x_n)$，素理想$S_+$是$I$的极小扩张。由@thm:kpit-height知其高度不超过$m + 1 \leq n$。但其高度为$n + 1$，矛盾。

所以 $d = 0$，而 $F_i$ 是常数 $c_i$，并非全部 $0$。由 @thm:lbd-maps 知，$\varphi$ 是 $\mathbb{P}^n_k \to \operatorname{Spec} k$ 与有理点 $(c_0 : \dots : c_m)$ 的复合。
:::

::: solution exr:lbd-two-origins
1. 设$X = U_1 \cup U_2$以$U_i \cong \operatorname{Spec} k[t]$和$U_1 \cap U_2 = \operatorname{Spec} k[t, t^{-1}]$粘合而成。在每个$U_i$上，反演层是自由的，因为$k[t]$是主理想整环。因此它由一个单位$g_{12} = \lambda t^d$给出。在$U_1$和$U_2$上的单位是常数。由@prop:lbd-transition可知，同构类由$d$决定，每个$d$均出现，张量积叠加$d$。所以$\operatorname{Pic}(X) \cong \mathbb{Z}$。
2. 层 $\mathcal{O}_X(o_1)$ 在 $U_1$ 上有基 $e_1 = t^{-1}$，在 $U_2$ 上有基 $e_2 = 1$。所以 $e_2 = te_1$ 且 $d = 1$。同理，$\mathcal{O}_X(o_2)$ 在 $d = -1$ 上也有基。这与 $\operatorname{div} t = o_1 + o_2$ 一致。
3. 她af的$d$部分是$(s_1, s_2)$个多项式对，这些多项式具有$s_1 = t^ds_2$。对于$d > 0$每个$s_1$，在$o_1$处为零；对于$d < 0$每个$s_2$，在$o_2$处为零。因此只有$\mathcal{O}_X$是全局生成的。没有她af$\mathcal{L}$是拟 ample 的：设$\mathcal{L}$的数目为$d$，$\mathcal{F}$的数目为$e$。则$\mathcal{F} \otimes \mathcal{L}^n$的数目为$e + nd$。对于$e = 1$和$d = 0$，这永远不是$0$；而对于$d \ne 0$，它最多在$n$处为$0$。
:::

::: hint exr:lbd-claborn
第一部分和$\mathfrak{p} \in T$，取$x \in \mathfrak{p}^{-1}$与$x \notin A$的乘积。然后$x\mathfrak{p}$是$A$的一个理想。为什么它不包含于$\mathfrak{p}$？第二部分和$y \in J$，考虑所有$a \in A$满足$ay \in A$的理想。
:::

::: solution exr:lbd-claborn
第 1 至 3 部分只用到 A7。第 4 部分开头的陈述取自原始文献，我们不给出证明。

1. 设 $\mathfrak{p} \notin T$。则 $B \subseteq A_{\mathfrak{p}}$，所以 $\mathfrak{p}B \subseteq \mathfrak{p}A_{\mathfrak{p}}$不包含 $1$。设 $\mathfrak{p} \in T$。由于 $\mathfrak{p}^{-1} \neq A$，存在一个 $x \in \mathfrak{p}^{-1}$，使得 $x \notin A$。由唯一分解性，对所有 $\mathfrak{q} \neq \mathfrak{p}$有 $v_{\mathfrak{q}}(x) \geq 0$。因此 $x \in B$且 $v_{\mathfrak{p}}(x) = -1$。理想 $x\mathfrak{p}$在 $A$中不包含于 $\mathfrak{p}$，因为它包含一个具有 $v_{\mathfrak{p}} = 0$的元素。所以 $x\mathfrak{p} + \mathfrak{p} = A$，且存在 $1 = xa + a'$满足 $a, a' \in \mathfrak{p}$。这是 $\mathfrak{p}B$中的一个元素。
2. 令 $y \in J$，$\mathfrak{a} = \{a \in A : ay \in A\}$。这个理想是 $\mathfrak{p}^{-v_{\mathfrak{p}}(y)}$ 对满足 $v_{\mathfrak{p}}(y) < 0$ 的 $\mathfrak{p}$ 的乘积，而这些都含于 $T$。由第 1 部分，$\mathfrak{a}B = B$。于是 $1 = \sum a_ib_i$，其中 $a_i \in \mathfrak{a}$，$b_i \in B$；并且 $y = \sum (a_iy)b_i$，其中 $a_iy \in J \cap A$。因此 $J = (J \cap A)B$。

   每个理想$B$都由$A$中的一个 finitely generated 理想生成，且$B$是诺特环。它在$K$中是整闭的，因为它是一个离散赋值环的交集。设$Q$是$B$和$\mathfrak{p} = Q \cap A$中的一个非零素理想，则$Q = \mathfrak{p}B$。因此$\mathfrak{p} \neq 0$，且$\mathfrak{p}$在$A$中是极大的。由第1部分知$\mathfrak{p} \notin T$。反过来，设$\mathfrak{p} \notin T$。理想$\mathfrak{p}B$包含在一个极大理想$Q = \mathfrak{q}B$中，且满足$\mathfrak{q} = Q \cap A \supseteq \mathfrak{p}$。所以$\mathfrak{q} = \mathfrak{p}$，且$\mathfrak{p}B$是极大的。因此所有非零素理想都是极大的。由于$T$不包含所有的极大理想，故$B \neq K$。所以$B$是一个 Dedekind 域。
3. 规则$I \mapsto IB$是$A$的分数理想到$B$的分数理想的同态。它由第2部分及唯一分解性质是满射，并将主理想映射到主理想。因此$\operatorname{Cl}(A) \to \operatorname{Cl}(B)$有定义且是满射。$\mathfrak{p} \in T$的类映射到$0$。设$IB = xB$满足$x \in K^\times$，且$x^{-1}I = \prod \mathfrak{p}^{n_{\mathfrak{p}}}$。则$\prod_{\mathfrak{p} \notin T}(\mathfrak{p}B)^{n_{\mathfrak{p}}} = B$，所以$n_{\mathfrak{p}} = 0$对$\mathfrak{p} \notin T$成立。因此$[I]$在由$[\mathfrak{p}]$与$\mathfrak{p} \in T$生成的子群中。
4. 设$G$是一个阿贝尔群。对于$G = 0$取$\mathbb{Z}$。对于$G \ne 0$将$G \cong F/H$写成自由阿贝尔群$F$与子群$H \neq F$的直和。取$A$，其中$\operatorname{Cl}(A) \cong F$来自源。设$T$是其类属于$H \setminus \{0\}$的最大理想集合。它们的类都是$H$中的元素，除了$0$，因此生成$H$。一个不在$H$中的类包含一个极大理想，所以$T$不是所有极大理想的集合。由第3部分得$\operatorname{Cl}(B) \cong F/H \cong G$。

在@claborn1966中，域$A$来自克鲁尔域上无限多个变量的多项式环，该克鲁尔域具有自由类群。在那里对一组素元取局部化，使得所有其余非零素元都是极大理想，且类群不变。从$F$到$F/H$的过渡也见于原始资料，适用于克鲁尔域。
:::
