---
title: 线性映射
---

一个线性映射$x \mapsto Ax$在$\mathbb{R}^n$上具有固定的点，且其轨道$A^k x$可以被计算。本节根据特征值的模对线性映射分类，正如N4按实部对线性流分类一样。一个流$e^{tA}$的轨道增长或衰减如同$e^{t \operatorname{Re} \lambda}$；而一个映射的轨道增长或衰减如同$|\lambda|^k$，因此单位圆取代了虚轴的地位。

## 收缩、扩张与双曲

::: definition def:hgr-hyperbolic-linear (双曲线性映射)
设$A$是可逆实$n \times n$矩阵。若$A$的每个特征值的模都小于$1$，则线性映射$x \mapsto Ax$是*收缩的*；若每个特征值的模都大于$1$，则它是*扩张的*。若$A$没有模为$1$的特征值，则它是**双曲线性映射**。
:::

特征值是复数特征值，因此平面绕角度$\theta$旋转，其特征值为$e^{\pm i\theta}$，不是双曲的，尽管它没有实特征值。收缩或扩张映射是双曲的。

设$A$是双曲的。**稳定子空间**$E^s$是$A$的模小于$1$的特征值的广义特征空间（@def:jor-generalized-eigenspace）之和。**不稳定子空间**$E^u$是模大于$1$的特征值的广义特征空间之和。对于一对复特征值，我们像N4中那样取广义特征向量的实部和虚部，因此这两个子空间都是实子空间。

::: proposition prop:hgr-splitting (分裂)
设$A$为双曲的。则$\mathbb{R}^n = E^s \oplus E^u$，且两个子空间都在$A$作用下不变，并且

1. $A^k x \to 0$，当$k \to \infty$，当且仅当$x \in E^s$；
2. $A^{-k} x \to 0$，当$k \to \infty$，当且仅当$x \in E^u$；
3. 若$x \notin E^s \cup E^u$，则当$k \to \infty$和当$k \to -\infty$时，都有$|A^k x| \to \infty$。
:::

::: proof
和与不变性来自@thm:jor-decomposition，因为每个特征值都属于这两组之一。在$E^s$上，$A$的限制$A_s$的谱半径为$\rho_s < 1$。由格尔福特公式（@thm:man-gelfand）可知，$\lVert A_s^k \rVert^{1/k} \to \rho_s$，因此对某个$c < 1$及所有足够大的$k$，有$\lVert A_s^k \rVert \le c^k$，且对$x \in E^s$有$A^k x \to 0$。同样地，$A^{-1}$在$E^u$上的谱半径小于$1$，且对$x \in E^u$有$A^{-k} x \to 0$。记$x = x_s + x_u$。若$x_u \ne 0$，则对足够大的$k$和某个$c < 1$，有$x_u = A^{-k}(A^k x_u)$，其中$|A^{-k}(A^k x_u)| \le c^k |A^k x_u|$，所以$|A^k x_u| \to \infty$，而$A^k x_s \to 0$。因此$A^k x \to 0$仅当$x_u = 0$，这证明了第1条；第2条是关于$A^{-1}$的叙述。若$x$既不在两个子空间中，则$x_s$和$x_u$均非零，该论证给出第3条。
:::

## 一个修正的范数

欧几里得范数可能掩盖一个压缩作用。具有行向量$(0.5, 1)$和$(0, 0.5)$的矩阵是压缩的，但它将$(0, 1)$映射到$(1, 0.5)$，后者更长。其幂次仅在几步之后才使每个向量变小。另一种范数能让这种压缩作用在第一步就显现出来。

::: theorem thm:hgr-adapted-norm (适配范数)
设$A$为双曲的，设$\rho_s < 1$为$A$在$E^s$上的谱半径，设$\rho_u < 1$为$A^{-1}$在$E^u$上的谱半径。对每一个满足$\max(\rho_s, \rho_u) < \lambda < 1$的$\lambda$，存在$E^s$和$E^u$上的范数，使得
$$ \lVert A x \rVert \le \lambda \lVert x \rVert \ (x \in E^s), \qquad \lVert A^{-1} x \rVert \le \lambda \lVert x \rVert \ (x \in E^u) . $$ {#eq:hgr-adapted}
令$\lVert x \rVert = \max(\lVert x_s \rVert, \lVert x_u \rVert)$，其中$x = x_s + x_u$。这是$\mathbb{R}^n$上的一个范数。
:::

::: proof
选取$E^s$的一组基，把$A_s$看成实$k \times k$矩阵。对@lem:man-norm-near-rho取$\varepsilon = \lambda - \rho_s$，可得$\mathbb{C}^k$上的一个范数，其算子范数给出$\lVert A_s \rVert \le \lambda$。把它限制到$\mathbb{R}^k$上，仍是范数，对实$x$也有$\lVert A_s x \rVert \le \lambda \lVert x \rVert$。在$E^u$上对$A^{-1}$作同样的论证，得到第二个不等式。直和的两个部分上各有一个范数，取这两者范数的最大值，仍是范数。
:::

具有 @eq:hgr-adapted 的范数是 $A$ 的一种*适配范数*。在此范数下，投影 $x \mapsto x_s$ 和 $x \mapsto x_u$ 的范数至多为 $1$。$\mathbb{R}^n$ 上的所有范数等价，因此关于收敛性或有界性的陈述与范数无关，而关于一步操作的陈述则依赖于范数。@fig:hgr-adapted-norm 展示了矩阵具有若尔当块时两种范数的单位球。N4 为 @lem:lzn-adapted 中的流构建了适配内积；此处范数已足够，且两部分的最大值比内积更容易处理。

::: figure fig:hgr-adapted-norm {fig=n10-hgr-adapted-norm panels=2 width=1.0}
行分别为$(0.5, 1)$和$(0, 0.5)$的收缩矩阵。(a) 欧几里得单位圆盘及其像，像是一个伸出圆盘外的椭圆。(b) 范数$\max(|x|/4, |y|)$的单位球，即矩形$|x| \le 4$，$|y| \le 1$，以及它的像，是一个位于缩小$\lambda = 0.75$倍后的矩形（虚线）内的平行四边形。
:::

## 平面线性映射

在平面上，特征值决定了图形的形状。设$A$具有实特征值$\lambda_1$和$\lambda_2$，对应的特征向量为$v_1$和$v_2$。在坐标$x = a v_1 + b v_2$下，该变换表示为$(a, b) \mapsto (\lambda_1 a, \lambda_2 b)$。其轨道位于这些曲线之上。
$$ |b| = C \, |a|^{\gamma}, \qquad \gamma = \frac{\log |\lambda_2|}{\log |\lambda_1|} , $$ {#eq:hgr-invariant-curves}
因为$|\lambda_2 b| = |\lambda_1|^{\gamma} |b|$。若两个模都小于$1$，原点是*汇点*，曲线是经过原点的抛物线。若两个都大于$1$，原点是*源点*；若一个小于$1$、另一个大于1，原点是*鞍点*，此时$\gamma < 0$，曲线是双曲线。负特征值还会带来反射：轨道每一步从轴的一侧跳到另一侧，其点交替落在曲线的两支上。一对复特征值$r e^{\pm i\theta}$在适当坐标下给出旋转$\theta$角并乘以缩放因子$r$，轨道位于螺线上。@fig:hgr-linear-types展示了六种情形。

::: figure fig:hgr-linear-types {fig=n10-hgr-linear-types panels=6 width=1.0}
六个平面线性映射的轨道，每个点处有指向其像的箭头，虚线是@eq:hgr-invariant-curves的曲线（(f)中为螺线）。(a) 汇点，$\operatorname{diag}(0.8, 0.5)$。(b) 源点，$\operatorname{diag}(1.25, 2)$。(c) 鞍点，$\operatorname{diag}(0.6, 1.5)$，轨道位于双曲线上。(d) 带反射的汇点，$\operatorname{diag}(-0.8, 0.5)$，轨道来回跳跃。(e) 带反射的鞍点，$\operatorname{diag}(0.6, -1.5)$。(f) 螺线汇点，即旋转$\pi/6$角后再乘以$0.9$。
:::

映射的图形是一组点，而不是曲线，@eq:hgr-invariant-curves中的曲线只用于引导视线。当$A = e^{B}$是某个线性流的时间1映射时，该映射的轨道是方程$x' = Bx$的解在整数时刻所经过的点的集合。具有负特征值的映射一般不是这样的时间1映射，因为$e^{B}$没有奇数重数的负实特征值。这是@sec:orb-systems中论证的线性形式。

::: check chk:hgr-linear-maps
1. 在$\operatorname{diag}(2, 1)$、$\operatorname{diag}(3, \frac13)$和行分别为$(1, 1)$与$(1, 0)$的矩阵中，哪些是双曲的？对双曲的那些，求出$E^s$和$E^u$。
2. 对于$A = \operatorname{diag}(\frac12, 4)$，求@eq:hgr-invariant-curves中的指数$\gamma$以及经过$(1, 1)$的曲线。
3. 为什么映射$(x, y) \mapsto (y, -x/4)$是一个吸引点？描述它的轨道。
:::
