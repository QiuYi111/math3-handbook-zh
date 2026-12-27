---
title: 答案与解法
---

## 自我检测

::: answer chk:cmpl-cauchy
1. 不对。对于$m = 4n$我们得到$\sqrt{4n} - \sqrt n = \sqrt n$，这并不小。小步长并不能构成柯西序列。
2. 序列$3^n$是柯西序列，因为对$m > n$有$|3^m - 3^n|_3 = 3^{-n}$，且它趋于$0$。序列$3^{-n}$不是柯西序列，因为$|3^{-n-1} - 3^{-n}|_3 = |2 \cdot 3^{-n-1}|_3 = 3^{n+1}$增长。
3. 步骤是 $d_\infty(f_n, f_{n+1}) = \sup_{[0, 1]} x^{n+1}/(n+1)! = 1/(n+1)!$。由于 $(n+1)! \ge 2^n$，步骤最多为 $(\tfrac12)^n$，且 @prop:cmpl-geometric-steps适用于 $C = 1$和 $r = \tfrac12$。
:::

::: answer chk:cmpl-complete
1. 集合$[1, \infty)$和$\mathbb{N}$在$\mathbb{R}$中是闭集，因此是完备的。集合$\{ 1 + 1/n \}$不含它的极限点$1$，且$\mathbb{Q} \cap [0, 1]$不含$\tfrac{1}{\sqrt 2}$，所以它们都不是闭集，也不完备。
2. 双曲线$xy = 1$是闭集，因为它是连续函数$xy$取值为$1$的点集，因此是完备的。开圆盘不是闭集，所以不完备：点$(1 - 1/n, 0)$构成一个在其中没有极限的柯西序列。
3. 有限集在每个度量空间中都是闭集，因此当空间是完备时，它也是完备的。不用这一点也可以证明：有限集$Y$中的柯西序列从某项起满足$d(y_m, y_n) < \delta$，其中$\delta$是$Y$中两个不同点之间的最小距离。因此它从某项起为常数列，从而收敛。
:::

::: answer chk:cmpl-function-spaces
1. 是的。对于$m > n$，$d_2(x^{(n)}, x^{(m)})^2 = \sum_{k=n+1}^m 1/k^2 < 1/n$。该极限是序列$(1/k)$，它位于$\ell^2$中。
2. $d_1(f_n, 0) = \tfrac{1}{n+1}$ 和 $d_\infty(f_n, 0) = 1$。因此 $(f_n)$ 趋于 $0$ 对于 $d_1$，并且是其的柯西序列。对于 $d_\infty$ 则不是：$d_\infty(f_n, f_{2n}) = \max_x (x^n - x^{2n}) = \tfrac14$。
3. 定义在单点集上的有界函数就是一个实数，且$d_\infty$是两个数之间的距离。因此$B(X)$是$\mathbb{R}$的复制。
:::

::: answer chk:cmpl-nested
1. $F_n = (0, \tfrac1n]$。这些集合在$(0, 1)$中是闭集，因为它们的补集$(\tfrac1n, 1)$在那里是开集。它们的直径是$\tfrac1n$，且它们的交集为空。
2. 每个$F_n$都是闭集，因为它是闭集$\{ |x_k| \le 1 \}$和$\{ x_k = 1 \}$的交集，且$F_{n+1} \subseteq F_n$。交集是单点集$(1, 1, 1, \dots)$。每个集合的直径都是$2$，这可以由$(1, \dots, 1, 1, 1, \dots)$到$(1, \dots, 1, -1, -1, \dots)$的距离看出。因此，即使直径不缩小，嵌套序列也可以有公共点。
3. 证明用到：对$m \ge n$有$x_m \in F_n$。由此得到界$d(x_m, x_n) \le \operatorname{diam} F_n$，并使极限落在每个$F_n$中。
:::

::: answer chk:cmpl-completion
1. 区间$[0, 1]$，即$\mathbb{Q} \cap [0, 1]$在$\mathbb{R}$中的闭包。集合$\{ 2^{-n} \} \cup \{0\}$。
2. $\widehat{d}(\iota(x), \iota(y)) = d(x, y)$，它仅对$x = y$等于$0$。
3. 设$\varepsilon > 0$，选取$N$，使对$m, n \ge N$有$d(x_m, x_n) < \varepsilon$。对$k \ge N$，我们有$n_k \ge k \ge N$，所以$d(x_{n_k}, x_k) < \varepsilon$。因此$d(x_{n_k}, x_k) \to 0$，两个序列等价。
:::

::: answer chk:cmpl-extension
1. 否。连续延拓到$\mathbb{R}$必须是$x^2$，因为$\mathbb{Q}$是稠密的，且极限唯一。函数$x^2$在$\mathbb{R}$上不是一致连续的，因为当$x$很大时，$(x + \delta)^2 - x^2 = 2x\delta + \delta^2$很大。在$\mathbb{Q} \cap [0, 1]$上有$|q^2 - r^2| \le 2|q - r|$，因此该函数一致连续，并可在$[0, 1]$上延拓为$x^2$。
2. 点$a_n = 1/(2\pi n + \pi/2)$和$b_n = 1/(2\pi n)$趋近于$0$，而$\sin(1/a_n) = 1$和$\sin(1/b_n) = 0$。若要连续延拓，则延拓在$0$处的函数值必须同时等于这两个极限。
3. 设$x, x' \in X$，其中$a_n \to x$且$a'_n \to x'$都在$A$中。则$d_Y(g(x), g(x')) = \lim d_Y(f(a_n), f(a'_n)) = \lim d(a_n, a'_n) = d(x, x')$，因为距离是各项之间距离的极限。
:::

::: answer chk:cmpl-reals-padics
1. $|182 - 57|_5 = |125|_5 = 5^{-3}$。根$\xi$与$57$的前三位数字$2, 1, 2$相同，下一位数字是$1$，因此$\xi - 57 = 5^3 + \cdots$，且$|\xi - 57|_5 = 5^{-3}$。
2. 数字$2, 2, 2, \dots$给出$s_n = 3^n - 1 \to -1$。数字$1, 0, 1, 0, \dots$给出$\sum_k 9^k$，这是一个公比$|9|_3 < 1$的等比级数，其和为$1/(1 - 9) = -\tfrac18$。
3. $x_1 = 3$：$c = 2$且$2x \equiv 1$，所以$t = -2 \equiv 3$且$x_2 = 18$。于是$18^2 + 1 = 325 = 25 \cdot 13$，$2 \cdot 18 \equiv 1$，$t = -13 \equiv 2$且$x_3 = 68$。确实，$68 = 125 - 57$。
:::

## 习题

::: solution exr:cmpl-cauchy-practice
1. 在$\mathbb{R}$中，它是柯西序列，极限为$0$。在$(0, 1]$中，它是没有极限的柯西序列。在离散度量下，它不是柯西序列，因为它的各项互不相同。
2. 在$\mathbb{R}$中它收敛于$e$，所以它在那里是柯西序列，从而在$\mathbb{Q}$中也是柯西序列，因为距离相同。它在$\mathbb{Q}$中没有极限，因为$e$是无理数。
3. 步骤是$1/(n+1)^2$和$x_m - x_n < \sum_{k > n} 1/k^2 < 1/n$。它是一个柯西序列，其极限为$\pi^2/6$。
4. 序列$(-1)^n$不是柯西序列，因为连续项之间的距离为$2$。序列$3^n$是柯西序列，其3进制极限为$0$。
:::

::: solution exr:cmpl-complete-subsets
由@thm:cmpl-closed-subspace可知，$\mathbb{R}$的子集完备当且仅当它是闭集。集合$[0, \infty)$、$\{0\} \cup \{1/n\}$和$\mathbb{Z}$都是闭集。集合$\{ \sqrt n \}$也是闭集：有界区间只包含它的有限多个点，所以它没有极限点。集合$\mathbb{Q} \cap [0, 1]$、$\{1/n\}$和$(0, 1)$不是闭集，所以它们不完备。
:::

::: solution exr:cmpl-ramps-distance
1. $d_1(f_n, f_m) = \tfrac12 (\tfrac1n - \tfrac1m)$，即三角形的面积。两图像之间的最大差距出现在$x = \tfrac12 + \tfrac1m$，此时$f_m = 1$且$f_n = \tfrac{n}{m}$。因此$d_\infty(f_n, f_m) = 1 - \tfrac nm$。
2. 当$m = 2n$时，对每个$n$都有$d_\infty(f_n, f_{2n}) = \tfrac12$。
3. $d_1(f_n, h)$是斜坡与台阶之间三角形的面积，即$\tfrac{1}{2n}$。因此在有界可积函数上的$L^1$距离下$f_n \to h$，但$h$不连续。
:::

::: solution exr:cmpl-open-interval
1. 序列 $1/n$ 是一个在 $(0, 1)$ 中没有极限的柯西序列，因为其在 $\mathbb{R}$ 中的极限 $0$ 位于外部。
2. 函数$\varphi$是递增的，因此是单射，且$d'$是如@ex:ms-metric-from-injection所述的度量。它是到$\mathbb{R}$上的双射，且$\varphi$是从$((0, 1), d')$到$\mathbb{R}$的等距映射。若$(x_n)$是$d'$的柯西序列，则$(\varphi(x_n))$是$\mathbb{R}$中的柯西序列，极限为$y$，且关于$d'$有$x_n \to \varphi^{-1}(y)$。
3. 将$x_n \to x$代入$(0, 1)$中的通常度量。则$\varphi(x_n) \to \varphi(x)$，因为$\varphi$是连续的，所以$x_n \to x$对$d'$成立。反之，若$\varphi(x_n) \to \varphi(x)$，则$x_n = \varphi^{-1}(\varphi(x_n)) \to x$，因为逆映射$\varphi^{-1}(y) = \tfrac12 + \tfrac1\pi \arctan y$是连续的。两个度量具有相同的收敛序列，因此由@prop:mtop-equivalent-same-open可知它们等价。
:::

::: solution exr:cmpl-l1-complete
设$(x^{(n)})$是$\ell^1$中的柯西序列。由于$|x^{(n)}_k - x^{(m)}_k| \le d_1(x^{(n)}, x^{(m)})$，每个坐标收敛于某个$y_k$。给定$\varepsilon > 0$，选取$N$使得$d_1(x^{(n)}, x^{(m)}) < \varepsilon$对$m, n \ge N$成立。对于$n \ge N$及每个$K$，有$\sum_{k \le K} |x^{(n)}_k - x^{(m)}_k| < \varepsilon$，令$m \to \infty$可得$\sum_{k \le K} |x^{(n)}_k - y_k| \le \varepsilon$。定义$K \to \infty$：级数$\sum_k |x^{(n)}_k - y_k|$收敛，且其和至多为$\varepsilon$。因此$x^{(n)} - y \in \ell^1$，且由绝对值的三角不等式得$y = x^{(n)} - (x^{(n)} - y) \in \ell^1$。最后$d_1(x^{(n)}, y) \le \varepsilon$对$n \ge N$成立。
:::

::: solution exr:cmpl-nested-intervals
1. 这些区间在完备空间$\mathbb{R}$中非空且闭，且$\operatorname{diam}\, [a_n, b_n] = b_n - a_n \to 0$。因此由@thm:cmpl-cantor-intersection可得一个公共点。
2. 选取点 $x$ 于 $A$，置 $a_0 = x - 1$，并令 $b_0$ 为 $A$ 的上界。给定 $[a_n, b_n]$，其中 $a_n$ 不是上界而 $b_n$ 是上界，令 $c$ 为中点。若 $c$ 是上界，则置 $[a_{n+1}, b_{n+1}] = [a_n, c]$，否则置 $[c, b_n]$。于是得 $b_n - a_n = (b_0 - a_0)/2^n$，它依阿基米德性质趋近于 $0$，因为 $2^n \ge n$。对于 $m \ge n$，$a_m$ 和 $b_m$ 均在 $[a_n, b_n]$ 中，因此 $(a_n)$ 和 $(b_n)$ 是柯西序列，且它们有共同极限 $s$。每个 $x \in A$ 都有 $x \le b_n$，故 $x \le s$，且 $s$ 是上界。若 $u < s$，则存在某个 $n$ 使得 $u < a_n$，且 $a_n$ 不是上界，因而 $u$ 也不是上界。所以 $s$ 是 $A$ 的上确界。
:::

::: solution exr:cmpl-c0-closed
1. 设$x^{(n)} \in c_0$，且$x^{(n)} \to x$在$\ell^\infty$中，并设$\varepsilon > 0$。选取$n$使$d_\infty(x^{(n)}, x) < \varepsilon/2$成立，再选取$K$，使对所有$k \ge K$有$|x^{(n)}_k| < \varepsilon/2$成立。于是对所有$k \ge K$有$|x_k| < \varepsilon$，所以$x \in c_0$。因此$c_0$是完备空间$\ell^\infty$中的闭集，从而完备。
2. 对$x \in c_0$，截去$n$项之后得到$x^{(n)} \in c_{00}$。于是$d_\infty(x^{(n)}, x) = \sup_{k > n} |x_k| \to 0$。所以$c_{00}$在$c_0$中稠密，且$c_0$连同包含映射是$c_{00}$的一个完备化。序列$(1, \tfrac12, \tfrac13, \dots)$属于$c_0$但不属于$c_{00}$，所以$c_{00}$在$\ell^\infty$中不是闭集，也不完备。
:::

::: solution exr:cmpl-cauchy-metric-dependence
1. 映射$n \mapsto 1/n$是单射，因此$d$是度量。以$n$为中心、半径为$\tfrac1n - \tfrac{1}{n+1}$的球是$\{n\}$。所以每个集合都是开球的并，每个集合都是开集。
2. 当$m, n \ge N$时$d(m, n) = |1/m - 1/n| < 1/N$，所以$(n)$是柯西序列。极限$k$需要满足$|1/n - 1/k| \to 0$，但该序列趋于$1/k > 0$。由@ex:cmpl-cauchy-examples的第2部分可知，离散度量使$\mathbb{N}$完备。
3. 映射 $n \mapsto 1/n$ 是 $(\mathbb{N}, d)$ 到集合 $\{ 1/n \}$ 上的等距嵌入，该集合在完备空间 $\{0\} \cup \{ 1/n \}$ 中稠密。因此这个空间是一个完备化，带有一个新点 $0$。
:::

::: solution exr:cmpl-closed-lean
前两个事实是Mathlib中的两个引理，第三个将第二个引理应用于闭区间：

```lean
example {X : Type*} [MetricSpace X] [CompleteSpace X] {s : Set X}
    (hs : IsClosed s) : IsComplete s :=
  hs.isComplete

example {X : Type*} [MetricSpace X] [CompleteSpace X] {s : Set X}
    (hs : IsClosed s) : CompleteSpace s :=
  hs.completeSpace_coe

example : CompleteSpace (Set.Icc (0 : ℝ) 1) :=
  isClosed_Icc.completeSpace_coe
```
:::

::: solution exr:cmpl-hensel-compute
1. 以$2$开头的根，其数字（从最低位起）为$2, 1, 2, 1, 3, 4, 2, 3, 0, 3, 2, 2, 0, 4, 1, 3, 2, 4, 0, 4$。另一个根的数字（从最低位起）为$3, 3, 2, 3, 1, 0, 2, 1, 4, 1, 2, 2, 4, 0, 3, 1, 2, 0, 4, 0$。
2. 首位数字相加得$5$，留下$0$并进位$1$。此后每一位上，两个数字与进位相加都等于$5$，如$1 + 3 + 1$和$2 + 2 + 1$所示。所以模$5^{20}$时和为$0$，这对$\xi + (-\xi)$来说是必然的。
3. 由$x_1 = 3$可知，七进制的数字是$3, 1, 2, 6, 1, 2, 1, 2, 4, 6, 6, 2, 1, 1, 0$。由$x_1 = 4$可知，它们是$4, 5, 4, 0, 5, 4, 5, 4, 2, 0, 0, 4, 5, 5, 6$。
:::

::: solution exr:cmpl-completion-details
1. 若$d(x_n, y_n) \to 0$且$d(y_n, z_n) \to 0$，则$d(x_n, z_n) \le d(x_n, y_n) + d(y_n, z_n) \to 0$。对于三角不等式，对所有$n$有$d(x_n, z_n) \le d(x_n, y_n) + d(y_n, z_n)$，而极限保持该不等式。
2. $\widehat{d}([x_n], [y_n]) = \lim d(x_n, y_n) = 0$是$(x_n) \sim (y_n)$的定义。
3. 若$X$完备且$\xi = [x_n]$，则对某个$x \in X$有$x_n \to x$，所以$d(x_n, x) \to 0$且$\xi = \iota(x)$。反之，若$\iota$是满射且$(x_n)$是柯西序列，则对某个$x$有$[x_n] = \iota(x)$，所以$d(x_n, x) \to 0$且$x_n \to x$。
4. 空间$\widehat{X}$完备，所以它在自身中既闭又稠，且恒等映射是等距映射。因此$\widehat{X}$连同恒等映射是它自身的完备化。
:::

::: solution exr:cmpl-nested-converse
设$(x_n)$为柯西序列，设$F_n$为$T_n = \{ x_m : m \ge n \}$的闭包。集合$F_n$非空、闭且嵌套。由@thm:mtop-closure-limits及距离的连续性可知，闭包的直径等于集合的直径，所以$\operatorname{diam} F_n = \operatorname{diam} T_n$，而它趋于$0$，因为该序列是柯西序列。由假设，存在一点$x$属于所有$F_n$。对每个$n$，点$x$位于$T_n$的闭包中，所以对某个$m \ge n$有$d(x, x_m) < 1/n$。取这样的$m = m_n$递增，得到一个收敛于$x$的子列。由@prop:cmpl-cauchy-bounded的第3部分，整个序列收敛于$x$。
:::

::: solution exr:cmpl-squares-qp
1. 令$\xi^2 = -1$代入$\mathbb{Q}_3$。则$|\xi|_3^2 = 1$，所以$|\xi|_3 = 1$。选取一个有理数$q$，满足$|q - \xi|_3 < \tfrac13$。则$|q|_3 = 1$，所以$q = a/b$成立且$3 \nmid a$与$3 \nmid b$，并有$|q^2 + 1|_3 = |(q - \xi)(q + \xi)|_3 < \tfrac13$。令$x$为一个整数，满足$xb \equiv a \pmod 3$。则$3$整除$a^2 + b^2$，因此$x^2 + 1$。但$x^2 \equiv 0$或$1$模$3$，所以$x^2 + 1 \equiv 1$或$2$，矛盾。
2. $6 \equiv 1 = 1^2 \pmod 5$，且$5 \nmid 2$，所以@prop:cmpl-hensel-five的提升可行。由$x_1 = 1$可得$x_2 = 16$和$x_3 = 16$，因此前几位数字是$1, 3, 0$。
3. 设 $\eta^2 = -1$。则 $(\eta - \xi)(\eta + \xi) = \eta^2 - \xi^2 = 0$，且 $\mathbb{Q}_5$是一个域，所以 $\eta = \xi$或$\eta = -\xi$。两个根不同，因为 $\xi \ne 0$和$2 \xi \ne 0$。
4. $1 - p \equiv 1 = 1^2 \pmod p$，且$p \nmid 2$。按@prop:cmpl-hensel-five的方法提升，从$c + 2x t \equiv 0 \pmod p$中选取$t$，可得$x^2 = 1 - p$在$\mathbb{Q}_p$中的一个根$\eta$。在有序域中，每个平方都至少为$0$。又有$1 > 0$，因此每个正整数都是正数，且$1 - p = -(p - 1) < 0$。所以，不存在使$\mathbb{Q}_p$成为有序域的序关系。
:::

::: solution exr:cmpl-qp-field
1. 设$(x_n)$和$(y_n)$为柯西序列，在$|\cdot|_p$中都以$M$为界。则$|x_n y_n - x_m y_m|_p \le \max\big(|x_n|_p |y_n - y_m|_p, |y_m|_p |x_n - x_m|_p\big) \le M \max(|y_n - y_m|_p, |x_n - x_m|_p)$，而和的情形更简单。若$(x'_n) \sim (x_n)$，用$y_n$代替$y_m$的同样界可推出$x'_n y_n - x_n y_n \to 0$。
2. $|\xi|_p = \widehat{d}(\xi, 0) = \lim |x_n - 0|_p$若$\xi \ne 0$，则这个极限$c$为正。当$m$和$n$充分大时，有$|x_n - x_m|_p < c/2 < |x_m|_p$。由超度量不等式的等号情形可得$|x_n|_p = |x_m|_p$。
3. 由第2部分可知，$|x_n|_p = c > 0$对$n \ge N$成立。对于这样的$m$和$n$，有$|1/x_n - 1/x_m|_p = |x_m - x_n|_p / c^2$，因此$(1/x_n)$是一个柯西序列。其类乘以$\xi$等于常数序列$1$的类。
4. 域的法则对有理项成立，因此对类也成立。法则$|x_n y_n|_p = |x_n|_p |y_n|_p$在取极限后仍成立。
:::

::: solution exr:cmpl-completion-examples
1. 集合$\mathbb{Z}_2$是闭球，因此在$\mathbb{Q}_2$中是闭集，从而完备。其中每个元素$\xi$都是有理数$q$的极限，这些有理数满足$|q|_2 \le 1$，即分母$b$为奇数。对这样的$q = a/b$和每个$k$，存在整数$x$满足$xb \equiv a \pmod{2^k}$，且$|q - x|_2 \le 2^{-k}$。所以$\mathbb{Z}$在$\mathbb{Z}_2$中稠密，$\mathbb{Z}_2$是$\mathbb{Z}$的完备化。至于各位数字，把$\xi$逼近到$2^{-k}$以内的整数模$2^k$只构成一个类，数字$c_0, \dots, c_{k-1}$就是这个类的最小非负元素的二进制数字。这些数字对不同的$k$都相同，因此它们定义一个级数，其和为$\xi$。两个不同的数字级数首次在某个位置$k$不同，因此它们的和相差一个绝对值为$2^{-k}$的元素。
2. $3 \cdot 11 = 33 \equiv 1 \pmod{32}$，且$3 \cdot 43 = 129 \equiv 1 \pmod{128}$。各位数字是$1, 1, 0, 1, 0, 1, 0, 1, \dots$，确实有$1 + 2 + 2^3 + 2^5 + \cdots = 1 + 2/(1 - 4) = \tfrac13$。分母$3$是奇数，所以$|\tfrac13|_2 = 1$。
3. $\mathbb{Q} \cap [0, 1]$在完备空间$[0, 1]$中稠密。实系数多项式是$[0, 1]$上有理系数多项式的一致极限，因为$|\sum (a_k - q_k) x^k| \le \sum |a_k - q_k|$。由@thm:weierstrass-approximation可知，有理系数多项式在完备空间$C[0, 1]$中稠密。
:::

::: solution exr:cmpl-kuratowski-embedding
1. 由反三角不等式$|f_x(y)| = |d(x, y) - d(a, y)| \le d(x, a)$，所以$f_x$有界。另外$|f_x(y) - f_{x'}(y)| = |d(x, y) - d(x', y)| \le d(x, x')$，在$y = x'$处取等号。因此$d_\infty(f_x, f_{x'}) = d(x, x')$。
2. 第一部分说明这个映射保持距离。
3. 空间$B(X)$由@thm:cmpl-bounded-functions完备。图像的闭包是其中的闭集，因此也是完备的，且图像在其内是稠密的。通过映射$x \mapsto f_x$，它构成了$X$的完备化。
:::

::: solution exr:cmpl-hensel-lemma
1. 按多项式在$x$处的展开式，有$P(x + h) = P(x) + h P'(x) + h^2 Q(x, h)$，其中$Q$是整系数多项式。取$h = t p^k$，则最后一项能被$p^{2k}$整除，且$2k \ge k + 1$。
2. 设$P(x_k) = p^k c$且$x_k \equiv x_1 \pmod p$，故有$P'(x_k) \equiv P'(x_1) \not\equiv 0 \pmod p$。取$t$满足$c + t P'(x_k) \equiv 0 \pmod p$，并令$x_{k+1} = x_k + t p^k$。由第1部分，有$P(x_{k+1}) \equiv p^k (c + t P'(x_k)) \equiv 0 \pmod{p^{k+1}}$。由@prop:cmpl-geometric-steps可知该序列是柯西序列，且$P(\xi)$是$P(x_k)$的极限，而后者趋于$0$。
3. 设$\eta \equiv x_1 \pmod p$为$\mathbb{Z}_p$中的另一根，且假设$\eta \ne \xi$。将$P(\eta) - P(\xi) = (\eta - \xi)\big(P'(\xi) + (\eta - \xi) R\big)$写成$|R|_p \le 1$的形式。左边是$0$。第二个因子的绝对值为$1$，因为$|P'(\xi)|_p = 1$且$|\eta - \xi|_p < 1$。所以$\eta - \xi = 0$，矛盾。
4. 由费马小定理，每个$x_1 \in \{1, \dots, p - 1\}$都是$x^{p-1} - 1$模$p$的根，且$P'(x_1) = (p - 1) x_1^{p-2} \not\equiv 0$。所以每个根都能提升为$\mathbb{Z}_p$中的根，且这$p - 1$个根互不相同，因为它们的首位数字不同。
:::
