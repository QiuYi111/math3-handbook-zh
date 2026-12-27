---
title: 锥规划
---

线性规划要求$x \ge 0$，即$x \in \mathbb{R}^n_+$。把非负象限换成闭凸锥$K$。问题“最小化$\langle c, x \rangle$，满足$Ax = b$和$x \in K$”的对偶是“最大化$\langle b, y \rangle$，满足$c - A^{\mathsf T} y \in K^*$”，其中@def:cvxs-dual-cone是对偶锥。弱对偶性和线性规划一样成立：$\langle c, x \rangle - \langle b, y \rangle = \langle x, c - A^{\mathsf T} y \rangle \ge 0$。由@eq:cvxs-soc给出的二阶锥$\mathcal{Q}_n$和锥$\mathbb{S}^n_+$都是自对偶的（@prop:cvxs-self-dual），@fig:ipm-cones同时展示了这两种锥。

::: figure fig:ipm-cones {fig=c4-ipm-cones width=1}
(a) 二阶锥$\mathcal{Q}_2$，在$t = 1$处截断。(b) 半正定矩阵锥$\left[\begin{smallmatrix} x & y \\ y & z \end{smallmatrix}\right]$，用坐标$(x, y, z)$画出，在$x + z = 2$处截断。取$u = \frac12 (x + z)$和$v = \frac12 (x - z)$时，条件$x, z \ge 0$和$xz \ge y^2$变为$v^2 + y^2 \le u^2$，其中$u \ge 0$，所以锥 (b) 是锥 (a) 旋转$45$度得到的。
:::

## 半定规划

::: definition def:ipm-sdp (半定规划问题)
设$C, A_1, \dots, A_m \in \mathbb{S}^n$和$b \in \mathbb{R}^m$，其中$\langle X, Y \rangle = \operatorname{tr}(XY)$。**半定规划**是下面这个问题：
$$ \text{minimize } \langle C, X \rangle \quad \text{subject to} \quad \langle A_i, X \rangle = b_i \ (i = 1, \dots, m) , \quad X \succeq 0 , $$ {#eq:ipm-sdp}
它的对偶是
$$ \text{maximize } \langle b, y \rangle \quad \text{subject to} \quad S = C - \sum_{i=1}^m y_i A_i \succeq 0 . $$ {#eq:ipm-sdp-dual}
:::

::: lean def:ipm-sdp
:::

线性规划是对角矩阵的情形。对偶形式说明，$y$的仿射函数取值于$\mathbb{S}^n_+$，这是一个线性矩阵不等式。

::: theorem thm:ipm-sdp-duality (半定规划的对偶性) {lean="none: the second part needs strong duality for semidefinite programs, which Mathlib does not have"}
1. 若$X$对@eq:ipm-sdp可行，且$y$对@eq:ipm-sdp-dual可行，则$\langle C, X \rangle - \langle b, y \rangle = \langle X, S \rangle \ge 0$。
2. 若两个问题都有严格可行点，即$X \succ 0$和$S \succ 0$，则两者都有解，且最优值相等。
:::

::: proof
1. $\langle b, y \rangle = \sum_i y_i \langle A_i, X \rangle$，所以差是$\langle C - \sum_i y_i A_i, X \rangle = \operatorname{tr}(SX)$。取@thm:spec-square-root的平方根后，$\operatorname{tr}(SX) = \operatorname{tr}(S^{1/2} X S^{1/2}) \ge 0$，因为$S^{1/2} X S^{1/2}$是半正定的。2. 这是 Slater 型条件【@boyd2004，第 5.9 节】下锥规划强对偶的一个情形；另见[@vandenberghe1996]。
:::

没有严格可行性时，值可能不同，也可能达不到，而线性规划中绝不会出现这种情况。两个例子展示了这类问题的范围。$A \in \mathbb{S}^n$的最大特征值是“最小化$t$，满足$tI - A \succeq 0$”的值，其对偶是“最大化$\operatorname{tr}(AX)$，满足$\operatorname{tr} X = 1$和$X \succeq 0$”（@exr:ipm-lambda-max-dual）。第4章分割问题的对偶@eq:ldual-partition-dual是“最大化$-\sum_i \nu_i$，满足$W + \operatorname{diag} \nu \succeq 0$”。这是@eq:ipm-sdp-dual的形式，取$y = \nu$、$b = -e$、$C = W$和$A_i = -e_i e_i^{\mathsf T}$，所以它的对偶是
$$ \text{minimize } \langle W, X \rangle \quad \text{subject to} \quad X_{ii} = 1 \ (i = 1, \dots, n) , \quad X \succeq 0 . $$
对每个$x \in \{ -1, 1 \}^n$，矩阵$X = x x^{\mathsf T}$可行，且满足$\langle W, X \rangle = \langle x, Wx \rangle$。所以这个问题就是去掉了$X$的秩为$1$这一条件的分割问题。两个问题都严格可行：一个取$X = I$，另一个取较大的$\nu$，所以两者的值都是第4章中的$d^* \approx -95.45$。L. Lovász 的θ数给出了图的香农容量的上界，它也是某个半定规划的值[@lovasz1979a]。

## 二阶锥规划

**二阶锥规划**在线性等式和约束$\lVert A_i x + b_i \rVert \le \langle c_i, x \rangle + d_i$下最小化一个线性函数。每个这样的约束把$x$的一个仿射像放入锥$\mathcal{Q}_{k}$中。线性规划是$A_i = 0$的情形，而凸二次约束也可以写成这种形式。带不确定矩阵的最小二乘就是一个例子。设矩阵$A$已知到误差$\Delta$以内，其中$\lVert \Delta \rVert \le \rho$按谱范数计，并最小化最坏情况下的残差。对于$Ax \ne b$和$x \ne 0$，
$$ \max_{\lVert \Delta \rVert \le \rho} \lVert (A + \Delta) x - b \rVert = \lVert Ax - b \rVert + \rho \lVert x \rVert . $$
三角不等式给出“$\le$”，而取$\Delta = \rho \, u x^{\mathsf T} / \lVert x \rVert$且$u = (Ax - b)/\lVert Ax - b \rVert$时等号成立。于是问题变成“在$\lVert Ax - b \rVert \le t_1$和$\lVert x \rVert \le t_2$的约束下最小化$t_1 + \rho t_2$”，这是一个二阶锥规划。

## 锥的障碍函数

$\mathbb{R}^n_+$的障碍函数是$-\sum_j \log x_j$。另外两个锥有同一类型的障碍函数。

::: proposition prop:ipm-socp-barrier (两个锥的障碍函数) {lean="none: Mathlib has no convexity result for the logarithm of the determinant"}
1. 函数$\varphi(x, t) = -\log (t^2 - \lVert x \rVert^2)$在$\mathcal{Q}_n$的内部是凸函数，且$\varphi(sx, st) = \varphi(x, t) - 2 \log s$适用于$s > 0$。
2. 函数$\varphi(X) = -\log \det X$在正定矩阵上是凸函数，且$\varphi(sX) = \varphi(X) - n \log s$。
:::

::: proof
1. 记$t^2 - \lVert x \rVert^2 = t \, (t - \lVert x \rVert^2/t)$。函数$\lVert x \rVert^2/t$是$\lVert x \rVert^2$的透视函数，由@prop:cvxf-perspective可知它是凸函数。因此$t - \lVert x \rVert^2/t$是凹的且为正，对它的$-\log$由复合规则@prop:cvxf-composition是凸的，因为$-\log$是凸的且递减。再加上凸函数$-\log t$。2. 凸性由@exr:ipm-logdet-self-concordant给出。两部分中，缩放规则都可由$\det(sX) = s^n \det X$和$(st)^2 - \lVert sx \rVert^2 = s^2 (t^2 - \lVert x \rVert^2)$得到。
:::

满足$\varphi(s x) = \varphi(x) - \vartheta \log s$的障碍函数具有参数$\vartheta$：它在$\mathbb{R}^n_+$上是$n$，在$\mathcal{Q}_n$上是$2$，在$\mathbb{S}^n_+$上是$n$。在$s = 1$处求导得到$\langle \nabla \varphi(x), x \rangle = -\vartheta$。在锥规划中心路径上的点$x^*(t)$处，最优性条件为：对某个$y$，有$t(c - A^{\mathsf T} y) = -\nabla \varphi(x)$。对于这三个锥，$-\nabla \varphi(x)$属于$K^*$：它是$X^{-1} e$、$X^{-1}$或$2(-x, t)/(t^2 - \lVert x \rVert^2)$。因此$y$是对偶可行的，对偶间隙为
$$ \langle x, c - A^{\mathsf T} y \rangle = -\frac{\langle x, \nabla \varphi(x) \rangle}{t} = \frac{\vartheta}{t} . $$
对于锥的乘积，参数相加，且$\vartheta$在@thm:ipm-central-path-gap中起着$m$的作用。这三个障碍函数都是自协调的，路径跟踪方法可以沿用，牛顿步数的上界为$O(\sqrt \vartheta \log(1/\varepsilon))$[@nesterov1994]。

::: check chk:ipm-conic
证明$\left[\begin{smallmatrix} t & -1 \\ -1 & t \end{smallmatrix}\right] \succeq 0$当且仅当$t \ge 1$，因此$A = \left[\begin{smallmatrix} 0 & 1 \\ 1 & 0 \end{smallmatrix}\right]$的最大特征值是$1$。找一个矩阵$X \succeq 0$满足$\operatorname{tr} X = 1$和$\operatorname{tr}(AX) = 1$，从而得到该值的一个证书。
:::
