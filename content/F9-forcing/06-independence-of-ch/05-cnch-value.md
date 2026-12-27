---
title: 精确值
---

设$M$成立，再添加$\aleph_2$行。根据前一节，$M[G]$的连续统至少为$\aleph_2$。它可能等于$\aleph_5$吗？这些行并非唯一的新增实数：由两行可构造其和，由所有行可构造出更多实数。因此，我们从上方计数$M[G]$中的所有实数。我们无法在$M$中计数它们，但可以计数它们的“名称”。

## 数名字

回顾第5.7节的内容，一个集合$\omega$的良名由每个$n \in \omega$对应的一个反链$C_n$给出。集合$M[G]$中的每个子集$\omega$都是$M$中良名的取值@prop:fnam-nice-names。现在ccc再次发挥作用。反链是一个可数条件集，因此这样的集合数量不多。

::: theorem thm:cnch-continuum (连续性的值)
设$\kappa$为一个无穷基数，满足$M$，且$\kappa^{\aleph_0} = \kappa$在$M$中成立。设$G$是关于$\operatorname{Fn}(\kappa \times \omega, 2)$在$M$上的广义集合。则$M[G]$与$M$具有相同的基数，且
$$ 2^{\aleph_0} = \kappa \quad \text{is true in } M[G] . $$
:::

::: proof
由@thm:cnch-not-ch可知，基数相同且$2^{\aleph_0} \ge \kappa$在$M[G]$中。我们证明$2^{\aleph_0} \le \kappa$在$M[G]$中。

我们按$M$计数。一个条件是$\kappa \times \omega \times 2$的一个有限子集，是一个大小为$\kappa$的集合。一个大小为$\kappa$的无限集有$\kappa$个有限子集，由@thm:crd-hessenberg和并集上界可得。因此$|\mathbb{P}| = \kappa$。每个反链是$\mathbb{P}$的一个可数子集，由@prop:cnch-ccc可知。一个非空可数子集是某个函数$\omega \to \mathbb{P}$的像，因此反链的数量至多为$\kappa^{\aleph_0} = \kappa$。集合$\omega$的一个好名字是序列$(C_n)_{n \in \omega}$的反链。因此好名字的数量至多为$\kappa^{\aleph_0} = \kappa$。设$(\nu_\xi : \xi < \kappa)$为所有这些好名字的列表，按$M$排列。

这份列表和$G$在$M[G]$中，所以映射$\xi \mapsto (\nu_\xi)_G$在$M[G]$中。由@prop:fnam-nice-names可知，$\omega$在$M[G]$中的每一个子集都是其一个值。因此在$M[G]$中存在从$\kappa$到$\mathcal{P}(\omega)$的满射，且$2^{\aleph_0} \le \kappa$。
:::

证明有两方面。行给出$\kappa$个实数，名称最多允许$\kappa^{\aleph_0}$个。假设$\kappa^{\aleph_0} = \kappa$使两方面相等。它不能省略：$(2^{\aleph_0})^{\aleph_0} = 2^{\aleph_0}$是ZFC的一个定理。所以如果$2^{\aleph_0} = \kappa$在$M[G]$中，则$\kappa^{\aleph_0} = \kappa$也在其中。从$\omega$到$\kappa$的函数在$M$中属于$M[G]$中的那些函数，基数相同。因此$\kappa^{\aleph_0} = \kappa$在$M$中也成立。

## 攀登至 $\aleph_{17}$

哪些基数满足$\kappa^{\aleph_0} = \kappa$中的$M$？如果$M$中成立连续统假设，则前几类满足该条件。

::: example ex:cnch-seventeen ($\aleph_{17}$的$\aleph_0$次方)
我们在$M$中工作，并假设连续性假设CH。
$$ \aleph_1^{\aleph_0} = (2^{\aleph_0})^{\aleph_0} = 2^{\aleph_0} = \aleph_1 . $$
哈代-拉马努金公式（@thm:cof-hausdorff）结合$\beta = 0$表示$\aleph_{n + 1}^{\aleph_0} = \aleph_{n + 1} \cdot \aleph_n^{\aleph_0}$。因此我们可以逐步推进：
$$ \aleph_2^{\aleph_0} = \aleph_2 \cdot \aleph_1^{\aleph_0} = \aleph_2 \cdot \aleph_1 = \aleph_2, \qquad \aleph_3^{\aleph_0} = \aleph_3 \cdot \aleph_2^{\aleph_0} = \aleph_3 \cdot \aleph_2 = \aleph_3 . $$
经过$16$步从$\aleph_1$得到$\aleph_{17}^{\aleph_0} = \aleph_{17}$。所以$\operatorname{Fn}(\omega_{17}^M \times \omega, 2)$使$2^{\aleph_0} = \aleph_{17}$在$M[G]$中成立。

我们再用这些数字来计数。有$\aleph_{17}$个条件，每个反链都是可数的。因此反链的个数至多为$\aleph_{17}^{\aleph_0} = \aleph_{17}$，而反链序列的个数至多为$\aleph_{17}^{\aleph_0} = \aleph_{17}$。
:::

若GCH在$M$中成立，则@prop:cof-gch-powers的第3部分回答了问题：$\kappa^{\aleph_0} = \kappa$对每个具有不可数紧致性的无穷基数$\kappa$。

::: corollary cor:cnch-values (许多值)
假设 ZF 一致。

1. 对每个自然数$n \ge 1$，理论ZFC加上$2^{\aleph_0} = \aleph_n$是一致的。
2. ZFC 加上 $2^{\aleph_0} = \aleph_{\omega + 1}$是一致的。
:::

::: proof
由@thm:gchl-consistency可知，ZFC 加上 GCH 是一致的。我们采用@thm:fnam-consistency的形式，以 ZFC 加上 GCH 作为基础理论，如其证明后的文字所示。于是设$M$为一个可数的传递模型，满足 ZFC 加上 GCH 的一组有限公理，且该组公理足够长。设$\kappa$为$\omega_n^M$或$\omega_{\omega + 1}^M$。它在$M$中是正则的，因为它是$M$的后继基数，所以$\operatorname{cf} \kappa > \omega$。对于$n = 1$，这属于情形$\kappa = \omega_1^M$。所以$\kappa^{\aleph_0} = \kappa$在$M$中成立，且$2^{\aleph_0} = \kappa$在$M[G]$中成立。由@thm:cnch-ccc-cardinals可知，$\kappa$在基数列表中的位置在$M[G]$中不变。
:::

## 一个永远不会出现的值

看@fig:cnch-values。在$\aleph_n$和$\aleph_{\omega + 1}$之间有$\aleph_\omega$，它不在列表中。没有任何强迫可以产生它：ZFC 证明了$2^{\aleph_0} \ne \aleph_\omega$（@cor:cof-continuum-not-aleph-omega）。原因在于柯尼希定理：$2^{\aleph_0}$的共尾数不可数（@cor:cof-cof-power），而$\aleph_\omega$是可数集合$\aleph_n$的上确界。

::: figure fig:cnch-values {fig=f9-cnch-values width=0.95}
到$\aleph_{\omega + 1}$为止的无穷基数。实心圆点标记连续统在某些扩张中取到的值。值$\aleph_0$和$\aleph_\omega$不可能，前者由康托尔定理得出，后者由柯尼希定理得出。
:::

如果我们使用$\aleph_\omega$行会怎样？没人阻止我们，这个偏序集具有ccc性质。

::: example ex:cnch-aleph-omega ($\aleph_\omega$行)
设 GCH 在$M$中成立，且$\kappa = \omega_\omega^M$。在$M[G]$中，由@thm:cnch-not-ch可得$2^{\aleph_0} \ge \aleph_\omega$。由于$2^{\aleph_0} \ne \aleph_\omega$，甚至有$2^{\aleph_0} \ge \aleph_{\omega + 1}$。反方向我们像之前那样数名字。在$M$中有$\aleph_\omega$个条件，至多有$\aleph_\omega^{\aleph_0}$个好名字。由@prop:cof-gch-powers的第 2 部分可知，这个数在$M$中是$\aleph_{\omega + 1}$，因为$\operatorname{cf} \aleph_\omega = \omega$。所以$2^{\aleph_0} = \aleph_{\omega + 1}$在$M[G]$中成立。

我们放入$\aleph_\omega$个实数，得到$\aleph_{\omega + 1}$个实数。多出来的实数由名字产生：一个好名字选取可数多个条件，而条件的可数子集多于$\aleph_\omega$个。
:::

有$\aleph_{\omega + 1}$行时，其值也是$\aleph_{\omega + 1}$。因此不同的偏序集可能产生相同的连续统。

科恩定理现在以这种形式完整了：*连续统可以是柯尼希定理所允许的每个基数*，只要我们从 GCH 出发并加足够多的行。更确切地说，如果 GCH 在$M$中成立，且$\kappa$是$M$中的基数并满足$\operatorname{cf} \kappa > \omega$，那么$2^{\aleph_0} = \kappa$在$M[G]$中成立。索洛维在一篇短文里用标题陈述了这个一般结果：连续统“可以是一切本应是的值”[@solovay1965]。第八章同时提出关于$2^{\aleph_1}$、$2^{\aleph_2}$以及所有其他正则基数的同样问题。

::: pitfall
该定理在$M$中计数，并涉及$M[G]$。添加$\kappa$行并不总是得到$2^{\aleph_0} = \kappa$。如果$2^{\aleph_0} = \aleph_5$在$M$中，且我们添加$\aleph_2$行，则$M[G]$的连续统至少为$\aleph_5$：$M$的实数依然存在，且基数相同。
:::

::: check chk:cnch-value
1. 设$2^{\aleph_0} = \aleph_5$在$M$中成立。多少行能得到$2^{\aleph_0} = \aleph_9$？为什么对这个行数，$\kappa^{\aleph_0} = \kappa$在$M$中成立？
2. 设 CH 在$M$中成立。一行——也就是$\operatorname{Fn}(1 \times \omega, 2)$——有多少个关于$\omega$的子集的好名字？扩张中$2^{\aleph_0}$是多少？
3. 下列基数$\aleph_{\omega + \omega}$、$\aleph_{\omega_1}$、$\aleph_{\omega_1 + \omega}$、$\aleph_{\omega_1 + 1}$中，哪一个可以是连续统的值？
4. @thm:cnch-continuum的证明在哪里用到反链可数？若没有这一条件，计数会给出什么？
:::
