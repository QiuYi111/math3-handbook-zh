---
title: 生成器
---

矩阵$T_a$和$T_b$生成$\mathrm{SL}(2, \mathbb{Z})$。确实，$S = (T_aT_bT_a)^{-1}$和$U = ST_a$是@thm:bsth-sl2中的两个生成元。对每个亏格，有限个扭转生成$\operatorname{Mod}(S_g)$。

::: lemma lem:mcgs-connected (相交一次的曲线) {lean="none: not in Mathlib"}
设$S$的亏格为$g \geq 1$。以非分离曲线的同痕类为顶点，若$i(a, b) = 1$，则在$a$与$b$之间连一条边。此图连通。
:::

::: proof
设$a$和$b$紧致，且$n = i(a, b)$。我们对$n$作归纳。当$n = 1$时存在一条边。

*$n = 0$。* 我们要找一条曲线$c$，它与$a$相交一次，与$b$相交一次。如果$a$和$b$同痕，就用@lem:mcgs-partner。否则，沿$a$和$b$切开$S$。如果结果仍是连通的，就存在互不相交的弧：一条从$a$的右侧连到$b$的左侧，另一条从$b$的右侧连到$a$的左侧。如果它分成两片，那么每片各含$a$的一侧和$b$的一侧，因为两条曲线都不分离曲面。在每一片中各取一条弧。两种情形下，这些弧都构成$c$。

*$n \geq 2$。*设$x$和$y$是沿$b$依次出现的相邻交点，$\beta$是$b$上介于这两点之间的弧。给$a$和$b$规定方向。

如果$x$和$y$的符号相同，令$c$由$\beta$以及从$y$到$x$的$a$的一段弧构成，该弧略微偏离$a$和$b$。则$c$与$a$相交一次，因此$c$不分离且$i(a, c) = 1$。它与$b$的交点最多为$n - 1$次。由归纳法可知$c$与$b$相连。

若符号相反，$\beta$离开$a$并回到同一侧。点$x, y$将$a$分成两段弧$\alpha_1, \alpha_2$。令$c_j$由$\beta$和$\alpha_j$构成，并把它稍微推向$a$的这一侧。则$c_j$与$a$不相交，且与$b$至多相交$n - 2$次。取适当的方向后，$c_1$和$c_2$在闭曲面$S_g$的同调中的类之和为$a \neq 0$。因此其中一类不是$0$，这个$c_j$不分离。由情形$n = 0$可知它与$a$相连，再由归纳法可知它与$b$相连。
:::

要从一种曲面过渡到另一种曲面，需要用到一个我们不证明的定理@farbmargalit2012。第1部分由Birman给出@birman1969。

::: theorem thm:mcgs-birman (Birman的精确序列，陈述如下) {lean="none: not in Mathlib"}
1. 设$S \setminus P$的欧拉示性数为负，且设$x \in S \setminus (\partial S \cup P)$。设$S^x$为$S$再加一个标记点$x$。则忽略$x$的映射$\operatorname{PMod}(S^x) \to \operatorname{PMod}(S)$是满射，其核同构于$\pi_1(S \setminus P, x)$。简单闭曲线$\gamma$映到$T_{\gamma_1}T_{\gamma_2}^{-1}$或其逆，其中$\gamma_1, \gamma_2$是$\gamma$周围一个狭窄环带的两条边界曲线。
2. 设$d$为$\partial S$的一个圆，设$S^\circ$为$S$与一个带有一个标记点的盘沿$d$粘合而成。则$\operatorname{PMod}(S) \to \operatorname{PMod}(S^\circ)$是满射的，其核由关于平行于$d$的曲线的扭转变换生成。
:::

你可以看到这个公式：把$x$绕$\gamma$推一圈，并让推动在环带边缘逐渐消失。这样，它的两半沿相反方向扭转。

::: theorem thm:mcgs-dehn-lickorish (德恩，利科里什) {lean="none: not in Mathlib"}
当$g \geq 1$且$n \geq 0$时，群$\operatorname{PMod}(S_{g,n})$由有限多个沿非分离曲线的德恩扭转生成。特别地，$\operatorname{Mod}(S_g)$是有限生成的。
:::

::: proof
*开始。* 当$(g, n) = (1, 0)$和$(1, 1)$时，由@thm:mcgs-torus可知该群是$\mathrm{SL}(2, \mathbb{Z})$，并且$T_a, T_b$生成它。

*从$n$到$n + 1$。* 假设该命题对$(g, n) \neq (1, 0)$成立，此时欧拉示性数$2 - 2g - n$为负。我们可以选取生成元的曲线避开新点$x$，于是它们的扭转提升到$S_{g,n+1}$。剩下的只需生成核$\pi_1(S_g \setminus P, x)$。这个群由在$S_g$中不分离的简单闭曲线$\alpha_1, \beta_1, \dots, \alpha_g, \beta_g$和围绕标记点的简单闭曲线$\delta_j$生成。我们把$\delta_j$换成一个与$\alpha_1\delta_j$对应的简单闭曲线。它在$S_g$中具有$\alpha_1$的类，所以也不分离。由@thm:mcgs-birman可知，每条这样的曲线都映为沿同类的两条曲线的扭转之积。

*从$g - 1$到$g$，其中$n = 0$且$g \geq 2$。* 设$a, b$在$S_g$中相交一次。沿$a$剪开，记结果为$S'$，其亏格为$g - 1$，有两个边界圆圈。若把带标记点的圆盘粘到这两个边界圆圈上，就得到$S_{g-1,2}$。由归纳法并两次使用@thm:mcgs-birman的第2部分，有限多个扭转生成$\operatorname{PMod}(S')$：沿在$S'$中不分离的曲线的扭转，以及沿这两个圆圈的扭转。若再把这两个圆圈粘回去，后两个扭转就变成$T_a$。令$G_0 \subseteq \operatorname{Mod}(S_g)$由所有这些扭转的像和$T_b$生成。

满足$f(a) = a$且保持$a$方向的类$f$，可以只作同痕变换使之逐点固定$a$。这时它保持$a$的两侧，并来自$\operatorname{PMod}(S')$，所以$f \in G_0$。元素$(T_aT_bT_a)^2 \in G_0$反转$a$。所以$G_0$包含每个满足$f(a) = a$的$f$。

现在令$f \in \operatorname{Mod}(S_g)$。由@lem:mcgs-connected可知，存在曲线$a = v_0, v_1, \dots, v_m = f(a)$，满足$i(v_{j}, v_{j+1}) = 1$。我们用归纳法证明，对某个$h_j \in G_0$有$v_j = h_j(a)$。曲线$h_j^{-1}(v_{j+1})$与$a$相交一次。由@prop:mcgs-change可知，存在$\varphi$，满足$\varphi(a) = a$和$\varphi(b) = h_j^{-1}(v_{j+1})$，并且$\varphi \in G_0$。由@prop:mcgs-braid-relation得$v_{j+1} = h_j\varphi(b) = h_j\varphi T_aT_b(a)$，因此取$h_{j+1} = h_j\varphi T_aT_b$。最后，$h_m^{-1}f$保持$a$，所以它在$G_0$中，$f$也是如此。
:::

德恩找到一组有限的扭转能生成该群@dehn1938，利科里什找到一组含$3g - 1$个元素的扭转@lickorish1964。汉弗莱斯证明了$2g + 1$个沿@fig:mcgs-chain中曲线的扭转就足够了，并且当$g \geq 2$时，少于这个数目的扭转不能生成$\operatorname{Mod}(S_g)$@humphries1979。在@exr:mcgs-humphries中，你可以从利科里什的生成元过渡到汉弗莱斯的生成元。

::: figure fig:mcgs-chain {fig=g17-mcgs-chain width=1.0}
汉弗莱斯的$2g + 1$条曲线，这里取$g = 4$。链$b_1, a_1, c_1, a_2, c_2, a_3, c_3, a_4$中相邻的曲线相交一次，而$b_2$与$a_2$相交一次。其余各对曲线互不相交。
:::

::: check chk:mcgs-generators
1. 为什么从$n$到$n + 1$的这一步不从$(1, 0)$开始？这样为什么没有损失？
2. 在证明@lem:mcgs-connected时，对于斜率$\frac10$和$\frac12$，你在环面上得到的是哪条曲线$c$？
:::
