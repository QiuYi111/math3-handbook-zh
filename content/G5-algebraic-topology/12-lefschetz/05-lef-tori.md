---
title: 环面的映射
---

在环面上，该定理不仅找到一个不动点，还统计所有不动点的数量，当$L(f) \neq 0$成立时，其数量为$|L(f)|$。

## 环面的线性映射

设 $T^n = \mathbb{R}^n / \mathbb{Z}^n$，设 $A$为一个 $n \times n$整数矩阵。由于 $A \mathbb{Z}^n \subseteq \mathbb{Z}^n$，$\mathbb{R}^n$上的映射 $x \mapsto A x$诱导了一个映射
$$ f_A \colon T^n \to T^n , \qquad f_A(x + \mathbb{Z}^n) = A x + \mathbb{Z}^n . $$
对于$n = 1$而言，这是$z \mapsto z^d$带有$A = (d)$。映射$f_A$在$\det A = \pm 1$时是同胚，因为$A^{-1}$此时是整数矩阵。

回路$t \mapsto t e_j$（$0 \le t \le 1$）是$T^n$的第$j$个圆周。它的像$t \mapsto t A e_j$提升为从$0$到列$A e_j$的道路，所以它同伦于回路$\sum_i a_{ij} e_i$。因此$f_*$在$\pi_1(T^n) \cong \mathbb{Z}^n$上是矩阵$A$，由@thm:shom-hurewicz，在$H_1(T^n) \cong \mathbb{Z}^n$上也是它。

::: theorem thm:lef-torus (线性映射在环面上的不动点) {lean="none: the proof needs the homology of the torus, which this library has not stated yet"}
设$A$为一个$n \times n$整数矩阵。

1. $L(f_A) = \det(I - A)$.
2. 若$\det(I - A) \neq 0$，则$f_A$恰好有$|\det(I - A)|$个不动点，即点$x + \mathbb{Z}^n$满足$(A - I) x \in \mathbb{Z}^n$。
:::

::: proof
第一部分：设$\alpha_1, \ldots, \alpha_n$为$H^1(T^n)$的一组基，与各圆对偶，如@prop:cup-tn所示。由@prop:coh-free-case可知，$f^*$在$H^1$上等于$f_*$的转置，因此$f^* \alpha_i = \sum_j a_{ij} \alpha_j$。对于$S = \{ i_1 < \cdots < i_k \}$，按规则$\alpha_j^2 = 0$和$\alpha_j \alpha_l = - \alpha_l \alpha_j$展开$f^* \alpha_S = f^* \alpha_{i_1} \cdots f^* \alpha_{i_k}$。$\alpha_S$的系数是$S$的所有排列的交错和，也就是由$S$中的行与列构成的余子式$\det A_{S S}$。所以$\operatorname{tr} f^*|_{H^k} = \sum_{|S| = k} \det A_{S S}$。再由@prop:coh-free-case，$f_*$在$H_k$上的迹相同，因此
$$ L(f_A) = \sum_{S \subseteq \{ 1, \ldots, n \}} (-1)^{|S|} \det A_{S S} . $$
$I - A$的第$j$列为$e_j - A e_j$。行列式对每一列都是线性的，所以$\det(I - A)$是对列集合$S$求和，每一项取$- A e_j$。在这一项中，沿列$e_j$展开，条件是$j \notin S$，得到$(-1)^{|S|} \det A_{S S}$。所以两个和相等。

第二部分：点$x + \mathbb{Z}^n$是固定点，当且仅当$A x - x \in \mathbb{Z}^n$。令$B = A - I$，其中$\det B = \pm \det(I - A) \neq 0$。映射$x \mapsto B x$是从$B^{-1} \mathbb{Z}^n / \mathbb{Z}^n$（固定点集合）到$\mathbb{Z}^n / B \mathbb{Z}^n$的双射。由@thm:fab-smith可知，$B = P D Q$中$P$和$Q$都是幺模（行列式为±1）的，并有一个对角矩阵$D$，其元素为$d_1, \ldots, d_n$。所以$\mathbb{Z}^n / B \mathbb{Z}^n \cong \mathbb{Z}^n / D \mathbb{Z}^n$，它有$|d_1 \cdots d_n| = |\det B|$个元素。
:::

在每个固定点处，$f_A$看起来就像线性映射$A$在$\mathbb{R}^n$的固定点附近。所有固定点都带同一个符号，即$\det(I - A)$的符号，所以固定点的个数是$|L(f_A)|$。对于一般映射，固定点带有符号，即固定点指数，它们的和是$L(f)$。这里不定义指数。

## 猫映射

拿
$$ A = \begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix} , \qquad \det A = 1 , \qquad \operatorname{tr} A = 3 . $$ {#eq:lef-cat-matrix}
映射$f_A$是$T^2$的一个同胚。它沿特征值$\lambda = \frac{3 + \sqrt{5}}{2}$的特征向量方向拉伸单位正方形，沿另一个方向压缩，然后将各部分剪开并重新拼回正方形（@fig:lef-cat-map）。

::: figure fig:lef-cat-map {fig=g5-lef-cat-map width=0.95}
(a)$A$下单位正方形的像，是以$0$、$(2, 1)$、$(3, 2)$、$(1, 1)$为顶点的平行四边形。(b) 沿$\mathbb{Z}^2$的直线剪开这个平行四边形，再把各块用整数向量移回单位正方形。它们恰好覆盖正方形一次，因为$\det A = 1$。
:::

::: proposition prop:lef-cat-map (猫映射) {lean="none: the proof needs the homology of the torus, which this library has not stated yet"}
对于@eq:lef-cat-matrix的矩阵$A$，$L(f_A) = -1$，而$0$是$f_A$的唯一不动点。映射$f_{A^2}$有$5$个不动点$\frac{k}{5}(1, 2)$，即$k = 0, \ldots, 4$，在模$\mathbb{Z}^2$意义下。
:::

::: proof
$\det(I - A) = (1 - 2)(1 - 1) - (-1)(-1) = -1$。所以由@thm:lef-torus得$L(f_A) = -1$，且只有一个不动点，即$0$。接着，$A^2 = \begin{pmatrix} 5 & 3 \\ 3 & 2 \end{pmatrix}$，$\det(I - A^2) = (-4)(-1) - 9 = -5$。所以$f_{A^2}$有$5$个不动点。对于$x = \frac{1}{5}(1, 2)$，$(A^2 - I) x = \frac{1}{5}(4 + 6, 3 + 2) = (2, 1) \in \mathbb{Z}^2$。所以$5$乘$x$的点是固定的，且它们在模$\mathbb{Z}^2$意义下互不相同。
:::

具有$k \neq 0$的四个点不被$f_A$固定。由$A x = \frac{1}{5}(4, 3) \equiv 4 x$可知，映射$f_A$在模$5$意义下把$k$乘以$4 \equiv -1$。所以它把$k = 1$与$k = 4$对换，把$k = 2$与$k = 3$对换：两个周期为$2$的轨道（@fig:lef-periodic）。函数`TorusFixed`（来自`examples/G5/lefschetz/lefschetz.go`）列出$f_A$在任意$A$处的不动点，而`TorusCount`返回$|\det(I - A)|$。

::: figure fig:lef-periodic {fig=g5-lef-periodic width=0.5}
$f_{A^2}$在单位正方形上（模$\mathbb{Z}^2$的点$\frac{k}{5}(1, 2)$，各以$k$标记）的$5$个不动点。点$0$被$f_A$固定，箭头表示两个周期为$2$的轨道$\{ \frac{1}{5}(1, 2), \frac{1}{5}(4, 3) \}$和$\{ \frac{1}{5}(2, 4), \frac{1}{5}(3, 1) \}$。
:::

::: algorithm alg:lef-torus (线性映射在环面上的不动点)
1. 输入：一个$n \times n$整数矩阵$A$，满足$D = \det(I - A) \neq 0$
2. 返回@thm:lef-torus的计数$|D|$
3. 列出这些点时注意：$D (A - I)^{-1}$由伴随矩阵公式可知是整数矩阵，所以每个固定点$x$都满足$|D| x \in \mathbb{Z}^n$
4. 对于$n = 2$：对每个$i \in \{ 0, \ldots, |D| - 1 \}$，在$j$中求解模$|D|$的两个同余方程$(A - I) (i, j) \equiv 0$，并列出点$\frac{1}{|D|}(i, j)$
:::

第4步对每个$i$求解模$|D|$的同余方程$b j \equiv c$，其中$b$是$A - I$的右上角元素。它至多有$\gcd(b, D)$个解。因此这一步大约需要$|D| \gcd(b, D)$步：当$b$与$D$互素时为$|D|$步，当$|D|$整除$b$时最多为$|D|^2$步。对于猫映射的映射$f_{A^n}$，当$n = 1, \ldots, 5$时的计数$|\det(I - A^n)|$依次为$1$、$5$、$16$、$45$、$121$，Go 测试会将这些计数与列表比对。

## 尼尔森数

定理只在$L(f) \neq 0$成立时给出下界，且下界只是$1$。尼尔森定义了一个更精确的数$N(f)$，即$f$的**尼尔森数**。他把$f$的不动点分成若干类：若两点间有一条路径，在端点固定时同伦于它在$f$下的像，则这两点属于同一类。每一类都有一个指标，$N(f)$统计指标非零的类的个数。尼尔森数是同伦不变量，所以每个同伦于$f$的映射至少有一个$N(f)$个不动点。对于环面上满足$\det(I - A) \neq 0$的线性映射，每个固定点自成一类，且$N(f_A) = |\det(I - A)|$。所以没有映射同伦于$f_A$却少于$f_A$个不动点。这些事实这里不证明。

::: check chk:lef-tori
1. 计算$A = -I$的$L(f_A)$，空间为$T^2$，并列出其不动点。
2. 证明 $f_A$ 对于 $A = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ 有 $L(f_A) = 0$，并求其不动点。
3. 验证公式$\det(I - A) = 1 - \operatorname{tr} A + \det A$对$2 \times 2$矩阵成立，并用它计算$A^2$的@eq:lef-cat-matrix。
:::
