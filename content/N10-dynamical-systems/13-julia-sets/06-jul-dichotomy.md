---
title: 连通或尘埃
---

曼德布罗特集最初是作为参数图绘出的，但它也是一份形状目录。$c$是否位于$M$中，决定了$K_c$的形状，而形状只有两类。

::: theorem thm:jul-dichotomy (二分法)
若$c \in M$，则$K_c$和$J_c$都是连通的。若$c \notin M$，则$K_c = J_c$，且它与康托尔集同胚。
:::

我们陈述法图与朱利亚的这个定理，不给出完整证明 [@carleson1993; @milnor2006]。思路如下。设$R$为逃逸半径，记$W_n = f^{-n}(D_R)$，于是$K_c = \bigcap_n W_n$，其中$W_0 \supseteq W_1 \supseteq \cdots$。在$z \mapsto z^2 + c$下，由一条闭曲线围成的区域，若含有临界值$c$，其原像仍是这样一个区域；若不含，则原像是两个不相交的区域。若$0 \in K_c$，则$c = f(0)$位于每个$W_n$中。所以每个$W_{n+1} = f^{-1}(W_n)$都是连通的，而紧致连通集合的嵌套交也是连通的。若$0 \notin K_c$，则某个$W_n$不包含$c$；从这一步起，每一块都分裂成两块，就像@fig:jul-escape的$c$从第$33$步起那样（@pit:jul-grid）。当$c = i$时，$0$的轨道落到一个排斥循环上（@exr:jul-misiurewicz）。此时$K_i$是连通的，而且没有内部，所以$K_i = J_i$，即@fig:jul-opening的树 [@carleson1993]。第二个结论的证明需要超出本章的知识。在本节其余部分，当$|c|$足够大、使各块按固定速率缩小时，我们完成第二半的证明。

::: theorem thm:jul-cantor (康托尔朱利亚集)
设 $|c| \ge (3 + \sqrt6)/2 = 2.724745$。则 $K_c = J_c$，且存在一个同胚 $h \colon \Sigma_2 \to K_c$，满足 $h \circ \sigma = f_c \circ h$，其中 $\Sigma_2$是@def:symb-sequence-space的序列空间，$\sigma$为移位（@def:symb-shift）。特别地，$K_c$与康托尔集同胚。
:::

同样的结论对每个$|c| > 2$都成立 [@carleson1993; @milnor2006]。用同样的证明，@exr:jul-cantor-extend可以把界降到$(5 + 2\sqrt5)/4 = 2.368034$；整个范围则需要@thm:jul-dichotomy背后的思想。

::: proof
设 $r = |c| - \frac12$，因此由 $|c|$ 的界可得 $r^2 - r \ge |c|$，且 $r > 1$。设 $D$ 为闭圆盘 $|z| \le r$。

1. 逃逸。对于$|z| > r$，由于$-|c| - r \ge -r^2$，
$$ |f(z)| - r \ge |z|^2 - |c| - r \ge |z|^2 - r^2 \ge 2r(|z| - r) . $$
所以，超出$r$的部分每一步都乘以因子$2r > 1$，任何离开$D$的轨道都会逃逸。因此，$K_c \subseteq D$且$f^{-1}(D) \subseteq D$。
2. 两条分支。若$z \in D$，则$u = z - c$位于以$-c$为中心、半径为$r$的圆盘$D'$内，且$|u| \ge |c| - r = \frac12$。由于$r < |c|$，圆盘$D'$不与射线$\{ tc : t \ge 0 \}$相交。记$-c = |c| e^{i\theta}$，对偏离射线的$u$，令$g(u) = \sqrt{|u|}\, e^{i\varphi/2}$，其中$\varphi$是$u$在$(\theta - \pi, \theta + \pi)$中的辐角。则$g$连续，且$g(u)^2 = u$，其值位于过$0$的开半平面$H$内。由$(g(u) - g(v))(g(u) + g(v)) = u - v$和$g(u) + g(v) \ne 0$可得$g'(v) = 1/(2g(v))$。
3. 两部分。$z \in D$的原像为$G_0(z) = g(z - c)$和$G_1(z) = -g(z - c)$。因此$f^{-1}(D) = V_0 \cup V_1$，其中$V_i = G_i(D)$，且$V_0 \subseteq H$、$V_1 \subseteq -H$互不相交。由步骤1可知，二者均位于$D$中。
4. 压缩。在$D$上，有$|G_i'(z)| = 1/(2\sqrt{|z - c|}) \le \kappa = 1/(2\sqrt{|c| - r}) = 1/\sqrt2$。函数$G_i$作为平面上的映射，其导数是乘以$G_i'(z)$，范数为$|G_i'(z)|$。由于$D$是凸集，由中值不等式（@thm:bder-mean-value）可得$|G_i(z) - G_i(w)| \le \kappa |z - w|$在$D$上成立。
5. 编码。对字$w = w_0 \cdots w_{n-1}$，令$V_w = G_{w_0} \circ \cdots \circ G_{w_{n-1}}(D)$为所有满足$f^j(z) \in V_{w_j}$（$j < n$）的$z \in D$组成的集合。它是紧集，非空，直径至多为$2r\kappa^n$。对$s \in \Sigma_2$，集合$V_{s_0 \cdots s_{n-1}}$是嵌套的，因此由@cor:cpt-nested-compact，它们交于唯一一点$h(s)$，且它的轨道始终在$D$中，所以$h(s) \in K_c$。
6. 共轭。若$z \in K_c$，则每个$f^j(z)$位于$K_c \subseteq f^{-1}(D) = V_0 \cup V_1$中，且恰好位于两部分之一。它的符号序列$s$满足$h(s) = z$，且没有其他序列满足，因此$h$是双射。若$s$与$t$的前$n$项相同，则$|h(s) - h(t)| \le 2r\kappa^n$，所以$h$连续。由于$\Sigma_2$是紧的，$h$是同胚。因为$f \circ G_{s_0}$是恒等映射，故$f(V_{s_0 \cdots s_n}) = V_{s_1 \cdots s_n}$，从而得到$f(h(s)) = h(\sigma(s))$。
7. 没有内点。由@prop:symb-cantor，$\Sigma_2$，因此$K_c$与康托尔集同胚。圆盘是连通的，所以它不包含在$K_c$中。因此$K_c$没有内点，且$J_c = K_c$。
:::

其证明就是逻辑斯蒂映射在@thm:symb-logistic中超过$4$时证明的复形式。在那里，两部分是区间，压缩来自$|f'| > 1$。这里，两部分是$f^{-1}(D)$的两部分，压缩来自$|G_i'| = 1/(2|G_i|)$，它之所以小，是因为$V_0$和$V_1$离$0$很远。对实数$c \le -(3 + \sqrt6)/2$，康托尔集位于直线上。设$\beta = \frac12 + \sqrt{\frac14 - c}$，则$\beta^2 = \beta - c$。$|c|$的上界与$\beta \le r$相同，所以区间$I = [-\beta, \beta]$位于$D$中。对$x \in I$可得$0 < x - c \le \beta^2$，所以$G_0(x) = \sqrt{x - c}$和$G_1(x) = -\sqrt{x - c}$位于$I$中。因此，对每个$s \in \Sigma_2$，集合$V_{s_0 \cdots s_{n-1}} \cap I$是紧的、嵌套的且非空，其公共点$h(s)$位于$I$中。所以$K_c \subseteq I$。由@eq:jul-logistic-parameter，$c < -2$对应于$\mu > 4$，而$K_c$是@thm:symb-logistic在其他坐标下的康托尔集$\Lambda$。对每个实数$c < -2$也成立 [@milnor2006]。

@fig:jul-cantor展示了$c = -1.5 + 2i$（其中$|c| = 2.5$）构造的前三层。此$c$位于@exr:jul-cantor-extend的范围内，其中$r = 2.2$且$\kappa = 0.9129$。

::: figure fig:jul-cantor {fig=n10-jul-cantor panels=1 width=0.8}
$K_c$，其中$c = -1.5 + 2i$。圆盘$D_r$由圆周界定，满足$r = 2.2$。其内有$f^{-1}(D_r)$的两部分$V_0$和$V_1$，即$f^{-2}(D_r)$的$4$部分和$f^{-3}(D_r)$的$8$部分，层级越高颜色越深。点：$K_c$中经逆迭代得到的$300$个点。
:::

@fig:jul-opening的第四幅图，对$c = -0.8 + 0.4i$，位于范围的另一端。这里$|c| = 0.8944$，远低于上述证明中的界限，因此只有@thm:jul-dichotomy告诉我们$K_c$是康托尔集。$0$的轨道在第$7$步首次离开$D_2$。所以$c = f(0)$在$W_5$中但不在$W_6$中，而$W_7$是最先分裂成两部分的区域。对@fig:jul-escape的$c$，第一次分裂直到第$33$步才出现，此后各部分过于接近，在网格上无法分开。

## 关于 M 的信息有哪些？

二分法把$M$变成$c$的集合，其中$J_c$连通。Mandelbrot 于 1980 年用计算机绘制了它，作为映射$z \mapsto \lambda z(1 - z)$下$\lambda$的集合 [@mandelbrot1980]。Brooks 和 Matelski 早在 1978 年研究 Möbius 映射群时就绘制过它，该研究于 1981 年发表 [@brooks1981]。当时的打印图像显示出一些斑点，似乎与主体分离。Douady 和 Hubbard 证明$M$连通，因此这些岛屿通过细得画不出来的丝线与主体相连 [@douady1982；@douady1984]。Shishikura 证明$\partial M$的豪斯多夫维数为$2$，达到平面子集所能达到的最大值 [@shishikura1998]。$M$是否局部连通仍是未解问题。若能证明是，就能用其各部分的组合完全描述$M$。

::: check chk:jul-dichotomy
1. $K_c$对$c = i$是否连通？对$c = 3i$呢？
2. 在证明中，为什么$V_0 \cap V_1$是空集？
3. $K_c$中的哪个点对应常数序列$(0, 0, \ldots)$？
:::
