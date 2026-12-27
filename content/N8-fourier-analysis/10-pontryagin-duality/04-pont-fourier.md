---
title: 群上的傅里叶变换
---

::: definition def:pont-fourier ($G$上的傅里叶变换)
设$G$为 LCA 群，哈尔测度为$dx$，并设$f \in L^1(G)$。**LCA 群上的傅里叶变换**把$f$映为函数
$$ \hat f(\chi) = \int_G f(x) \, \overline{\chi(x)} \, dx , \qquad \chi \in \hat G . $$ {#eq:pont-fourier}
:::

::: lean def:pont-fourier
:::

以@thm:pont-dual-examples的坐标，这是第10.1节表格的最后一列。我们用$\hat f(\xi)$或$\hat f(n)$表示该坐标的字符值。由@prop:pont-gelfand知，$\hat f(\chi) = \varphi_\chi(f)$。因此，$f \mapsto \hat f$是$L^1(G)$（@def:gelf-transform）的格尔福德变换，其代数性质对每个群都成立：
$$ \widehat{f * g} = \hat f \, \hat g , \qquad \widehat{\tau_h f}(\chi) = \overline{\chi(h)} \, \hat f(\chi) , \qquad \widehat{\psi f}(\chi) = \hat f(\chi \overline{\psi}) , \qquad \widehat{f^*} = \overline{\hat f} , $$ {#eq:pont-rules}
其中$\psi \in \hat G$和$f^*(x) = \overline{f(-x)}$。前者是@eq:pont-multiplicative，其余的则由定义和测度的不变性得出。

::: proposition prop:pont-riemann-lebesgue ($G$上的 Riemann-Lebesgue 引理) {lean="none: this library has only the bound by the norm of `f`, not that the transform vanishes at infinity"}
设 $f \in L^1(G)$。则 $\hat f$在 $\hat G$上连续，且满足 $|\hat f| \le \lVert f \rVert_1$，并在无穷远处消失：对每一个 $\varepsilon > 0$，集合 $\{ \chi : |\hat f(\chi)| \ge \varepsilon \}$是紧集。
:::

::: proof
该界成立是因为$|\chi| = 1$，连续性则是@prop:pont-gelfand的第 2 部分。设$D = \hat G \cup \{0\}$是第 3 部分证明中的弱*紧集。在它上面，$\varphi \mapsto \varphi(f)$连续，在$\varphi = 0$处取值为$0$。所以$\{\varphi \in D : |\varphi(f)| \ge \varepsilon\}$在$D$中是闭的，从而紧，并且包含在$\hat G$中。
:::

在$\mathbb{R}^n$和$\mathbb{T}$上，这就是第 5 章和第 1 章的引理；这里的证明不需要光滑函数。在$\mathbb{Z}$上，它只是说$\hat f$连续，因为$\hat{\mathbb{Z}}$是紧的。

变换$\hat f$构成连续函数空间$C_0(\hat G)$（在无穷远处趋于零的函数）的一个子代数。由@eq:pont-rules，它包含满足$\hat f$的$\overline{\hat f}$。它分离$\hat G$中的点，并且没有$\chi$是公共零点。于是，把 Stone–Weierstrass 定理（@lem:gelf-complex-sw）用在加上常数后的$D$上，可得这些变换在$C_0(\hat G)$中稠密。

## 紧群与离散群

::: theorem thm:pont-compact-discrete (紧群与离散群)
设$G$为一个LCA群。

1. 如果$G$是紧致的，则$\hat G$是离散的。
2. 如果$G$是离散的，那么$\hat G$是紧致的。
:::

::: proof
1. 取$K = G$和$\varepsilon = 1$代入@eq:pont-neighbourhood。对$\chi \in W(G, 1)$，像$\chi(G)$是半平面$\operatorname{Re} z > \frac12$中圆周的一个子群。若其中含有满足$0 < |\alpha| < \frac{\pi}{3}$的某个$e^{i\alpha} \ne 1$，则它的某次幂$e^{im\alpha}$会满足$\frac{\pi}{3} \le |m\alpha| \le \frac{2\pi}{3}$，落在该半平面之外。所以$W(G, 1) = \{1\}$。因此$1$是$\hat G$中的孤立点，由平移，每个点都是孤立点。
2. 离散群的紧子集都是有限的，所以$\hat G$具有逐点收敛的拓扑。它是乘积$\mathbb{T}^G$中映射$\chi$的子空间，且对所有$x, y$满足$\chi(x + y) = \chi(x) \chi(y)$。这些条件都是闭的，而由 Tychonoff 定理（@thm:tych-tychonoff），$\mathbb{T}^G$是紧的。
:::

::: lean thm:pont-compact-discrete
:::

在紧群上，各字符两两正交。设哈尔测度的总质量为$1$。若$\chi \ne 1$，取$h$使$\chi(h) \ne 1$。由不变性，$\int \chi(x) \, dx = \chi(h) \int \chi(x) \, dx$，所以
$$ \int_G \chi(x) \, \overline{\psi(x)} \, dx = \begin{cases} 1 , & \chi = \psi , \\ 0 , & \chi \ne \psi . \end{cases} $$ {#eq:pont-orthogonal}
这给出了$\mathbb{T}$上的标准正交系$e_n$，以及@thm:fagr-orthogonality中的正交关系。

## 乘积

::: proposition prop:pont-dual-product (乘积的对偶) {lean="none: Mathlib has no dual of a product of locally compact abelian groups"}
设$G$和$H$为 LCA 群。对$\chi \in \hat G$和$\psi \in \hat H$，令$(\chi \otimes \psi)(x, y) = \chi(x) \psi(y)$。则$(\chi, \psi) \mapsto \chi \otimes \psi$是拓扑群同构$\hat G \times \hat H \cong \widehat{G \times H}$。
:::

::: proof
这个映射是同态。一个特征$\omega$属于$G \times H$满足$\omega(x, y) = \omega(x, 0) \, \omega(0, y)$，因此它来自$\chi = \omega(\cdot, 0)$和$\psi = \omega(0, \cdot)$，且仅来自这一对。$G \times H$的紧子集包含在紧集的乘积$K \times L$中，其投影，我们可以假设$0 \in K$和$0 \in L$。若$|\chi - 1| < \frac{\varepsilon}{2}$在$K$上且$|\psi - 1| < \frac{\varepsilon}{2}$在$L$上，则$|\chi \otimes \psi - 1| < \varepsilon$在$K \times L$上。反之，若$|\chi \otimes \psi - 1| < \varepsilon$在$K \times L$上，点$(x, 0)$和$(0, y)$给出$|\chi - 1| < \varepsilon$在$K$上以及$|\psi - 1| < \varepsilon$在$L$上。
:::

所以$\mathbb{R}^n$的对偶是$\mathbb{R}^n$，其字符为$e^{2\pi i x \cdot \xi}$。环面$\mathbb{T}^m$的对偶是$\mathbb{Z}^m$，其字符为$e^{i(n_1 \theta_1 + \dots + n_m \theta_m)}$。@fig:pont-torus展示了$m = 2$的情形。

::: figure fig:pont-torus {fig=n8-pont-torus width=0.95}
左：环面$\mathbb{T}^2$，画成正方形$[0, 2\pi)^2$并对边粘合，以及字符$e^{i(2\theta_1 + \theta_2)}$取值为$1$的直线。右：它的对偶$\mathbb{Z}^2$，以及该字符对应的点$(2, 1)$。箭头方向为$(2, 1)$，垂直于这些直线。
:::

有限阿贝尔群$G$是循环群的乘积，因此$\hat G$同构于$G$，依据@prop:fagr-product。

::: algorithm alg:pont-characters (有限个循环群的乘积的字符)
1. 输入：阶$n_1, \dots, n_r$和一个元素$x = (x_1, \dots, x_r)$。
2. 设$M = n_1 \cdots n_r$。对每个指标$k = 0, \dots, M - 1$，把$k$按混合进制写成$(k_1, \dots, k_r)$，其中$0 \le k_i < n_i$。
3. 计算 $t = \sum_i \frac{k_i x_i \bmod n_i}{n_i}$ 并存储 $e^{2\pi i t}$。
4. 输出：这$M$个字符在$x$处的取值。
:::

```go file=examples/N8/lca/lca.go region=characters
for k := range vals {
    t, q := 0.0, k
    for i, n := range orders {
        t += float64(q%n*x[i]%n) / float64(n)
        q /= n
    }
    sin, cos := math.Sincos(2 * math.Pi * t)
    vals[k] = complex(cos, sin)
}
```

对$G = \mathbb{Z}/2\mathbb{Z} \times \mathbb{Z}/3\mathbb{Z}$和$x = (1, 1)$，程序列出$6$个 6 次单位根，每个各出现一次。因此$x$生成$G$，并且$G \cong \mathbb{Z}/6\mathbb{Z}$。对$\mathbb{Z}/2\mathbb{Z} \times \mathbb{Z}/4\mathbb{Z}$和$x = (1, 1)$，它只找到$4$个 4 次单位根，每个各出现两次。

::: check chk:pont-fourier
1. 对$f \in L^1(G)$，$\hat f(1)$——即平凡字符处的值——是什么？
2. 离散群$\mathbb{Q}$的对偶是紧的吗？
3. $\mathbb{T}^2$的哪些字符在直线$\{(\theta, \theta)\}$上取常值？
:::
