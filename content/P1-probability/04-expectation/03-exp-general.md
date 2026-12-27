---
title: 一般定义
---

在公交站，当你到达时，一半的时间公交车已经在那里，此时你等待0分钟。否则，你等待的时间服从$[0, 10]$。等待时间$W$具有$\mathbb{P}(W = 0) = \frac12$，因此它没有密度。它取不可数多个值，所以也不是离散型的。其分布函数在0处有跳跃，并在$[0, 10]$上呈斜坡状。答案$\frac12 \cdot 0 + \frac12 \cdot 5 = 2.5$分钟是合理的，但我们的两个定义都无法给出这个结果。

我们需要一个适用于所有随机变量的定义。其思想类似于@sec:exp-densities中的公交车：将变量向下取整到网格上，取有限个加权平均值，然后让网格变得越来越细。亨利·勒贝格于1902年[@lebesgue1902]基于这一思想建立了积分，安德烈·柯尔莫哥洛夫于1933年[@kolmogorov1933]将其用于定义每个概率空间上的期望。

## 向下取整

对于$n = 1, 2, 3, \ldots$及一个实数$x \ge 0$，定义
$$ \psi_n(x) = \min\big(n, \ 2^{-n} \lfloor 2^n x \rfloor\big) . $$
所以$\psi_n$将$x$向下舍入到步长为$2^{-n}$的网格上，并在$n$处截断结果。函数$\psi_n$取有限个值$0, 2^{-n}, 2 \cdot 2^{-n}, \ldots, n$。有三条事实可由定义得出。

1. $0 \le \psi_n(x) \le x$.
2. $\psi_n(x) \le \psi_{n+1}(x)$，因为 $\lfloor 2^{n+1} x \rfloor \ge 2 \lfloor 2^n x \rfloor$。
3. $\psi_n(x) \to x$：对于$n \ge x$的情况不适用切割，且$0 \le x - \psi_n(x) < 2^{-n}$。

设$X \ge 0$为一个随机变量。则$X_n = \psi_n(X)$是取有限个值的随机变量。事件$\{X_n = n\}$是$\{X \ge n\}$，且对于$v = k 2^{-n} < n$，事件$\{X_n = v\}$是$\{v \le X < v + 2^{-n}\}$。因此$\mathbb{E}[X_n]$是有限和，由@def:expectation-discrete可知。根据上述三点，变量$X_n$随$n$增加而增大，并在每个结果下趋于$X$，且期望值$\mathbb{E}[X_n]$随$n$增加。

## 定义

::: definition def:expectation-general (随机变量的期望)
设$X \ge 0$为一个概率空间上的随机变量。其期望是极限
$$ \mathbb{E}[X] = \lim_{n \to \infty} \mathbb{E}[\psi_n(X)] \in [0, \infty] $$
一个递增序列。现在设$X$为任意随机变量，定义$X^+ = \max(X, 0)$和$X^- = \max(-X, 0)$，使得$X = X^+ - X^-$和$|X| = X^+ + X^-$成立。我们称$X$**可积**当$\mathbb{E}[|X|] < \infty$成立。则$\mathbb{E}[X^+]$和$\mathbb{E}[X^-]$为有限值，$X$的期望是
$$ \mathbb{E}[X] = \mathbb{E}[X^+] - \mathbb{E}[X^-] . $$
:::

::: lean def:expectation-general
:::

$X$的期望是$X$在$\Omega$上的$\mathbb{P}$积分，也记作$\int_\Omega X \, d\mathbb{P}$。每个$\mathbb{E}[\psi_n(X)]$仅使用概率$\mathbb{P}(a \le X < b)$和$\mathbb{P}(X \ge n)$。因此，期望仅取决于$X$的分布：具有相同分布的两个随机变量具有相同的期望，或两者均无。

为何是2的幂，且为何从下方开始？任何其他向下取整的方式，随着网格变细，都会得到相同的极限。这是下一个定理的第一部分，其证明需要N6的测度理论。第二部分说明新定义不会改变旧的答案，我们现在来证明这一点。

::: theorem thm:exp-general-agrees (一般期望扩展了两种情况)
1. 设$X \ge 0$为一个随机变量，设$Y_1 \le Y_2 \le \cdots$为取有限个值的随机变量，在每个结果下都趋近于$X$，且满足$Y_n \ge 0$。则$\mathbb{E}[Y_n] \to \mathbb{E}[X]$。（证明见N6。）
2. 一个离散随机变量可积，当且仅当它在@def:expectation-discrete意义下有期望，且这两个期望相等。
3. 具有密度的随机变量可积，当且仅当它在@def:expectation-density意义下有期望，且两个期望相等。
:::

::: proof
我们证明第2和第3部分。在每种情况下，我们首先说明$\mathbb{E}[X^+]$是正值上的和或积分。对$-X$的相同证明可得$\mathbb{E}[X^-]$，并由加法与减法得出结论。

第二部分：$X$取值为$x \in S$，其概率质量函数为$p_X$。当$\psi_n(X^+) = v$出现时，$X$取值为$x$中的某一个，概率为$\psi_n(x^+) = v$。由可数可加性，并且由于非负项的和可以任意分组，
$$ \mathbb{E}[\psi_n(X^+)] = \sum_{x \in S} \psi_n(x^+) \, p_X(x) . $$
每一项至多为 $x^+ p_X(x)$，所以 $\mathbb{E}[\psi_n(X^+)] \le \sum_x x^+ p_X(x)$。反之，设 $E \subseteq S$为有限值。则 $\mathbb{E}[\psi_n(X^+)] \ge \sum_{x \in E} \psi_n(x^+) \, p_X(x)$，且这个有限和趋于 $\sum_{x \in E} x^+ p_X(x)$。因此，对每个有限的 $E$都有 $\mathbb{E}[X^+] \ge \sum_{x \in E} x^+ p_X(x)$，因而对 $E$的上确界也成立。所以 $\mathbb{E}[X^+] = \sum_{x \in S} x^+ p_X(x)$，在 $[0, \infty]$中成立。

第3部分：$X$ 的密度为 $f$。对于 $v = k 2^{-n} < n$，我们有 $\mathbb{P}(\psi_n(X^+) = v) = \int_v^{v + 2^{-n}} f$，除了在 $v = 0$ 处，该事件还包含 $\{X < 0\}$。但在该点处其值为 $v = 0$，因此这部分对均值没有贡献。同样地，$\mathbb{P}(\psi_n(X^+) = n) = \int_n^\infty f$。由于 $\psi_n$ 在每一段上是常数，
$$ \mathbb{E}[\psi_n(X^+)] = \int_0^\infty \psi_n(x) f(x) \, dx . $$
由$\psi_n(x) \le x$得$\mathbb{E}[\psi_n(X^+)] \le \int_0^\infty x f(x) \, dx$。由$\psi_n(x) > x - 2^{-n}$在$[0, n)$上得
$$ \mathbb{E}[\psi_n(X^+)] \ge \int_0^n \psi_n(x) f(x) \, dx \ge \int_0^n x f(x) \, dx - 2^{-n} . $$
如$n \to \infty$，右边趋近于$\int_0^\infty x f(x) \, dx$，有限或无穷。所以$\mathbb{E}[X^+] = \int_0^\infty x f(x) \, dx$。
:::

::: lean thm:exp-general-agrees
:::

从现在开始，$\mathbb{E}[X]$表示@def:expectation-general的期望。当$X$是离散型时，我们用求和来计算它；当$X$有密度函数时，我们用积分来计算它。对于一个对所有随机变量都成立的定理，我们给出在这两种情况下的证明，并在需要一般性证明的地方标注为N6。

## 例子

::: example ex:exp-general-uniform (一个实例：从定义出发推导均匀分布)
设 $X$ 在 $[0, 1]$ 上服从均匀分布。对于 $n \ge 1$，$n$ 处的截断不适用，且当 $X \in [k 2^{-n}, (k + 1) 2^{-n})$ 时，$\psi_n(X) = k 2^{-n}$ 发生，其概率为 $2^{-n}$。所以
$$ \mathbb{E}[\psi_n(X)] = \sum_{k=0}^{2^n - 1} k 2^{-n} \cdot 2^{-n} = 2^{-2n} \cdot \frac{(2^n - 1) 2^n}{2} = \frac{1 - 2^{-n}}{2} \to \frac12 . $$
这些和从下方趋近于$\frac12$，正如@thm:exp-general-agrees所述。
:::

::: example ex:exp-general-bus (公交站)
等候时间$W$的分布为：当公交车到达时，发生$\psi_n(W) = v$，即在公交车到达且$v = 0$的情况下，或在无公交车到达且均匀等待时间向下取整为$v$的情况下。因此有$\mathbb{E}[\psi_n(W)] = \frac12 \cdot 0 + \frac12 \, \mathbb{E}[\psi_n(U)]$，其中$U$在$[0, 10]$上服从均匀分布。当$n \to \infty$趋近于$\frac12 \cdot 5 = 2.5$分钟时，这便是自然的答案。
:::

一个反例：具有 @sec:exp-densities 分布的随机变量 $X$ 不可积。@thm:exp-general-agrees 的第3部分给出 $\mathbb{E}[X^+] = \mathbb{E}[X^-] = \infty$。差值 $\infty - \infty$ 没有意义，且 $X$ 不存在期望。

::: pitfall pit:exp-integrable-both (可积需要两部分都有限。)
对于$X \ge 0$，“可积”和“$\mathbb{E}[X] < \infty$”含义相同。对于有正有负的变量，仅某些积分的极限有限是不够的：柯西分布的对称积分趋于0。可积要求$\mathbb{E}[X^+] < \infty$和$\mathbb{E}[X^-] < \infty$，这等价于$\mathbb{E}[|X|] < \infty$。
:::

::: check chk:exp-general
1. 计算 $\psi_1(x)$、$\psi_2(x)$ 和 $\psi_3(x)$ 的值，对应 $x = 1.7$。
2. 一个随机变量具有$\mathbb{E}[X^+] = 3$和$\mathbb{E}[X^-] = \infty$。它是否可积？是否有期望值？
3. 等待时间$W$以概率$\frac13$为0，否则呈速率1的指数分布。猜测$\mathbb{E}[W]$如@ex:exp-general-bus所示。
:::
