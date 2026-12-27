---
title: 正常函数与不动点
---

许多由递归定义在序数上的函数有两个性质：它们严格递增，并且在极限序数处取前面所有值的上确界。这类函数有不动点，而不动点在后文中经常出现。第5章中的$\varepsilon$数是$\alpha \mapsto \omega^\alpha$的不动点；第9章中，正常函数的不动点构成闭无界集。

## 正常函数

::: definition def:tfr-normal (正常函数)
若从序数到序数的类函数$f$满足以下条件，则称它为**正常函数**：
1. 它是严格递增的：$\alpha < \beta$蕴含$f(\alpha) < f(\beta)$；
2. 它是连续的：$f(\lambda) = \sup_{\beta < \lambda} f(\beta)$对每个极限序数$\lambda$。
:::

::: lean def:tfr-normal
:::

“连续”这个词有其原因：在序数上的顺序拓扑中，条件2就是通常意义上的连续性。@fig:tfr-normal绘制了一个正常函数在实直线上的模型：一个不跃变、位于或高于对角线的递增图形。

::: figure fig:tfr-normal {fig=f3-tfr-normal width=0.6}
正常函数$f$在实数轴上的模型。它的图像用彩色画出，向上递增且没有跳跃。由@ex:tfr-increasing可知，它位于对角线$y = \alpha$上或上方。它在不动点处与对角线相交，即在$f(\beta) = \beta$的位置。
:::

::: example ex:tfr-normal-examples (是正常函数吗)
1. 对每个序数$\gamma$，@ex:tfr-ordinal-sum中的映射$\alpha \mapsto \gamma + \alpha$是正常函数。由极限法则可知它是连续的。由@prop:tfr-induction-three可知它在$\beta$上严格递增。命题$\gamma + \alpha < \gamma + \beta$对所有$\alpha < \beta$成立，在$0$时成立。它由$\gamma + \beta < (\gamma + \beta) + 1$传递到$\beta + 1$；并且它传递到极限序数$\lambda$，因为每个$\alpha < \lambda$都满足$\alpha + 1 < \lambda$和$\gamma + \alpha < \gamma + (\alpha + 1) \le \gamma + \lambda$。
2. 后继映射$\alpha \mapsto \alpha + 1$严格递增，但不是正常函数。在极限序数$\omega$处，$\sup_{n < \omega} (n + 1) = \omega$；而在$\omega$处的值是$\omega + 1$。
3. 恒等式$\alpha \mapsto \alpha$是正常的，且每个序数都是一个不动点。
:::

由@ex:tfr-increasing可知，正常函数$f$对每个$\alpha$都满足$\alpha \le f(\alpha)$。不动点是满足$f(\beta) = \beta$的序数$\beta$，也就是图像与对角线相交的地方。

## 不动点定理

::: theorem thm:tfr-fixed-point (正常函数的不动点)
设$f$为一个正常函数，$\alpha$为一个序数。
1. 序数$\beta = \sup_{n < \omega} f^n(\alpha)$是$f$的不动点，而且是不小于$\ge \alpha$的最小不动点。
2. $f$的任意非空不动点集合的上确界仍是一个不动点。

因此，$f$的不动点构成一个无上界的类，并且对集合的上确界封闭。
:::

::: lean thm:tfr-fixed-point
:::

以下是第1部分的证明思路，@fig:tfr-fixed-point-chain对此作了图示。由@ex:tfr-increasing可知，迭代值$\alpha \le f(\alpha) \le f^2(\alpha) \le \dots$递增。若其中两项相等，比如$f^{n+1}(\alpha) = f^n(\alpha)$，那么$f^n(\alpha)$是不动点，序列到此停止。若各项都不相等，迭代值就严格递增，其上确界$\beta$是极限序数。由连续性可得
$$ f(\beta) = \sup_{\gamma < \beta} f(\gamma) = \sup_{n < \omega} f(f^n(\alpha)) = \sup_{n < \omega} f^{n+1}(\alpha) = \beta . $$
中间的等式成立，是因为每个$\gamma < \beta$都小于某个$f^n(\alpha)$。在@exr:tfr-fixed-point-proof中你会核对细节，证明$\beta$是不小于$\alpha$的最小不动点，并证明第2部分。

::: figure fig:tfr-fixed-point-chain {fig=f3-tfr-fixed-point-chain width=0.62}
在实数轴上的模型中，迭代值$\alpha$、$f(\alpha)$、$f(f(\alpha))$等，画成$f$的图像与对角线之间的阶梯。迭代值不断上升，逼近其上确界$\beta$，那里图像与对角线相交：$f(\beta) = \beta$。
:::

定理的第2部分需要不动点集合的上确界。不动点不构成一个集合：由第1部分可知，每个序数之上都有一个不动点，所以由@prop:wo-bounded可知，它们构成一个真类。

## $\alpha \mapsto \omega + \alpha$的第一个不动点

设$f(\alpha) = \omega + \alpha$；由@ex:tfr-normal-examples可知它是正常函数。由@thm:tfr-fixed-point可知，它的最小不动点是$\beta = \sup_n f^n(0)$。迭代值为
$$ 0 , \quad \omega , \quad \omega + \omega = \omega \cdot 2 , \quad \omega + \omega \cdot 2 = \omega \cdot 3 , \quad \dots $$
这里$\omega \cdot k$是$k$个$\omega$依次排列的序型，如第3章所述；$\omega + \omega \cdot k = \omega \cdot (k + 1)$则是在前面再加一个。因此$\beta = \sup_k \omega \cdot k$。在平面图@fig:wo-lex-plane中，$\omega \cdot k$是前$k$行的所有点，其上确界是$\omega \times \omega$按字典序排成的整体，即序数$\omega^2$。

因此，满足$\omega + \beta = \beta$的最小序数是$\beta = \omega^2$。更小的序数都不是不动点。设$\gamma < \omega^2$，并令$k$为满足$\gamma < \omega \cdot (k + 1)$的最小自然数。于是$\omega \cdot k \le \gamma$；又因为$f$递增，所以$f(\gamma) \ge f(\omega \cdot k) = \omega \cdot (k + 1) > \gamma$。用第5章的算术可以证明，$f$的不动点恰好是满足$\beta \ge \omega^2$的序数。

::: check chk:tfr-normal
1. 映射$\alpha \mapsto \alpha + 2$是正常函数吗？按$\alpha < \omega$取$f(\alpha) = \alpha$、按$\alpha \ge \omega$取$f(\alpha) = \alpha + 1$的映射是正常函数吗？
2. 对于$f(\alpha) = \omega + \alpha$，对每个$n \le 3$计算迭代值$f^n(1)$。它们的上确界是多少？
3. 当迭代值严格递增时，为什么$\beta = \sup_n f^n(\alpha)$是极限序数？
:::
