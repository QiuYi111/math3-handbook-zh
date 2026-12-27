---
title: 马蹄
---

本节把@fig:hors-opening中的马蹄映射写成公式，并求出一直在正方形内停留的点的集合。结果是两个康托尔集的乘积，因为映射分别作用于两个坐标：它拉伸第一个，压缩第二个。

## 拉伸、折叠、铺回

@fig:hors-construction分三步构造这个映射。先把正方形横向拉伸为$3$倍，纵向压缩为$3$倍。再把长矩形从中弯折，把两端铺回正方形上，右端上下倒置。

::: figure fig:hors-construction {fig=n10-hors-construction panels=3 width=1.0}
分三步构造马蹄。（a）正方形$S$，标出条带$V_0$、$M$和$V_1$。（b）横向拉伸$3$倍，纵向压缩$3$倍，得到矩形$[0, 3] \times [0, \frac13]$。（c）弯曲后铺回$S$上：$V_0$映到$H_0$上，$M$映到弯曲处，$V_1$倒置后映到$H_1$上。正方形$S$的角$a = (0, 0)$和$b = (1, 0)$被逐步跟踪：$f(a) = a$和$f(b) = (0, 1)$。
:::

::: definition def:hors-horseshoe (马蹄映射)
设$S = [0, 1]^2$，把它切成竖直条带$V_0 = [0, \frac13] \times [0, 1]$、$M = (\frac13, \frac23) \times [0, 1]$和$V_1 = [\frac23, 1] \times [0, 1]$。**马蹄映射**$f \colon S \to \mathbb{R}^2$为
$$ f(x, y) = \begin{cases} \big( 3x, \ \frac13 y \big) & \text{on } V_0 , \\ \big( 1 + r \cos\theta, \ \frac12 + r \sin\theta \big) , \quad \theta = 3\pi (x - \frac12) , \ r = \frac12 - \frac13 y , & \text{on } M , \\ \big( 3 - 3x, \ 1 - \frac13 y \big) & \text{on } V_1 . \end{cases} $$ {#eq:hors-map}
它的不变集$\Lambda$是满足下列条件的点$p \in S$的集合：存在$S$中的点列$(p_k)_{k \in \mathbb{Z}}$，使$p_0 = p$，且$f(p_k) = p_{k+1}$对所有$k$成立。
:::

三个公式在条带交界处一致。在$x = \frac13$处，角度为$\theta = -\frac{\pi}{2}$，中间公式给出$(1, \frac13 y)$，与第一个公式在此处的结果相同；在$x = \frac23$处两者都给出$(1, 1 - \frac13 y)$。因此$f$连续，且是一一的。它把$V_0$映到水平条带$H_0 = [0, 1] \times [0, \frac13]$上，把$V_1$映到$H_1 = [0, 1] \times [\frac23, 1]$上。中间条带映到以$(1, \frac12)$为圆心、半径为$\frac16$和$\frac12$的半圆环上。在$M$上，角度严格介于$-\frac{\pi}{2}$与$\frac{\pi}{2}$之间，所以像在半平面$x > 1$内，且在$S$之外。因此
$$ f(S) \cap S = H_0 \cup H_1 , \qquad f^{-1}(x, y) = \begin{cases} \big( \frac13 x, \ 3y \big) & \text{on } H_0 , \\ \big( 1 - \frac13 x, \ 3 - 3y \big) & \text{on } H_1 . \end{cases} $$ {#eq:hors-inverse}
在$V_0$上，导数是主对角线上元素为$3$和$\frac13$的对角矩阵；在$V_1$上，是对角线上元素为$-3$和$-\frac13$的对角矩阵。两者的行列式都是$1$。

映射在直线$x = \frac13$和$x = \frac23$上不可微，这两条直线是弯曲段与直线段的连接处。把弯曲段改得光滑一些，使仿射公式在加宽的条带$x \le \frac13 + \epsilon$和$x \ge \frac23 - \epsilon$上保持不变，并把额外部分$f$映到$x = 1$的右侧，就可以消除这些尖角。于是$f$可以延拓为平面上的微分同胚。下文不依赖弯曲段的具体形状，因为关键的点从不进入$M$。

固定点逐条带求出。在$V_0$上，方程$3x = x$和$\frac13 y = y$给出$(0, 0)$。在$V_1$上，方程$3 - 3x = x$和$1 - \frac13 y = y$给出$(\frac34, \frac34)$。弯曲段没有固定点，因为它的像在$S$之外。

## 逐个坐标考虑

设$T$是$[0, \frac13] \cup [\frac23, 1]$上斜率为$3$的帐篷映射：
$$ T(t) = 3t \quad (0 \le t \le \tfrac13) , \qquad T(t) = 3 - 3t \quad (\tfrac23 \le t \le 1) . $$ {#eq:hors-tent}
由@eq:hors-map，对$V_0 \cup V_1$中的每个点，$f(x, y)$的第一个坐标都是$T(x)$，无论$y$是什么。由@eq:hors-inverse，对$H_0 \cup H_1$中的每个点，$f^{-1}(x, y)$的第二个坐标都是$T(y)$。所以一个点的未来由它的第一个坐标决定，过去由它的第二个坐标决定。

设$K_n$为满足下列条件的$t \in [0, 1]$组成的集合：$T^k(t) \in [0, \frac13] \cup [\frac23, 1]$对所有$0 \le k < n$成立。则$K_n = C_n$，即@def:cpt-cantor-set的康托尔集的第$n$层。事实上$K_0 = [0, 1] = C_0$。点$t$属于$K_{n+1}$，当且仅当$t \le \frac13$且$3t \in K_n$，或$t \ge \frac23$且$3 - 3t \in K_n$，所以
$$ K_{n+1} = \tfrac13 K_n \cup \big( 1 - \tfrac13 K_n \big) . $$
由@eq:cpt-cantor-step出发用归纳法可得：每个$C_n$在$t \mapsto 1 - t$下都对称。所以$1 - \frac13 C_n = \frac23 + \frac13 (1 - C_n) = \frac23 + \frac13 C_n$成立，并且由归纳法可知，对所有$n$，都有$K_n = C_n$。

::: proposition prop:hors-product-cantor (马蹄映射的不变集)
设$C$为康托尔集。

1. 点 $p = (x, y)$ 为 $S$ 的 $f^k(p) \in S$ 对所有 $k \ge 0$ 当且仅当 $x \in C$。然后对所有 $k \ge 0$ 有 $f^k(p) \in V_0 \cup V_1$。
2. 点$p = (x, y)$（属于$S$）在$S$中有一条逆轨道，也就是说，对于所有$k \ge 0$，存在点$p_{-k} \in S$，满足$p_0 = p$和$f(p_{-k-1}) = p_{-k}$，当且仅当$y \in C$。
3. $\Lambda = C \times C$是紧致的，$f(\Lambda) = \Lambda$，且$\Lambda$与$C$是同胚的。
:::

::: proof
1. 由于$f(M)$遗漏了$S$，点$f^{k+1}(p)$仅当$f^k(p)$位于$V_0 \cup V_1$时才可能在$S$中。当轨道保持在$V_0 \cup V_1$内时，$f^k(p)$的第一个坐标是$T^k(x)$。所以$f^k(p) \in S$对$k \le n$成立当且仅当$x \in K_n = C_n$，且轨道永远停留在$S$中当且仅当$x \in \bigcap_n C_n = C$。
2. $S$中的点在$S$中有原像，当且仅当该点位于$f(S) \cap S = H_0 \cup H_1$中。此时原像唯一，由@eq:hors-inverse给出，它的第二个坐标是$T(y)$。该点位于$H_0 \cup H_1$中，当且仅当$y \in [0, \frac13] \cup [\frac23, 1]$。第1部分的论证中，代入$y$和$f^{-1}$，即可得到这一结论。
3. 由第1和第2部分可知，$\Lambda = C \times C$ 是紧致的，因为 $C$ 是紧致的（@thm:cpt-cantor-set）。如果 $(p_k)$ 是 $p$ 在 @def:hors-horseshoe 中的一个序列，那么 $(p_{k+1})$ 是 $f(p)$ 的一个序列，$(p_{k-1})$ 是 $p_{-1}$ 的一个序列，且具有 $f(p_{-1}) = p$。因此 $f(\Lambda) = \Lambda$。最后，$C$ 与 $\Sigma_2$ 通过 @prop:symb-cantor 相互同胚，$\Sigma_2 \times \Sigma_2$ 与 $\Sigma_2$ 通过将两个序列交错的映射（$(s, t) \mapsto s_0 t_0 s_1 t_1 \ldots$）相互同胚。因此 $\Lambda$ 与 $C$ 相互同胚。
:::

@fig:hors-cantor-product绘制了第四阶段$C_4 \times C_4$，其中包含若干周期轨道。固定点$(0, 0)$和$(\frac34, \frac34)$位于$\Lambda$内，因为$\frac34 = 0.2020\ldots$在底数$3$下的表示仅包含数字$0$和$2$（@prop:cpt-cantor-digits）。下一节将通过其编码找出所有周期点。

::: figure fig:hors-cantor-product {fig=n10-hors-cantor-product panels=1 width=0.9}
马蹄形的不变集 $\Lambda = C \times C$，以 $C_4 \times C_4$ 中的 $256$ 方形表示，$C_4$ 位于两个坐标轴上。标出固定点 $(0, 0)$ 和 $(\frac34, \frac34)$，周期为 $2$ 的轨道 $\{ (\frac{3}{10}, \frac{9}{10}), (\frac{9}{10}, \frac{3}{10}) \}$，以及通过 $(\frac{3}{28}, \frac{27}{28})$ 和 $(\frac{3}{13}, \frac{9}{13})$ 的两个周期为 $3$ 的轨道，用空心线表示。
:::

$S$的大多数点离开。在$n$步之后仍留在其中的点向前移动形成$C_n \times [0, 1]$，其面积为$(\frac23)^n$。因此，其正向轨道保持在$S$中的点的集合面积为$0$，$\Lambda$的面积也相同。马蹄不吸引任何点。它是一个鞍型集合，轨道会在此附近长时间徘徊，然后才离开。

::: check chk:hors-horseshoe
1. 计算 $f(\frac14, \frac12)$ 和 $f(\frac56, \frac13)$。$(\frac14, \frac12)$ 在 $S$ 中是否有原像？
2. 证明$\frac14 \in C$，通过迭代$T$。下列点$(\frac14, \frac14)$、$(\frac14, \frac12)$和$(\frac12, \frac14)$中哪些在$\Lambda$内？
3. $S$中哪些点经过两步前进一步后退后仍位于$S$中？这些点构成的集合面积是多少？
:::
