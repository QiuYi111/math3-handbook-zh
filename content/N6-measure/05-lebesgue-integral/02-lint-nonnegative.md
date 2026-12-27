---
title: 非负函数
---

像$f(x) = x$这样的函数在$[0, 1]$上取无穷多个值，所以它不是简单函数。但有许多简单函数位于它下方，它们的积分是$f$下方面积的下界。在@fig:lint-sup中，有三个这样的函数上升并填满该面积。$f$的积分是这些下界中的最佳者。

::: figure fig:lint-sup {fig=n6-lint-sup width=0.8}
函数$f(x) = 1 + \sin(3x)/2 + x/4$在$[0, 3]$上，以及它下方@thm:mfn-simple-approx的阶梯函数$\varphi_1 \le \varphi_2 \le \varphi_3$，随着$n$增大，画得越来越深。每个阶梯函数都填满$f$下方更多的面积。它们的积分分别约为$2.77$、$4.07$和$4.27$，而$f$下方的面积约为$4.44$。
:::

## 定义

::: definition def:lint-nonnegative (非负函数的积分)
设$f : X \to [0, \infty]$在测度空间$(X, \mathcal{A}, \mu)$上可测。$f$关于μ的**积分**是
$$ \int f \, d\mu = \sup \Big\{ \int \varphi \, d\mu : \varphi \text{ simple}, \ 0 \le \varphi \le f \Big\} \in [0, \infty] . $$
:::

我们也写作$\int_X f \, d\mu$或$\int f(x) \, d\mu(x)$，对于勒贝格测度，写作$\int f \, dm$或$\int f(x) \, dx$。若$f$是简单函数，则由@prop:lint-well-defined的第3部分可知，上确界在$\varphi = f$处达到，因此两种定义一致。由此立刻得到两条规则。若$0 \le f \le g$，则每个简单函数$\varphi \le f$也小于等于$g$，所以$\int f \, d\mu \le \int g \, d\mu$。对于常数$c > 0$，位于$cf$下方的简单函数就是满足$\varphi \le f$的函数$c\varphi$，因此$\int cf \, d\mu = c \int f \, d\mu$。

这个定义按原样不太好用：上确界要在一个很大的函数族中取。下一个定理说明，只需一个序列就够了。

## 主要引理

::: theorem thm:lint-simple-increasing (递增的简单函数趋近于积分)
设$\varphi_1 \le \varphi_2 \le \dots$是简单函数，满足$\varphi_n \ge 0$，且对每个$x \in X$，设$\varphi_n(x) \to f(x)$。则
$$ \int \varphi_n \, d\mu \uparrow \int f \, d\mu . $$
:::

::: proof
由@thm:mfn-limits可知，函数$f$可测。积分$\int \varphi_n$递增且不超过$\int f$，所以它们有极限$L \le \int f$。

另一个方向：固定简单函数$\psi$，满足$0 \le \psi \le f$，再取数$t \in (0, 1)$。令$E_n = \{x : \varphi_n(x) \ge t \psi(x)\}$。这些集合可测，且随$n$增大而增大，因为$\varphi_n$递增。它们的并集是$X$。确实，若$\psi(x) = 0$，则$x \in E_1$。若$\psi(x) > 0$，则$t \psi(x) < \psi(x) \le f(x)$，且$\varphi_n(x) \to f(x)$，所以当$n$足够大时，$\varphi_n(x) \ge t \psi(x)$。

由于$\varphi_n \ge t \psi \mathbf{1}_{E_n}$，由@prop:lint-well-defined的第2和第3部分可得
$$ \int \varphi_n \, d\mu \ge t \int \psi \mathbf{1}_{E_n} \, d\mu = t \, \nu(E_n) , $$
其中$\nu(E) = \int \psi \mathbf{1}_E \, d\mu$是@sec:lint-simple的测度。由$\nu$（@thm:salg-continuity）的连续性，得$\nu(E_n) \to \nu(X) = \int \psi \, d\mu$。因此$L \ge t \int \psi \, d\mu$。令$t \to 1$，再对$\psi$取上确界，得$L \ge \int f \, d\mu$。
:::

数$t < 1$很重要。没有它，集合$\{\varphi_n \ge \psi\}$未必会增大到$X$：取$\varphi_n = (1 - \frac1n) \mathbf{1}_{[0, 1]}$和$\psi = \mathbf{1}_{[0, 1]}$，每个这样的集合都缺少$[0, 1]$。

利用@thm:mfn-simple-approx中的阶梯函数，该定理给出了一个方法。对$[0, 1]$上的$f(x) = x$，阶梯函数$\varphi_n$在$[k 2^{-n}, (k + 1) 2^{-n})$上取值为$k 2^{-n}$，其中$0 \le k < 2^n$。所以
$$ \int \varphi_n \, dm = \sum_{k=0}^{2^n - 1} \frac{k}{2^n} \cdot \frac{1}{2^n} = \frac{(2^n - 1) 2^n}{2 \cdot 4^n} = \frac{1 - 2^{-n}}{2} \to \frac12 . $$
所以$\int_{[0, 1]} x \, dx = \frac12$，如同N1中一样，这些和从下方趋近于它，正如定理所述。

## 可加性

@def:lint-nonnegative中的上确界并不能立刻看出和的积分等于积分的和。主要引理可以做到这一点。

::: theorem thm:lint-additive (可加性)
设$f, g : X \to [0, \infty]$可测，则$\int (f + g) \, d\mu = \int f \, d\mu + \int g \, d\mu$。
:::

::: proof
设$\varphi_n$和$\psi_n$分别是$f$和$g$由@thm:mfn-simple-approx给出的阶梯函数。简单函数$\varphi_n + \psi_n$递增，并且逐点趋于$f + g$。由@thm:lint-simple-increasing应用三次，以及@prop:lint-well-defined的第2部分，得
$$ \int (f + g) \, d\mu = \lim_n \int (\varphi_n + \psi_n) \, d\mu = \lim_n \int \varphi_n \, d\mu + \lim_n \int \psi_n \, d\mu = \int f \, d\mu + \int g \, d\mu . $$
:::

由归纳法，有限个非负可测函数的积分等于它们各自的积分之和。第六章从有限和推广到级数，从阶梯函数推广到任意递增序列。这就是单调收敛定理，其证明始于@thm:lint-simple-increasing。

::: check chk:lint-nonnegative
1. 对$[0, 1]$上$f(x) = 2x$的阶梯函数，计算$\int \varphi_n \, dm$，并求极限。
2. 设$f \ge 0$可测且$\int f \, d\mu = 0$，又设$g$可测且$0 \le g \le f$。求$\int g \, d\mu$。
3. 设$\varphi_n = \mathbf{1}_{[0, n]}$在$\mathbb{R}$上。@thm:lint-simple-increasing对$\int \mathbf{1}_{[0, \infty)} \, dm$说明了什么？
:::
