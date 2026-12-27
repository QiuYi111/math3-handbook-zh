---
title: 用截断来计算
---

计算机通过矩阵来“看”算子。对$[0, 1]$上的导数，自然的矩阵是网格上的差商，其特征值容易求出。本节说明这些特征值能告诉我们@prop:ubd-spectrum-examples的谱的什么信息，以及它们在哪些地方会误导我们。

## 差分矩阵

设$N \ge 1$，设$x_j = j / N$，并设向量$u = (u_1, \dots, u_N)$在$x_1, \dots, x_N$处取这些值。对$\alpha \in \mathbb{C}$，设$D_\alpha$为$N \times N$矩阵：
$$ (D_\alpha u)_j = N (u_j - u_{j-1}) , \qquad j = 1, \dots, N , \qquad u_0 = \alpha u_N . $$ {#eq:ubd-difference}
这是带有条件$u(0) = \alpha u(1)$的导数。当$\alpha = 0$时，它是算子$A_0$；当$\alpha = 1$时，它是$A_{per}$。矩阵$D_0$的对角线上是$N$，其下方是$-N$；而$D_\alpha$在角落$(1, N)$处多一个元素$-N \alpha$。

::: proposition prop:ubd-difference-eigenvalues (差分矩阵的特征值)
1. $D_0$只有一个特征值$N$，对应的特征向量只有$e_N$（可相差常数倍）。$D_0 - N$是幂零的：$(D_0 - N)^N = 0 \ne (D_0 - N)^{N-1}$。
2. 对$\alpha \ne 0$，设$r$为$\alpha$的一个$N$次根，并设$\omega = e^{2 \pi i / N}$。$D_\alpha$的特征值为
$$ \lambda_k = N (1 - r \omega^k) , \qquad k = 0, \dots, N - 1 , $$ {#eq:ubd-difference-eigenvalues}
对应的特征向量为$v_j = (r \omega^k)^{-j}$。
:::

::: proof
1. $D_0 - N = -N S$，其中$S$是平移$S e_j = e_{j+1}$，$S e_N = 0$。所以$(D_0 - N)^m = (-N)^m S^m$，它对$m = N$是$0$，对$m = N - 1$则不是。$S$的核由$e_N$张成。
2. 设$q = r \omega^k$，所以$q^N = \alpha$，且对$j = 0, \dots, N$有$v_j = q^{-j}$。则$v_0 = 1 = \alpha q^{-N} = \alpha v_N$，所以$v$满足边界条件，而且$N (v_j - v_{j-1}) = N (1 - q) v_j$。这$N$个数$q$互不相同，所以它们是$N \times N$矩阵的$N$个特征值。
:::

当$\alpha$很小时，这两种情形看似相同，其实并非如此。对$D_1$，@eq:ubd-difference-eigenvalues给出$\lambda_k = N (1 - e^{2 \pi i k / N})$，即圆周上的点，该圆的半径为$N$，中心为$N$；泰勒展开给出
$$ \lambda_k = -2 \pi i k + \frac{2 \pi^2 k^2}{N} + O\Big( \frac{k^3}{N^2} \Big) . $$ {#eq:ubd-periodic-error}
所以对固定的$k$，特征值趋近于$-2 \pi i k$；用$N - k$代替$k$时，也趋近于$2 \pi i k$：这就是$A_{per}$的谱$2 \pi i \mathbb{Z}$。对$D_0$，唯一特征值是$N$，它趋于无穷，这与$A_0$的空谱一致。

::: algorithm alg:ubd-difference-spectrum (差分矩阵的特征值)
1. 输入：大小$N$和数$\alpha$
2. 设$r = \alpha^{1/N}$为主根，以$r = 0$表示$\alpha = 0$
3. 对$k = 0, \dots, N - 1$：设$\omega_k = e^{2 \pi i k / N}$和$\lambda_k = N (1 - r \omega_k)$
4. 返回$\lambda_0, \dots, \lambda_{N-1}$
:::

```go file=examples/N12/unbounded/unbounded.go region=spectrum
r := cmplx.Pow(alpha, complex(1/float64(n), 0))
for k := 0; k < n; k++ {
    w := cmplx.Rect(1, 2*math.Pi*float64(k)/float64(n))
    eig[k] = complex(float64(n), 0) * (1 - r*w)
}
```

检验程序将差分矩阵与这些公式对照，并针对$N = 64, 512$和$k \le 3$检验@eq:ubd-periodic-error至$1\%$。@fig:ubd-truncation展示$N = 8, 16, 32$的两个谱。

::: figure fig:ubd-truncation {fig=n12-ubd-truncation width=0.9}
$D_1$的特征值（圆点）和$D_0$的特征值（方块），对应$N = 8, 16, 32$。其中$D_1$的特征值位于半径为$N$、中心为$N$的圆上，靠近$0$的特征值趋近于点$2 \pi i k$（十字）。$D_0$的特征值$N$位于圆心，该点也是$N / 2$的圆上的一个点。
:::

## 矩阵的预解式

$D_0$的特征值$N$不能说明$A_0$的情况；预解式则可以。$D_0$的逆等于$\frac1N$乘以由1组成的下三角矩阵，这是Volterra算子的黎曼和，所以当$z$远离$N$时，$(z - D_0)^{-1}$应当逼近$A_0$的预解式@eq:ubd-volterra-resolvent。它的范数是最大奇异值，即$R^* R$的最大特征值的平方根，可用幂法求出。每一步求解两个三角方程组：$R = (z - D_0)^{-1}$用前向代入，$R^*$用后向代入，代价为$O(N)$。

::: algorithm alg:ubd-resolvent-norm (离散预解式的范数)
1. 输入：大小$N$、点$z \ne N$和步数$m$
2. 设 $x = (1, \dots, 1)/\sqrt N$
3. 重复$m$次：前向求解$(z - D_0) y = x$；后向求解$(z - D_0)^* w = y$；设$s = \lVert y \rVert$和$x = w / \lVert w \rVert$
4. 返回$s$，即$\lVert (z - D_0)^{-1} \rVert$的估计值
:::

```go file=examples/N12/unbounded/unbounded.go region=resolvent
for it := 0; it < iters; it++ {
    y := solve(z, x)        // y = R x
    w := solveAdjoint(z, y) // w = R^* R x
    s = norm(y)             // |R x| for the unit vector x
    nw := complex(norm(w), 0)
    for j := range x {
        x[j] = w[j] / nw
    }
}
```

在$z = 0$处，范数为$1 / (2 N \sin \frac{\pi}{4N + 2})$，算法将其返回到$10^{-9}$的精度。它趋于$2/\pi$，即Volterra算子的范数；对$N = 1024$，其值为$0.636931$。$N = 4096$表明，当$\operatorname{Re} z$从$-1$取到$3$时，输出与@fig:ubd-resolvent的连续预解式的范数相差不超过$0.5\%$，在实轴上以及实轴外都是如此。

::: pitfall
非正规矩阵的特征值是不稳定的。把$D_0$的角落元素从$0$改为$-N \alpha$，其中$\alpha = 10^{-16}$，低于双精度浮点的舍入误差。由@eq:ubd-difference-eigenvalues，特征值$N$分裂成$N$个特征值，它们与$N$的距离为$N |\alpha|^{1/N}$；对$N = 32$，约为$10.1$。所以数值特征值程序可能对$D_0$返回这类点。矩阵变化$E$使$R(z)$至多改变约$\lVert R(z) \rVert^2 \lVert E \rVert$，当$\lVert R(z) \rVert$适中时这个量很小。应当相信预解式，而不是特征值。
:::

::: check chk:ubd-computing
1. 为何每一个$N \times N$矩阵必有特征值，而$A_0$没有？
2. 对$N = 4$和$\alpha = 1$，计算@eq:ubd-difference-eigenvalues的$\lambda_k$。
3. 当$\alpha = e$时，$D_\alpha$的特征值在哪里？当$N \to \infty$时它们趋于什么？
:::
