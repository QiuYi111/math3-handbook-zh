---
title: 皮卡-林德洛夫定理
---

N1 对单个方程证明了皮卡–林德勒夫定理，其所在区间可能比给出$f$的区间短得多（@thm:picard-lindelof）。本节对方程组在整个区间上证明该定理，把它看作压缩映射的不动点。

在$\mathbb{R}^n$上我们使用最大范数$|y| = \max_i |y_i|$。$\mathbb{R}^n$上的所有范数都等价（@prop:nsp-norms-equivalent），因此在一个范数下成立的利普希茨条件也适用于其他范数，只是常数会改变。设$f \colon [a, b] \times \mathbb{R}^n \to \mathbb{R}^n$连续，且$f$在$y$上满足常数为$L$的利普希茨条件：
$$ |f(t, y) - f(t, z)| \le L \, |y - z| \qquad \text{for all } t \in [a, b] \text{ and } y, z \in \mathbb{R}^n . $$ {#eq:cmap-lipschitz}
初值问题要求一个可微映射$y \colon [a, b] \to \mathbb{R}^n$满足
$$ y'(t) = f(t, y(t)) \quad (a \le t \le b) , \qquad y(a) = y_0 . $$ {#eq:cmap-ivp}

## 积分方程

连续映射$[a, b] \to \mathbb{R}^n$构成的空间$C([a, b], \mathbb{R}^n)$，赋予范数$\lVert y \rVert_\infty = \max_t |y(t)|$，是巴拿赫空间。其中的序列一致收敛，当且仅当每个坐标都收敛，而$C[a, b]$的完备性由@thm:nsp-ck-banach保证。映射$v \colon [a, b] \to \mathbb{R}^n$的积分，是各坐标积分所成的向量。对于最大范数，$\big| \int_a^t v \big| \le \int_a^t |v|$可逐坐标得到。

连续映射$y$满足@eq:cmap-ivp，当且仅当
$$ y(t) = y_0 + \int_a^t f(s, y(s)) \, ds \qquad (a \le t \le b) . $$ {#eq:cmap-ivp-integral}
这是 N1 的@lem:ode-integral-equation，逐坐标应用即可得到。因此，解是皮卡算子$\Phi$的不动点；该算子把$y \in C([a, b], \mathbb{R}^n)$映为映射
$$ \Phi y(t) = y_0 + \int_a^t f(s, y(s)) \, ds . $$
映射$s \mapsto f(s, y(s))$是连续的，所以由@thm:ftc-first可知，映射$\Phi y$是连续的。从常数映射$y_0$出发的迭代$\Phi^k y_0$，就是 N1 中的皮卡迭代。

对于两个映射 $y$ 和 $z$，@eq:cmap-lipschitz 给出
$$ |\Phi y(t) - \Phi z(t)| \le \int_a^t L \, |y(s) - z(s)| \, ds \le L (t - a) \lVert y - z \rVert_\infty . $$ {#eq:cmap-picard-difference}
所以当$L(b - a) < 1$时，$\Phi$关于最大范数是压缩映射。在更长的区间上，这个论证不再成立，界@eq:cmap-picard-difference说明了原因：像的差随$t - a$增大。一种范数如果在$b$附近给值较小的权重，在$a$附近给值较大的权重，就能吸收这种增长。

## 加权范数

::: definition def:cmap-weighted-norm (加权范数)
设$K \ge 0$。在$C([a, b], \mathbb{R}^n)$上，指数为$K$的**加权上确界范数**定义为
$$ \lVert y \rVert_K = \max_{a \le t \le b} e^{-K(t - a)} \, |y(t)| . $$
:::

权重为正且连续，因此$\lVert \cdot \rVert_K$是一个范数。权重介于$e^{-K(b - a)}$与$1$之间，所以
$$ e^{-K(b - a)} \lVert y \rVert_\infty \le \lVert y \rVert_K \le \lVert y \rVert_\infty . $$ {#eq:cmap-weighted-equivalent}
两个范数等价（@def:nsp-equivalent-norms）。它们的柯西序列相同，极限也相同，因此$C([a, b], \mathbb{R}^n)$在$\lVert \cdot \rVert_K$下也是巴拿赫空间。@fig:cmap-weighted-norm展示了权重如何作用于一个指数增长函数。

::: figure fig:cmap-weighted-norm {fig=n3-cmap-weighted-norm width=0.65}
函数$u(t) = e^t - 1 - t$在$[0, 2]$上，权重为$e^{-2t}$，乘积为$e^{-2t} u(t)$。$u$的最大范数是$e^2 - 3 \approx 4.39$，在$t = 2$处取到。取$K = 2$时，加权范数是乘积的最大值$0.10$，在$t = 1.26$附近取到。该权重在$t = 2$附近计的值远小于在$t = 0$附近计的值。
:::

::: theorem thm:cmap-picard-lindelof (皮卡-林德勒夫定理)
设$f \colon [a, b] \times \mathbb{R}^n \to \mathbb{R}^n$连续且满足利普希茨条件@eq:cmap-lipschitz。则对每个$y_0 \in \mathbb{R}^n$，初值问题@eq:cmap-ivp在$[a, b]$上恰有一个解。皮卡迭代在$[a, b]$上一致收敛于这个解。
:::

::: proof
若$L = 0$，则$f$与$y$无关，且对每个$y$，$\Phi y$都是同一个映射。这个映射就是解。设$L > 0$和$K = 2L$。对$y, z \in C([a, b], \mathbb{R}^n)$和$a \le s \le b$，由加权范数的定义得$|y(s) - z(s)| \le e^{K(s - a)} \lVert y - z \rVert_K$。因此对$a \le t \le b$，
$$ |\Phi y(t) - \Phi z(t)| \le L \lVert y - z \rVert_K \int_a^t e^{K(s - a)} \, ds \le \frac{L}{K} \, e^{K(t - a)} \lVert y - z \rVert_K . $$
乘以$e^{-K(t - a)}$，并对$t$取最大值：$\lVert \Phi y - \Phi z \rVert_K \le \tfrac12 \lVert y - z \rVert_K$。所以$\Phi$是完备空间上的压缩映射，由@thm:cmap-banach可知它有且仅有一个不动点$y$。迭代$\Phi^k y_0$关于$\lVert \cdot \rVert_K$收敛到$y$，再由@eq:cmap-weighted-equivalent可知是一致收敛。$\Phi$的不动点就是方程@eq:cmap-ivp的解。
:::

证明由@eq:cmap-apriori得出界$\lVert \Phi^k y_0 - y \rVert_K \le 2^{1-k} \lVert \Phi y_0 - y_0 \rVert_K$。由@eq:cmap-weighted-equivalent可知，一致误差至多是这个界的$e^{2L(b - a)}$倍。这个因子在长区间上很大，但它与$k$无关。

线性方程组$y' = A(t) y + g(t)$的矩阵元素和$g$都连续时，在$[a, b]$上满足@eq:cmap-lipschitz，其中$L = \max_t \lVert A(t) \rVert$。所以只要系数连续，线性方程组在每个这样的区间上都有解。对于每个在$y$上有有界偏导数的$f$，同样成立，例如摆方程的右端$(y_2, -\sin y_1)$。

::: example ex:cmap-picard-gauss ($y' = -2ty$的皮卡迭代)
取$y' = -2ty$、$y(0) = 1$在$[0, \tfrac32]$上，其中$L = 3$。从$\varphi_0 = 1$出发的迭代为
$$ \varphi_1(t) = 1 - t^2 , \qquad \varphi_2(t) = 1 - t^2 + \frac{t^4}{2} , \qquad \varphi_k(t) = \sum_{j=0}^{k} \frac{(-t^2)^j}{j!} , $$
由归纳法得。它们收敛到$e^{-t^2}$，即解。@fig:cmap-picard-iterates表明，它们先在$0$附近表现良好。在$t = \tfrac32$处，值$\varphi_1, \dots, \varphi_6$约为$-1.25$、$1.28$、$-0.62$、$0.45$、$-0.03$和$0.15$，而$e^{-9/4} \approx 0.105$。
:::

::: figure fig:cmap-picard-iterates {fig=n3-cmap-picard-iterates width=0.65}
$[0, \tfrac32]$上$y' = -2ty$、$y(0) = 1$的皮卡迭代$\varphi_1, \dots, \varphi_5$，以及解$e^{-t^2}$。在$t = 0$附近，迭代值一上来就与解一致。在$t = \tfrac32$附近，它们在解的两侧来回摆动，振幅像$e^{-t^2}$的级数项一样减小。
:::

## 局部定理

对所有$y \in \mathbb{R}^n$都要求利普希茨条件@eq:cmap-lipschitz，这个要求太强。函数$f(t, y) = y^2$不满足它，而$y' = y^2$、$y(0) = 1$的解$1/(1 - t)$在$[0, 1]$上不存在。N1 给出了正确的命题：在初值附近满足利普希茨条件，就有短区间上的解。

::: theorem thm:cmap-picard-local (局部存在性与唯一性)
设$\alpha, r > 0$，设$B = \{ y \in \mathbb{R}^n : |y - y_0| \le r \}$，并设$f \colon [a, a + \alpha] \times B \to \mathbb{R}^n$连续。在这组集合上设$|f| \le M$对某个数$M > 0$成立，并设$f$对$y, z \in B$满足@eq:cmap-lipschitz。设$h = \min(\alpha, r/M)$。则问题@eq:cmap-ivp在$[a, a + h]$上有且仅有一个解$y$，且取值在$B$中。
:::

::: proof
设$F$为连续映射$y \colon [a, a + h] \to B$的集合。映射到闭集$B$中的序列若一致收敛，其极限的值也在$B$中，所以$F$是$C([a, a + h], \mathbb{R}^n)$的闭子集。由@thm:cmpl-closed-subspace可知，它对$\lVert \cdot \rVert_K$也完备。对$y \in F$，有$|\Phi y(t) - y_0| \le M(t - a) \le Mh \le r$，所以$\Phi$把$F$映到$F$。@thm:cmap-picard-lindelof证明中的估计取$K = 2L$，表明$\Phi$是$F$上的压缩映射。
:::

作代换$t \mapsto 2a - t$，定理也给出$[a - h, a]$上的解。对$y' = y^2$、$y(0) = 1$，取$\alpha = r = 1$得$M = 4$、$L = 4$和$h = \tfrac14$。

## 网格上的皮卡迭代

计算机无法存储函数，但能存储函数在网格上的值，并用 N1 的梯形法则对这些值积分（@thm:trapezoidal-error）。下面的算法在网格上做皮卡迭代，并按@prop:cmap-a-posteriori的后验界在加权范数下停止。

::: algorithm alg:cmap-picard (网格上的皮卡迭代)
1. 给定$f$，它在$y$中的利普希茨常数为$L > 0$；给定区间$[a, b]$、值$y_0$、网格单元数$m$和容差$\tau$
2. 设定$h = (b - a)/m$、$t_i = a + ih$、$K = 2L$和$q = \tfrac12 L h \coth(Lh)$，若满足$q \ge 1$则停止。
3. 设定 $y_i = y_0$ 为 $i = 0, \dots, m$
4. 重复
5. | 设定$z_0 = y_0$，并对$i = 1, \dots, m$设定$z_i = z_{i-1} + \tfrac{h}{2} \big( f(t_{i-1}, y_{i-1}) + f(t_i, y_i) \big)$
6. | 设定$\delta = \max_i e^{-K(t_i - a)} |z_i - y_i|$，然后对所有$i$令$y_i = z_i$
7. 直到 $q \delta / (1 - q) \le \tau$
8. 返回 $y_0, \dots, y_m$
:::

第五步是对向量$(y_0, \dots, y_m)$在加权最大范数下的压缩，压缩常数为$q$。用梯形法则对$e^{K(t_j - a)}$求和，要比积分大一个因子$Lh \coth(Lh)$；这个因子使（@exr:cmap-grid-constant）中的$\tfrac12$换成$q$。对$Lh \le \tfrac12$，它给出$q < 0.55$。算法返回时，$y$到第五步不动点的加权距离不超过$\tau$。该不动点就是微分方程的梯形法，其误差为$h^2$阶。

```go file=examples/N3/picard/picard.go region=step
z := make([][]float64, m+1)
z[0] = append([]float64(nil), y0...)
prev := f(t[0], y[0])
delta := 0.0
for i := 1; i <= m; i++ {
    cur := f(t[i], y[i])
    z[i] = make([]float64, len(y0))
    for c := range y0 {
        z[i][c] = z[i-1][c] + h/2*(prev[c]+cur[c])
        w := math.Exp(-k * (t[i] - a))
        delta = math.Max(delta, w*math.Abs(z[i][c]-y[i][c]))
    }
    prev = cur
}
y = z
```

对$y' = y$在$[0, 1]$上取$m = 1000$、$\tau = 10^{-10}$，程序经 13 步停止，其在$1$处的值与$e$相差$2.3 \times 10^{-7}$。

::: check chk:cmap-picard
1. 在$y$中找出$f(t, y) = t \sin y + \cos t$在$[0, 2] \times \mathbb{R}$上的利普希茨常数。$y' = f(t, y)$、$y(0) = 0$在$[0, 2]$上有解吗？
2. 对于$f(t, y) = y$在$[0, 3]$上，$\Phi$是最大范数下的压缩映射吗？对于$\lVert \cdot \rVert_2$呢？
3. 求$\lVert y \rVert_1$在$y(t) = e^t$上的值，以及在$[0, 1]$上的值，求$y(t) = t$在$[0, 2]$上的值。
:::
