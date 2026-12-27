---
title: Pinsker 不等式
---

$0.03$比特的发散看起来很小。但它对我们能观察到的事件意味着什么？在$p$和$q$下，一个事件的概率最多可以相差多少？

P1 用全变差$d_{TV}(p, q)$来衡量，即$\lvert p(A) - q(A) \rvert$对所有集合$A \subseteq \mathcal{X}$的最大值。由@prop:markov-tv-formula，它等于所有$\lvert p(x) - q(x) \rvert$之和的一半，且集合$A = \{x : p(x) > q(x)\}$取到该值。

::: theorem thm:mutu-pinsker (Pinsker 不等式) {lean="none: not in Mathlib"}
对所有在$\mathcal{X}$上的分布$p$和$q$，
$$ D(p \,\Vert\, q) \ge \frac2{\ln 2} \, d_{TV}(p, q)^2 . $$ {#eq:mutu-pinsker}
如果$\mathcal{X}$至少有两个元素，则常数$\frac2{\ln 2} = 2.885$是对所有$p$和$q$都成立的最大常数。
:::

::: proof
两点就够了。设$A = \{x : p(x) > q(x)\}$，$a = p(A)$和$b = q(A)$。则$d_{TV}(p, q) = a - b$。由@thm:mutu-divergence-processing，得$D(p \,\Vert\, q) \ge d(a \,\Vert\, b)$。所以我们需要
$$ d(a \,\Vert\, b) \ge \frac2{\ln 2} (a - b)^2 \quad \text{for all } a, b \in [0, 1] . $$ {#eq:mutu-pinsker-two}

*两个端点。* 如果$b = 0$或$b = 1$，则对$a \ne b$有$d(a \,\Vert\, b) = \infty$，而当$a = b$时两边都为$0$。

*$0 < b < 1$的情形。* 固定$a$，令$g(b) = d(a \,\Vert\, b) - \frac2{\ln 2} (a - b)^2$。函数$d(a \,\Vert\, b)$在$b$处的导数为$\frac1{\ln 2} \big( {-\frac ab} + \frac{1 - a}{1 - b} \big) = \frac{b - a}{\ln 2 \cdot b(1 - b)}$。所以
$$ g'(b) = \frac{b - a}{\ln 2} \Big( \frac1{b(1 - b)} - 4 \Big) . $$ {#eq:mutu-pinsker-derivative}
由于$b(1 - b) \le \frac14$，括号内的值非负。因此由@prop:derivative-sign-monotone，$g$在$b < a$时递减，在$b > a$时递增。若$0 < a < 1$，则最小值为$g(a) = 0$。若$a = 0$，则$g$在$(0, 1)$上递增。在那里，当$b \to 0$时$g(b) = -\log(1 - b) - \frac2{\ln 2} b^2$趋于$0$，所以$g \ge 0$。$a = 1$的情形可通过交换两枚硬币的左右来得到。

*常数。* 取$\mathcal{X}$的两个元素，其余元素在两种分布下都赋概率$0$。对于硬币$a = \frac12 + \varepsilon$和$b = \frac12$，全变差为$\varepsilon$。函数$a \mapsto d(a \,\Vert\, \frac12)$在$\frac12$处的值为$0$，导数为$0$，二阶导数为$\frac4{\ln 2}$。所以由@thm:taylor-lagrange，当$\varepsilon \to 0$时$d(\frac12 + \varepsilon \,\Vert\, \frac12)/\varepsilon^2 \to \frac2{\ln 2}$。不存在更大的常数。
:::

在纳特单位下，不等式为$D \ge 2 \, d_{TV}^2$。@fig:mutu-pinsker展示了$b = \frac12$的情况。

::: figure fig:mutu-pinsker {fig=p5-mutu-pinsker width=1.0 panels=2}
左图：散度$d(a \,\Vert\, \frac12)$和抛物线$\frac2{\ln 2} (a - \frac12)^2$。右图：两者之商。在$a = \frac12$的极限下它为$1$，在两端都趋于$2 \ln 2 = 1.386$。
:::

::: example ex:mutu-pinsker-numbers (接近取等时与远非取等时)
对于硬币$0.6$和$0.5$，散度为$0.02905$，上界为$2.885 \cdot 0.1^2 = 0.02885$。上界几乎精确。对于$0.9$和$0.5$，相应的值为$0.531$和$0.462$。反过来，$d(0.5 \,\Vert\, 0.9) = 0.737$对应的同一上界为$0.462$。
:::

## 抛掷多少次才能区分两枚硬币？

皮纳克不等式与链式法则给出了每一种可能检验的下界。这是散度的一个常见用途：它在样本上求和，而总变差之和的界不会随样本数累积。

::: example ex:mutu-coins-count (硬币 0.5 和 0.6)
我们抛一枚硬币 $n$ 次。它有概率 $0.5$（定律 $p$）或 $0.6$（定律 $q$）。一个检验是一组词语 $A$，对于其中的一个词 $A$，我们说“$p$”。两种错误是 $p^n(A^c)$ 和 $q^n(A)$。它们的和是
$$ p^n(A^c) + q^n(A) = 1 - \big( p^n(A) - q^n(A) \big) \ge 1 - d_{TV}(p^n, q^n) . $$ {#eq:mutu-error-sum}
我们希望总和不超过$0.1$。于是有$d_{TV}(p^n, q^n) \ge 0.9$。由@thm:mutu-pinsker和@prop:mutu-divergence-chain可得：
$$ n \, D(q \,\Vert\, p) = D(q^n \,\Vert\, p^n) \ge \frac2{\ln 2} \cdot 0.9^2 = 2.337 . $$
这里 $D(q \,\Vert\, p) = 0.02905$，所以 $n \ge 81$。无论检验多么巧妙，抛掷 $80$ 次都不够好。

确切数值来自程序：误差总和的最佳值首次降到$0.1$以下是在 $n = 267$。这个界的数量级是对的，但比实际值小约三倍。
:::

同样的步骤可以界定两个变量之间的依赖程度。如果$I(X; Y) \le \varepsilon$，则联合分布与独立分布的分布，在每一组取值上最多相差$\sqrt{\varepsilon \ln 2/2}$。对于$\varepsilon = 0.01$，这个值是$0.059$。

## 反方向没有这样的不等式

总变差小，并不意味着散度小。设$p$为出现概率是$\varepsilon$的硬币，设$q$为出现概率是$0$的硬币。则$d_{TV}(p, q) = \varepsilon$，但$D(p \,\Vert\, q) = \infty$。

若$q$没有零点，则散度是有限的，但它仍可能很大。对于$\varepsilon \in (0, \frac12)$和$q(1) = 2^{-1/\varepsilon^2}$，
$$ d(\varepsilon \,\Vert\, q(1)) \ge \varepsilon \log \frac1{q(1)} - h(\varepsilon) \ge \frac1\varepsilon - 1 , $$
而总变差小于 $\varepsilon$。反方向的不等式需要 $q$ 的下界。@exr:mutu-chi-square 证明了这样一个下界：若对所有 $x$ 都有 $q(x) \ge q_0 > 0$，则 $D(p \,\Vert\, q) \le \frac2{q_0 \ln 2} d_{TV}(p, q)^2$。

::: check chk:mutu-pinsker
1. 有两个分布，它们之间的散度是 $D(p \,\Vert\, q) = 0.001$。在 $q$ 下，某个事件的概率为 $0.3$。根据皮纳克不等式，这个事件在 $p$ 下的概率可以取哪些值？
2. 当 $b = \frac12$ 时，@eq:mutu-pinsker-two 的右边在哪些 $a$ 的值上等于左边？
3. 为什么@ex:mutu-coins-count中关于$n$的下界用的是$D(q \,\Vert\, p)$，而不是$D(p \,\Vert\, q)$？
:::
