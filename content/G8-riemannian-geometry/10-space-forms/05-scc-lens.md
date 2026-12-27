---
title: 透镜空间与庞加莱球面
---

## 透镜空间

设$p \ge 1$，且$q$与$p$互素。取$\zeta = e^{2\pi i/p}$，矩阵
$$ T_q(z_1, z_2) = (\zeta z_1, \zeta^q z_2) $$ {#eq:scc-lens}
$O(4)$生成一个阶为$p$的循环群。这就是作用@eq:covr-lens-action。没有幂$T_q^j \ne 1$具有特征值$1$，所以透镜空间$L(p, q) = S^3/\langle T_q\rangle$是球面空间形式，其基本群为$\pi_1 \cong \mathbb{Z}/p$（@prop:covr-lens），体积为$2\pi^2/p$。$L(1, 1)$就是$S^3$，而$L(2, 1)$就是$\mathbb{R}P^3$。@fig:scc-lens展示了一个$L(5, 2)$的胞腔。

::: figure fig:scc-lens {fig=g8-scc-lens width=0.9}
(a)$L(5, 2)$的一个胞腔：由$S^3$中满足$|\arg z_1| \le \frac{\pi}{5}$的点组成，从$(-1, 0)$作球极投影。它的两个端盖是半个大球面，沿圆$z_1 = 0$以角度$\frac{2\pi}{5}$相交。(b) 上端盖；(c) 下端盖，均从上方观察。映射$T_2$把下端盖变到上端盖，同时转过一整周的$\frac{2}{5}$，所以编号相同的扇形区域互相粘合。
:::

$T_q$给$\arg z_1$加上$\frac{2\pi}{p}$，所以胞腔$|\arg z_1| \le \frac{\pi}{p}$的$p$个像填满$S^3$，且没有公共内点。

::: proposition prop:scc-lens-isometry (等距的透镜空间)
设$q$与$q'$都与$p$互素。则$L(p, q)$与$L(p, q')$等距，当且仅当$q' \equiv \pm q$或$qq' \equiv \pm 1$模$p$。
:::

::: proof
*充分性。* $S^3$的等距变换$(z_1, z_2) \mapsto (z_1, \bar{z}_2)$把$T_q$共轭为$T_{-q}$。设$qq' \equiv 1$。等距变换$(z_1, z_2) \mapsto (z_2, z_1)$把$T_q$共轭为$(z_1, z_2) \mapsto (\zeta^q z_1, \zeta z_2)$，而该映射的$q'$次幂是$T_{q'}$。由于$q'$与$p$互素，该幂生成同一个群。所以这两个群共轭，于是@thm:scc-killing-hopf适用。$qq' \equiv -1$的情形是前两种情形的组合。

*必要性。* 由@thm:scc-killing-hopf可知，存在一个$\psi \in O(4)$把这两个群互相共轭。所以$\psi T_q \psi^{-1} = T_{q'}^j$，其中$j$与$p$互素。作为实矩阵，$T_q$有复特征值$\zeta^{\pm 1}$和$\zeta^{\pm q}$。因此，按重数计算并模$p$，
$$ \{1, -1, q, -q\} = \{j, -j, jq', -jq'\} . $$
如果$j \equiv \pm 1$，从两边删去$1$和$-1$。剩下$\{q, -q\} = \{q', -q'\}$，所以$q' \equiv \pm q$。否则$1 \equiv \pm jq'$。再次删去这些项：$\{q, -q\} = \{j, -j\}$，所以$j \equiv \pm q$和$qq' \equiv \pm jq' \equiv \pm 1$。
:::

该证明允许改变方向的等距变换。符号正是由此而来。

::: example ex:scc-lens-five (L(5, 1) 与 L(5, 2))
$2 \not\equiv \pm 1$且$1 \cdot 2 \not\equiv \pm 1$模$5$。因此$L(5, 1)$与$L(5, 2)$不等距，尽管它们具有相同的曲率、体积和基本群。但$L(7, 2)$与$L(7, 4)$等距，因为$2 \cdot 4 = 8 \equiv 1$模$7$。

这种差别从长度上就能看出。$T_1$把整个向量乘以$\zeta$，所以它把每个点移动距离$\frac{2\pi}{5}$，并且过$L(5, 1)$的每个点都有一条这样长度的闭测地线。在$L(5, 2)$中，$T_2$的各次幂把一点移动距离$t$，其中$\cos t = |z_1|^2\cos\frac{2\pi j}{5} + |z_2|^2\cos\frac{4\pi j}{5}$。只有当$z_2 = 0$或$z_1 = 0$时，才出现$t = \frac{2\pi}{5}$。所以恰好有两条闭测地线具有这个长度。@fig:scc-clifford展示了它们之间的一个环面。
:::

::: figure fig:scc-clifford {fig=g8-scc-clifford width=1.0}
$S^3$中的环面$|z_1| = |z_2| = \frac{1}{\sqrt{2}}$是一个对边粘合的平面正方形。它的轴分别是完整一周的$\arg z_1$和$\arg z_2$部分。这些点是顶点的轨道。(a) 群$L(5, 1)$沿对角线把每个点移动$S^3$中的距离$\frac{2\pi}{5} = 1.2566$。(b) 对于$L(5, 2)$，这些点构成正方形图案，相邻点的距离为$S^3$中的$1.8235$。
:::

## 一个不是球面的同调球面

由@ex:rmet-su2可知，单位四元数群$SU(2)$同构于$S^3$，且左乘一个元素是等距变换。若该元素不是$1$，则它没有不动点。因此，对于$SU(2)$的每个有限子群$G$，商空间$S^3/G$都是一个球面空间形式。

设$\mathcal{I} \subset SO(3)$为二十面体的$60$个旋转构成的群，设$\rho \colon SU(2) \to SO(3)$为@thm:lgp-su2-so3的二重覆盖。群$\mathcal{I}^* = \rho^{-1}(\mathcal{I})$有$120$个元素。**庞加莱球**是$S^3/\mathcal{I}^*$。

::: proposition prop:scc-poincare (庞加莱球)
1. $S^3/\mathcal{I}^*$的同调群与$S^3$相同，但它的基本群的阶为$120$。它的体积是$\frac{\pi^2}{60} = 0.164493$。
2. 它与$S^3$的正十二面体等距，该正十二面体的二面角为$120°$，其每个面在转过完整一周的$\frac{1}{10}$后与对面粘合。
:::

::: proof
*第一部分。* 它的阶由@thm:covr-deck-group给出为$\mathcal{I}^*$的阶，体积为$\frac{2\pi^2}{120}$。我们证明$\mathcal{I}^*$等于它的交换子群$C$。群$\mathcal{I} \cong A_5$（@thm:isp-icosahedral）是单群且非阿贝尔的（@thm:alt-a5-simple），所以它等于自身的交换子群，且$\rho(C) = \mathcal{I}$。于是$C$的阶为$120$或$60$。若它的阶为$60$，则$\rho$是从$C$到$A_5$的同构，且$C$会有一个阶为$2$的元素。由@thm:scc-cyclic可知这是$-1$。但$\rho(-1) = 1$，矛盾。因此$C = \mathcal{I}^*$，且由@thm:shom-hurewicz得$H_1 = 0$。左乘属于一个连通群，所以保持定向，商空间$X$是定向的。由@thm:pdual-closed得$H_3(X) \cong \mathbb{Z}$和$H_2(X) \cong H^1(X) \cong \mathrm{Hom}(H_1(X), \mathbb{Z}) = 0$。

*第二部分。* 如果$\rho(g)$是角度为$\theta$的旋转，则$g$到$1$的距离为$\frac{\theta}{2}$或$\pi - \frac{\theta}{2}$。$\mathcal{I}$中的角是$0°$、$72°$、$144°$、$120°$和$180°$。因此，$\mathcal{I}^*$中除$1$外，离$1$最近的是十二个元素$g_{\mathbf{n}} = \cos 36° + \sin 36°\,\mathbf{n}$，其中$\mathbf{n}$是二十面体的一个顶点。其余所有元素的距离至少为$60°$。设$P$为这样的点$x = \cos r + \sin r\,\mathbf{v}$（$|\mathbf{v}| = 1$）构成的集合：它到$1$的距离不超过它到每个$g_{\mathbf{n}}$的距离。该条件为$\cos r \ge \cos r\cos 36° + \sin r\sin 36°\,\mathbf{v} \cdot \mathbf{n}$。某个$\mathbf{n}$满足$\mathbf{v} \cdot \mathbf{n} > 0$，所以在$P$上$\cos r > 0$，且该条件为
$$ (\tan r\,\mathbf{v}) \cdot \mathbf{n} \le \tan 18° \quad \text{for each } \mathbf{n} . $$
于是，在从球心出发的投影$x \mapsto \tan r\,\mathbf{v}$下，$P$是$\mathbb{R}^3$中的正十二面体，内切球半径为$\tan 18°$。在$\mathbb{R}^3$的正十二面体中，内切球半径是外接球半径的$0.794654$倍，因此$\tan r \le 0.40888$且$r \le 22.3° < 30°$在$P$上。因此，$P$的点到$1$的距离比到$\mathcal{I}^*$中其他元素的距离更近。所以$P$由使$1$成为最近元素的那些点组成。左乘$g$把$P$映到$g$的同一集合。因此$P$的$120$个像填满$S^3$且内部互不重叠，商空间是$P$，其面被粘合。

$P$在$-\mathbf{n}$方向上的面是$P \cap g_{\mathbf{n}}^{-1}P$。元素$g_{\mathbf{n}}$把它映到$g_{\mathbf{n}}P \cap P$，即$\mathbf{n}$方向上的面。当$h = \cos 18° + \sin 18°\,\mathbf{n}$时，有$g_{\mathbf{n}}x = h(hxh^{-1})h$。映射$x \mapsto hxh^{-1}$是绕轴$\mathbf{n}$的$36°$旋转。映射$x \mapsto hxh$把$1$移到$g_{\mathbf{n}}$，并固定每个与$1$和$\mathbf{n}$都正交的向量。所以它是沿轴方向的平移，没有旋转。

设$\mathbf{n}$和$\mathbf{n}'$为相邻的，因此$\mathbf{n} \cdot \mathbf{n}' = \frac{1}{\sqrt{5}}$。$1$、$g_{\mathbf{n}}$和$g_{\mathbf{n}'}$的点积都是$\cos 36°$，因为$\cos^2 36° + \frac{1}{\sqrt{5}}\sin^2 36° = \cos 36°$。因此，公共棱上的三个胞腔对称排列，每个胞腔的角度为$120°$。
:::

兰兰和西弗特发现了这个群的胞腔@seifertthrelfall1931，韦伯和西弗特用转动$\frac{1}{10}$和$\frac{3}{10}$粘合正十二面体@weberseifert1933。

::: check chk:scc-lens
1. $L(8, 3)$是否与$L(8, 5)$等距？是否与$L(8, 1)$等距？
2. $S^3 \to S^3/\mathcal{I}^*$的层数是$120$。胞腔图案的每个顶点处有多少个胞腔相交？
3. 为何同样的论证不能说明$S^3/Q_8$具有$H_1 = 0$？
:::
