---
title: 有限空间
---

一个有限点的空间似乎太小，不足以用于同伦理论。一个带有离散拓扑的有限集合，就是一些孤立的点，从$I$到它的每一个映射都是常值映射。但对有限集合赋予其他拓扑结构时，会得到与圆以及每个有限多面体具有相同同伦群和同调群的空间。此时，同伦类型可以通过有限计算来决定。

## 把有限空间看作序

::: definition def:htpy-finite-space (有限空间)
一个**有限拓扑空间**是点集为有限集合的拓扑空间。对于有限空间$X$中的一个点$x$，令$U_x$为包含$x$的所有开集的交集。当$x \in U_y$成立时，记作$x \le y$。
:::

开集的个数是有限的，所以$U_x$是开集，且它是包含$x$的最小开集。关系$\le$是自反的，因为$x \in U_x$。它具有传递性：如果$x \in U_y$且$y \in U_z$，则$U_y \subseteq U_z$，因为$U_z$是包含$y$的开集，所以$x \in U_z$。一个既是自反又是传递的关系称为*偏序关系*。因此$x \le y$当且仅当$U_x \subseteq U_y$。

当集合$U \subseteq X$满足$y \in U$和$x \le y$能推出$x \in U$时，称它为*下集*。$X$的开集恰好是下集。包含$y$的开集$U$一定包含$U_y$，所以它是下集。下集$U$是开集$U_y$的并，其中$y \in U$，所以它是开集。因此，拓扑给出预序，预序也反过来给出拓扑。反之，有限集合上的每个预序，其下集构成一个拓扑，且该拓扑的序就是这个预序。因此，有限空间与有限预序是同一回事。$X$的子空间$A$中，$z \in A$的最小开集是$U_z \cap A$，所以$A$带有由原序限制得到的序。

空间 $X$ 是 $T_0$（@def:sax-t0）当且仅当该预序关系是反对称的，即为偏序。两个点 $x$ 和 $y$ 满足 $x \le y$ 和 $y \le x$，则有 $U_x = U_y$，因此每个开集都包含两者或都不包含。所以，有限 $T_0$ 空间就是一个有限偏序，我们通过它的哈斯图来表示它，较小的点画在下方。开点是极小点，闭点是极大点。例如，两点 $a$ 和 $b$ 满足 $a < b$ 的集合，其开集为 $\varnothing$、$\{ a \}$ 和 $\{ a, b \}$。

::: proposition prop:htpy-finite-continuous (连续映射保持顺序。)
有限空间之间的映射$f \colon X \to Y$连续，当且仅当$x \le y$能推出$f(x) \le f(y)$。
:::

::: proof
设$f$连续，且设$x \le y$。集合$f^{-1}(U_{f(y)})$是开集且包含$y$，所以它包含$U_y$和$x$。因此$f(x) \in U_{f(y)}$，即$f(x) \le f(y)$。反之，设$f$保持序关系，且设$V$是$Y$的一个开集。若$y \in f^{-1}(V)$且$x \le y$，则$f(x) \le f(y)$且$f(x) \in V$，因为$V$是下集。所以$f^{-1}(V)$是下集，且是开集。
:::

对于到有限空间的映射$f, g \colon X \to Y$，若对每个$x$都有$f(x) \le g(x)$，则记作$f \le g$。

::: lemma lem:htpy-finite-order-homotopy (可比较的映射是同伦的) {lean="none: this library has not stated it yet"}
设$X$是一个空间，$Y$是一个有限空间，$f, g \colon X \to Y$是满足$f \le g$的映射。则$f \simeq g$，且保持使$f$和$g$相等的点不变。
:::

::: proof
设 $H(x, t) = f(x)$ 对于 $t < 1$ 和 $H(x, 1) = g(x)$。设 $V$ 在 $Y$ 中是开集。若 $g(x) \in V$，则 $f(x) \in V$，因为 $f(x) \le g(x)$ 且 $V$ 是一个下集。所以 $g^{-1}(V) \subseteq f^{-1}(V)$，且
$$ H^{-1}(V) = \bigl( f^{-1}(V) \times [0, 1) \bigr) \cup \bigl( g^{-1}(V) \times I \bigr) , $$
因此$H$是从$f$到$g$的同伦。若点$x$满足$f(x) = g(x)$，则对每个$t$都有$H(x, t) = f(x)$。
:::

::: lemma lem:htpy-finite-fence (有限空间之间的同伦是栅栏) {lean="none: this library has not stated it yet"}
设$X$和$Y$是有限空间。映射$f, g \colon X \to Y$同伦，当且仅当存在映射$f = f_0, f_1, \dots, f_n = g$，使得对每个$i$都有$f_{i-1} \le f_i$或$f_{i-1} \ge f_i$。
:::

::: proof
由@lem:htpy-finite-order-homotopy和@thm:htpy-equivalence-relation，这样的序列给出$f \simeq g$。反之，设$H$是从$f$到$g$的同伦，并设$t \in I$。对每个$x$，集合$H^{-1}(U_{H(x, t)})$是$X \times I$中的开集，且包含$(x, t)$。因此它包含一个集合$U_x \times J$，其中$J$是包含$t$的开区间，因为$U_x$是包含$x$的最小开集。$x$只有有限多个点，所以存在一个包含$t$的开区间$J_t$，能同时适用于所有这些点。对$s \in J_t$，有$H(x, s) \in U_{H(x, t)}$，即$H_s \le H_t$。集合$J_t$覆盖$I$，所以由@thm:cpt-lebesgue-number可知，存在点$0 = s_0 < s_1 < \dots < s_m = 1$，使每个$[s_{i-1}, s_i]$都落在某个区间$J_{t_i}$内。于是对每个$i$都有$H_{s_{i-1}} \le H_{t_i} \ge H_{s_i}$，而序列$H_{s_0}, H_{t_1}, H_{s_1}, \dots, H_{s_m}$从$f$到$g$。
:::

## 拍点

从现在起，所有有限空间都是$T_0$，因此它们是偏序。设$\hat{U}_x = \{ y : y < x \}$和$\hat{F}_x = \{ y : y > x \}$。

::: definition def:htpy-beat-point (拍点)
有限$T_0$空间中的点$x$称为**下拍点**，当$\hat{U}_x$有最大元；称为**上拍点**，当$\hat{F}_x$有最小元。**拍点**是下拍点或上拍点。
:::

在哈斯图中，若从$x$恰好有一条边向下，则$x$是下拍点；若从$x$恰好有一条边向上，则它是上拍点。

::: proposition prop:htpy-beat-point-removal (移除一个拍点) {lean="none: the proof needs that comparable maps into a finite space are homotopic, which this library has not stated yet"}
设$x$是有限$T_0$空间$X$的一个拍点。则$X \setminus \{ x \}$是$X$的变形收缩核。
:::

::: proof
设$x$是下拍点，$y$是$\hat{U}_x$的最大元。定义$r \colon X \to X \setminus \{ x \}$：令$r(x) = y$，并对$z \ne x$令$r(z) = z$。映射$r$保持序关系。若$z < x$，则$z \le y = r(x)$。若$x < z$，则$r(x) = y < x < z$。其他点对都不涉及$x$。因此$r$是一个收缩映射，参见@prop:htpy-finite-continuous。设$i$为包含映射。则$i r \le \mathrm{id}_X$，且这两个映射在$X \setminus \{ x \}$上一致。因此@lem:htpy-finite-order-homotopy给出从$i r$到$\mathrm{id}_X$的同伦，且在$X \setminus \{ x \}$上保持不变；它的反向给出变形收缩。对上拍点，$r(x)$是$\hat{F}_x$的最小元，且$i r \ge \mathrm{id}_X$。
:::

::: definition def:htpy-minimal-space (最小有限空间)
一个**极小有限空间**是没有击点的有限$T_0$空间。有限$T_0$空间$X$的一个*核*，是从$X$中逐个移除击点后得到的极小有限空间。
:::

每一个有限$T_0$空间都有一个核心：不断移除孤立点，直到无法再移除为止。由于每一步都移除一个点，这个过程会终止。由@prop:htpy-beat-point-removal和@lem:htpy-deformation-equivalence可知，$X$同伦等价于其每一个核心。

## Stong定理

::: lemma lem:htpy-minimal-identity (接近恒等映射的映射) {lean="none: this library has not stated it yet"}
设$X$为一个最小有限空间，设$f \colon X \to X$为一个映射，具有$f \le \mathrm{id}_X$或$f \ge \mathrm{id}_X$。则$f = \mathrm{id}_X$。
:::

::: proof
设$f \le \mathrm{id}_X$。我们对$U_x$中点的个数进行归纳，来证明$f(x) = x$。假设对每个$z < x$都有$f(z) = z$。若$f(x) \ne x$，则$f(x) < x$，因此$f(x) \in \hat{U}_x$。对每个$z \in \hat{U}_x$，有$z = f(z) \le f(x)$。所以$f(x)$是$\hat{U}_x$中的最大元素，$x$是一个下击点。这不可能，因此$f(x) = x$。情形$f \ge \mathrm{id}_X$同理，只需将序关系反向。
:::

::: theorem thm:htpy-stong (强) {lean="none: the statement uses the core of a finite space, which this library has not defined yet"}
两个极小有限空间同伦等价，当且仅当它们同胚。所以，两个有限$T_0$空间同伦等价，当且仅当它们的核同胚。
:::

证明分为三个步骤。

1. 由@lem:htpy-finite-fence，把同伦等价中的两个同伦写成栅栏形式。
2. 沿每道栅栏从恒等映射端出发，每一步都用@lem:htpy-minimal-identity。
3. 由@prop:htpy-beat-point-removal，由极小空间得到核。

::: proof
第一步：设$X$和$Y$为极小的，设$f \colon X \to Y$和$g \colon Y \to X$为满足$g f \simeq \mathrm{id}_X$和$f g \simeq \mathrm{id}_Y$的映射。由@lem:htpy-finite-fence可知，对每个$i$，存在满足$h_{i-1}$和$h_i$的映射$g f = h_0, h_1, \dots, h_n = \mathrm{id}_X$，且这些映射彼此可比。

第二步。映射$h_{n-1}$与$\mathrm{id}_X$可比，因此由@lem:htpy-minimal-identity得$h_{n-1} = \mathrm{id}_X$。然后$h_{n-2}$与$\mathrm{id}_X$可比，所以$h_{n-2} = \mathrm{id}_X$。沿栅栏向下，得$g f = h_0 = \mathrm{id}_X$。同理可得$f g = \mathrm{id}_Y$。所以$f$是连续双射，且其连续的逆是$g$，故它是同胚。

第三步。设$X_c$和$Y_c$分别是有限$T_0$空间$X$和$Y$的核。则$X \simeq X_c$和$Y \simeq Y_c$。若$X \simeq Y$，则$X_c \simeq Y_c$，且由第二步知两核同胚。反之，若$X_c \cong Y_c$，则$X \simeq X_c \simeq Y_c \simeq Y$。
:::

::: corollary cor:htpy-core-unique (核心是唯一的) {lean="none: the statement uses the core of a finite space, which this library has not defined yet"}
有限$T_0$空间的所有核都同胚。有限$T_0$空间可缩，当且仅当它的核是一个点。
:::

::: proof
$X$的两个核都与$X$同伦等价，因此由@thm:htpy-stong它们同胚。一个点本身是一个极小有限空间。若$X$可缩，则它的核与一个点同伦等价，因此由@thm:htpy-stong该核就是一个点。反之，若核是一个点，则$X$与一个点同伦等价，因此$X$可缩。
:::

## 四点圆

设$S$为由四个点$a$、$b$、$c$、$d$构成的空间，其中$a < c$、$a < d$、$b < c$、$b < d$。它的开集都是向下集，因此$a$和$b$是开点，$c$和$d$是闭点（@fig:htpy-finite）。集合$\hat{U}_c = \{ a, b \}$没有最大元素，$\hat{F}_a = \{ c, d \}$没有最小元素。$d$和$b$也是如此。所以$S$没有击点，它是一个有四个点的极小有限空间。由@cor:htpy-core-unique知，$S$不可缩。

空间$S$看起来像一个圆，由两个开弧$a$和$b$以及两个闭点$c$和$d$构成，每个闭点都位于两个弧的端点。第7.5节计算了它的同调，其同调与$S^1$相同。McCord定理（@exr:htpy-mccord）解释了原因：有映射$S^1 \to S$，它在基本群和同调上诱导同构。但$S^1$和$S$不具有相同的同伦类型。空间$S$是连通的，因此映射$S \to S^1$的像是豪斯多夫空间中的有限连通子集，从而只是一个点。所以每个映射$S \to S^1$都是常值映射，而同伦等价会使$\mathrm{id}_{S^1}$零伦。第2章表明它并非零伦。

::: figure fig:htpy-finite {fig=g5-htpy-finite width=0.9}
有限空间的哈斯图。（a）五个点的空间：在四点圆上加入位于$c$之上的点$e$。从$e$向下恰好有一条边，所以$e$是下击点；从$c$向上恰好有一条边，所以$c$是上击点。（b）移除$e$，得到向四个点的变形收缩。（c）四点圆$S$，没有击点，画成一个圆：开点$a$和$b$是两段开弧，闭点$c$和$d$连接弧的端点。
:::

在@fig:htpy-finite(a)中，$e$和$c$都是击点。移除$e$得到$S$。移除$c$得到点$a$、$b$、$d$和$e$，其中$a, b < d$是$a, b < e$，因为$X$中$a < c < e$。这又是$S$的一个副本，正如@cor:htpy-core-unique所述。

## 计算核心

::: algorithm alg:htpy-core (有限空间的核心)
1. 输入：有限$T_0$空间$X$，用$\{ 0, 1, \dots, n - 1 \}$上的偏序表示
2. 找出一点$x$，使得$\hat{U}_x$有最大元素，或$\hat{F}_x$有最小元素
3. 若不存在这样的点，返回 $X$
4. 从$X$中移除$x$，然后进行第2步
:::

`examples/G5/finitespace/finitespace.go`中的函数`Core`遵循这个算法。它移除索引最小的击点，或按要求移除索引最大的击点，以便检验结果与选择无关。

每轮至多检验$n$个点并移除一个点，每次检验只需查看某一点下方和上方的点。所以运行时间以$n$的多项式为界。

有限空间来自单纯复形，第6章会讲这一点。设$0, 1, \dots, m$为顶点，其上的单纯复形是一个由非空子集组成的集合$K$，这些子集称为面，并且每个面的任意非空子集也是面。它的*面空间*$\mathcal{X}(K)$是全体面按包含关系排序得到的集合。

::: algorithm alg:htpy-face-poset (单纯复形的面空间)
1. 输入：单纯复形$K$的极大面$\sigma_1, \dots, \sigma_k$
2. 对于每一个$\sigma_j$，列出$\sigma_j$的非空子集，并确保每个子集仅出现一次。
3. 按大小排序，若大小相同则按名称排序。
4. 返回这些面，其中当$\tau \subseteq \sigma$时$\tau \le \sigma$
:::

同一文件中的函数`FacePoset`按$0$到$9$的顶点执行这个算法，用位掩码列出$\sigma_j$的子集。

::: example ex:htpy-triangle-core (三角形)
顶点为$0$、$1$和$2$的三角形有$7$个面：三个顶点、三条边和面$012$。它的面空间有最大元素$012$，所以每条边都是上击点。程序按顺序移除面$01$、$0$、$1$、$02$、$2$、$12$，留下核$\{ 012 \}$。移除$01$后，顶点$0$只在$02$和$012$下方、在$02 < 012$上方，所以$0$是上击点。因此三角形的面空间可缩。
:::

三角形的边界由除$012$以外的$6$个面组成。它的面空间没有击点，所以它就是自己的核（@exr:htpy-triangle-boundary-core）。它有$6$个点，而$S$有$4$个点，所以由@thm:htpy-stong知，这两个空间不具有相同的同伦类型，尽管它们都是圆的模型。

::: check chk:htpy-finite
1. 列出四点圆的开集 $S$。
2. 有最大元素的有限空间可缩吗？请说明理由。
3. 在三角形的面空间中，移除任何点之前，哪些点是击点？
:::
