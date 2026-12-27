---
title: 在每个尺度上，一个集合有多平坦？
---

切平面在极限$r \to 0$下描述一个集合。本节我们测量每个尺度下的平坦性，并对所有尺度求和。$\mathbb{R}^n$的层级$k \in \mathbb{Z}$上的*二进制立方体*是区间$[i 2^{-k}, (i + 1) 2^{-k})$（其中$i \in \mathbb{Z}$）的乘积。对于二进制立方体$Q$，设$\ell(Q) = 2^{-k}$为其边长，并设$3Q$为$Q$与其同层级的$3^n - 1$个邻居的并集。

::: definition def:rcfb-beta (贝塔数)
设$E \subset \mathbb{R}^n$，并设$Q$为二进制立方体。$E$在$Q$中的**贝塔数**是
$$ \beta_E(Q) = \frac{1}{\ell(Q)} \, \inf_{\Lambda} \, \sup_{y \in E \cap 3Q} \operatorname{dist}(y, \Lambda) , $$ {#eq:rcfb-beta}
其中$\Lambda$遍历所有直线，并且若$E \cap 3Q$为空，则$\beta_E(Q) = 0$。
:::

所以如@fig:rcfb-beta所示，$2 \beta_E(Q) \ell(Q)$是包含$E \cap 3Q$的最窄条带或管状区域的宽度。这个数在$E$和$Q$一起放大时不变。因子$3$的存在是因为集合可能位于立方体的边界上。

::: figure fig:rcfb-beta {fig=n20-rcfb-beta width=0.9}
一条曲线上的三个不同大小的二进制正方形$Q$，每个都带有其$3Q$以及包含其内曲线的$3Q$中最窄的条带。最小正方形对应的条带，相对于该正方形而言更细。
:::

::: theorem thm:rcfb-jones (琼斯、奥基库卢)
有界集$E \subset \mathbb{R}^n$是有限长度的连续统的子集，当且仅当
$$ \beta^2(E) = \sum_Q \beta_E(Q)^2 \, \ell(Q) < \infty , $$ {#eq:rcfb-jones}
其中$Q$遍历所有二进制立方体。存在常数$C = C(n)$，使得每个连续统$\Gamma \supset E$都满足$\operatorname{diam} E + \beta^2(E) \le C \, \mathcal{H}^1(\Gamma)$，并且某个连续统$\Gamma \supset E$满足$\mathcal{H}^1(\Gamma) \le C (\operatorname{diam} E + \beta^2(E))$。
:::

我们陈述这个定理但不给出证明，后面的证明也不会用到它。彼得·琼斯在平面情形证明了它@jones1990，凯特·奥基库鲁在$\mathbb{R}^n$中证明了其中一半@okikiolu1992。由@thm:rcfb-continua，有限长度的连续统是满足$\gamma([0, 1])$且$\gamma$为利普希茨的集合。$\beta$的平方来自勾股定理。一条路径从长度为$\ell$的线段偏离距离$\beta \ell$，其长度比该线段大约多出$\beta^2 \ell$。

大立方体从不起作用。如果$\ell(Q) \ge \operatorname{diam} E$，那么$\beta_E(Q) \le \operatorname{diam} E / \ell(Q)$，并且每个层级上至多有$5^n$个立方体满足$E \cap 3Q \ne \emptyset$。所以这些层级合起来给出一个有限和。小立方体起决定作用。

::: example ex:rcfb-beta-circle (单位圆)
设$\ell(Q) = 2^{-k}$，其中$k \ge 0$，并设$x$为圆上位于$3Q$中的点。圆上的点$y$到$x$处切线的距离为$\frac12 |y - x|^2$。在$3Q$中，我们有$|y - x| \le 3\sqrt2 \cdot 2^{-k}$。所以$\beta(Q) \le 9 \cdot 2^{-k}$。该圆是$7 \cdot 2^k$条弧的并，每条弧的直径至多为$2^{-k}$，且每条弧在$Q$这一层级至多与$25$个正方形$3Q$相交。因此，层级$k$的正方形至多给出
$$ 7 \cdot 2^k \cdot 25 \cdot (9 \cdot 2^{-k})^2 \cdot 2^{-k} = 14175 \cdot 4^{-k} . $$
关于$k$的求和是有限的，正如定理所要求的那样。
:::

::: example ex:rcfb-beta-koch (科赫曲线与四角集)
设$K$为$[0, 1]$上的科赫曲线。它包含一个三角形的顶点，该三角形的底边为$1$，高为$\frac{\sqrt3}{6}$。没有宽度小于$\frac{\sqrt3}{6}$的条带能包含这个三角形。设$\ell = 2^{-k} \le 1$，并选取$j$满足$3^{-j} \le \ell < 3^{1-j}$。若$Q$在第$k$级时与$K$相交，则$3Q$包含一个直径为$3^{-j}$的$K$的副本。所以
$$ \beta_K(Q) \ge \frac{1}{\ell} \cdot \frac12 \cdot \frac{\sqrt3}{6} \cdot 3^{-j} > \frac{\sqrt3}{36} . $$
曲线$K$连接$(0, 0)$与$(1, 0)$，因此至少有$2^k$个第$k$级的正方形与之相交。每一级至少贡献$\frac{3}{36^2} = \frac{1}{432}$，而@eq:rcfb-jones中的和发散。曲线中包含$K$的副本的有界部分，不可能位于有限长度的连续集上。

对于集合$F$，取第$F_k$级中边长为$4^{-k}$的$4^k$个正方形。对于具有相同四个顶点的二进制正方形$Q$，$3Q$包含这四个顶点，且它们都属于$F$。因此由@fig:rcfb-corner处的注记得出$\beta_F(Q) \ge \frac12$。这些正方形在每个尺度$4^{-k}$上至少贡献$4^k \cdot \frac14 \cdot 4^{-k} = \frac14$。所以总和再次发散，尽管$F$的长度有限。
:::

::: example ex:rcfb-beta-polygon (一个多边形)
设$E$为一个多边形，即由有限多条线段首尾相接、无自交的闭合路径。若$3Q$只与一条边相交，则$\beta_E(Q) = 0$。设$\alpha$为其各角的$\sin$的最小值，其中钝角按$1$计。当$\ell(Q)$很小时，正方形$3Q$不可能在没有公共顶点的情况下与两条边相交。若它与具有公共顶点$v$的两条边相交，则$3Q$位于以$v$为圆心、半径为$\frac{6\sqrt2}{\alpha} \ell(Q)$的圆盘内。因此，在每一层级上，满足$\beta_E(Q) > 0$的正方形个数都有一个只依赖于$\alpha$和顶点个数的上界。每个$\beta_E(Q)$至多为$\frac32 \sqrt2$。所以边长为$\ell$的那一级至多贡献$C\ell$，且总和有限。若某个角变小，常数$C$增大。
:::

## 积分形式

@def:rcfb-beta的贝塔数看到$E$中的每一个点，也看到零测集中的那些点。对于允许差一个零测集的可求长性，取平均值。设$\mu$是$\mathbb{R}^n$上的 Radon 测度，令
$$ \beta_{\mu,2}(x, r) = \inf_\Lambda \Big( r^{-m} \int_{B(x, r)} \Big( \frac{\operatorname{dist}(y, \Lambda)}{r} \Big)^2 d\mu(y) \Big)^{1/2} , $$ {#eq:rcfb-beta-mean}
其中$\Lambda$遍历所有维数为$m$的仿射平面。接下来两个定理同样不给出证明。

::: theorem thm:rcfb-azzam-tolsa (阿扎姆，托尔萨)
设$E \subset \mathbb{R}^n$是$\mathcal{H}^m$-可测的且满足$\mathcal{H}^m(E) < \infty$，并设$\mu = \mathcal{H}^m \llcorner E$。则$E$是$m$-可求长的，当且仅当
$$ \int_0^1 \beta_{\mu,2}(x, r)^2 \, \frac{dr}{r} < \infty \qquad \text{for } \mathcal{H}^m\text{-almost every } x \in E . $$
:::

论文@azzamtolsa2015表明，有限积分意味着可求长性。另一半内容见第一部分@tolsa2015。

Guy David 与 Stephen Semmes 的定量理论要求在所有点和尺度上使用相同的常数。一个 Radon 测度$\mu$称为 *$m$-正则*，如果存在常数$c \ge 1$，使得对所有$x \in \operatorname{spt} \mu$和$0 < r < \operatorname{diam}(\operatorname{spt} \mu)$都有$c^{-1} r^m \le \mu(B(x, r)) \le c \, r^m$。它称为 *均匀可求长的*，如果存在如下常数$\lambda, M > 0$：对于每个这样的球，存在一个从球$B(0, r)$（半径为$\mathbb{R}^m$）到$\mathbb{R}^n$的映射$f$，其 Lipschitz 常数为$M$，且满足$\mu(B(x, r) \cap f(B(0, r))) \ge \lambda r^m$。

::: theorem thm:rcfb-david-semmes (大卫，塞姆斯)
一个$m$-正则测度$\mu$是均匀可求长的，当且仅当存在常数$c$，使得对所有$x \in \operatorname{spt} \mu$和所有$0 < r < \operatorname{diam}(\operatorname{spt} \mu)$
$$ \int_{B(x, r)} \int_0^r \beta_{\mu,2}(y, t)^2 \, \frac{dt}{t} \, d\mu(y) \le c \, r^m . $$
:::

书@davidsemmes1993中给出了这一理论以及许多其他等价条件。

::: check chk:rcfb-beta
1. 对于哪些集合$E$，对每个二进制立方体$Q$都有$\beta_E(Q) = 0$？
2. 设$E$为有限集。@eq:rcfb-jones中的和为什么有限？
3. 设$E = \mathbb{Q} \cap [0, 1]$，作为平面内轴上的一个子集，并加上点$(0, 1)$。$\beta^2(E)$是有限的吗？
:::
