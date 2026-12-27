---
title: 五项引理
---

## 追踪元素

追踪证明通过跟随一个元素来证明图中映射的性质。每一步用一个事实：一个方块交换，一行在某处正合，或一个映射是单射或满射。这类结果的第一个是比较两个短正合列的中间项。

::: proposition prop:exsq-short-five (五项短正合列定理)
在短正合列之间的映射图@eq:exsq-ses-map中，如果$a$和$c$是同构，则$b$也是同构。
:::

::: proof
单射：设$b(y) = 0$。则$c(g(y)) = g'(b(y)) = 0$，所以$g(y) = 0$，因为$c$是单射。由正合性，存在$x \in A$使$y = f(x)$。则$f'(a(x)) = b(f(x)) = 0$，而$f'$和$a$是单射，所以$x = 0$，$y = 0$。

满射：设$y' \in B'$。由于$c$和$g$是满射，存在$y \in B$使$g'(y') = c(g(y))$。于是$g'(y' - b(y)) = g'(y') - c(g(y)) = 0$，所以存在$x' \in A'$使$y' - b(y) = f'(x')$，且因为$a$是满射，存在相应的原像使$x' = a(x)$。因此$y' = b(y) + f'(a(x)) = b(y + f(x))$。
:::

::: lean prop:exsq-short-five
:::

这个引理需要映射$b$。两个终点相同的短正合列，其中间项可能不同构：$0 \to \mathbb{Z}/2 \to \mathbb{Z}/4 \to \mathbb{Z}/2 \to 0$和$0 \to \mathbb{Z}/2 \to \mathbb{Z}/2 \oplus \mathbb{Z}/2 \to \mathbb{Z}/2 \to 0$（A4，@ex:modh-split）。不存在$b$能使两端为恒等映射时构成交换图。

## 五项引理

一般形式的**五项引理**有两行，每行五个模。

::: theorem thm:exsq-five (五项引理)
设
$$ \begin{array}{ccccccccc} A_1 & \xrightarrow{f_1} & A_2 & \xrightarrow{f_2} & A_3 & \xrightarrow{f_3} & A_4 & \xrightarrow{f_4} & A_5 \\ \downarrow \alpha & & \downarrow \beta & & \downarrow \gamma & & \downarrow \delta & & \downarrow \varepsilon \\ B_1 & \xrightarrow{g_1} & B_2 & \xrightarrow{g_2} & B_3 & \xrightarrow{g_3} & B_4 & \xrightarrow{g_4} & B_5 \end{array} $$
设它们是左$R$-模的交换图，且各行正合。

1. 如果$\beta$和$\delta$是单射，且$\alpha$是满射，则$\gamma$是单射。
2. 如果$\beta$和$\delta$是满射，且$\varepsilon$是单射，则$\gamma$是满射。

所以如果$\alpha$、$\beta$、$\delta$和$\varepsilon$都是同构，则$\gamma$也是同构。
:::

::: proof
第一部分是对@fig:exsq-five-chase的追踪。设$x \in A_3$，且$\gamma(x) = 0$。

1. $\delta(f_3(x)) = g_3(\gamma(x)) = 0$，且$\delta$是一对一的，所以$f_3(x) = 0$。
2. 上行在$A_3$处正合，所以存在$y \in A_2$使$x = f_2(y)$。
3. $g_2(\beta(y)) = \gamma(f_2(y)) = 0$，且下行在$B_2$处正合，所以存在$z \in B_1$使$\beta(y) = g_1(z)$。由于$\alpha$是满射，存在$w \in A_1$使$z = \alpha(w)$。
4. $\beta(f_1(w)) = g_1(\alpha(w)) = \beta(y)$，且$\beta$是一一对应的，所以$y = f_1(w)$。然后$x = f_2(f_1(w)) = 0$，因为第一行在$A_2$处精确。

第二部分是反方向进行的同样长度的追踪（@exr:exsq-five-onto）。
:::

::: lean thm:exsq-five
:::

::: figure fig:exsq-five-chase {fig=a6-exsq-five-chase width=0.95}
证明五项引理中$\gamma$是单射的追踪。取$x$属于$A_3$，且$\gamma x = 0$。第一步：$\delta(f_3 x) = 0$，所以$f_3 x = 0$。第二步：$x = f_2 y$。第三步：存在$z = \alpha w$使$\beta y = g_1 z$。第四步：$\beta(f_1 w) = \beta y$，所以$y = f_1 w$，$x = f_2 f_1 w = 0$。
:::

短五项引理是情形$A_1 = A_5 = B_1 = B_5 = 0$，其中$\beta = a$、$\gamma = b$和$\delta = c$。每一部分只用了一半条件，而这两半正是四项引理（@exr:exsq-four-lemma）的两部分。

::: pitfall pit:exsq-five-hypotheses (外侧映射不是同构的情形)
对端部映射的条件不能去掉。取两行$0 \to \mathbb{Z} \xrightarrow{1} \mathbb{Z} \to 0 \to 0$和$0 \to \mathbb{Z} \xrightarrow{2} \mathbb{Z} \to \mathbb{Z}/2 \to 0$，且$a = 1$、$b = 2$和$c = 0$。两个方块都交换：$b \cdot 1 = 2 = 2 \cdot a$，且到$\mathbb{Z}/2$的两条路径都是零。这里$a$是同构，$c$是单射但不是满射，而$b$不是满射。
:::

::: check chk:exsq-five
1. 在短五项引理中，证明$b$是满射时用到了关于$a$和$c$的哪些条件？
2. 短正合序列的映射具有同构$a$和$b$。那么$c$一定是同构吗？
3. 在这个陷阱中，求出$a$、$b$和$c$各自的核与余核。
:::
