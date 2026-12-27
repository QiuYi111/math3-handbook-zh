---
title: Rauch 定理
---

海森矩阵比较定理是关于一个流形和一个常数的陈述。Rauch 定理比较两个流形。我们用$K(\sigma)$表示平面$\sigma$的曲率，并用波浪号标记第二个流形。

## Jacobi 场的比较

::: theorem thm:rtop-rauch (拉乌奇)
设$M$和$\tilde{M}$是维数分别为$n, \tilde{n} \ge 2$的黎曼流形，维数可以不同。设$\gamma \colon [0, b) \to M$和$\tilde\gamma \colon [0, b) \to \tilde{M}$是单位速度测地线，满足
$$ K(\sigma) \le K(\tilde\sigma) \qquad \text{for all planes } \sigma \ni \gamma'(t) , \ \tilde\sigma \ni \tilde\gamma'(t) \text{ and all } t . $$ {#eq:rtop-order}
假设$\tilde\gamma$在$\tilde\gamma(0)$上没有共轭点，对于$0 < t < b$。设$J \ne 0$和$\tilde{J}$分别为沿$\gamma$和$\tilde\gamma$的正常雅可比场，满足$J(0) = 0$、$\tilde{J}(0) = 0$和$|J'(0)| = |\tilde{J}'(0)|$。则在$(0, b)$上
$$ |J| \ge |\tilde{J}| > 0 , \qquad \frac{|J|}{|\tilde{J}|} \text{ is increasing} . $$ {#eq:rtop-rauch}
特别地，当$0 < t < b$时，$\gamma$在$\gamma(0)$处没有共轭点。
:::

这就是**Rauch 比较定理**：在曲率较小的流形中，测地线散开得更快。满足$J(0) = 0$的雅可比场的切向部分在任何流形中都是$t \langle J'(0), \gamma' \rangle \gamma'$（@eq:jac-tangential）。所以如果$\langle J'(0), \gamma' \rangle$对两者相同，第一个不等式对非法向的场也成立。

::: proof
*思路：在两个流形之间放入沿$\gamma$的最大曲率，并使用@thm:rtop-hessian证明的两部分。*

不妨设$|J'(0)| = 1$。包含$\gamma'(t)$的平面，通过沿$\gamma$的平行移动，对应于单位向量$e \perp \gamma'(0)$。所以这些平面的最大曲率$\kappa(t)$是一个不依赖于$t$的紧集上的连续函数的最大值，且$\kappa$连续。由@eq:rtop-order得，对所有$\tilde\sigma \ni \tilde\gamma'(t)$有$\kappa(t) \le K(\tilde\sigma)$。如同@eq:rtop-length中那样
$$ |J|'' + \kappa |J| \ge 0 \qquad \text{where } J \ne 0 . $$
设$0 < t_0 < b$，并设$E$是沿$\tilde\gamma$的平行场，满足$E(t_0) = \tilde{J}(t_0) / |\tilde{J}(t_0)|$。由于$\tilde\gamma$没有共轭点，$\tilde{U}$在$(0, b)$上有定义。设$u = \langle \tilde{U} E, E \rangle$。由@eq:rtop-riccati得$u' + u^2 \le -\kappa$。所以$f = t \exp \int_0^t (u - \frac1s) \, ds$为正，且满足$f'' + \kappa f \le 0$和$f'(0) = 1$。由@lem:rtop-sturm，对两个函数$K$和$\kappa$取$\kappa$，得$|J| \ge f > 0$在$(0, b)$上成立。在$t_0$处
$$ \frac{|\tilde{J}|'}{|\tilde{J}|} = \langle \tilde{U} E, E \rangle = \frac{f'}{f} \le \frac{|J|'}{|J|} . $$
这对每个$t_0$成立。所以$\log \frac{|J|}{|\tilde{J}|}$的导数非负。由于当$t \to 0$时$\frac{|J|}{|\tilde{J}|} \to 1$，结论成立。
:::

::: corollary cor:rtop-conjugate-distance (第一个共轭点)
设$n \ge 2$，并设$\gamma \colon [0, T] \to M$是一条单位速度测地线。

1. 若$K \le b$，其中$b > 0$，则对$0 < t < \frac{\pi}{\sqrt{b}}$，$\gamma(0)$沿$\gamma$没有共轭点。
2. 若$K \ge a > 0$且$T \ge \frac{\pi}{\sqrt{a}}$，则对$0 < t \le \frac{\pi}{\sqrt{a}}$存在一个共轭点。
:::

::: proof
1. 将$\gamma$与曲率为$b$的球面上的测地线比较。在球面上，$|\tilde{J}| = \mathrm{sn}_b > 0$在$(0, D_b)$上成立。

2. 假设$0 < t < D_a$没有共轭点。将曲率为$a$的球面的测地线作为第一个流形来比较，与$\gamma$对比。沿$\gamma$的正常雅可比场$\tilde{J}$满足$|\tilde{J}'(0)| = 1$，在$(0, D_a)$上满足$|\tilde{J}| \le \mathrm{sn}_a$。因此$\tilde{J}(D_a) = 0$。
:::

在维数$1$中没有法向场，也没有共轭点，所以第2部分需要$n \ge 2$。

## 曲线的长度

满足$J(0) = 0$的雅可比场是$\exp_p$的导数（@prop:jac-dexp）。所以 Rauch 定理比较两个流形的指数映射（@fig:rtop-rauch）。

::: corollary cor:rtop-ball (与球面上的模型比较)
设$M$完备且连通，$n \ge 2$，$K \le k$，$0 < \rho \le \min(\operatorname{inj}(p), D_k)$。设$M_k^n$是曲率为$k$的模型空间，$o \in M_k^n$，$I \colon T_pM \to T_oM_k^n$是线性等距同构。则$\Phi = \exp_o \circ I \circ \exp_p^{-1}$是从$B_\rho(p)$到$B_\rho(o)$的微分同胚，并且
$$ |d\Phi(X)| \le |X| \qquad \text{for all } X . $$ {#eq:rtop-short}
如果铰链在$p$处，两边为$a, b < \rho$，角度为$\alpha$，末端距离为$d$且具有$a + b + d < 2\rho$，则$d \ge \operatorname{side}_k(a, b, \alpha)$。
:::

::: proof
设$x = \exp_p v \ne p$和$X \in T_xM$。由高斯引理，两个指数映射都保持向量的径向分量，以及它与其余部分的正交性。所以不妨设$X$与$\gamma'$正交，其中$\gamma$是从$p$到$x$的单位速度测地线。则对满足$J(0) = 0$的法雅可比场$J$，有$X = J(|v|)$；而$d\Phi(X) = \tilde{J}(|v|)$满足$\tilde{J}(0) = 0$和$\tilde{J}'(0) = I J'(0)$。现在使用@thm:rtop-rauch。

铰链两端之间最短曲线上的点$x$满足$d(p, x) \le \frac12 (a + b + d) < \rho$，这是由曲线两部分的三角不等式得到的。所以$\Phi$把这条曲线映成一条不长于$d$的曲线。它连接$M_k^n$中一个铰链的两端，这个铰链有相同的边和相同的角。该铰链位于$M_k^2$的一个全测地副本中，所以两端之间的距离是$\operatorname{side}_k(a, b, \alpha)$。
:::

::: figure fig:rtop-rauch {fig=g8-rtop-rauch width=1.0}
弧$|v| = 1.2$在角度为$1.2$时，经两个曲面的指数映射作用后在切平面中的像。（a）抛物面$z = \frac12 (x^2 + y^2)$在其最低点处，其中$0 < K \le 1$。该弧的长度为$1.2439$。（b）单位球面。该弧的长度为$1.1184$，在切平面中表现为$1.44$。
:::

对$K \ge k$，同样的论证给出$|d\Phi(X)| \ge |X|$。但只有当模型中的最短曲线来自球内的曲线时，才能得到$d$的上界。托普诺戈夫定理没有这个限制。

## 贝格尔版本

Rauch定理处理从一点出发的测地线。对于初始方向相互平行的测地线，还需知道@lem:rtop-sturm中的其他初始数据。

::: proposition prop:rtop-berger (贝格尔)
设$\gamma$和$\tilde\gamma$满足@eq:rtop-order。设$J \ne 0$和$\tilde{J}$是分别沿它们的法雅可比场，且满足$J'(0) = 0$、$\tilde{J}'(0) = 0$和$|J(0)| = |\tilde{J}(0)|$。假设沿$\tilde\gamma$的法雅可比场$\tilde{V} \ne 0$若有$\tilde{V}'(0) = 0$，则在$(0, b)$内没有零点。则$|J| \ge |\tilde{J}| > 0$在$(0, b)$上成立，且$\frac{|J|}{|\tilde{J}|}$单调不减。
:::

最后一个假设是说：由所有满足$v \perp \tilde\gamma'(0)$较小的$\exp(v)$构成的超曲面，在$b$（@def:jac-focal）之前沿$\tilde\gamma$没有焦点。它在$\tilde\gamma(0)$处的第二基本形式为$0$。

::: proof
在平行正交标架中，设$B$为沿$\tilde\gamma$、满足$B(0) = 1$和$B'(0) = 0$的法雅可比场的矩阵。它在$[0, b)$上可逆。由@lem:jac-wronskian得常数$B'^{\mathsf{T}} B - B^{\mathsf{T}} B'$为$0$。于是$\tilde{U} = B' B^{-1}$对称且等于$\tilde{U}(0) = 0$，并且由同样的计算，它满足@eq:jac-radial，其中曲率沿$\tilde\gamma$取值。现在用这个$\tilde{U}$和$f = \exp \int_0^t u \, ds$重复@thm:rtop-rauch的证明，此时$f(0) = 1$和$f'(0) = 0$成立。
:::

::: example ex:rtop-parallel (距离恒定的曲线)
设$c \colon [0, L] \to M$是一条单位速度测地线，$E \perp c'$是沿它的平行单位场。考虑曲线$c_t(s) = \exp(tE(s))$。对固定的$s$，沿$t \mapsto c_t(s)$的场$J = \partial_s c_t(s)$满足$J(0) = c'(s)$和$J'(0) = \nabla_{c'} E = 0$，且是法向的。在$M_k^2$中它的长度为$\mathrm{cs}_k(t)$。于是当$K \le k$时，对$t < \frac12 D_k$有$L(c_t) \ge \mathrm{cs}_k(t) L$。当$K \ge k$时得$L(c_t) \le \mathrm{cs}_k(t) L$，但只在第一个焦点之前成立。

在@fig:svar-synge的旋转椭球面上，有$0.36 \le K \le \frac{1}{0.36}$。其赤道长度为$2\pi$，距离$0.4$处的曲线长度为$5.153$。该长度介于$2\pi \cos\frac{0.4}{0.6} = 4.938$和$2\pi \cos(0.6 \cdot 0.4) = 6.103$之间。
:::

::: check chk:rtop-rauch
1. 设 $K \le 0$。@thm:rtop-rauch如何说明 $|J|$与 $\mathbb{R}^n$的关系？
2. 定理中哪一个流形不能有共轭点？比较$S^2$与$\mathbb{R}^2$可知，另一种选择是不够的。
3. 在@cor:rtop-conjugate-distance中，求出$\mathbb{C}P^n$、$n \ge 2$的上下界。哪些距离会出现？
:::
