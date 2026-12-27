---
title: 一个应用：Ax-格罗滕迪克定理
---

本节利用$\mathrm{ACF}_p$的完备性和紧致性，证明关于$\mathbb{C}$上多项式的一个定理。*多项式映射*$f \colon \mathbb{C}^n \to \mathbb{C}^n$是映射$f = (f_1, \dots, f_n)$，其中每个$f_i$都是关于$n$个变量的复系数多项式。映射$x \mapsto x^2$把$\mathbb{C}$映到自身，它是满射但不是单射。该定理说，反方向总是成立。

::: proposition prop:dfn-ax-grothendieck (Ax-格罗滕迪克)
每一个单射多项式映射$f \colon \mathbb{C}^n \to \mathbb{C}^n$都是满射。
:::

::: lean prop:dfn-ax-grothendieck
:::

证明通过有限域进行，如@fig:dfn-ax-grothendieck所示。对于有限集合，该命题即为抽屉原理。$\mathbb{F}_p$的代数闭包是若干有限域的并集，因此该命题在此成立。完备性将其推广到所有$\mathrm{ACF}_p$的模型，紧致性则将其从大$p$推广到特征$0$。

::: figure fig:dfn-ax-grothendieck {fig=f2-dfn-ax-grothendieck width=0.95}
证明@prop:dfn-ax-grothendieck的思路。每条箭头表示将句子$\sigma_{n,d}$向右推进一步所使用的工具。
:::

## 句子

$f$的系数不是$\mathcal{L}_{\mathrm{ring}}$的符号，所以我们用量词表示它们。固定$n$和$d$。关于变量$x_1, \dots, x_n$、次数不超过$d$的单项式$m_1, \dots, m_N$只有有限多个。对于满足$i \leq n$和$j \leq N$的变量$c_{i,j}$，令$f_i(\bar{x})$为项$c_{i,1} m_1 + \dots + c_{i,N} m_N$。令$\sigma_{n,d}$为句子
$$
\forall \bar{c} \, \Big( \forall \bar{x} \, \forall \bar{y} \, \big( \textstyle\bigwedge_{i} f_i(\bar{x}) = f_i(\bar{y}) \to \bigwedge_{i} x_i = y_i \big) \to \forall \bar{z} \, \exists \bar{x} \, \textstyle\bigwedge_{i} f_i(\bar{x}) = z_i \Big) ,
$$
其中$\bar{c}$列出了所有$c_{i,j}$，每个合取式对$i = 1, \dots, n$取合取。域$K$满足$\sigma_{n,d}$，当且仅当每个次数不超过$d$的单射多项式映射$K^n \to K^n$都是满射。因此@prop:dfn-ax-grothendieck表示：对所有的$n$和$d$，$\mathbb{C} \models \sigma_{n,d}$成立。

## 有限域及其并集

::: lemma lem:dfn-ax-finite
设$L$为有限域。每个单射多项式映射$L^n \to L^n$都是满射。因此$L \models \sigma_{n,d}$对所有$n$和$d$成立。
:::

::: proof
集合$L^n$是有限的，而从有限集到自身的单射是满射。
:::

设$p$是素数，$K_p$是$\mathbb{F}_p$的代数闭包。我们用代数中的一个事实：$K_p$的每个有限子集都包含在$K_p$的一个有限子域中。$K_p$的每个元素都是以$\mathbb{F}_p$中元素为系数的多项式的根，而有限多个这样的根生成一个在$\mathbb{F}_p$上有限维的域，它是有限域。

::: lemma lem:dfn-ax-closure
对于每个素数$p$，$K_p \models \sigma_{n,d}$对所有$n$和$d$成立。因此$\mathrm{ACF}_p \models \sigma_{n,d}$。
:::

::: proof
设$f \colon K_p^n \to K_p^n$是单射多项式映射，且设$\bar{b} \in K_p^n$。令$L$为$K_p$的一个有限子域，它包含$f$的系数和$\bar{b}$的坐标。$L$中元素的和与积都在$L$中，所以$f$把$L^n$映到$L^n$，且这个限制是单射。由@lem:dfn-ax-finite，它是满射，所以存在$\bar{a} \in L^n$使$\bar{b} = f(\bar{a})$成立。这就证明了$K_p \models \sigma_{n,d}$。

域 $K_p$是 $\mathrm{ACF}_p$的一个模型，$\mathrm{ACF}_p$由 @prop:dfn-acf-complete完备。所以 $\neg \sigma_{n,d} \notin \mathrm{ACF}_p$，因此 $\sigma_{n,d} \in \mathrm{ACF}_p$。
:::

## 从特征 p 到特征 0

::: lemma lem:dfn-lefschetz (Lefschetz 原理)
对于$\mathcal{L}_{\mathrm{ring}}$中的每一个句子$\sigma$，这些命题是等价的。

1. $\mathbb{C} \models \sigma$.
2. $\mathrm{ACF}_0 \models \sigma$.
3. 存在一个数 $N$，使得对每个素数 $p > N$都有 $\mathrm{ACF}_p \models \sigma$。
4. 对无穷多个素数$p$，$\mathrm{ACF}_p \models \sigma$成立。
:::

::: proof
(1) 与 (2) 由 @prop:dfn-complete-iff-equivalent等价，因为 $\mathrm{ACF}_0$是完备的，且 $\mathbb{C}$是它的模型。

由（2）到（3）。集合$F \cup \{\alpha_n : n \geq 1\} \cup \{\neg \chi_n : n \geq 1\}$蕴含$\sigma$。由@cor:lsk-compactness-consequence可知，有限子集也具有这一性质，且该子集包含于$F \cup \{\alpha_n : n \geq 1\} \cup \{\neg \chi_n : n \leq N\}$中，其中$N$为某整数。一个满足$\mathrm{ACF}_p$且包含$p > N$的模型满足这些句子，因此也满足$\sigma$。这就是@prop:lsk-char-p的论证。

从（3）到（4）无需证明。

由（4）到（2）。若$\mathrm{ACF}_0 \not\models \sigma$，则由完备性得$\mathrm{ACF}_0 \models \neg \sigma$。对$\neg \sigma$应用从（2）到（3）的步骤，存在$N$，使得对$p > N$，$\mathrm{ACF}_p \models \neg \sigma$成立。每个$\mathrm{ACF}_p$都有模型，所以对$p > N$，$\mathrm{ACF}_p \not\models \sigma$成立。这与（4）矛盾。
:::

::: lean lem:dfn-lefschetz
:::

::: proof (@prop:dfn-ax-grothendieck的证明)
设$f$是次数不超过$d$的单射。由@lem:dfn-ax-closure，对每个素数$p$，$\mathrm{ACF}_p \models \sigma_{n,d}$。由@lem:dfn-lefschetz，$\mathbb{C} \models \sigma_{n,d}$。给变量$\bar{c}$赋予$f$的系数：蕴含的前提成立，因此$f$是满射。
:::

证明表明每个点都有原像，但没有给出求原像的方法。同样的证明表明，该定理在每个特征为$0$的代数闭域中成立，因为把$\mathbb{C}$换成$\mathrm{ACF}_0$的任意模型后，@lem:dfn-lefschetz仍成立。对于不是代数闭域的域，该定理不成立（@chk:dfn-ax-grothendieck）。

::: check chk:dfn-ax-grothendieck
1. 证明$x \mapsto x^3$是从$\mathbb{Q}$到$\mathbb{Q}$的单射映射，但不是满射。在$\mathbb{Q}$中，证明的哪一步失败了？
2. 写出$\sigma_{1,2}$。
3. 在哪个证明步骤中使用了紧性？
:::
