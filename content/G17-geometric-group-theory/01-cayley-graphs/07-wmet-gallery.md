---
title: 要记住的四个群
---

本书会反复用到四个群：$\mathbb{Z}^n$、整数海森堡群、灯夫群和$BS(1, 2)$。对每一个群，我们都想要一个正规形，即每个元素有一种标准写法，并估计其字长。在$\mathbb{Z}^n$中取标准基，元素$v$的长度为$|v_1| + \dots + |v_n|$。其余三个群各自需要一个新的想法。

## 海森堡群

::: definition def:wmet-heisenberg (海森堡群)
**整数海森堡群**$H(\mathbb{Z})$是由如下矩阵构成的群：
$$ (p, q, r) = \begin{pmatrix} 1 & p & r \\ 0 & 1 & q \\ 0 & 0 & 1 \end{pmatrix} , \quad p, q, r \in \mathbb{Z} . $$
记$x = (1, 0, 0)$，$y = (0, 1, 0)$和$z = (0, 0, 1)$。
:::

乘积为$(p, q, r)(p', q', r') = (p + p', q + q', r + r' + pq')$。所以$z$与所有元素交换；又$[x, y] = z$，因为$xy = (1, 1, 1)$和$yx = (1, 1, 0)$。我们有$(p, q, r) = z^r y^q x^p$。这就是正规形，且$x$和$y$生成$H(\mathbb{Z})$。中心是$\langle z \rangle$，对它的商是$\mathbb{Z}^2$。右乘$x^{\pm 1}$只改变$p$，改变量为$\pm 1$。右乘$y^{\pm 1}$使$q$改变$\pm 1$，并使角标$r$改变$\pm p$。所以角标以速度$p$增长，如同面积（@fig:wmet-heisenberg）。

::: figure fig:wmet-heisenberg {fig=g17-wmet-heisenberg width=0.95}
以$1$为中心、半径为$4$的球，位于以$x$和$y$为生成元的海森堡群中：共$135$个元素，画在空间中的点$(p, q, r)$处，其中$r$方向的单位长度较短。边从$g$指向$gx$或$gy$。标号为$x$的边是水平的，标号为$y$的边以斜率$p$上升。粗路径从$1$读出$xyx^{-1}y^{-1}$，终点为$z$。
:::

::: proposition prop:wmet-heisenberg-centre (中心处的长度)
对于$H(\mathbb{Z})$的生成元$x$和$y$，我们有：对$n \ge 1$有$|z^{n^2}| \le 4n$，并且
$$ 2 \sqrt{k} \le |z^k| \le 4 \sqrt{k} + 4 \quad \text{for } k \ge 1 . $$ {#eq:wmet-heisenberg-centre}
:::

::: proof
一个词有 $i$ 个字母 $x^{\pm 1}$ 和 $j$ 个字母 $y^{\pm 1}$。当我们读这个词时，$|p| \le i$，且每个 $j$ 个字母 $y^{\pm 1}$ 会使角落改变 $|p|$。因此，乘积的角落绝对值最多为 $ij \le \frac14 (i + j)^2$。对于 $z^k$，这得到 $k \le \frac14 |z^k|^2$。

为上界，设$n = \lceil \sqrt{k} \rceil$和$k = nm + r$，其中$0 \le r < n$。若$r = 0$，取字$x^n y^m x^{-n} y^{-m}$。角标只在$p = n$时改变，所以最终为$nm = k$。若$r > 0$，取字$x^n y^m x^{-(n-r)} y x^{-r} y^{-(m+1)}$。字母$y$读到时$p = r$，所以角标最终为$nm + r = k$，而$p$和$q$最终为$0$。这个字的长度为$2n + 2m + 2$，当$r = 0$时为$2n + 2m$。因为$n \le \sqrt{k} + 1$和$m \le k/n \le \sqrt{k}$，所以它至多为$4\sqrt{k} + 4$。取$k = n^2$时，它为$4n$。
:::

所以$|z^{100}| \le 40$，尽管在$\langle z \rangle$中表示$z^{100}$需要$100$步。

::: definition def:wmet-distortion (扭曲)
设$H$是$G$的一个子群，$T$和$S$分别是$H$和$G$的有限生成集。子群$H$的**扭曲度**是函数$\Delta$，其中$\Delta(n)$是元素$h \in H$的最长长度$|h|_T$，且满足$|h|_S \le n$。若存在常数$C$，使得对所有$n$都有$\Delta(n) \le Cn$，则称该子群为*非扭曲的*；否则称为*扭曲的*。
:::

由@prop:wmet-change-generators，换用其他有限生成元集只会使$\Delta$在$n$中和取值上相差常数倍。由@eq:wmet-heisenberg-centre，海森堡群的中心满足$\Delta(n) \le \frac14 n^2$和$\Delta(4n) \ge n^2$。所以它的失真度是二次的。

## 兰兰群

一条街道上每个整数位置都有一盏灯，一个人在街上行走。其状态是一对：$(A, p)$，即已点亮的灯的有限集合$A \subseteq \mathbb{Z}$，以及人所在的位置$p \in \mathbb{Z}$。这个人可以切换他所在位置的灯，或者走一步（@fig:wmet-lamplighter）。

::: definition def:wmet-lamplighter (兰兰群)
**兰兰群** $L_2$是这些数对的集合，其乘积为 $(A, p)(B, q) = (A \mathbin{\triangle} (B + p), p + q)$，其中 $\triangle$是对称差。它的生成元是 $a = (\{0\}, 0)$和 $t = (\varnothing, 1)$。
:::

右乘以$a$会使$p$处的灯切换，右乘以$t$会将人从$p$移动到$p + 1$。因此，$L_2$是$\bigoplus_{\mathbb{Z}} \mathbb{Z}/2$与$\mathbb{Z}$的半直积，也记作$\mathbb{Z}/2 \wr \mathbb{Z}$。元素$a_i = t^i a t^{-i} = (\{i\}, 0)$各自控制一盏灯，它们可交换且阶为$2$。关系式$a^2$和$[a_i, a_j]$给出了$L_2$的一个群表示：借助这些关系，每个字可以化为不同$a_i$的乘积与$t$的幂的组合。

::: proposition prop:wmet-lamplighter-length (兰兰群中的长度)
设$g = (A, p)$，设$l \le 0$和$r \ge 0$分别为$A \cup \{ 0, p \}$的最小元素和最大元素。则
$$ |g| = |A| + (r - l) + \min \left( |l| + r - p , \ r + p - l \right) . $$ {#eq:wmet-lamplighter-length}
:::

::: proof
一个关于$a$和$t$的$g$描述了这个人从$0$到$p$的行走过程。他至少切换了$A$中的每一盏灯，因此至少有$|A|$个$a^{\pm 1}$，且这条路径访问了$l$和$r$。如果它先访问$l$，则至少有$|l| + (r - l) + (r - p)$步；如果它先访问$r$，则至少有$r + (r - l) + (p - l)$步。这证明了$|g|$至少等于右边的值。对于另一个方向，取这两个路径中较短的一个，即$0 \to l \to r \to p$或$0 \to r \to l \to p$。它经过了$A$中的每一个点，而这个人在他首次访问时切换了$A$中的每一盏灯。
:::

::: figure fig:wmet-lamplighter {fig=g17-wmet-lamplighter width=0.95}
兰兰群的元素$(\{ -2, 3 \}, 1)$：位置$-2$和$3$的灯是亮的，人最终停在位置$1$。先向左走的路径有$9$步，先向右走的路径有$11$步。因此长度为$2 + 5 + \min(4, 6) = 11$由@eq:wmet-lamplighter-length决定。
:::

## 一个加倍的群

::: definition def:wmet-bs (Baumslag-Solitar 群)
对于整数 $m, n \ne 0$，**巴姆斯拉-索尔拜群** $BS(m, n)$是 $\langle a, t \mid t a^m t^{-1} = a^n \rangle$。
:::

这里我们取$BS(1, 2)$，并满足关系$tat^{-1} = a^2$。由$t$进行共轭会将$a$的指数加倍。因此得到$t^nat^{-n} = a^{2^n}$，该元素长度至多为$2n + 1$。

::: proposition prop:wmet-bs-normal (BS(1, 2) 中的正规形)
把$a$映到$u \mapsto u + 1$、把$t$映到$u \mapsto 2u$，就得到一个从$BS(1, 2)$到$\mathbb{R}$的映射群（其中各映射形如$u \mapsto 2^k u + d$，且$k \in \mathbb{Z}$、$d \in \mathbb{Z}[\frac12]$）的同构。对每个满足$m = 2^i d \in \mathbb{Z}$的$i \ge \max(0, -k)$，映射为$u \mapsto 2^k u + d$的元素是$t^{-i} a^m t^{i+k}$。
:::

::: proof
两个映射满足关系：$2(\frac{u}{2} + 1) = u + 2$。因此由@thm:pres-dyck可知，它们给出一个同态$\varphi$。该关系给出$ta = a^2t$和$at^{-1} = t^{-1}a^2$，以及$a^{-1}$的对应关系。利用这些规则，我们可以将每个$t^{-1}$移到单词的左侧，将每个$t$移到右侧。因此每个元素都与$t^{-i}a^mt^j$等价于$i, j \ge 0$。它的映射是$u \mapsto 2^{j-i}u + 2^{-i}m$。如果这个映射是恒等映射，则有$m = 0$和$i = j$，所以该元素是$1$，且$\varphi$是单射的。对于任意给定的$k$和$d$，每个如陈述中所述的$i$都给出这个映射，因此$\varphi$是满射的。
:::

特别地，$a$的阶是无限的，而$\langle a \rangle$是失真的：$\Delta(2n + 1) \ge 2^n$。为了直观地看，把映射为$u \mapsto 2^ku + d$的元素放在直线上点$d$上方高度$k$处。边$a$向右走$2^k$，边$t$向上走$1$。关系子围出一块砖，上边一条是$a$，下边两条。满足$d \in 2^k\mathbb{Z}$的元素构成一层砖（@fig:wmet-bs）。在整个凯莱复形中，每条水平线向上长出两层，每层穿过相隔一个的顶点，所以这个复形是这种层构成的树。

::: figure fig:wmet-bs {fig=g17-wmet-bs width=0.95}
$BS(1, 2)$的凯莱图的一层的一部分。边从$g$到$ga$，向右；从$g$到$gt$，向上。元素$u \mapsto 2^ku + d$在$d$上方高度$k$处。加粗的路径读作$t^4 a t^{-4}$，从$1$到$a^{16}$用了$9$步。沿底边走的路径用了$16$步。
:::

::: check chk:wmet-gallery
1. 计算海森堡群中的$x^2 y x^{-2} y^{-1}$。
2. 求灯绳群中元素$(\{ 1, 4 \}, 0)$的长度。
3. 哪一幅地图属于$t^{-1}at$中的$BS(1, 2)$？
4. $\langle t \rangle$在$BS(1, 2)$中是否发生畸变？
:::
