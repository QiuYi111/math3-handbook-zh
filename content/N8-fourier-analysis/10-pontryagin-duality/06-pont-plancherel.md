---
title: 普朗歇尔与反演
---

由@prop:pont-gelfand可知，群$\hat G$有哈尔测度，且只差一个常数因子。反演公式确定了这个因子。

::: theorem thm:pont-inversion ($G$的反演) {lean="none: Mathlib has no Fourier inversion on a locally compact abelian group"}
设$G$是局部紧阿贝尔群，哈尔测度为$dx$。在$\hat G$上恰有一个哈尔测度$d\chi$，使得每个满足$\hat f \in L^1(\hat G)$的$f \in L^1(G)$都满足
$$ f(x) = \int_{\hat G} \hat f(\chi) \, \chi(x) \, d\chi $$ {#eq:pont-inversion}
对几乎每个$x \in G$成立；若$f$连续，则对每个$x$成立。
:::

测度$d\chi$是$dx$的对偶测度。如果把$dx$换成$c \, dx$，则$\hat f$乘以$c$，因此$d\chi$换成$c^{-1} d\chi$。

::: theorem thm:pont-plancherel (关于 $G$ 的普朗歇尔定理) {lean="none: Mathlib has no Plancherel theorem on a locally compact abelian group"}
设$G$是局部紧阿贝尔群，并给$\hat G$赋予对偶测度。若$f \in L^1(G) \cap L^2(G)$，则$\hat f \in L^2(\hat G)$，且
$$ \int_G |f(x)|^2 \, dx = \int_{\hat G} |\hat f(\chi)|^2 \, d\chi . $$ {#eq:pont-plancherel}
映射$f \mapsto \hat f$可以唯一延拓为从$L^2(G)$到$L^2(\hat G)$的酉算子。
:::

我们对第 10.1 节的四种群证明这两个定理。对一般的$G$，我们只叙述定理，出处是 [@weil1940]。

::: proof (四种群)
先证明存在性和普朗歇尔定理。

- $G = \mathbb{R}^n$，其中$dx$。由@thm:ftr-inversion和@thm:plch-plancherel可知，对偶测度是$d\xi$。
- $G = \mathbb{T}$，其中$\frac{d\theta}{2\pi}$。对偶测度是$\mathbb{Z}$上的计数测度。若$\sum |\hat f(n)| < \infty$，则由@thm:fser-absolute-convergence得$f(\theta) = \sum_n \hat f(n) e^{in\theta}$。普朗歇尔定理就是帕塞瓦尔恒等式加上 Riesz–Fischer 定理（@thm:ltwo-riesz-fischer）。
- $G = \mathbb{Z}$，配计数测度。对偶测度是$\frac{d\theta}{2\pi}$。对$f \in \ell^1(\mathbb{Z})$，级数$\hat f(\theta) = \sum_n f(n) e^{-in\theta}$一致收敛，逐项积分得到$f(m) = \frac{1}{2\pi} \int_{-\pi}^{\pi} \hat f(\theta) e^{im\theta} \, d\theta$。函数$\hat f(-\theta)$的系数为$f(n)$，因此由帕塞瓦尔恒等式得$\lVert \hat f \rVert_2 = \lVert f \rVert_2$。作用在$\ell^2(\mathbb{Z})$上的算子$f \mapsto \hat f$，是先取@thm:ltwo-riesz-fischer中的酉算子的逆，再接上$\theta \mapsto -\theta$。所以它是酉算子，而且是满射。
- $G = \mathbb{Z}/N\mathbb{Z}$，配计数测度。对偶测度在每个点处的质量为$\frac1N$。事实上，$\sum_{k=0}^{N-1} e^{2\pi i (j - l) k/N}$在$j = l$时等于$N$，否则为$0$，所以$\frac1N \sum_k \hat f(k) e^{2\pi i jk/N} = f(j)$。同样的关系给出$\frac1N \sum_k |\hat f(k)|^2 = \sum_j |f(j)|^2$。

对偶测度是唯一的。任何其他$\hat G$上的哈尔测度都是$c \, d\chi$，对它有@eq:pont-inversion，而取一个$f \ne 0$且$\hat f$可积，就得到$c = 1$。延拓是唯一的，因为$L^1(G) \cap L^2(G)$在$L^2(G)$中稠密。
:::

一般从$G$上的 Bochner 定理出发。对$f \in C_c(G)$，Bochner 定理给出正定函数$f * f^*$在$\hat G$上的有限测度$\nu_f$，其变换为$|\hat f|^2$。可以证明，对所有$f$，都存在哈尔测度$d\chi$，使得$d\nu_f = |\hat f|^2 \, d\chi$。于是，@eq:pont-measure在$x = 0$处的值是@eq:pont-plancherel。

## 四种情形中的因子

@fig:pont-scalings展示了这些测度的配对。对$\mathbb{R}$，把特征写作$e^{ix\xi}$时，对偶测度为$\frac{d\xi}{2\pi}$，因为此时$\xi$等于坐标乘以$2\pi$。若$\mathbb{Z}/N\mathbb{Z}$的总质量为$1$，则$\hat f$是均值@eq:fagr-transform，对偶测度为计数测度。因此反演公式@eq:fagr-inversion无需额外因子。

::: figure fig:pont-scalings {fig=n8-pont-scalings width=0.95}
哈尔测度及其对偶。每条横线表示离散群中一点的质量，或相对于$dx$、$d\theta$或$d\xi$的密度。左图：各群的测度，其中最后一个群的总质量为$1$。右图：按同样顺序排列的对偶测度。
:::

缩放也可以放在两者之间。让$\mathbb{Z}/N\mathbb{Z}$的每个点都具有质量$h = N^{-1/2}$。对偶测度具有质量$\frac{1}{Nh} = h$，因此两个群携带相同的测度。当点$j$位于$x_j = jh$、特征$\chi_k$位于$\xi_k = kh$，且$-\frac N2 \le j, k < \frac N2$时，有$e^{2\pi i jk/N} = e^{2\pi i x_j \xi_k}$。所以
$$ \hat f(k) = h \sum_j f(x_j) \, e^{-2\pi i x_j \xi_k} $$ {#eq:pont-scaled}
是关于$\mathbb{R}$上的变换的黎曼和，步长为$h$，区间长度为$\sqrt N$。

::: algorithm alg:pont-scaling ($\mathbb{Z}/N\mathbb{Z}$上的变换缩放到$\mathbb{R}$)
1. 输入：定义在$\mathbb{R}$上的函数$f$，以及一个偶函数$N$。设$h = N^{-1/2}$。
2. 对$-\frac N2 \le j < \frac N2$，将样本$f(jh)$存放在索引$j \bmod N$处。
3. 对$-\frac N2 \le k < \frac N2$，计算$k$处样本的变换值乘以$h$。
4. $\hat f(kh)$的近似值。
:::

```go file=examples/N8/lca/lca.go region=scaling
h := 1 / math.Sqrt(float64(n))
y := make([]complex128, n)
for j := -n / 2; j < n/2; j++ {
    y[(j+n)%n] = f(float64(j) * h)
}
for k := -n / 2; k < n/2; k++ {
    out[k+n/2] = complex(h, 0) * at(y, (k+n)%n)
}
```

对于高斯$e^{-\pi x^2}$和$N = 16$，在点$\xi_k$处的最大误差为$2.7 \cdot 10^{-6}$；对于$N = 64$，误差低于$10^{-14}$。

::: check chk:pont-plancherel
1. $\mathbb{T}$的哈尔测度变为$d\theta$，总质量为$2\pi$。$\mathbb{Z}$上的对偶测度是什么？
2. 对$G = \mathbb{Z}$和$f(n) = 2^{-|n|}$写出@eq:pont-plancherel，并求出两边的值。
3. $\mathbb{Z}/100\mathbb{Z}$上各点的质量$h$应取何值，才能使对偶测度等于测度本身？
:::
