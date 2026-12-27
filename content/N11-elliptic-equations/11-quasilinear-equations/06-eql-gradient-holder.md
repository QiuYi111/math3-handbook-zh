---
title: 梯度是赫尔德连续的
---

## 解的导数

我们有$|\nabla u|$的界，还需要$[\nabla u]_\gamma$的界。从这里起，方程取散度形式
$$ \operatorname{div} \nabla G(\nabla u) = 0 , \qquad G \in C^\infty(\mathbb{R}^n) , \quad D^2 G(p) \ \text{positive definite for each } p . $$ {#eq:eql-divergence}
设$u$是满足$|\nabla u| \le K$的解。则$v = \partial_k u$满足
$$ \operatorname{div} \big( A(x) \nabla v \big) = 0 , \qquad A(x) = D^2 G(\nabla u(x)) . $$ {#eq:eql-derivative}
我们对$A$的连续性一无所知，因为这需要$\nabla u$连续且有界，而这是我们想要证明的。但我们知道椭圆性。$D^2 G(p)$在$|p| \le K$处的特征值介于两个正数$a_0$和$a_1$之间。这正是第 9 章的情形，也是 De Giorgi 和 Nash 寻找他们定理的原因。

::: theorem thm:eql-gradient-holder (梯度的赫尔德界)
设$U$有界且光滑，设$G$如@eq:eql-divergence所述，且设$K, L \ge 0$。存在$\gamma \in (0, 1)$和$C$，它们只依赖于$U$、$G$、$K$和$L$，具有如下性质：设$g \in C^\infty(\bar U)$且$\lVert g \rVert_{C^2(\bar U)} \le L$，设$u \in C^2(\bar U)$满足
$$ \operatorname{div} \nabla G(\nabla u) = 0 \ \text{ in } U , \qquad u = g \ \text{ on } \partial U , \qquad |\nabla u| \le K . $$
则$\lVert u \rVert_{C^{1,\gamma}(\bar U)} \le C$。
:::

在$U$内部，这是 De Giorgi、Nash 和 Moser 关于@eq:eql-derivative的定理。在边界上，我们把$\partial U$展平。这样沿边界的导数就有已知的边界值，奇反射把我们带回内部。跨边界的导数没有已知边界值。对它我们用方程，并且比较能量而不是值。

::: proof
对于$n = 1$，解在每个区间上是仿射的，所以设$n \ge 2$。在证明中，$C$是只依赖于$U$、$G$、$K$和$L$的数，可以逐行变化。数$\gamma$也会变化，但只变化有限次。

*内部。* 设$B_R(x_0) \subset U$和$v = \partial_k u \in C^1(U)$。对$\varphi \in C_c^\infty(U)$，我们用$\partial_k \varphi$检验方程并分部积分：
$$ 0 = \int_U \nabla G(\nabla u) \cdot \nabla \partial_k \varphi \, dx = - \int_U D^2 G(\nabla u) \, \nabla v \cdot \nabla \varphi \, dx . $$
所以$v$是@eq:eql-derivative的弱解，满足$|v| \le K$。由@thm:edg-holder可知$|v(x) - v(y)| \le C R^{-\gamma} |x - y|^\gamma$对$x, y \in B_{R/2}(x_0)$成立。

*展平。* 设$x_0 \in \partial U$。经过刚体运动与尺度变换后，@eq:edq-flatten的映射$\Phi$定义在$\bar B_1$上，满足$\Phi(0) = x_0$。它把$B_1^+$映入$U$，把平坦部分$\{ y \in B_1 : y_n = 0 \}$映到$\partial U$，且$\det D\Phi$为常数。令
$$ \hat g = g \circ \Phi , \qquad w = (u - g) \circ \Phi , \qquad E(y) = (D\Phi(y))^{-1} . $$
则$w \in C^2(\bar B_1^+)$，在平坦部分$w = 0$，以及$(\nabla u) \circ \Phi = E^{\mathsf T} (\nabla w + \nabla \hat g)$。在积分$\int \nabla G(\nabla u) \cdot \nabla \varphi \, dx$中我们作变量替换，令$\psi = \varphi \circ \Phi$。这给出
$$ \int_{B_1^+} P(y, \nabla w) \cdot \nabla \psi \, dy = 0 , \qquad P(y, q) = E \, \nabla G \big( E^{\mathsf T} (q + \nabla \hat g(y)) \big) , $$ {#eq:eql-flat}
对于$\psi \in C_c^\infty(B_1^+)$。函数$P$是光滑的。定义
$$ A(y) = D_q P(y, \nabla w(y)) = E \, D^2 G \big( (\nabla u) \circ \Phi \big) \, E^{\mathsf T} , \qquad F_k(y) = (\partial_{y_k} P)(y, \nabla w(y)) . $$
由于$|\nabla u| \le K$，矩阵$A$是对称的，其特征值介于两个正数之间，形如$C$。另外，$|F_k| \le C$成立，因为$F_k$只包含$\nabla u$，以及$E$和$\hat g$的阶数不超过$2$的导数。

边界上的导数。设$k < n$和$v = \partial_k w \in C^1(\bar B_1^+)$。则$v = 0$在平直部分成立。我们用@eq:eql-flat与$\partial_k \psi$相乘并得到
$$ \int_{B_1^+} (A \nabla v + F_k) \cdot \nabla \psi \, dy = 0 . $$ {#eq:eql-tangential}
这对$\psi \in C_c^\infty(B_1^+)$成立，因此也对$\psi \in H_0^1(B_1^+)$成立。设$S(y', y_n) = (y', -y_n)$。当$y_n < 0$时，我们令
$$ v^*(y) = -v(Sy) , \qquad A^*(y) = S A(Sy) S , \qquad F^*(y) = - S F_k(Sy) , $$
对于$y_n \ge 0$我们保留$v$、$A$和$F_k$。函数$v^*$是利普希茨连续的，因为在平坦部分满足$v = 0$。对于$y_n < 0$我们有$\nabla v^*(y) = -S (\nabla v)(Sy)$，所以$A^* \nabla v^* + F^* = -S (A \nabla v + F_k)(Sy)$。对于$\varphi \in C_c^\infty(B_1)$，在下半部分进行变量代换$y \to Sy$得到
$$ \int_{B_1} (A^* \nabla v^* + F^*) \cdot \nabla \varphi \, dy = \int_{B_1^+} (A \nabla v + F_k) \cdot \nabla (\varphi - \varphi \circ S) \, dy = 0 . $$
这里$\varphi - \varphi \circ S$在平坦部分和球面附近取值为$0$。由@prop:esb-zero-boundary可知它属于$H_0^1(B_1^+)$，因此可应用@eq:eql-tangential。于是$v^*$是$-\operatorname{div}(A^* \nabla v^*) = \operatorname{div} F^*$在$B_1$中的弱解。函数$v^*$和$F^*$都以$C$为界。我们取$q = 2n$，使用@thm:edg-holder，得到在$B_{1/2}$中成立$|v^*(x) - v^*(y)| \le C |x - y|^\gamma$。

*能量的增长。* 设$y_0 \in B_{1/4}^+$和$0 < r \le \frac18$。我们在$B_{2r}(y_0) \subset B_{1/2}$中对$v^* - v^*(y_0)$及其相反数应用@lem:edg-caccioppoli，取水平$0$，其中在$B_r(y_0)$上取$\eta = 1$，在$|\nabla \eta| \le \frac Cr$上取这一水平。在$B_{2r}(y_0)$上有$|v^* - v^*(y_0)| \le C r^\gamma$。右端第一项至多为$C r^{-2} \, r^{n + 2\gamma}$。第二项中$\delta = \frac12$，且$N_{2r} \le C r^{1/2} \, r^{n/q}$，所以这一项至多为$C r^{2n/q} \, r^{n - 2n/q} = C r^n$。合起来，
$$ \int_{B_r(y_0) \cap B_1^+} |\nabla \partial_k w|^2 \, dy \le C r^{n - 2 + 2\gamma} \qquad \text{for } k < n . $$ {#eq:eql-energy-growth}

*穿过边界的导数。* 设$z = \partial_n w$。方程$\sum_i \partial_i \big( P_i(y, \nabla w) \big) = 0$在$B_1^+$的每一点成立。它表示$\sum_{i,j} A_{ij} \, \partial_{ij} w + \sum_i (\partial_{y_i} P_i)(y, \nabla w) = 0$。数$A_{nn}$至少是$A$的最小特征值，所以可以解出$\partial_{nn} w$：
$$ |\partial_{nn} w| \le C \Big( 1 + \sum_{k < n} |\nabla \partial_k w| \Big) . $$
因此$w$的每个二阶导数都满足估计@eq:eql-energy-growth，且$\int_{B_r(y_0) \cap B_1^+} |\nabla z|^2 \le C r^{n - 2 + 2\gamma}$。令$z^*(y) = z(Sy)$定义于$y_n < 0$，令$z^* = z$定义于$y_n \ge 0$。这个函数是利普希茨连续的。当$y_0 \in B_{1/4}^+$时，反射把$B_r(y_0)$的下半部分映到上半部分。所以$z^*$在$B_r(y_0)$中的能量至多是$z$在上半部分能量的两倍。由@cor:esm-sobolev-poincare中的庞加莱不等式得
$$ J(z^*, B_r(y_0)) \le C r^2 \int_{B_r(y_0)} |\nabla z^*|^2 \, dy \le C r^{n + 2\gamma} \qquad \text{for } y_0 \in B_{1/4}^+ , \ r \le \tfrac18 . $$
现在，把@thm:esc-campanato用于开集$B_{1/2}$、$V = B_{1/4}^+$和$R_0 = \frac18$，可得到：对满足$|x - y| \le \frac1{16}$的$x, y \in B_{1/4}^+$，有$|z(x) - z(y)| \le C |x - y|^\gamma$成立。对于更大的距离，可由$|z| \le C$推出。

*结论。* 所以$\nabla w$都在$B_{1/4}^+$中霍尔德连续，且界的形式为$C$。$\nabla u = \big( E^{\mathsf T} (\nabla w + \nabla \hat g) \big) \circ \Phi^{-1}$在$\Phi(B_{1/4}^+)$中也是如此。有限多个集合$\Phi(B_{1/4})$覆盖$\partial U$。对某个$d > 0$，它们还覆盖所有到$\partial U$的距离不超过$3d$的点。我们把$d$取得更小，使得每个这样的点$x$都有某个集合包含$\bar U \cap B_d(x)$。令$x, y \in U$。若$|x - y| \ge d$，则$|\nabla u(x) - \nabla u(y)| \le 2K d^{-\gamma} |x - y|^\gamma$。若$|x - y| < d$，且$x$到$\partial U$的距离小于$3d$，就用其中一个集合中的估计。否则$B_{2d}(x) \subset U$，就用内部的估计。对$\gamma$，取有限多个指数中的最小值。最后由@cor:eql-unique得$|u| \le \max |g|$。
:::

函数$g$通过两个导数的界进入，而当$0 \le t \le 1$时，对$tg$的这些界并不更大。所以一个$\gamma$和一个$C$可同时用于@eq:eql-gradient-bound中的所有问题。

::: example ex:eql-film-constants (常数对薄膜的作用)
对于极小曲面方程和$|\nabla u| \le K$，这两个值是$a_0 = (1 + K^2)^{-3/2}$和$a_1 = 1$（@ex:edg-area）。当$K = 2$时，比值$\frac{a_1}{a_0}$为$11.2$；当$K = 10$时，它为$1015$。定理中的指数$\gamma$随着比值增大而趋于$0$。这没有坏处。任何$\gamma > 0$都能启动 Schauder 理论，最终$u$在边界附近光滑。
:::

::: pitfall
人们很自然地想在弯曲边界上取导数$\partial_k u$。但$\partial_k u$没有已知的边界值，即使$g = 0$时也没有：此时$\nabla u$是法向量的倍数，但倍数未知。展平之后，*沿着*边界的导数为$0$。代价是出现场$F_k$，而第 9 章允许这一点。
:::

::: check chk:eql-gradient-holder
1. 为什么不能对@eq:eql-derivative使用第 6 章的 Schauder 估计？
2. 证明中使用了$|\nabla u| \le K$的地方在哪里？
3. 为什么对$\partial_n w$做奇反射不行？
4. 设$u$在$\mathbb{R}^n$中解@eq:eql-divergence，且$|\nabla u| \le K$。证明$u$是仿射的。
:::
