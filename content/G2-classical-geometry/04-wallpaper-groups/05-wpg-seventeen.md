---
title: 十七种平面纹饰群
---

pm群和pg群具有相同的点群$D_1$和相同的矩形晶格，但pm群有对称面，pg群没有。因此，点群和晶格无法唯一确定群。在本节中，我们根据点群、晶格以及另一项数据——变换的平移部分，来确定每一个平面纹饰群。我们将等距变换$x \mapsto Ax + \mathbf{b}$记为$(A, \mathbf{b})$，将等距变换$(A, 0)$记为$A$。然后有$(A, \mathbf{b})(A', \mathbf{b}') = (AA', A\mathbf{b}' + \mathbf{b})$。

我们在坐标变换的意义下数群。两个墙纸群$G$和$G'$称为[仿射等价]{.idx}的，如果$G' = \varphi G \varphi^{-1}$，其中$\varphi(x) = Mx + \mathbf{c}$是一个仿射双射，$M$是可逆矩阵。相似变换就是这样的映射，它只改变图案的位置、大小和角度。

我们首先需要找出反射不变的晶格。

::: lemma lem:wpg-reflection-lattice (具有镜面对称的晶格) {lean="none: the proof is long and is left to a later pass"}
设$S$为一个反射矩阵，满足$S\Lambda = \Lambda$。设$\Lambda_+$为$\Lambda$中满足$S\mathbf{w} = \mathbf{w}$的向量组成的集合，$\Lambda_-$为其中满足$S\mathbf{w} = -\mathbf{w}$的向量组成的集合。则对任意向量$\mathbf{a}, \mathbf{e} \ne 0$，有$\Lambda_+ = \mathbb{Z}\mathbf{a}$和$\Lambda_- = \mathbb{Z}\mathbf{e}$，并且$\Lambda = \mathbb{Z}\mathbf{a} + \mathbb{Z}\mathbf{e}$或$\Lambda = \mathbb{Z}\mathbf{a} + \mathbb{Z}\mathbf{e} + \mathbb{Z}\frac{\mathbf{a} + \mathbf{e}}{2}$成立。
:::

::: proof
对$\Lambda$中的任意$\mathbf{w}$，向量$\mathbf{w} + S\mathbf{w}$属于$\Lambda_+$，$\mathbf{w} - S\mathbf{w}$属于$\Lambda_-$。若$\mathbf{w}$不在这两条直线上，则这两个向量都非零。所以$\Lambda_+$和$\Lambda_-$是两条直线上的非零子群，由@lem:wpg-discrete-translations得$\mathbb{Z}\mathbf{a}$，$\mathbb{Z}\mathbf{e}$。每个$\mathbf{w}$∈$\Lambda$都是这两个向量的半和，所以$\mathbf{w} = (i\mathbf{a} + j\mathbf{e})/2$，其中$i$和$j$是整数。若$i$为奇数而$j$为偶数，则$\mathbf{w} - (j/2)\mathbf{e} = (i/2)\mathbf{a}$∈$\Lambda_+$，矛盾。同理，$i$为偶数而$j$为奇数也不可能。所以$\Lambda$是$\mathbb{Z}\mathbf{a} + \mathbb{Z}\mathbf{e}$，或它也是$(\mathbf{a} + \mathbf{e})/2$。
:::

在第一种情况下，$\Lambda$以$S$的镜像线为基底。在第二种情况下，它以$\mathbf{u} = (\mathbf{a} + \mathbf{e})/2$、$S\mathbf{u} = (\mathbf{a} - \mathbf{e})/2$为基底，且$S$的镜像线上的向量张成一个指数为$2$的子群。这是@thm:wpg-five-lattices的矩形晶格与中心矩形晶格之间的区别。

对$h > 0$，设$\Lambda_r = \mathbb{Z}(1, 0) + \mathbb{Z}(0, h)$、$\Lambda_c = \mathbb{Z}(1, 0) + \mathbb{Z}(1/2, h)$、$\Lambda_4 = \mathbb{Z}^2$和$\Lambda_6 = \mathbb{Z}(1, 0) + \mathbb{Z}(1/2, \sqrt{3}/2)$，并设$\Lambda_o$为任意平面晶格。反射矩阵$S_0$固定$x$轴，$S_{\pi/2}$固定$y$轴。

::: theorem thm:wpg-seventeen (十七种平面纹饰群) {lean="none: the proof is long and is left to a later pass"}
设$T$为由第二列中晶格向量所决定的平移群。表格的每一行给出由$T$及最后一列元素生成的墙纸群。

| 群 | 晶格 | $G_0$ | 与$T$一起的生成元 |
| --- | --- | --- | --- |
| p1 | $\Lambda_o$ | $C_1$ | 无 |
| p2 | $\Lambda_o$ | $C_2$ | $-I$ |
| pm | $\Lambda_r$ | $D_1$ | $S_{\pi/2}$ |
| pg | $\Lambda_r$ | $D_1$ | $(S_{\pi/2}, (0, h/2))$ |
| cm | $\Lambda_c$ | $D_1$ | $S_{\pi/2}$ |
| pmm 群 | $\Lambda_r$ | $D_2$ | $-I$, $S_{\pi/2}$ |
| pmg 群 | $\Lambda_r$ | $D_2$ | $-I$, $(S_{\pi/2}, (1/2, 0))$ |
| pgg 群 | $\Lambda_r$ | $D_2$ | $-I$, $(S_{\pi/2}, (1/2, h/2))$ |
| cmm 群 | $\Lambda_c$ | $D_2$ | $-I$, $S_{\pi/2}$ |
| p4 | $\Lambda_4$ | $C_4$ | $R_{\pi/2}$ |
| p4m | $\Lambda_4$ | $D_4$ | $R_{\pi/2}$, $S_0$ |
| p4g | $\Lambda_4$ | $D_4$ | $R_{\pi/2}$, $(S_0, (1/2, 1/2))$ |
| p3 | $\Lambda_6$ | $C_3$ | $R_{2\pi/3}$ |
| p3m1 | $\Lambda_6$ | $D_3$ | $R_{2\pi/3}$, $S_{\pi/2}$ |
| p31m | $\Lambda_6$ | $D_3$ | $R_{2\pi/3}$, $S_0$ |
| p6 | $\Lambda_6$ | $C_6$ | $R_{\pi/3}$ |
| p6m | $\Lambda_6$ | $D_6$ | $R_{\pi/3}$, $S_0$ |

1. 每个平面纹饰群都与表中的某个群通过相似变换共轭。
2. 同一行的群彼此仿射等价，不同行的群不仿射等价。

所以，在仿射等价意义下，恰好有十七种平面纹饰群。
:::

::: proof
每个生成元把它的晶格映到自身，@sec:wpg-compute的函数 New 对每一行验证：对$G_0$中的每个矩阵$A$，相应的元素都是映射$(A, \mathbf{b}_A + \boldsymbol{\lambda})$，其中$\boldsymbol{\lambda}$属于该晶格。所以每一行都是以给定晶格和点群的离散群。

现在设$G$是一个平面纹饰群，晶格为$\Lambda$。对$G_0$中每个$A$，选取$\mathbf{b}_A$，使得$(A, \mathbf{b}_A) \in G$。具有矩阵$A$的$G$中的元素是映射$(A, \mathbf{b}_A + \boldsymbol{\lambda})$，其中$\boldsymbol{\lambda} \in \Lambda$，所以只有$\mathbf{b}_A$模$\Lambda$起作用。两种共轭会改变这些数据：
$$\tau_{\mathbf{c}} (A, \mathbf{b}) \tau_{\mathbf{c}}^{-1} = (A, \mathbf{b} + (I - A)\mathbf{c}), \qquad M (A, \mathbf{b}) M^{-1} = (MAM^{-1}, M\mathbf{b}).$$
第二种共轭还把$\Lambda$换成$M\Lambda$。若$A$是一个旋转矩阵，且$A \ne I$，则$I - A$可逆，$(A, \mathbf{b})$是绕点$\mathbf{c} = (I - A)^{-1}\mathbf{b}$的旋转。用$\tau_{-\mathbf{c}}$共轭后，矩阵$A$本身就在$G$中。我们称此操作为“把原点移到旋转中心”。由@thm:wpg-ten-point-groups可知共有五种情形。

情形$G_0 = C_n$。若$n \ge 2$，把原点放到一个旋转中心，使旋转矩阵为$R = R_{2\pi/n}$。于是$R \in G$，每个元素$(R^k, \mathbf{b})$都等于$\tau_{\mathbf{b}} R^k$，所以$G$由$T$和$R$生成。当$n = 3$、$4$、$6$时，由@thm:wpg-ten-point-groups知晶格是六角或正方形；绕$O$旋转后再作缩放，可把它映到$\Lambda_6$或$\Lambda_4$。这些映射与$R$可交换。由此得到 p1、p2、p3、p4 和 p6。

情形$G_0 = D_1 = \{I, S\}$。旋转使$S = S_{\pi/2}$，缩放使$\Lambda_- = \mathbb{Z}(1, 0)$。由@lem:wpg-reflection-lattice知，对某个$h > 0$，$\Lambda$是$\Lambda_r$或$\Lambda_c$。设$g = (S, \mathbf{b})$，其中$\mathbf{b} = (b_1, b_2)$。因为$(I - S)\mathbf{c} = (2c_1, 0)$，用平移共轭后可使$b_1 = 0$。于是$g^2 = \tau_{(0, 2b_2)}$，故$(0, 2b_2) \in \Lambda_+$。当$\Lambda_r$时，有$\Lambda_+ = \mathbb{Z}(0, h)$，所以$b_2$模$h$是$0$或$h/2$，得到 pm 和 pg。当$\Lambda_c$时，有$\Lambda_+ = \mathbb{Z}(0, 2h)$，所以$b_2$模$2h$是$0$或$h$。若$b_2 = h$，则元素$(S, \mathbf{b} - (1/2, h)) = (S, (-1/2, 0))$∈$G$，再共轭一次，可使其平移部分变为$0$。两种情形下都有$S \in G$，该群为 cm。

情形$G_0 = D_2 = \{\pm I, \pm S\}$。仍设$S = S_{\pi/2}$，所以$\Lambda$是$\Lambda_r$或$\Lambda_c$。把原点放到半周旋转的中心，使$-I \in G$。设$g = (S, \mathbf{b})$。则$g^2 = \tau_{(0, 2b_2)}$和$((-I)g)^2 = (-S, -\mathbf{b})^2 = \tau_{(-2b_1, 0)}$，所以$(2b_1, 0) \in \Lambda_-$和$(0, 2b_2) \in \Lambda_+$。当$\Lambda_r$时，$\mathbf{b}$模$\Lambda$是$0$、$(1/2, 0)$、$(0, h/2)$、$(1/2, h/2)$之一。第一种得 pmm，第二种得 pmg，第四种得 pgg。第三种中，$(S, (0, h/2))$是滑移反射，$(-S, (0, h/2))$是关于直线$y = h/4$的反射。旋转$\pi/2$，再缩放$1/h$倍，可互换两轴的角色，并把该群映到 pmg，其中晶格为$\Lambda_r$，用$1/h$代替$h$。当$\Lambda_c$时，向量$\mathbf{b}$等于$(i/2, jh)$，其中$i$和$j$是整数。模$\Lambda_c$它等于$0$或$(1/2, 0)$，因为$(1/2, h) \in \Lambda_c$。用$\tau_{\mathbf{c}}$共轭，其中$\mathbf{c} = (1/4, h/2)$，保持$-I$∈$G$，因为$2\mathbf{c} \in \Lambda_c$，并把$(1/2, 0)$加到$\mathbf{b}$上。所以可使$\mathbf{b} = 0$，该群为 cmm。

情形$G_0 = D_n$，$n \ge 3$。把原点放到一个旋转中心，使旋转矩阵为$R = R_{2\pi/n}$；再通过旋转和缩放，把$\Lambda$映到$\Lambda_6$或$\Lambda_4$。现在$G_0 \subseteq H(\Lambda)$。当$n = 4$和$n = 6$时，两个群相等，且$S_0 \in G_0$。当$n = 3$时，$G_0$是$D_6$的两个子群$D_3$之一，并且$S_0$或$S_{\pi/2}$成立。设$S$为该反射矩阵，$g = (S, \mathbf{b}) \in G$。因为$SRS^{-1} = R^{-1}$，
$$g R g^{-1} = (R^{-1}, (I - R^{-1})\mathbf{b}),$$
这是绕点$\mathbf{b}$的旋转。矩阵为$R^{-1}$的$G$中的旋转是映射$(R^{-1}, \boldsymbol{\lambda})$，其中$\boldsymbol{\lambda} \in \Lambda$，所以$\mathbf{b} \in (I - R^{-1})^{-1}\Lambda$。该集合对指标$\lvert\det(I - R^{-1})\rvert = 2 - 2\cos(2\pi/n)$满足$\Lambda$，当$n = 6$、$4$、$3$时，该指标分别是$1$、$2$、$3$。

当$n = 6$时，$\mathbf{b} \in \Lambda$，所以$S_0 \in G$，该群是 p6m。当$n = 4$时，$\mathbf{b}$模$\Lambda_4$等于$0$或$(1/2, 1/2)$。由此得到 p4m 和 p4g。当$n = 3$时，$\mathbf{b}$模$\Lambda_6$等于$0$、$C$或$2C$，其中$C = (1/2, \sqrt{3}/6)$是以$0$、$(1, 0)$和$(1/2, \sqrt{3}/2)$为顶点的三角形的中心，且$3C \in \Lambda_6$。若$S = S_{\pi/2}$，则$SC = C - (1, 0)$，所以$S\mathbf{b} \equiv \mathbf{b}$且$g^2 = \tau_{\mathbf{b} + S\mathbf{b}}$，其中$\mathbf{b} + S\mathbf{b} \equiv 2\mathbf{b}$。这属于$\Lambda_6$，仅当$\mathbf{b} \equiv 0$。因此$S_{\pi/2} \in G$，该群是 p3m1。若$S = S_0$，则$SC = (1, 0) - C$，所以$S\mathbf{b} \equiv -\mathbf{b}$。集合$(I - R^{-1})^{-1}\Lambda$等于$(I - R)^{-1}\Lambda$，因为$I - R^{-1} = -R^{-1}(I - R)$且$R\Lambda = \Lambda$。所以$(I - R)\mathbf{b} \in \Lambda$，并且用$\tau_{\mathbf{b}}$作共轭保持$R$在$G$中。它把$\mathbf{b}$变为$\mathbf{b} + (I - S)\mathbf{b} \equiv 3\mathbf{b} \equiv 0$。所以$S_0 \in G$，该群是 p31m。这就证明了 (1)。

对于（2），线性映射$M(x, y) = (x, yh'/h)$把带有$h$的$\Lambda_r$和$\Lambda_c$映射到带有$h'$的相同格。它与$-I$、$S_0$和$S_{\pi/2}$可交换，因此它把每一行中带$h$的群共轭为同一行中带$h'$的群。对于 p1 和 p2，把一组基映到另一组基的线性映射与$-I$可交换。其余各行只有一个格。

现在设$G' = \varphi G \varphi^{-1}$，其中$\varphi(x) = Mx + \mathbf{c}$。则$\varphi\tau_{\mathbf{v}}\varphi^{-1} = \tau_{M\mathbf{v}}$，所以$\varphi$把平移映成平移。一个阶为$n \ge 2$、恰有一个不动点$P$的元素，即绕$P$的$n$阶旋转，映成这样的元素，其不动点为$\varphi(P)$。反射是一个阶为$2$、逐点固定一条直线的元素，它映成反射，像直线就是它的镜线。滑动反射是一个元素$g$，其中$g^2$是非$1$的平移，且$g$不是平移；它的轴是唯一一条被$g$映到自身的直线。因此滑动反射及其轴映成滑动反射及其轴。映射$\varphi$也保持平行线平行。所以这些答案对$G$和$G'$相同。旋转的最大阶数$n$是多少？有镜线吗？有反射或滑动反射吗？有某条滑动轴不是镜线吗？有两个方向的镜线吗？每个$n$阶旋转中心都落在某条镜线上吗？

我们说明这些答案能区分各行。群 p1、p2、p3、p4 和 p6 没有反射或滑动反射，其他各行有。在 pm 中，矩阵为$S_{\pi/2}$的元素是$(x, y) \mapsto (-x + m, y + kh)$，其中$m$和$k$为整数，所以每条滑动轴都是镜线$x = m/2$。在 pg 中它们是$(-x + m, y + (k + 1/2)h)$，所以没有镜线。在 cm 中，滑动反射$(-x + 1/2, y + h)$的轴为$x = 1/4$，它不是镜线。pgg 没有镜线；在 pmg 中，矩阵为$S_0$的元素$(x + 1/2 + m, -y + kh)$不是反射，所以所有镜线都是竖直的。在 pmm 和 cmm 中，镜线是直线$x = m/2$，以及$y = kh/2$和$y = kh$。在 pmm 中，半转$(-I, \boldsymbol{\lambda})$的中心$\boldsymbol{\lambda}/2$在这些直线上，但在 cmm 中中心$(1/4, h/2)$不在。

在 p3m1 中，镜线包括直线$x = k/2$。每个$3$阶旋转中心是$0$、$C$或$2C$加上$\Lambda_6$中的一个向量，所以它落在其中一条直线上。在 p31m 中，元素$(S_0, \boldsymbol{\lambda})$在$\lambda_1 = 0$时是反射，由此得到镜线$y = k\sqrt{3}/2$。用$R$和$R^2$共轭得到其他镜线。所以镜线是顶点在$\Lambda_6$中的等边三角形网格的直线，而三角形的中心$C$不在其中任何一条上。在 p4m 中，直线$y = k/2$是镜线，它们经过四分之一转的所有中心$\Lambda_4$和$(1/2, 1/2) + \Lambda_4$。在 p4g 中，矩阵为$\pm S_0$的元素是滑动量非零的滑动反射。矩阵为$S_{\pi/4} = R_{\pi/2}S_0$的元素是$(x, y) \mapsto (y - 1/2 - k, x + 1/2 + m)$，仅当$m = k$时才是反射，位于直线$y = x + 1/2 + k$上。这些直线不经过$0$；对$S_{3\pi/4}$作同样的计算得到直线$x + y = k + 1/2$，它们也不经过$0$。最后，p6m 有镜线，p6 没有。
:::

@fig:wpg-seventeen-a和@fig:wpg-seventeen-b展示了每个群的规律。这些名称是晶体学的[国际符号]{.idx}。字母 p 或 c 表示晶胞的种类：原始晶胞或心式晶胞。数字是旋转的最大阶数。接下来的字母说明在相对于晶胞的给定方向上是否有镜线（m）或不是镜线的滑动轴（g），而 1 表示两者都没有[@schattschneider1978]。

::: figure fig:wpg-seventeen-a {fig=g2-wpg-seventeen-a width=0.9}
旋转阶数至多为$2$的九个墙纸群。每个图案是一个旗标的轨道。由反射或滑动反射翻转得到的副本为灰色，虚线平行四边形是格的一个晶胞。
:::

::: figure fig:wpg-seventeen-b {fig=g2-wpg-seventeen-b width=1}
具有$3$、$4$或$6$阶旋转的八个墙纸群，画法如@fig:wpg-seventeen-a所示。
:::

::: example ex:wpg-find-p4g (找出一个群所在的行)
设$G$由$\mathbb{Z}^2$的平移、四分之一转$R = R_{\pi/2}$和$h(x, y) = (y + 1/2, x + 1/2)$生成。点群为$D_4$，且$R \in G$。元素$R^{-1}h$的矩阵为$R^{-1}S_{\pi/4} = S_0$，平移部分为$R^{-1}(1/2, 1/2) = (1/2, -1/2)$。模$\mathbb{Z}^2$后这是$(1/2, 1/2)$，所以证明给出 p4g。事实上，$h$是滑动反射，而$\tau_{(-1, 0)}h$是关于直线$y = x + 1/2$的反射。
:::

::: pitfall pit:wpg-p3m1-p31m
名称 p3m1 和 p31m 很容易互换。两者的点群都是$D_3$，格都是六角的。在 p3m1 中，镜线垂直于格的最短向量，每个$3$阶旋转中心都落在一条镜线上。在 p31m 中，镜线沿着最短向量，有些中心不在任何镜线上。
:::

::: check chk:wpg-seventeen
1. 十七个群中，哪些没有反射，也没有滑动反射？
2. 一个群的点群为$D_1$，格为$\Lambda_c$。它是哪个群？
3. 在 pmg 中，镜线有几个方向？
:::
