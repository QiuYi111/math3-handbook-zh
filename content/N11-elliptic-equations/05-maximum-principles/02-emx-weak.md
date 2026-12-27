---
title: 弱最大值原理
---

## 非发散型形式

对于定义在$U$上的函数$a_{ij} = a_{ji}$、$b_i$、$c$，算子
$$ Lu = -\sum_{i,j=1}^n a_{ij} \, \partial_{ij} u + b \cdot \nabla u + c u $$ {#eq:emx-operator}
是**非散度形式**。它作用于$C^2$类的函数。我们记作$A = (a_{ij})$，并始终假设$L$是一致椭圆的，即在每个点$x \in U$处@eq:ewk-elliptic成立。系数不必连续。若$A$属于$C^1$类，散度形式的算子也具有形式@eq:emx-operator，其中矩阵为$\frac12 (A + A^T)$，漂移项为$b_j - \sum_i \partial_i a_{ij}$。

属于$C^2$类的函数$u$如果满足在$U$中$Lu \le f$，就是$Lu = f$的**下解**；如果在$U$中$Lu \ge f$，就是**上解**。对于$L = -\Delta$和$f = 0$，下解就是 N9 中的下调和函数。

::: theorem thm:emx-weak (弱最大值原理)
设$U$有界，设$L$在非发散形式下是均匀椭圆的，且$b$有界，设$u$在$U$上属于类$C^2$且在$\bar U$上连续，且$Lu \le 0$属于$U$。

1. 如果$c = 0$在$U$中，则$\displaystyle \max_{\bar U} u = \max_{\partial U} u$。
2. 如果$c \ge 0$在$U$中，则$\displaystyle \max_{\bar U} u \le \max_{\partial U} u_+$。
:::

::: proof
一个严格不等式。设$c = 0$，且设$w$在$U$上属于类$C^2$，且$Lw < 0$在$U$中。假设$w$在$x_0 \in U$处有局部极大值。则$\nabla w(x_0) = 0$，且矩阵$D^2 w(x_0)$是负半定的。将$A(x_0) = \sum_k \kappa_k \, e_k e_k^T$用正交基$e_k$的特征向量表示，并记特征值为$\kappa_k > 0$。则
$$ \sum_{i,j} a_{ij} \, \partial_{ij} w = \sum_k \kappa_k \, \big( D^2 w \, e_k \cdot e_k \big) \le 0 \qquad \text{at } x_0 , $$ {#eq:emx-trace}
所以$Lw(x_0) \ge 0$，矛盾。因此$w$在$U$内没有局部最大值。

第一部分：令$k > \lVert b \rVert_\infty / a_0$。由于$a_{11} \ge a_0$，
$$ L e^{k x_1} = \big( -a_{11} k^2 + b_1 k \big) e^{k x_1} \le -k \big( a_0 k - \lVert b \rVert_\infty \big) e^{k x_1} < 0 . $$ {#eq:emx-exponential}
对$\varepsilon > 0$设$w = u + \varepsilon e^{k x_1}$。则在$U$中$Lw < 0$。连续函数$w$在紧集$\bar U$上取得最大值，且由第一步可知该最大值位于$\partial U$上。所以$\max_{\bar U} u \le \max_{\partial U} u + \varepsilon \max_{\bar U} e^{k x_1}$。令$\varepsilon \to 0$。

*第二部分。* 若在$U$上$u \le 0$，则无需证明。否则设$V = \{ x \in U : u(x) > 0 \}$是有界开集，设$L_0 = L - c$为去掉最后一项的算子。在$V$中，有$L_0 u = Lu - cu \le 0$。由第一部分，存在一点$x_0 \in \partial V$，使得$u(x_0) = \max_{\bar V} u > 0$。若$x_0$在$U$中，则由连续性$u(x_0) = 0$。所以$x_0 \in \partial U$，且$u(x_0) \le \max_{\partial U} u_+$。
:::

这是弱形式的**椭圆算子最大值原理**。它称为弱形式，是因为它不排除最大值出现在内部。对$Lu \ge 0$，将定理应用于$-u$。则当且仅当$c \ge 0$时$\min_{\bar U} u \ge -\max_{\partial U} u_-$。对$Lu = 0$，两种说法都成立，因此$\max_{\bar U} |u| = \max_{\partial U} |u|$。

::: pitfall pit:emx-negative-maximum (一个负的最大值)
在第二部分中，不能用$\max_{\partial U} u$代替$\max_{\partial U} u_+$。函数$u = -\cosh x$在$(-1, 1)$上满足$-u'' + u = 0$。它的最大值是$-1$，在中间取得，而在两端是$-1.543$。
:::

## 比较

::: corollary cor:emx-comparison (比较与唯一性)
设$U$和$L$如@thm:emx-weak中所述，且$c \ge 0$。设$u$和$v$在$U$上属于$C^2$类，在$\bar U$上连续。若在$U$中$Lu \le Lv$，且在$\partial U$上$u \le v$，则$u \le v$在$U$中。特别地，问题在$U$中$Lu = f$、在$\partial U$上$u = g$，在这一类中至多有一个解。
:::

::: proof
函数$w = u - v$在$U$中满足$Lw \le 0$，在$\partial U$上满足$w_+ = 0$。所以由@thm:emx-weak得$w \le 0$。对于两个解，正反两个方向都用这一结论。
:::

这是**比较原理**。它把每个上解都变成上界。要为$Lu = f$的解找上界，就找一个函数$v$，满足$Lv \ge f$，并且在$\partial U$上足够大。

::: proposition prop:emx-bound (由数据决定的界)
设$U$为位于两个平行平面之间的有界开集，两平面间距为$d$，且$L$如@thm:emx-weak所述，满足$c \ge 0$。设$u$在$U$上属于类$C^2$，并在$\bar U$上连续，且$Lu \le f$在$U$内，其中$f$为有界函数。则
$$ \max_{\bar U} u \le \max_{\partial U} u_+ + C \sup_U f_+ , \qquad C = \frac{e^{kd} - 1}{a_0} , \quad k = 1 + \frac{\lVert b \rVert_\infty}{a_0} . $$ {#eq:emx-bound}
如果 $Lu = f$，那么 $\max_{\bar U} |u| \le \max_{\partial U} |u| + C \sup_U |f|$。
:::

::: proof
坐标的旋转与平移会把$A$变为$Q A Q^T$，把$b$变为$Qb$，其中$Q$是正交矩阵。界$a_0$和$\lVert b \rVert_\infty$保持不变。所以可以假设$U$中$0 < x_1 < d$。设$L_0 = L - c$和
$$ z(x) = \frac{e^{kd} - e^{k x_1}}{a_0} . $$ {#eq:emx-barrier}
则$U$中$0 \le z \le C$，且由@eq:emx-exponential得$L_0 z \ge k ( k - \lVert b \rVert_\infty / a_0 ) \, e^{k x_1} = k e^{k x_1} \ge 1$。

设$v = \max_{\partial U} u_+ + z \sup_U f_+$。由$v \ge 0$和$c \ge 0$得$Lv \ge L_0 v \ge \sup_U f_+ \ge Lu$，且在$\partial U$上$v \ge u$。所以由@cor:emx-comparison得$u \le v$。最后一条结论对$u$和$-u$分别应用上述结果。
:::

常数$C$只依赖于$d$、$a_0$和$\lVert b \rVert_\infty$，不依赖于$c \ge 0$、$a_1$，也不依赖于$U$的形状。缩放到$d = 1$后得到常数$\frac{d^2}{a_0} \big( e^{1 + d \lVert b \rVert_\infty / a_0} - 1 \big)$，其大小$d^2$对薄域是合适的。

::: example ex:emx-ball (单位球的比较函数)
在$U = B_1$中，令$z = \frac{1}{2n} (1 - |x|^2)$。则$-\Delta z = 1$，且在$\partial B_1$上$z = 0$。所以由$-\Delta u = f$与在$\partial B_1$上$u = 0$得$|u| \le z \, \sup |f|$，且当$f = 1$时取等号。这就是@prop:plp-bound。

漂移会改变常数。如果它从中心吹向边界，就会将边界的冷气挡在外面，然后 $u$ 可以像 $\lVert b \rVert_\infty$（@ex:emx-outward）的指数函数一样增长。
:::

::: check chk:emx-weak
1. 兰兰在证明@thm:emx-weak时，为何使用了$U$有界这一条件？
2. 设$Lu = 0$，其中$c \ge 0$且$-3 \le u \le 2$在$\partial U$上。问在$U$中有哪些估计成立？若$c = 0$，哪些估计更好？
3. 在$(-1, 1)$上，令$u = 1 - x^4$，并令$b(x) = x / |x|$，而$a(x) = \frac13 |x|$对$x \ne 0$成立，其中$b(0) = 0$且$a(0) = 1$。证明$-a u'' + b u' = 0$。$u$的最大值在内部取得。哪一条假设不成立？
4. 在$U$中，$-\Delta u + u^3 = 0$。问$u$满足哪个带有$c \ge 0$的线性方程？由此关于$\max |u|$能得出什么结论？
:::
