---
title: 正规超滤子
---

Fodor引理（@thm:club-fodor）指出，回归函数在某个平稳集上是常数。对于可测基数上的好超滤子，结论更强：这样的函数在一个*大*集合上是常数。本节将找到这样的超滤子，然后用它证明一个划分定理。

## 取值小于自变量的函数

::: definition def:msbl-normal (正规超滤子)
设 $\kappa$ 为一个不可数基数。一个 **正常超滤子** 在 $\kappa$ 上是指一个非主的、$\kappa$-完全的超滤子 $U$ 在 $\kappa$ 上，且具有如下性质：若 $f : \kappa \to \kappa$ 和 $\{\alpha < \kappa : f(\alpha) < \alpha\} \in U$，则存在一个 $\gamma < \kappa$ 使得 $\{\alpha < \kappa : f(\alpha) = \gamma\} \in U$ 成立。
:::

所以“非主”和“$\kappa$-完备”是定义的一部分。如果$f$按@def:club-regressive的意义是回归函数，那么对一切$\alpha > 0$都有$f(\alpha) < \alpha$，而这是一个大集合。@fig:msbl-normal说明了定义所要求的内容。函数$f$的图像位于对角线下方，并且在一个大集合上它是一条水平线。

::: figure fig:msbl-normal {fig=f9-msbl-normal width=0.6}
一个取值小于自变量的函数$f$。对于正规超滤子，它在一个大集合上取同一个值$\gamma$。坐标轴上加粗的点就是这个集合中的点。
:::

还有一种用集合代替函数的等价形式。回想集合的对角交集$X_\alpha \subseteq \kappa$：它是所有满足以下条件的$\xi < \kappa$组成的集合：对每个$\alpha < \xi$，都有$\xi \in X_\alpha$。

::: proposition prop:msbl-diagonal (正规性与对角交集)
设$U$是不可数基数$\kappa$上的非主$\kappa$-完备超滤子。则$U$是正规的，当且仅当每个由$U$中的集合组成的序列$(X_\alpha)_{\alpha < \kappa}$的对角交集都在$U$中。
:::

::: proof
设$U$是正规的，且对每个$\alpha < \kappa$有$X_\alpha \in U$，令$X$为对角交集。假设$X \notin U$。对$\xi \notin X$，令$f(\xi)$为满足$\xi \notin X_\alpha$的最小$\alpha < \xi$。对$\xi \in X$，令$f(\xi) = 0$。那么对$\kappa \setminus X$中的所有$\xi$，都有$f(\xi) < \xi$。所以存在一个$\gamma$，使得$\{\xi : f(\xi) = \gamma\}$是大的。这个集合与$\kappa \setminus X$的交集是大的，并且它与$X_\gamma$不相交。所以$X_\gamma \notin U$，矛盾。

反过来，设$U$在对角交下封闭，且设$A = \{\alpha : f(\alpha) < \alpha\} \in U$。假设没有集合$\{\alpha : f(\alpha) = \gamma\}$是大的。那么对每个$\gamma < \kappa$都有$X_\gamma = \{\alpha : f(\alpha) \ne \gamma\} \in U$。这些集合的对角交集$X$是大的，所以存在$\alpha \in A \cap X$。对每个$\gamma < \alpha$，都有$\alpha \in X_\gamma$，所以$f(\alpha) \ne \gamma$。因此$f(\alpha) \ge \alpha$，这与$\alpha \in A$矛盾。
:::

来自@def:msbl-measurable的超滤子不一定是正规的（见问题1）。但我们总能把它修正。

## 每个可测基数都有正规超滤子

考虑函数$f : \kappa \to \kappa$。常数函数是“小的”。恒等函数不是“小的”：它在一个大集合上大于每个常数函数。思路是取一个≥所有常数函数的*最小*函数，并把它当作恒等函数。

::: theorem thm:msbl-normal (正规超滤子的存在性)
每一个可测基数都有一个正常超滤子。
:::

::: proof
设$U$是$\kappa$上的非主$\kappa$-完备超滤子。对$f, g : \kappa \to \kappa$，若$\{\xi : f(\xi) < g(\xi)\} \in U$，则记$f <_U g$。由第10.1节可知，不存在无穷序列$f_0 >_U f_1 >_U f_2 >_U \dots$，因为$U$是可数完备的。

*函数$h$。* 设$\mathcal{F}$为所有满足以下条件的$f : \kappa \to \kappa$组成的集合：对每个$\gamma < \kappa$，都有$\{\xi : f(\xi) > \gamma\} \in U$。恒等函数属于$\mathcal{F}$，因为$\{\xi : \xi \le \gamma\}$的元素少于$\kappa$个。所以存在$h \in \mathcal{F}$，使得没有$g \in \mathcal{F}$满足$g <_U h$。否则，我们可以逐步在$\mathcal{F}$中选出无穷下降序列。

*超滤子$D$。* 设$D$为$U$在$h$下的像：
$$ D = \{X \subseteq \kappa : h^{-1}(X) \in U\} . $$ {#eq:msbl-image}
原像保持交和补，所以$D$是$\kappa$上的$\kappa$-完备超滤子。对$\gamma < \kappa$，集合$h^{-1}(\{\gamma\})$与大集合$\{\xi : h(\xi) > \gamma\}$不相交。因此$\{\gamma\} \notin D$，且$D$是非主的。

*$D$是正规的。* 设$f : \kappa \to \kappa$满足$\{\alpha : f(\alpha) < \alpha\} \in D$。由$D$的定义，这意味着$\{\xi : f(h(\xi)) < h(\xi)\} \in U$，所以$f \circ h <_U h$。由$h$的选取，函数$f \circ h$不在$\mathcal{F}$中。所以存在$\gamma < \kappa$，使得$\{\xi : f(h(\xi)) \le \gamma\} \in U$，这意味着$\{\alpha : f(\alpha) \le \gamma\} \in D$。这个集合是集合$\{\alpha : f(\alpha) = \delta\}$的并，其中$\delta \le \gamma$。这样的集合少于$\kappa$个，所以其中一个属于$D$。
:::

证明在最后一步用了$\kappa$-完备性，用可数完备性找到了$h$。我们还会再见到函数$h$。在第10.5节中，超滤子$U$给出宇宙的超幂，在那里$h$表示序数$\kappa$。

正规超滤子中的集合长什么样？设$C$是$\kappa$中的闭无界集。那么每个正规超滤子都包含$C$（@exr:msbl-club）。所以正规超滤子中的每个集合都与每个闭无界集相交，因而是平稳的。

## 齐次集

对集合$A$和数$n$，设$[A]^n$为$A$的所有恰含$n$个元素的子集组成的集合，设$[A]^{<\omega}$为$A$的所有有限子集组成的集合。*着色*是定义在$[A]^n$或$[A]^{<\omega}$上的函数，其值称为颜色。若$[H]^n$中所有元素颜色相同，则称集合$H \subseteq A$对$[A]^n$的着色是*齐次的*。Ramsey定理（@thm:club-ramsey）说明：对自然数的二元组用有限种颜色着色时，存在无穷齐次集。

不可数集是否一定有不可数的齐次集？一般没有，即使只有两种颜色。

::: example ex:msbl-sierpinski (可数序数的二元组的一种着色)
选取$\aleph_1$个互不相同的实数$r_\alpha$，其中$\alpha < \omega_1$。对$\alpha < \beta < \omega_1$，若$r_\alpha < r_\beta$，就把二元组$\{\alpha, \beta\}$染成*白色*；若$r_\alpha > r_\beta$，就染成*黑色*。所以白色二元组表示两个顺序一致，黑色二元组表示不一致。我们断言：没有不可数的$H \subseteq \omega_1$是齐次的。

假设$H$是不可数的，且它的所有数对都是白色的。那么$\alpha \mapsto r_\alpha$在$H$上是递增的。对于$\alpha \in H$，令$\alpha'$为$H$的下一个元素。开区间$(r_\alpha, r_{\alpha'})$对于$\alpha \in H$均非空且两两不相交。每个区间都包含一个有理数，且这些有理数互不相同。因此$H$是可数的，矛盾。如果所有数对都是黑色的，则同样使用数字$-r_\alpha$。
:::

这种着色来自Wacław Sierpiński@sierpinski1933。它适用于至多$2^{\aleph_0}$个序数组成的任意集合的二元组。所以具有好划分性质的基数一定很大。对可测基数，我们能期望的最好性质成立，而且齐次集甚至属于该超滤子。

::: theorem thm:msbl-rowbottom (罗布特姆)
设$U$是$\kappa$上的一个正常超滤子，且设$\gamma < \kappa$。

1. 设$n \ge 1$且$F : [\kappa]^n \to \gamma$。则存在集合$H \in U$，它对$F$是齐次的。
2. 设$F : [\kappa]^{<\omega} \to \gamma$。则存在集合$H \in U$，使得对每个$n$，$[H]^n$中所有元素颜色相同。一个有限子集的颜色$H$只取决于其元素个数。
:::

::: proof
这是本节最难的证明，初读时可以跳过。

*第一部分。* 我们对$n$作归纳，其中$U$固定，并考虑所有函数$F$。对$n = 1$，函数$F$把$\kappa$分成至多$|\gamma|$部分。这少于$\kappa$，所以其中一部分是大的。

假定命题对$n$成立，并设$F : [\kappa]^{n + 1} \to \gamma$。对每个$\alpha < \kappa$，如下定义$x \in [\kappa]^n$中集合的着色$F_\alpha$：
$$ F_\alpha(x) = F(\{\alpha\} \cup x) \quad \text{if all elements of } x \text{ are above } \alpha, $$ {#eq:msbl-slice}
而对其他$x$令$F_\alpha(x) = 0$。由归纳假设，存在集合$H'_\alpha \in U$，它对$F_\alpha$是齐次的。令$H_\alpha = \{\xi \in H'_\alpha : \xi > \alpha\}$。这个集合也在$U$中。令$c(\alpha)$为$F_\alpha$在$[H_\alpha]^n$上的颜色。

函数$c : \kappa \to \gamma$把$\kappa$分成少于$\kappa$部分。所以存在颜色$c_0$和集合$A \in U$，使得对所有$\alpha \in A$都有$c(\alpha) = c_0$。令$X$为集合$H_\alpha$的对角交，并令$H = A \cap X$。由@prop:msbl-diagonal，集合$H$属于$U$。

我们证明$H$对$F$是齐次的。设$\alpha < \alpha_1 < \dots < \alpha_n$是$H$中的元素。对每个$i$，有$\alpha_i \in X$和$\alpha < \alpha_i$，所以$\alpha_i \in H_\alpha$。因此
$$ F(\{\alpha, \alpha_1, \dots, \alpha_n\}) = F_\alpha(\{\alpha_1, \dots, \alpha_n\}) = c(\alpha) = c_0 , $$
因为 $\alpha \in A$。

*第二部分。* 对每个$n \ge 1$，第1部分给出一个集合$H_n \in U$，它对$F$到$[\kappa]^n$上的限制是齐次的。令$H = \bigcap_{n \ge 1} H_n$。由于$U$是可数完备的，故$H \in U$。情形$n = 0$只涉及空集。
:::

@fig:msbl-rowbottom展示了从点到对的步骤。对于每个$\alpha$，超滤子选择一个位于$\alpha$右侧的大型集合$H_\alpha$，在此集合上$\alpha$仅看到一种颜色。对角交集合并了所有这些选择。

::: figure fig:msbl-rowbottom {fig=f9-msbl-rowbottom width=0.9}
逐步使对的着色保持恒定。$\alpha$行标记了$H_\alpha$中的点，这些点与$\alpha$构成单色配对。对角交点的点$\beta$在$\alpha < \beta$的所有行中都被标记。在最后一步，我们仅保留其所在行颜色相同的点。
:::

在$\mathbf{L}$中不存在这样的基数，正如我们将在第10.6节中看到的。事实上，那里只需一个较弱的划分性质：对第2部分中每种着色都有一个不可数的齐次集。弗雷德里克·罗伯托姆正是这样改进了斯科特定理[@rowbottom1971]。

::: check chk:msbl-normal
1. 设$U$是$\kappa$上的一个正常超滤子。设$f(\alpha) = \alpha + 1$，且令$D$为$U$在$f$下的像。证明$D$是非主的且$\kappa$-完备的，但不是正常的。（在$D$中的集合上，哪个函数是递减的？）
2. 在@thm:msbl-normal的证明中，若$U$已为正规，则$h$是什么？
3. 对于@ex:msbl-sierpinski的着色，@thm:msbl-rowbottom的证明在哪里失效？
4. @thm:msbl-rowbottom里能否有无穷多种颜色？能否有$\kappa$种颜色？
:::
