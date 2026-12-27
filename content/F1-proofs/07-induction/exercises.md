---
title: 练习
---

::: exercise exr:ind-closed-sums {level=1}
对每个$n \geq 1$，用归纳法证明每个公式。先验证$n = 1, 2, 3$。

1. $1^2 + 2^2 + \dots + n^2 = \dfrac{n(n + 1)(2n + 1)}{6}$.
2. $1^3 + 2^3 + \dots + n^3 = \left( \dfrac{n(n + 1)}{2} \right)^2$.
3. $1 \cdot 2 + 2 \cdot 3 + \dots + n(n + 1) = \dfrac{n(n + 1)(n + 2)}{3}$.
:::

::: exercise exr:ind-telescoping {level=1}
对$n = 1, 2, 3, 4$计算$\sum_{i=1}^{n} \frac{1}{i(i + 1)}$。猜一个公式，并用归纳法证明。
:::

::: exercise exr:ind-divisibility {level=1}
证明：对每个$n \in \mathbb{N}$，都有：

1. 5 整除 $6^n - 1$；
2. 9 整除 $10^n - 1$；
3. 6整除$n^3 - n$。（在归纳步骤中，展开$(k + 1)^3 - (k + 1)$，并利用$k(k + 1)$是偶数。）
:::

::: exercise exr:ind-compute-notation {level=1}
1. 计算 $\sum_{i=1}^{5} (2i - 1)$、$\sum_{i=0}^{4} 2^i$ 和 $\prod_{i=1}^{5} 2$。
2. 对$n = 2, 3, 4, 5$计算$\prod_{i=2}^{n} \left( 1 - \frac{1}{i} \right)$。猜一个公式，并从$n = 2$开始用归纳法证明。
3. 不计算阶乘，求$7!/5!$和$10!/(8! \, 2!)$。
:::

::: exercise exr:ind-pascal-rows {level=1}
1. 用帕斯卡法则写出帕斯卡三角形的第8、9、10行，并用阶乘公式检验$\binom{10}{4}$。
2. 用@thm:binomial-theorem展开$(2x - 1)^5$。
3. 找出$(1 + x)^{12}$中$x^3$前面的数。
:::

::: exercise exr:ind-two-pow-square {level=2}
1. 当$n \in \{0, 1, \dots, 6\}$为何值时，$2^n > n^2$？
2. 证明对每个$n \geq 5$，$2^n > n^2$。归纳步骤中需要$2k^2 > (k + 1)^2$，即$k^2 > 2k + 1$；先对$k \geq 5$证明这一点。
:::

::: exercise exr:ind-bernoulli-more {level=2}
1. 证明：对每个实数$x \geq 0$和每个$n \in \mathbb{N}$，都有$(1 + x)^n \geq 1 + nx + \frac{n(n - 1)}{2} x^2$。
2. 用@prop:bernoulli-inequality证明：对每个$n \geq 1$，$\left(1 - \frac{1}{2n}\right)^n \geq \frac{1}{2}$。
3. 利用第1部分，证明对每个$n$，$2^n > \frac{n^2}{4}$。
:::

::: exercise exr:ind-power-laws {level=2}
仅使用递归定义 $x^0 = 1$、$x^{k+1} = x^k \cdot x$以及实数的算术规则。

1. 固定$m$，对$n$用归纳法，证明对每个$m, n \in \mathbb{N}$，$x^{m+n} = x^m x^n$。
2. 用数学归纳法证明$(x^m)^n = x^{mn}$，对$n$进行归纳。
3. 证明$(xy)^n = x^n y^n$。
:::

::: exercise exr:ind-sqrt-three {level=2}
仿照@ex:ind-sqrt-two，证明$\sqrt{3}$不是有理数。取满足$b\sqrt{3} = a \in \mathbb{N}$的最小的$b \geq 1$，并使用$b' = a - b$。证明$0 < b' < b$和$b'\sqrt{3} = 3b - a$。证明中哪里用到了$1 < \sqrt{3} < 2$？
:::

::: exercise exr:ind-hockey-stick {level=2}
对$0 \leq k \leq n$，从$n = k$出发，对$n$归纳证明$\sum_{i=k}^{n} \binom{i}{k} = \binom{n + 1}{k + 1}$。在@fig:pascal-triangle中标出$k = 2$和$n = 6$时的求和项，并解释“曲棍球棒”这个名称。
:::

::: exercise exr:ind-find-flaw {level=2}
找出下面这个“所有自然数都相等”的证明中的错误。“设$P(n)$表示：对满足$\max(a, b) = n$的所有$a, b \in \mathbb{N}$，都有$a = b$。若$\max(a, b) = 0$，则$a = b = 0$。假设$P(k)$成立，并设$\max(a, b) = k + 1$。那么$\max(a - 1, b - 1) = k$，所以由$P(k)$得$a - 1 = b - 1$，进而$a = b$。”
:::

::: exercise exr:ind-lean-even-sum {level=2 lean=true}
仿照@sec:induction-in-lean中`odd_sum`的证明，只改命题，在Lean中证明$2 + 4 + \dots + 2n = n(n + 1)$：

```lean
theorem even_sum (n : ℕ) :
    ∑ i ∈ Finset.range n, (2 * i + 2) = n * (n + 1) := by
  sorry
```

在归纳步骤中，`ring`关闭的是哪个目标？
:::

::: exercise exr:ind-fib-calls-compute {level=2 compute=true}
使用@sec:recursive-definitions中的 Go 函数`FibRec`和`FibIter`。

1. 对$n = 0, 1, \dots, 30$，打印$F_n$和`FibRec`的调用次数，并检查@prop:ind-fib-calls。
2. 测量`FibRec(35)`和`FibIter(35)`的运行时间。利用@prop:fibonacci-bound和比值$F_{n+1} / F_n \approx 1.618$，预测`FibRec(n)`的运行时间如何随$n$增长。
3. 编写一个递归的 Go 函数，列出@sec:recursive-definitions中圆盘拼图的移动步骤，并验证当$n \leq 20$时它恰好移动$2^n - 1$次。
:::

::: exercise exr:ind-tromino-count {level=3}
1. 按照@prop:ind-tromino的证明，用三格骨牌铺满去掉第3行第6列方格后的8×8棋盘。画出铺法。
2. 设$t_n$为用三格骨牌铺满$2^n$×$2^n$棋盘所需的骨牌数。写出$t_n$的递推关系，并用数学归纳法证明$t_n = (4^n - 1)/3$。
3. 去掉一格后的6×6棋盘还剩35格。说明为什么这个证明对它不适用，以及为什么不能用三格骨牌铺满它。
:::

::: exercise exr:ind-stamps-three-five {level=3}
1. 用3分和5分的邮票，可以支付1到15分中的哪些金额？
2. 用强归纳法证明每个金额$n \geq 8$均可支付。你需要多少个基础情形？为什么？
3. 用普通数学归纳法给出第二个证明：说明如何把支付$k$分的邮票换成支付$k + 1$分的邮票。分两种情况：有一张5分邮票，或至少有三张3分邮票。
:::

::: exercise exr:ind-fibonacci-identities {level=3}
证明斐波那契数列的性质：

1. 对每个$n \in \mathbb{N}$，证明$F_1 + F_2 + \dots + F_n = F_{n+2} - 1$。
2. 对每个$n \geq 1$，证明$F_{n+1} F_{n-1} - F_n^2 = (-1)^n$（卡西尼恒等式）。
3. 对每个$m \geq 1$和$n \in \mathbb{N}$，关于$n$归纳证明$F_{m+n} = F_m F_{n+1} + F_{m-1} F_n$。
4. 对每个$n \geq 1$，证明$F_{2n} = F_n (F_{n+1} + F_{n-1})$。由此推出$F_n$整除$F_{2n}$。
:::

::: exercise exr:ind-binet {level=3}
设$\varphi = \frac{1 + \sqrt{5}}{2}$，$\psi = \frac{1 - \sqrt{5}}{2}$。

1. 证明$\varphi^2 = \varphi + 1$，$\psi^2 = \psi + 1$。
2. 用强归纳法证明对每个$n \in \mathbb{N}$，$F_n = \dfrac{\varphi^n - \psi^n}{\sqrt{5}}$成立。
3. 证明对每个$n \geq 1$，$F_n \geq \varphi^{n-2}$成立。
:::

::: exercise exr:ind-binary-unique {level=3}
@ex:ind-powers-of-two表明，每个$n \geq 1$都是若干个互不相同的2的幂之和。证明这种表示是唯一的：若$2^{a_1} + \dots + 2^{a_r} = 2^{b_1} + \dots + 2^{b_s}$，其中$a_1 > \dots > a_r$且$b_1 > \dots > b_s$，则$r = s$，且对每个$i$，$a_i = b_i$。对和的值使用强归纳法，并先证明$2^0 + 2^1 + \dots + 2^{m-1} < 2^m$。
:::

::: exercise exr:ind-lean-geometric {level=3 lean=true}
@sec:induction-in-lean证明了用到`Finset.sum_range_succ`的求和。在Lean中证明@prop:finite-geometric-sum中$r = 3$的情形，不使用除法：

```lean
theorem geom_three (n : ℕ) :
    2 * (∑ i ∈ Finset.range n, 3 ^ i) + 1 = 3 ^ n := by
  sorry
```

在归纳步骤中，先用`Finset.sum_range_succ`和`pow_succ`重写，再从右到左用归纳假设重写，即`← ih`。说明这最后一次重写在`ring`关闭目标之前对目标做了什么。
:::

::: exercise exr:ind-am-gm {level=4 source=cauchy1821}
算术-几何平均不等式指出：对于正实数 $x_1, \dots, x_n$，
$$ \sqrt[n]{x_1 x_2 \cdots x_n} \leq \frac{x_1 + x_2 + \dots + x_n}{n} . $$
柯西在1821年用先正向、后反向的归纳法证明了它。

1. 由$(\sqrt{x_1} - \sqrt{x_2})^2 \geq 0$证明$n = 2$的情形。
2. 正向：证明情形$n$推出情形$2n$。对$x_1, \dots, x_n$和$x_{n+1}, \dots, x_{2n}$分别应用情形$n$，再对得到的两个平均数应用情形2。由此推出：对每个$m$，情形$n = 2^m$成立。
3. 反向：证明对$n \geq 3$，情形$n$推出情形$n - 1$。对$x_1, \dots, x_{n-1}$和$x_n = A$应用情形$n$，其中$A$是$x_1, \dots, x_{n-1}$的平均数。
4. 说明为什么第2部分和第3部分合起来证明了不等式对每个$n \geq 1$都成立。
:::

## 讨论

- @fig:dominoes中的多米诺骨牌是归纳法的一幅画。这幅画在哪里失效了？想一想无限长的一排骨牌，以及“全部倒下”是什么意思。
- 普通归纳法、强归纳法和良序原理证明的是同样的内容。你认为哪种最自然？为什么某种形式的证明读起来可能比另一种更好？
- 电脑可以检验一个公式对$n$的前一百万个值都成立。为什么这不能算证明？回想@sec:natural-numbers中的多项式$n^2 + n + 41$。
- $F_n$的递归函数是正确的，但很慢。一个程序正确就够了吗？关于程序的证明还应该说明什么？
