---
title: 极小-极大原理
---

对于对称矩阵，最大特征值是瑞利商的最大值（@thm:rayleigh），而库朗-费舍尔定理把每个特征值表示成极小值的最大值（@thm:man-courant-fischer）。这两个结论对紧自伴算子的正特征值也成立，并且它们通过测试函数给出下界。

在本节中，$T \in B(H)$是紧的且自伴，其瑞利商为
$$ R_T(x) = \frac{\langle x, T x \rangle}{\langle x, x \rangle} , \qquad x \ne 0 . $$
它是实数。把$T$的正特征值按降序排列，每个特征值重复的次数等于其特征空间的维数，记为$\mu_1^+ \ge \mu_2^+ \ge \cdots > 0$，并配以正交归一特征向量$e_1^+, e_2^+, \ldots$。它们是@thm:cst-spectral中的$\mu_n$中的一部分。对于$K$，所有特征值都是正的，且$\mu_n^+ = \mu_n = 1/(n^2 \pi^2)$。

## 最大的特征值

::: proposition prop:cst-rayleigh-bound (瑞利商与最大特征值)
设$T \in B(H)$是紧的且自伴，并假设$T$有一个正特征值。则对每个$x \ne 0$有$R_T(x) \le \mu_1^+$，当$x$是$\mu_1^+$的特征向量时取等号。因此$\mu_1^+$是$R_T$的最大值。
:::

::: proof
设$x \ne 0$。由@eq:cst-expansion得$\langle x, T x \rangle = \sum_n \mu_n |\langle e_n, x \rangle|^2$。去掉$\mu_n < 0$的项，并把每个$\mu_n > 0$限制在$\mu_1^+$以内。则贝塞尔不等式给出$\langle x, T x \rangle \le \mu_1^+ \sum_n |\langle e_n, x \rangle|^2 \le \mu_1^+ \lVert x \rVert^2$。对于$T x = \mu_1^+ x$，该商为$\mu_1^+$。
:::

::: lean prop:cst-rayleigh-bound
:::

因此每个测试向量都给出$\mu_1^+$的一个下界。对于$K$取$f(x) = x (1 - x)$。则$K f$是$-u'' = x - x^2$在$u(0) = u(1) = 0$下的解，所以
$$ K f(x) = \frac{x - 2 x^3 + x^4}{12} , \qquad \langle f, f \rangle = \frac{1}{30} , \qquad \langle f, K f \rangle = \frac{17}{5040} . $$
因此$R_K(f) = 17/168 = 0.1011905$，而$\mu_1 = 1/\pi^2 = 0.1013212$。这个界低了$0.13$%，因为$f$接近特征向量$e_1 = \sqrt2 \sin(\pi x)$。@fig:cst-rayleigh对这两个函数作了比较。

::: figure fig:cst-rayleigh {fig=n7-cst-rayleigh width=0.6}
测试函数$4 x (1 - x)$（实线）和$K$的第一个特征函数$\sin(\pi x)$（虚线），已按在$x = \frac12$处相等进行缩放。两条曲线之差不超过$0.06$，且$4 x (1 - x)$在$\sin(\pi x)$上方。
:::

## 极小-极大原理

第二特征值是$R_T$在与$e_1^+$正交的向量上的最大值，但这需要$e_1^+$。库朗-菲舍尔定理的形式不需要特征向量。

::: theorem thm:cst-min-max (极小-极大原理)
设$T \in B(H)$为紧自伴算子，设$n \ge 1$，且假设$T$至少有$n$个正特征值（按重数计）。则
$$ \mu_n^+ = \max_{\dim E = n} \; \min_{x \in E, \, x \ne 0} R_T(x) , $$ {#eq:cst-min-max}
其中$E$遍历$H$的维数为$n$的子空间。最大值在$e_1^+, \dots, e_n^+$的张成空间处取得。
:::

::: lean thm:cst-min-max
:::

@exr:cst-min-max-proof按@thm:man-courant-fischer的思路给出了证明，其中用@eq:cst-expansion代替$\mathbb{C}^n$的特征向量基。该定理是**紧算子的极小-极大原理**。对于$-T$，它同样给出负特征值。

## 瑞利-里茨界

把@eq:cst-min-max的子空间$E$限制在固定的$m$维空间$E_m$的子空间中。最大值只会变小。在$E_m$上，问题化为对称$m \times m$矩阵的问题，结果给出前$m$个特征值各自的一个下界。

::: algorithm alg:cst-rayleigh-ritz (瑞利-里茨界)
设$\varphi_1, \dots, \varphi_m$为$E_m$的一组基。构造格拉姆矩阵$G_{ij} = \langle \varphi_i, \varphi_j \rangle$和矩阵$A_{ij} = \langle \varphi_i, T \varphi_j \rangle$。对$G = L L^{\mathsf T}$作Cholesky分解，并求出对称矩阵$C = L^{-1} A L^{-\mathsf T}$的特征值$\rho_1 \ge \cdots \ge \rho_m$。若$T$至少有$j$个正特征值且$\rho_j > 0$，则$\rho_j \le \mu_j^+$。

```go file=examples/N7/compactspec/compactspec.go region=rayleigh-ritz
g := make([][]float64, m)
a := make([][]float64, m)
for i := range m {
    g[i] = make([]float64, m)
    a[i] = make([]float64, m)
    for j := range m {
        g[i][j] = integral(phi[i], phi[j])
        a[i][j] = integral(phi[i], applyK(phi[j]))
    }
}
l := cholesky(g)
c := lowerSolve(l, transpose(lowerSolve(l, a)))
vals, _ := Jacobi(c)
```
:::

该界之所以成立，原因如下。对于$x = \sum_i c_i \varphi_i$，瑞利商为$R_T(x) = c^{\mathsf T} A c / c^{\mathsf T} G c$，并令$d = L^{\mathsf T} c$时它等于$d^{\mathsf T} C d / d^{\mathsf T} d$。由关于$C$的@thm:man-courant-fischer可知，$\rho_j$是$R_T$在$E_m$的$j$维子空间上的最小值中的最大值。这些子空间也在@eq:cst-min-max所取的子空间之中，所以$\rho_j \le \mu_j^+$。

对于$K$，程序使用多项式$\varphi_j = x^j (1 - x)$，$j = 1, \dots, m$。则$K \varphi_j$是多项式，$G$和$A$的元素都是多项式的精确积分。对于$m = 1$，界又是$17/168$。对于$m = 4$，程序给出这些数值。

| $j$ | $m = 4$时的$\rho_j$ | $\mu_j = 1/(j^2 \pi^2)$ |
|---|---|---|
| 1 | 0.101321135 | 0.101321184 |
| 2 | 0.025328922 | 0.025330296 |
| 3 | 0.010800077 | 0.011257909 |
| 4 | 0.005806609 | 0.006332574 |

每个$\rho_j$都位于$\mu_j$之下。第一个界精确到六位数字（误差为$5 \cdot 10^{-8}$）。随着$j$增大，这些界越来越差，因为低次多项式无法跟踪$\sin(j \pi x)$的零点。

$C$的特征值来自A1中的雅可比方法（@alg:jacobi-eigen）。

::: algorithm alg:cst-jacobi (雅可比方法)
对每个满足$b_{pq} \ne 0$的位置$p < q$，令$\theta = (b_{qq} - b_{pp}) / (2 b_{pq})$，令$t$为$t^2 + 2 \theta t - 1 = 0$的模较小的根，并令$c = 1/\sqrt{t^2 + 1}$和$s = t c$。把$B$替换为$J^{\mathsf T} B J$，把$W$替换为$W J$。其中$J$是坐标$p$和$q$所在平面内角度为$c$的旋转，$s$是该旋转的正弦，$W$初始为单位矩阵。重复这些扫描（sweep），直到非对角线元素小到可以忽略。

```go file=examples/N7/compactspec/compactspec.go region=jacobi
theta := (b[q][q] - b[p][p]) / (2 * b[p][q])
t := 1 / (math.Abs(theta) + math.Sqrt(theta*theta+1))
if theta < 0 {
    t = -t
}
c := 1 / math.Sqrt(t*t+1)
s := t * c
rotate(b, v, p, q, c, s)
```
:::

::: check chk:cst-min-max
1. 计算$R_K(f)$在$f = 1$时的值。它是否是$1/\pi^2$的下界？这个下界有多好？
2. 设$T$为作用于$\ell^2$的对角算子$T x = (x_1, -x_2/2, x_3/3, -x_4/4, \ldots)$，满足$T e_k = (-1)^{k+1} e_k / k$。求$\mu_1^+$和$\mu_2^+$。
3. 瑞利-里茨界 $\rho_1$ 为何在 $E_m$ 增大时不会减小？
:::
