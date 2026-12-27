---
title: 你已学过的模块
---

A4 中讨论了三种交换环上的模，本节在环丢失交换律之前再次回顾它们。在每种情形中，模都是由一些我们已经知道的对象组成的集合，再加一个结构。

## 整数上的模和模 n 整数上的模

$\mathbb{Z}$-模就是阿贝尔群；每个阿贝尔群都恰好以一种方式成为$\mathbb{Z}$-模，其中$na = a + \dots + a$（A4，@prop:modh-abelian-z）。环没有增加任何东西：子模就是子群，同态就是群同态。所以群$\mathbb{Z}/12$是$\mathbb{Z}$-模，有六个子模，对应12的每个因数；而$\mathbb{Z}/4 \oplus \mathbb{Z}/2$是$\mathbb{Z}$-模，有八个子模。

环同态$\varphi: R \to S$把每个$S$-模变成$R$-模，其中$rm = \varphi(r)m$（A4，@ex:modh-examples）。对映射$\mathbb{Z} \to \mathbb{Z}/n$，反过来也成立。

::: proposition prop:lmod-zn-modules (模 \(\mathbb{Z}/n\mathbb{Z}\) 上的模)
设$n \geq 1$。$\mathbb{Z}/n$-模就等同于阿贝尔群$A$，其中对每个$a \in A$都有$na = 0$。数乘规定为$(k + n\mathbb{Z})a = ka$。
:::

::: proof
若$A$是$\mathbb{Z}/n$-模，则它通过$\mathbb{Z} \to \mathbb{Z}/n$成为$\mathbb{Z}$-模，所以$ka$是$a$的$k$倍，且$na = (n + n\mathbb{Z})a = 0 \cdot a = 0$。反过来，若对所有$a$都有$na = 0$，则$ka$只取决于$k + n\mathbb{Z}$，因为$(k + nt)a = ka + t(na) = ka$。因此数乘$(k + n\mathbb{Z})a = ka$是良定义的；模的四条公理成立，因为在$\mathbb{Z}$上它们成立。
:::

::: lean prop:lmod-zn-modules
:::

所以$\mathbb{Z}/4 \oplus \mathbb{Z}/2$是$\mathbb{Z}/4$-模，也是$\mathbb{Z}/8$-模，但不是$\mathbb{Z}/2$-模，因为$2 \cdot (1, 0) \neq 0$。对素数$p$，$\mathbb{Z}/p$-模就是域$\mathbb{F}_p$上的向量空间。

## k[x]上的模

设$k$是域。$k[x]$-模就是$k$上的向量空间$V$，带一个线性映射$T: V \to V$，即$x$的作用，并满足$f \cdot v = f(T)v$（A2，@def:rcf-module-of-operator）。当$V = k^n$且$T$是矩阵$A$时，我们记作$V_A$。$V_A$的子模是被$A$映到自身的不变子空间；同态$V_A \to V_B$是满足$PA = BP$的线性映射$P$。所以$V_A \cong V_B$当且仅当存在可逆的$P$使$B = PAP^{-1}$成立：同构的模对应相似的矩阵。A4 第10章用有理标准形和 Jordan 标准形对域上的这类模做了分类（A4，@thm:canf-rational，@thm:canf-jordan）。

::: example ex:lmod-three-planes (平面上的三个模)
取 $k = \mathbb{Q}$ 和 $V = \mathbb{Q}^2$。

1. $A = \begin{pmatrix} 1 & 0 \\ 0 & 2 \end{pmatrix}$。子模有$0$、两条坐标轴和$V$。一条过$0$的直线若被$A$映到自身，它就由特征向量张成，而特征向量都在坐标轴上。
2. $N = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}$。子模有$0$、直线$\langle e_1 \rangle = \ker N$和$V$。直线$\langle e_1 \rangle$没有子模补空间，所以$V_N$不能分裂成两条直线的直和。
3. $R = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$，即旋转直角。它在$\mathbb{Q}^2$中没有特征向量，所以子模只有$0$和$V$。这里$x^2 + 1$使每个向量都变成零，且$V_R \cong \mathbb{Q}[x]/(x^2 + 1) = \mathbb{Q}(i)$。
:::

这三个模有相同的向量空间，但自同态环不同。情形1中满足$PA = AP$的映射$P$是对角矩阵。情形2中是矩阵$aI + bN$，情形3中是矩阵$aI + bR$，它同构于$\mathbb{Q}(i)$。@sec:lmod-endomorphisms给出一般情形下这类环的算法。

## k[x, y]上的模

二元多项式环$k[x, y]$带来一种新模。它的两个变量可交换，所以它们的作用也必须可交换。

::: proposition prop:lmod-commuting-pairs (k[x, y]上的模) {lean="none: this library has only one direction, and only for part 1"}
设$k$是一个域，$V$是$k$上的向量空间。

1. $V$上的$k[x, y]$-模结构就等同于一对线性映射$X, Y: V \to V$，且满足$XY = YX$。作用为$f \cdot v = f(X, Y)v$。
2. 子模是那些既被$X$又被$Y$映射到自身的子空间。
3. 对于$V = k^n$，由数对$(A, B)$和$(A', B')$给出的模同构，当且仅当存在可逆的$P$，满足$A' = PAP^{-1}$和$B' = PBP^{-1}$。
:::

::: proof
1. 给定一个模，设$X$和$Y$是$x$和$y$的作用。它们是线性的，因为常数起标量乘法的作用。它们可交换，因为$xy = yx$在环中成立，所以$XYv = x \cdot (y \cdot v) = (xy) \cdot v = (yx) \cdot v = YXv$。反过来，若$X$和$Y$可交换，则$f(X, Y)$的值与单项式的书写顺序无关，并且$(fg)(X, Y) = f(X, Y)g(X, Y)$和$(f + g)(X, Y) = f(X, Y) + g(X, Y)$成立。这些就是模的公理。
2. $f(X, Y)$是$X$、$Y$与标量的乘积之和。
3. 同态是满足$P$的线性映射，且对所有$f$有$P(f \cdot v) = f \cdot Pv$。该性质对所有$f$成立，当且仅当它对$x$和$y$成立，即当且仅当$PA = A'P$和$PB = B'P$。同构是可逆的此类$P$。
:::

一个$k[x, y]$-模的维数为$n$，是指一对可交换的$n \times n$矩阵，经同一矩阵相似变换后得到的等价类。对于单个矩阵，其有理标准形和若尔当标准形给出了所有类的列表。但对于两个矩阵，当$n$较大时，尚无已知的完整列表。在二维情况下，我们仍可通过手工方法完成这一工作。

::: example ex:lmod-pairs-plane (平面上的可交换对)
设$V = k^2$和$X = A$是@ex:lmod-three-planes中的一个矩阵，其中$k = \mathbb{Q}$。

1. 对于$A = \operatorname{diag}(1, 2)$，矩阵$B$与$A$可交换，当且仅当它是对角矩阵。所以$B = \operatorname{diag}(b_1, b_2)$，该对的子模就是$V_A$的子模：$0$、两条坐标轴和$V$。
2. 对于$A = N$，与$N$可交换的矩阵形如$B = bI + cN$。每个这样的矩阵都把$\langle e_1 \rangle$映到自身，所以子模仍是$0$、$\langle e_1 \rangle$和$V$。
3. 对于$A = 0$，每一个$B$与$A$可交换，且数对$(0, B)$是$k[y]$-模$V_B$。若此外$B = 0$成立，则每一个子空间都是子模，且有无穷多个。
:::

@fig:lmod-commuting-pair把数对$(N, 0)$和数对$(\operatorname{diag}(1, 2), \operatorname{diag}(3, 3))$的子模画成格。@exr:lmod-compute-pairs用程序统计$\mathbb{F}_2^2$上所有$k[x, y]$-模的个数。

::: figure fig:lmod-commuting-pair {fig=a6-lmod-commuting-pair width=0.9}
平面上两个$\mathbb{Q}[x, y]$-模的子模格。左图：$x$作用为$\operatorname{diag}(1, 2)$，$y$作用为$\operatorname{diag}(3, 3)$；该格包含$0$、两条坐标轴和整个平面，形状如菱形。右图：$x$作用为幂零矩阵$N$，$y$作用为$0$；该格是一条链$0 \subset \langle e_1 \rangle \subset \mathbb{Q}^2$。两个子模中一个真包含另一个，且两者之间没有其他子模时，就用一条线把它们连接起来。
:::

::: check chk:lmod-concrete
1. $\mathbb{Z}/6$是$\mathbb{Z}/3$上的模吗？$\mathbb{Z}/3 \oplus \mathbb{Z}/3$是吗？
2. 求$V_A$关于$A = \begin{pmatrix} 2 & 1 \\ 0 & 2 \end{pmatrix}$在$\mathbb{Q}$上的子模。
3. 矩阵$\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$和$\begin{pmatrix} 1 & 0 \\ 0 & 2 \end{pmatrix}$能否在$\mathbb{Q}^2$上构成一个$\mathbb{Q}[x, y]$-模？
:::
