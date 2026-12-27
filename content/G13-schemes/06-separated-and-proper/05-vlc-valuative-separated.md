---
title: 分离准则
---

## 图表与提升

现在我们把$k[t]_{(t)}$替换为任意赋值环，并把域$k$替换为任意基。设$f : X \to S$是一个态射。设$R$是一个赋值环，分式域为$K$，并设$j : \operatorname{Spec} K \to \operatorname{Spec} R$是标准态射。$f$的*赋值图*由$R$以及两个态射$a$和$b$组成，满足
$$ a : \operatorname{Spec} K \to X , \qquad b : \operatorname{Spec} R \to S , \qquad f \circ a = b \circ j . $$ {#eq:vlc-square}
*提升*是一个态射$c : \operatorname{Spec} R \to X$，满足$c \circ j = a$和$f \circ c = b$（@fig:vlc-square）。所以$a$是$X$中一个不断移动的点，而$b$是它在$S$中的投影，后者已经有极限。提升是$X$中位于$S$中极限之上的一个极限。

::: figure fig:vlc-square {fig=g13-vlc-square width=0.95}
一个赋值图看作一个正方形，以及它的意义。左图：态射$a$、$b$、$f$和$j$，提升$c$用虚线箭头表示。右图：$X$中的移动点$a$位于$S$中的路径$b$上方。路径$b$有终点。提升在$X$中给它加上一个位于其上方的终点。
:::

若$R = K$，则$j$是恒等映射，且$c = a$是唯一的提升。一般情况下我们计算提升的数量。下一个引理说明，当基改变时，计数不会改变。

::: lemma lem:vlc-lifts (提升与基变换) {lean="none: the proof is long and is left to a later pass"}
设$f' : X' \to S'$是$f : X \to S$沿$g : S' \to S$的基变换，设$p : X' \to X$是投影。设$(a', b')$是$f'$的一个赋值图。则$(p \circ a', g \circ b')$是$f$的一个赋值图，且$c' \mapsto p \circ c'$是从第一个图的提升到第二个图的提升的双射。
:::

::: proof
有$f \circ p \circ a' = g \circ f' \circ a' = g \circ b' \circ j$，所以第二对构成一个图。若$c'$是第一个图的提升，则$p \circ c'$是第二个图的提升。反之，设$c$是第二个图的提升。由泛性质，恰有一个$c' : \operatorname{Spec} R \to X'$满足$p \circ c' = c$和$f' \circ c' = b'$。态射$c' \circ j$和$a'$与$p$以及$f'$的复合相同，因此它们相等。所以$c'$是提升，而且它是$c$上唯一的提升。
:::

所以，“每个图至多有一个提升”和“每个图至少有一个提升”的条件在底变换下保持不变。由$S' = \operatorname{Spec} R$和$g = b$的引理可知，一个图的提升是$X_R = X \times_S \operatorname{Spec} R \to \operatorname{Spec} R$中那些延伸给定$\operatorname{Spec} K$上截面的截面。

## 准则

::: theorem thm:vlc-separated (分离性的赋值准则)
设$f : X \to S$为准分离态射。则$f$是分离的，当且仅当$f$的每个赋值图至多有一个提升。
:::

::: proof
*分离性给出至多一个提升。*设$c$和$c'$是$(a, b)$的提升。两者都是从$\operatorname{Spec} R$出发的$S$-态射，且与$j$复合后一致。方案$\operatorname{Spec} R$是整的，而$\operatorname{Spec} K$是其一般点处剩余域的谱。由@prop:vlc-agree的第2部分，$c = c'$。

*至多一个提升推出分离性。*由@prop:vlc-diagonal的第3部分，我们需要证明$\Delta_X(X)$是闭的。由于$f$是准分离的，态射$\Delta_X$是准紧的（@prop:vlc-quasi-separated）。由@thm:vlc-closed-image，只需证明$\Delta_X(X)$对特化是稳定的。

设$x \in X$，并设$z \in X \times_S X$是$z_0 = \Delta_X(x)$的一个特化。由@prop:vlc-valuation和$K = \kappa(z_0)$，存在$K$的一个赋值环$R$以及一个态射$h : \operatorname{Spec} R \to X \times_S X$。它把闭点映到$z$，并且$h \circ j$是$z_0$的典范态射$i_{z_0}$。设$c = p \circ h$和$c' = q \circ h$，并令$b$为$h$与$X \times_S X \to S$的复合。点$z_0$是$x$的像，且$p \circ \Delta_X = \mathrm{id}_X$。因此$\kappa(z_0) \to \kappa(x)$是同构，且$i_{z_0}$可通过$\Delta_X$分解。所以$c \circ j = c' \circ j$。称这个态射为$a$。于是$c$和$c'$是图$(a, b)$的两个提升。由假设$c = c'$，得$h = \Delta_X \circ c$。特别地，$z = \Delta_X(x')$，其中$x'$是闭点在$c$下的像。
:::

::: lean thm:vlc-separated
:::

我们称这个定理为**分离性的赋值准则**。证明的前半部分不需要用到$f$是准分离的这一条件。在后半部分，这一条件只用来使$\Delta_X$是准紧的。从局部诺特方案出发的态射都是准分离的，所以在这种情况下可以忽略这一条件。

::: example ex:vlc-two-origins-again (再看两个原点)
设$X$是$k$上带两个原点的直线，且$R = k[t]_{(t)}$。坐标为$t$的点$a$是@ex:vlc-three-schemes的两个提升。因此$X$不是分离的，而我们并没有计算闭包。在证明中，$x$是$X$的一般点，且$z = (o_1, o_2)$。$z_0$的闭包是直线$t = u$，它在$z$处的局部环已经是赋值环$R$。
:::

::: example ex:vlc-not-quasi-separated (若不满足准分离条件，则该准则失效。)
设$A$是从某一项起恒定的序列$\mathbb{N} \to k$构成的环。对每个$n \in \mathbb{N}$，满足$a_n = 0$的序列构成一个素理想；最后值为$0$的序列也构成一个素理想。我们称这些点为$n$和$\infty$。

*这些就是全部的点，且每个局部环都是$k$。*设$\mathfrak{p}$是一个不是点$n$的素数。在第$n$项取值为$1$、其余各项为$0$的序列$e_n$满足$e_n(1 - e_n) = 0$。若$1 - e_n \in \mathfrak{p}$，则$\mathfrak{p}$包含$n$的极大理想，因为对$a_n = 0$有$a = a(1 - e_n)$。所以对一切$n$有$e_n \in \mathfrak{p}$。这些元素生成$\infty$的理想，且该理想是极大的。若$a$在某点处的取值为$0$，则$a$被一个在该点取值为$1$的幂等元消去。因此$a$在局部环中为$0$，且局部环为$k$。

把两个$\operatorname{Spec} A$的副本沿$\infty$的补集按恒等映射粘合，记结果为$X$。它的局部环都是$k$，并且除了平凡的特化外没有其他特化。设$c : \operatorname{Spec} R \to X$是$\operatorname{Spec} k$上一个图的提升，并设$x$是闭点的像。则一般点的像也是$x$，所以$x$由$a$给出。由@exr:schm-local-maps，$c$来自一个同态$\mathcal{O}_{X,x} = k \to R$，而这个同态由$b$给出。因此至多有一个提升。但两个仿射部分交于无限离散集$\mathbb{N}$。它不是准紧的，因此不是仿射的。由@prop:vlc-affine-intersection，$X$在$k$上不是分离的。
:::

像$k[t]_{(t)}$这样的赋值环比所有赋值环都更容易处理。对于局部诺特基，它们就足够了。设$S$是局部诺特的，且$f : X \to S$是局部有限型的。如果每个带有*离散*赋值环$R$的赋值图至多有一个提升，那么$f$是分离的。我们在此不证明这一点[@stacksproject2026, 标签0207]。证明相同，只是要用到@thm:dede-existence对诺特环的更精确形式。

::: check chk:vlc-valuative-separated
1. 为什么仿射方案的态射$X \to S$对每个图至多有一个提升？请用环来论证。
2. 在证明@thm:vlc-separated时，为什么不能取$z$在$z_0$的闭包上的局部环作为$R$？
3. 设$f : X \to S$的每个赋值图至多有一个提升，且设$U$是$X$的开子方案。证明$U \to S$的图至多有一个提升。
4. 在@ex:vlc-not-quasi-separated中，求两个部分的乘积中的对角线的闭包。
:::
