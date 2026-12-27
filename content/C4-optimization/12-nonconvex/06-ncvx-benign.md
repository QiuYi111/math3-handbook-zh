---
title: 性质良好的非凸问题
---

@sec:ncvx-escape的定理找到二阶驻点。对某些非凸问题这已足够，因为每个二阶驻点都是全局极小值点。本节给出这个性质的名称，并对主特征向量证明它成立，这是最古老的例子。

## 性质良好的函数

::: definition def:ncvx-benign (性质良好的函数)
$C^2$类函数$f \colon \mathbb{R}^n \to \mathbb{R}$称为**性质良好的函数**，如果$f$的每个局部极小值点都是全局极小值点，且$f$的其他所有临界点都是严格鞍点。
:::

::: lean def:ncvx-benign
:::

对于性质良好且临界点孤立的函数，@thm:ncvx-saddle-measure-zero指出，从随机起点出发的梯度下降法如果收敛，则以概率$1$收敛到全局极小值点。函数@eq:ncvx-saddle是性质良好的。每个有极小值点的$C^2$类凸函数也是性质良好的，因为它的所有临界点都是全局极小值点。函数$x^4 - x^2$是性质良好的，因为$f''(0) = -2$使其局部极大值点$0$成为@def:ncvx-strict-saddle意义下的严格鞍点。函数$x^3$不是，因为它的临界点$0$既不是极小值点，也不是严格鞍点。

## 主特征向量

设$A$为对称的$n \times n$矩阵。单位球面$S^{n-1} = \{ x : \lVert x \rVert = 1 \}$上的雷利商为$R(x) = x^{\mathsf T} A x$。由@thm:rayleigh，其最大值是最大特征值，在某单位特征向量处取得。球面不是凸的，但这个问题是性质良好的。

球面上的点$x$是$R$在球面上的临界点，是指沿球面上过$x$的每条曲线，$R$的导数在$x$处都等于$0$。$x$处的切向量是满足$\langle d, x \rangle = 0$的$d$，沿$d$的导数为$\langle 2Ax, d \rangle$。所以$x$是临界点，当且仅当$2Ax$是$x$的倍数，也就是当且仅当$x$是特征向量。$2Ax$在球面上的切向部分，
$$ \nabla_S R(x) = 2 \big( Ax - R(x) x \big) , $$ {#eq:ncvx-sphere-gradient}
就是$R$在球面上的梯度。我们沿大圆检验二阶条件：如果过$x$的大圆中有一条使$R$在$x$处沿该大圆的二阶导数为正，则临界点$x$是最大化问题的严格鞍点。

::: theorem thm:ncvx-rayleigh-landscape (雷利商是性质良好的) {lean="none: the critical points on the sphere need Lagrange multipliers and the spectral theorem in a form that is long to use"}
设$A$为对称矩阵，特征值互不相同，为$\lambda_1 > \lambda_2 > \dots > \lambda_n$，单位特征向量为$v_1, \dots, v_n$。在单位球面上：

1. $R(x) = x^{\mathsf T} A x$的临界点是$2n$个点$\pm v_i$；
2. 点$\pm v_1$是全局极大值点，点$\pm v_n$是全局极小值点；
3. 当$i > 1$时，沿大圆$\cos \theta \, v_i + \sin \theta \, v_1$，$R$在$\theta = 0$处的二阶导数为$2(\lambda_1 - \lambda_i) > 0$，所以$\pm v_i$是最大化问题的严格鞍点，不是局部极大值点。

所以$R$在球面上的每个局部极大值点都是全局极大值点。
:::

下面是证明的思路，@exr:ncvx-rayleigh-landscape-proof要求写出细节。

1. 由@eq:ncvx-sphere-gradient，临界点是单位特征向量。特征值互不相同，所以每个特征空间是一条直线，它与球面交于两点。
2. 第2部分由@thm:rayleigh给出。
3. 设$u$是满足$u \perp v_i$的单位向量，令$\gamma(\theta) = \cos \theta \, v_i + \sin \theta \, u$。因为$v_i^{\mathsf T} A u = \lambda_i v_i^{\mathsf T} u = 0$，
$$ R(\gamma(\theta)) = \lambda_i \cos^2 \theta + (u^{\mathsf T} A u) \sin^2 \theta = \lambda_i + (u^{\mathsf T} A u - \lambda_i) \sin^2 \theta . $$
在$0$处的二阶导数是$2(u^{\mathsf T} A u - \lambda_i)$。取$u = v_1$时，它就是$2(\lambda_1 - \lambda_i)$。

用$u = v_n$做同样的计算可知，当$i < n$时$\pm v_i$不是局部极小值点。对$R$的最小化，$v_1$和$v_n$的角色互换，这个问题也是性质良好的。@fig:ncvx-rayleigh画出$n = 3$的情况。

::: figure fig:ncvx-rayleigh {fig=c4-ncvx-rayleigh width=1}
矩阵$A$在单位球面上的雷利商，从相对的两侧观察。矩阵的三行是$(2, 1, 0)$、$(1, 3, 1)$和$(0, 1, 4)$。特征值为$3 + \sqrt3$、$3$和$3 - \sqrt3$。等值线是围绕极大值点$\pm v_1$和极小值点$\pm v_3$的闭曲线。等值线$R = 3$由两条大圆组成，相交于鞍点$\pm v_2$。
:::

## 幂法即梯度上升

球面上的投影梯度上升沿@eq:ncvx-sphere-gradient走一步$t$，再回到球面：$x \leftarrow y/\lVert y \rVert$，其中$y = x + 2t(Ax - R(x)x)$。设$R(x) > 0$，取步长$t = 1/(2R(x))$。则$y = Ax/R(x)$，这一步就是幂法$x \leftarrow Ax/\lVert Ax \rVert$。

::: algorithm alg:ncvx-power (幂法) {lean="none: the routine works with floating point numbers and a tolerance, and Mathlib has no specification for its output"}
输入：对称矩阵$A$、起点$x_0 \ne 0$和容差$\varepsilon > 0$。
1. 设 $x = x_0/\lVert x_0 \rVert$
2. 重复：
3. | 计算$y = Ax$和$R = x^{\mathsf T} y$
4. | 若 $\lVert y - R x \rVert \le \varepsilon$，返回 $R$ 和 $x$
5. | 令$x = y/\lVert y \rVert$
:::

第4行的检验是梯度@eq:ncvx-sphere-gradient范数的一半。函数`Power`执行第3到第5行：

```go file=examples/C4/nonconvex/nonconvex.go region=power
y := mul(A, x)
r := proximal.Dot(x, y)
res := 0.0
for i := range y {
    res += (y[i] - r*x[i]) * (y[i] - r*x[i])
}
if math.Sqrt(res) <= tol {
    return r, x, k
}
x = unit(y)
```

对于@fig:ncvx-rayleigh中的矩阵，主特征向量是$(1, 1 + \sqrt3, 2 + \sqrt3)$的方向。从$x_0 = (1, 0, 0)$出发，取$\varepsilon = 10^{-12}$，幂法在$65$步后停止，得到$R = 4.732050807569$；取固定步长$t = 0.1$的梯度上升在$71$步后停止（`TestPower`）。两者与特征向量的误差都在$10^{-10}$以内。幂法每步把沿$v_i$的部分缩小为原来的$\lambda_i/\lambda_1$，此处最坏为$3/(3 + \sqrt3) \approx 0.634$。

鞍点有稳定流形。若起点满足$\langle x_0, v_1 \rangle = 0$，则一直保持$\langle x, v_1 \rangle = 0$；若还满足$\langle x_0, v_2 \rangle \ne 0$，幂法收敛到$\pm v_2$。这个集合在球面上测度为零，所以随机起点会避开它。

## 主成分分析

设$y_1, \dots, y_m \in \mathbb{R}^n$是均值为$\bar y$的数据，$S$是它们的样本协方差矩阵。第一主方向是使投影数据的方差$u^{\mathsf T} S u$最大的单位$u$。这就是@thm:ncvx-rayleigh-landscape中取$A = S$的问题。所以主成分分析是一个非凸问题，当$S$的特征值互不相同时性质良好，幂法从几乎任何起点都能求解它。

## 低秩分解

设$M$是$m \times n$矩阵，$r \ge 1$。把秩至多为$r$的矩阵写成$UV^{\mathsf T}$，其中$U$的大小是$m \times r$，$V$的大小是$n \times r$，并求极小值
$$ f(U, V) = \lVert U V^{\mathsf T} - M \rVert_F^2 . $$ {#eq:ncvx-factorization}
Eckart–Young–Mirsky 定理给出最小值：截断奇异值分解$M_r = \sum_{i \le r} \sigma_i u_i v_i^{\mathsf T}$。函数$f$不是凸函数，它的极小值点不孤立：对每个可逆的$r \times r$矩阵$G$，$(UG, VG^{-\mathsf T})$的值都相同。

::: proposition prop:ncvx-baldi-hornik (巴尔迪和霍尼克) {lean="none: Mathlib has no results on the landscape of matrix factorization, and the proof needs the singular value decomposition"}
设$M$的非零奇异值互不相同，且$r$不超过$M$的秩。则@eq:ncvx-factorization的每个局部极小值点$(U, V)$都是全局极小值点，且满足$UV^{\mathsf T} = M_r$。在其他所有临界点处，有$UV^{\mathsf T} = \sum_{i \in I} \sigma_i u_i v_i^{\mathsf T}$，其中$I$是至多含$r$个指标、且不含$\{1, \dots, r\}$中元素的集合，这样的点是鞍点。
:::

P. Baldi 和 K. Hornik 在1989年证明了这个结果，针对一个有$r$个线性单元的单隐层神经网络，用最小二乘训练，并在非退化条件下成立 [@baldi1989]。该网络把输入$z$映射为$UV^{\mathsf T} z$。当输入的样本协方差是单位矩阵时，它的误差为@eq:ncvx-factorization，差一个常数，其中$M$是输出与输入的互协方差。情形$m = n = r = 1$显示了其结构。函数$f(u, v) = (uv - 1)^2$的梯度为$2(uv - 1)(v, u)$，所以它的临界点是双曲线$uv = 1$（全是全局极小值点）和原点。在原点处的 Hessian 的两行是$(0, -2)$和$(-2, 0)$，特征值为$2$和$-2$，所以原点是严格鞍点。在直线$u = -v$上，梯度沿该直线指向原点（对小步长而言），这条直线是稳定流形。@fig:ncvx-factorization显示了这些路径。

::: figure fig:ncvx-factorization {fig=c4-ncvx-factorization width=0.8}
函数$f(u, v) = (uv - 1)^2$在正方形$[-2.2, 2.2]^2$内。粗线双曲线$uv = 1$是全局极小值点的集合。细线是$k = -2$、$-0.75$、$0.25$、$2$、$3.5$的等值线$uv = k$，坐标轴是通过原点严格鞍点的等值线$f = 1$的一部分。从正方形$[-2, 2]^2$中十二个随机起点出发、步长为$0.05$的梯度下降路径（随机种子为$7$），都终止于双曲线。只有位于直线$u = -v$上的起点会到达鞍点。
:::

## 其他良性的题目

信号处理与统计中的许多问题，在数据随机且充足时，以高概率是良性的。在相位恢复中，要从$m$个测量值的平方模$\lvert a_j^* x \rvert^2$中恢复一个向量$x \in \mathbb{C}^n$。Sun、Qu 和 Wright 在2018年证明，当$a_j$为复高斯向量、$m$的规模为$n \log^3 n$时，最小二乘函数以高概率是良性的，其全局极小点为$x e^{i\phi}$[@sun2018]。Ge、Lee 和 Ma 在2016年证明，在关于矩阵和样本量的条件[@ge2016]下，因式分解形式的矩阵补全没有坏的局部极小点。具有非线性单元的神经网络损失函数通常存在坏的局部极小点，而梯度方法为何能有效训练大型网络，仍是一个未解的问题。

::: check chk:ncvx-benign
设$A = \operatorname{diag}(3, 2, 1)$。求$R$在单位球面上的临界点，以及$R$在$v_2 = (0, 1, 0)$处沿指向$v_1$和指向$v_3$的大圆方向的二阶导数。从$x_0 = (1, 1, 1)/\sqrt3$开始运行一步幂法。沿$v_2$的部分相对于沿$v_1$的部分缩小多少倍？
:::
