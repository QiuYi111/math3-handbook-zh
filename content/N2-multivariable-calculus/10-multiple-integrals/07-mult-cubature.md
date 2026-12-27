---
title: 计算多重积分
---

富比尼定理把二重积分化为两个一元积分，但内层积分往往没有闭式公式，积分区域也可能不规整。这时我们就用数值计算。用$f$的某些值的加权和来近似多重积分的规则称为**求积规则**，就像一元情形中的规则称为求积公式一样。本节介绍两种：使用网格的乘积规则，以及使用随机点的蒙特卡洛方法。

## 乘法法则

取一个在$[0, 1]$上的求积法则，其节点为$t_1, \dots, t_m$，权重为$w_1, \dots, w_m$，使得$\int_0^1 g \approx \sum_j w_j g(t_j)$。复合中点法则用$k$个子区间，其节点为$t_j = (j - \frac12)/k$，权重为$w_j = 1/k$。带偶数个（$k$）子区间的 N1（@def:simpson-rule）中的复合辛普森法则，其节点为$t_j = j/k$（$j = 0, \dots, k$），权重为$1, 4, 2, 4, \dots, 2, 4, 1$乘以$1/(3k)$。按菲比尼定理，对每个变量依次应用该法则。在单位正方形上，
$$ \iint_{[0,1]^2} f \, dA = \int_0^1 \Big( \int_0^1 f(x, y) \, dy \Big) dx \approx \sum_{i=1}^m w_i \sum_{j=1}^m w_j f(t_i, t_j) . $$
在角为$\mathbf{a}$和$\mathbf{b}$的盒子上，我们先把$[0, 1]^n$映射到这个盒子上。

::: algorithm alg:cubature (盒子上的乘积法则)
1. 给定盒子$Q = [a_1, b_1] \times \dots \times [a_n, b_n]$上的$f$，以及$[0, 1]$上节点为$t_1, \dots, t_m$、权重为$w_1, \dots, w_m$的法则
2. 设 $s = 0$
3. 对每组索引$(j_1, \dots, j_n)$及满足$1 \le j_i \le m$的情况
4. | 对$i = 1, \dots, n$令$x_i = a_i + t_{j_i} (b_i - a_i)$
5. | 将$w_{j_1} \cdots w_{j_n} f(\mathbf{x})$加到$s$上
6. 返回 $v(Q) \, s$
:::

中点乘积法则是一种黎曼和，以各子盒子的中心为点，因此由@eq:mult-riemann-sum-error可知，它对每个连续函数都收敛于其积分。对光滑函数，它比用任意点构成的黎曼和好得多。

::: proposition prop:mult-midpoint-error (中点法则的误差) {lean="none: the statement uses partitions of a box, which this library has not defined yet"}
设 $f$ 在包含盒子 $Q$ 的开集上属于类 $C^2$，且其海森矩阵 (@def:hessian) 满足 $|\mathbf{v} \cdot H_f(\mathbf{x}) \mathbf{v}| \le M \lVert \mathbf{v} \rVert^2$ 对所有 $\mathbf{x}$ ∈ $Q$ 和所有 $\mathbf{v}$ 成立。设 $P$ 是将 $Q$ 分割为直径不超过 $d$ 的子盒子的划分，其中心为 $\mathbf{c}_R$。则
$$ \Big| \int_Q f - \sum_R f(\mathbf{c}_R) \, v(R) \Big| \le \frac{M d^2}{8} \, v(Q) . $$
:::

::: proof
固定中心为$\mathbf{c}$的子盒子$R$，并取点$\mathbf{x}$属于$R$。令$\varphi(t) = f(\mathbf{c} + t(\mathbf{x} - \mathbf{c}))$。由@thm:chain-rule-rn中的链式法则，应用两次，得$\varphi'(0) = \nabla f(\mathbf{c}) \cdot (\mathbf{x} - \mathbf{c})$和$\varphi''(t) = (\mathbf{x} - \mathbf{c}) \cdot H_f(\mathbf{c} + t(\mathbf{x} - \mathbf{c})) (\mathbf{x} - \mathbf{c})$。一元泰勒定理（@thm:taylor-lagrange）给出
$$ f(\mathbf{x}) = f(\mathbf{c}) + \nabla f(\mathbf{c}) \cdot (\mathbf{x} - \mathbf{c}) + r(\mathbf{x}) , \qquad |r(\mathbf{x})| \le \tfrac12 M \lVert \mathbf{x} - \mathbf{c} \rVert^2 \le \tfrac18 M d^2 , $$
因为$\lVert \mathbf{x} - \mathbf{c} \rVert \le d/2$。盒子$R$关于$\mathbf{c}$对称，所以对每个$i$都有$\int_R (x_i - c_i) \, d\mathbf{x} = 0$，且线性项积分为0。因此$|\int_R f - f(\mathbf{c}) v(R)| \le \frac18 M d^2 v(R)$。对$R$求和，并利用@thm:mult-integral-properties的第5部分。
:::

把单位立方体$[0, 1]^n$的每一边分成$k$段。那么$d = \sqrt{n}/k$，该法则用到$N = k^n$个点，因此误差至多为$\frac{nM}{8} N^{-2/n}$。在平面上这是$N^{-1}$，但在10维空间中这是$N^{-1/5}$：要让误差减半，需要32倍的点。乘积辛普森法则对属于$C^4$类的函数，误差阶为$k^{-4} = N^{-4/n}$，在高维时也遇到同样的障碍。这就是维数灾难。

`examples/N2/cubature`中的函数`Product`遵循@alg:cubature。它像计数器的各位数字一样，逐个遍历索引列表。

```go file=examples/N2/cubature/cubature.go region=product
n, m := len(a), len(t)
vol := 1.0
for i := range n {
    vol *= b[i] - a[i]
}
j := make([]int, n) // the index of the node in each coordinate
x := make([]float64, n)
s := 0.0
for {
    wt := 1.0
    for i := range n {
        x[i] = a[i] + t[j[i]]*(b[i]-a[i])
        wt *= w[j[i]]
    }
    s += wt * f(x)
    i := 0 // step to the next index, like a counter with n digits
    for i < n && j[i] == m-1 {
        j[i] = 0
        i++
    }
    if i == n {
        return vol * s
    }
    j[i]++
}
```

对于$\iint_{[0,1]^2} e^{x+y} \, dA = (e - 1)^2$，先打印测试值$k$，然后打印中点法则的点数及其误差，再打印辛普森法则的点数及其误差：

```text
k=2      4  -6.1e-02     9  2.0e-03
k=4     16  -1.5e-02    25  1.3e-04
k=8     64  -3.8e-03    81  8.0e-06
k=16   256  -9.6e-04   289  5.0e-07
k=32  1024  -2.4e-04  1089  3.1e-08
```

每行都把中点误差除以4，把辛普森误差除以16，与$k^{-2}$和$k^{-4}$这两个阶的预期一致。

## 蒙特卡洛方法

P1 用函数在随机点处的平均值来估计一元积分（@alg:monte-carlo）。同样的想法对任何维数的盒子都适用。在$Q$中均匀随机地选取一点$\mathbf{X}$，使得它落入子盒子$R$的概率为$v(R)/v(Q)$。那么$f(\mathbf{X})$的期望值就是$f$在$Q$上的平均值$\frac{1}{v(Q)} \int_Q f$。独立地抽取$N$个这样的点。由弱大数定律（@thm:weak-law），$N$个值的平均值乘以$v(Q)$趋于$\int_Q f$。其标准差为$v(Q) \, \sigma / \sqrt{N}$，其中$\sigma^2$是$f(\mathbf{X})$的方差（@def:variance）。我们用这同一组值估计$\sigma$。

::: algorithm alg:monte-carlo-integral (盒子上的蒙特卡洛积分)
1. 给定盒子$Q$上的函数$f$和点数$N \ge 2$
2. 设定$\bar y = 0$和$q = 0$
3. 对于$k = 1, \dots, N$
4. | 在$Q$中均匀地取点$\mathbf{x}$：每个坐标$x_i = a_i + u_i (b_i - a_i)$，其中$u_i$在$[0, 1]$中均匀分布
5. | 令$y = f(\mathbf{x})$、$\delta = y - \bar y$、$\bar y = \bar y + \delta / k$和$q = q + \delta (y - \bar y)$
6. 设 $s = \sqrt{q / (N - 1)}$
7. 返回估计值 $v(Q) \, \bar y$ 和标准误差 $v(Q) \, s / \sqrt{N}$
:::

第5步每次只更新一个值时的均值和平方偏差之积$q$，无需计算很大的和。每一维的误差约为$N^{-1/2}$。在平面上这个方法较慢，中点法则给出$N^{-1}$，但在高维时它比每种乘积法则都好。该 Go 函数实现了这一算法。

```go file=examples/N2/cubature/cubature.go region=montecarlo
n := len(a)
vol := 1.0
for i := range n {
    vol *= b[i] - a[i]
}
x := make([]float64, n)
mean, m2 := 0.0, 0.0 // the mean of the values so far, and N-1 times their variance
for k := 1; k <= N; k++ {
    for i := range n {
        x[i] = a[i] + r.Float64()*(b[i]-a[i])
    }
    y := f(x)
    d := y - mean
    mean += d / float64(k)
    m2 += d * (y - mean)
}
s := math.Sqrt(m2 / float64(N-1)) // the sample standard deviation
return vol * mean, vol * s / math.Sqrt(float64(N))
```

测验计算单位圆的面积$\pi$，即在圆内函数值为1、其余区域为0的函数，对$[-1, 1]^2$的积分。对于$N = k^2$个点，它打印$N$，即中点值及其误差，然后打印蒙特卡洛估计值、其标准误差以及误差：

```text
N=100      3.20000  +0.05841  2.92000  0.17848  -0.22159
N=900      3.18222  +0.04063  3.13333  0.05496  -0.00826
N=10000    3.14400  +0.00241  3.11520  0.01660  -0.02639
N=90000    3.14169  +0.00010  3.15160  0.00545  +0.01001
N=1000000  3.14182  +0.00023  3.13829  0.00164  -0.00330
```

蒙特卡洛误差大约在两个标准误差之内，当$N$增加10倍时，标准误差缩小为$\sqrt{10}$，正如$N^{-1/2}$所预测。中点法则在此表现更好，但其误差下降不规则。函数在圆上出现跳跃，因此@prop:mult-midpoint-error不适用，误差来自圆切割的小方格。

::: check chk:mult-cubature
1. 用$k = 1$和$k = 2$对$\iint_{[0,1]^2} (x^2 + y^2) \, dA$应用乘积中点法则，并与精确值$\frac23$比较。
2. 在20维空间中，使用$k = 2$的乘积中点法则要用多少个点？当$\sigma = 1$且$v(Q) = 1$时，蒙特卡洛方法要达到标准误差$0.01$需要多少个点？
:::
