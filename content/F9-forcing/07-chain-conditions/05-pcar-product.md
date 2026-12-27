---
title: 乘积
---

在第六章中，一个偏序集一次添加许多实数。我们也可以一个一个地添加：先在$M$上添加一个通用实数$c_0$，再在$M[c_0]$上添加一个通用实数$c_1$。这两种做法相同吗？顺序重要吗？

::: definition def:pcar-product (偏序集的乘积)
设$\mathbb{P}$和$\mathbb{Q}$为力迫偏序集。它们的*积*$\mathbb{P} \times \mathbb{Q}$是所有满足$p \in \mathbb{P}$和$q \in \mathbb{Q}$的对$(p, q)$构成的集合，其序关系为
$$ (p, q) \le (p', q') \iff p \le p' \text{ and } q \le q' $$
以及最大元$(\mathbb{1}, \mathbb{1})$。用力迫偏序集的积来做力迫，称为**积力迫**。
:::

两对$(p, q)$和$(p', q')$相容，当且仅当$p$和$p'$相容，且$q$和$q'$相容。若$G$是$\mathbb{P}$上的滤子，且$H$是$\mathbb{Q}$上的滤子，则$G \times H$是$\mathbb{P} \times \mathbb{Q}$上的滤子。积上的每个滤子$K$都具有这种形式。
$$ G = \{p : (p, \mathbb{1}) \in K\} , \qquad H = \{q : (\mathbb{1}, q) \in K\} . $$
若 $(p, q) \in K$，则 $(p, \mathbb{1})$ 和 $(\mathbb{1}, q)$ 更大，因此 $p \in G$ 和 $q \in H$。反之，设 $p \in G$ 和 $q \in H$，则 $(p, \mathbb{1})$ 和 $(\mathbb{1}, q)$ 在 $K$ 中有公共扩展。它位于 $(p, q)$ 之下，因此为 $(p, q) \in K$。

::: theorem thm:pcar-product (乘法定理)
设$\mathbb{P}, \mathbb{Q} \in M$为力迫偏序集，且设$G \subseteq \mathbb{P}$和$H \subseteq \mathbb{Q}$。

1. 下列条件等价。
   - $G \times H$在$\mathbb{P} \times \mathbb{Q}$上关于$M$是通用的。
   - $G$在$\mathbb{P}$上关于$M$是通用的，且$H$在$\mathbb{Q}$上关于$M[G]$是通用的。
   - $H$在$\mathbb{Q}$上关于$M$是通用的，且$G$在$\mathbb{P}$上关于$M[H]$是通用的。
2. 在这种情况下 $M[G \times H] = M[G][H] = M[H][G]$。
3. 在这种情况下 $M[G] \cap M[H] = M$。
:::

::: proof
从积到$M[G]$这一步，我们对一个稠密集使用名称。反过来，我们取一个稠密集的第二坐标。第3部分考察一个具有最小秩的新集合。

*第1部分，从积到两步。* 设$G \times H$在$M$上是通用的。则$G$和$H$是滤子。若$D \in M$在$\mathbb{P}$中稠密，则$D \times \mathbb{Q}$在积中稠密，在$M$中也稠密。因此$G \times H$与它相交，且$G$与$D$相交。所以$G$在$M$上是通用的。

设$D \in M[G]$在$\mathbb{Q}$中稠密，且设$\dot{D}$是$D$的名称。存在某个$p_0 \in G$，它迫使$\dot{D}$在$\check{\mathbb{Q}}$中稠密。在$M$中，令
$$ E = \{(p, q) : p \le p_0 \text{ and } p \Vdash \check{q} \in \dot{D}\} . $$
我们断言$E$在$(p_0, \mathbb{1})$之下稠密。设$p_1 \le p_0$和$q_1 \in \mathbb{Q}$。则$p_1$迫使$\dot{D}$的某个元素位于$\check{q}_1$之下。由@lem:fnam-maximum和@lem:fnam-decide可知，存在$p_2 \le p_1$和$q_2 \le q_1$属于$\mathbb{Q}$，使得$p_2 \Vdash \check{q}_2 \in \dot{D}$。因此$(p_2, q_2) \in E$。由@prop:fpos-dense-below可知，存在一对$(p, q) \in E$，满足$p \in G$和$q \in H$。于是$q \in D$。所以$H$与$D$相交。

*第1部分，从两步到积。* 设$G$在$M$上是通用的，且$H$在$M[G]$上是通用的。设$D \in M$在$\mathbb{P} \times \mathbb{Q}$中稠密。在$M[G]$中，令
$$ D^* = \{q \in \mathbb{Q} : (p, q) \in D \text{ for some } p \in G\} . $$
它在$\mathbb{Q}$中稠密。设$q_0 \in \mathbb{Q}$。所有满足存在$q \le q_0$使$(p, q) \in D$成立的$p \in \mathbb{P}$组成的集合属于$M$，并且它在$\mathbb{P}$中稠密。所以$G$含有这样的元素$p$，且$q$属于$D^*$。现在，$H$与$D^*$在某个$q$处相交。存在$p \in G$满足$(p, q) \in D$。因此$G \times H$与$D$相交。

这证明了前两个命题等价。映射$(p, q) \mapsto (q, p)$是$\mathbb{P} \times \mathbb{Q}$到$\mathbb{Q} \times \mathbb{P}$在$M$中的同构。因此，第一个和第三个命题也等价。

*第二部分.* 模型$M[G][H]$包含$M$和$G \times H$，所以$M[G \times H] \subseteq M[G][H]$由@thm:fnam-extension得出。模型$M[G \times H]$包含$M$和$G$，因此也包含$M[G]$。它还包含$H$。所以$M[G][H] \subseteq M[G \times H]$。对于$M[H][G]$，证明相同。

*第3部分。* 假设$M[G] \cap M[H]$中有一个集合不属于$M$，令$x$为其中秩最小的一个。$x$的元素也属于两个模型，而这两个模型都是传递的，每个元素的秩都更小。因此$x \subseteq M$。令$A \in M$为集合族：它由所有秩小于$x$的秩的$M$组成。那么$x \subseteq A$。取$\sigma \in M^{\mathbb{P}}$和$\tau \in M^{\mathbb{Q}}$，使得$x = \sigma_G = \tau_H$。

配对$(p, \mathbb{1})$和$(\mathbb{1}, q)$把$\mathbb{P}$和$\mathbb{Q}$的名称变成乘积的名称，且取相同的值。因此，由@thm:fnam-truth，存在一个$p \in G$和一个$q \in H$，使得对$M$上每个包含$(p, q)$的泛滤子$G' \times H'$，都有$\sigma_{G'} = \tau_{H'}$。

我们证明：$p$对每个$a \in A$都决定$\check{a} \in \sigma$。若不成立，则存在$p_1, p_2 \le p$，满足$p_1 \Vdash \check{a} \in \sigma$和$p_2 \Vdash \check{a} \notin \sigma$。取一个$q' \le q$，使它决定$\check{a} \in \tau$。若$q'$强制$\check{a} \in \tau$，令$G' \times H'$为包含$(p_2, q') \in G' \times H'$的泛滤子。则$a \in \tau_{H'}$且$a \notin \sigma_{G'}$。这与$\sigma_{G'} = \tau_{H'}$矛盾。若$q'$强制$\check{a} \notin \tau$，我们以同样的方式使用$(p_1, q')$。

所以 $x = \{a \in A : p \Vdash \check{a} \in \sigma\}$。由 @thm:fnam-definability可知，该集合在 $M$中，矛盾。
:::

@fig:pcar-product给出了这一定理的模型。

::: figure fig:pcar-product {fig=f9-pcar-product width=0.7}
四个模型。每个箭头表示一次泛扩张，滤子写在箭头旁边。从$M$到顶部的两条路径得到同一个模型，中间两个模型的公共部分是$M$的集合。
:::

在第二步中，"over $M[G]$"这个词很重要。仅仅$H$在$M$上是泛的还不够。

::: pitfall
如果$G$在$M$上是无原子偏序集$\mathbb{P}$上的泛滤子，则$G \times G$不是$\mathbb{P} \times \mathbb{P}$上的泛滤子。集合$\{(p, q) : p \perp q\}$在$\mathbb{P} \times \mathbb{P}$中是稠密的，而$G$是滤子，因此$G \times G$不与它相交。用两步形式说：$G$属于$M[G]$，所以它不是$M[G]$上的泛滤子（@prop:fpos-not-in-model）。
:::

甚至存在$M$上的泛滤子$G$和$H$，使得$M$的任何泛扩张都不包含两者。@exr:pcar-no-amalgam构造了两个这样的滤子。

## 拆分由部分函数构成的偏序集

设 $I = I_0 \cup I_1$ 且其 $I_0, I_1$ 互不相交。映射 $p \mapsto (p \restriction I_0, p \restriction I_1)$ 是一个同构。
$$ \operatorname{Fn}(I, J, \kappa) \cong \operatorname{Fn}(I_0, J, \kappa) \times \operatorname{Fn}(I_1, J, \kappa) . $$ {#eq:pcar-split}

::: example ex:pcar-two-cohen (一个柯恩实数中的两个)
设$I = \omega$，设$I_0$为偶数，$I_1$为奇数。设$c$是$M$上的柯恩实数：$c = \bigcup G$，其中$G$是$\operatorname{Fn}(\omega, 2)$上的泛滤子。设$c_0(n) = c(2n)$和$c_1(n) = c(2n + 1)$。例如，若$c$以$0, 1, 1, 0, 1, 1, 0, 0$开头，则$c_0$以$0, 1, 1, 0$开头，$c_1$以$1, 0, 1, 0$开头。

乘积的每一半都同构于$\operatorname{Fn}(\omega, 2)$。由@thm:pcar-product，$c_0$是$M$上的柯恩实数，$c_1$是$M[c_0]$上的柯恩实数。同样成立的是，$c_0$是$M[c_1]$上的柯恩实数。最后，$M[c] = M[c_0][c_1]$和$M[c_0] \cap M[c_1] = M$。

现在反过来说。如果先添加一个柯恩实数，再在新模型上添加第二个，那么一个柯恩实数就完成了两个的工作。在$M[c_0]$之后，总还有一个实数在后面：$M \subsetneq M[c_0] \subsetneq M[c]$。
:::

同样地，$\operatorname{Fn}(\omega_2 \times \omega, 2)$在每个$\alpha < \omega_2$处分裂为$\alpha$之前的行和其余的行。于是$M[G]$是$M[G_\alpha]$的扩张，其中$G_\alpha$知道前$\alpha$行，而第$g_\alpha$行是$M[G_\alpha]$上的柯恩实数。第8章和第11章反复用到这一点。$M[G]$中的一个集合常常已经属于某个小部分的模型，而偏序集的其余部分仍是同类偏序集。

::: check chk:pcar-product
1. 设$\mathbb{Q}$只有元素$\mathbb{1}$。@thm:pcar-product说明了什么？
2. 在@ex:pcar-two-cohen中，令$d(n) = c_0(n) + c_1(n)$模$2$。证明$d \notin M[c_0]$。
3. 两个$\kappa$-闭偏序集的乘积是否也是$\kappa$-闭的？
4. 设$c$是一个柯恩实数，且设$c'(n) = 1 - c(n)$。$c'$是$M$上的柯恩实数吗？是$M[c]$上的柯恩实数吗？
:::
