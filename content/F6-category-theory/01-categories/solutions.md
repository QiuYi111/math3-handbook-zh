---
title: 答案与解法
---

## 自我检测

::: answer chk:cat-opening
1. $\varphi(ab) = \varphi(a)\varphi(b) = (1\,2)(1\,2\,3)$。像 A3 中那样从右往左乘，得到$1 \mapsto 2 \mapsto 1$、$2 \mapsto 3 \mapsto 3$和$3 \mapsto 1 \mapsto 2$，所以$\varphi(ab) = (2\,3)$。
2. $\Phi(x^3 + 2x) = 27 + 6 = 33 = 5$在$\mathbb{Z}/7$中。
3. $2 \vee 3 = 6$，以及$c$与$2 \le c$和$3 \le c$是$6$和$12$。两者都满足$6 \le c$。
:::

::: answer chk:cat-definition
1. $\mathbb{Z}/3$的恒等映射。它是一个同态，因为它将$a + b$映射为$a + b$。
2. 当且仅当$g \circ f = 1_X$。
3. 不。它们有相同的值，但其目标$\{0\}$和$\{0, 1\}$不同，因此是不同的态射。
:::

::: answer chk:cat-small
1. 约数$1, 2, 4, 8$构成一条链，所以每一对$d \le e$之间恰有一个态射$d \to e$：共有$4 + 3 + 2 + 1 = 10$个态射。
2. 从$2$到$0$有一个态射，即空的$0 \times 2$矩阵。一个$3 \times 2$矩阵是从$2$到$3$的态射。
3. 不。它有两个恒等态射以及两个态射$x \to y$和$y \to x$，所以共有$4$个态射，而$\mathsf{2}$有$3$个。它的两个对象同构，而$\mathsf{2}$的两个对象不同构。
4. $1 \circ 1 = 1$，以及$1 \circ 0 = 0 \circ 1 = 0 \circ 0 = 0$。
:::

::: answer chk:cat-isomorphisms
1. $(\mathbb{Z}/6, \cdot)$的可逆元素为$1$和$5$，因为$5 \cdot 5 = 25 = 1$。
2. 在$\mathsf{Set}$中，是的：它是一个双射，其逆映射为$x \mapsto \sqrt[3]{x}$。在$\mathsf{Top}$中，是的：立方根是连续的，因此该映射是同胚。在$\mathsf{Vect}_{\mathbb{R}}$中，这个问题不适用：该映射不是线性的，因此不是态射。
3. 设$f(n) = n + 1$和$g(n) = \max(n - 1, 0)$。则$g \circ f = 1_{\mathbb{N}}$，但$(f \circ g)(0) = 1$。
:::

::: answer chk:cat-mono-epi
1. 在薄范畴中，每个态射既是单态射也是满态射，因此$2 \to 4$既是单态射也是满态射。它不是分裂的：若存在收缩或截面，就会有一个态射$4 \to 2$，而$4$不能整除$2$。
2. 是的。@thm:cat-epi-ring的证明成立：从$\mathbb{Z}[\tfrac12]$出发的环同态$f$满足$f(1/2^k) = f(2)^{-k}$，因此它在$\mathbb{Z}$上的取值就决定了它。
3. 包含映射$\varnothing \to \{0\}$。
:::

::: answer chk:cat-constructions
1. “$f \circ g$是满态射，因此$f$是满态射。”这是对的：由$a \circ f = b \circ f$可得$a \circ f \circ g = b \circ f \circ g$，所以$a = b$。
2. $3 \cdot 6 = 18$，每个都由$\mathsf{2}$的一个态射与$\mathsf{3}$的一个态射合成得到。
3. $6$的因数：对象$1$、$2$、$3$和$6$，每个对象都有一条到$6$的态射。
:::

::: answer chk:cat-size
1. 是的，$\mathbb{R}$的开集是$\mathbb{R}$的幂集的元素，因此它们构成一个集合。
2. 是的。$\mathsf{B}M$对每个单体$M$都有一个对象。
3. 线性映射$V \to W$构成函数集$V \to W$的一个子集。
:::

## 练习题

::: solution exr:cat-divisors-of-6
有$9$个态射：$1, 2, 3, 6$的恒等态射，以及$1 \to 2$、$1 \to 3$、$1 \to 6$、$2 \to 6$、$3 \to 6$。不涉及恒等态射的复合有
$$ (2 \to 6) \circ (1 \to 2) = (1 \to 6), \qquad (3 \to 6) \circ (1 \to 3) = (1 \to 6) . $$
其余复合都含恒等态射，由恒等律给出。顶点为$1, 2, 3, 6$的正方形可交换。它必须可交换，因为该范畴是薄范畴，且两条路径都是态射$1 \to 6$。
:::

::: solution exr:cat-n-plus-isos
$\mathsf{B}M$的同构是$M$中的可逆元素。在$(\mathbb{N}, +)$中，只有$0$有逆元，因为$m + n = 0$迫使$m = n = 0$。在$(\mathbb{Z}, +)$中，每个元素都可逆。在$(\mathbb{Z}, \cdot)$中，只有$1$和$-1$可逆。所以只有$\mathsf{B}(\mathbb{Z}, +)$是群胚。
:::

::: solution exr:cat-two-objects
复合只发生在$\mathcal{C}(a, a)$内和$\mathcal{C}(b, b)$内，二者在复合下都是单体。反之，两个单体$M$和$N$给出这样的范畴，其中$\mathcal{C}(a, a) = M$且$\mathcal{C}(b, b) = N$。因此这些范畴就是单体的配对，每个单体画成$\mathsf{B}M$和$\mathsf{B}N$并排。它恰好是群胚，当且仅当$M$和$N$是群。它恰好有两个态射，当且仅当$M$和$N$是平凡单体，这时它是$\{a, b\}$上的离散范畴。
:::

::: solution exr:cat-opposite-poset
反向范畴的对象相同，反向范畴中的态射$x \to y$是$P$中的态射$y \to x$。存在这样的态射当且仅当$y \le x$，也就是$x \ge y$。两个范畴都是薄范畴，所以复合和恒等一致。$\mathsf{2}$的反向范畴是$1 < 0$的范畴，它与$\mathsf{2}$形状相同，只是对象互换。
:::

::: solution exr:cat-one-sided-identity
取$f = 1_X$。假设给出$e \circ 1_X = 1_X$。$1_X$的恒等律给出$e \circ 1_X = e$。所以$e = 1_X$。
:::

::: solution exr:cat-left-right-inverse
$g = g \circ 1_Y = g \circ (f \circ h) = (g \circ f) \circ h = 1_X \circ h = h$。所以$g$同时满足$g \circ f = 1_X$和$f \circ g = 1_Y$，它是$f$的逆。
:::

::: solution exr:cat-mono-ring
若$m \colon A \to B$是单射且$m \circ g = m \circ h$，则对每个$w$都有$g(w) = h(w)$，所以$g = h$。反之，设$m$是单态射，且$a \neq a'$在$A$中。由多项式环的泛性质（A4，@prop:pring-universal），存在环同态$g, h \colon \mathbb{Z}[t] \to A$，满足$g(t) = a$和$h(t) = a'$，且$g \neq h$。若$m(a) = m(a')$，则$m \circ g$和$m \circ h$都是环同态$\mathbb{Z}[t] \to B$，且都把$t$映到同一元素。由同一性质的唯一性，二者相等；又因$m$是单态射，得$g = h$，这是错的。所以$m(a) \neq m(a')$。证明用到了：从$\mathbb{Z}[t]$出发的环同态由$t$的像决定，且任意像都能出现。当$A$不交换时这也成立，因为整数与任何元素都可交换。
:::

::: solution exr:cat-epi-set
若$e \colon X \to Y$是满射且$g \circ e = h \circ e$，则每个$y$都等于某个$x$的$e(x)$，所以$g(y) = g(e(x)) = h(e(x)) = h(y)$。若$e$漏掉$y_0$，令$g \colon Y \to \{0, 1\}$在$y_0$处取$1$、其余处取$0$，并令$h$为常值映射$0$。则$g \circ e = h \circ e = 0$，但$g \neq h$。在$\mathsf{FinSet}$中，当$X$和$Y$有限时，同一证明成立，因为测试对象$\{0, 1\}$是有限的，所以$g$和$h$是$\mathsf{FinSet}$的态射。
:::

::: solution exr:cat-gaussian
满射的环同态可以在右边消去，正如满射函数一样。对包含映射$\iota \colon \mathbb{Z} \to \mathbb{Z}[i]$，令$g$为$\mathbb{Z}[i]$的恒等映射，令$h$为复共轭，即$h(a + bi) = a - bi$。二者都是环同态，它们在$\mathbb{Z}$上一致，且$g(i) \neq h(i)$。所以$\iota$不是满态射。与$\mathbb{Z} \to \mathbb{Q}$的不同在于：$1/n$是$n$的逆，因而被其固定；而$i$只有在选择$-1$的一个平方根时才被$\mathbb{Z}$固定。
:::

::: solution exr:cat-split-ab
1. 设$e \colon V \to W$是满射且线性的。取$W$的一组基$(w_j)$和向量$v_j$，满足$e(v_j) = w_j$。满足$s(w_j) = v_j$的线性映射$s$也满足$e \circ s = 1_W$，因为两边在基上一致。
2. 包含映射是单射，所以是单态射。若有收缩，就是同态$r \colon \mathbb{Q} \to \mathbb{Z}$满足$r(1) = 1$。但对每个$k$，$r(1) = 2^k r(1/2^k)$都能被$2^k$整除，所以$r(1) = 0$。
3. 商$\mathbb{Z} \to \mathbb{Z}/2$。截面会是同态$s \colon \mathbb{Z}/2 \to \mathbb{Z}$满足$s(1) \neq 0$，但$2s(1) = s(0) = 0$迫使$s(1) = 0$。
:::

::: solution exr:cat-fields-initial
环同态$\mathbb{Z} \to R$必须把$1$映到$1$，所以把$n$映到$n \cdot 1$；这个映射就是环同态。因此这样的同态恰有一个，$\mathbb{Z}$是$\mathsf{Ring}$的初始对象。假设域$F$是域范畴的初始对象。则存在同态$F \to \mathbb{Q}$和$F \to \mathbb{F}_2$。域同态是单射，且$p \cdot 1 = 0$在源中成立当且仅当它在目标中成立。于是$F$将同时具有特征$0$和特征$2$，不可能。在特征为$p$的域中，素域$\mathbb{F}_p$是初始的：每个这样的域各含它的一份，而从$\mathbb{F}_p$出发的同态由$1 \mapsto 1$决定。
:::

::: solution exr:cat-monoids-three
把可逆元素组成的群记作$G$。

1. $G$有$3$个元素：群$\mathbb{Z}/3$。
2. 设$G = \{1, a\}$满足$a^2 = 1$，且$b$不可逆。则$ab$和$ba$都不可逆，因此都等于$b$，且$b^2 = b$。这就是在$\mathbb{Z}/2$上加一个零$b$。
3. 设$G = \{1\}$，且$\{a, b\}$对乘积封闭。则$\{a, b\}$是阶为$2$的半群。在同构意义下共有五个，每个添加$1$后成为单体。它们是：群$\mathbb{Z}/2$（用它自己的单位元，不是$1$）；链$a^2 = a$、$b^2 = b$和$ab = ba = b$；乘积满足$xy = x$；乘积满足$xy = y$；以及满足$a^2 = ab = ba = b^2 = b$的零半群。

情形2和3不可能有$ab = 1$，因为那样$a$可逆：有限单体中，有单边逆的元素可逆。情形2中若$G = \{1, a\}$，乘积$b^2$不能是$1$或$a$。这给出$1 + 1 + 5 = 7$个单体，正是`Monoids(3)`找到的数目。半群$xy = x$和$xy = y$不同构，尽管互为反向。`Monoids(4)`找到$35$个阶为$4$的单体。
:::

::: solution exr:cat-lean-iso-mono
将`w`两边在右边复合`inv f`，并按`IsIso.hom_inv_id`和结合律化简：

```lean
import Mathlib.CategoryTheory.Iso
open CategoryTheory

example {C : Type*} [Category C] {X Y Z : C} (f : X ⟶ Y) [IsIso f] (g h : Z ⟶ X)
    (w : g ≫ f = h ≫ f) : g = h := by
  simpa using congrArg (· ≫ inv f) w
```

`congrArg (· ≫ inv f) w`的类型是`(g ≫ f) ≫ inv f = (h ≫ f) ≫ inv f`，`simp`把两边分别化为`g`和`h`。按书中的记法，`w`说的是$f \circ g = f \circ h$。所以这个命题就是@def:cat-mono-epi的第一条定律：同构是单态射。
:::

::: solution exr:cat-mono-divisible
1. 在$\mathsf{Grp}$中：若$m$是单射就可以消去，如$\mathsf{Set}$。若$m(x) = m(x')$，令$g, h \colon \mathbb{Z} \to X$为$g(n) = x^n$和$h(n) = x'^n$，二者都是同态。则$m \circ g$和$m \circ h$都把$n$映到$m(x)^n$，所以它们相等，$g = h$，从而$x = g(1) = h(1) = x'$。在$\mathsf{Top}$中：取一点空间$T$和常值映射$g$、$h$，值分别为$x$和$x'$，它们都连续；$m \circ g = m \circ h$给出$g = h$和$x = x'$。
2. 对$q \in \mathbb{Q}$和$n \ge 1$，$x = q/n$满足$nx = q$。$q/n$类在$\mathbb{Q}/\mathbb{Z}$中起同样作用。若$\varphi \colon D \to E$且$d = \varphi(y)$，取$x$使$nx = y$；则$n\varphi(x) = d$。
3. 设$D$可除，且$g, h \colon D \to \mathbb{Q}$满足$\pi \circ g = \pi \circ h$。则$g - h$是同态$D \to \mathbb{Q}$，取值在$\mathbb{Z}$中。其像是$\mathbb{Z}$的可除子群。非零元素$k \in \mathbb{Z}$不等于任何整数$x$对应的$2|k| \cdot x$，所以$\mathbb{Z}$的可除子群只有$0$。因此$g = h$。映射$\pi$不是单射，因为$\pi(1) = \pi(0)$。第1部分不成立，是因为测试对象$\mathbb{Z}$不可除，所以不在该范畴中。
:::

::: solution exr:cat-epi-dense
设$C$是$e(X)$的闭包。设$Z$是将$Y$的两个副本$Y_1 \sqcup Y_2$中$C$的每个点的两个副本粘合而得的商空间，并设$i_1, i_2 \colon Y \to Z$是两个包含映射，它们都是连续的。

$Z$是豪斯多夫空间。设$Z$中两点由$Y$中不同的点$y \neq y'$得到，它们在$Y$中有不相交的开邻域$U \ni y$和$V \ni y'$。$U_1 \sqcup U_2$和$V_1 \sqcup V_2$的像在$Z$中是开集，因为它们的原像是开集，并且这两个像不相交。点$y \notin C$的两个副本$y_1$和$y_2$分别属于$(Y \setminus C)_1$和$(Y \setminus C)_2$的像。这两个像都是开集，因为$C$是闭集，并且它们互不相交。

现在 $i_1 \circ e = i_2 \circ e$，因为 $e(X) \subseteq C$。由于 $e$是$\mathsf{Haus}$上的满态射，所以 $i_1 = i_2$。但当$y \notin C$时，$i_1(y) \neq i_2(y)$。因此 $C = Y$，所以 $e(X)$是稠密的。
:::

::: solution exr:cat-localization
这个映射是单射：在分数域中$a/1 = 0$当且仅当$a = 0$。因此，由@exr:cat-mono-ring的方法，它是单同态；该方法在$\mathsf{CRing}$中适用于测试环$\mathbb{Z}[t]$。设$f, g \colon S^{-1}R \to T$在$R$的像上一致。对$s \in S$，有$f(s/1) f(1/s) = 1$，所以$f(s/1)$可逆，其逆为$f(1/s)$；对$g$同样如此。由于$f(s/1) = g(s/1)$，而逆是唯一的，所以$f(1/s) = g(1/s)$。于是$f(a/s) = f(a/1) f(1/s) = g(a/1) g(1/s) = g(a/s)$。因此这个映射是满态射。它是同构当且仅当它是满射，即每个$1/s$都属于$R$，也就是$S$的每个元素都是$R$中的单位。
:::

::: solution exr:cat-slice-iso
1. 如果$f$在$\mathsf{Set}/X$中有逆$g$，则$g$是逆函数，因此$f$是双射。反之，设$f$是满足$q \circ f = p$的双射，并设$g = f^{-1}$。则$p \circ g = q \circ f \circ g = q$，所以$g$是从$q$到$p$的$\mathsf{Set}/X$中的态射，并且它是$f$的逆。
2. 从$p$到$q$的态射对每个$x$都把$p^{-1}(x)$映入$q^{-1}(x)$。因此，满足$q \circ f = p$的双射在每个纤维上都限制为双射。反之，如果对每个$x$都有一个双射$p^{-1}(x) \to q^{-1}(x)$，这些双射合起来给出一个满足$q \circ f = p$的双射$f \colon A \to B$。
3. 由第2部分，一个类由两个纤维的大小$(n_0, n_1)$确定，其中$n_0 + n_1 \le 3$。这样的数对共有$1 + 2 + 3 + 4 = 10$个。
:::

::: solution exr:cat-linderholm
1. $K = A_3$有两个陪集$K$和$(1\,2)K$，所以$X = \{K, (1\,2)K, \infty\}$。取$h = (1\,2)$，则$g_1(h)$交换$K$和$(1\,2)K$，并固定$\infty$。取$\sigma$为$K$和$\infty$的对换，则$g_2(h) = \sigma g_1(h) \sigma^{-1}$交换$\infty$和$(1\,2)K$，并固定$K$。对$k \in A_3$，由于$A_3$是正规子群，$g_1(k)$固定这三个点；$g_2(k)$也是如此。
2. 在$\mathsf{Ab}$中，每个子群$K$都是正规的，所以$H/K$是一个群，并且商映射$q$和零映射$0 \colon H \to H/K$在$K = f(G)$上都为零。因此$q \circ f = 0 \circ f$。如果$f$是满态射，则$q = 0$，从而$H/K = 0$且$K = H$。在$\mathsf{Grp}$中，$f$的像不一定是正规子群，这时$H/K$不是群。$X$的置换群代替了它。
3. 若$H$有限，则$X$有限，因此$\operatorname{Sym}(X)$是有限群。于是两个态射$g_1$和$g_2$都在有限群构成的子范畴中，证明在那里同样成立。
:::

::: solution exr:cat-freyd-outline
1. 把每个有结构的集合对应到它的基础集合，把每个态射对应到它的基础映射。端点相同而态射不同时，对应的映射也不同。
2. 设$\mathcal{C}$是小范畴。把$X$对应到以$X$为目标的所有态射组成的集合$U(X)$，把$f \colon X \to Y$对应到函数$U(X) \to U(Y)$，$a \mapsto f \circ a$。由公理，这保持复合和恒等。若$f \neq f'$，则$f \circ 1_X \neq f' \circ 1_X$，所以两个函数在$1_X$处取值不同。
3. 对于态射$f \colon X \to Y$，把满足$f \circ a = f \circ b$的态射对$a, b \colon W \to X$所构成的类称为$f$的*广义核*。在具体范畴中，这个类由集合$X$上的等价关系“在$f$下像相同”确定。因此，从$X$出发的态射的广义核组成一个集合。Freyd 构造了$\mathsf{hTop}_*$中的对象$X$，使得从$X$出发的态射有真类的不同广义核。所以不存在到$\mathsf{Set}$的忠实函子。第2部分说明了大小为何是关键：论证必须用到$\mathsf{hTop}_*$是大范畴这一点。
:::
