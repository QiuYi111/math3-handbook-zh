---
title: 编码与距离
---

## 具有窗口的码

**滑动块码**的窗口为$n$，是指一个映射$\varphi : A^{\mathbb{Z}} \to B^{\mathbb{Z}}$，其形式为$\varphi(x)_i = f(x_{i-n}, \dots, x_{i+n})$，其中$f : A^{2n+1} \to B$是函数，$A$和$B$是有限字母表。这样的映射是连续的，并且$\varphi \sigma = \sigma \varphi$。所以对每个不变测度$\mu$，它都是到$B^{\mathbb{Z}}$的因子映射，像测度为$\varphi_*\mu$。

设$p$和$q$分别是@sec:orn-opening在字母表$A$和$B$上的分布。设$\varphi$是它们移位之间的同构，它几乎处处与一个滑动块码$f$一致，其逆也几乎处处与一个滑动块码$g$一致。满足$g(f(x)) = x$的$x$构成闭集，测度为$1$。每个柱集都有正测度，所以该集合是稠密的。因此对每个$x$都有$g(f(x)) = x$，同样对每个$y$都有$f(g(y)) = y$。所以$f$是与$\sigma$交换的双射，并把$\sigma$的不动点映到$\sigma$的不动点。这些是常文本，一边是$4$，另一边是$5$，矛盾。

窗口仍然可以接近梅沙尔金的编码。它只在搭档位于窗口之外的地方失效，例如@fig:orn-code。

::: figure fig:orn-code {fig=n16-orn-code width=0.95}
@ex:orn-twenty的文本及其像。标记标出的是来自图块外部的比特。
:::

::: proposition prop:orn-window (窗口的误差)
设$\varphi$为梅沙尔金的编码，$\psi : A^{\mathbb{Z}} \to B^{\mathbb{Z}}$为窗口为$n \ge 1$的滑动块码。则
$$ p^{\mathbb{Z}} \{ \varphi(x)_0 \ne \psi(x)_0 \} \ge \tfrac14 u_n , $$ {#eq:orn-window}
用$u_n$的@eq:orn-open。对于其中一个这样的$\psi$，成立等式。
:::

::: proof
设$E$为这样的事件：位置$0$处有一个右括号，在它前面的$n$个位置里没有搭档。由@lem:orn-open可知，它的概率为$\frac12 u_n$。在$E$上，$\varphi(x)_0$的第一个比特是某位置$i < -n$处的比特。固定类型。那么这个比特是公平的，且与窗口内的比特独立。所以$\psi(x)_0$出错的概率至少是$\frac12$。要达到等号，令$\psi$在窗口看得到的地方使用搭档，其他地方用比特$0$代替。
:::

对于$n = 10, 100, 1000$，最小误差是$0.0615$，$0.0199$和$0.0063$。若误差缩小为十分之一，窗口必须是$100$倍长（@fig:orn-open）。

::: figure fig:orn-open {fig=n16-orn-open width=0.85}
括号在$n$个位置内没有配对的概率$u_n$，其中$n$从$1$取到$10^4$。两个坐标轴都是对数刻度。这些点沿着直线$\sqrt{2/(\pi n)}$分布。
:::

## 过程之间的距离

两个过程若能并行运行，且它们的符号仅在少数位置上不同，则称这两个过程接近。

::: definition def:orn-dbar (d-bar 距离)
设$\mu$和$\nu$是$A^{\mathbb{Z}}$上移位的不变测度，且$A$有限。它们的**d-bar距离**$\bar d(\mu, \nu)$是$\lambda \{ (x, y) : x_0 \ne y_0 \}$在所有在$\sigma \times \sigma$下不变、且在两个坐标下的像分别为$\mu$和$\nu$的$A^{\mathbb{Z}} \times A^{\mathbb{Z}}$上的测度$\lambda$中的最小值。
:::

存在一个最小值。乘积$\mu \times \nu$是测度$\lambda$之一。图像上的条件是连续函数的积分方程，因此由@prop:uqe-set可知，测度$\lambda$构成一个紧集。集合$\{ x_0 \ne y_0 \}$既是开集又是闭集，所以其测度是$\lambda$的连续函数。

若$\bar d(\mu, \nu) = 0$，则$x_0 = y_0$几乎必然成立，针对最优的$\lambda$。由不变性可知$x = y$几乎必然成立，且$\mu = \nu$。距离具有对称性，而@exr:orn-triangle证明了三角不等式。若$\varphi$和$\psi$是从一个系统$(X, \mu, T)$到$A^{\mathbb{Z}}$的两个因子映射，则$(\varphi, \psi)_*\mu$是测度$\lambda$之一。因此$\bar d(\varphi_*\mu, \psi_*\mu) \le \mu \{ \varphi(x)_0 \ne \psi(x)_0 \}$。

::: proposition prop:orn-dbar-iid (独立符号)
设$p$和$q$是$A$上的两个分布。则$\bar d(p^{\mathbb{Z}}, q^{\mathbb{Z}}) = \frac12 \sum_{a \in A} \lvert p(a) - q(a) \rvert$。
:::

右边是$p$与$q$的总变差距离。

::: proof
*下界。* 对定义中的每个$\lambda$，数对$(x_0, y_0)$是$p$与$q$的一个耦合。由@lem:coupling-inequality和@prop:markov-tv-formula，$x_0 \ne y_0$的概率至少是右边的值。

*上界。* 设$r(a) = \min(p(a), q(a))$和$m = \sum_a r(a)$。我们如下选取一对$(a, b)$。以概率$m$，从分布$r / m$中取$a$，并令$b = a$。以概率$1 - m$，独立地从$(p - r)/(1 - m)$中取$a$，从$(q - r)/(1 - m)$中取$b$。若$m$为$0$或$1$，只出现一种情形。此时$a$的分布是$r + (p - r) = p$，$b$的分布是$q$。在第二种情形中$a \ne b$，因为$p - r$和$q - r$在同一个符号上不会同时为正。由于$\lvert p - q \rvert = p + q - 2r$，$a \ne b$的概率是$1 - m = \frac12 \sum_a \lvert p(a) - q(a) \rvert$。设$w$为该数对的分布。数对序列上的测度$w^{\mathbb{Z}}$是不变的，在两个坐标下的像分别是$p^{\mathbb{Z}}$和$q^{\mathbb{Z}}$。
:::

对于分布$(0.5, 0.5)$和$(0.6, 0.4)$，距离是$0.1$。@fig:orn-dbar展示了最佳耦合。

::: figure fig:orn-dbar {fig=n16-orn-dbar width=0.95}
左：$(0.5, 0.5)$和$(0.6, 0.4)$的最佳耦合，把尽可能多的质量放在相等的符号上。右：由这个耦合得到的两段文本。标记标出它们不同的位置。
:::

## 在这个距离下，熵是连续的

::: proposition prop:orn-dbar-entropy (熵与距离)
设$A$有$k \ge 2$个符号，且设$\delta = \bar d(\mu, \nu)$。则
$$ \lvert h_\mu(\sigma) - h_\nu(\sigma) \rvert \le H(\delta, 1 - \delta) + \delta \log(k - 1) . $$ {#eq:orn-dbar-entropy}
:::

::: proof
取一个使$\lambda$达到最小值的测度。设$\xi$是按$x_0$的划分，设$\eta$是按$y_0$的划分，设$\zeta$是分成$\{ x_0 = y_0 \}$及其补集的划分。由@thm:kse-kolmogorov-sinai知，$\sigma$在$\mu$下的熵等于按$x_0$划分的熵。它只依赖于圆柱集的测度，因此等于$h_\lambda(\sigma \times \sigma, \xi)$。同样$h_\nu(\sigma) = h_\lambda(\sigma \times \sigma, \eta)$。由@prop:kse-rate的第3部分可知，差$h_\mu(\sigma) - h_\nu(\sigma)$至多为$H(\xi \mid \eta) \le H(\xi \vee \zeta \mid \eta)$。由@eq:kse-chain知，最后一个数是$H(\zeta \mid \eta) + H(\xi \mid \eta \vee \zeta)$。第一项至多为$H(\zeta) = H(\delta, 1 - \delta)$。对于第二项，考虑$\eta \vee \zeta$的一个单元。若$x_0 = y_0$在其上成立，则$x_0$在该单元上已知。若不然，$x_0$至多有$k - 1$个取值，且它在单元上的熵至多为$\log(k - 1)$。第二类单元的总测度为$\delta$。现在交换$\mu$和$\nu$。
:::

这个证明中$H(\xi \mid \eta)$的上界是Fano不等式。@eq:orn-dbar-entropy的右边随$\delta$趋于$0$。对上面两个硬币，熵相差$0.029$比特，而上界为$H(0.1, 0.9)$，即$0.469$比特。

::: check chk:orn-codes
1. 映射$\varphi(x)_i = x_{i+3}$是$p$的移位与其自身的同构。它是一个滑动块码吗？它的逆是什么？
2. 计算$\bar d$在$(\frac12, \frac14, \frac14)$和$(\frac14, \frac14, \frac12)$的移位下的值。
3. 设$\nu$是$\{0, 1\}^{\mathbb{Z}}$上的不变测度，熵为$0$。证明它到$(\frac12, \frac12)$的移位的距离为$\frac12$。
:::
