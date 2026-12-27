---
title: 定理
---

本节证明一个定理，用各部分的群计算并集的群，并将该定理应用于楔和。图八是第一个例子，@fig:svk-cover显示了用于它的两个开集。

::: figure fig:svk-cover {fig=g5-svk-cover width=0.9}
图八是两个开集的并。(a) 集合$U$是左圆周加上右圆周的一段开弧；它形变收缩到左圆周。(b) 集合$V$是右圆周加上左圆周的一段开弧。(c) 交集$U \cap V$是在$x_0$处的四段开弧组成的十字，它是可缩的。
:::

## 命题

设$X$是开集$U_\alpha$（$\alpha \in A$）的并，每个开集都包含基点$x_0$。记$\pi_1(U)$为$\pi_1(U, x_0)$。包含映射$U_\alpha \to X$诱导出同态$j_\alpha \colon \pi_1(U_\alpha) \to \pi_1(X)$（@def:fgrp-induced），包含映射$U_\alpha \cap U_\beta \to U_\alpha$诱导出$i_{\alpha\beta} \colon \pi_1(U_\alpha \cap U_\beta) \to \pi_1(U_\alpha)$。由@thm:svk-free-product-universal可知，这些$j_\alpha$给出一个同态
$$ \Phi \colon \mathop{\ast}_{\alpha} \pi_1(U_\alpha) \to \pi_1(X) . $$
设$\omega \in \pi_1(U_\alpha \cap U_\beta)$。表示$\omega$的回路在$X$中得到同一个类，无论把它看作在$U_\alpha$中还是在$U_\beta$中。所以$j_\alpha i_{\alpha\beta} = j_\beta i_{\beta\alpha}$，且$\Phi$消去每个元素$i_{\alpha\beta}(\omega)\, i_{\beta\alpha}(\omega)^{-1}$。

::: theorem thm:svk-van-kampen (塞弗特−范·坎彭) {lean="none: Mathlib has no theorem of Seifert and van Kampen"}
设$X$是开集$U_\alpha$的并，这些开集都道路连通并包含$x_0$。

1. 如果每个$U_\alpha \cap U_\beta$都道路连通，那么$\Phi$是满射。
2. 如果每个$U_\alpha \cap U_\beta \cap U_\gamma$也道路连通，那么$\Phi$的核是元素$i_{\alpha\beta}(\omega)\, i_{\beta\alpha}(\omega)^{-1}$（对所有$\alpha$、$\beta$和$\omega \in \pi_1(U_\alpha \cap U_\beta)$）的正规闭包$N$。所以$\Phi$诱导出同构$\bigl( \mathop{\ast}_{\alpha} \pi_1(U_\alpha) \bigr) / N \cong \pi_1(X)$。

特别地，设$X = U \cup V$，其中$U$、$V$是开集，且$U$、$V$和$U \cap V$道路连通并包含$x_0$。那么这些包含关系诱导出同构
$$ \pi_1(U) \ast_{\pi_1(U \cap V)} \pi_1(V) \cong \pi_1(X) . $$
:::

最后一句是两个集合的情形：三重交集是$U$、$V$或$U \cap V$，而正规闭包是@def:svk-amalgam的$N$，这里用到映射$i_{UV}$和$i_{VU}$。所以 **Seifert-van Kampen 定理** 说明两件事。$\pi_1(X)$中的每个元素都是各部分中回路类的乘积。这些乘积之间的唯一关系是显然的那些，它们来自交集中的回路。

## 满射性，由勒贝格数引理得出

第一部分说，$X$中的每个回路都是各部分中回路的乘积。证明把回路切成小段，如@fig:svk-factorization所示。

::: figure fig:svk-factorization {fig=g5-svk-factorization width=0.9}
一个以$x_0$为基点的回路$f$，位于$U \cup V$中，在点$f(s_1)$、$f(s_2)$和$f(s_3)$处切成四段，每段都在$U$或$V$中。虚线路径$g_i$在$U \cap V$中从$x_0$走到$f(s_i)$。每一段在两端各接上一条虚线路径，就成为某一集合中一个以$x_0$为基点的回路。
:::

::: proof
我们证明第一部分。设$f$是以$x_0$为基点、位于$X$中的回路。集合$f^{-1}(U_\alpha)$构成紧区间$I$的一个开覆盖。由勒贝格数引理（@thm:cpt-lebesgue-number），存在一个划分$0 = s_0 < s_1 < \dots < s_m = 1$，使得每个$f([s_{i-1}, s_i])$都落在一个集合里，我们把这个集合记作$U_i$。设$f_i$是$f$在$[s_{i-1}, s_i]$上的路径，把它缩放为定义域$I$。那么$f$是$f_1 \cdot f_2 \cdots f_m$的重新参数化，所以这两个回路同伦，如第2.2节所述。

点$f(s_i)$位于$U_i \cap U_{i+1}$中，该空间是道路连通的，并且包含$x_0$。因此对$0 < i < m$，存在一条道路$g_i$，位于$U_i \cap U_{i+1}$中，从$x_0$到$f(s_i)$，如@fig:svk-factorization所示。设$g_0$和$g_m$为$x_0$处的常值道路。在每一点$\bar{g}_i \cdot g_i$处插入与常值道路同伦的道路$f(s_i)$:
$$ f \simeq (g_0 \cdot f_1 \cdot \bar{g}_1) \cdot (g_1 \cdot f_2 \cdot \bar{g}_2) \cdots (g_{m-1} \cdot f_m \cdot \bar{g}_m) . $$
第$i$个因子$h_i = g_{i-1} \cdot f_i \cdot \bar{g}_i$是$U_i$中以$x_0$为基点的回路。所以$[f] = j_{U_1}[h_1] \cdots j_{U_m}[h_m]$位于$\Phi$的像中。
:::

## 核的网格证明

第二部分说，各部分中回路之间的每个关系都来自交集。关系就是一个同伦，所以证明把同伦切成小块，就像第一部分把回路切开一样。类$[f] \in \pi_1(X)$的一个*因式分解*是形式乘积$[h_1] \cdots [h_k]$，其中每个$h_i$是某个$U_{\alpha_i}$中以$x_0$为基点的回路，$[h_i] \in \pi_1(U_{\alpha_i})$是它在该处的类，且$h_1 \cdots h_k \simeq f$在$X$中。所以因式分解是自由积中的一个词，它在$\Phi$下的像是$[f]$。如果两个因式分解可以通过有限次下列两种移动及其逆相互转换，就称它们是*等价的*：

(a) 将两个相邻项$[h_i][h_{i+1}]$替换为$[h_i \cdot h_{i+1}]$，当这两个项位于同一个$\pi_1(U_\alpha)$中时；

(b) 将项$[h_i] \in \pi_1(U_\alpha)$看作$\pi_1(U_\beta)$中的元素，当回路$h_i$位于$U_\alpha \cap U_\beta$中时。

移动 (a) 不改变自由积中的元素。移动 (b) 不改变它在商群$Q = \bigl( \mathop{\ast}_{\alpha} \pi_1(U_\alpha) \bigr) / N$中的像，因为它把$i_{\alpha\beta}(\omega)$换成$i_{\beta\alpha}(\omega)$，其中$\omega$是$h_i$在$\pi_1(U_\alpha \cap U_\beta)$中的类。所以等价的因式分解在$Q$中有相同的像。证明的关键是如下断言：同一类的任意两个因式分解都等价。第二部分由此推出。如果对词$w$有$\Phi(w) = 1$，那么$w$和空词是平凡类的两个因式分解，所以它们在$Q$中有相同的像。也就是说，$w \in N$。该断言的证明分四步。

1. 用勒贝格数把同伦切成小矩形，每个矩形都映入一个集合$U_\alpha$。平移各行，使每个角点至多落在三个矩形中（@fig:svk-homotopy-grid）。
2. 在$x_0$与每个角点的像之间，用位于该角点处各矩形对应集合交集内的路径连接。
3. 从正方形的底边走到顶边，一次走过一个矩形，并给每段走法配上一个因式分解。
4. 验证一步跨过一个矩形只会导致因式分解的变化由移动引起，并且首尾两个因式分解分别等价于给定的两个因式分解。

::: figure fig:svk-homotopy-grid {fig=g5-svk-homotopy-grid width=0.85}
同伦$F$的正方形$I \times I$，被切成若干矩形，各行像砖墙一样错开，使每个角至多落在三个矩形中。前九个矩形被涂上阴影。粗路径$\gamma_9$从左边缘通到右边缘，将它们与其余矩形分开。把$\gamma_9$推过矩形$R_{10}$，便得到$\gamma_{10}$。
:::

::: proof
我们证明该断言。设$[h_1] \cdots [h_k]$和$[h'_1] \cdots [h'_l]$是$[f]$的两个分解。那么存在从$h_1 \cdots h_k$到$h'_1 \cdots h'_l$的路径同伦$F \colon I \times I \to X$，且对所有$t$都有$F(0, t) = F(1, t) = x_0$。

第1步。集合$F^{-1}(U_\alpha)$构成紧正方形的开覆盖。设$\delta > 0$是该覆盖的一个勒贝格数（@thm:cpt-lebesgue-number），于是直径小于$\delta$的每个子集都被映到一个集合里。取划分$0 = s_0 < \dots < s_m = 1$和$0 = t_0 < \dots < t_n = 1$，使步长小于$\delta / 4$，$n$为奇数，且两个乘积的断点都在$s_i$中。在行$2, 4, \dots, n - 1$中，把每条内部竖边向右移动不到最小步长的四分之一，如@fig:svk-homotopy-grid所示。底行和顶行不动。现在每个矩形的直径都小于$\delta$，所以它被映到一个集合里，并且每个角点最多属于三个矩形。按行从下往上、每行从左到右给矩形编号，得到$R_1, \dots, R_{mn}$。设$U_r$是包含$F(R_r)$的一个集合。

第2步。把矩形的角点称为顶点。对每个顶点$v$，若$F(v) = x_0$成立，则令$g_v$为常路径。对其他顶点$v$，选一条从$x_0$到$F(v)$的路径$g_v$，使它落在含$v$的那些矩形的集合$U_r$的交集中。这个交集至多涉及三个集合，所以是路径连通的。对底边上的顶点$v$，我们另有要求。它属于一个或两个矩形，并且落在某个因子$h_i$的定义域内；我们令$g_v$落在这些集合与$U_{\alpha_i}$的交集里。这是至多三个集合的交集，所以路径存在。顶边和因子$h'_i$也照此处理。

第3步。对$0 \le r \le mn$，令$\gamma_r$为沿矩形边从正方形左边缘走到右边缘的路径，它把$R_1, \dots, R_r$与其他矩形分开。因此$\gamma_0$是底边，$\gamma_{mn}$是顶边。映射$F$把左右边缘都映到$x_0$，所以$F \gamma_r$是以$x_0$为基点的环。它沿着矩形的边行进。在途径的每个顶点$v$处插入$\bar{g}_v \cdot g_v$。这样在同伦意义下，$F \gamma_r$写成环$g_v \cdot F e \cdot \bar{g}_w$的乘积，每条从$v$到$w$的边$e$对应一个环。按路径$g$的选取，这样的每个环都落在以$e$为边的每个矩形的集合里。为每条边选一个这样的集合，就得到$[F \gamma_r]$的一个分解。并且$[F \gamma_r] = [f]$。在凸正方形中，$\gamma_r$在端点固定下同伦于：沿左边缘下行，沿$\gamma_0$走，再沿右边缘上行，这条路径。映射$F$把两条竖直线段都映到$x_0$，所以$F \gamma_r \simeq F \gamma_0 = h_1 \cdots h_k \simeq f$。选不同的集合，由变换(b)得到等价的分解。

第4步。路径$\gamma_r$和$\gamma_{r+1}$只在$R_{r+1}$的边上有差别。对$\gamma_r$和$\gamma_{r+1}$在$R_{r+1}$中的每条边，都取$U_{r+1}$作为它的集合。由变换(a)，这些边的项合并为每条路径的一个项。由限制在$R_{r+1}$上的$F$，这两个合并后的环在$U_{r+1}$中同伦，所以这两个项在$\pi_1(U_{r+1})$中相等。因此$\gamma_r$和$\gamma_{r+1}$的分解等价。

在底边上，落在$h_i$定义域内的顶点，其路径都在$U_{\alpha_i}$中。因此该定义域内各边的项都在$U_{\alpha_i}$中，变换(b)就在其中看待它们。由变换(a)，它们合成为$g_v \cdot h_i \cdot \bar{g}_w$的类，其中$v$和$w$是$h_i$定义域的两个端点。这些是断点，所以$F(v) = F(w) = x_0$和$g_v$，且$g_w$为常路径。因此$\gamma_0$的分解等价于$[h_1] \cdots [h_k]$。同样，$\gamma_{mn}$的分解等价于$[h'_1] \cdots [h'_l]$。由第4步，介于两者之间的所有分解都等价，断言得证。
:::

## 楔积

第一个应用是空间构成的楔（@def:spq-wedge）。设$X_\alpha$是带基点的空间，基点为$x_\alpha$，并假设每个$x_\alpha$在$X_\alpha$中都有开邻域$W_\alpha$，可形变收缩到$x_\alpha$上。例如，圆周上绕一点的一小段开弧，或球面上的一小个开球，都有这个性质。

::: proposition prop:svk-wedge (楔的群) {lean="none: the proof needs the theorem of Seifert and van Kampen, which Mathlib does not have"}
设每个$X_\alpha$都是路径连通的，且$x_\alpha$有如上所述的邻域$W_\alpha$。那么包含映射$X_\alpha \to \bigvee_\beta X_\beta$诱导一个同构
$$ \mathop{\ast}_{\alpha} \pi_1(X_\alpha, x_\alpha) \cong \pi_1 \Bigl( \bigvee_\beta X_\beta, x_0 \Bigr) , $$
其中$x_0$是楔上的点，它来自$x_\alpha$。
:::

::: proof
设$U_\alpha$是$X_\alpha$以及各个$W_\beta$（$\beta \neq \alpha$）在楔上的像。它在不交并中的原像是$X_\alpha \sqcup \bigsqcup_{\beta \neq \alpha} W_\beta$，这是开集，所以$U_\alpha$是开集。各$W_\beta$的形变收缩与$X_\alpha$上的恒等映射一起，在不交并上构成一个尊重粘合的同伦。商映射限制到开饱和集上，是从它到其像的商映射，见@ex:htpy-punctured-torus。于是由@cor:htpy-quotient-homotopy，该同伦下降到楔上，成为$U_\alpha$到$X_\alpha$的形变收缩。所以$U_\alpha$是路径连通的，并且包含映射诱导同构$\pi_1(X_\alpha) \cong \pi_1(U_\alpha)$（@lem:htpy-deformation-equivalence，@thm:fgrp-homotopy-invariance）。对$\alpha \neq \beta$，交集$U_\alpha \cap U_\beta$以及任意三个不同集合的三重交集，都是各$W_\gamma$的楔。它以同样的方式收缩到$x_0$上，所以是路径连通的，其群是平凡群。现在@thm:svk-van-kampen适用，于是$N$是平凡群。
:::

以集合$J$为索引的圆周楔，以基点周围的开弧为邻域$W_j$。每个圆周的群是$\mathbb{Z}$，由绕行一次的环生成（@thm:fgrp-circle）。由@ex:svk-free-group，若干个$\mathbb{Z}$的自由积是自由群。

::: example ex:svk-figure-eight (8字形)
群$\pi_1(S^1 \vee S^1, x_0)$是以$[a]$和$[b]$为生成元的自由群。约化词$a b$和$b a$不同，所以$[a][b] \neq [b][a]$，因而@fig:svk-opening中的环$a \cdot b$和$b \cdot a$不同伦。这回答了@sec:svk-examples中的问题。@prop:svk-wedge的证明用了@fig:svk-cover中的集合$U$和$V$。θ图$\Theta$和去掉一个点的环面都同伦等价于8字形（@prop:htpy-theta，@ex:htpy-punctured-torus），所以它们的群相同，都是$F_2$（@thm:fgrp-homotopy-invariance）。平面去掉点$p = (-1, 0)$和$q = (1, 0)$后是$U = \{ x < \tfrac12 \} \setminus \{ p \}$与$V = \{ x > -\tfrac12 \} \setminus \{ q \}$的并。每个都是凸集去掉一个点，可沿从该点出发的射线收缩到它周围的小圆周上，所以它的群是$\mathbb{Z}$。交集是一个带状区域，它是凸的。因此两集合的情形再次得到群$\mathbb{Z} \ast \mathbb{Z} = F_2$。F6 第5.3节对这个8字形陈述了这个结果。
:::

更一般地，$n$个圆周的楔，其群是$F_n$。由于$F_n$的交换化是$\mathbb{Z}^n$，$n$不同的$n$个圆周的楔，同伦型不同。

定理的假设是必要的。圆周是两个可缩开弧$U$和$V$的并，它们的交集有两个路径分支。如果定理成立，$\pi_1(S^1)$应是平凡群，但它实际是$\mathbb{Z}$。@exr:svk-arcs-circle考察了这种情况，章末的链接部分解释了如何用更多基点来修补。

::: check chk:svk-theorem
1. 设$X = S^2$是$U = S^2 \setminus \{ N \}$与$V = S^2 \setminus \{ S \}$的并，其中$N$和$S$是极点。@thm:svk-van-kampen对$\pi_1(S^2)$给出什么？
2. 设$X = S^1 \vee S^1 \vee S^1$，环为$a$、$b$、$c$。环$a \cdot b \cdot \bar{a} \cdot \bar{b} \cdot c$是零伦的吗？
3. 在第1部分的证明中，为什么路径$g_i$不能只在$U_i$中取？
:::
