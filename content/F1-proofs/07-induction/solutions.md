---
title: 答案与解法
---

## 自我检测

::: answer chk:ind-principle
1. $S$是所有使$P(n)$成立的$n \in \mathbb{N}$组成的集合。@def:natural-numbers的性质4，即归纳公理，表明$S = \mathbb{N}$。
2. 基础情形：$3^0 = 1 \geq 1$。步骤：若$3^k \geq 2k + 1$，则$3^{k+1} = 3 \cdot 3^k \geq 6k + 3 \geq 2k + 3 = 2(k + 1) + 1$。
3. 对每个$n \geq 5$，由@cor:ind-start-at-m成立。它不能说明$P(0), \dots, P(4)$成立。
:::

::: answer chk:ind-proofs
1. 由$r = 3$和$n = 6$得：$(3^7 - 1)/2 = 2186 / 2 = 1093$。
2. 基础情形：$2 = 1 \cdot 2$。步骤：$k(k + 1) + 2(k + 1) = (k + 1)(k + 2)$。不使用归纳法：$2 + 4 + \dots + 2n = 2(1 + 2 + \dots + n) = n(n + 1)$。
3. 在该步骤中，它将不等式$(1 + x)^k \geq 1 + kx$乘以$1 + x$，这需要$1 + x \geq 0$。
4. $16 = 2^4$，所以需要$(4^4 - 1)/3 = 255/3 = 85$块三格骨牌。
:::

::: answer chk:ind-strong
1. 归纳步骤中，由$Q(k)$得$P(0), \dots, P(k)$；再结合第二条假设，得到$P(k + 1)$。
2. 从8开始：$8 = 3 + 5$、$9 = 3 + 3 + 3$、$10 = 5 + 5$都可以表示，$7$则不能。步骤是在$k - 2$的基础上加一枚3分邮票，所以往前推3位。因此证明需要三个基础情形：8、9和10。
3. 步骤中用到$2^{k-1} = 1$，即关于$k - 1$的断言。当$k = 0$时，这对应$-1$的情形，超出了归纳假设的范围。所以该步骤对$k = 0$没有证明作用，事实上$2^1 = 2 \neq 1$。当$k \geq 1$时，步骤是对的，但这条链在第一个环节就断了。
:::

::: answer chk:ind-well-ordering
1. 10，因为$2^9 = 512$和$2^{10} = 1024$。
2. 否：取$x > 0$，则$x/2$是更小的元素。是：0是$\{x \in \mathbb{R} : x \geq 0\}$的最小元素。
3. 取$a = 7$和$b = 5$：$b' = 2$且$2b - a = 3$。证明需要$b'\sqrt{2} = 2b - a$，而它用到了$a^2 = 2b^2$。但$49 \neq 50$，所以$7/5$不是$\sqrt{2}$，而且$2\sqrt{2} \neq 3$。
:::

::: answer chk:ind-recursion
1. $1 + 8 + 27 + 64 = 100$ 和 $1 \cdot 3 \cdot 5 \cdot 7 = 105$。
2. 0，即空和：不存在同时满足$5 \leq i \leq 4$的$i$。
3. $F_{11} = 89$ 和 $F_{12} = 144$。对于 $n = 6$：$1 + 1 + 4 + 9 + 25 + 64 = 104 = 8 \cdot 13 = F_6 F_7$。
4. $2F_{11} - 1 = 177$.
:::

::: answer chk:ind-binomial
1. $1, 8, 28, 56, 70, 56, 28, 8, 1$.
2. $\binom{10}{3} = 10!/(3! \, 7!) = (10 \cdot 9 \cdot 8)/6 = 120$，$\binom{7}{9} = 0$，因为$9 > 7$。
3. $x^4 + 8x^3 + 24x^2 + 32x + 16$.
4. 有$\binom{6}{3} = 20$个含3个元素的子集，总共有$2^6 = 64$个子集。
:::

::: answer chk:ind-lean
1. 要证的是`zero`，即`P 0`；以及`succ k ih`，即假设`ih : P k`时的`P (k + 1)`。
2. `k * (k + 1) + 2 * (k + 1) = (k + 1) * (k + 1 + 1)`.
3. `ℕ`中的除法向下取整，因此形式$/2$较难处理。形式$2 \cdot \operatorname{sumTo}(n) = n(n + 1)$仅使用加法和乘法，而`ring`可以处理它。
:::

## 练习题

::: solution exr:ind-closed-sums
1. 基础情形：$1 = 1 \cdot 2 \cdot 3 / 6$。步骤：$\frac{k(k+1)(2k+1)}{6} + (k + 1)^2 = \frac{(k + 1)(2k^2 + k + 6k + 6)}{6} = \frac{(k + 1)(k + 2)(2k + 3)}{6}$。
2. 基础情形：$1 = 1^2$。步骤：$\frac{k^2 (k + 1)^2}{4} + (k + 1)^3 = \frac{(k + 1)^2 (k^2 + 4k + 4)}{4} = \left( \frac{(k + 1)(k + 2)}{2} \right)^2$。
3. 基础情形：$2 = 1 \cdot 2 \cdot 3 / 3$。步骤：$\frac{k(k + 1)(k + 2)}{3} + (k + 1)(k + 2) = \frac{(k + 1)(k + 2)(k + 3)}{3}$。
:::

::: solution exr:ind-telescoping
数值为$\tfrac12, \tfrac23, \tfrac34, \tfrac45$，因此猜测是$\frac{n}{n + 1}$。基值：$\frac{1}{1 \cdot 2} = \frac12$。步骤：$\frac{k}{k + 1} + \frac{1}{(k + 1)(k + 2)} = \frac{k(k + 2) + 1}{(k + 1)(k + 2)} = \frac{(k + 1)^2}{(k + 1)(k + 2)} = \frac{k + 1}{k + 2}$。
:::

::: solution exr:ind-divisibility
1. 基础情形：$6^0 - 1 = 0$。步骤：若$6^k - 1 = 5m$，则$6^{k+1} - 1 = 6(6^k - 1) + 5 = 5(6m + 1)$。
2. 基础情形：$10^0 - 1 = 0$。步骤：若$10^k - 1 = 9m$，则$10^{k+1} - 1 = 10(10^k - 1) + 9 = 9(10m + 1)$。
3. 基础情形：$0^3 - 0 = 0$。步骤：$(k + 1)^3 - (k + 1) = (k^3 - k) + 3k^2 + 3k = (k^3 - k) + 3k(k + 1)$。由假设，第一项是6的倍数。由于$k(k + 1)$是偶数，$3k(k + 1)$是6的倍数。
:::

::: solution exr:ind-compute-notation
1. $1 + 3 + 5 + 7 + 9 = 25$，$1 + 2 + 4 + 8 + 16 = 31$，和$2^5 = 32$。
2. 数值为$\tfrac12, \tfrac13, \tfrac14, \tfrac15$，因此猜测是$\frac1n$。基值：$1 - \frac12 = \frac12$。步骤：$\frac{1}{k} \left(1 - \frac{1}{k + 1}\right) = \frac{1}{k} \cdot \frac{k}{k + 1} = \frac{1}{k + 1}$。
3. $7!/5! = 7 \cdot 6 = 42$，和 $10!/(8! \, 2!) = (10 \cdot 9)/2 = 45$。
:::

::: solution exr:ind-pascal-rows
1. 第8行：$1, 8, 28, 56, 70, 56, 28, 8, 1$。第9行：$1, 9, 36, 84, 126, 126, 84, 36, 9, 1$。第10行：$1, 10, 45, 120, 210, 252, 210, 120, 45, 10, 1$。又$\binom{10}{4} = (10 \cdot 9 \cdot 8 \cdot 7)/24 = 210$。
2. 由$a = 2x$和$b = -1$得：$32x^5 - 80x^4 + 80x^3 - 40x^2 + 10x - 1$。
3. $\binom{12}{3} = 220$.
:::

::: solution exr:ind-two-pow-square
1. 对于$n = 0$和$n = 1$（$1 > 0$和$2 > 1$），而不适用于$n = 2, 3, 4$（$4 = 4$、$8 < 9$、$16 = 16$）。对于$n = 5$和$n = 6$，成立：$32 > 25$和$64 > 36$。
2. 先对$k \geq 5$证明：$k^2 \geq 5k = 2k + 3k > 2k + 1$。然后从5开始归纳。基础情形：$32 > 25$。步骤：若$2^k > k^2$且$k \geq 5$，则$2^{k+1} = 2 \cdot 2^k > 2k^2 = k^2 + k^2 > k^2 + 2k + 1 = (k + 1)^2$。
:::

::: solution exr:ind-bernoulli-more
1. 基础情形：两边都等于1。步骤：因为$1 + x > 0$，
$(1 + x)^{k+1} \geq \left(1 + kx + \tfrac{k(k-1)}{2} x^2\right)(1 + x) \geq 1 + (k + 1)x + \left(\tfrac{k(k-1)}{2} + k\right) x^2 = 1 + (k + 1)x + \tfrac{(k+1)k}{2} x^2$，其中我们去掉了$\tfrac{k(k-1)}{2} x^3 \geq 0$这一项。
2. 将$x = -\frac{1}{2n} \geq -1$代入@prop:bernoulli-inequality：$\left(1 - \frac{1}{2n}\right)^n \geq 1 - \frac{n}{2n} = \frac12$。
3. 把$x = 1$代入第1部分：$2^n \geq 1 + n + \frac{n(n - 1)}{2} = 1 + \frac{n}{2} + \frac{n^2}{2} > \frac{n^2}{4}$。
:::

::: solution exr:ind-power-laws
1. 固定$m$。基础情形：$x^{m+0} = x^m = x^m \cdot 1 = x^m x^0$。步骤：$x^{m+k+1} = x^{m+k} x = x^m x^k x = x^m x^{k+1}$，由定义、归纳假设和结合律得到。
2. 基础情形：$(x^m)^0 = 1 = x^0$。步骤：$(x^m)^{k+1} = (x^m)^k x^m = x^{mk} x^m = x^{mk + m} = x^{m(k+1)}$，由第1部分得到。
3. 基：$1 = 1 \cdot 1$。步骤：$(xy)^{k+1} = (xy)^k (xy) = x^k y^k x y = x^{k+1} y^{k+1}$，由交换律得。
:::

::: solution exr:ind-sqrt-three
假设$\sqrt{3}$是有理数。于是使$b\sqrt{3} \in \mathbb{N}$成立的$b \geq 1$$D$构成的集合非空。设其最小元素为$b$，令$a = b\sqrt{3}$，于是$a^2 = 3b^2$。由$1 < \sqrt{3} < 2$得$b < a < 2b$，所以$b' = a - b$满足$0 < b' < b$。进而$b'\sqrt{3} = a\sqrt{3} - b\sqrt{3} = \frac{a^2}{b} - a = 3b - a$，这是自然数，且由$a < 2b$知其为正。于是$b' \in D$且$b' < b$，矛盾。由界$1 < \sqrt{3}$得$b' > 0$，由$\sqrt{3} < 2$得$b' < b$。
:::

::: solution exr:ind-hockey-stick
基础情形$n = k$：$\binom{k}{k} = 1 = \binom{k+1}{k+1}$，由@lem:ind-choose-edge得。步骤：$\sum_{i=k}^{n+1} \binom{i}{k} = \binom{n+1}{k+1} + \binom{n+1}{k} = \binom{n+2}{k+1}$，由帕斯卡法则得。当$k = 2$、$n = 6$时：$1 + 3 + 6 + 10 + 15 = 35 = \binom{7}{3}$。这些数沿三角形的一条对角线排列，它们的和位于这条对角线末端旁边一格，因此标记的形状像一根曲棍球棒。
:::

::: solution exr:ind-find-flaw
该步骤用到$a - 1$和$b - 1$，它们只有在$a \geq 1$且$b \geq 1$时才是自然数。当$k = 0$、$(a, b) = (1, 0)$时，有$\max(a, b) = 1$，但$b - 1$不在$\mathbb{N}$中，因此不能使用$P(0)$。步骤$P(0) \Rightarrow P(1)$不成立，所以$P(1)$为假。
:::

::: solution exr:ind-lean-even-sum
`odd_sum`的证明无需修改：

```lean
theorem even_sum (n : ℕ) :
    ∑ i ∈ Finset.range n, (2 * i + 2) = n * (n + 1) := by
  induction n with
  | zero => simp
  | succ k ih =>
    rw [Finset.sum_range_succ, ih]
    ring
```

在该步骤中，`ring`关闭了目标`k * (k + 1) + (2 * k + 2) = (k + 1) * (k + 1 + 1)`。
:::

::: solution exr:ind-fib-calls-compute
1. 数值为$1, 1, 3, 5, 9, 15, 25, \dots$，$n = 30$的计数是2692537，即$2F_{31} - 1$。测试文件`examples/F1/recursion/recursion_test.go`验证了$n \leq 30$。
2. `FibRec(n)`的运行时间大约与它的调用次数$2F_{n+1} - 1$成正比。因此$n$每增加1，它约增大到原来的1.6倍；每增加5，约增大到原来的11倍。`FibIter(35)`只需35次加法，快得无法测量。
3. 一种解法：函数`move(n, from, to, via)`在$n = 0$时什么也不做；否则调用`move(n-1, from, via, to)`，输出盘子$n$的移动，再调用`move(n-1, via, to, from)`。它的移动次数$m_n$满足$m_0 = 0$，$m_{n+1} = 2m_n + 1$，因此$m_n = 2^n - 1$，与@sec:recursive-definitions开头的做法一样。
:::

::: hint exr:ind-tromino-count
1. 先把中心三格骨牌放在不含残缺方格的三个象限里，然后在每个象限内重复同样的做法。
2. 该证明用到四个象限的铺法和一个中心三格骨牌：$t_1 = 1$和$t_{n+1} = 4t_n + 1$。
3. 方格的数量是35，而$3$不能整除35。
:::

::: hint exr:ind-stamps-three-five
2. 要支付$k + 1$，需支付$k - 2$并加贴一枚3分邮票。因此你需要三个基础情形。
3. 用一个5分邮票换成两个3分邮票，或用两个5分邮票换成三个3分邮票。
:::

::: hint exr:ind-fibonacci-identities
1. 对$n$进行归纳，并利用$F_{k+2} - 1 + F_{k+1} = F_{k+3} - 1$。
2. 在这一步中写出$F_{k+2} F_k - F_{k+1}^2 = (F_{k+1} + F_k) F_k - F_{k+1} (F_k + F_{k-1})$，并使用关于$k$的归纳假设。
3. 两个基础情形$n = 0$和$n = 1$，再把关于$n$和$n + 1$的恒等式相加。
4. 在第3部分中放入$m = n$。
:::

::: hint exr:ind-binet
2. 检查$n = 0$和$n = 1$。在这一步中，由第1部分得$\varphi^{k+2} = \varphi^{k+1} + \varphi^k$，对$\psi$同理。
3. 两个基础情形；然后$\varphi^{k-1} + \varphi^{k-2} = \varphi^{k-2}(\varphi + 1) = \varphi^k$。
:::

::: hint exr:ind-binary-unique
在若干个不同的2的幂的和中，最高次幂由这个和确定：由不等式$2^0 + \dots + 2^{m-1} < 2^m$，若一个和的最高次幂是$2^m$，则它至少为$2^m$，且小于$2^{m+1}$。所以$a_1 = b_1$。把这个最高次幂从等式两边去掉，再对较小的和使用归纳假设。
:::

::: hint exr:ind-lean-geometric
前两次重写之后，目标是`2 * (∑ i ∈ Finset.range k, 3 ^ i + 3 ^ k) + 1 = 3 ^ k * 3`。重写`← ih`将每个`3 ^ k`替换为`2 * (∑ i ∈ Finset.range k, 3 ^ i) + 1`。然后两边都是关于一个求和的多项式，且`ring`检验它们相等。
:::

::: hint exr:ind-am-gm
2. 设$A$和$B$分别是这两半的平均数。情形$n$给出$\sqrt[n]{x_1 \cdots x_n} \leq A$和$\sqrt[n]{x_{n+1} \cdots x_{2n}} \leq B$。情形2给出$\sqrt{AB} \leq \frac{A + B}{2}$。
3. 由$x_n = A$，所有$n$个数的平均数是$A$，所以情形$n$给出$x_1 \cdots x_{n-1} A \leq A^n$。两边同除以$A$。
4. 对每个$n$，选一个满足$2^m \geq n$的$m$，再从$2^m$倒推到$n$。
:::
