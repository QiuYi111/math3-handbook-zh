---
title: 有界但没有收敛子列的序列
---

在$\mathbb{R}^m$中，每个有界序列都有收敛子列（@prop:cpt-rm-sequential）。分析的许多内容都基于这一事实：闭有界集上的连续函数必有最小值，且方程的近似解在极限中给出精确解。在无限维赋范空间中，闭单位球不是紧的（@cor:nsp-compact-ball），本节说明此时还剩下什么。

## 标准正交序列

::: proposition prop:wtop-orthonormal (标准正交序列)
设$(e_n)$是希尔伯特空间$H$中的标准正交序列。

1. $\lVert e_n - e_m \rVert = \sqrt2$对于$n \ne m$，因此$(e_n)$的任意子列在范数下都不收敛。
2. 对每个$y \in H$都有$\langle e_n, y \rangle \to 0$。所以对每个$f \in H^*$都有$f(e_n) \to 0$。
:::

::: proof
对于$n \ne m$，由勾股定理得$\lVert e_n - e_m \rVert^2 = \lVert e_n \rVert^2 + \lVert e_m \rVert^2 = 2$。一个收敛子列是柯西列，它的各项两两之间的距离为$\sqrt2$。由贝塞尔不等式（@prop:hilb-bessel）得$\sum_n |\langle e_n, y \rangle|^2 \le \lVert y \rVert^2$。收敛级数的项趋于$0$，因此$\langle e_n, y \rangle \to 0$。每一个$f \in H^*$都是某个$y \in H$（@thm:hilb-riesz-frechet）的$f(x) = \langle y, x \rangle$。
:::

::: lean prop:wtop-orthonormal
:::

$\langle e_n, y \rangle$是$y$在正交系中的系数。第二部分说明，$H$中向量的系数趋于$0$，收敛速度取决于$y$。对于$y_k = 1/k$在$\ell^2$$\langle e_n, y \rangle = 1/n$中，情形如同@fig:wtop-opening。对于$y_k = 1/(\sqrt{k} \log(k + 1))$，衰减较慢，且没有单一速率适用于所有$y$。

计算机只能看到有限多个坐标。下一个算法用每个向量的前$N$个坐标来计算$\ell^2$中的配对。

::: algorithm alg:wtop-pairings (与固定向量的配对)
1. 给定向量个数$m$、坐标个数$N$、向量$x_1, \dots, x_m$的坐标$x_n(k)$，以及$y_1, \dots, y_N$
2. 对于$n = 1, \dots, m$，返回$p_n = \sum_{k=1}^{N} x_n(k) \, y_k$
:::

```go file=examples/N7/weak/weak.go region=pairings
p := make([]float64, m)
for n := 1; n <= m; n++ {
    s := 0.0
    for k := 1; k <= len(y); k++ {
        s += x(n, k) * y[k-1]
    }
    p[n-1] = s
}
```

对于$x_n = e_n$和$n \le N$，该算法恰好返回$p_n = y_n$。对于第7.3节中的平均值$\frac1n (e_1 + \dots + e_n)$，它返回$\frac1n (y_1 + \dots + y_n)$，这也趋近于$0$。

::: example ex:wtop-sin (快速振荡)
在$L^2[0, 2\pi]$中，函数$\sin(n x)/\sqrt{\pi}$构成一个正交归一序列。由@prop:wtop-orthonormal可知，$\int_0^{2\pi} g(x) \sin(n x) \, dx \to 0$对每个$g \in L^2[0, 2\pi]$成立。对于$g(x) = x$，分部积分得
$$ \int_0^{2\pi} x \sin(n x) \, dx = \Big[ -\frac{x \cos(n x)}{n} \Big]_0^{2\pi} + \frac1n \int_0^{2\pi} \cos(n x) \, dx = -\frac{2\pi}{n} . $$
@fig:wtop-sin展示了三个函数及其对应的积分。每个$\sin(n x)$的范数为$\sqrt{\pi}$。当$n$较大时，其正负部分几乎相互抵消，形成一个固定的$g$，因为$g$在一个周期内变化很小。
:::

::: figure fig:wtop-sin {fig=n7-wtop-sin width=0.95}
左：$\sin(n x)$在$[0, 2\pi]$上关于$n = 1$，$4$和$16$。右：积分$\int_0^{2\pi} x \sin(n x) \, dx$关于$n = 1, \dots, 20$，其趋近于$0$如同$1/n$。
:::

## $c_0$中单位向量之和

在$c_0$中，令$s_n = e_1 + \dots + e_n = (1, \dots, 1, 0, 0, \ldots)$。由（@sec:bop-dual）知，每个$f \in c_0^*$都有形式$f(x) = \sum_k a_k x_k$，其中某个$a \in \ell^1$。所以
$$ f(s_n) = a_1 + \dots + a_n \to \sum_{k = 1}^\infty a_k , $$ {#eq:wtop-sums-c0}
且对每个$f$，$f(s_n)$都收敛。但不存在$s \in c_0$对所有$a \in \ell^1$满足$f(s) = \sum_k a_k$。若取$a = e_k$，则对每个$k$有$s_k = 1$，从而$(1, 1, \ldots) \notin c_0$。该极限作为$c_0^* = \ell^1$上的函数存在，即$\ell^\infty$序列$\mathbf{1} = (1, 1, \ldots)$，它属于双对偶空间，而不属于$c_0$。第7.6节会回到这个例子。

## 计划

这些例子表明一种较弱的收敛：$x_n$趋于$x$，如果对每个$f \in X^*$都有$f(x_n) \to f(x)$。第7.2节定义$X$的弱拓扑，即这种收敛的拓扑。弱拓扑的开集少，所以序列更容易收敛，集合也更容易成为紧集。第7.3节证明闭凸集仍闭。第7.4节定义$X^*$的弱*拓扑，它更粗。第7.5节证明巴拿赫-阿拉奥格鲁定理：$X^*$的闭单位球在该拓扑下是紧集。第7.6节找出$X$的闭单位球本身何时弱紧，第7.7节研究紧凸集的极点。

::: check chk:wtop-examples
1. 设$(e_n)$为$\ell^2$的单位向量。对$y = (1, -\frac12, \frac14, -\frac18, \ldots)$求$\langle e_n, y \rangle$。
2. 在@ex:wtop-sin中，对$n \ge 1$，求$\int_0^{2\pi} \sin(n x) \, dx$和$\int_0^{2\pi} \sin(n x)^2 \, dx$。$\sin(n x)$在$L^2[0, 2\pi]$的范数下是否趋于$0$？
3. 设$a_k = (-1)^{k+1}/k$。求由@eq:wtop-sums-c0给出的$f(s_n)$的极限。
:::
