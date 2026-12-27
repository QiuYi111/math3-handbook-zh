---
title: 连接：群的特征
---

对于有限群，表示的特征是定义在群上的函数，即每个元素的迹。本章中的形式特征也是这样的函数，只不过将有限群替换为紧群。

## 对角矩阵的迹 {#sec:wchf-link-a8-torus link=A8}

在A8中，有限群$G$的表示$V$的特征是函数$\chi_V(g) = \operatorname{tr}(g_V)$。它是一个类函数：它在共轭元素上取相同的值。不可约表示的特征构成类函数空间的一个正交归一基。

把$G$换成由$3 \times 3$的幺正矩阵组成、行列式为$1$的群$SU(3)$。矩阵$x \in \mathfrak{sl}_3$作为算子$x_{L(\lambda)}$作用在$L(\lambda)$上。我们先看到$SU(3)$也作用在这个空间上。模$L(a, b)$是$a$个$\mathbb{C}^3$与$b$个$(\mathbb{C}^3)^*$的张量积的子模，因为它包含权为$(a, b)$的最高权向量$e_1 \otimes \dots \otimes e_1 \otimes e_3^* \otimes \dots \otimes e_3^*$。群作用在这个张量积上。每个$g \in SU(3)$都是某个斜厄米$x \in \mathfrak{sl}_3$的$\exp(x)$，因为$g$有由特征向量组成的正交归一基。它的特征值是$e^{i\theta_1}, e^{i\theta_2}, e^{i\theta_3}$，其中$\theta_1 + \theta_2 + \theta_3 \in 2\pi\mathbb{Z}$；我们可以把$\theta_3$改变$2\pi$的倍数，使和成为$0$。于是$g$作为$x$的作用的指数作用，所以它把$L(a, b)$映到自身。

设$T \subseteq SU(3)$为对角矩阵$t = \operatorname{diag}(t_1, t_2, t_3)$构成的群，其中$\lvert t_i\rvert = 1$且$t_1t_2t_3 = 1$。若$t = \exp(h)$且$h \in H$，则$t$把权为$\mu$的向量作用为$e^{\mu(h)}$。对于$\mu = \sum c_i\varepsilon_i$，其中整数为$c_i$，这就是$t_1^{c_1}t_2^{c_2}t_3^{c_3}$。所以
$$ \chi_{L(\lambda)}(t) = \sum_{\mu} m_\lambda(\mu)\, t_1^{c_1}t_2^{c_2}t_3^{c_3} , $$ {#eq:wchf-torus}
这就是将$e^{\varepsilon_i}$替换为$t_i$后的形式特征。$SU(3)$中的每一个元素都与$T$中的某个元素共轭。因此，形式特征决定了函数$\chi_{L(\lambda)}$在整个群上的取值。

::: example ex:wchf-torus-values ($L(1, 1)$的特征值)
由@prop:wchf-tensor-sl3得，$\chi_{L(1, 1)}(t) = \lvert t_1 + t_2 + t_3\rvert^2 - 1$。在单位矩阵的三个倍数处，此式为$8$。在$\operatorname{diag}(1, -1, -1)$处为$0$。在$\operatorname{diag}(1, \zeta, \zeta^2)$处，其中$\zeta = e^{2\pi i/3}$，其值为$-1$，是最小值。三个数的顺序无关紧要。@fig:wchf-torus展示了该函数在$T$上的图像。
:::

::: figure fig:wchf-torus {fig=a9-wchf-torus width=0.8}
$L(1, 1)$在$SU(3)$的对角矩阵$\operatorname{diag}(e^{iu}, e^{iv}, e^{-i(u + v)})$上的特征，其中$u$和$v$取值从$-\pi$到$\pi$。大点表示大值。值为$8$的三个标记点是单位矩阵的倍数。值为$-1$的六个点处，特征值是$1$的三个立方根。值$0$标在$\operatorname{diag}(1, -1, -1)$处。
:::

## 正交性 {#sec:wchf-link-a8-orthogonality link=A8}

对于有限群，取所有群元素的平均。紧群上也有平均：对平移不变的概率测度唯一地取积分。外尔积分公式把它归结为对角矩阵的情形。我们不加证明地陈述它。

设$K$是紧连通李群，$T$是它的极大环面，即极大的连通交换闭子群。设$W$是$(K, T)$的外尔群，$f$是$K$上的连续类函数。那么，两边都取不变概率测度 [@etingof2022，命题 44.21]，
$$ \int_K f(k)\,dk = \frac1{\lvert W\rvert}\int_T f(t)\prod_{\alpha \in \Phi} (1 - e^\alpha(t))\,dt . $$ {#eq:wchf-integration}
这里$\Phi$是根的集合，即$T$在$K$的复李代数上的非零权。数$e^\alpha(t)$是$t$作用时对权$\alpha$的特征值。

对于$K = SU(3)$，群$T$就是上面那个，并且$\lvert W\rvert = 6$。对$\Phi$的乘积是$\lvert D(t)\rvert^2$，因为对应$\alpha$和$-\alpha$的因子是共轭复数。令$\lambda, \mu \in \Lambda^+$。由特征公式，$\chi_{L(\lambda)}(t)D(t) = A_{\lambda + \rho}(t)$。所以
$$ \int_K \chi_{L(\lambda)}\overline{\chi_{L(\mu)}}\,dk = \frac16\int_T A_{\lambda + \rho}(t)\,\overline{A_{\mu + \rho}(t)}\,dt . $$
函数$e^\nu(t)$对$\nu \in \Lambda$在$T$上正交归一。若$\lambda \neq \mu$，两个交错和没有公共权，积分为$0$。若$\lambda = \mu$，积分为$\tfrac16 \cdot 6 = 1$。因此不可约特征正交归一，就像有限群那样。

外尔走的是相反方向。他利用积分公式和正交性求出了特征[@weyl1925]。关于李群的 G12 卷讨论紧群。

::: check chk:wchf-link-a8
1. 求$\chi_{L(2, 0)}$在$\operatorname{diag}(1, -1, -1)$处的值。
2. 对$SU(2)$，把$\chi_{V(m)}$在$\operatorname{diag}(e^{iu}, e^{-iu})$处的值写成两个正弦的商。
:::
