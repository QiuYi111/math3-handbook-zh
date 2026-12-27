---
title: 列表解码：Sudan 算法与 Guruswami-Sudan 算法
---

一个包含$\operatorname{RS}_{32}[32, 4]$的消息传来，其32个字母中有20个错误。第8章的解码器在14个错误处停止。接收端还能从消息中得知什么？

::: figure fig:ldec-opening {fig=d5-ldec-opening width=0.85}
兰兰-本算法对$\operatorname{RS}_{32}[32, 4]$的每个重数$r$所能纠正的错误数量。虚线表示唯一解码半径14，实线为$32 - \sqrt{96} \approx 22.2$。
:::

接收端可以请求所有与接收到的词在一定距离内的一组码字列表。我们证明，在最小距离的一半以上时，该列表很短，并且存在一个关于两个变量的多项式能够找到它。

## 目标

学完本章后，你可以：

- 能估计汉明球中码字的数量，并由此证明埃利亚斯-巴萨利戈界；
- 说一说在给定速率下列表解码器最多能纠正多少个错误，并解释为何没有任何码能表现得更好。
- 通过二元插值，求出里德-所罗门码中接近接收词的所有码字；
- 利用高重数的零点达到半径 $n - \sqrt{n(k - 1)}$，并选择参数；
- 求二元多项式$y - f(x)$的因式。

## 先决条件

本卷需要：汉明球（@def:chan-ball）、熵函数（@def:chan-entropy）、渐近界（@thm:cbd-asymptotic）、里德-所罗门码（@def:rsb-rs）和 Berlekamp-Welch 算法（@alg:bwd-welch）。A1 需要：柯西-施瓦茨不等式（@thm:cauchy-schwarz）和秩-零度定理（@thm:rank-nullity-maps）。A5 需要：除以首一多项式（@thm:pring-division）。根的重数在 S17（@def:pgr-multiplicity）。

与第8章一样，多项式 0 的次数为$-\infty$。码$\operatorname{RS}_q[n, k]$的点为$\alpha_1, \dots, \alpha_n$，其字母从1到$n$编号。
