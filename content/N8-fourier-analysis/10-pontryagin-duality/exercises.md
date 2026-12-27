---
title: 练习
---

::: exercise exr:pont-z6 {level=1}
列出$\mathbb{Z}/6\mathbb{Z}$在$1$处的取值，哪些元素生成对偶群，哪些在子群$\{0, 3\}$上是$1$？
:::

::: exercise exr:pont-torus {level=1}
设$A$为一个整数$m \times m$矩阵，并作用于$\mathbb{T}^m$上，通过$\theta \mapsto A\theta$。设$\chi_n(\theta) = e^{i n \cdot \theta}$对$n \in \mathbb{Z}^m$成立。证明$\chi_n(A\theta) = \chi_{A^{\mathsf T} n}(\theta)$。
:::

::: exercise exr:pont-circle-haar {level=1}
设$\mu$是圆$\{|z| = 1\}$上的总质量为$1$的哈达玛测度。计算$\int z^n \, d\mu(z)$，其中$n \in \mathbb{Z}$为参数。$\mu$在$z \mapsto z^2$下的像是什么？
:::

::: exercise exr:pont-dual-z {level=2}
使用$\hat{\mathbb{T}} \cong \mathbb{Z}$和@prop:pont-subgroups求出$\mathbb{T}$的所有闭子群。
:::

::: exercise exr:pont-dual-r {level=2}
设 $G$ 是在乘法下以 Haar 测度 $\frac{dx}{x}$ 定义的群 $(0, \infty)$。求 $\hat G$ 及其对偶测度。用 Gamma 函数表示 $f(x) = x e^{-x}$ 的变换。
:::

::: exercise exr:pont-total-mass {level=2}
1. 设$G$为紧集，且具有$\mu(G) = M$。计算常数$1$的变换，并证明$\hat G$中的每一点都有对偶质量$\frac1M$。
2. 设$G$为离散的，且每个点具有质量$m$。证明$\hat G$的总对偶质量为$\frac1m$。
:::

::: exercise exr:pont-exp-positive {level=2}
无需使用反演证明$e^{-|x|}$在$\mathbb{R}$上是正定的。使用@eq:pont-square与$f(x) = e^{-x}$求得$x > 0$，并利用$f(x) = 0$得到$x \le 0$。
:::

::: exercise exr:pont-schur {level=2}
设$\varphi$和$\psi$在$G$上为正定矩阵。证明$\varphi \psi$和$e^{\varphi}$也为正定矩阵。不使用博chner定理。
:::

::: exercise exr:pont-which {level=2}
下列哪些函数在$\mathbb{R}$上是正定的？每种情况下求出其测度。
$$ \cos^2 2\pi x , \qquad \frac{1}{1 + x^2} , \qquad e^{-x^4} , \qquad \cos 2\pi x - \tfrac12 . $$
:::

::: exercise exr:pont-dual-examples {level=3}
这强化了@thm:pont-dual-examples的第一部分。

1. 设$\chi \colon \mathbb{R} \to \mathbb{C}$为勒贝格可测函数，且@eq:pont-wave成立。证明$\chi$连续。
2. 构造一个从$\mathbb{R}$到圆的同态，且该同态不连续。
:::

::: exercise exr:pont-compact-discrete {level=3}
这加到@thm:pont-compact-discrete上。

1. 设$G$是紧致且具有可数基的。证明$\hat G$是可数的。
2. 设$G$为离散且可数的。证明$\hat G$是可度量的。
:::

::: exercise exr:pont-plancherel {level=3}
设$G$为紧集，且包含$\mu(G) = 1$，假设$G$上的特征函数分离点。证明@thm:pont-plancherel和@thm:pont-inversion对$G$成立，其中在$\hat G$上取计数测度。不使用博chner定理。
:::

::: exercise exr:pont-duality {level=3}
设$G$为紧集，且假设$G$的特征函数分离其点。证明@thm:pont-duality对$G$成立。
:::

::: exercise exr:pont-krein {level=3}
设$\varphi$在一个LCA群上是正定的。证明
$$ |\varphi(x) - \varphi(y)|^2 \le 2 \varphi(0) \operatorname{Re} \big( \varphi(0) - \varphi(x - y) \big) . $$
推导出$\varphi$在$G$上是一致连续的，如果它在$0$处连续。
:::

::: exercise exr:pont-pontryagin {level=4 source=pontryagin1934}
证明庞特里亚金对偶性对于紧致群和离散群成立。

1. 设$G$为离散的。将子群的每个特征扩展到$G$，并推导出这些特征能区分点。证明@thm:pont-duality对$G$成立。
2. 设$G$为紧集，$f \in C(G)$具有$f = f^*$。证明$T g = f * g$是定义在$L^2(G)$上的紧自伴算子，且其特征空间在平移下不变。求出其中的特征函数，并推得这些特征函数能分离点。使用@exr:pont-duality。
:::

::: exercise exr:pont-weil {level=4 source=weil1940}
设$H$是LCA群$G$的一个闭子群。

1. 对于$f \in C_c(G)$令$f^\flat(x + H) = \int_H f(x + h) \, dh$。证明$f \mapsto f^\flat$将$C_c(G)$映射到$C_c(G/H)$，且在$G/H$上取适当的哈亚测度可得$\int_G f = \int_{G/H} f^\flat$。
2. 假设关于$G/H$的反演。陈述一个带有$\int_H f$和$\int_{H^\perp} \hat f$的泊松求和公式，并对适当的函数类进行证明。
:::

::: exercise exr:pont-scaling-compute {level=2 compute=true}
将@alg:pont-scaling应用于$e^{-\pi x^2}$和$e^{-|x|}$以求得$N = 16, 64, 256, 1024$。比较在点$\xi_k$处的最大误差。解释为何第一个误差在$N = 64$处已低于舍入误差，而第二个误差在大$N$时表现为$\frac{0.297}{N}$。
:::

::: exercise exr:pont-lean {level=2 lean=true}
在 Lean 中陈述：从有限阿贝尔群到其二重对偶的映射$x \mapsto e_x$是一个双射，且$e_x(\chi) = \chi(x)$。从 MathLib 证明这两点。
:::

## 谈谈它

- 向朋友解释：为什么圆上函数的系数用整数编号，而不是用实数编号。
- 与小组讨论：有限群与其对偶群在选取生成元的情况下是同构的。为何从群到其双对偶的映射无需选取生成元？
- 这个群上的测度如何在反演公式中确定因子？
- 项目：计算矩阵 $(\varphi(x_j - x_k))$在直线上的随机点处，对应帐篷函数和方盒函数的最小特征值。
