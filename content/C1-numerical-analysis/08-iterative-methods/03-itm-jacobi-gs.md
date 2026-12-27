---
title: 雅可比法与高斯-赛德尔法
---

看模型问题的一个方程，在网格点$(i, j)$：
$$ 4 u_{ij} - u_{i - 1, j} - u_{i + 1, j} - u_{i, j - 1} - u_{i, j + 1} = h^{2} f_{ij} . $$
最简单的方法是针对每个方程单独求解其自身的未知数，将当前的猜测值代入邻近项。第二种方法是在新值一旦确定后立即使用它。

## 雅可比迭代法

记$A = D - L - U$，其中$D$是$A$的对角线部分，$-L$是对角线以下的部分，$-U$是对角线以上的部分。对于模型问题，$D = (4/h^{2}) I$，而$L$和$U$中的元素都是$1/h^{2}$，分别把每个点与按行排序时位于它前面和后面的邻点连接起来。

::: definition def:itm-jacobi (雅可比迭代法)
设$A$的对角线非零。**雅可比迭代**是分裂$M = D$、$N = L + U$的迭代：
$$ x_{k + 1} = D^{-1} \bigl( (L + U) x_k + b \bigr) , \qquad (x_{k + 1})_i = \frac{1}{a_{ii}} \Bigl( b_i - \sum_{j \ne i} a_{ij} (x_k)_j \Bigr) . $$ {#eq:itm-jacobi}
其迭代矩阵为 $G_J = D^{-1}(L + U) = I - D^{-1} A$。
:::

::: lean def:itm-jacobi
:::

每个新项仅使用旧向量，因此所有项可以同时计算。对于模型问题，新值是四个旧邻居的平均值加上$h^{2} f_{ij}/4$：

```go file=examples/C1/iterative/iterative.go region=jacobi
for i := 0; i < m; i++ {
    for j := 0; j < m; j++ {
        k := i*m + j
        s := h2 * b[k]
        if i > 0 {
            s += old[k-m]
        }
        if i < m-1 {
            s += old[k+m]
        }
        if j > 0 {
            s += old[k-1]
        }
        if j < m-1 {
            s += old[k+1]
        }
        x[k] = s / 4 // all four neighbours from the previous step
    }
}
```

例：对于
$$ A = \begin{pmatrix} 4 & -1 & 0 \\ -1 & 4 & -1 \\ 0 & -1 & 4 \end{pmatrix} , \qquad b = \begin{pmatrix} 3 \\ 2 \\ 3 \end{pmatrix} , \qquad x_0 = 0 , $$
解是 $(1, 1, 1)$。雅可比给出 $x_1 = (0.75, 0.5, 0.75)$，然后是 $x_2 = (0.875, 0.875, 0.875)$，然后是 $x_3 = (0.96875, 0.9375, 0.96875)$。误差每步大约缩小 $\rho(G_J) = \sqrt{2}/4 \approx 0.35$ 倍。

反例：矩阵 $\begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$是可逆的，但雅可比迭代对其未定义，因为 $D = 0$不可逆。先交换两行。

雅可比法在什么情况下收敛？一个简单的情况是第7章中的对角占优矩阵（@def:dls-diagonally-dominant）。

::: theorem thm:itm-jacobi-dominant (雅可比法对对角占优矩阵收敛。)
若$A$按行严格对角占优，则$\lVert G_J \rVert_\infty < 1$，雅可比迭代法对任意初值均收敛，收敛速度为$\lVert e_k \rVert_\infty \le \lVert G_J \rVert_\infty^{k} \lVert e_0 \rVert_\infty$。
:::

::: proof
$G_J = I - D^{-1} A$的对角线元素为$0$，非对角线元素为$-a_{ij}/a_{ii}$。$\infty$范数是各行绝对值之和的最大值（@prop:man-norm-formulas）。
$$ \lVert G_J \rVert_\infty = \max_i \sum_{j \ne i} \frac{\lvert a_{ij} \rvert}{\lvert a_{ii} \rvert} < 1 , $$
由严格对角占优可知，$\lVert e_k \rVert_\infty = \lVert G_J^{k} e_0 \rVert_\infty \le \lVert G_J \rVert_\infty^{k} \lVert e_0 \rVert_\infty$。
:::

::: lean thm:itm-jacobi-dominant
:::

::: pitfall pit:itm-weak-dominance
模型问题并不严格对角占优。在有四个内部邻居的点上，$\lvert a_{ii} \rvert = 4/h^{2}$等于其余各项之和，定理只能给出$\lVert G_J \rVert_\infty = 1$。雅可比迭代法在模型问题上确实收敛，但需要借助特征值才能看出这一点。正定矩阵一般也无济于事：雅可比迭代法在对称正定矩阵上可能发散（@exr:itm-jacobi-spd-diverges）。
:::

## 高斯-赛德尔迭代法

雅可比每一轮迭代都会丢掉已有信息。当迭代计算到未知数$x_i$时，它已经算出了$x_1, \dots, x_{i - 1}$的新值，却仍使用旧值。

::: definition def:itm-gauss-seidel (高斯-赛德尔迭代法)
设$A$的对角线非零。**高斯-赛德尔迭代**是分裂$M = D - L$、$N = U$的迭代：
$$ (x_{k + 1})_i = \frac{1}{a_{ii}} \Bigl( b_i - \sum_{j < i} a_{ij} (x_{k + 1})_j - \sum_{j > i} a_{ij} (x_k)_j \Bigr) , \qquad i = 1, \dots, n . $$ {#eq:itm-gauss-seidel}
其迭代矩阵为 $G_{GS} = (D - L)^{-1} U$。
:::

::: lean def:itm-gauss-seidel
:::

写成矩阵形式为$(D - L) x_{k + 1} = U x_k + b$，这是一个下三角方程组。实际应用中，我们直接在$x$的位置上覆盖数据，只需一个向量。结果与未知数的排列顺序有关。下一节的Go代码中，取$\omega = 1$时就是按行顺序的高斯-赛德尔迭代法。

例：在上述$3 \times 3$系统中，高斯-赛德尔法得到$x_1 = (0.75, 0.6875, 0.921875)$和$x_2 = (0.921875, 0.9609375, 0.990234375)$。两步迭代后的误差约为$0.08$，而雅可比法的误差为$0.125$。

反例：高斯-赛德尔法不是对称方法。对于对称的$A$，其$M = D - L$不是对称的，按相反顺序迭代会得到不同的结果。先正向迭代一遍、再反向迭代一遍，就是[对称高斯-赛德尔]{.idx}方法。

::: proposition prop:itm-gauss-seidel-spd (高斯-赛德尔法对正定矩阵收敛。) {lean="none: the proof needs the energy norm of a positive definite matrix and the spectral radius of a matrix, and it is long"}
如果$A$是实对称正定矩阵，则$\rho(G_{GS}) < 1$，且高斯-赛德尔迭代法对任意初值都收敛。
:::

::: proof
由于$A$是对称的，所以$U = L^{\mathsf T}$。对角元素$a_{ii} = e_i^{\mathsf T} A e_i$为正数。设$\lambda$是$G_{GS} = (D - L)^{-1} L^{\mathsf T}$的一个特征值，对应的复特征向量为$v \ne 0$。于是$L^{\mathsf T} v = \lambda (D - L) v$。在左边乘$v^{*}$，并记
$$ \delta = v^{*} D v > 0 , \qquad \alpha = v^{*} L v = a + \mathrm{i} c . $$
由于$L$是实数，所以$v^{*} L^{\mathsf T} v = \overline{v^{*} L v} = \bar{\alpha}$，因此$\bar{\alpha} = \lambda (\delta - \alpha)$。另外，
$$ v^{*} A v = v^{*} (D - L - L^{\mathsf T}) v = \delta - \alpha - \bar{\alpha} = \delta - 2a > 0 , $$
因为$A$是正定的。特别地，$\delta - a > a$，且$\delta - \alpha \ne 0$，因为若$\delta - \alpha = 0$，就会得到$a = \delta$和$\delta - 2a = -\delta < 0$。所以$\lambda = \bar{\alpha} / (\delta - \alpha)$，并且
$$ \lvert \lambda \rvert^{2} = \frac{a^{2} + c^{2}}{(\delta - a)^{2} + c^{2}} . $$
分子小于分母，当且仅当$a^{2} < (\delta - a)^{2}$，即$\delta(\delta - 2a) > 0$。两个因式都为正，所以$\lvert \lambda \rvert < 1$。
:::

## 模型问题上的收敛速度

对于模型问题，我们可以利用按行顺序的一个性质，精确求出这两个谱半径。给点$(i, j)$赋予[层级]{.idx}$s = i + j$。在顺序中排在$(i, j)$之前的邻居，即$(i - 1, j)$或$(i, j - 1)$，其层级为$s - 1$；排在它之后的邻居，层级为$s + 1$。因此，$L$把每一层连到它的下一层，$U$把每一层连到它的上一层。

::: proposition prop:itm-model-rates (模型问题上的雅可比法与高斯-赛德尔法) {lean="none: the proof needs all the eigenvalues of the model problem, and this library has only some of them"}
对于$h = 1/(m + 1)$的模型问题，按行顺序，
$$ \rho(G_J) = \cos \pi h , \qquad \rho(G_{GS}) = \cos^{2} \pi h . $$
更精确地说，$G_{GS}$的每一个非零特征值都是$G_J$的一个特征值的平方。
:::

::: proof
雅可比法：$G_J = I - \frac{h^{2}}{4} A_2$的特征向量是$v_{kl}$，也就是@prop:itm-laplacian-eigen的特征向量，其特征值为
$$ 1 - \sin^{2} \frac{k\pi h}{2} - \sin^{2} \frac{l\pi h}{2} = \frac{\cos k\pi h + \cos l\pi h}{2} , $$
由$2 \sin^{2} t = 1 - \cos 2t$可知，最大绝对值出现在$k = l = 1$和$k = l = m$处，为$\cos \pi h$，因为$\cos m\pi h = -\cos \pi h$。

高斯-赛德尔法：令$B_L = D^{-1} L$、$B_U = D^{-1} U$，于是$G_J = B_L + B_U$。对一个数$t \ne 0$，令$S_t$为对角矩阵，它在第$s$层的点处的对角元素为$t^{s}$。矩阵$S_t^{-1} B_L S_t$的$(p, q)$元素是$t^{-s_p} (B_L)_{pq} t^{s_q}$。只有当$s_q = s_p - 1$时它才不为零，此时它等于$t^{-1} (B_L)_{pq}$。同理，$S_t^{-1} B_U S_t = t B_U$，所以
$$ S_t^{-1} (B_L + B_U) S_t = t^{-1} B_L + t B_U . $$
因此，对于每一个$t \ne 0$，$t^{-1} B_L + t B_U$与$G_J$具有相同的特征值。

现在令 $\lambda \ne 0$，选取 $t$ 使得 $t^{2} = \lambda$。由于 $\lambda I - G_{GS} = (D - L)^{-1} \bigl( \lambda (D - L) - U \bigr)$，数 $\lambda$ 是 $G_{GS}$ 的特征值，当且仅当 $\lambda I - \lambda B_L - B_U$ 奇异。上式中将 $t^{-1}$ 替换为 $t$ 可得
$$ \lambda B_L + B_U = t \, (t B_L + t^{-1} B_U) = t \, S_{1/t}^{-1} G_J S_{1/t} , $$
所以$\lambda I - \lambda B_L - B_U$与$t (t I - G_J)$相似。因此，$\lambda \ne 0$是$G_{GS}$的特征值，当且仅当$t$是$G_J$的特征值。取$t = -1$，该公式表明$-G_J$与$G_J$相似，所以$G_J$的特征值成对出现，为$\pm \mu$，平方根取哪一个都一样。因此$G_{GS}$的非零特征值就是这些数$\mu^{2}$，其中最大的是$\cos^{2} \pi h$。
:::

具有这种层次性质的矩阵称为[一致有序]{.idx}。红黑序——先给所有$i + j$为偶数的点编号——也是一致有序的，上述结果对它同样成立。

当$h$较小时，$\cos \pi h \approx 1 - \frac{\pi^{2} h^{2}}{2}$，$\cos^{2} \pi h \approx 1 - \pi^{2} h^{2}$。一个高斯-赛德尔步相当于两个雅可比步。由@eq:itm-steps可知，要得到八位准确数字，大约需要$3.7/h^{2}$个雅可比步。当$m = 16$时，$h = 1/17$，公式给出1,073步；Go代码用了1,064个雅可比步和533个高斯-赛德尔步，把残差缩小到原来的$10^{8}$。

为什么这些方法收敛得慢？@fig:itm-smoothing展示了一维问题上的雅可比法，其中$G_J = I - \frac{h^{2}}{2} A_1$把模式$\sin k\pi x$乘以$\cos k\pi h$。快速振荡几步之后就消失了。误差的平滑部分，即$k = 1$对应的部分，其因子为$\cos \pi h \approx 1 - \pi^{2} h^{2}/2$，几乎不变。

::: figure fig:itm-smoothing {fig=c1-itm-smoothing width=0.95}
一维模型问题上的雅可比迭代，取$m = 63$、$b = 0$，此时$x_k$是误差。初始值是$\sin \pi x + 0.5 \sin 10\pi x + 0.4 \sin 25\pi x$；灰色曲线是$\sin \pi x$。经过5步，模式$k = 25$的因子为$\cos^{5}(25\pi/64) < 0.01$；经过50步，模式$k = 10$也消失了，但平滑模式仍保留原来大小的$\cos^{50}(\pi/64) > 0.94$。
:::

一种能够快速消除误差粗糙部分的方法称为[平滑器]{.idx}。[多网格]{.idx}方法在较粗的网格上修正剩余的平滑误差，因为在粗网格上这些误差看起来是粗糙的。

::: pitfall pit:itm-jacobi-high-modes
雅可比法不能抑制所有粗糙模式。在@fig:itm-smoothing中，$k$接近$m$的模式，其因子为$\cos k\pi h \approx -1$，每步都变号，但大小不变。要用作平滑器，就采用[阻尼雅可比]{.idx}方法$x_{k + 1} = x_k + \frac{2}{3} D^{-1}(b - A x_k)$，对所有$k > m/2$，其因子$1 - \frac{2}{3}(1 - \cos k\pi h)$都落在$[-\frac{1}{3}, \frac{1}{3}]$内。
:::

::: check chk:itm-jacobi-gs
1. 对$\begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix} x = \begin{pmatrix} 3 \\ 3 \end{pmatrix}$从$x_0 = 0$进行一步雅可比迭代和一步高斯-赛德尔迭代。
2. 为什么按行顺序的高斯-赛德尔迭代不能并行，而雅可比迭代可以并行？
3. 对于$h = 1/101$的模型问题，大约需要多少个高斯-赛德尔步才能得到八位准确数字？
:::
