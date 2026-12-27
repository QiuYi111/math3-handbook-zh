---
title: 完全不可求长集
---

::: definition def:rcfb-unrectifiable (完全不可求长集)
一个可测集$U \subset \mathbb{R}^n$是纯粹的$m$-不可矩形集，或称为维度为$m$的**纯粹不可矩形集**，如果$\mathcal{H}^m(U \cap f(\mathbb{R}^m)) = 0$对每一个利普希茨映射$f \colon \mathbb{R}^m \to \mathbb{R}^n$成立。
:::

那么$U$与每个$m$-可求长集的交集都是零测集。一个集合既是$m$-可求长集又是纯$m$-不可求长集，当且仅当它是零测集。

::: theorem thm:rcfb-decomposition (分解)
设$E \subset \mathbb{R}^n$可测，且$\mathcal{H}^m \llcorner E$是σ-有限的。那么$E$是不交并$E = R \cup U$，由$m$-可求长集$R$和纯$m$-不可求长集$U$组成。如果$E = R' \cup U'$是另一个这样的不交并，那么$R$和$R'$只相差一个$\mathcal{H}^m$-零测集，$U$和$U'$也是这样。
:::

::: proof
设 $E = \bigcup_i E_i$ 与 $\mathcal{H}^m(E_i) < \infty$。测度 $\nu(A) = \sum_i 2^{-i} (1 + \mathcal{H}^m(E_i))^{-1} \mathcal{H}^m(A \cap E_i)$ 是有限的，且它的零测集与 $\mathcal{H}^m \llcorner E$ 相同。设 $s$ 为 $\nu(N)$ 在所有可数并集 $N$ 上的上确界，其中每个 $f(\mathbb{R}^m)$ 满足 $f$ 的利普希茨条件。每个 $f(\mathbb{R}^m)$ 是可数个紧集的并集，因此 $N$ 是一个贝劳尔集。选取 $N_j$ 满足 $\nu(N_j) \to s$。并集 $N = \bigcup_j N_j$ 也是允许的，因此 $\nu(N) = s$。

设$R = E \cap N$和$U = E \setminus N$。若对某个利普希茨映射$f$有$\mathcal{H}^m(U \cap f(\mathbb{R}^m)) > 0$，则$\nu(N \cup f(\mathbb{R}^m)) > s$，矛盾。关于唯一性，$R \cap U'$和$R' \cap U$都是零测集，因为每一个都是一个可求长集与一个纯不可求长集的交集。
:::

切线能告诉我们关于$U$的什么？如果对所有紧集$K$都有$\mathcal{H}^m(U \cap K) < \infty$，那么$U$在几乎所有点处都没有近似切平面。在@thm:rcfb-measure的证明的第2步中，借助$\mu = \mathcal{H}^m \llcorner U$，把所有具有近似切平面的点$x \in U$放在可数多个利普希茨图上。每个这样的图与$U$的交集都是零测集。

## 零测集的乘积

::: proposition prop:rcfb-null-product (零测集的乘积)
设$A, B \subset \mathbb{R}$是直线上的两个零测集。则每个$\mathcal{H}^1$-可测集$E \subset A \times B$都是纯$1$-不可求长集。
:::

::: proof
假设对某个利普希茨映射$f$有$\mathcal{H}^1(E \cap f(\mathbb{R})) > 0$。集合$E \cap f(\mathbb{R})$是$1$-可求长集。由@thm:rcfb-c1，一条$C^1$曲线与它的交集具有正长度。在曲线上每一点附近，曲线都是关于两条坐标轴之一的图，斜率至多为$2$。因此存在区间$I$上的一个$C^1$函数$\psi$，满足$|\psi'| \le 2$，使得$E$与图$\{ (x, \psi(x)) : x \in I \}$的交集具有正长度；或者交换两条坐标轴后出现同样的情形。位于这个图上的$E$中的点都满足$x \in A$。因此它们落在零测集$A \cap I$在利普希茨映射$x \mapsto (x, \psi(x))$下的像中，而这个像是零测集。矛盾。另一种情形用$B$。
:::

## 四角集

::: theorem thm:rcfb-four-corner (四角集)
集合$F$满足$\frac{3}{\sqrt5} \le \mathcal{H}^1(F) \le \sqrt2$，维数为$1$。它是纯$1$-不可求长集。对几乎每个$\theta \in [0, \pi)$，它的投影$p_\theta(F)$都是直线上的零测集，其中$p_\theta(x) = x \cdot (\cos \theta, \sin \theta)$。
:::

这些界来自@ex:rcfb-two-bounds。集合$C$是零测集，因为对每个$k$，都有$2^k$个长度为$4^{-k}$的区间覆盖它。所以由@prop:rcfb-null-product，$F = C \times C$是纯不可求长集。

在证明最后一个结论之前，先看几个方向。投影$p_0(F) = C$是零测集。当$\theta = \frac\pi4$时，我们投影到$\frac{1}{\sqrt2}(C + C)$上。各位数字之和属于$\{0, 3, 6\}$，因此有$3^k$个长度为$\sqrt2 \cdot 4^{-k}$的区间覆盖这个集合，它也是零测集。但当$\theta = \arctan 2$时，由@eq:rcfb-onto，投影是$\frac{1}{\sqrt5} [0, 3]$。@fig:rcfb-projection显示了最初几个阶段中$p_\theta(F_k)$的长度。随着$k$增大，这些曲线下降，但并非在每个角度都下降。

::: figure fig:rcfb-projection {fig=n20-rcfb-projection width=0.85}
当$k = 1, 2, 3, 4$时，投影$p_\theta(F_k)$的长度随角度的变化。这些曲线关于$45$度对称。在$\arctan 2$处，约$63.4$度时，它们都取值为$3/\sqrt5$。
:::

::: proof
还需证明几乎所有的投影都是零测集。这个想法来自[@peressimonsolomyak2003]。如果某个方向的投影有正长度，那么$F$的两块就会有几乎相同的投影。但这两块的投影只能在零测集上重叠。

对$\theta \in \mathbb{R}$，设$S_\theta = p_\theta(F)$，它是紧集。设$\Lambda$是所有满足$|S_\theta| > 0$的$\theta$构成的集合。对每个$\eta > 0$，集合$\{ \theta : |S_\theta| < \eta \}$是开集，因此$\Lambda$是博雷尔集。设$D_k$是第$k$层的$4^k$个正方形的左下角构成的集合。$F$在这样的正方形中的部分形如$d + 4^{-k} F$，其中$d \in D_k$。它的投影是$p_\theta(d) + 4^{-k} S_\theta$，即$S_\theta$的一个*第$k$层片段*。$D_k$中任意两点的距离至多为$\sqrt2$。

*第1步：同一层的片段只在零测集上重叠。* 集合$S_\theta$是它的$4^k$个第$k$层片段的并，每个片段的测度为$4^{-k} |S_\theta|$。这些测度之和为$|S_\theta|$。所以两个不同片段的交集是零测集。

*第2步：对$\theta \in \Lambda$，四个第$1$层片段中有两个相交。* 假设它们两两不交，令$\delta > 0$为其中两个片段之间的最小距离。第$k$层的两个片段位于某个第$l < k$层片段的不同子片段中，所以它们的距离至少为$4^{-l} \delta \ge 4^{1-k} \delta$。令$t \in S_\theta$，并令$J$为包含$t$的第$k$层片段。从$\max J$向右、长度为$4^{1-k} \delta$的开区间不含$S_\theta$的任何点。它包含在以$t$为中心、半径为$(\sqrt2 + 4\delta) 4^{-k}$的区间内，并且它在这个区间中所占的比例与$k$无关。所以$t$不是$S_\theta$的密度点。这对每个$t \in S_\theta$都成立，由@thm:ldiff-density得$|S_\theta| = 0$。这与$\theta \in \Lambda$矛盾。

*第3步：几乎相等的片段。* 对$\varepsilon \in (0, 1)$，设
$$ V_\varepsilon = \big\{ \theta \in \mathbb{R} : |p_\theta(d - d')| \le \varepsilon 4^{-k} \text{ for some } k \ge 1 \text{ and some } d \ne d' \text{ in } D_k \big\} . $$
这是可数个闭集的并。我们将证明$\Lambda \setminus V_\varepsilon$是零测集。

设$\theta \in \Lambda$。由第2步，存在两个不同的第$1$层正方形中的点$x, x' \in F$，满足$p_\theta(x) = p_\theta(x')$。对$k \ge 1$，设$d, d' \in D_k$为分别包含$x$和$x'$的第$k$层正方形的顶点，并设$z = d - d'$。则$|x - d| \le \sqrt2 \cdot 4^{-k}$且$|x' - d'| \le \sqrt2 \cdot 4^{-k}$，所以$|p_\theta(z)| \le 2\sqrt2 \cdot 4^{-k}$。两个不同的第$1$层正方形之间的距离至少为$\frac12$，所以$|z| \ge \frac12$。

函数$\alpha \mapsto p_\alpha(z)$是$|z|$乘以一个平移后的余弦函数。设$\theta_1$是它最接近$\theta$的零点。则$|\theta - \theta_1| \le \frac\pi2$且$|z| \, |\sin(\theta - \theta_1)| \le 2\sqrt2 \cdot 4^{-k}$。由于当$|s| \le \frac\pi2$时有$|\sin s| \ge \frac2\pi |s|$，因此得到$|\theta - \theta_1| \le 2\sqrt2 \, \pi \, 4^{-k} < 9 \cdot 4^{-k}$。对$|\alpha - \theta_1| \le \frac{\varepsilon}{\sqrt2} 4^{-k}$，有$|p_\alpha(z)| \le |z| \, |\alpha - \theta_1| \le \varepsilon 4^{-k}$，所以$\alpha \in V_\varepsilon$。

所以对每个$k$，以$\theta$为中心、半径为$10 \cdot 4^{-k}$的区间内都有一个长度为$\sqrt2 \, \varepsilon 4^{-k}$、包含于$V_\varepsilon$的区间。因此，没有点$\theta \in \Lambda$是$\mathbb{R} \setminus V_\varepsilon$的密度点。由@thm:ldiff-density，$|\Lambda \setminus V_\varepsilon| = 0$。

*第4步：结束。* 由第3步，几乎每个$\theta \in \Lambda$对所有$i \ge 2$都属于$V_{1/i}$。假设存在这样的$\theta$。对每个$i$，我们能在$D_k$中得到$k$和$d \ne d'$，使得$\tau_i = 4^k p_\theta(d - d')$满足$|\tau_i| \le \frac1i$。由第1步，$d$和$d'$的片段只在零测集上重叠。平移$-p_\theta(d')$再乘以$4^k$，得到$|S_\theta \cap (S_\theta + \tau_i)| = 0$。另一方面，对每个开集$W \supset S_\theta$，当$i$足够大时有$S_\theta + \tau_i \subset W$，进而有$|S_\theta \cap (S_\theta + \tau_i)| \ge 2 |S_\theta| - |W|$。由于$|W|$可以任意接近$|S_\theta|$，所以当$i$足够大时，这个量为正。矛盾说明$|\Lambda| = 0$。
:::

@ex:rcfb-shadow给出了$F$是纯不可求长集的第二个证明。如果$F$的某个可求长部分具有正长度，那么在$[0, \pi)$中至多只有一个方向的投影是零测集，而$F$至少有两个这样的方向：$0$和$\frac\pi4$。

@fig:rcfb-corner说明了为什么$F$没有切线。第$k$层正方形的四个角都属于$F$。这个正方形的边长是$4^{-k}$，并且在每个方向上宽度都至少是这个值。所以每条直线到这四个角中的某一个的距离至少为$\frac12 4^{-k}$。

这是一个关于点的命题，我们需要一个关于长度的命题。设$x \in F$，设$T$为经过$0$的一条直线，设$Q$为包含$x$的$k$级正方形。$Q$的一个顶点到直线$x + T$的距离至少为$\frac12 4^{-k}$。该顶点处$k + 2$级正方形的直径为$\sqrt2 \cdot 4^{-k-2} < 0.09 \cdot 4^{-k}$，而$F$在该正方形内的部分长度为$4^{-k-2} \, \mathcal{H}^1(F)$。令$r = 4^{-k}$。那么放大后的$\eta_{x,r}(F)$在紧集内至少有长度$\frac{1}{16} \mathcal{H}^1(F)$。
$$ \big\{ w : |w| \le \sqrt2 , \ |P_{T^\perp} w| \ge 0.4 \big\} . $$
这对每一个$k$都成立，且该集合不与$T$相交。如果$T$是$x$处的近似切线，那么这些长度将趋近于$0$，依据@prop:hcov-weak-limits。因此，$F$在其任意一点都没有近似切线。

::: figure fig:rcfb-corner {fig=n20-rcfb-corner width=0.6}
一个$k$级正方形、$F$在其中内部的两个后续阶段，以及一条直线。以该直线为中心、半宽为$\frac12 4^{-k}$的带状区域，不能把它的四个角都包含在内部。对每个$k$，图都一样。
:::

## 投影定理

下一个定理不加证明，后面的讨论也不再用到它。“几乎每一个平面”指的是$\mathbf{G}(n, m)$上在旋转下不变的测度。当$n = 2$、且$m = 1$时，它就是角度上的测度$d\theta$。

::: theorem thm:rcfb-besicovitch-federer (Besicovitch-Federer 投影定理)
设$1 \le m < n$，设$E \subset \mathbb{R}^n$可测且$\mathcal{H}^m(E) < \infty$。则$E$纯$m$-不可求长，当且仅当对几乎每个$T \in \mathbf{G}(n, m)$，$P_T(E)$都是$T$-零测集。
:::

**Besicovitch-Federer 投影定理**的证明见[@mattila1995，第 18 章]。当$n = 2$时，一半是@ex:rcfb-shadow：利普希茨曲线上长度为正值的那部分$E$，至多在一个方向上投影为零测集。另一半是困难的部分，而对集合$F$，我们已经证明了它。

::: check chk:rcfb-unrectifiable
1. 在$E = F \cup ([0, 1] \times \{0\})$的分解中，$R$和$U$分别是哪些集合？
2. 纯不可求长集的可测子集也是纯不可求长集吗？
3. $F$在$\arctan 2$方向上的投影具有正长度。为什么这不违背该定理？
:::
