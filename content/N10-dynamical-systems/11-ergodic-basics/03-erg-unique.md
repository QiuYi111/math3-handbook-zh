---
title: 唯一遍历性
---

@fig:erg-opening 中黄金旋转的平均值对每个起点都趋于 $\int_0^1 \cos 2\pi x \, dx$，而且 @eq:erg-rotation-sum 同时为所有起点给出误差界 $1.0729/n$。倍增映射有一个不动点和一个 $2$ 周期，所以它有两个不变积分，它们对 $\cos 2\pi x$ 取值不同，其平均值依赖于起点。区别在于不变积分的个数。

::: definition def:erg-uniquely-ergodic (唯一遍历映射)
一个紧度量空间上的连续映射$f$被称为**唯一遍历**，当且仅当它恰好有一个不变积分。
:::

由 @thm:erg-krylov-bogolyubov，它总至少有一个。由 @prop:erg-periodic-integral，有两个周期轨道的映射绝不唯一遍历。所以倍增映射、$L$ 和 $S$ 都不是唯一遍历的。

::: theorem thm:erg-unique-uniform (平均值的均匀收敛)
设 $f$ 唯一遍历，其不变积分为 $J$。于是对每个 $\varphi \in C(X)$，
$$ \max_{x \in X} \bigl| A_n \varphi(x) - J(\varphi) \bigr| \to 0 \qquad (n \to \infty) . $$
反之，若对每一个$\varphi \in C(X)$，平均值$A_n \varphi$一致收敛到一个常数，则$f$是唯一遍历的。
:::

::: proof
假设对某个$\varphi$收敛不成立。则存在$\varepsilon > 0$、点$x_i$和$n_i \to \infty$，使得$|A_{n_i} \varphi(x_i) - J(\varphi)| \ge \varepsilon$对所有$i$成立。由@thm:erg-krylov-bogolyubov可知，泛函$\psi \mapsto A_{n_i} \psi(x_i)$的一个子列收敛到一个不变积分$J'$，且$|J'(\varphi) - J(\varphi)| \ge \varepsilon$。因此$J' \ne J$，与假设矛盾。

反方向地，设$A_n \varphi$一致趋于常数$c(\varphi)$，且$J$为任意不变积分。由线性性和不变性得$J(A_n \varphi) = \frac1n \sum_{k<n} J(\varphi \circ f^k) = J(\varphi)$。同时有$|J(A_n \varphi) - c(\varphi)| \le \|A_n \varphi - c(\varphi)\| \to 0$。因此对每一个$\varphi$都有$J(\varphi) = c(\varphi)$，且$J$由此确定。
:::

一致收敛是主要部分。平均值在每一点都收敛，没有例外起点，且收敛速度与起点无关。

::: theorem thm:erg-rotation (无理旋转是唯一代数不变的。)
设$\alpha$为无理数。旋转$R_\alpha$关于$\mathbb{S}$是唯一遍历的，其不变积分是$\varphi \mapsto \int_0^1 \varphi(x) \, dx$。因此$A_n \varphi \to \int_0^1 \varphi \, dx$在$\varphi \in C(\mathbb{S})$上一致成立。
:::

::: proof
积分是不变的，如@def:erg-invariant-integral所述。设$J$为任意不变积分，通过$J(u + iv) = J(u) + i J(v)$扩展至复函数。对于$k \ne 0$、$e_k \circ R_\alpha = e^{2\pi i k \alpha} e_k$，不变性给出$J(e_k) = e^{2\pi i k \alpha} J(e_k)$。由于$k\alpha$不是整数，故有$e^{2\pi i k \alpha} \ne 1$和$J(e_k) = 0$。此外还有$J(e_0) = J(1) = 1$。因此对每一个三角多项式$P = \sum_{|k| \le m} c_k e_k$，都有$J(P) = \int_0^1 P \, dx$。

一个实函数$\varphi \in C(\mathbb{S})$是周期为$1$的连续函数。把@cor:sw-trigonometric应用于$\varphi(t/2\pi)$，则对每个$\varepsilon > 0$，存在一个实三角多项式$P$，满足$\|\varphi - P\| < \varepsilon$。于是
$$ \Bigl| J(\varphi) - \int_0^1 \varphi \, dx \Bigr| \le \bigl| J(\varphi - P) \bigr| + \Bigl| \int_0^1 (P - \varphi) \, dx \Bigr| \le 2\varepsilon . $$
所以$J$是积分。其余部分是@thm:erg-unique-uniform。
:::

对于三角多项式，误差有显式上界$\sum_{k \ne 0} |c_k| / (n |\sin \pi k \alpha|)$，来自@eq:erg-rotation-sum。当$k\alpha$远离整数时，对于出现的$k$，误差较小。对于一般的$\varphi$，该定理无法给出收敛速率。

当$\alpha = p/q$时，每个点的周期均为$q$，且每条轨道都给出自身的不变积分。$R_{1/4}$是@chk:erg-averages上的旋转，由$x = 0$得极限$0$，但$\varphi(x) = \cos 8\pi x$在该处的极限为$1$，且积分值为$0$。

::: pitfall pit:erg-continuous
@thm:erg-rotation是关于连续函数的。设$\varphi$在可数集$\{k\alpha \bmod 1 : k \ge 0\}$上为$1$，其余地方为$0$。沿$0$的轨道，每一个平均值都是$1$，而$\varphi$的黎曼积分（如果存在）将是$0$。这个$\varphi$不是黎曼可积的，也没有任何不变积分能观测到它。区间指示函数的行为更良好，且@sec:erg-weyl对此进行了处理。
:::

唯一遍历性不需要稠密轨道。映射$x \mapsto x/2$是$[0, 1]$上的映射，其每条轨道都趋向于$0$，且其唯一的不变积分是$\varphi \mapsto \varphi(0)$（@exr:erg-unique-not-minimal）。

::: check chk:erg-unique
1. 一个点空间上的恒等映射是唯一遍历的吗？两点空间上的呢？
2. 对于哪些$\alpha$，$\varphi \mapsto \varphi(0)$是$R_\alpha$的不变积分？
3. 设$f$是唯一遍历的，其不变积分为$J$，并设$\varphi \ge 0$满足$J(\varphi) = 0$。证明$A_n \varphi \to 0$一致成立。
:::
