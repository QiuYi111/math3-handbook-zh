---
title: 什么时候会失效
---

## 一个各列都正合的半平面

滤过复形的各页不需要任何假设就存在，但收敛需要一个假设。下面的双复形的每一列都正合，并且位于半平面$q \geq 0$中。

::: proposition prop:dbcx-half-plane (一个$\mathbb{Z}/4$的半平面) {lean="none: the statement uses the two spectral sequences of a double complex, which Mathlib does not have"}
设对所有$p \in \mathbb{Z}$和$q \geq 0$都有$C^{p,q} = \mathbb{Z}/4$，且对$q < 0$有$C^{p,q} = 0$。设$d_I$和$d_{II}$都是乘以$2$。则每一列都正合，并且

1. $H^n(\operatorname{Tot}^{\oplus}(C)) \cong \mathbb{Z}/2$ 对所有 $n$；
2. $\operatorname{Tot}^{\Pi}(C)$是正合的。
:::

::: proof
这些方块可交换，并且$2 \cdot 2 = 0$。这些列是@eq:chcx-periodic的复形，并且都正合。

*第一部分.* 第一个序列收敛到 $H(\operatorname{Tot}^{\oplus}(C))$，依据 @thm:dbcx-double。各列完全正确，除了在 $q = 0$处，$d_{II}$的核是 $2\mathbb{Z}/4$。因此 ${}^{I}E_1^{p,0} = 2\mathbb{Z}/4$，其余位置都是 $0$。微分 $d_1$是乘以 $2$，所以它是 $0$。其他所有的微分要么起始于，要么终止于一行是 $0$的行。因此 $H^n = {}^{I}E_\infty^{n,0} \cong \mathbb{Z}/2$。

*第二部分。*设$x = (x_q)_{q \geq 0}$，其中$x_q \in C^{n-q,\,q}$，是$\operatorname{Tot}^{\Pi}(C)$的一个上循环。我们要找一个$y_q \in C^{n-1-q,\,q}$，满足
$$ d_Iy_q = x_q - (-1)^{n-q}\,d_{II}y_{q-1} \qquad (q \geq 0, \ y_{-1} = 0) . $$ {#eq:dbcx-infinite}
然后 $Dy = x$。设 $y_0, \dots, y_{q-1}$ 已知，设 $w_q$ 为右边部分。方程 $Dx = 0$ 表示 $d_Ix_q = -(-1)^{n-q+1}d_{II}x_{q-1} = (-1)^{n-q}d_{II}x_{q-1}$。因此 $d_Iw_q = (-1)^{n-q}d_{II}(x_{q-1} - d_Iy_{q-1})$。由前一个方程可知，这是 $d_{II}d_{II}y_{q-2} = 0$ 的倍数。该行是精确的，所以存在 $y_q$。
:::

第一部分的元素是$2$在$(n, 0)$处。在行中它是$d_I(1)$。为了消去它，我们取$y_0 = 1$，这会在$(n - 1, 1)$处留下$\pm 2$。所以需要$y_1 = \pm 1$，依此类推（@fig:dbcx-half-plane）。由@eq:dbcx-infinite可知，所有$y_q$都是奇数，所以它们中没有一个是$0$。阶梯$y$是乘积中的一个元素，但不是和中的元素。

::: figure fig:dbcx-half-plane {fig=a10-dbcx-half-plane width=0.95}
$\mathbb{Z}/4$的半平面。位置$(n, 0)$处的元素$2$是左边$1$的像。然后一个$2$的误差出现，向左上方移动一步，需要新的修正。阶梯永不完结，所以在$\operatorname{Tot}^{\oplus}$中，$2$的类不是$0$。
:::

第二个序列有${}^{II}E_1 = 0$，它不收敛到$H(\operatorname{Tot}^{\oplus}(C))$。按行的滤过是完备的，但对任何$p$，${}^{II}F^p\operatorname{Tot}(C)^n$都不是$0$。所以@thm:dbcx-bounded-below不适用。对于$\operatorname{Tot}^{\Pi}$，角色互换。在那里，按列的滤过不是完备的。

## 一个不完备的滤过

::: example ex:dbcx-not-complete (所有层都正合)
设$C$在次数$0$和$1$处为$\mathbb{Z} \xrightarrow{3} \mathbb{Z}$。设当$p \geq 0$时$F^pC = 2^pC$，当$p < 0$时$F^pC = C$。每一层$p \geq 0$都是$\mathbb{Z}/2 \xrightarrow{3} \mathbb{Z}/2$，而且这是同构。所以$E_1 = 0$。但$H^1(C) = \mathbb{Z}/3$。

滤过是完备的，且$\bigcap_p F^pC = 0$。它不是下有界的。对每个$p$，群$F^pH^1(C)$都是整个$\mathbb{Z}/3$，因为$2^p$模$3$可逆。各层只能看到这个数的最后几个二进制位，而$3$在这些位置上也可逆：级数$3^{-1} = 1 - 2 + 4 - 8 + \cdots$在$2$-进整数中收敛。如果把$\mathbb{Z}$替换为它的完备化，复形就是正合的，页与极限又一致了。
:::

所以在使用一页之前，要检查它的滤过是否覆盖所有元素，并且在每个次数上都向下延伸到$0$。对于完备滤过也有定理[@weibel1994，第5.5节]，但我们不需要它们。

::: check chk:dbcx-fails
1. 在@prop:dbcx-half-plane中移除所有带有$p < 0$的地方。现在总复形的上同调是什么？
2. 在@ex:dbcx-not-complete中把$3$换成$4$。各页是什么？极限对吗？
3. 为什么$\operatorname{Tot}^{\oplus}(C)$在@prop:dbcx-half-plane中不是@thm:chcx-acyclic-rows的反例？
:::
