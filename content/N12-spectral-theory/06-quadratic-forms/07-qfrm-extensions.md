---
title: 其他拓展
---

表达式相同、定义域更大的闭形式给出其他自伴扩张（@fig:qfrm-extensions）。

::: example ex:qfrm-interval-forms (一个表达式的三种形式)
在$L^2(0, 1)$中考虑三个表达式为$\int_0^1 |u'|^2$的形式。

1. *狄利克雷。* $q_D(u) = \int_0^1 |u'|^2$定义在$H_0^1(0, 1)$上。由@ex:qfrm-friedrichs-interval，其算子为$A_D$。
2. *诺伊曼。* $q_N(u) = \int_0^1 |u'|^2$定义在$H^1(0, 1)$上。形式范数就是闭算子$-i \frac{d}{dx}$在$H^1(0, 1)$上的图范数，所以$q_N$是闭的。若对所有$u \in H^1(0, 1)$有$q_N(u, v) = \langle u, f \rangle$，则由$u \in C_c^\infty(0, 1)$得$-v'' = f$，从而$v \in H^2(0, 1)$（@lem:sadj-weak-derivative）；对一般$u$的部分推导得出$\overline{u(1)} v'(1) - \overline{u(0)} v'(0) = 0$：@sec:sadj-extensions的诺伊曼算子，自然边界条件为$v'(0) = v'(1) = 0$。
3. *罗宾。* $q_h(u) = \int_0^1 |u'|^2 + h \big( |u(0)|^2 + |u(1)|^2 \big)$定义在$H^1(0, 1)$上，其中$h$为实数。由@eq:ubd-ftc，对$x \le \delta \le 1$有$|u(0)| \le |u(x)| + \delta^{1/2} \lVert u' \rVert$，在$x \in [0, \delta]$上取平均得$|u(0)|^2 \le 2\delta \lVert u' \rVert^2 + \frac{2}{\delta} \lVert u \rVert^2$。取$2\delta = \varepsilon$，
$$ |u(0)|^2 \le \varepsilon \lVert u' \rVert^2 + \frac{4}{\varepsilon} \lVert u \rVert^2 \qquad (0 < \varepsilon \le 2) , $$ {#eq:qfrm-trace-bound}
在$1$处同理。当$|h| \ge \frac18$和$q_h(u) \ge \frac12 \lVert u' \rVert^2 - 32 h^2 \lVert u \rVert^2$时取$\varepsilon = 1 / (4|h|)$，当$|h| < \frac18$和$q_h(u) \ge \frac12 \lVert u' \rVert^2 - 4|h| \lVert u \rVert^2$时取$\varepsilon = 2$；两种情形都有$q_h(u) \ge -(32 h^2 + 1) \lVert u \rVert^2$。所以$q_h$有下界，其形式范数与$H^1(0, 1)$的形式范数等价，并且是闭的。按第2项的推导，得到$\overline{u(1)} (v'(1) + h v(1)) - \overline{u(0)} (v'(0) - h v(0)) = 0$，即@sec:sadj-extensions的罗宾条件$v'(0) = h v(0)$和$v'(1) = -h v(1)$。

对于$h \ge 0$，形式是有序的：$q_D = q_h$在$H_0^1(0, 1)$上，$q_h \ge q_N$在$H^1(0, 1)$上。根据@thm:qfrm-representation的第一部分，$0 = \lambda_1(q_N) \le \lambda_1(q_h) \le \lambda_1(q_D) = \pi^2$和$\lambda_1(q_h)$随$h$增加。根据@alg:sadj-robin-eigenvalues，$\lambda_1(q_h)$对$h = 10$是$6.9047$，对$h = 100$是$9.4865$。
:::

::: figure fig:qfrm-extensions {fig=n12-qfrm-extensions width=0.95}
$-\frac{d^2}{dx^2}$在$C_c^\infty(0, 1)$上的自伴扩展的首特征函数，归一化于$L^2$。（a）狄利克雷函数$\sqrt 2 \sin \pi x$，对应于$h = 1$和$h = 10$的罗宾函数，以及奈曼常数$1$。（b）克雷因扩展：特征值$0$对应的两个特征函数为$1$和$\sqrt{12} (x - \frac12)$。
:::

在区域$R$上，罗宾型$\int_R |\nabla u|^2 + h \int_{\partial R} |u|^2 \, dS$在边界上光滑的函数上是可闭的：@eq:qfrm-trace-bound在每条平行于坐标轴的线段上，可由$\int_{\partial R} |u|^2$和$\varepsilon \lVert \nabla u \rVert^2 + C_\varepsilon \lVert u \rVert^2$控制。因此，取$\varepsilon |h| \le \frac12$时，形式范数等价于$H^1(R)$的范数$(\lVert \nabla u \rVert^2 + \lVert u \rVert^2)^{1/2}$。所以边界项可连续延拓到这些函数在$H^1(R)$中的闭包，延拓后的形式在该闭包上是闭的。若$\varphi_j$是$(0, a_j)$的罗宾特征函数，特征值为$\lambda_j$，则对$v(x) = \prod_j \varphi_j(x_j)$由分部积分得$q(u, v) = \langle u, (\lambda_1 + \cdots + \lambda_n) v \rangle$，再由@thm:qfrm-representation的第4部分知$v$也是特征函数。

## 最小的延拓

对非负自伴算子$B, C \ge 0$，若$Q(C) \subset Q(B)$，且对每个$u \in Q(C)$有$q_B(u) \le q_C(u)$，则记$B \le C$。这里$q_B$和$q_C$是闭形式。

::: theorem thm:qfrm-krein (克赖因延拓)
设$S$是稠定对称算子，且$S \ge c > 0$。存在$S$的自伴延拓$A_K \ge 0$，使得$S$的每个自伴延拓$B \ge 0$都满足$A_K \le B \le A_F$。其定义域是直和$D(A_K) = D(\bar S) + \ker S^*$，且$A_K (x + k) = \bar S x$。
:::

这个算子是$S$的**克赖因延拓** [@krein1947]；我们不证明这个定理。$S$的非负自伴延拓恰好是介于$A_K$与$A_F$之间的算子，并且$\ker A_K = \ker S^*$。

::: example ex:qfrm-krein-interval (区间上的克赖因延拓)
设$S = -\frac{d^2}{dx^2}$在$C_c^\infty(0, 1)$上，满足$S \ge \pi^2$。由@sec:sadj-extensions知，$D(\bar S)$是满足$u(0) = u'(0) = u(1) = u'(1) = 0$的$u \in H^2(0, 1)$的集合，且$\ker S^*$由$1$和$x$张成。具有$s \in D(\bar S)$的函数$s + a + b x$满足$u'(0) = u'(1) = b = u(1) - u(0)$，所以
$$ D(A_K) = \{ u \in H^2(0, 1) : u'(0) = u'(1) = u(1) - u(0) \} , $$
两侧在$H^2(0, 1)$中的余维数都是$2$。特征值$0$的特征函数是$1$和$x$。其他偶特征函数是$\cos 2\pi j (x - \frac12)$，特征值为$4\pi^2 j^2$；奇特征函数是$\sin k (x - \frac12)$，满足$\tan \frac k2 = \frac k2$，最小的是$k \approx 8.9868$。所以谱从$0, 0, 39.478, 80.763, 157.914$开始，而$A_F = A_D$的谱从$\pi^2$开始（@fig:qfrm-friedrichs）。
:::

## 计算罗宾特征值

用形式可以计算@alg:sadj-robin-eigenvalues的罗宾特征值，无需特征函数的表达式。在$[0, 1]$上连续、在每个$[x_{i-1}, x_i]$上线性（$x_i = i/N$）的函数属于$H^1(0, 1)$。以帽函数为基底，形式和内积对应的矩阵分别是刚度矩阵$K$和质量矩阵$M$。取$\ell = 1/N$时，
$$ K = \frac1\ell \operatorname{tridiag}(-1, 2, -1) + h (E_{00} + E_{NN}) , \qquad M = \frac\ell6 \operatorname{tridiag}(1, 4, 1) , $$
只是第一个矩阵的两个角元素是$1/\ell$，$M$的两个角元素是$\ell/3$；这里$E_{ii}$是矩阵单位。由第9章的里茨原理，$K x = \lambda M x$的特征值是罗宾特征值的上界。

::: algorithm alg:qfrm-robin (用有限元计算罗宾特征值)
1. 输入：参数$h$，区间数$N$，特征值序号$k$，容差$\tau$
2. 按上述方法组装$K$和$M$的对角元，规模为$N + 1$
3. 定义$\operatorname{count}(\sigma)$：对三对角矩阵$K - \sigma M$作$L D L^T$分解，其中$d_0 = a_0$，$d_i = a_i - b_{i-1}^2 / d_{i-1}$，返回$d_i < 0$的个数
4. 令$\mathrm{lo} = -32 h^2 - 1$，$\mathrm{hi} = 1$；将$\mathrm{hi}$加倍，直到$\operatorname{count}(\mathrm{hi}) \ge k$
5. 当$\mathrm{hi} - \mathrm{lo} > \tau$时：令$\sigma = (\mathrm{lo} + \mathrm{hi})/2$；若$\operatorname{count}(\sigma) \ge k$，则令$\mathrm{hi} = \sigma$，否则令$\mathrm{lo} = \sigma$
6. 返回$\mathrm{hi}$，它是第$k$个罗宾特征值的上界，误差不超过$\tau$
:::

由西尔维斯特惯性定律，$K - \sigma M$的负主元个数等于$K x = \lambda M x$中小于$\sigma$的特征值个数。由于帽函数属于$H^1(0, 1)$，这些特征值不小于该形式的下界$-32 h^2 - 1$。

```go file=examples/N12/forms/forms.go region=robinfem
lo, hi := -32*h*h-1, 1.0
for RobinCount(h, n, hi) < k {
    hi *= 2
}
for hi-lo > tol {
    s := (lo + hi) / 2
    if RobinCount(h, n, s) >= k {
        hi = s
    } else {
        lo = s
    }
}
return hi
```

对于$h = 10$，第一个特征值是$6.90468$，代码给出$6.92022$、$6.90856$、$6.90565$和$6.90492$对应$N = 16, 32, 64, 128$：误差每次$N$加倍时，下降因子接近$4$。

::: check chk:qfrm-extensions
1. 证明@ex:qfrm-krein-interval在$D(A_K)$上的克赖因形式为$\int_0^1 |u'|^2 - |u(1) - u(0)|^2$，且$\ge 0$。
2. 为什么诺伊曼条件不出现在$q_N$的形式定义域中，而狄利克雷条件却出现在$q_D$的形式定义域中？
:::
