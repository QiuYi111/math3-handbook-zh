---
title: 恰当但非投射
---

## 拟射影态射

域上有限型的仿射方案一般不是投射的，但它是某个投射方案的开部分。

::: definition def:prj-quasi-projective (拟射影态射) {lean="none: the definition uses projective morphisms, which this library has not stated yet"}
称态射$X \to S$为**拟射影态射**：如果对某个$n \ge 0$，它是拟紧浸入$X \to \mathbb{P}^n_S$与投影的复合。
:::

若$S$是局部诺特的，则$\mathbb{P}^n_S$也是局部诺特的，且其任意浸入都是准紧的。一般情况下，此条件是必要的：具备此条件时，准投射态射是分离的且为有限型的。方案$\operatorname{Spec} A[t_1, \dots, t_n]/J$是$A$上的准投射的，由$\mathbb{A}^n_A = D_+(x_0) \subseteq \mathbb{P}^n_A$。

::: proposition prop:prj-quasi-proper (拟射影与恰当) {lean="none: the statement uses quasi-projective morphisms, which this library has not stated yet"}
态射$X \to S$是投射的，当且仅当它是拟射影的且是恰当的。
:::

::: proof
由@thm:prj-projective-proper可知，投射态射是恰当的，而闭浸入是拟紧的。反之，设$i : X \to \mathbb{P}^n_S$是$S$上的浸入，且$X$在$S$上是恰当的。由于$\mathbb{P}^n_S$在$S$上是分离的，态射$i$是恰当的（@prop:vlc-proper-rules），因此$i(X)$是闭的。按定义，$i$是先闭浸入开集$U$，再包含进$U$。集合$U$和$\mathbb{P}^n_S \setminus i(X)$构成一个开覆盖，并且$i$在两个集合上都是闭浸入。所以$i$是闭浸入。
:::

## Chow的引理

每个恰当态射都是投射的吗？不是。但在某个没有内点的闭集上改变$X$后，答案是肯定的。这就是**Chow引理**。

::: theorem thm:prj-chow (Chow的引理) {lean="none: stated here, not proved"}
设$S$为诺特方案，$X \to S$为有限型的分离态射。则存在一个在$S$上拟射影的方案$X'$，一个恰当的满射$S$-态射$\pi : X' \to X$，以及一个稠密开集$U \subseteq X$，满足$\pi^{-1}(U) \cong U$。若$X$在$S$上是恰当的，则$X'$在$S$上是投射的。
:::

我们不证明一般情形，参见[@grothendieck1961a, 定理5.6.1]和[@stacksproject2026, 标签0200]。结合@prop:prj-quasi-proper，最后一句话由其他部分得出，因为此时$X' \to X \to S$是恰当的。@exr:prj-chow给出了$X$为整的情形下的证明。思路是：用有限多个在$S$上拟射影的开集覆盖$X$，把这些开集的交嵌入射影空间的积，再取闭包。这引理的使用方式始终相同：先对有坐标的投射态射证明一个命题，再沿$\pi$把它推广到$X$。

## Hironaka的例子

::: example ex:prj-hironaka (一个恰当的方案，但不是射影的)
设$k$是代数闭的，且$P = \mathbb{P}^3_k$。在$P$中取两条光滑二次曲线$C_1$和$C_2$，它们恰好交于两点$p_1$和$p_2$，且在这两点处的切线不同。

*构造。* 在$P \setminus \{p_2\}$上，先吹胀$C_1$，再吹胀$C_2$的严格变换。在$P \setminus \{p_1\}$上，先吹胀$C_2$，再吹胀$C_1$的严格变换。在$P \setminus \{p_1, p_2\}$上，两曲线不相交，顺序没有影响。所以这两部分粘合成一个$P$上的方案$X$。它在$P$上是恰当的，因为这一性质在$P$上是局部的（@prop:vlc-proper-rules），且有限型理想的吹胀是恰当的。所以$X$在$k$上是恰当的。

*曲线。* $X$在$C_i$的一般点处的纤维是一条射影直线$L_i$。在$p_1$处，先得到$C_1$上的曲面；随后吹胀$C_2$，会改变该纤维上的一个点。因此，当$C_1$中的点移动到$p_1$时，直线$L_1$变成直线$M_1$与直线族$L_2$中一条直线的并。在$p_2$处，两者角色互换，$L_2$变成直线$M_2$与直线族$L_1$中一条直线的并（@fig:prj-hironaka）。

*矛盾。* 假设$X$是某个$\mathbb{P}^N_k$的闭子方案。那么$X$中的每条曲线都有一个次数，是正整数。在这样的族中次数不变，所以
$$ \deg L_1 = \deg M_1 + \deg L_2 , \qquad \deg L_2 = \deg M_2 + \deg L_1 . $$ {#eq:prj-hironaka}
相加得$\deg M_1 + \deg M_2 = 0$，这不可能。
:::

::: figure fig:prj-hironaka {fig=g13-prj-hironaka width=0.95}
左：图$\mathbb{P}^3$中曲线$C_1$和$C_2$及其在各点的吹胀顺序。右：对应的直线。在$p_1$处，直线$L_1$分裂为$M_1$和一族中的直线$L_2$。在$p_2$处，直线$L_2$分裂为$M_2$和一族中的直线$L_1$。
:::

这只是一幅图，不是证明。我们没有证明这两个族中的次数是常数，也没有计算$p_1$和$p_2$上的纤维。这个例子属于Hironaka@hironaka1962。把两条二次曲线换成三条直线的变体是G7中的@exr:vspc-hironaka。那里计算了各部分，次数来自线丛。两条二次曲线的构造也出现在@vakil2025关于平坦性的章节中。

可以证明，$X \to P$在$P$的每个足够小的仿射开集上都是投射的。证明用到丰富线丛，这将在第九章出现。若$X \to P$是投射的，则由@prop:prj-segre，$X$在$k$上是投射的。所以“投射”不是目标上的局部性质，而“恰当”是。关于“拟射影”，见[@grothendieck1961a, 定义5.3.1]。

::: check chk:prj-chow
1. $\mathbb{P}^1_k \setminus \{0\} \to \operatorname{Spec} k$是否是准射影的？是否是射影的？
2. 设$X$在$k$上是恰当的，且$U \subseteq X$是$k$上的投射开子方案。假设$X$连通，且$U$非空。那么$U$是什么？
3. 在@thm:prj-chow中，若$X$在$S$上是拟射影的，$X'$可以取什么？
4. 假设我们先在整个$P$上吹胀$C_1$。那么方程@eq:prj-hironaka中的哪一个不再成立，它被什么取代？
:::
