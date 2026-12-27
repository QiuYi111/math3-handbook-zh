---
title: 答案与解法
---

## 自我检测

::: answer chk:cpl-monotone
1. 是的，它从$a_1 = \tfrac12$严格递减。通分后，
$$ a_n - a_{n+1} = \frac{n((n+1)^2 + 1) - (n+1)(n^2 + 1)}{(n^2 + 1)((n+1)^2 + 1)} = \frac{n^2 + n - 1}{(n^2 + 1)((n+1)^2 + 1)} > 0 . $$
2. $x_1 = 2$，$x_2 = \tfrac74 = 1.75$，$x_3 = \tfrac{97}{56} \approx 1.73214$。比较$\sqrt{3} \approx 1.73205$。
3. 用归纳法证明$a_n < 4$：若$a_n < 4$，则$a_{n+1} < (4 + 4)/2 = 4$。又$a_{n+1} - a_n = (4 - a_n)/2 > 0$，所以数列递增。由@thm:monotone-convergence它收敛，极限满足$L = (L + 4)/2$，所以$L = 4$。
:::

::: answer chk:cpl-number-e
1. $e_2 = \tfrac94 = 2.25$, $e_3 = \tfrac{64}{27} \approx 2.370$, $f_3 = \tfrac{256}{81} \approx 3.160$, $f_2 = \tfrac{27}{8} = 3.375$.
2. 要使$3/n < 10^{-4}$，只需$n > 30000$，所以$n = 30001$就够了。
3. 当$n = 1$时，项$f_{n-1} = f_0$没有定义，因为其中含有$1/0$；而且$n^2 - 1 = 0$。
:::

::: answer chk:cpl-subsequences
1. 是的，取$n_k = 2k + 1$。是的，取$n_k = k^2$。不可以，指标2被用了两次。
2. $a_{4k+1} = \sin(2k\pi + \pi/2) = 1$ 和 $a_{4k+3} = \sin(2k\pi + 3\pi/2) = -1$。
3. 对$1/n$，每一项都是峰值，因为当$n > m$时$1/m > 1/n$。对$a_n = n$，没有一项是峰值。
:::

::: answer chk:cpl-cauchy
1. 存在$\varepsilon > 0$，使得对每个$N$，都有$m, n \ge N$满足$\lvert a_m - a_n \rvert \ge \varepsilon$。
2. $N = 100$。当$m, n \ge 100$时，$1/m$和$1/n$都在$(0, \tfrac1{100}]$内，所以它们的差小于$\tfrac1{100}$。
3. $\lvert a_{n+1} - a_n \rvert = 1/3^n$，所以该命题可用$C = 1$和$r = \tfrac13$来应用，得到$\lvert a_5 - L \rvert \le 3^{-5} / (1 - \tfrac13) = \tfrac{1}{162}$。事实上$L = -\tfrac14$，且$a_5 = -\tfrac{20}{81}$，所以误差是$\tfrac{1}{324}$。
:::

::: answer chk:cpl-limsup
1. $\limsup a_n = 1$ 和 $\liminf a_n = -1$。
2. $\sup_n a_n = a_2 = \tfrac32$ 和 $\limsup a_n = 1$。
3. 否：由@prop:limsup-characterization的条件1，只有有限多项超过$3.01$。是，且必然如此：由条件2，无穷多项超过$2.99$。
:::

## 练习题

::: solution exr:cpl-recursions
1. 各项为 $1, \tfrac73, \tfrac{25}{9}, \tfrac{79}{27}, \dots$。若 $a_n < 3$，则 $a_{n+1} < (3 + 6)/3 = 3$，因此 $a_n < 3$对所有 $n$成立。然后 $a_{n+1} - a_n = (6 - 2a_n)/3 > 0$。该极限满足 $L = (L + 6)/3$，所以 $L = 3$。
2. 若$0 \le a_n < 3$，则$0 < a_{n+1} < \sqrt{9} = 3$。也有$a_{n+1}^2 - a_n^2 = 6 + a_n - a_n^2 = (3 - a_n)(2 + a_n) > 0$。该极限满足$L^2 = 6 + L$和$L \ge 0$，所以$L = 3$。
3. 若$0 < a_n \le \tfrac12$，则$0 < a_{n+1} = a_n \cdot a_n \le \tfrac12 a_n < a_n$。该序列递减，且有下界 0。该极限满足$L = L^2$和$L \le \tfrac12$，所以$L = 0$。事实上，$a_n = 2^{-2^{n-1}}$。
:::

::: solution exr:cpl-divergence
1. $a_{2k} = 2k/(2k + 1) \to 1$ 和 $a_{2k+1} \to -1$。
2. $a_{3k} = \cos(2k\pi) = 1$ 和 $a_{3k+1} = \cos(2k\pi + 2\pi/3) = -\tfrac12$。
3. $a_{8k} = 1/(8k) \to 0$ 和 $a_{8k+2} = 1 + 1/(8k + 2) \to 1$。
4. 当$n$为奇数时，$\sin^2(n\pi/2) = 1$，所以$a_{2k+1} = 2k + 1$无界。收敛序列是有界的（@prop:convergent-bounded）。
:::

::: solution exr:cpl-limsup-compute
1. 偶数项$2 - 1/n$趋近于 2，奇数项$-(2 - 1/n)$趋近于$-2$。所以$\sup_n a_n = \limsup a_n = 2$和$\inf_n a_n = \liminf a_n = -2$。2 和$-2$都不是这个序列的项。
2. 指数$n(n+1)/2$在$n = 1, 2$中为奇数，在$n = 3, 4$中为偶数，且该模式以4为周期重复。各项为$-1, -1, 1, 1, -1, -1, \dots$。因此$\sup = \limsup = 1$和$\inf = \liminf = -1$均得以实现。
3. 各项为$2, 3, 0, \tfrac54, \tfrac{12}{5}, 0, \tfrac87, \tfrac94, 0, \dots$。上确界是$a_2 = 3$，下确界是 0，这两个值都能取到。满足$r_n = 2$的项都趋近于 2，而且每一项都不超过$2(1 + 1/n)$，因此由@prop:limsup-characterization得$\limsup a_n = 2$。满足$r_n = 0$的项都为 0，所以$\liminf a_n = 0$。
:::

::: solution exr:cpl-cauchy-check
1. 柯西：对于$m, n \ge N$，$\lvert a_m - a_n \rvert = \lvert 1/m - 1/n \rvert < 1/N$，当$N > 1/\varepsilon$时，小于$\varepsilon$。
2. 不是柯西列：对每个$n$，都有$\lvert a_{n+1} - a_n \rvert = 2$，所以$\varepsilon = 1$不存在$N$。
3. 柯西列：$a_{n+1} - a_n = 1/(n+1)! \le 1/2^n$，因为由归纳法有$(n+1)! \ge 2^n$。取$C = 1$和$r = \tfrac12$，应用@prop:cpl-geometric-steps。
4. 不是柯西列：$a_{2n} - a_n$是$n$项之和，每一项至少为$1/\sqrt{2n}$，所以它至少为$\sqrt{n/2} \ge 1/\sqrt{2}$。所以$\varepsilon = \tfrac12$不存在$N$。
:::

::: solution exr:cpl-e-variants
1. $(1 + 1/n)^{2n} = e_n^2 \to e^2$.
2. $(1 + 1/n)^{n+5} = e_n (1 + 1/n)^5 \to e \cdot 1 = e$.
3. 对于$n \ge 2$，$(1 - 1/n)^n = \bigl( n/(n-1) \bigr)^{-n} = \bigl( 1 + 1/(n-1) \bigr)^{-n} = 1/f_{n-1} \to 1/e$。
4. 设 $g_n = (1 + 1/(2n))^n$。则 $g_n^2 = (1 + 1/(2n))^{2n} = e_{2n}$，是 $(e_n)$ 的一个子列，所以 $g_n^2 \to e$ 由 @prop:cpl-subsequence-limit 得出。由 @exr:seq-root-limit，得 $g_n \to \sqrt{e}$。
:::

::: solution exr:cpl-e-bounds
1. $e > e_6 \approx 2.5216 > 2.5$；$e_5 \approx 2.4883$这一项还不够。$e < f_5 = (6/5)^6 = 46656/15625 \approx 2.9860 < 3$；$f_4 \approx 3.0518$这一项还不够。
2. $f_n - e_n = e_n / n < 3/n$，所以$n \ge 3000$已经足够。按精确间隔$e_n / n$，满足条件的最小$n$是 2718。
3. 两个序列都是严格单调的，所以$e_n < e_{n+1} \le e$和$e \le f_{n+1} < f_n$。因此$e$与每一个$e_n$和每一个$f_n$都不同。
:::

::: solution exr:cpl-heron-compute
1. $3, \tfrac{19}{6}, \tfrac{721}{228}, \tfrac{1039681}{328776}$。从第二个起，每个$p/q$都满足$p^2 - 10 q^2 = 1$，所以各项的偏差依次为$-1$、$\tfrac1{36}$、$\tfrac1{51984}$和$1/108093658176 \approx 9.3 \times 10^{-12}$。
2. $2, \tfrac94, \tfrac{161}{72}, \tfrac{51841}{23184}$，且$p^2 - 5q^2 = 1$，各误差为$-1$、$\tfrac1{16}$、$\tfrac1{5184}$和$1/537497856$。
3. $1, \tfrac{11}{2}, \tfrac{161}{44} \approx 3.659, \tfrac{45281}{14168} \approx 3.196$由于$x_1 = 1$远小于$\sqrt{10}$，数$c/x_1 = 10$远高于它，均值$5.5$因此超出。三步后项值降至$3.2$以下，此后每一步都会使误差平方增长。
4. 对于$n \ge 2$，$x_n \ge \sqrt{c}$，所以$2 x_n \ge 2 \sqrt{c}$在@eq:cpl-heron-error中成立。对于$c = 10$：$x_3 - \sqrt{10} \approx 3.04 \times 10^{-6}$，所以$x_4 - \sqrt{10} \le (3.04 \times 10^{-6})^2 / 6.32 \approx 1.5 \times 10^{-12}$。事实上，$x_4 = 3.16227766016984\dots$，$\sqrt{10} = 3.16227766016838\dots$，所以$x_4$有 11 位正确小数。
:::

::: solution exr:cpl-pell-recursion
1. $0, \tfrac12, \tfrac25, \tfrac5{12}, \tfrac{12}{29}, \tfrac{29}{70}$。它不是单调的：各项依次上升、下降、上升、下降。
2. 若$0 \le a_n \le \tfrac12$，则$2 \le 2 + a_n \le \tfrac52$且$\tfrac25 \le a_{n+1} \le \tfrac12$。又$a_{n+1} - a_n = \dfrac{1}{2 + a_n} - \dfrac{1}{2 + a_{n-1}} = \dfrac{a_{n-1} - a_n}{(2 + a_n)(2 + a_{n-1})}$，其中分母至少为 4。
3. 由归纳法得$\lvert a_{n+1} - a_n \rvert \le 4^{-(n-1)} \lvert a_2 - a_1 \rvert = 2 \cdot 4^{-n}$。因此@prop:cpl-geometric-steps适用于$C = 2$和$r = \tfrac14$。极限$L \in [0, \tfrac12]$满足$L(2 + L) = 1$，所以$L = \sqrt{2} - 1 \approx 0.41421$。比较$\tfrac{29}{70} \approx 0.41429$。
:::

::: solution exr:cpl-nested-roots
设$L = \tfrac12 (1 + \sqrt{1 + 4c})$为$L^2 = c + L$的正根。由$L^2 > c$得$a_1 = \sqrt{c} < L$。若$a_n < L$，则$a_{n+1} = \sqrt{c + a_n} < \sqrt{c + L} = L$。又$a_2 = \sqrt{c + \sqrt{c}} > a_1$；若$a_n > a_{n-1}$，则$a_{n+1} = \sqrt{c + a_n} > \sqrt{c + a_{n-1}} = a_n$。所以该序列递增，且有上界$L$。其极限$M$满足$M^2 = c + M$和$M \ge \sqrt{c} > 0$，所以$M = L$。当$c = 6$时极限为 3；当$c = 12$时极限为 4。
:::

::: solution exr:cpl-subsequence-tests
1. 设$(a_n)$递增，且$a_{n_k} \to L$。该子序列递增，所以对所有$k$，都有$a_{n_k} \le L$。对每个$n$，存在$k$使$n_k \ge n$，从而$a_n \le a_{n_k} \le L$。所以$(a_n)$有上界，并由@thm:monotone-convergence收敛。由@prop:cpl-subsequence-limit，它的极限等于子序列的极限$L$。
2. 假设 $a_n \not\to L$。则存在一个 $\varepsilon > 0$，使得 $\lvert a_n - L \rvert \ge \varepsilon$对无穷多个 $n$成立。这些项构成一个有界子列，由 @thm:bolzano-weierstrass可知它有一个收敛子列，其极限为 $x$。于是 $\lvert x - L \rvert \ge \varepsilon$由 @prop:limit-preserves-le得出。这是 $(a_n)$的一个收敛子列，其极限不同于 $L$，矛盾。
3. 设$a_n = n$当$n$为奇数时，设$a_n = 0$当$n$为偶数时。一个收敛的子列是有界的，因此从某个$k$开始，它只使用偶数下标，并趋于0。但$(a_n)$发散。
:::

::: solution exr:cpl-limsup-sum
1. 对每一个 $n$ 和 $k \ge n$，$a_k + b_k \le S_n(a) + S_n(b)$，其中 $S_n$ 是尾部的上确界。所以 $S_n(a + b) \le S_n(a) + S_n(b)$。令 $n \to \infty$。
2. $a_n = (-1)^n$和$b_n = -(-1)^n$。然后$a_n + b_n = 0$，所以左边是0，右边是2。
3. 设 $b_n \to b$，因此 $\limsup b_n = b$ 和 $\limsup (-b_n) = -b$。第一部分给出 $\limsup (a_n + b_n) \le \limsup a_n + b$。第一部分应用于 $a_n = (a_n + b_n) + (-b_n)$ 得到 $\limsup a_n \le \limsup (a_n + b_n) - b$。
4. 对每个$n$，$\inf \{ a_k : k \ge n \} = -\sup \{ -a_k : k \ge n \}$。令$n \to \infty$。
:::

::: solution exr:cpl-subsequential-limits
1. $E = \{-1, 1\}$; $E = \{0\}$; $E = \{0, 1, 2\}$.
2. 由@prop:cpl-limsup-subsequence，$\limsup a_n \in E$，并且每个$x \in E$都满足$x \le \limsup a_n$。
3. 逐步选取下标。因为$x_k \in E$，某个子序列趋于$x_k$，所以$\lvert a_n - x_k \rvert < 1/k$对无穷多个$n$成立。取其中满足$n_k > n_{k-1}$的一个；则$\lvert a_{n_k} - x \rvert \le 1/k + \lvert x_k - x \rvert \to 0$，所以$x \in E$。
4. 按$q = 1, 2, 3, \dots$和$j = 0, 1, \dots, q$的顺序列出分数$j/q$：$0, 1, 0, \tfrac12, 1, 0, \tfrac13, \tfrac23, 1, \dots$。$[0, 1]$中每个有理数都无限次出现，所以它属于$E$。每个$x \in [0, 1]$都是$[0, 1]$中有理数的极限（@thm:reals-rationals-dense），因此由第 3 部分得$x \in E$。所有项都属于$[0, 1]$，所以$E \subseteq [0, 1]$。
:::

::: solution exr:cpl-mct-implies-complete
设$A$非空且有上界$b$，选取$a \in A$。构造区间$[c_k, d_k]$，使其左端点为$c_0 = a$，右端点为$d_0 = b$。保持两个性质：$d_k$是$A$的上界，且$A$中存在一个元素至少为$c_k$。令$m$为中点。若$m$是上界，则设$[c_{k+1}, d_{k+1}] = [c_k, m]$；否则设为$[m, d_k]$。两个性质仍然成立，且$d_k - c_k = (b - a)/2^k$。

序列$(c_k)$递增且上界为$b$，因此收敛于某个$s$。序列$(-d_k)$递增且上界为$-a$，所以$(d_k)$收敛于某个$t$。由阿基米德性质$1/2^k \le 1/k \to 0$，故$t - s = \lim (d_k - c_k) = 0$。

现在$s$是上界：每个$x \in A$对所有$k$都有$x \le d_k$，所以$x \le t = s$。另外，没有$u < s$是上界：取$k$满足$c_k > u$；某个$x \in A$满足$x \ge c_k > u$。所以$s = \sup A$。
:::

::: hint exr:cpl-cauchy-implies-complete
像@exr:cpl-mct-implies-complete的解法那样，构造$c_k$和$d_k$。当$m > n$时，$c_m$和$c_n$都在$[c_n, d_n]$中，所以$\lvert c_m - c_n \rvert \le (b - a)/2^n$。由阿基米德性质，$(c_k)$是柯西列，所以趋于某个$s$。于是$d_k = c_k + (b - a)/2^k \to s$也成立。该解法的最后一段说明$s = \sup A$。
:::

::: solution exr:cpl-root-test-limsup
1. 若$q < 1$，取$r$使$q < r < 1$。对$\varepsilon = r - q$应用@prop:limsup-characterization的条件 1，得$\sqrt[n]{a_n} < r$，所以对$n \ge N$有$a_n < r^n$。与几何级数比较（@thm:comparison-test），该级数收敛。若$q > 1$，对$\varepsilon = q - 1$应用条件 2，得$\sqrt[n]{a_n} > 1$，所以对无穷多个$n$有$a_n > 1$。于是$a_n \not\to 0$，再由@prop:ser-terms-to-zero该级数发散。
2. 根为$\tfrac12$当$n$为偶数时，根为$\tfrac13$当$n$为奇数时，因此它们无极限，且$q = \tfrac12 < 1$。该级数收敛。比值判别法无法判断：$a_{n+1}/a_n$在$n$为偶数时是$(2/3)^n / 3$，在$n$为奇数时是$(3/2)^n / 2$。
:::

::: hint exr:cpl-sin-n-dense
鸽笼原理得到整数 $k < l$，满足 $\lvert (l - k) - 2\pi m \rvert < 2\pi / N$，其中 $m$ 为某整数。令 $h = l - k$ 和 $\delta = h - 2\pi m$。则 $\delta \ne 0$，因为 $\pi$ 是无理数，且 $\sin(n + jh) = \sin(n + j\delta)$ 对每个 $j$ 成立。点 $j\delta$ 在 $j = 1, 2, 3, \dots$ 取值时，以小于 $2\pi/N$ 的步长在长度为 $2\pi$ 的区间内逐步移动。因此，对每个 $t$，存在某个 $jh$，使得 $\sin(jh)$ 距离 $\sin t$ 不超过 $2\pi/N$，因为 $\lvert \sin x - \sin y \rvert \le \lvert x - y \rvert$。让 $N$ 增大，并选取递增的索引。
:::
