---
title: 另一种选择
---

上一节将一个线性边值问题化为一个$2 \times 2$线性方程组。当一个方阵线性方程组的齐次方程组仅有零解时，对于每一个右端项，它都有唯一解。本节将这一结论推广到边值问题中。

## 定理

设$L y = y'' + p y' + q y$与$p$，$q$在$[a, b]$上连续，且设$B_1$、$B_2$为@def:bvp-problem的两个线性形式。我们考虑这个问题
$$ L y = g , \qquad B_1 y = \gamma_1 , \qquad B_2 y = \gamma_2 , $$ {#eq:bvp-full}
以及齐次问题 $L y = 0$，$B_1 y = B_2 y = 0$。

::: theorem thm:bvp-alternative (边界值问题的另一种方法) {lean="none: this library has only that `y + c z` is again a solution, not the alternative of the two cases"}
下列两种情况中恰好有一种成立。

1. 齐次问题仅有解 $y = 0$。对于每一个连续函数 $g$ 和所有数 $\gamma_1$，$\gamma_2$，问题 @eq:bvp-full 恰好有一个解。
2. 齐次问题有一个解 $z \ne 0$。存在数据 $g$、$\gamma_1$、$\gamma_2$，使得 @eq:bvp-full无解；当 @eq:bvp-full有解 $y$时，其解有无穷多个：$y + c z$对每个数 $c$。
:::

::: proof
设$y_1$、$y_2$分别是$L y = 0$满足$y_1(a) = 1$、$y_1'(a) = 0$和$y_2(a) = 0$、$y_2'(a) = 1$的解，设$y_p$是$L y = g$满足$y_p(a) = y_p'(a) = 0$的解。由@thm:lvar-global可知，它们在$[a, b]$上处处存在。并且$L y = g$的每个解都是$y = y_p + c_1 y_1 + c_2 y_2$，对应唯一的一对$(c_1, c_2)$，即$c_1 = y(a)$和$c_2 = y'(a)$。由于线性形式$B_j$是线性的，$y$是@eq:bvp-full的解当且仅当
$$ M \begin{pmatrix} c_1 \\ c_2 \end{pmatrix} = \begin{pmatrix} \gamma_1 - B_1 y_p \\ \gamma_2 - B_2 y_p \end{pmatrix} , \qquad M = \begin{pmatrix} B_1 y_1 & B_1 y_2 \\ B_2 y_1 & B_2 y_2 \end{pmatrix} . $$ {#eq:bvp-matrix}
由$g = 0$可知$y_p = 0$，因此齐次问题的解是满足$M c = 0$的函数$c_1 y_1 + c_2 y_2$，映射$c \mapsto c_1 y_1 + c_2 y_2$是一一对应的。

若齐次问题仅有零解，则$M c = 0$仅当$c = 0$成立，因此$\det M \ne 0$，且@eq:bvp-matrix对每个右端项恰有唯一解$c$。这是第一种情形。

若齐次问题有解$z \ne 0$，则$\det M = 0$，且$M$的值域是$\mathbb{R}^2$的一个子空间，其维数至多为$1$。取$g = 0$和一个不在该值域中的向量$(\gamma_1, \gamma_2)$。则$y_p = 0$，且@eq:bvp-matrix无解。若$y$满足@eq:bvp-full，则$L(y + c z) = g$，且对每个$c$都有$B_j(y + c z) = B_j y = \gamma_j$，并且这些函数对不同的$c$互不相同。这两种情形互斥，因为在第一种情形中，齐次问题的解是唯一的。
:::

这两种情形是**边值问题的弗雷德霍姆交替定理**。弗雷德霍姆曾就积分方程证明了相同的结论$f - \lambda K f = g$，如N3第10章所述。

齐次解的空间大小取决于条件。

::: proposition prop:bvp-kernel-dimension (分离条件给出的核的维数至多为1)
若条件是分离的，则齐次问题的解构成一个维数为$0$或$1$的向量空间。
:::

::: proof
设$y$和$z$都是齐次问题的解。向量$(y(a), y'(a))$和$(z(a), z'(a))$都落在直线$\alpha_0 x_0 + \alpha_1 x_1 = 0$上，$\mathbb{R}^2$，因此它们线性相关：存在不全为$0$的数$c, d$，使得$c (y(a), y'(a)) + d (z(a), z'(a)) = 0$。于是$c y + d z$满足$L w = 0$且$w(a) = w'(a) = 0$，由唯一性（@thm:exu-picard-lindelof）得$c y + d z = 0$。
:::

对于不分离的条件，空间可能有维数$2$。在$[0, 2\pi]$上，方程$y'' + y = 0$连同周期条件$y(0) = y(2\pi)$、$y'(0) = y'(2\pi)$，使它的所有解$c_1 \cos t + c_2 \sin t$都是齐次问题的解，且$M = 0$。

## 对数据的要求

在第二种情形中，定理说明有些数据无解，但没有指出是哪些数据。对于不含$y'$项的方程的狄利克雷问题，答案是一个积分。

::: proposition prop:bvp-solvability (可解性条件) {lean="none: this library has only that the condition is necessary, not that it is sufficient"}
设$q$和$g$在$[a, b]$上连续，且$z \ne 0$满足$z'' + q z = 0$，并满足$z(a) = z(b) = 0$。则问题$y'' + q y = g$、$y(a) = y(b) = 0$有解，当且仅当
$$ \int_a^b g(t) \, z(t) \, dt = 0 . $$ {#eq:bvp-solvability}
:::

::: proof
对任意属于$C^2$类的函数$y$、$z$，$y' z - y z'$的导数是$y'' z - y z''$。若$y$是解，则
$$ \int_a^b g z \, dt = \int_a^b \big( (y'' + q y) z - y (z'' + q z) \big) \, dt = \big[ y' z - y z' \big]_a^b = 0 , $$
这是因为$y$和$z$在两端都为零。这证明了该条件是必要的。

反过来，设$y_p$满足$y'' + q y = g$，且$y_p(a) = y_p'(a) = 0$。由于$z(a) = 0$和$z \ne 0$，由唯一性得$z'(a) \ne 0$和$z'(b) \ne 0$。设$w$是方程$w'' + q w = 0$满足$w(a) = 1$、$w'(a) = 0$的解。它与$z$在$a$处的朗斯基行列式为$z(a) w'(a) - z'(a) w(a) = -z'(a) \ne 0$，所以$z$、$w$构成基本解组，而$y'' + q y = g$的解为$y_p + c z + d w$。条件$y(a) = 0$给出$d = 0$，进而得到$y(b) = y_p(b) + c z(b) = y_p(b)$。所以，解存在当且仅当$y_p(b) = 0$。把第一部分的计算用于$y_p$，得到
$$ \int_a^b g z \, dt = \big[ y_p' z - y_p z' \big]_a^b = -y_p(b) \, z'(b) , $$
又因为$z'(b) \ne 0$，所以$y_p(b) = 0$成立当且仅当@eq:bvp-solvability成立。
:::

::: example ex:bvp-alternative (弦上的共振)
设$y'' + y = g$在$[0, \pi]$上，边界条件为$y(0) = y(\pi) = 0$。齐次问题有解$z = \sin t$。

对于$g = \cos t$，积分$\int_0^\pi \cos t \sin t \, dt$是$0$，因此存在解。其中一个解是$y = \frac{t}{2} \sin t$：它的导数是$y' = \frac12 \sin t + \frac{t}{2} \cos t$和$y'' = \cos t - \frac{t}{2} \sin t$，所以$y'' + y = \cos t$，且$y$在$0$和$\pi$处为零。所有解都是$\frac{t}{2} \sin t + c \sin t$。

对于$g = 1$，积分$\int_0^\pi \sin t \, dt = 2$不等于$0$，因此无解。满足$y(0) = 0$的方程的解为$1 - \cos t + c \sin t$，它们都满足$y(\pi) = 2$。
:::

@fig:bvp-alternative展示了两种情形。按照第二章的语言，力$\cos t$具有弦的固有频率，如同@prop:lsys-resonance中的共振现象。但在$[0, \pi]$上，它与$\sin t$正交，且$\frac{t}{2} \sin t$中增长因子$t$在两端不显现。

::: figure fig:bvp-alternative {fig=n4-bvp-alternative width=1.0}
在第$[0, \pi]$节中，考虑问题$y'' + y = g$，边界条件为$y(0) = y(\pi) = 0$。（a）当$g = \cos t$时，有无穷多个解$\frac{t}{2} \sin t + c \sin t$，图中画出了若干个$c$值下的情形。（b）当$g = 1$时，满足$y(0) = 0$的方程的所有解都是$1 - \cos t + c \sin t$，且它们都满足$y(\pi) = 2$，所以没有解到达空心点$(\pi, 0)$。
:::

::: check chk:bvp-alternative
1. 当$\omega > 0$取何值时，问题$y'' + \omega^2 y = g$、$y(0) = y(\pi) = 0$属于@thm:bvp-alternative的第二种情形？
2. $y'' + y = t$在$[0, \pi]$上，边界条件为$y(0) = y(\pi) = 0$，它有解吗？
3. 求齐次问题$y'' = 0$、$y'(0) = y'(1) = 0$的所有解。证明：$y'' = g$在这些条件下有解，仅当$\int_0^1 g \, dt = 0$时成立。
:::
