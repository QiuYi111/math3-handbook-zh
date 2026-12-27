---
title: 答案与解法
---

## 自我检测

::: answer chk:aff-opening
1. $100 = 2^2 \cdot 5^2$，所以零点是 $2$ 和 $5$，阶数均为 $2$。在 $3$ 处的值为 $1$，在 $7$ 处的值为 $2$。
2. $45/14 = 3^2 \cdot 5/(2 \cdot 7)$。在$3$处有一个$2$阶零点，在$5$处有一个$1$阶零点。极点在$2$和$7$处，阶数都是$1$。在$11$处有$45 = 1$和$14 = 3$，所以值是$1/3 = 4$。
3. 它们的差能被$30$整除。如果它们在所有素数处的值相同，则它们的差能被每个素数整除，因此能被$0$整除，这两个数相等。
:::

::: answer chk:aff-points
1. $x^4 - 4 = (x^2 - 2)(x^2 + 2)$，且两个因子在$\mathbb{Q}$上不可约。这些点是$(x^2 - 2)$，余域为$\mathbb{Q}(\sqrt{2})$，且是$(x^2 + 2)$，对应$\mathbb{Q}(\sqrt{-2})$。
2. 在$(2)$，但不在$(3)$，其中的值是$1$。值为$0$和$1$的元素分别是$4$和$10$。它们的差是幂零元素$6$。
3. 它的值是$x^2 + 1 \in k(x)$。它永远不会是$0$。
4. 在$2$上，这个多项式是$x - 1$，所以点是$(2, x - 1)$。在$3$上，它是$-1$，所以没有点。在$5$上，有$3 \cdot 2 = 1$，所以点是$(5, x - 2)$。
:::

::: answer chk:aff-structure-sheaf
1. 对于质因数恰好是$2$和$3$的数$n$，即$n = \pm 2^i3^j$，其中$i, j \ge 1$。因为$144 = 8 \cdot 18$，所以有$5/18 = 40/144 = 40/12^2$。
2. $\mathcal{O}_X(D(2)) = (\mathbb{Z}/12)_2 = \mathbb{Z}/3$，因为$2$在模$3$下是单位，在模$4$下是幂零的。同样地，$\mathcal{O}_X(D(3)) = \mathbb{Z}/4$也是如此。由@thm:rcrt-crt可知$\mathbb{Z}/12 \cong \mathbb{Z}/4 \times \mathbb{Z}/3$。这是由$D(2)$和$D(3)$构成的覆盖的层条件，其交集为空。
3. 如果$b$是公共值，则$a_1 = 4b$和$a_2 = 9b$。由$1 = 9 - 2 \cdot 4$得$b = a_2 - 2a_1$。
4. 关系@eq:aff-relation不成立：对任意$N \ge 1$，$1$都不是$2^N$的倍数。粘合陈述不成立：$1/2 \in \mathbb{Z}[1/2]$在唯一的重叠处与自身一致，但它不是整数。映射$\mathbb{Z} \to \mathbb{Z}[1/2]$仍是单射，但这只是因为$\mathbb{Z}$是整环。
:::

::: answer chk:aff-duality
1. 它们是同态$\mathbb{Z}[i] \to \mathbb{F}_5$。$i$的像是$x^2 + 1$的根，所以是$2$或$3$，因此有两个态射。在$\mathbb{F}_3$中没有根，所以不存在从$\operatorname{Spec}\mathbb{F}_3$出发的态射。
2. 同态$\mathbb{Z}[t, t^{-1}] \to \Gamma(X, \mathcal{O}_X)$由$t$的像给出，其可以是任一单位。因此，这些同态是$X$上的可逆函数。
3. 像是泛点$(0)$。它不是开集，因为$\operatorname{Spec}\mathbb{Z}$的每个非空开集只漏掉有限多个点。它不是闭集，因为它的闭包是整个空间。
4. 不对。在同态$\mathbb{Q} \to \mathbb{F}_2$中，单位元$2$的像是一个单位元，但$2 = 0$在$\mathbb{F}_2$中并非如此。由$\operatorname{Spec} 0 = \varnothing$可知，恰好存在一个。
:::

::: answer chk:aff-nilpotents
1. 理想越大，子概形越小。所以$\operatorname{Spec}\mathbb{Z}/2 \subseteq \operatorname{Spec}\mathbb{Z}/4 \subseteq \operatorname{Spec}\mathbb{Z}/12$和$\operatorname{Spec}\mathbb{Z}/2 \subseteq \operatorname{Spec}\mathbb{Z}/6 \subseteq \operatorname{Spec}\mathbb{Z}/12$。$(4)$和$(6)$互不包含。
2. 满足$F(0, y) = 0$和$F_x(0, 0) = 0$的元素。这些就是$(x^2, xy)$的元素。
3. 环是$k[x, y]/(x^2 + y^2 - 1, y - 1) = k[x]/(x^2)$。所以交是带水平方向的点$(0, 1)$。这在每种特征下都成立。
4. 对于$\mathbb{Z}/6$是，一阶的：理想是$(6)$，且$6^2 = 0$在$\mathbb{Z}/12$中。对于$\mathbb{Z}/4$否：理想$(4)$不是幂零的，因为$4^2 = 16 = 4$。此外，$\operatorname{Spec}\mathbb{Z}/4$只有一个点。
:::

::: answer chk:aff-gallery
1. $\operatorname{Spec}\mathbb{Z}/30$包含点$(2)$、$(3)$、$(5)$，且所有$8$子集都是开集。只有$0$是幂零元。环$k[x]/(x^2(x - 1))$是$k[\varepsilon] \times k$。其谱包含点$(x)$和$(x - 1)$，且所有$4$子集都是开集。幂零函数是$x(x - 1)$的倍数。它们在$(x - 1)$附近是$0$的，因此存在于$(x)$。
2. $V(xy)$的补集是$D(xy)$。由@prop:aff-basic-affine可知它是仿射的，其环为$k[x, y]_{xy} = k[x, x^{-1}, y, y^{-1}]$。
3. 环是$k[x]_x = k[x, x^{-1}]$，它比$k[x]$大。函数$1/x$在已去掉的那个点处有极点。
4. 是的。由于$1 = 3 - 2$，没有素数包含$2$和$3$。所以并集是整个空间$\operatorname{Spec}\mathbb{Z}[x]$。
:::

::: answer chk:aff-fibres
1. 环是$\mathbb{F}_p[x]/(x^2 - 2)$。在$2$上，它是$\mathbb{F}_2[x]/(x^2)$，一个二重点。在$3$上，数$2$不是平方数，环是$\mathbb{F}_9$，一个次数为$2$的点。在$7$上，我们有$3^2 = 2$，环是$\mathbb{F}_7 \times \mathbb{F}_7$，两个点。
2. 这个环是$k[x, y]/(xy - c)$。对于$c \ne 0$，它是$k[x, x^{-1}]$，是一个整环。对于$c = 0$，它不是，因为$xy = 0$。
3. 环是 $\mathbb{F}_2$、$\mathbb{F}_3$、$0$ 和 $0$。所以过 $5$ 和 过 $(0)$ 的纤维是空的。维度 $1, 1, 0, 0$ 并不全相等，因此 $\mathbb{Z}/12$ 不是自由的，由 @prop:aff-fibre-degree 可知。
4. 纤维都是空集当且仅当$\operatorname{Spec} B$为空，这意味着$B = 0$。
:::

::: answer chk:aff-computing
1. 这里 $a_1f_2 - a_2f_1 = 3 - 2 = 1$，且 $f_1f_2 = 6 = 0$ 在 $\mathbb{Z}/6$中。所以 $N = 1$。一个关系是 $1 \cdot 2^2 + 5 \cdot 3^2 = 49 = 1$。所以 $b = 1 \cdot 1 \cdot 2 + 5 \cdot 1 \cdot 3 = 17 = 5$。验证：$5 \cdot 2 = 1$在 $\mathbb{Z}/3$中，且 $5 \cdot 3 = 1$在 $\mathbb{Z}/2$中。
2. 数$4$和$6$有公因数$2$，所以$D(4)$和$D(6)$不覆盖点$(2)$。分数$2/4 = 3/6$相等，但都不是整数。
3. 在$2$上：点$(2, x)$，次数为$1$，重数为$2$。在$3$上：点$(3, x^2 - 2)$，次数为$2$，重数为$1$。在$7$上：点$(7, x - 3)$和$(7, x - 4)$，次数都是$1$，重数都是$1$。
4. 这个环是 $\mathbb{Z}/(3^2 + 1) = \mathbb{Z}/10 \cong \mathbb{Z}/2 \times \mathbb{Z}/5$。这些曲线在 $2$ 和 $5$ 处相交。
:::

## 练习题

::: solution exr:aff-eighty-four
1. $84 = 2^2 \cdot 3 \cdot 7$。零点是$2$，阶为$2$；还有$3$和$7$，阶为$1$。在$5$、$11$、$13$处的值分别是$4$、$7$、$6$。在$(0)$处的值是$84 \in \mathbb{Q}$。
2. 这个数是$n = 2^a3^b7^c$加上$a, b, c \ge 1$，所以它是$42$的倍数。倍数$42$和$84$在$5$处的值分别是$2$和$4$。下一个数是$126 = 2 \cdot 3^2 \cdot 7$，其值为$1$。因此$n = 126$。
:::

::: solution exr:aff-real-points
1. 在$\mathbb{R}$上，我们有$f = (x - 1)(x + 1)(x^2 + 1)$。零点是$(x - 1)$和$(x + 1)$，剩余域为$\mathbb{R}$；以及$(x^2 + 1)$，剩余域为$\mathbb{R}[x]/(x^2 + 1) \cong \mathbb{C}$。在$\mathbb{C}$上有四个零点，即点$(x - a)$，其中$a = 1, -1, i, -i$，剩余域都是$\mathbb{C}$。
2. 在这一点处$x^2 = -x - 1$，所以$x^3 = -x^2 - x = 1$。值是$1$，尽管$x$的值不是$1$。$x$的类是$1$在$\mathbb{C}$中的三次方根。
3. 把$f = c \prod_i g_i^{m_i}$写成互不相同的首一不可约因式 $g_i$。满足$\operatorname{ord}_x(f) \ne 0$的闭点是$(g_i)$，满足$\operatorname{ord} = m_i$和$[\kappa : \mathbb{R}] = \deg g_i$。其和为$\sum_i m_i\deg g_i = \deg f$。
:::

::: solution exr:aff-z12-open-sets
当$f$是奇数时，点$(2)$在$D(f)$中；当$3$不整除$f$时，点$(3)$在$D(f)$中。

| $U$ | 元素 $f$ | 在 $U$ 上的函数 |
| --- | --- | --- |
| $\varnothing$ | $0, 6$ | $0$ |
| $\{ (3) \}$ | $2, 4, 8, 10$ | $\mathbb{Z}/3$ |
| $\{ (2) \}$ | $3, 9$ | $\mathbb{Z}/4$ |
| 全空间 | $1, 5, 7, 11$ | $\mathbb{Z}/12$ |（原样保留）

这里 $(\mathbb{Z}/12)_4 = \mathbb{Z}/3$ 和 $(\mathbb{Z}/12)_9 = \mathbb{Z}/4$。幂等元是 $0, 4, 9, 1$，每一个开集对应一个，正如 @prop:prsp-idempotents 所说，因为每个开集也是闭集。
:::

::: solution exr:aff-value-fraction
1. 在$(x - 2)$处，值是$5/2$。在$(x^2 - 2)$处，有$x^2 = 2$和$1/x = x/2$在$\mathbb{Q}[x]/(x^2 - 2)$中，所以值是$3x/2$；若记$x$的类为$\sqrt{2}$，则值是$\frac{3}{2}\sqrt{2}$。
2. 当$x^2 + 1 \in \mathfrak{p}$时，值是$0$，所以只在点$(x^2 + 1)$处，其剩余域为$\mathbb{Q}(i)$。当$s - 2 = (x - 1)^2/x$的值是$0$时，值是$2$，所以只在$(x - 1)$处。在一般点处，值就是$s$本身，它既不是$0$也不是$2$。
:::

::: solution exr:aff-empty-basic
1. 由@thm:prsp-nilradical可知，一个元素是幂零元，当且仅当它在所有点上的值都是$0$。对$f$来说，这意味着$D(f)$是空集。现在看$fs$。在$D(f)$外的点上，它的值是$0$，因为$f$。在点$x \in D(f)$处，有$f(x) \ne 0$，所以$(fs)(x) = 0$当且仅当$s(x) = 0$。因此$fs$是幂零元，当且仅当$s$在$D(f)$上的值是$0$。
2. 这个函数是$s/1 \in A_f$。当$f$的某次幂消去$s$时，分数$s/1$恰好是$0$。
3. 理想$(x^2, xy^3)$外的单项式$x^iy^j$构成一组基。所以$y^2x \ne 0$且$y^3x = 0$，最小的$n$是$3$。因此$x$在$D(y)$上是$0$。该空间是直线$V(x)$，以$y$为坐标。在原点处，即$D(y)$外唯一的点，$x$的芽（germ）不是$0$：元素$s \notin (x, y)$有常数项$c \ne 0$，且$sx = cx + \dots \ne 0$。所以$x$是$0$，恰好当在$D(y)$上时。
:::

::: solution exr:aff-product
1. 设$R = A \times B$，$e = (1, 0)$，$e' = (0, 1)$。则$e + e' = 1$且$ee' = 0$，所以$\operatorname{Spec} R$是开集$D(e)$和$D(e')$的不交并。在同态$R \to A$中，$e$的像是$1$，因此得到$R_e \to A$。这是满射。若$(a, b)/e^n$映到$0$，则$a = 0$且$e(a, b) = 0$，所以该分数是$0$。从而$R_e \cong A$，由@prop:aff-basic-affine知$D(e)$同构于$\operatorname{Spec} A$。同样地，$D(e') \cong \operatorname{Spec} B$。对有限积用归纳法。空积是零环，其谱为空。
2. 设$R = \prod_{i \in I} A_i$，其中$I$无限；设$e_i$是$i$处的元素为$1$、其余位置上为$0$的元素。和第一部分一样，$D(e_i)$是$\operatorname{Spec} A_i$。只有有限个非零项的元素构成一个理想，它不是$R$，因为$1$不在其中。所以它含在一个极大理想$\mathfrak{m}$中。所有$e_i$都在$\mathfrak{m}$中，所以点$\mathfrak{m}$不在任何集合$D(e_i)$中。
:::

::: solution exr:aff-injective
1. 若$f^\flat$是单射，则它在全局函数上的映射$\varphi$也是单射。反之，设$\varphi$是单射，并设$a \in A$。在$D(a)$上的映射$f^\flat$是$A_a \to B_{\varphi(a)}$。若$c/a^n$映到$0$，则对某个$m$有$\varphi(a)^m\varphi(c) = 0$。所以$\varphi(a^mc) = 0$且$a^mc = 0$，且$c/a^n = 0$。设$s$是任意开集$U$上的截面，且$f^\flat(s) = 0$。则$s$在每个$D(a) \subseteq U$上是$0$，所以$s = 0$。
2. 假设$D(a)$不与像相交。则$f^{-1}(D(a)) = D(\varphi(a))$为空，且$\varphi(a)$是幂零元。由于$\varphi$是单射，$a$是幂零元，且$D(a)$为空。因此像稠密。逆命题不成立。商映射$k[\varepsilon] \to k$是同胚，但不是单射。（若$A$是约化的，则逆命题成立：对$a \in \ker\varphi$，集合$D(a)$不与像相交，所以它是空集，且$a = 0$。）
:::

::: solution exr:aff-contact
1. 当$y = x^2$时，环是$k[x]/(x^3 - x^2) = k[x]/(x^2(x - 1)) \cong k[x]/(x^2) \times k$。原点是点$x = 0$，其局部环是$k[x]/(x^2)$。它有理想$0 \subset (x) \subset (1)$，所以长度是$2$。另一个点是$(1, 1)$，其局部环是$k$。
2. 当$y = F(x)$时，环是$k[x]/(F - G)$。把$F - G = x^mH$写成$H(0) \ne 0$且$m \ge 1$。则$x = 0$处的局部环是$k[x]_{(x)}/(x^mH) = k[x]/(x^m)$，因为$H$是$k[x]_{(x)}$中的单位。它的长度是$m$，即$F - G$在$0$处零点的阶。
:::

::: solution exr:aff-reducible-curve
我们有$4x - 2 = 2(2x - 1)$。在$\mathbb{Z}[x]$中的理想$(2)$和$(2x - 1)$的和是$(1)$，因为$1 = x \cdot 2 - (2x - 1)$。所以它们的交等于它们的积，由@thm:rcrt-crt可知
$$ B \cong \mathbb{Z}[x]/(2) \times \mathbb{Z}[x]/(2x - 1) \cong \mathbb{F}_2[x] \times \mathbb{Z}[1/2] . $$
由@exr:aff-product可知，谱是两个部分的不交并。第一部分是$2$上的整个纤维：点$(2)$和$(2, g)$，其中$\bar g \in \mathbb{F}_2[x]$不可约。第二部分是曲线$V(2x - 1)$：对每个奇素数$p$，有点$(2x - 1)$和$(p, 2x - 1)$。幂等元$e = 2x$在$\mathbb{F}_2[x]$中是$0$，在$\mathbb{Z}[1/2]$中是$1$。验证：$e^2 - e = 2x(2x - 1) = x(4x - 2) = 0$在$B$中。
:::

::: solution exr:aff-infinite-cover
1. 关系$1 = \sum_i c_if_i$只有有限项，所以存在有限的$J \subseteq I$，使得$j \in J$中的$f_j$生成单位理想。若$m \in M$在所有$M_{f_i}$中映到$0$，则由$J$的定理得$m = 0$。现在设$(m_i)_{i \in I}$在所有$M_{f_if_{i'}}$中映到$0$。$J$的定理给出$m \in M$，使得对所有的$j \in J$，$m/1 = m_j$在$M_{f_j}$中。令$i \in I$。我们要证明$n = m/1 - m_i$在$M_{f_i}$中是$0$。对$j \in J$，$n$在$M_{f_if_j}$中的像是$m_j$和$m_i$的像之差，这个差是$0$。所以$n$在所有$j \in J$的$(M_{f_i})_{f_j}$中映到$0$。对模$M_{f_i}$和族$J$用单射性，得到$n = 0$。
2. 对$M = k[x]/(x)$有$M_x = 0$，所以$M \to M_x$不是单射。对$M = k[x]$，第二个映射$M_x \to M_{x^2}$是两个相等映射之差，所以是$0$，其核为$k[x, x^{-1}]$。第一个映射的像是$k[x]$。所以这个序列在中间不精确。
:::

::: solution exr:aff-punctured-ring
1. 设$U$上的函数是一对$g \in A[x, y]_x$和$h \in A[x, y]_y$，它们在$A[x, y]_{xy}$中具有相同的像。环$A[x, y]_{xy}$是自由$A$-模，其基为$x^iy^j$、$i, j \in \mathbb{Z}$。元素$x$和$y$在$A[x, y]$中都不是零因子，因此两个环$A[x, y]_x$和$A[x, y]_y$都是子环。前者由满足$j \ge 0$的单项式张成，后者由满足$i \ge 0$的单项式张成。同时属于两者的元素只包含满足$i, j \ge 0$的单项式，因为它在这个基下的坐标是唯一的。所以$g = h \in A[x, y]$。该限制映射是单射，因为$A[x, y] \to A[x, y]_{xy}$是单射。
2. 这只在$A = 0$时成立。若$U$是仿射的，则包含映射$U \to X$是仿射概形之间的态射，且在整体函数上是同构。因此它是同构（@cor:aff-duality），且$V(x, y) = X \setminus U$为空。但$V(x, y)$同胚于$A[x, y]/(x, y) = A$的谱。所以$A = 0$。当$A = 0$时，集合$U$为空，且它是仿射的。
:::

::: solution exr:aff-quasi-compact
1. 集合$U$是基本开集的并。若$U$是拟紧的，则有限多个就够了。反过来，每个$D(f)$都是拟紧的（@exr:prsp-basic-open），而拟紧集的有限并仍是拟紧的。$D(f_1) \cup \dots \cup D(f_n)$的补集是$V(f_1, \dots, f_n)$，这就给出了最后的等价。
2. 设序列$e_n$只在第$n$项处取$1$。理想$I$由所有$e_n$生成，因此$U = \bigcup_n D(e_n)$。如@exr:aff-product中所述，$D(e_n) = \operatorname{Spec}\mathbb{F}_2$是一个点，且当$n \ne m$时$D(e_n) \cap D(e_m) = D(0) = \varnothing$。所以$U$是一个无限集，其中每个点都是开集。由这些点构成的覆盖没有有限子覆盖。
3. 由层条件，$U$上的函数是一族分别在互不相交的集合$D(e_n)$上的函数，即一族元素$a_n \in A_{e_n} = \mathbb{F}_2$。因此$\Gamma(U, \mathcal{O}) = \prod_n \mathbb{F}_2 = A$，且$a \in A$在$D(e_n)$上的限制就是$a_n$。
:::

::: solution exr:aff-ultrafilters
1. $A$中的每个元素都是恰好一个$P$对应的$1_P$。我们有$1_P1_Q = 1_{P \cap Q}$和$1_P + 1_Q = 1_{P \triangle Q}$，其中$P \triangle Q$是恰属于$P$与$Q$之一的元素构成的集合。

   设$\mathfrak{p}$是素数，且$F = \{ P : 1_P \notin \mathfrak{p} \}$。若$P, Q \in F$，则$1_P1_Q \notin \mathfrak{p}$，所以$P \cap Q \in F$。若$P \in F$且$P \subseteq Q$，则$1_P = 1_P1_Q \notin \mathfrak{p}$，所以$1_Q \notin \mathfrak{p}$和$Q \in F$。对于$P' = \mathbb{N} \setminus P$，我们有$1_P1_{P'} = 0 \in \mathfrak{p}$和$1_P + 1_{P'} = 1 \notin \mathfrak{p}$。所以两个元素中恰好有一个属于$\mathfrak{p}$。因此$F$是超滤子。

   反过来，设$F$是超滤子，且$\mathfrak{p} = \{ 1_P : P \notin F \}$。$\mathbb{N}$与$\varnothing$中必有一个属于$F$，所以由超滤子的第二条性质得$\mathbb{N} \in F$，且$\varnothing \notin F$。因此$0 \in \mathfrak{p}$和$1 \notin \mathfrak{p}$。若$P, Q \notin F$，则它们的补集属于$F$，所以$P \cup Q$的补集属于$F$，从而$P \cup Q \notin F$。于是较小的集合$P \triangle Q$不属于$F$。若$P \notin F$，则对所有$Q$都有$P \cap Q \notin F$。所以$\mathfrak{p}$是理想。若$P, Q \in F$，则$P \cap Q \in F$，所以$\mathfrak{p}$是素理想。这两个构造互为逆构造。
2. $D(1_P)$中的超滤子正是包含$P$的那些。对于$n \in \mathbb{N}$，在$n$处的取值映射$A \to \mathbb{F}_2$的核是素理想，且它属于由所有包含$n$的集合构成的超滤子。满足$\{ n \} \in F$的超滤子$F$就是这个：对满足$n \notin P$的$P$，$P$的补集包含$\{ n \}$，所以它在$F$中。满足$P$为有限的函数$1_P$构成一个理想，它不包含$1$。包含这个理想的极大理想给出一个不含有限集合的超滤子，而这个超滤子不属于任何$n$。
:::

::: solution exr:aff-unit-counit
1. 单位$u_X$属于$\Gamma(X, \mathcal{O}_X)$的恒等态射。由@eq:aff-point-map可知，它把$x$送到由所有满足$s(x) = 0$的整体函数$s$构成的素理想。余单位是反向范畴中从$\Gamma(\operatorname{Spec} A, \mathcal{O})$到$A$的态射，即同态$A \to \Gamma(\operatorname{Spec} A, \mathcal{O})$。它属于$\operatorname{Spec} A$的恒等态射，所以它就是@thm:aff-structure-sheaf中的等同，是一个同构。

   对于第一条恒等式，余单位与$u_X^\flat$的复合$\Gamma(X) \to \Gamma(\operatorname{Spec}\Gamma(X)) \to \Gamma(X)$由$u_X$的定义就是恒等态射。对于第二条，$u_{\operatorname{Spec} A} : \operatorname{Spec} A \to \operatorname{Spec}\Gamma(\operatorname{Spec} A)$与余单位所诱导的谱的态射$A \to \Gamma(\operatorname{Spec} A)$的复合是态射$\operatorname{Spec} A \to \operatorname{Spec} A$。它在整体函数上是$A$的恒等映射。由@cor:aff-duality可知它就是恒等态射。
2. 这里$\Gamma(X, \mathcal{O}_X)$是所有函数$\mathbb{N} \to \mathbb{F}_2$构成的环$A$，而$u_X$把$n$送到在$n$处取值的核。由@exr:aff-ultrafilters可知，这是唯一使$\{ n \}$属于该超滤子的点，所以它是开集$D(1_{\{ n \}})$。因此$u_X$把$X$的每个子集都送到开集，所以它是开映射。它是单射但不是满射。它是到@exr:aff-quasi-compact的开集$U$上的同构。
:::

::: solution exr:aff-hausdorff
1. 在豪斯多夫空间中，每个点都是闭点，而$\operatorname{Spec} A$的闭点正是极大理想。因此每个素理想都是极大理想。反过来，设每个素理想都是极大理想。幂零根$\mathfrak{n}$包含在所有素理想中，所以$\operatorname{Spec} A/\mathfrak{n} \to \operatorname{Spec} A$是同胚（@prop:prsp-functorial），并且可以假设$A$是约化环。设$\mathfrak{p} \ne \mathfrak{q}$是不同的素理想。由于$\mathfrak{p}$是极大理想，它不包含于$\mathfrak{q}$，于是存在$f \in \mathfrak{p}$满足$f \notin \mathfrak{q}$。由@exr:prsp-reduced-dim-zero可知，开集$D(f)$也是闭集。所以$D(f)$及其补集是互不相交的开集，分别包含$\mathfrak{q}$和$\mathfrak{p}$。
2. 设$\mathfrak{p}$是素理想。$A_{\mathfrak{p}}$的素理想就是$A$中包含于$\mathfrak{p}$的素理想，所以$\mathfrak{p}A_{\mathfrak{p}}$是唯一的。由@thm:prsp-nilradical可知，它的所有元素都是幂零的。但约化环的局部化仍是约化的：若$(a/s)^n = 0$，则对某个$t \notin \mathfrak{p}$有$ta^n = 0$，所以$(ta)^n = 0$，$ta = 0$，且$a/s = 0$。因此$\mathfrak{p}A_{\mathfrak{p}} = 0$，从而$A_{\mathfrak{p}}$是域。

   环$A$不必是域的乘积。取由$\mathbb{F}_2$中从某一项起为常数的序列构成的环$A$。它是约化的。每个元素都满足$a^2 = a$，所以每个商$A/\mathfrak{p}$都是整环，且对所有$a$有$a(a - 1) = 0$。这就是$\mathbb{F}_2$，而且所有素理想都是极大理想。若$A$是若干个域的乘积，则该乘积必为无限乘积，因为有限个域的乘积只有有限多个幂等元，而$A$有无穷多个幂等元。无限个域的乘积是不可数的，但$A$是可数的。
:::

::: solution exr:aff-finite-space
我们对点的个数作归纳，证明存在$\mathbb{Q}$-代数$A$使得$\operatorname{Spec} A \cong X$。当$X = \varnothing$时，取$A = 0$。

*点 $w$.* 设 $X$非空。对 $x, y \in X$，若 $x \le y$在 $x$的闭包中，则记为 $y$。这是一个偏序关系，因为 $X$是 $T_0$空间。设 $w$是最小元。没有其他点的 $w$在其闭包中。因此 $X' = X \setminus \{ w \}$是其各点闭包的并集，而这些点的闭包是有限个闭集。故 $X'$是闭集，$\{ w \}$是开集。由归纳法可知存在一个 $\mathbb{Q}$-代数 $C$和一个同胚映射 $X' \cong \operatorname{Spec} C$。设 $F$为 $w$的闭包去掉点 $w$。这是 $X'$的一个闭子集，因此 $F = V(J)$成立，对应于 $J = \bigcap_{\mathfrak{p} \in F}\mathfrak{p}$的理想在 $C$中。设 $\mathfrak{p}_1, \dots, \mathfrak{p}_r$为 $F$的最小元。则 $J = \mathfrak{p}_1 \cap \dots \cap \mathfrak{p}_r$，且 $C/J$是各个域 $\kappa(\mathfrak{p}_i)$乘积的子环。

一个具有有限多个极大理想的域。存在一个域$E$，它包含每个$\kappa(\mathfrak{p}_i)$的一个副本。为此，取$\kappa(\mathfrak{p}_i)$关于$\mathbb{Q}$的张量积，该张量积不是$0$，再除以一个极大理想。于是得到一个同态$\delta : C \to E^r$，其核为$J$。设$a_1, \dots, a_r \in \mathbb{Q}$是互不相同的数，令$B \subseteq E(t)$为所有分数$g/h$构成的环，其中对所有$i$都有$g, h \in E[t]$、$h \ne 0$和$h(a_i) \ne 0$。通过插值，评价值$\operatorname{ev} : B \to E^r$、$b \mapsto (b(a_1), \dots, b(a_r))$是满射的。令$I$为其核。环$B$是主理想整环$E[t]$的局部化。因此它的素理想是$(0)$以及$(t - a_i)$。对于$r = 0$，这意味着$B = E(t)$和$I = B$。

*环。* 设
$$ A = \{ (c, b) \in C \times B : \delta(c) = \operatorname{ev}(b) \} . $$
这是一个$\mathbb{Q}$-代数。投影$A \to C$是满射，因为$\operatorname{ev}$是满射，其核为$I_1 = 0 \times I$。投影$A \to B$的核为$J_1 = J \times 0$，像是$D = \{ b \in B : \operatorname{ev}(b) \in \delta(C) \}$，这是一个包含$I$的整环。由于$I_1J_1 = 0$，$A$的每个素理想都包含$I_1$或$J_1$。所以$\operatorname{Spec} A$是两个闭集的并，
$$ \operatorname{Spec} A = V(I_1) \cup V(J_1) , \qquad V(I_1) \cong \operatorname{Spec} C \cong X' , \qquad V(J_1) \cong \operatorname{Spec} D . $$

*$D$的素理想。* 包含$I$的素理想就是$D/I \cong \delta(C) \cong C/J$的素理想，它们组成集合$F$。设$\mathfrak{q}$是$D$的一个素理想，它不包含$I$，并设$f \in I \setminus \mathfrak{q}$。则$D_f = B_f$，因为$b/f^n = bf/f^{n + 1}$且$bf \in I \subseteq D$。由于$f \ne 0$属于所有理想$(t - a_i)$，$B_f$的唯一素理想是$(0)$。所以$\mathfrak{q} = (0)$。反过来，$(0)$不包含$I$，因为$I \ne 0$：当$r \ge 1$时，各$t - a_i$的乘积属于$I$；当$r = 0$时，有$I = B \ne 0$。所以$\operatorname{Spec} D = F \cup \{ (0) \}$，而$(0)$的闭包是$\operatorname{Spec} D$的全部。

*空间。* 交集$V(I_1) \cap V(J_1) = V(I_1 + J_1)$属于环$A/(I_1 + J_1) \cong C/J$。所以它是集合$F$，既在$\operatorname{Spec} C$中，也在$\operatorname{Spec} D$中。把$w$映到$\operatorname{Spec} D$中的点$(0)$，把$X'$映到$V(I_1)$。这是一个双射$X \to \operatorname{Spec} A$。$\operatorname{Spec} A$的子集是闭集，当且仅当它与$V(I_1)$和$V(J_1)$的交都是闭集。$X$的子集是闭集，当且仅当它与$X'$的交以及与$w$的闭包$F \cup \{ w \}$的交都是闭集。在$X'$和$V(I_1)$上，闭集因$C$的选择而相互对应。在$F \cup \{ w \}$上，闭集只有整个集合和$F$的闭子集，$\operatorname{Spec} D$也一样。所以这个双射是同胚。
:::

::: solution exr:aff-five-fractions
电话在测试`TestGlueFiveIntegers`、`TestGlueFivePolynomials`和`TestGlueFivePoints`中。

1. 结果是$b = 17$，且$N = 0$。有一个关系可以手算检验：$1155 - 770 - 2 \cdot 462 + 330 + 210 = 1$。它给出$19635 - 13090 - 2 \cdot 7854 + 5610 + 3570 = 17$。每个分数都不能少。分母是$2310/p$（$p = 2, 3, 5, 7, 11$），其中四个有公共的质因数。所以这四个集合不能覆盖$\operatorname{Spec}\mathbb{Z}$，程序会报告这一点。
2. 两个结果都是$g = 5x^3 + x^2 + 3$，且$N = 0$。在直线上，这些分数$gf_i/f_i$都等于$g$。在闭子概形上（它有五个点$0, \dots, 4$），开集$D(f_i)$就是单个点$x = i$，分数$v_if_i/f_i$在那里是常数$v_i$。数值$v_i$就是这五个值：$g(0) = 3$、$g(1) = 9 = 2$、$g(2) = 47 = 5$、$g(3) = 147 = 0$和$g(4) = 339 = 3$。次数不超过$4$且取这五个值的多项式只有一个。所以粘合就是插值；带常数$c_i = 1/f_i(i)$的和$\sum_i c_if_iv_i$就是拉格朗日公式。
3. 结果是$b = 22313$，且$N = 0$。集合$D(f_i)$是整除$q_i$的素数的那个点，它的环是$\mathbb{Z}/q_i$。所以$b$满足$b \equiv 1 \pmod 8$、$b \equiv 2 \pmod 9$、$b \equiv 3 \pmod 5$、$b \equiv 4 \pmod 7$和$b \equiv 5 \pmod{11}$，并且它是从$0$到$27719$之间的唯一解。
:::

::: solution exr:aff-lean
一个点$x$在$D(fg)$中当且仅当$fg \notin \mathfrak{p}_x$。若$f \in \mathfrak{p}_x$或$g \in \mathfrak{p}_x$，则$fg \in \mathfrak{p}_x$，因为$\mathfrak{p}_x$是理想。若$fg \in \mathfrak{p}_x$，则$f \in \mathfrak{p}_x$或$g \in \mathfrak{p}_x$，因为它是一个素理想。

```lean
import Mathlib.RingTheory.Spectrum.Prime.Topology

open PrimeSpectrum in
example (R : Type*) [CommRing R] (f g : R) :
    basicOpen (f * g) = basicOpen f ⊓ basicOpen g := by
  ext x
  constructor
  · intro h
    exact ⟨fun hf => h (x.asIdeal.mul_mem_right g hf),
      fun hg => h (x.asIdeal.mul_mem_left f hg)⟩
  · rintro ⟨hf, hg⟩ h
    exact (x.isPrime.mem_or_mem h).elim hf hg
```
:::
