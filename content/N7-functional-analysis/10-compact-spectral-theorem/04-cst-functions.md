---
title: 紧自伴算子的函数
---

函数$f$逐项作用于对角矩阵的元素。展开式@eq:cst-expansion使其以相同方式作用于紧自伴算子。

## 函数的展开法

设$T \in B(H)$是紧自伴算子，$\mu_n$和$e_n$如@thm:cst-spectral中所述，令$P_0$为正交投影到$\ker T$上的投影。设$f$是定义在$\mu_n$和$0$构成的集合上的有界函数。定义
$$ f(T) x = \sum_n f(\mu_n) \langle e_n, x \rangle \, e_n + f(0) P_0 x . $$ {#eq:cst-function}
由@thm:cst-spectral的第3部分和@thm:hilb-parseval可得$\lVert f(T) x \rVert^2 = \sum_n |f(\mu_n)|^2 |\langle e_n, x \rangle|^2 + |f(0)|^2 \lVert P_0 x \rVert^2$。所以$f(T)$有界，且$\lVert f(T) \rVert \le \sup |f|$。当$f(\mu) = \mu^k$满足$k \ge 1$时，它给出$T^k$，因为$T^k e_n = \mu_n^k e_n$和$T^k P_0 = 0$成立，而$f(\mu) = 1$给出$I$。如果$f$是实数，那么$f(T)$是自伴算子。

假设$f(0) = 0$和$f(\mu_n) \to 0$。设$f_N(T)$保留@eq:cst-function的前$N$项。它有有限秩，且$\lVert f(T) - f_N(T) \rVert \le \sup_{n > N} |f(\mu_n)| \to 0$。紧算子构成$B(H)$（@prop:fred-ideal）的一个闭子空间，因此$f(T)$是紧算子。

## 平方根

一个自伴算子$T$若对每个$x$有$\langle x, T x \rangle \ge 0$，则每个$\mu_n = \langle e_n, T e_n \rangle$都是正的。

::: proposition prop:cst-square-root (正紧算子的平方根)
设$T \in B(H)$是紧的、自伴的且正的算子。那么算子
$$ R x = \sum_n \sqrt{\mu_n} \, \langle e_n, x \rangle \, e_n $$
是紧的、自伴的且正的，并且$R^2 = T$。它是$B(H)$中唯一一个平方为$T$的正算子。
:::

::: proof
$R$是@eq:cst-function在$f(\mu) = \sqrt{\mu}$处的取值，且$f(0) = 0$和$\sqrt{\mu_n} \to 0$。所以$R$是紧自伴的，$\langle x, R x \rangle = \sum_n \sqrt{\mu_n} |\langle e_n, x \rangle|^2 \ge 0$，并且$R^2 = T$，因为$R^2 e_n = \mu_n e_n$和$R^2 P_0 = 0$。

设 $S \in B(H)$ 为正且 $S^2 = T$。则有 $S T = S^3 = T S$。因此 $S$ 将每个特征子空间 $\ker(\mu - T)$ 映射到自身：若 $T x = \mu x$，则有 $T S x = S T x = \mu S x$。对于 $\mu \ne 0$，该特征子空间是有限维的，且 $S$ 在其上的限制是一个正算子，其平方为 $\mu I$。由 @thm:spec-square-root 可得其等于 $\sqrt{\mu} \, I$。对于 $x \in \ker T$，有 $\lVert S x \rVert^2 = \langle x, S^2 x \rangle = \langle x, T x \rangle = 0$。因此 $S$ 与 $R$ 在每个 $e_n$ 和 $\ker T$ 上一致。两者均连续，故由 @thm:cst-spectral 的第3部分得 $S = R$。
:::

::: lean prop:cst-square-root
:::

算子$R$是平方根$\sqrt{T}$，与A2中一样。@exr:cst-sqrt-k求出$\sqrt{K}$。

## 奇异值

现在设$H_1$和$H_2$为希尔伯特空间，且$T \colon H_1 \to H_2$是紧算子。则$T^* T$是紧的（@prop:fred-ideal），自伴且正，因为$\langle x, T^* T x \rangle = \lVert T x \rVert^2$。同样地，$\ker T^* T = \ker T$由相同的恒等式可得。

::: definition def:cst-singular-values (紧算子的奇异值)
设$T \colon H_1 \to H_2$是希尔伯特空间之间的紧算子。$T$的奇异值是数$s_1(T) \ge s_2(T) \ge \cdots > 0$，它们的平方是$T^* T$的非零特征值，每个按其特征子空间的维数重复列出。
:::

::: lean def:cst-singular-values
:::

所以当$T \ne 0$时，由@prop:cst-norm-eigenvalue和@thm:sptr-adjoint得$s_1(T)^2 = \lVert T^* T \rVert = \lVert T \rVert^2$，并且$s_1(T) = \lVert T \rVert$。对矩阵来说，这些就是A1的奇异值。如果$T$是自伴的，那么$T^* T = T^2$的特征值是$\mu_n^2$，而在按模排序后的$\mu_n$之后，有$s_n(T) = |\mu_n|$。

::: theorem thm:cst-schmidt (Schmidt 展开)
设$T \colon H_1 \to H_2$是两个希尔伯特空间之间的紧算子，其奇异值为$s_n = s_n(T)$。设$(e_n)$为$T^* T$的正交特征向量，满足$T^* T e_n = s_n^2 e_n$，如@thm:cst-spectral所示，且设$\tilde e_n = T e_n / s_n$。则$(\tilde e_n)$在$H_2$中正交，且对每个$x \in H_1$
$$ T x = \sum_n s_n \langle e_n, x \rangle \, \tilde e_n . $$ {#eq:cst-schmidt}
如果有无穷多个$s_n$，那么前$N$项之和与$T$的差是一个范数为$s_{N+1}$的算子。
:::

::: proof
首先，$\langle \tilde e_m, \tilde e_n \rangle = \langle T e_m, T e_n \rangle / (s_m s_n) = \langle e_m, T^* T e_n \rangle / (s_m s_n) = (s_n / s_m) \langle e_m, e_n \rangle$：当$m = n$时，它为$1$，否则为$0$。由@thm:cst-spectral的第3部分，对$T^* T$，每个$x \in H_1$都形如$x = \sum_n \langle e_n, x \rangle e_n + x_0$，且$x_0 \in \ker T^* T = \ker T$。应用连续的$T$。由于$T e_n = s_n \tilde e_n$，这给出@eq:cst-schmidt。级数的其余部分是$\sum_{n > N} s_n \langle e_n, x \rangle \tilde e_n$。由贝塞尔不等式，它的范数至多为$s_{N+1} \lVert x \rVert$，当$x = e_{N+1}$时取等号。
:::

::: lean thm:cst-schmidt
:::

所以施密特展开给出了@prop:fred-finite-rank-limit的第二个证明。@exr:cst-schmidt-best表明，秩为$N$的算子与$T$的距离不会小于$s_{N+1}$。

## $V$的奇异值

Volterra算子$V f(x) = \int_0^x f$没有特征值（@ex:sptr-volterra-no-eigenvalue），但它的奇异值可以显式求出。由@ex:sptr-volterra-adjoint得$V^* g(x) = \int_x^1 g$。

::: proposition prop:cst-volterra-norm ($V$的奇异值) {lean="none: Mathlib does not have the complete system of cosines with half-integer frequencies on an interval"}
算子$V^* V$是作用在$L^2[0, 1]$上的积分算子，其核为$1 - \max(x, y)$。它的特征值为$1/((n - \frac12)^2 \pi^2)$、$n \ge 1$，对应的特征函数为$\sqrt2 \cos((n - \frac12) \pi x)$，这些特征函数构成$L^2[0, 1]$的一个完备正交归一系。所以
$$ s_n(V) = \frac{1}{(n - \frac12) \pi} , \qquad \lVert V \rVert = s_1(V) = \frac{2}{\pi} . $$
:::

::: proof
对$g \in L^2[0, 1]$，由富比尼定理（@thm:fub-fubini），
$$ V^* V g(x) = \int_x^1 \! \int_0^t g(y) \, dy \, dt = \int_0^1 g(y) \big( 1 - \max(x, y) \big) \, dy , $$
因为对固定的$y$，变量$t$在$[\max(x, y), 1]$上变化。对连续的$u$，令$w = V^* V u$。那么$w'(x) = -\int_0^x u$和$w'' = -u$，且$w'(0) = 0$和$w(1) = 0$。

现在设$V^* V u = \mu u$且$u \ne 0$。那么$\mu > 0$，因为$\mu \lVert u \rVert^2 = \lVert V u \rVert^2$，且$V$是单射（@prop:bop-volterra-range）。所以$u = V^* V u / \mu$连续，进而二阶连续可微，并且$-u'' = u/\mu$，且$u'(0) = 0$和$u(1) = 0$。结合$\omega = 1/\sqrt{\mu}$可得$u = c \cos(\omega x)$，且$\cos \omega = 0$，所以$\omega = (n - \frac12) \pi$。反过来，对$u = \cos(\omega x)$，$d = u - \omega^2 V^* V u$是线性的，且$d'(0) = d(1) = 0$，所以$d = 0$。$V^* V$的核为$\ker V = \{0\}$，而@cor:cst-eigenbasis给出了完备系。
:::

这是$\lVert V \rVert = 2/\pi$的第二个证明（@ex:bop-volterra-norm）。它也解释了第3章Schur检验中权重的来源。数对$\cos(\pi x/2)$、$\sin(\pi x/2)$是$V$的第一对施密特对，满足$V e_1 = s_1 \tilde e_1$和$V^* \tilde e_1 = s_1 e_1$，所以取这组权重的Schur检验是精确的。同样，$\sin(\pi x)$是$K$对应于$\lVert K \rVert$的特征向量。@fig:cst-volterra展示了前四个特征函数。

::: figure fig:cst-volterra {fig=n7-cst-volterra width=0.6}
$V^* V$在$[0, 1]$上的特征函数$\cos((n - \frac12) \pi x)$，其中$n = 1, 2, 3, 4$。
:::

离散化得到相同的数值。使用节点$x_i = i/n$和权重$w_i$的梯形法则将特征值问题转化为$\sum_j w_j k(x_i, x_j) u_j = \mu u_i$，该式对未知量$\sqrt{w_i} u_i$具有对称性。

::: algorithm alg:cst-kernel (离散核的特征值)
设$k$是定义在$[0, 1]^2$上的连续对称核。构造矩阵$a_{ij} = \sqrt{w_i} \, k(x_i, x_j) \sqrt{w_j}$，通过@alg:cst-jacobi求出其特征值和单位特征向量，并将每个特征向量的元素除以$\sqrt{w_i}$。这样就得到了积分算子的近似特征值及其在节点处的近似特征函数。

```go file=examples/N7/compactspec/compactspec.go region=kernel
a := make([][]float64, n+1)
for i := range n + 1 {
    a[i] = make([]float64, n+1)
    for j := range n + 1 {
        a[i][j] = math.Sqrt(w[i]) * k(x[i], x[j]) * math.Sqrt(w[j])
    }
}
vals, vecs := Jacobi(a)
for _, u := range vecs {
    for i := range u {
        u[i] /= math.Sqrt(w[i])
    }
}
```
:::

对于核$1 - \max(x, y)$，当$n = 200$时，两个最大的特征值是$0.405287$和$0.045034$，而理论值为$4/\pi^2 = 0.405285$和$4/(9 \pi^2) = 0.045032$。

::: check chk:cst-functions
1. 对于$K$，将$K^2$写成@eq:cst-function的形式，并给出其特征值。
2. 设$T$是紧自伴算子，当$n$为奇数时特征值为$1/n$，当$n$为偶数时特征值为$-1/n$，且每个特征值都是单重的。求$s_1(T)$、$s_2(T)$和$s_3(T)$。
3. $V V^*$是紧的，它的范数是多少？
:::
