---
title: 闭且分配的偏序集
---

链条件在某个阶段之后保护基数。现在我们保护基数直到某个阶段为止。

::: definition def:pcar-closed (闭偏序集)
设$\kappa$为无限基数。如果对每个序数$\beta < \kappa$和$\mathbb{P}$中的每个递减序列$(p_\xi)_{\xi < \beta}$，都存在一个$q \in \mathbb{P}$，使得对所有$\xi < \beta$都有$q \le p_\xi$，那么强制偏序集$\mathbb{P}$是 **κ-闭** 的。（递减指：当$\xi < \eta$时，有$p_\eta \le p_\xi$。）一个$\omega_1$-闭的偏序集也称 *$\sigma$-闭*。
:::

每一个偏序集都是$\omega$-闭的。在$\sigma$-闭的偏序集中，每个递减序列$p_0 \ge p_1 \ge \dots$都有下界。@fig:pcar-closed展示了如何构建更长的序列：在极限步骤上取下界。

::: lemma lem:pcar-fn-closed (部分函数)
若$\kappa$是正则无限基数，则$\operatorname{Fn}(I, J, \kappa)$是$\kappa$-闭的。
:::

::: proof
设$(p_\xi)_{\xi < \beta}$随$\beta < \kappa$递减，且设$q = \bigcup_{\xi < \beta} p_\xi$。任意两个$p_\xi$都是某一函数的部分，因此$q$是一个函数。它是少于$\kappa$个大小小于$\kappa$的集合的并集。由于$\kappa$是正则的，故$|q| < \kappa$。
:::

::: figure fig:pcar-closed {fig=f9-pcar-closed width=0.92}
一个从左到右画出的$\sigma$-闭偏序集上的递减序列。条件$p_{n + 1}$决定函数$\dot{f}$的一个新值。下界$p_\omega$同时决定所有值$\dot{f}(0), \dot{f}(1), \dots$，序列在它下方继续。
:::

## 新函数

偏序集必须满足什么条件，才不会在小序数上出现新函数？对于名称$\dot{f}$，决定$\dot{f}(\xi)$的条件构成开稠密集$D_\xi$。决定所有值的条件是每个$D_\xi$的成员。因此，我们需要许多开稠密集的公共成员。

::: definition def:pcar-distributive (分配偏序集)
设 $\kappa$ 为一个无限基数。forcing poset $\mathbb{P}$ 是 **κ-分配的**，当且仅当对任意一族开稠密集 $(D_\xi)_{\xi < \beta}$，满足 $\beta < \kappa$ 时，其交集 $\bigcap_{\xi < \beta} D_\xi$ 为稠密集。
:::

交集也是开的。并非所有书都这样计数：有的书把这个名称用于$\kappa$个集合，我们则用于少于$\kappa$个集合。

::: proposition prop:pcar-distributive (闭的、分配的、不添新函数)
设$\kappa$是$M$中的无限基数，设$\mathbb{P} \in M$是强制偏序集。

1. 如果$\mathbb{P}$在$M$中是$\kappa$-闭的，则它在$M$中是$\kappa$-分配的。
2. 设$\mathbb{P}$在$M$中是$\kappa$-分配的，设$G$在$\mathbb{P}$上关于$M$是泛型的，设$\beta < \kappa$和$B \in M$。那么$M[G]$中的每个函数$f: \beta \to B$都在$M$中。
3. 若$\mathbb{P}$是分离的，且第2部分的结论对所有$G$、$\beta < \kappa$和$B$成立，则$\mathbb{P}$在$M$中是$\kappa$-分配的。
:::

::: proof
*第一部分.* 我们在 $M$ 中工作。设 $(D_\xi)_{\xi < \beta}$ 是开稠密集，且满足 $\beta < \kappa$，并设 $p \in \mathbb{P}$。通过递归，使用选择函数，我们构造一个递减序列 $(p_\xi)_{\xi \le \beta}$。设 $p_0 = p$，并设 $p_{\xi + 1} \le p_\xi$ 是 $D_\xi$ 中的一个元素。若 $\xi \le \beta$ 是极限序数，则序列 $(p_\eta)_{\eta < \xi}$ 的长度为 $\xi < \kappa$，我们令 $p_\xi$ 为其一个下界。于是对每个 $\xi < \beta$，都有 $p_\beta \le p_{\xi + 1} \in D_\xi$。由于 $D_\xi$ 是开集，故有 $p_\beta \in D_\xi$。因此 $p_\beta \le p$ 在交集中。

*第二部分.* 设 $\dot{f}$ 为 $f$ 的名称，且让 $p \in G$ 强制 $\dot{f}$ 是从 $\check{\beta}$ 到 $\check{B}$ 的函数。对于 $\xi < \beta$，设 $D_\xi$ 为满足 $q \in \mathbb{P}$ 的所有 $q \perp p$ 的集合，或存在某个 $b \in B$ 使得 $q \le p$ 且 $q \Vdash \dot{f}(\check{\xi}) = \check{b}$。根据 @thm:fnam-definability，序列 $(D_\xi)_{\xi < \beta}$ 属于 $M$。每个 $D_\xi$ 都是开集。它是稠密的：设 $r \in \mathbb{P}$。若 $r \perp p$，则 $r \in D_\xi$。若不然，取 $r$ 与 $p$ 的公共扩展，并通过 @lem:fnam-decide 扩展为一个决定值的条件。

所以$D = \bigcap_{\xi < \beta} D_\xi$是稠密的，并且存在一个$q \in G \cap D$。由于$q$和$p$都属于$G$，它们是相容的。因此$q$决定了$\dot{f}$的所有值。对于每一个$\xi < \beta$，值$f(\xi)$是具有性质$q \Vdash \dot{f}(\check{\xi}) = \check{b}$的唯一$b \in B$。这定义了$f$在$M$中的值。

*第三部分。* 设$(D_\xi)_{\xi < \beta} \in M$是开稠密集，且$\beta < \kappa$，并设$p \in \mathbb{P}$。由@lem:fpos-maximal-antichain，对每个$\xi$在$M$中选出最大反链$A_\xi \subseteq D_\xi$。设$G$是满足$p \in G$的泛型元。对每个$\xi$，集合$G \cap A_\xi$恰好有一个元素$f(\xi)$。函数$f: \beta \to \mathbb{P}$在$M[G]$中，因此也在$M$中。存在某个$r \in G$满足$r \le p$，它强制对所有$\xi < \beta$都有$\check{f}(\check{\xi}) \in \dot{G}$。因此，$r$的每个扩张都与$f(\xi)$相容。由于$\mathbb{P}$是分离的，所以$r \le f(\xi) \in D_\xi$。于是对每个$\xi < \beta$都有$r \in D_\xi$，且$r \le p$。
:::

对于分离偏序集，“$\kappa$-分配”与“在$\kappa$以下的序数上没有新增函数”是等价的。没有“分离”这一条件时，这可能不成立。考虑$\mathbb{P} = \{q_0, q_1, q_2, \dots\}$与$q_0 > q_1 > q_2 > \dots$。这个偏序集不添加新元素，但开稠密集合$D_n = \{q_m : m \ge n\}$的交集为空。

::: theorem thm:pcar-closed (闭偏序集保持 κ 以内的基数)
设$\kappa$是$M$中的无限基数，设$\mathbb{P} \in M$是$M$中$\kappa$-闭的，设$G$是在$\mathbb{P}$上关于$M$的泛型元。

1. 如果$\beta < \kappa$是序数，$B \in M$，且$f \in M[G]$是从$\beta$到$B$的函数，则$f \in M$。
2. 对于$M$中的每个基数$\mu < \kappa$，模型$M$和$M[G]$具有相同的$\mu$的子集。
3. 一个序数$\mu \le \kappa$是$M[G]$的基数，当且仅当它是$M$的基数。
4. 若$\lambda \in M$是极限序数且$\operatorname{cf}^M(\lambda) \le \kappa$，则$\operatorname{cf}^{M[G]}(\lambda) = \operatorname{cf}^M(\lambda)$。

这一切对每个在$M$中是$\kappa$-分配的偏序集都成立。
:::

::: proof
*第 1 部分* 即@prop:pcar-distributive。*第 2 部分* 随之成立，因为$\mu$的子集由从$\mu$到$2$的函数给出。

*第三部分.* 设$\mu \le \kappa$是$M$的一个基数，且在$M[G]$中存在从某个$\beta < \mu$到$\mu$的函数$f$。则由第1部分可知$f \in M$，而$\mu$不是$M$的基数。这产生矛盾。另一方向可直接从第7.1节得出。

*第四部分.* 设 $\beta = \operatorname{cf}^{M[G]}(\lambda)$。则 $\beta \le \operatorname{cf}^M(\lambda) \le \kappa$。若 $\beta = \kappa$，则两者均为 $\kappa$。若 $\beta < \kappa$，则由第1部分可知，从 $\beta$ 到 $\lambda$ 在 $M[G]$ 中的一个紧致函数属于 $M$。因此 $\operatorname{cf}^M(\lambda) \le \beta$。
:::

$\kappa = \omega_1$包含@thm:cnch-force-ch的第一部分。

## κ 的新子集

现在我们把两种方法结合起来。固定一个正则基数$\kappa$。偏序集$\operatorname{Fn}(\lambda \times \kappa, 2, \kappa)$添加$\lambda$个$\kappa$的新子集。它是$\kappa$-闭的，所以不超过$\kappa$的基数是安全的。它具有$(2^{<\kappa})^+$-cc。如果$2^{<\kappa} = \kappa$，这就是$\kappa^+$-cc，从$\kappa^+$起的所有基数也都是安全的。两个部分正好衔接，如@fig:pcar-spectrum的第一行所示。

::: figure fig:pcar-spectrum {fig=f9-pcar-spectrum width=0.95}
$M$中的无限基数排成一行。闭性保护不超过$\kappa$的基数，链条件保护从$\theta$起的基数。上方：$\theta = \kappa^+$，所有基数都保留。下方：$\theta = \kappa^{+3}$。间隙中的两个基数不受保护，存在使它们消失的偏序集。
:::

::: theorem thm:pcar-add-subsets (添加 κ 的 λ 个子集)
设$\kappa$为一个无穷正则基数，满足$M$且$2^{<\kappa} = \kappa$在$M$中，设$\lambda \ge \kappa$为一个满足$M$的基数。设$\mathbb{P} = \operatorname{Fn}(\lambda \times \kappa, 2, \kappa)^M$，且$G$关于$\mathbb{P}$在$M$上是广义的。

1. $M$与$M[G]$具有相同的基数，并且$M$中每个极限序数在两个模型中的共尾数相同。
2. 如果$\mu < \kappa$是$M$的基数，那么$\mu$在$M$和$M[G]$中的子集相同。
3. $2^\kappa \ge \lambda$在$M[G]$中成立。
4. 若$\lambda^\kappa = \lambda$在$M$中，则$2^\kappa = \lambda$在$M[G]$中成立。
:::

::: proof
*第1和第2部分。* 我们在$M$中使用@lem:pcar-fn-closed和@cor:pcar-fn。这个偏序集是$\kappa$-闭的，并且具有$\kappa^+$-cc，因为$(2^{<\kappa})^+ = \kappa^+$。由@thm:pcar-closed可知，不超过$\kappa$的基数仍是基数，不超过$\kappa$的共尾数也不变。由@thm:pcar-cc，取$\theta = \kappa^+$，从$\kappa^+$起同样成立。在$M$中，$\kappa$与$\kappa^+$之间没有基数。第2部分是@thm:pcar-closed的第2部分。

*第三部分。* 函数 $g = \bigcup G$ 从 $\lambda \times \kappa$ 映射到 $2$。对于 $\alpha < \lambda$，令 $g_\alpha(\xi) = g(\alpha, \xi)$。令 $\alpha \ne \beta$，且令 $D_{\alpha \beta}$ 为满足条件 $p$ 的集合，其中存在一个 $\xi < \kappa$，满足 $p(\alpha, \xi) \ne p(\beta, \xi)$，且两者均有定义。它属于 $M$。它是稠密的：$|p| < \kappa$，因此对于某个 $\xi < \kappa$，$(\alpha, \xi)$ 和 $(\beta, \xi)$ 都不在 $\operatorname{dom}(p)$ 中，我们可以为它们赋予不同的值。因此 $g_\alpha \ne g_\beta$。在 $M[G]$ 中有 $\lambda$ 个从 $\kappa$ 到 $2$ 的不同函数。

*第四部分.* 在$M$中，每个条件要么为空，要么是来自$\kappa$到$(\lambda \times \kappa) \times 2$的函数的值域。所以$|\mathbb{P}| \le \lambda^\kappa = \lambda$。由@prop:pcar-power-bound可知，在$M[G]$中有$2^\kappa \le |\lambda^\kappa| = \lambda$，其中$\lambda^\kappa$在$M$中计算得出。
:::

对于$\kappa = \omega$，条件$2^{<\omega} = \omega$始终成立，我们再次得到@thm:cnch-not-ch和@thm:cnch-continuum。

::: example ex:pcar-aleph-three (ℵ₃ 对应于 ℵ₁ 的幂值。)
设GCH在$M$中成立，且$\mathbb{P} = \operatorname{Fn}(\omega_3 \times \omega_1, 2, \omega_1)^M$。因此$\kappa = \omega_1$和$\lambda = \omega_3$。我们检验$M$中的假设。首先，由CH得$2^{<\omega_1} = 2^{\aleph_0} = \aleph_1$。其次，由@prop:cof-gch-powers得$\aleph_3^{\aleph_1} = \aleph_3$，因为$\aleph_1 < \operatorname{cf} \aleph_3$。所以：

- $\mathbb{P}$对可数序列封闭，且具有$\omega_2$-cc；
- $M$和$M[G]$具有相同的基数和相同的实数，因此在$M[G]$中连续统假设成立；
- $2^{\aleph_1} = \aleph_3$在$M[G]$中。

所以$2^{\aleph_0} = \aleph_1$不能决定$2^{\aleph_1}$。这是第八章东斯顿定理的第一个情形。
:::

::: example ex:pcar-lost (另一个模型上的相同偏序集)
现在将 $2^{\aleph_0} = \aleph_2$ 代入 $M$，并取相同的偏序集 $\mathbb{P} = \operatorname{Fn}(\omega_3 \times \omega_1, 2, \omega_1)^M$。它仍然具有 $\sigma$-闭性。因此 $\omega_1$ 被保持，没有新的实数产生。但 $2^{<\omega_1} = \aleph_2$，我们仅得到 $\omega_3$-cc。基数 $\aleph_2$ 位于这个空隙中。

它已丢失。设 $x \in 2^\omega \cap M$。一个条件 $p$ 是可数的，因此存在一个极限序数 $\gamma < \omega_1$，使得 $p$ 在任何 $(0, \gamma + n)$ 处均未定义。我们可以扩展 $p$，使得对所有 $n$ 有 $p(0, \gamma + n) = x(n)$。所以在 $M[G]$ 中，每个实数 $x$ 都出现在行 $g_0$ 的某个极限序数 $\gamma$ 处，且 $\gamma \mapsto (g_0(\gamma + n))_{n \in \omega}$ 是从 $\omega_1$ 的一个子集到 $2^\omega \cap M$ 的映射。该集合在 $M$ 中有 $\aleph_2$ 个元素。因此 $|\omega_2^M| = \aleph_1$ 在 $M[G]$ 中成立。

由$\omega_3$-cc，没有别的序数丢失。$M[G]$的前几个基数是$\omega$、$\omega_1^M$、$\omega_3^M$、$\omega_4^M$，并且CH在$M[G]$中成立。因此，定理的第1部分不成立。第3部分的证明仍给出$\omega_3^M$个$\omega_1$的不同子集。但$\omega_3^M$现在只是$\omega_2$，所以我们得到的结论不超过$2^{\aleph_1} \ge \aleph_2$。一般而言，对正则的$\kappa$，偏序集$\operatorname{Fn}(\kappa, 2, \kappa)$使$2^{<\kappa}$成为大小为$\kappa$的序数。
:::

::: check chk:pcar-closed
1. 为什么$\operatorname{Fn}(I, 2, \aleph_\omega)$与$I$是无限的，而$|I| \ge \aleph_\omega$不是$\aleph_\omega$-闭的？
2. 一个具有ccc的$\sigma$-闭偏序集有意思吗？请使用@exr:pcar-closed-antichain。
3. 设 GCH 在 $M$中成立。哪些基数 $\lambda$满足第4部分的假设，针对 $\kappa = \omega_2$，在 $\aleph_3$、$\aleph_\omega$、$\aleph_{\omega + 1}$、$\aleph_{\omega_1}$ 和 $\aleph_{\omega_3}$之中？
4. 若没有新增实数，偏序集@ex:pcar-aleph-three增加了哪些新集合？
:::
