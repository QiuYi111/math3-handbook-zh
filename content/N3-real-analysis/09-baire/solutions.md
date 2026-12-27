---
title: 答案与解法
---

## 自我检测

::: answer chk:baire-meagre
1. 是。$m + 1/n$ 中的数只在整数处聚集，且整数属于该集合，因为 $m + 1 = m + 1/1$。所以该集合是闭集。它可数，所以不含任何区间，内部为空。
2. $x$轴是闭集，不含任何圆盘，所以它在$\mathbb{R}^2$中无处稠密。无处稠密集是稀疏集，所以它也是稀疏集。
3. 区间$(0, 1)$是当$n \ge 3$时闭区间$[\tfrac1n, 1 - \tfrac1n]$的并，而$[0, 1]$是当$n \ge 1$时开区间$(-\tfrac1n, 1 + \tfrac1n)$的交。
:::

::: answer chk:baire-theorem
1. 证明用到康托尔交集定理，它要求集合是闭集。半径趋于$0$的嵌套开球，其交集可能为空，区间$(0, \tfrac1n)$就是一例。开球$B(c_n, 2r_n)$包含于$U_n$，于是闭球$B_n$也包含于$U_n$。
2. 在空间$[0, 1]$中，当$n \ge 2$时，$[\tfrac1n, 1]$的内部是$(\tfrac1n, 1]$。集合$F_0 = \{0\}$和$F_1 = \{1\}$的内部为空。所以$F_n$的内部非空，当且仅当$n \ge 2$。
3. 是的。整数的柯西序列从某一项起恒定不变，所以该空间是完备的。此外每点都是孤立点，所以唯一的稠密集是$\mathbb{N}$本身，任意稠密集的交是$\mathbb{N}$。
:::

::: answer chk:baire-first-uses
1. 它是完备的，因为它是$\mathbb{R}$的闭子集。但每个点$1/n$都是孤立点，因为以它为中心、半径为$\tfrac{1}{n(n+1)}$的球内没有该集合的其他点。只有$0$不是孤立点。这与@prop:baire-perfect-uncountable一致，因为该集合可数。
2. 以$0$为中心的每个球内都含有取值为$0$和$1$的点，两者相差$1$。在$x \ne 0$处，函数在半径为$|x|$的球上为常数。所以$G_1 = G_2 = \mathbb{R} \setminus \{0\}$，且函数恰好在点$x \ne 0$处连续。
3. 是的。集合$\mathbb{Z}$是闭集，所以由@ex:baire-g-delta的第2部分可知它是$G_\delta$集：$\mathbb{Z} = \bigcap_n \{ x : d(x, \mathbb{Z}) < \tfrac1n \}$。
:::

::: answer chk:baire-nowhere
1. 展开式为$\tfrac58 = 0.1010000\ldots_2$，前四位数字是$1, 0, 1, 0$。斜率等于数字$0$的个数减去数字$1$的个数，所以$D_1 = -1$、$D_2 = 0$、$D_3 = -1$和$D_4 = 0$。
2. 条件是$\tfrac{b}{4} > 1 + \tfrac{3\pi}{2} \approx 5.712$，即$b > 22.85$。所以奇整数$b \ge 23$满足条件。
3. 是的。由反向三角不等式，对每个$x$都有$\big| |t - \tfrac12| - |x - \tfrac12| \big| \le |t - x|$。对$\sqrt{x}$取点$1$：$|\sqrt{t} - 1| = |t - 1|/(\sqrt{t} + 1) \le |t - 1|$。所以$\sqrt{x}$在$E_1$中，也在每个$E_n$中，因为$E_1 \subseteq E_n$。$E_n$中的函数仍可能在某点有无穷大的斜率，此处是点$0$。
:::

::: answer chk:baire-class-one
1. 令$f_n(x) = \max(0, 1 - n|x|)$。则对每个$n$有$f_n(0) = 1$；当$n > 1/|x|$时，对$x \ne 0$有$f_n(x) = 0$。
2. 集合$\{ x : |f_m(x) - f_k(x)| \le \delta \}$是连续函数$f_m - f_k$将闭集$[-\delta, \delta]$的原像，因此它是闭集。集合$F_N$是所有$m, k \ge N$对应的这些集合的交集，而闭集的交集仍是闭集。
3. 不对。该函数在$[0, 1]$上的取值为$0$和$1$，但不取$\tfrac12$。由@prop:darboux可知，导数在区间上取到它的两个值之间的所有值。注意$\mathbf{1}_{\mathbb{Z}}$属于贝尔第一类函数，因为$\mathbb{Z}$是闭集（@ex:baire-class-one）。所以@cor:baire-derivative不能回答这个问题。
:::

::: answer chk:baire-uniform-boundedness
1. 不对。在$x = 0$处所有值都是$0$，但在$x \ne 0$处这些值$n x$无界。范数$\lVert T_n \rVert = n$无界；由@thm:baire-uniform-boundedness的第2部分可知，这些“坏点”构成剩余集。这里它正是$\mathbb{R} \setminus \{0\}$。
2. 它到$x_0$的距离是$\lVert s u \rVert = s \lVert u \rVert \le s < r$。
3. 这里$D_1(t) = 1 + 2 \cos t$，它恰好当$|t| \le \tfrac{2\pi}{3}$时至少为$0$。由于它是偶函数，
$$ \int_{-\pi}^{\pi} |D_1| = 2 \Big( \int_0^{2\pi/3} (1 + 2 \cos t) \, dt - \int_{2\pi/3}^{\pi} (1 + 2 \cos t) \, dt \Big) = 2 \Big( \tfrac{2\pi}{3} + \sqrt3 - \tfrac{\pi}{3} + \sqrt3 \Big) = \tfrac{2\pi}{3} + 4\sqrt3 . $$
所以$L_1 = \tfrac13 + \tfrac{2\sqrt3}{\pi} \approx 1.436$，在@eq:baire-lebesgue-constants的上界$\tfrac{4}{\pi^2} \log 2 \approx 0.281$之上。
:::

## 练习题

::: solution exr:baire-nowhere-dense-sets
1. 无处稠密。该集合是闭集，因为它唯一的极限点$0$属于它；且它可数，所以不含任何区间。
2. 不是无处稠密。它的闭包是$[0, 1]$，其内部$(0, 1)$非空。
3. 无处稠密。我们用@prop:baire-nowhere-dense-balls的第1部分。设$U$是非空开集，并在$U$中取一个区间$[k/10^n, (k + 1)/10^n]$。开区间$V$中从$k/10^n + 5/10^{n+1}$到$k/10^n + 6/10^{n+1}$的每个数，在其任何十进制展开的第$n + 1$位都是数字$5$。所以$V \subseteq U$避开了该集合。
4. 无处稠密。该图是闭集，因为它是连续函数$(x, y) \mapsto y - f(x)$的零点集。以图上一点$(x, f(x))$为中心的每个圆盘都含有点$(x, y)$，满足$y \ne f(x)$，这些点不在图上。所以图中不含任何圆盘。
5. 在$\mathbb{R}^2$中，圆周是闭集，且不含任何圆盘，所以它无处稠密。而圆周自身就是整个空间，其内部就是整个圆周，所以它在这个空间里不是无处稠密的。
:::

::: solution exr:baire-meagre-sets
1. 集合$\mathbb{Q}$是无处稠密集$\{q\}$的可数并，而康托尔集$C$是无处稠密的（@ex:baire-nowhere-dense）。所以$\mathbb{Q} \cup C$是无处稠密集的可数并，因此是稀疏集。它是稠密的，因为它包含$\mathbb{Q}$；它是不可数的，因为它包含$C$。
2. 如果$[0, 1]$在$\mathbb{R}$中是贫乏的，那么其子集$(0, 1)$也是贫乏的。它是一个非空的开集，属于完备空间$\mathbb{R}$，这与@cor:baire-category的第2部分相矛盾。
3. 集合$\mathbb{R} \times \{0\}$是一条直线，所以它在$\mathbb{R}^2$中无处稠密（@ex:baire-nowhere-dense），是稀疏集。集合$\mathbb{Q} \times \mathbb{R}$是可数多条竖直线$\{q\} \times \mathbb{R}$的并，所以它在$\mathbb{R}^2$中是稀疏集，尽管它是稠密的。
:::

::: solution exr:baire-g-delta-forms
1. 该区间是闭集，它自身就是闭集的并，且$[0, 1] = \bigcap_n (-\tfrac1n, 1 + \tfrac1n)$。
2. 该区间是开集，它自身就是开集的交，且$(0, 1) = \bigcup_{n \ge 3} [\tfrac1n, 1 - \tfrac1n]$。
3. 设 $A = \{ 1/n : n \ge 1 \}$。它是闭集 $\{1/n\}$的并集。它不是闭集，但 $A \cup \{0\}$是。因此开集 $U_k = \{ x : d(x, A \cup \{0\}) < \tfrac1k \} \setminus \{0\}$的交集为 $(A \cup \{0\}) \setminus \{0\} = A$。
4. 由德摩根定律，$\mathbb{R} \setminus A = \bigcap_n (\mathbb{R} \setminus \{1/n\})$是开集的交集，且$\mathbb{R} \setminus A = \bigcup_k (\mathbb{R} \setminus U_k)$是闭集的并集。因此，这四个集合都是$G_\delta$和$F_\sigma$。
:::

::: solution exr:baire-continuity-points-examples
1. 在$0$，$|f(x)| \le |x|$，所以$f$在该点连续。在$a \ne 0$，关于$a$的每个邻域里，既有有理数，使$f$接近$a$；也有无理数，使$f$等于$0$。所以$f$在$a$处不连续。该集合是$\{0\} = \bigcap_n (-\tfrac1n, \tfrac1n)$。
2. 在$x \ne 0$处，函数在$x$附近可以写成连续函数的复合，所以它是连续的。每个以$0$为中心的球内都有点使$\sin(1/x)$分别取$1$和$-1$，所以在$0$处它不连续。这个集合是开集$\mathbb{R} \setminus \{0\}$，是一个只由一个补集为开集的集合构成的$G_\delta$集。
3. 该函数在每一点处局部为常数，除了$0$和$1$，并在这两个点处发生跳跃。该集合是开集$\mathbb{R} \setminus \{0, 1\}$。
:::

::: solution exr:baire-closed-sets
1. 对于一个闭集，$A$，$\overline{A} = A$，因此$\operatorname{int} \overline{A} = \operatorname{int} A$。
2. 集合$A = \overline{U} \setminus U$是闭集，因为它是$\overline{U}$与闭集$X \setminus U$的交集。设$V$是包含在$A$中的开集。若$V$包含点$x$，则$x \in \overline{U}$成立，于是以$x$为中心的开集$V$会与$U$相交。但$V \subseteq A$与$U$不相交。因此$V = \varnothing$，且由第1部分可知，集合$A$是稀疏集。
3. $\overline{A}$的闭包是$\overline{A}$，所以两个条件都表示$\operatorname{int} \overline{A} = \varnothing$。集合$\mathbb{Q}$在$\mathbb{R}$中内部为空，但它不是稀疏集（@ex:baire-nowhere-dense）。
:::

::: solution exr:baire-real-line
设$A_1, A_2, \dots$是$\mathbb{R}$中的稀疏集，且设$I_0 = [0, 1]$。假定选取了一个正长度的闭区间$I_{n-1}$。该区间的内部是一个非空开集，因此由@prop:baire-nowhere-dense-balls的第1部分可知，它包含一个与$A_n$不相交的非空开集，而这个开集包含一个开区间$(c, d)$，满足$c < d$。令$I_n = [c + \tfrac{d - c}{3}, d - \tfrac{d - c}{3}]$。则$I_n \subseteq I_{n-1}$，$I_n \cap A_n = \varnothing$，且$I_n$具有正长度。

由@prop:reals-nested-intervals可知，区间$I_n$有一个公共点$x$。对每个$n$，$x \in I_n$，因此$x \notin A_n$。所以$x$不在任何$A_n$中，集合$A_n$不能覆盖$\mathbb{R}$。
:::

::: solution exr:baire-irrationals
1. 无理数集是可数个开集$\mathbb{R} \setminus \{q\}$的交集，其中$q \in \mathbb{Q}$，所以它是$G_\delta$。假设它是闭集$F_1, F_2, \dots$的并集。每个$F_n$都不含有理数，所以不含任何区间，由@exr:baire-closed-sets的第1部分可知它是稀疏集。那么$\mathbb{R} = \bigcup_{q \in \mathbb{Q}} \{q\} \cup \bigcup_n F_n$在自身中是第一纲集，这与@cor:baire-category的第2部分矛盾。
2. 数$x \sqrt2$是有理数，当且仅当$x = q/\sqrt2$，其中$q \in \mathbb{Q}$。因此，该集合是开集$\mathbb{R} \setminus \{ q/\sqrt2 \}$（对所有$q \in \mathbb{Q}$）的交集。每个开集都是稠密的，所以由@thm:baire-category可知，其交集是稠密的$G_\delta$集。
3. 设$D = \{ d_1, d_2, \dots \}$是$X$的可数稠密子集，并假设$D = \bigcap_n U_n$，其中每个$U_n$都是开集。每个$U_n$都包含稠密集$D$，所以是稠密的。集合$V_k = X \setminus \{d_k\}$是开集，而且稠密，因为$X$中没有孤立点。所有$U_n$和所有$V_k$构成的可数族，其交集为$D \setminus D = \varnothing$。这与@thm:baire-category矛盾，因为$X$非空且完备。
:::

::: solution exr:baire-dense-g-delta
1. 设 $G = \bigcap_n U_n$，其中每个 $U_n$是开集。每个 $U_n$都包含 $G$，因此是稠密的。假设 $G = \{ g_1, g_2, \dots \}$是可数集，若 $G$有限，则其为有限列表。集合 $X \setminus \{g_k\}$是开集，且稠密，因为没有任何点是孤立的。所有 $U_n$与所有集合 $X \setminus \{g_k\}$的交集是 $G \setminus G = \varnothing$。这与 @thm:baire-category矛盾。所以 $G$是不可数的。
2. 设$G = \bigcap_n U_n$和$H = \bigcap_n V_n$，所有$U_n$和$V_n$都是开集。如第1部分所述，它们是稠密的。集合$G \cap H$是所有$U_n$和$V_n$构成的可数族的交集。因此它是$G_\delta$集，且由@thm:baire-category可知它是稠密的。
3. 空间$\mathbb{R}$完备且没有孤立点，因此由第1部分可知，$\mathbb{R}$中稠密的$G_\delta$集是不可数的。设$J$是开区间，设$G = \bigcap_n U_n$是$\mathbb{R}$中稠密的$G_\delta$集。选取$c < d$，使得$[c, d] \subseteq J$。空间$[c, d]$完备且没有孤立点。集合$G \cap (c, d)$是集合$U_n \cap (c, d)$的交集，这些集合在$[c, d]$中是开集。它在$[c, d]$中稠密：$[c, d]$中的非空开集包含一个位于$(c, d)$内的开区间，该区间与$G$相交。由第1部分可知，集合$G \cap (c, d)$不可数，$G \cap J$也不可数。
:::

::: solution exr:baire-quotients-compute
1. 对于$b = 3$，程序给出$Q_4 \approx 18.95$和$Q_{40} \approx 141631$，$\log_2 Q_k$在$k = 4, \dots, 40$上的斜率约为$0.364$，接近$1 - \log 2/\log 3 \approx 0.369$。对于$b = 13$，它给出$Q_4 \approx 33$和$Q_{40} \approx 2.78 \cdot 10^9$，斜率约为$0.726$，接近$1 - \log 2/\log 13 \approx 0.730$。$b$越大，商增长得越快。这里$ab = 6.5$，所以@prop:baire-weierstrass-function适用于$b = 13$。
2. 在$0$处，程序对每个$k$给出$Q_k = k + \tfrac{10}{9}$，取自第$h = 9/2^{k+4}$步。$0$的所有二进制数字都是$0$，所以$D_n = n$。事实上，当$h = 2^{-n}$且$j < n$时，$s(2^j h) = 2^{j-n}$；当$j \ge n$时，$s(2^j h) = 0$，所以$T(h)/h = n$。商以类似$k$的方式增长，没有极限。在接近$\tfrac{3}{10}$的二进分数点处，数值按数字的周期$4$重复$1.6, 1.6, 2.52, 1.92$。它们保持有界，斜率$D_n$也保持有界，但它们不收敛，所以$T$在该点没有导数。
3. 精确商为$|(\tfrac12 + h)^2 - \tfrac14|/|h| = |1 + h|$，最大值$1 + 2^{-k}$在$h = 2^{-k}$处取得。程序在$k \le 25$处与之相符，在$k = 26$和$k = 27$处与之不同，在$k \ge 28$处恰好得到$1$。一个浮点数有$53$个二进制位，所以$f(x + h)$在$\tfrac14$附近时，舍入误差最高可达$2^{-55}$。除以$|h| \ge 2^{-k-1}$后，误差最高可达$2^{k-54}$，在$k = 27$附近会超过$2^{-k}$。@alg:baire-difference-quotients中的误差界$E_k$说明了这一点。
:::

::: solution exr:baire-lean
第一个命题是`dense_iInter_of_isOpen_nat`。完备度量空间根据Mathlib中的一个实例即为贝尔空间，因此该命题只需`CompleteSpace X`。第二个和第三个命题分别是`IsGδ.setOfPred_irrational`和`IsGδ.setOfPred_continuousAt`。第四个是`banach_steinhaus`，针对连续线性映射`E →L[ℝ] F`。

```lean
example {X : Type*} [MetricSpace X] [CompleteSpace X] {U : ℕ → Set X}
    (ho : ∀ n, IsOpen (U n)) (hd : ∀ n, Dense (U n)) : Dense (⋂ n, U n) :=
  dense_iInter_of_isOpen_nat ho hd

example : IsGδ {x : ℝ | Irrational x} :=
  IsGδ.setOfPred_irrational

example (f : ℝ → ℝ) : IsGδ {x | ContinuousAt f x} :=
  IsGδ.setOfPred_continuousAt f

example {E F ι : Type*} [NormedAddCommGroup E] [NormedSpace ℝ E] [CompleteSpace E]
    [NormedAddCommGroup F] [NormedSpace ℝ F] (T : ι → E →L[ℝ] F)
    (h : ∀ x, ∃ C, ∀ i, ‖T i x‖ ≤ C) : ∃ C', ∀ i, ‖T i‖ ≤ C' :=
  banach_steinhaus h
```
:::

::: solution exr:baire-hamel
1. 空间$V_n$是有限维的，因此由@cor:nsp-finite-dim可知它是闭的。设子空间$Y$包含一个球$B(x, r)$。对于$v \ne 0$，点$x + \tfrac{r}{2} v/\lVert v \rVert$在球内，所以它属于$Y$。减去$x \in Y$，再乘以$2\lVert v \rVert/r$，则$v \in Y$。因此$Y = V$。向量$e_{n+1}$不在$V_n$中，因为基展开是唯一的。所以$V_n \ne V$，且$V_n$内部为空。
2. 假设基是无限的。每个向量都是$e_k$的有限线性组合，所以$V = \bigcup_n V_n$。由第1部分可知，每个$V_n$是闭集且内部为空，所以它是稀疏集（@exr:baire-closed-sets），于是$V$在自身中是第一纲集。这与@cor:baire-category的第2部分矛盾。所以基是有限的，且$V$是有限维的。
3. 多项式$1, x, x^2, \dots$构成多项式空间的一个可数的哈默尔基，该空间具有无限维。由第2部分可知，不存在使其成为巴拿赫空间的范数。
:::

::: solution exr:baire-monotone
1. 对于$[c, d]$中的$s < t$，映射$f \mapsto f(t) - f(s)$在$C[0, 1]$上连续，因为$|f(t) - g(t)| \le \lVert f - g \rVert_\infty$。所以$\{ f : f(s) \le f(t) \}$是闭集，且$M_{c,d}$是这些集合对$[c, d]$中所有$s < t$的交。
2. 设$f \in M_{c,d}$，$\varepsilon > 0$。由一致连续性可知，存在$[c, d]$中的$t_0 < t_1$，满足$f(t_1) - f(t_0) < \tfrac{\varepsilon}{4}$。设$\psi$是一个单齿函数：它是连续函数，在$t_0$处等于$\tfrac{\varepsilon}{2}$，在$[t_0 - \eta, t_0]$和$[t_0, t_0 + \eta]$上线性，在$(t_0 - \eta, t_0 + \eta)$之外为$0$，且满足$0 < \eta < t_1 - t_0$。设$g = f + \psi$。则$\lVert g - f \rVert_\infty = \tfrac{\varepsilon}{2}$，且$g(t_1) - g(t_0) < \tfrac{\varepsilon}{4} - \tfrac{\varepsilon}{2} < 0$。因此$g \notin M_{c,d}$，以$f$为中心的任何球都不包含于$M_{c,d}$。
3. 设$f$在正长度区间上单调。该区间包含$[c, d]$，其中$c < d$是有理数。则$f \in M_{c,d}$或$-f \in M_{c,d}$。映射$f \mapsto -f$是$C[0, 1]$上的等距变换，因此集合$-M_{c,d}$也是闭集且内部为空。所以这些函数属于可数多个稀疏集$M_{c,d}$和$-M_{c,d}$的并集，该并集是第一纲集。
:::

::: solution exr:baire-c-one-meagre
1. 集合$L_n$是集合$\{ f : |f(t) - f(s)| \le n |t - s| \}$的交集，这些集合如@exr:baire-monotone所示是闭集。设$f \in C[0, 1]$和$\varepsilon > 0$。选取一个多项式$p$，使其满足$\lVert f - p \rVert_\infty < \tfrac{\varepsilon}{2}$，令$M = \max |p'|$，并选取$m$满足$\varepsilon m > n + M$。令$g = p + \varepsilon s(mt)$。则$\lVert g - f \rVert_\infty < \varepsilon$成立。对于区间$[0, \tfrac{1}{2m}]$内的$s < t$，其中锯齿函数的斜率为$\varepsilon m$，我们得到$|g(t) - g(s)| \ge (\varepsilon m - M)(t - s) > n (t - s)$。因此$g \notin L_n$成立，且$L_n$的内部为空。
2. 设 $f \in C^1[0, 1]$。函数 $f'$在紧区间 $[0, 1]$上连续，因此存在某个 $M$使得 $|f'| \le M$。由中值定理 $|f(t) - f(s)| \le M |t - s|$，可知对每个 $n \ge M$都有 $f \in L_n$。所以 $C^1[0, 1] \subseteq \bigcup_n L_n$，是一个可忽略的集合。
3. 是的。多项式都在$C^1[0, 1]$中，并由@thm:weierstrass-approximation知它们是稠密的。因此$C^1[0, 1]$是稠密的可数集。
:::

::: solution exr:baire-smooth
1. 函数$f^{(n)}$可导，因此连续，且$A_n$是闭集$\{0\}$的原像。所以$A_n$是闭集。根据假设，每个$x$都包含于某个$A_n$中。
2. 空间$\mathbb{R}$是完备的，因此由@cor:baire-category的第3部分，某个$A_n$的内部非空，其中包含一个区间$(c, d)$，且$c < d$。在$(c, d)$上，函数$f^{(n)}$是$0$。若一个函数在区间上的导数为$0$，则它在该区间上为常数。因此$f^{(n-1)}$在$(c, d)$上为常数，再由归纳法知，$f$在$(c, d)$上是次数小于$n$的多项式。
3. 由@cor:baire-category的第3部分，开集$\bigcup_n \operatorname{int} A_n$在$\mathbb{R}$中稠密。因此每个开区间$J$都与某个$\operatorname{int} A_n$相交，且开集$J \cap \operatorname{int} A_n$包含一个长度为正的区间。在这个区间上，由第2部分知$f$是多项式。
:::

::: solution exr:baire-one-sided
1. 集合$R_n$是闭集。设$f_k \in R_n$且$f_k \to f$一致成立，并设$x_k \in [0, 1 - \tfrac1n]$是一个满足$f_k$的点。$(x_k)$的一个子列收敛到某个$x \in [0, 1 - \tfrac1n]$。对于$h \in (0, \tfrac1n]$，
$$ |f(x + h) - f(x)| \le |f(x + h) - f(x_k + h)| + 2 \lVert f - f_k \rVert_\infty + n h + |f(x_k) - f(x)| . $$
在该子列上，由$f$的连续性，第一、第二和第四项都趋于$0$。因此在点$x$处有$f \in R_n$。

集合$R_n$的内部为空。设$f \in C[0, 1]$和$\varepsilon > 0$。按@thm:baire-nowhere-differentiable的证明选取$p$、$M$和$g = p + \varepsilon s(mt)$，但现在改为$\varepsilon m > n + M$和$m \ge n$。设$x \in [0, 1 - \tfrac1n]$，并令$\tfrac{i+1}{2m}$为大于$x$的$\tfrac{1}{2m}$的最小倍数。设$h = \tfrac{i+1}{2m} - x$。则$0 < h \le \tfrac{1}{2m} \le \tfrac1n$，且$g$在$[x, x + h]$上斜率为$\pm \varepsilon m$。因此$|g(x + h) - g(x)| \ge (\varepsilon m - M) h > n h$，且$g \notin R_n$。
2. 设$f$在$x \in [0, 1)$处有有限右导数$L$。存在$\delta > 0$，使得当$0 < h < \delta$时$|f(x + h) - f(x)| \le (|L| + 1) h$。当$h \ge \delta$时，$|f(x + h) - f(x)| \le 2 \lVert f \rVert_\infty \le (2 \lVert f \rVert_\infty/\delta) h$。取整数$n$，使$n \ge |L| + 1$、$n \ge 2 \lVert f \rVert_\infty / \delta$且$n \ge 1/(1 - x)$。则$x \le 1 - \tfrac1n$，且$f \in R_n$。
3. 由第1部分，每个$R_n$都无处稠密，因此$\bigcup_n R_n$是贫集，其补集是剩余集。由第2部分，不在$\bigcup_n R_n$中的每个函数在$[0, 1)$的任一点都没有有限右导数。包含剩余集的集合本身是剩余集。
:::

::: solution exr:baire-holder
1. 由于$0 < |h| \le 1$，存在整数$m \ge 0$，使$b^{-m} \le |h| < b^{1-m}$。注意$a = b^{-\alpha}$，因此$a^m = (b^{-m})^\alpha \le |h|^\alpha$。当$k < m$时，中值定理给出$|\cos(b^k \pi (x + h)) - \cos(b^k \pi x)| \le b^k \pi |h|$。当$k \ge m$时，差至多为$2$。所以
$$ |W(x + h) - W(x)| \le \pi |h| \sum_{k < m} (ab)^k + 2 \sum_{k \ge m} a^k \le \frac{\pi (ab)^m |h|}{ab - 1} + \frac{2 a^m}{1 - a} . $$
这里$b^m |h| < b$，所以$(ab)^m |h| < b a^m$。两项都至多是$a^m$的常数倍，且$a^m \le |h|^\alpha$。因此该上界以$C = \pi b/(ab - 1) + 2/(1 - a)$成立。
2. 由@eq:baire-weierstrass-quotients，有$|W(y_m) - W(x)| > c (ab)^m |y_m - x|$，其中$c > 0$，且$|y_m - x| \ge 1/(2b^m)$。所以$|W(y_m) - W(x)| > \tfrac{c}{2} a^m = \tfrac{c}{2} b^{-m\alpha}$。假设对$x$附近的$t$，有$|W(t) - W(x)| \le C |t - x|^\beta$，且$\beta > \alpha$。由于$|y_m - x| \le 3/(2b^m)$，对所有充分大的$m$，
$$ \tfrac{c}{2} b^{-m\alpha} < C \big( \tfrac32 \big)^\beta b^{-m\beta} , \qquad \text{so} \qquad b^{m(\beta - \alpha)} < \tfrac{2C}{c} \big( \tfrac32 \big)^\beta . $$
左边趋于$\infty$，矛盾。因此第1部分中的指数$\alpha$在任意点都不能提高。
:::

::: solution exr:baire-class-one-closed
1. 在每一点都有$f_n \to f$，且每个$f_n$连续。$f_n$到$F$的限制连续，并收敛到$f$的限制，因此这一限制在$F$上是第一类拜尔函数。集合$F$是完备空间中的闭集，因此是完备的（@thm:cmpl-closed-subspace）。由@thm:baire-class-one，该限制在$F$的一个稠密集中的点处连续；这个稠密集非空，因为$F$非空。
2. 设 $C$ 为康托尔集，一个非空闭集且满足 $E \subseteq C$。设 $x \in C$ 和 $r > 0$，并选择 $n$ 满足 $3^{-n} < r$。点 $x$ 位于 $C_n$ 的一个长度为 $3^{-n}$ 的区间 $I$ 内，因此 $I \subseteq B(x, r)$。区间 $I$ 的端点属于 $E$。集合 $C \cap I$ 是 $C$ 的一个缩放副本，缩放比例为 $3^{-n}$，因此它是不可数的，并且包含不在可数集 $E$ 中的点。因此，每个以 $C$ 中点为中心的邻域都包含 $C$ 中满足 $\mathbf{1}_E$ 的点（此时 $1$）以及 $C$ 中满足 $0$ 的点。$\mathbf{1}_E$ 在 $C$ 上的限制在任何点都不连续，且由第1部分可知，$\mathbf{1}_E$ 不属于拜耳一类。
3. 设$F$为$\mathbb{R}$中的非空闭集。若$F$包含一个无理点$x$，则泰莫函数在$x$（@ex:baire-continuity-sets）处连续，其在$F$上的限制也连续。否则$F$是可数完备空间，由@prop:baire-perfect-uncountable知它有一个孤立点。每个$F$上的函数在孤立点处连续。因此，每个非空闭集上都有一个连续点，由第1部分的逆命题可知，泰莫函数属于拜耳一类函数。
:::
