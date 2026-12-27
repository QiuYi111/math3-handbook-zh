---
title: 塔拉格兰不等式
---

有界差分不等式为$N$个变量提供大小为$\sqrt{N}$的窗口。塔拉格兰不等式给坐标赋予权重；对于可验证函数，它给出的窗口大小是函数值的平方根。

## 凸距离

设$\Omega = \Omega_1 \times \cdots \times \Omega_N$，其中$\Omega_i$为有限集合。对于$x, y \in \Omega$，令$u(x, y) \in \{0, 1\}^N$为满足以下条件的向量：当$x_i \ne y_i$时，第i个分量为$u(x, y)_i = 1$；当$x_i = y_i$时，第i个分量为$u(x, y)_i = 0$。我们用$|v|$表示$v \in \mathbb{R}^N$的欧几里得长度。

::: definition def:expo-convex-distance (凸距离)
设$A \subseteq \Omega$非空，且$x \in \Omega$。设$U_A(x) = \{u(x, y) : y \in A\}$，并令$V_A(x)$为$U_A(x)$中向量的凸组合构成的集合。从$x$到$A$的**凸距离**是
$$ d_T(x, A) = \min\{ |v| : v \in V_A(x) \} . $$
:::

::: lean def:expo-convex-distance
:::

集合$V_A(x)$是紧集，因此最小值存在。它也称为**塔拉格兰凸距离**。若$x \in A$，则$0 \in U_A(x)$且$d_T(x, A) = 0$。$V_A(x)$中的每个向量都位于$[0, 1]^N$中，所以$d_T(x, A) \le \sqrt{N}$。

::: example ex:expo-convex-two (一个点和网格中的三个点)
设$\Omega = \{1, \dots, 5\}^2$，$A = \{(1, 3), (3, 1), (5, 5)\}$，$x = (3, 3)$。点$A$给出向量$(1, 0)$、$(0, 1)$和$(1, 1)$。这些向量的凸包中离0最近的点是$(1/2, 1/2)$，所以$d_T(x, A) = 1/\sqrt{2}$，而$d_H(x, A) = 1$。@fig:expo-convex-distance展示了这两幅图。
:::

::: figure fig:expo-convex-distance {fig=d4-expo-convex-distance width=1}
(a) 两个各含5个点的空间的乘积、集合$A = \{(1, 3), (3, 1), (5, 5)\}$和点$x = (3, 3)$。(b) 分量向量$(1, 0)$、$(0, 1)$、$(1, 1)$——它们在$A$中的点与$x$不同的坐标处取1——它们的凸包，以及从0到凸包的最短线段，其长度为$1/\sqrt{2} \approx 0.7071$。从$x$到$A$的汉明距离为1。
:::

凸距离很大，恰好当存在一种坐标权重选择（一个长度为1的向量），使得$x$离$A$很远。下一个引理证明了这一说法的其中一个方向。

::: lemma lem:expo-weights (权重提供下界) {lean="none: Cauchy-Schwarz on the convex hull; the proof is long with the API of Mathlib"}
设$A \subseteq \Omega$非空，$x \in \Omega$，并设$a \in \mathbb{R}^N$对每个$i$和$|a| = 1$满足$a_i \ge 0$。则
$$ d_T(x, A) \ge \min_{y \in A} \sum_{i : x_i \ne y_i} a_i . $$
:::

::: proof
设$v = \sum_{y \in A} \mu_y u(x, y)$，其中$\mu_y \ge 0$和$\sum_y \mu_y = 1$。向量$a$与$u(x, y)$的内积为$\sum_{i : x_i \ne y_i} a_i$，所以向量$a$与$v$的内积至少是引理右边的$r$。由柯西-施瓦茨不等式，$|v| = |a| \, |v| \ge r$。这对每个$v \in V_A(x)$都成立。
:::

## 不等式

设$\xi = (\xi_1, \dots, \xi_N)$是$\Omega$中的一个随机点，其坐标相互独立。对于$A \subseteq \Omega$，我们记$\mathbb{P}(A)$为$\mathbb{P}(\xi \in A)$。下一个定理是**塔拉格兰不等式**。

::: theorem thm:expo-talagrand (塔拉格兰不等式) {lean="none: Talagrand's inequality is not in Mathlib; the induction is long"}
设 $A \subseteq \Omega$ 与 $\mathbb{P}(A) > 0$。则
$$ \mathbb{E}\big[ e^{d_T(\xi, A)^2/4} \big] \le \frac{1}{\mathbb{P}(A)} , $$ {#eq:expo-talagrand-moment}
并且对于每一个$t \ge 0$，
$$ \mathbb{P}(A) \, \mathbb{P}\big( d_T(\xi, A) \ge t \big) \le e^{-t^2/4} . $$ {#eq:expo-talagrand}
:::

证明需要一个来自微积分的事实。

::: lemma lem:expo-exponent (归纳法的一个上界) {lean="none: a real inequality whose proof is a case study of a function; the proof is long"}
对$0 \le r \le 1$，存在$\lambda \in [0, 1]$使得$r^{-\lambda} e^{(1 - \lambda)^2/4} \le 2 - r$，其中当$r = 0$时$r^{-0} = 1$也成立。
:::

::: proof
若$r \le e^{-1/2}$，取$\lambda = 0$。则$e^{1/4} \approx 1.2840$且$2 - r \ge 2 - e^{-1/2} \approx 1.3935$。若$e^{-1/2} < r \le 1$，令$r = e^{-y}$，其中$0 \le y < 1/2$，并取$\lambda = 1 - 2y$。则$r^{-\lambda} e^{(1 - \lambda)^2/4} = e^{y - 2y^2 + y^2} = e^{y - y^2}$，我们必须证明$h(y) = \ln(2 - e^{-y}) - y + y^2 \ge 0$。这里$h(0) = 0$且$h'(y) = e^{-y}/(2 - e^{-y}) - 1 + 2y$，所以$h'(0) = 0$。令$w = e^{-y} \in (0, 1]$，则
$$ h''(y) = 2 - \frac{2w}{(2 - w)^2} = \frac{2 \big( (2 - w)^2 - w \big)}{(2 - w)^2} = \frac{2 (1 - w)(4 - w)}{(2 - w)^2} \ge 0 . $$
所以$h'$从$h'(0) = 0$起递增，且对$y \ge 0$有$h \ge h(0) = 0$。
:::

::: proof
我们对$N$用归纳法证明@eq:expo-talagrand-moment。马尔可夫不等式随后给出@eq:expo-talagrand，因为
$$ \mathbb{P}\big( d_T(\xi, A) \ge t \big) = \mathbb{P}\big( e^{d_T(\xi, A)^2/4} \ge e^{t^2/4} \big) \le e^{-t^2/4} \, \mathbb{E}\big[ e^{d_T(\xi, A)^2/4} \big] . $$

设$N = 1$，并设$q = \mathbb{P}(A)$。则$d_T(x, A)$在$x \in A$时为0，在$x \notin A$时为1。由于$e^{1/4} \le 2$和$(1 - q)^2 \ge 0$，
$$ \mathbb{E}\big[ e^{d_T(\xi, A)^2/4} \big] = q + (1 - q) e^{1/4} \le 2 - q \le \frac{1}{q} . $$

设 $N \ge 1$，假设该命题对 $N$成立，且设 $\Omega = \Omega' \times \Omega_{N+1}$满足 $\Omega' = \Omega_1 \times \cdots \times \Omega_N$。写出 $x = (x', \omega)$和 $\xi = (\xi', \xi_{N+1})$，并令 $\mathbb{P}'$为 $\xi'$的分布律。对于 $\omega \in \Omega_{N+1}$，令 $A_\omega = \{y' : (y', \omega) \in A\}$，并令 $B = \bigcup_\omega A_\omega$为 $A$在 $\Omega'$上的投影。

首先比较距离。设$y' \in B$，且$(y', \omega'') \in A$。则$u(x, (y', \omega''))$等于在$u(x', y')$后接一个0或1，因此每个坐标都不超过$(u(x', y'), 1)$的对应坐标。若$y' \in A_\omega$，则$u(x, (y', \omega)) = (u(x', y'), 0)$。设$s \in V_B(x')$；若$A_\omega \ne \emptyset$，则设$t \in V_{A_\omega}(x')$，并取$0 \le \lambda \le 1$。取凸组合后，$V_A(x)$中包含向量$v$，其每个坐标满足$0 \le v_i \le w_i$，其中$w = ((1 - \lambda) s + \lambda t, \, 1 - \lambda)$。由于$|\cdot|^2$是凸的，
$$ d_T(x, A)^2 \le |w|^2 \le (1 - \lambda)^2 + (1 - \lambda) |s|^2 + \lambda |t|^2 . $$
用最佳的$s$和$t$，
$$ d_T(x, A)^2 \le (1 - \lambda)^2 + (1 - \lambda) \, d_T(x', B)^2 + \lambda \, d_T(x', A_\omega)^2 , $$ {#eq:expo-talagrand-step}
并且对于$\lambda = 0$，当$A_\omega = \emptyset$时也成立。

现在固定$\omega$，令$r = \mathbb{P}'(A_\omega)/\mathbb{P}'(B)$。它位于$[0, 1]$中，因为$A_\omega \subseteq B$和$\mathbb{P}'(B) \ge \mathbb{P}(A) > 0$。按@lem:expo-exponent选取$\lambda$，当$r = 0$时取$\lambda = 0$。对@eq:expo-talagrand-step，取指数再除以4，并关于$\xi'$求平均。对于$0 < \lambda < 1$，由霍尔德不等式（N6，@thm:lsp-holder），取指数$1/(1 - \lambda)$和$1/\lambda$，得到
$$ \mathbb{E}\big[ e^{d_T((\xi', \omega), A)^2/4} \big] \le e^{(1 - \lambda)^2/4} \, \mathbb{E}\big[ e^{d_T(\xi', B)^2/4} \big]^{1 - \lambda} \, \mathbb{E}\big[ e^{d_T(\xi', A_\omega)^2/4} \big]^{\lambda} , $$
而对$\lambda = 0$和$\lambda = 1$，不使用霍尔德不等式也同样成立。由关于$N$的命题，右边至多为
$$ e^{(1 - \lambda)^2/4} \, \mathbb{P}'(B)^{-(1 - \lambda)} \, \mathbb{P}'(A_\omega)^{-\lambda} = \frac{r^{-\lambda} e^{(1 - \lambda)^2/4}}{\mathbb{P}'(B)} \le \frac{1}{\mathbb{P}'(B)} \Big( 2 - \frac{\mathbb{P}'(A_\omega)}{\mathbb{P}'(B)} \Big) . $$
坐标$\xi_{N+1}$独立于$\xi'$，且$\mathbb{P}(A) = \sum_\omega \mathbb{P}(\xi_{N+1} = \omega) \, \mathbb{P}'(A_\omega)$成立。所以关于$\omega$取平均得到
$$ \mathbb{E}\big[ e^{d_T(\xi, A)^2/4} \big] \le \frac{1}{\mathbb{P}'(B)} \Big( 2 - \frac{\mathbb{P}(A)}{\mathbb{P}'(B)} \Big) = \frac{q (2 - q)}{\mathbb{P}(A)} \le \frac{1}{\mathbb{P}(A)} , $$
用$q = \mathbb{P}(A)/\mathbb{P}'(B) \in (0, 1]$，因为$q (2 - q) = 1 - (1 - q)^2$。
:::

该不等式说明，概率为$1/2$的集合几乎处处都在一个有界的凸距离之内：$\mathbb{P}(d_T(\xi, A) \ge t) \le 2 e^{-t^2/4}$。这一界中不含$N$。汉明距离要得到同样的结论，需要半径$\sqrt{N}$（@thm:expo-cube）。

## 可验证函数

对于大值只有小见证的函数，凸距离就发挥作用了。

::: definition def:expo-certifiable (可验证函数)
函数$f \colon \Omega \to \{0, 1, 2, \dots\}$称为**可验证函数**，如果对每个$y \in \Omega$和每个满足$f(y) \ge s$的整数$s \ge 1$，都存在集合$I \subseteq [N]$满足$|I| \le s$，使得对每个$z \in \Omega$都有$f(z) \ge s$，只需$z_i = y_i$对所有$i \in I$成立。
:::

::: lean def:expo-certifiable
:::

$y$在$I$中的坐标就能证明$f \ge s$，无论其他坐标如何。最长递增子序列的长度是可验证的：递增子序列的$s$项证明其长度至少为$s$。图$G(n, p)$的边数是可验证的，以$s$对$s$边作为证书。

::: theorem thm:expo-certifiable (可验证函数的集中性) {lean="none: rests on thm:expo-talagrand"}
设$f$可验证，且当$x$与$x'$只有一个坐标不同时$|f(x) - f(x')| \le 1$，并设$X = f(\xi)$。对每个整数$b \ge 1$和每个$t > 0$，
$$ \mathbb{P}\big( X \le b - t\sqrt{b} \big) \, \mathbb{P}(X \ge b) \le e^{-t^2/4} . $$ {#eq:expo-certifiable}
:::

::: proof
设$A = \{x : f(x) \le b - t\sqrt{b}\}$。若$\mathbb{P}(A) = 0$，则无需证明，故设$\mathbb{P}(A) > 0$。我们证明$f(y) \ge b$蕴含$d_T(y, A) \ge t$。则$\mathbb{P}(X \ge b) \le \mathbb{P}(d_T(\xi, A) \ge t)$，由@thm:expo-talagrand得到@eq:expo-certifiable。

设$f(y) \ge b$，并设$I$是$s = b$的一个证明。若$I = \emptyset$，则$f \ge b$处处成立且$A = \emptyset$，这为假。所以$I \ne \emptyset$。对$i \in I$设$a_i = 1/\sqrt{|I|}$，对$i \notin I$设$a_i = 0$使$|a| = 1$。设$z \in A$，并让$z'$在$I$上与$y$一致，在$I$之外与$z$一致。则$f(z') \ge b$。点$z'$和$z$在$k$坐标上相差$i \in I$，其中$y_i \ne z_i$，故$f(z') \le f(z) + k$。因此$k \ge b - f(z) \ge t\sqrt{b}$，且
$$ \sum_{i : y_i \ne z_i} a_i = \frac{k}{\sqrt{|I|}} \ge \frac{t \sqrt{b}}{\sqrt{b}} = t , $$
因为$|I| \le b$。这对每个$z \in A$都成立，所以由@lem:expo-weights可得$d_T(y, A) \ge t$。
:::

回忆一下，$X$的中位数指的是一个数$m$，满足$\mathbb{P}(X \le m) \ge 1/2$和$\mathbb{P}(X \ge m) \ge 1/2$。取整数值的$X$有整数中位数：使$\mathbb{P}(X \le m) \ge 1/2$成立的最小整数$m$，对此有$\mathbb{P}(X \ge m) = 1 - \mathbb{P}(X \le m - 1) > 1/2$。

::: corollary cor:expo-median (中位数附近的集中) {lean="none: rests on thm:expo-certifiable"}
设$f$和$X$如@thm:expo-certifiable所述，设$m$是$X$的整数中位数，并设$t > 0$。

1. 若$m \ge 1$，则$\mathbb{P}(X \le m - t\sqrt{m}) \le 2 e^{-t^2/4}$。
2. 若$b \ge 1$是整数且$b - t\sqrt{b} \ge m$，则$\mathbb{P}(X \ge b) \le 2 e^{-t^2/4}$。
:::

::: proof
1. 在@eq:expo-certifiable中取$b = m$，并除以$\mathbb{P}(X \ge m) \ge 1/2$。
2. 这里$\mathbb{P}(X \le b - t\sqrt{b}) \ge \mathbb{P}(X \le m) \ge 1/2$。用@eq:expo-certifiable除以它。
:::

两条尾部的尺度都是$\sqrt{m}$，而不是$\sqrt{N}$。窗口不对称：第2部分取$b = m + u$时需要$u \ge t\sqrt{m + u}$，所以上尾的尺度是$\sqrt{m + u}$。

::: check chk:expo-talagrand
1. 设$A = \{y\}$是一个点。证明$d_T(x, A) = \sqrt{d_H(x, y)}$。
2. $G(n, p)$的孤立顶点数，作为$N$对的指示变量的函数，是可验证函数吗？
3. 设$X$是$N$次公平抛硬币中正面出现的次数，它是抛掷结果的函数。它是可验证的吗？@cor:expo-median对它的结论是什么？
:::
