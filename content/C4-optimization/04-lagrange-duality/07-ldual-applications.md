---
title: 通过求解对偶问题来解决的两个问题
---

本节中，对偶问题比原问题更容易求解，也能让我们更多地了解答案。第一个问题是 C. Cortes 和 V. Vapnik 提出的支持向量机 [@cortes1995]，这是一种把点分成两类的办法。第二个问题是 E. T. Jaynes 的最大熵分布 [@jaynes1957]。

## 支持向量机

点 $a_1, \dots, a_N \in \mathbb{R}^n$ 带有标签 $y_k \in \{ -1, +1 \}$。我们要找一个超平面 $\langle w, a \rangle + \beta = 0$，使标签为 $+1$ 的点在一侧，标签为 $-1$ 的点在另一侧。只要存在一个这样的超平面，就有很多个。最好的那个离点尽量远。把 $(w, \beta)$ 缩放，使对所有 $k$ 都有 $y_k (\langle w, a_k \rangle + \beta) \ge 1$。这时，两个超平面 $\langle w, a \rangle + \beta = \pm 1$ 之间夹出一个带状区域，里面没有点，宽度为 $2 / \lVert w \rVert$。

::: definition def:ldual-svm (支持向量机)
对带标签的点 $(a_k, y_k)$，硬间隔的**支持向量机**（SVM）是问题
$$ \text{minimize } \tfrac12 \lVert w \rVert^2 \quad \text{subject to} \quad y_k (\langle w, a_k \rangle + \beta) \ge 1 , \quad k = 1, \dots, N , $$ {#eq:ldual-svm}
其中的变量是 $w \in \mathbb{R}^n$ 和 $\beta \in \mathbb{R}$。新点 $a$ 会被赋予标签 $\operatorname{sign}(\langle w, a \rangle + \beta)$。
:::

::: lean def:ldual-svm
:::

这个问题是关于 $n + 1$ 个变量、带有 $N$ 个约束的凸二次规划。点的个数 $N$ 常常远大于 $n$，而对偶问题只通过点之间的内积用到这些点。

::: proposition prop:ldual-svm-dual (SVM 的对偶形式) {lean="none: the computation of the dual and the existence of optimal points need strong duality, which Mathlib does not have"}
@eq:ldual-svm的对偶是
$$ \text{maximize } \sum_k \lambda_k - \frac12 \Big\lVert \sum_k \lambda_k y_k a_k \Big\rVert^2 \quad \text{subject to} \quad \lambda \ge 0 , \quad \sum_k \lambda_k y_k = 0 . $$ {#eq:ldual-svm-dual}
如果两类都非空，并且有一个超平面能把它们严格分开，那么两个问题都有最优解，最优值相等，并且 $w^* = \sum_k \lambda^*_k y_k a_k$。
:::

::: proof
拉格朗日函数是
$$ \tfrac12 \lVert w \rVert^2 + \sum_k \lambda_k \big( 1 - y_k (\langle w, a_k \rangle + \beta) \big) = \tfrac12 \lVert w \rVert^2 - \Big\langle w, \sum_k \lambda_k y_k a_k \Big\rangle - \beta \sum_k \lambda_k y_k + \sum_k \lambda_k . $$
$\beta$ 项有下界，当且仅当 $\sum_k \lambda_k y_k = 0$。$w$ 部分在 $w = \sum_k \lambda_k y_k a_k$ 处取得最小值，最小值为 $-\frac12 \lVert w \rVert^2$。由此得到 @eq:ldual-svm-dual。把严格分离的超平面适当缩放，它就满足约束条件，其中 $(w, \beta)$；这时 $(2w, 2\beta)$ 严格满足这些约束，是一个 Slater 点。目标函数有下界 $0$，所以由 @thm:ldual-strong-duality 可知两个问题的最优值相等，并且存在对偶最优解 $\lambda^*$。原问题有最小值点。标签为 $+1$ 的点给出 $\beta$ 的下界 $1 - \langle w, a_k \rangle$，标签为 $-1$ 的点给出上界 $-1 - \langle w, a_k \rangle$。因此，对于某个可行点 $(w_0, \beta_0)$，满足 $\lVert w \rVert \le \lVert w_0 \rVert$ 的可行点构成紧集，目标函数在这个集合上取得最小值。由 @prop:ldual-kkt-gap 可知，拉格朗日函数对 $w$ 的梯度在 $(w^*, \lambda^*)$ 处为零，这就是 $w^*$ 的公式。
:::

::: proposition prop:ldual-support-vectors (支持向量) {lean="none: the proof needs strong duality for this problem, which Mathlib does not have"}
设 $(w^*, \beta^*)$ 是 @eq:ldual-svm 的最优解，$\lambda^*$ 是 @eq:ldual-svm-dual 的最优解。如果 $\lambda^*_k > 0$，那么 $y_k (\langle w^*, a_k \rangle + \beta^*) = 1$，所以 $a_k$ 位于带状区域的边界上，并且 $\beta^* = y_k - \langle w^*, a_k \rangle$。
:::

::: proof
由 @prop:ldual-kkt-gap 可知 KKT 条件成立，于是互补松弛性给出这个等式。将其乘以 $y_k$，并利用 $y_k^2 = 1$。
:::

满足 $\lambda^*_k > 0$ 的点 $a_k$ 称为**支持向量**。它们位于带状区域的边界上，而答案只依赖于它们。其他点只要始终不在带状区域内，就可以移动，且 $(w^*, \beta^*)$ 不变。@fig:ldual-svm 展示了一组 $18$ 个点，其中有三个支持向量。

::: figure fig:ldual-svm {fig=c4-ldual-svm width=0.75}
九个带标签 $-1$ 的点（空心）和九个带标签 $+1$ 的点（实心）。实线是 SVM 的超平面 $120 a_1 + 50 a_2 = 449$，虚线围成宽度为 $1.4$ 的带状区域。圈出的三个点 $(1.9, 2.6)$、$(3.0, 3.6)$ 和 $(4.0, 1.2)$ 是支持向量，对应的乘子分别为 $\lambda^* \approx 1.020$、$0.824$ 和 $0.196$。
:::

对偶问题 @eq:ldual-svm-dual 只通过数值 $\langle a_k, a_l \rangle$ 用到这些点。可以用一个映射 $\psi$ 把它们变到更高维的空间，把 $a_k$ 换成 $\psi(a_k)$，并把内积换成一个*核* $K(a_k, a_l) = \langle \psi(a_k), \psi(a_l) \rangle$。即使 $\psi$ 很长，核也常常很好算：$(1 + \langle a, b \rangle)^2$ 就是所有次数不超过 $2$ 的单项式向量（带适当权重）的内积。这样，两类只需在映射之后可分，新点的标签就是 $\sum_k \lambda^*_k y_k K(a_k, a) + \beta^*$ 的符号。@exr:ldual-cortes-vapnik 用这种方法分开了 XOR 模式中的四个点。

## 软间隔

当没有超平面能分开两类时，@eq:ldual-svm 没有可行点。软间隔允许点违反约束，但要付出代价 $C \xi_k$：
$$ \text{minimize } \tfrac12 \lVert w \rVert^2 + C \sum_k \xi_k \quad \text{subject to} \quad y_k (\langle w, a_k \rangle + \beta) \ge 1 - \xi_k , \quad \xi \ge 0 . $$ {#eq:ldual-soft-margin}
新变量只在一个地方改变对偶问题。对 $\xi_k$ 取 $(C - \lambda_k - \eta_k) \xi_k$ 的下确界，其中 $\eta_k \ge 0$ 是 $\xi_k \ge 0$ 的乘子，这个下确界只有当 $\lambda_k + \eta_k = C$ 时才有限。所以对偶问题就是 @eq:ldual-svm-dual，只是把 $\lambda \ge 0$ 换成了 $0 \le \lambda_k \le C$。位于带状区域内或错一侧的点满足 $\xi^*_k > 0$，所以由互补松弛性得到 $\eta^*_k = 0$ 和 $\lambda^*_k = C$。$C$ 较小时，带状区域较宽，支持向量较多；$C$ 较大时则较窄，如 @fig:ldual-soft-margin 所示。

::: figure fig:ldual-soft-margin {fig=c4-ldual-soft-margin width=0.95}
@fig:ldual-svm上的点加上每类两个额外点，位于错误一侧。每个子图显示一个$C$值对应的软边距。 (a) $C = 0.05$：条带宽度为$3.70$，有$18$个支持向量。 (b) $C = 0.2$：宽度为$2.62$，有$12$个支持向量。 (c) $C = 10$：宽度为$2.15$，有$10$个支持向量。支持向量被圈出。每个子图中四个新增点均位于错误一侧。
:::

对偶问题有一个方程和一个框，这暗示每次同时改变两个乘子。将$\lambda_i$移动$y_i t$，将$\lambda_j$移动$-y_j t$。这样保持$\sum_k \lambda_k y_k$不变，而$w$随之移动$t (a_i - a_j)$。沿着这条线，对偶目标是一个关于$t$的凹二次函数，其二阶导数为$-\lVert a_i - a_j \rVert^2$，因此最优的$t$是一个公式，截取至框内。这就是J. Platt提出的方法，称为*顺序最小优化*，此处对所有配对依次处理[@platt1998]。

::: algorithm alg:ldual-svm-coordinate (支持向量机对偶问题的成对坐标上升法) {lean="none: the routine is an iterative method on floating point numbers with a tolerance, and Mathlib has no specification for its output"}
点 $a_k$，标签 $y_k$，边界 $C$（或 $+\infty$），容差。
1. $\lambda \leftarrow 0$, $w \leftarrow 0$
2. 对每一对 $i \ne j$ 与 $a_i \ne a_j$：
3. $G_k \leftarrow 1 - y_k \langle w, a_k \rangle$ 用于 $k = i, j$
4. $t \leftarrow (y_i G_i - y_j G_j) / \lVert a_i - a_j \rVert^2$，剪裁使得$\lambda_i + y_i t$和$\lambda_j - y_j t$留在$[0, C]$中。
5.     $\lambda_i \leftarrow \lambda_i + y_i t$, $\lambda_j \leftarrow \lambda_j - y_j t$, $w \leftarrow w + t (a_i - a_j)$
6. 重复步骤2，直到没有$\lvert t \rvert$超过容差
7. $\beta \leftarrow$的$y_k - \langle w, a_k \rangle$在$k$上的$0 < \lambda_k < C$
:::

$G_k$是$\lambda_k$中目标对偶函数的偏导数，因此第4步是在该直线上的牛顿步；对二次函数而言这是精确的。第7步用到@prop:ldual-support-vectors。如果每个$\lambda_k$都为$0$或$C$，则第7步没有相应项。此时KKT条件只能给出$\beta$的界：当$\lambda_k = 0$时，间隔至少为$1$；当$\lambda_k = C$时，间隔至多为$1$。取值介于两界之间的任何$\beta$都可以，程序取其中点。每一步花费$O(n)$次运算，`examples/C4/dual/`中的程序对@fig:ldual-svm求得的结果精确到$10^{-9}$。

```go file=examples/C4/dual/dual.go region=svm-pair
for k := range d {
    d[k] = a[i][k] - a[j][k]
}
eta := dot(d, d) // the curvature of the dual along the pair
if eta == 0 {
    continue
}
gi, gj := 1-y[i]*dot(w, a[i]), 1-y[j]*dot(w, a[j]) // partial derivatives of the dual
t := (y[i]*gi - y[j]*gj) / eta
lo1, hi1 := box(lam[i], y[i], C)  // keep λ_i + y_i t in [0, C]
lo2, hi2 := box(lam[j], -y[j], C) // keep λ_j − y_j t in [0, C]
t = math.Min(math.Max(t, math.Max(lo1, lo2)), math.Min(hi1, hi2))
lam[i] += y[i] * t
lam[j] -= y[j] * t
addScaled(w, t, d) // w = Σ λ_k y_k a_k moves by t (a_i − a_j)
```

## 最大熵

一个骰子的各个面上分别标有$1, \dots, 6$，我们只知道多次投掷所得点数的平均值是$4.5$。那么，各面上应当假设服从哪种分布$p$？杰恩斯提出，采用*熵*$H(p) = -\sum_k p_k \log p_k$最大的那种分布，其中$0 \log 0 = 0$。熵在均匀分布时最大，等于$\log 6$；而对一个总是出现同一面的骰子，熵为$0$。因此，这一选择所添加的信息量尽可能少，不会超过数据所允许的程度。

一般而言，有$N$种结果，每种结果$k$都有一个特征向量$f_k \in \mathbb{R}^d$，并且给定均值$m = \sum_k p_k f_k$。问题是
$$ \text{maximize } H(p) \quad \text{subject to} \quad p \in \Delta_N , \quad \sum_k p_k f_k = m . $$ {#eq:ldual-max-entropy}
函数$-H$是凸函数，因为它是凸函数$p_k \log p_k$的和。
$$ Z(\theta) = \sum_k e^{\langle \theta, f_k \rangle} , \qquad p_\theta(k) = \frac{e^{\langle \theta, f_k \rangle}}{Z(\theta)} , \qquad \theta \in \mathbb{R}^d . $$

::: proposition prop:ldual-max-entropy (通过对偶实现最大熵) {lean="none: Mathlib has no maximum entropy result for exponential families, and the proof needs long gradient computations"}
对满足均值条件$m$的每个分布$p$，以及每个$\theta$，
$$ H(p) \le \log Z(\theta) - \langle \theta, m \rangle . $$ {#eq:ldual-entropy-bound}
如果$\theta^*$使凸函数$\phi(\theta) = \log Z(\theta) - \langle \theta, m \rangle$最小化，则$p_{\theta^*}$具有均值$m$，且是@eq:ldual-max-entropy的唯一解。
:::

::: proof
使用$\log t \le t - 1$，等号只在$t = 1$处成立。对$p_k > 0$的那些$k$求和，
$$ \sum_k p_k \log \frac{p_\theta(k)}{p_k} \le \sum_k p_k \Big( \frac{p_\theta(k)}{p_k} - 1 \Big) \le 1 - 1 = 0 . $$
因此$H(p) \le -\sum_k p_k \log p_\theta(k) = \sum_k p_k \big( \log Z(\theta) - \langle \theta, f_k \rangle \big) = \log Z(\theta) - \langle \theta, m \rangle$。等号成立时必须有$p_\theta(k) = p_k$知识补充：其中$p_k > 0$，且$\sum_{p_k > 0} p_\theta(k) = 1$。由于每个$p_\theta(k)$为正，这意味着$p = p_\theta$。

函数$\log Z$是线性函数$\theta$的对数和指数函数，因此$\phi$由@prop:cvxf-log-sum-exp可知是凸函数。其梯度为$\nabla \phi(\theta) = \sum_k p_\theta(k) f_k - m$。在极小点处梯度为零，所以$p_{\theta^*}$的期望值为$m$。对于该情况，界限取等号，因此$p_{\theta^*}$在具有期望值$m$的所有分布中熵最大，且是唯一的。
:::

@eq:ldual-entropy-bound是弱对偶，而$\phi$是对偶函数的相反数。对均值约束取乘子$-\theta$，并对$\sum_k p_k = 1$取最佳乘子。于是拉格朗日函数的下确界为$\langle \theta, m \rangle - \log Z(\theta)$（@exr:ldual-die）。原问题有$N$个未知数，对偶问题只有$d$个。答案是吉布斯分布的形式，即特征线性函数的指数，这一点由@exr:kkt-entropy从KKT条件得出。对偶问题是光滑且凸的，其 Hessian 是$p_\theta$下特征的协方差矩阵，因此牛顿法适用于它。

::: algorithm alg:ldual-max-entropy (用对偶空间上的牛顿法求最大熵) {lean="none: the routine is an iterative Newton method on floating point numbers, and Mathlib has no specification for its output"}
输入：特征$f_1, \dots, f_N \in \mathbb{R}^d$，均值$m$，容差。
1. $\theta \leftarrow 0$
2. 计算$p_\theta$、梯度$g = \sum_k p_\theta(k) f_k - m$和协方差矩阵$H = \sum_k p_\theta(k) (f_k - \bar f)(f_k - \bar f)^{\mathsf T}$，其中$\bar f = g + m$
3. 如果$\lVert g \rVert$小于容差，则停止
4. 解 $H s = g$
5. 将$t$不断减半，从$t = 1$开始，直到$\phi(\theta - ts) \le \phi(\theta) - \frac14 t \langle g, s \rangle$
6. $\theta \leftarrow \theta - ts$并进入第2步
:::

```go file=examples/C4/dual/dual.go region=max-entropy
phi, g, H := entropyDual(f, m, theta) // φ(θ), its gradient E_θ f − m and its Hessian Cov_θ f
if math.Sqrt(dot(g, g)) <= tol {
    break
}
lu, err := linsys.Factor(H, true)
if err != nil {
    return nil, nil, steps, err
}
dir := lu.Solve(g) // the Newton step is −H⁻¹g
t := 1.0
for {
    next := append([]float64(nil), theta...)
    addScaled(next, -t, dir)
    if v, _, _ := entropyDual(f, m, next); v <= phi-0.25*t*dot(g, dir) || t < 1e-12 {
        theta = next
        break
    }
    t /= 2
}
```

对于骰子，$f_k = k$，且$d = 1$。答案是$p_k = r^k / \sum_l r^l$，其中$r = e^{\theta^*}$，即截断到六个面的几何分布。方程$\sum_k (k - 4.5) r^k = 0$的根为$r \approx 1.4493$，从$\theta = 0$出发用牛顿法迭代四步即可求得，$\lvert g \rvert$上的容差为$10^{-12}$。熵为$1.6136$，小于$\log 6 \approx 1.7918$，且等于$\phi(\theta^*)$至$10^{-12}$的精度。图@fig:ldual-max-entropy显示了该分布。对于严格介于$1$和$6$之间的每个均值，都存在一个对偶极小点，因为当$\theta \to \infty$时，$p_\theta$的均值趋于$6$，而当$\theta \to -\infty$时趋于$1$。

::: figure fig:ldual-max-entropy {fig=c4-ldual-max-entropy width=0.7}
均值为$4.5$的骰子各面上的最大熵分布。各面的概率约为$0.054$、$0.079$、$0.114$、$0.165$、$0.240$和$0.347$。每个概率是前一个的$1.449$倍。虚线是均匀分布$\frac16$，即均值为$3.5$时的答案。
:::

最优传输以最小代价把一个分布搬运到另一个分布，它是第三个具有有用对偶的问题。其对偶为每个位置给出一个价格，是第五章式的线性规划。

::: check chk:ldual-applications
实轴上的两个点$a_1 = 0$和$a_2 = 2$标记为$-1$和$+1$。求对偶@eq:ldual-svm-dual，并找出$w^*$、$\beta^*$以及条带的宽度。
:::
