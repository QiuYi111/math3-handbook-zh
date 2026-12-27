---
title: 紧算子的谱
---

本节中标量为复数，$X$为复巴拿赫空间。第8章定义了谱$\sigma(T)$（@def:sptr-spectrum）及点谱$\sigma_p(T)$，即特征值的集合（@def:sptr-parts）。对矩阵，$\sigma(T)$是有限的特征值集合。对紧算子，Fredholm二择一定理给出了大致相同的图景。

::: theorem thm:fred-spectrum (紧算子的谱)
设$X$为复巴拿赫空间，设$T \in B(X)$紧。

1. $\sigma(T)$中的每个$z \ne 0$都是$T$的特征值，其特征空间$\ker(z - T)$为有限维。
2. 对每个$\varepsilon > 0$，$T$只有有限多个满足$|z| \ge \varepsilon$的特征值$z$。所以$\sigma(T)$可数，且$0$是它唯一可能的聚点。
3. 如果$X$具有无限维，则$0 \in \sigma(T)$。
:::

::: proof
1. 若$z - T$是单射，则由@thm:fred-alternative知它有界逆且是满射，且$z \notin \sigma(T)$。由@thm:fred-riesz知特征空间有限维。
2. 设存在互异特征值$z_1, z_2, \ldots$满足$|z_n| \ge \varepsilon$，以及特征向量$x_n$满足$T x_n = z_n x_n$。这些$x_n$线性无关。若不然，取最小的$n$使$x_n = \sum_{i<n} a_i x_i$。应用$T - z_n$，得$0 = \sum_{i<n} a_i (z_i - z_n) x_i$，故每个$a_i = 0$，于是$x_n = 0$，矛盾。令$E_n = \operatorname{span}(x_1, \dots, x_n)$。每个$E_n$因有限维而是闭的，且$E_{n-1} \ne E_n$。又由$(z_n - T) x_n = 0$知$(z_n - T) E_n \subseteq E_{n-1}$。由@thm:nsp-riesz-lemma，存在$u_n \in E_n$满足$\lVert u_n \rVert = 1$和$\operatorname{dist}(u_n, E_{n-1}) \ge \frac12$。对$m < n$，
$$ T u_n - T u_m = z_n \Big( u_n - \frac{1}{z_n} \big( (z_n - T) u_n + T u_m \big) \Big) , $$
而内括号中的向量属于$E_{n-1}$。所以$\lVert T u_n - T u_m \rVert \ge |z_n| / 2 \ge \varepsilon / 2$。于是$(T u_n)$没有收敛子列，与$T$的紧性矛盾。$\sigma(T)$的非零部分是$k \ge 1$上的特征值集合的并，其中每个特征值满足$|z| \ge 1/k$且集合有限，因此它是可数的。
3. 若$0 \notin \sigma(T)$，则由@prop:fred-ideal知$I = T^{-1} T$紧。所以$X$的闭单位球紧，由@cor:nsp-compact-ball知$X$有限维。
:::

::: lean thm:fred-spectrum
:::

所以$\sigma(T)$要么是有限集，要么是序列$z_n \to 0$加上$0$。@fig:fred-spectrum展示了这两种情形。点$0$可以是特征值，其特征空间为无限维，例如对于有限秩算子而言，也可以根本不是特征值。

::: figure fig:fred-spectrum {fig=n7-fred-spectrum width=0.95}
两个紧算子在复平面上的谱。左图：弦算子$K$的特征值$1/(n^2 \pi^2)$位于正实轴上。右图：对角算子的特征值$d_n = 0.85^n e^{i n \pi / 4}$，其元素为$d_n$，分布在$\ell^2$上，呈螺旋状。两种情况下，特征值仅在$0$处聚集。
:::

## 三个积分算子

::: proposition prop:fred-kernel-xy (核$x y$的谱)
在$L^2[0, 1]$上，以$x y$为核的算子$A$满足$\sigma(A) = \{ 0, \frac13 \}$。算子$\frac13$的特征空间由$x$张成。算子$0$的特征空间是满足$\int_0^1 y f(y) \, dy = 0$的所有$f$构成的集合。
:::

::: proof
对于$f \in L^2[0, 1]$，$A f = c x$中的$c = \int_0^1 y f(y) \, dy$。设$A f = z f$满足$z \ne 0$和$f \ne 0$。则$f = (c/z) x$中的$c \ne 0$，且由$A x = \frac13 x$得$z = \frac13$。由@thm:fred-spectrum、$\sigma(A) \setminus \{0\} = \{\frac13\}$和$0 \in \sigma(A)$。算子$0$的特征空间是满足$c = 0$的所有$f$构成的集合。
:::

::: lean prop:fred-kernel-xy
:::

9.1节中的特殊值$\lambda = 3$，是特征值$z = \frac13$对应的$1/z$。一般地，方程$f - \lambda T f = g$是$(z - T) f = z g$的$z = 1/\lambda$形式。因此，对每个$g$，它都恰有一个解，除非$1/\lambda$是$T$的特征值。由@thm:fred-spectrum可知，$\lambda$的这些特殊值没有有限极限点。

对于$L^2[0, 1]$上的Volterra算子$V$，设$V f = z f$，其中$z \ne 0$。则$f = V f / z$连续，因此$f$连续可微，且$f' = f / z$、$f(0) = 0$。所以$f = f(0) e^{x/z} = 0$，从而$V$没有特征值$z \ne 0$。由@thm:fred-spectrum得$\sigma(V) = \{0\}$。第八章用谱半径公式（@prop:sptr-volterra）得到了同样的谱。

对于弦的算子$K$，设$K f = z f$满足$z \ne 0$和$f \ne 0$。算子$K$的核连续，因此对每个$f \in L^2[0, 1]$，$K f$连续，$f = K f / z$也连续。由第三章（@sec:bop-examples），$u = K f$是$-u'' = f$的解，且满足$u(0) = u(1) = 0$。所以$f = u / z$二阶可微，$-z f'' = f$，且$f(0) = f(1) = 0$。设复数$w$满足$w^2 = -1/z$。则$f = a e^{w x} + b e^{-w x}$。由条件$f(0) = 0$得$b = -a$，由$f(1) = 0$得$e^{2 w} = 1$，因此$w = i n \pi$，其中整数$n \ne 0$。于是$K$的特征值为$1/(n^2 \pi^2)$（$n \ge 1$），每个特征值的特征空间由$\sin(n \pi x)$张成，且
$$ \sigma(K) = \Big\{ 0 \Big\} \cup \Big\{ \frac{1}{n^2 \pi^2} : n \ge 1 \Big\} . $$
弦的方程$f - \lambda K f = g$，对每个$g$恰好有一个解，除非$\lambda = n^2 \pi^2$。

## 数值特征值

以连续对称函数$k$为核的积分算子，其特征值可以用第9.5节的求积公式计算。Nyström矩阵$k(x_i, x_j) w_j$与元素为$\sqrt{w_i} \, k(x_i, x_j) \sqrt{w_j}$的对称矩阵有相同的特征值，因为二者关于对角矩阵diag$\sqrt{w_i}$相似。雅可比方法通过坐标平面内的旋转求出对称矩阵的特征值。每次旋转都把对角线外的一个元素变为$0$。

::: algorithm alg:fred-eigen (离散积分算子的特征值)
1. 给定连续对称核$k$，以及节点为$x_i$、权重为正的求积公式$w_i$
2. 构造对称矩阵 $a_{ij} = \sqrt{w_i} \, k(x_i, x_j) \sqrt{w_j}$
3. 对所有满足$p < q$的数对重复雅可比旋转，直到对角线外的元素$0$达到机器精度
4. 按降序返回对角线元素
:::

```go file=examples/N7/fredholm/fredholm.go region=eigen
n := len(r.X)
a := make([][]float64, n)
for i := range n {
    a[i] = make([]float64, n)
    for j := range n {
        a[i][j] = math.Sqrt(r.W[i]) * k(r.X[i], r.X[j]) * math.Sqrt(r.W[j])
    }
}
for sweep := 0; sweep < 100; sweep++ {
    off := 0.0
    for p := range n {
        for q := p + 1; q < n; q++ {
            off += a[p][q] * a[p][q]
        }
    }
    if off < 1e-30 {
        break
    }
    for p := range n {
        for q := p + 1; q < n; q++ {
            if a[p][q] == 0 {
                continue
            }
            theta := (a[q][q] - a[p][p]) / (2 * a[p][q])
            t := 1 / (math.Abs(theta) + math.Sqrt(theta*theta+1))
            if theta < 0 {
                t = -t
            }
            c := 1 / math.Sqrt(t*t+1)
            s := t * c
            for i := range n {
                aip, aiq := a[i][p], a[i][q]
                a[i][p], a[i][q] = c*aip-s*aiq, s*aip+c*aiq
            }
            for j := range n {
                apj, aqj := a[p][j], a[q][j]
                a[p][j], a[q][j] = c*apj-s*aqj, s*apj+c*aqj
            }
        }
    }
}
ev := make([]float64, n)
for i := range n {
    ev[i] = a[i][i]
}
slices.Sort(ev)
slices.Reverse(ev)
```

使用$n$个节点的梯形法则时，核$x y$对应的矩阵秩为$1$，其非零特征值为$\sum_j w_j x_j^2 = \frac13 + \frac{h^2}{6}$。程序在$n = 10$、$100$和$1000$时分别给出$0.33539095$、$0.33335034$和$0.33333350$。对于$K$在$101$个节点上的核，最大的四个特征值分别为$0.101330$、$0.025339$、$0.011266$和$0.006341$。精确值$1/(n^2 \pi^2)$为$0.101321$、$0.025330$、$0.011258$和$0.006333$。

::: check chk:fred-spectrum
1. 紧算子的谱是否可以是$\{0\} \cup \{1/n : n \ge 1\}$？它可以是区间$[0, 1]$吗？
2. 设$T$是紧算子，且$T^2 = T$。$\sigma(T)$可能是什么？$T$的值域的维数是多少？
3. 对于哪个$\lambda$，方程$f - \lambda K f = \sin(\pi x)$无解？
:::
