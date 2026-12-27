---
title: 两列波与一个提醒
---

回忆第1章：在圆上可积的函数$f$有傅里叶系数和部分和
$$ \hat f(n) = \frac{1}{2\pi} \int_{-\pi}^{\pi} f(\theta) e^{-in\theta} \, d\theta , \qquad S_N f(\theta) = \sum_{n=-N}^{N} \hat f(n) e^{in\theta} . $$
本章探讨：当$N \to \infty$时，$S_N f(\theta)$何时有极限，极限何时等于$f(\theta)$。两列带跳跃的波说明了可以预期什么。

方波$w$在$(-\pi, \pi)$上等于$\operatorname{sign}\theta$，所以在$(0, \pi)$上$w = 1$，在$(-\pi, 0)$上$w = -1$。它在$0$和$\pi$处的值不影响系数。当$n \ne 0$时，
$$ \hat w(n) = \frac{1}{2\pi} \Big( \int_0^\pi e^{-in\theta} \, d\theta - \int_{-\pi}^0 e^{-in\theta} \, d\theta \Big) = \frac{1 - (-1)^n}{\pi i n} , $$
当$n$为奇数时，它是$\frac{2}{\pi i n}$；当$n$为偶数时，它是$0$；并且$\hat w(0) = 0$。$n$和$-n$两项合成为一个正弦项，因为$e^{in\theta} - e^{-in\theta} = 2i \sin n\theta$。所以
$$ S_N w(\theta) = \frac{4}{\pi} \sum_{\substack{k \le N \\ k \text{ odd}}} \frac{\sin k\theta}{k} . $$ {#eq:fejr-square-sum}
在$\theta = 0$和$\theta = \pi$处所有项都为零，所以那里$S_N w = 0$。$0$的值等于$w$从两侧的极限$1$和$-1$的平均值。

锯齿波$v$在$(-\pi, \pi)$上取$v(\theta) = \theta$，并以周期$2\pi$延拓。它在$\theta = \pi$处从$\pi$跳到$-\pi$。分部积分给出$\hat v(0) = 0$，且对$n \ne 0$有$\hat v(n) = (-1)^n i / n$，所以
$$ S_N v(\theta) = 2 \sum_{k=1}^{N} (-1)^{k+1} \frac{\sin k\theta}{k} = 2 \Big( \sin\theta - \frac{\sin 2\theta}{2} + \frac{\sin 3\theta}{3} - \cdots \Big) . $$ {#eq:fejr-sawtooth-sum}
在跳跃点$\theta = \pi$处，和又是$0$，即$\pi$与$-\pi$的平均。

这两列波都暗示一条规律：在$f$连续的地方，级数收敛于$f(\theta)$；在跳跃点收敛于两侧的平均值。第2.3节对全体有界变差函数证明了这条规律。

## 连续并不足够

几十年来，每个连续函数是否都有收敛的傅里叶级数一直是个未解决的问题。N3 表明答案是否定的。由@cor:baire-fourier-divergence，部分和在$0$处无界的连续函数在$C(\mathbb{T})$中构成一个剩余集。这个用 Baire 定理的证明说明这样的函数存在，甚至说明它们是典型的，但并没有指出任何一个具体的例子。Du Bois-Reymond 在 1876 年找到了第一个例子[@duboisreymond1876]。第2.8节手工构造一个例子，用的是 Fejér 一个更简单的构造。

所以收敛必须来自连续性之外的因素。这里研究了两种途径。

1. 要求$f$在该点附近具有更多性质：Hölder 条件（第2.3节的 Dini 判别法），或有界变差（Dirichlet-Jordan 判别法）。
2. 对级数要求更少：把$S_N f$换成$S_0 f, \dots, S_N f$的平均（第2.5节），或换成当$r \to 1$时的和$\sum_n r^{|n|} \hat f(n) e^{in\theta}$（第2.6节）。对每个连续函数$f$，这些平均都收敛。

::: check chk:fejr-examples
1. 将$\theta = \frac{\pi}{2}$代入@eq:fejr-square-sum。你会得到哪个级数？如果上述规则成立，它的和应为多少？
2. 将$\theta = \frac{\pi}{2}$代入@eq:fejr-sawtooth-sum。你会得到哪个级数？
3. 设 $f = w + v$。根据规则，$S_N f(\pi)$应趋近于何值？
:::
