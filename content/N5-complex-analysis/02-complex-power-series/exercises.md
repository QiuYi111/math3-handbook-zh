---
title: 练习
---

::: exercise exr:cps-radii {level=1}
求每个级数的收敛半径。

1. $\sum_{n \ge 1} \dfrac{(1 + i)^n}{n} z^n$.
2. $\sum_{n \ge 1} \dfrac{n!}{n^n} z^n$.
3. $\sum_{n \ge 0} 2^n z^{3n}$.
4. $\sum_{n \ge 0} \dfrac{z^n}{2^n + i^n}$.
:::

::: exercise exr:cps-values {level=1}
将每个数精确地写成$x + iy$，并保留三位小数。

1. $e^{-1 + 3\pi i/4}$ 和 $e^{i\pi/2} e^{-i\pi/6}$。
2. $\sin(i)$，$\cos(\pi + i)$和$\sin(\frac{\pi}{2} + i \ln 2)$。
3. $\operatorname{Log}(1 - i)$ 和 $\operatorname{Log}(-3 - 4i)$。
:::

::: exercise exr:cps-all-values {level=1}
1. 求出所有 $i^i$ 的值，并证明它们都是实数。
2. 求所有 $(-1)^{1/3}$ 的值，并标出主值。
3. 求$(1 + i)^{1 + i}$的主值，精确到小数点后三位。
:::

::: exercise exr:cps-modulus-exp {level=2}
1. 证明 $|e^z| = e^{\operatorname{Re} z}$ 和 $\overline{e^z} = e^{\bar z}$。
2. 证明$|e^{z}| \le e^{|z|}$，且等号成立当且仅当$z \ge 0$。
3. 求所有满足$|e^{iz}| > 1$的$z$，以及所有满足$|e^{z^2}| = 1$的$z$。
:::

::: exercise exr:cps-cos-zeros {level=2}
1. 由指数形式证明：当且仅当$z = \frac{\pi}{2} + k\pi$（其中$k \in \mathbb{Z}$）时，$\cos z = 0$。
2. 证明 $|\cos(x + iy)|^2 = \cos^2 x + \sinh^2 y$。
3. 解 $\cos z = -2$。
:::

::: exercise exr:cps-log-series {level=2}
1. 证明$\sum_{n \ge 1} (-1)^{n-1} z^n/n$的半径为$1$，并在单位圆上除$z = -1$外收敛。
2. 证明 $\operatorname{Log} \frac{1 + z}{1 - z} = 2 \sum_{k \ge 0} \frac{z^{2k+1}}{2k + 1}$ 对于 $|z| < 1$。
3. 使用第2部分与$z = 1/3$计算$\ln 2$，精确到小数点后六位。你需要多少项？
:::

::: exercise exr:cps-pythagoras {level=2}
1. 利用级数@eq:cps-sin-cos和@thm:cauchy-product，证明当$m \ge 1$时，$\cos^2 z + \sin^2 z$中$z^{2m}$的系数为$\frac{(-1)^m}{(2m)!} \sum_{j=0}^{2m} (-1)^j \binom{2m}{j}$。
2. 推导出 $\cos^2 z + \sin^2 z = 1$ 对所有 $z \in \mathbb{C}$ 成立。
3. 用@eq:cps-sin-cos-exp给出第二个证明。
:::

::: exercise exr:cps-sqrt-continuity {level=2}
1. 证明主平方根在$\mathbb{C} \setminus (-\infty, 0)$上连续，包括$0$。
2. 证明它在$(-\infty, 0)$的任意一点都不连续。
3. 证明主幂$z \mapsto z^{1/2}$在$0$处不全纯。
:::

::: exercise exr:cps-exp-compute {level=2 compute=true}
1. 用`examples/N5/series`或你的程序，计算$e^z$在$z = 10i$、$100i$、$1000i$、$20 + 20i$和$-30$处的值，按@alg:cps-exp进行。报告减半次数、项数、误差界和真实的相对误差。
2. 将普通级数 $\sum z^n/n!$ 在浮点数下对 $z = 30i$、$100i$ 和 $-30$ 求和，并进行比较。
3. 解释为什么这个上界按$|z|$的速度增长。
:::

::: exercise exr:cps-lean {level=2 lean=true}
1. 在 Lean 和 Mathlib 中，由`Complex.exp_periodic`和`Function.Periodic.int_mul`陈述并证明：对每个整数$n$，$e^{z + 2\pi i n} = e^z$。
2. 找出`Complex.exp_eq_one_iff`的陈述，并与@thm:cps-exp-periodic进行比较。
3. 找出`Complex.log_exp`的陈述。哪个假设对应于@prop:cps-exp-strip的条带？
:::

::: lean exr:cps-lean
:::

::: exercise exr:cps-holomorphic-recentering {level=3}
@thm:cps-holomorphic的第二个证明，来自@thm:cps-recentering。

1. 设 $f(z) = \sum_k b_k (z - b)^k$ 对于 $|z - b| < \rho$。证明 $|f(z) - b_0 - b_1(z - b)| \le C |z - b|^2$ 对于 $|z - b| \le \rho/2$，其中存在常数 $C$。
2. 推导出$f$在$b$处关于复变量是可微的，其导数为$f'(b) = b_1$。
3. 利用@eq:cps-recentering取$k = 1$，证明$f'(b) = \sum_n n a_n (b - c)^{n-1}$。
:::

::: exercise exr:cps-periods-subgroup {level=3}
@thm:cps-exp-periodic第二个结论的另一种证明。设 $P = \{ w \in \mathbb{C} : e^{z + w} = e^z \text{ for all } z \}$。

1. 证明 $P = \{ w : e^w = 1 \}$，且 $P$ 是 $(\mathbb{C}, +)$ 的子群。
2. 证明 $|e^w - 1| \ge |w|/2$ 对于 $|w| \le 1/2$，并推导出 $P \cap D(0, 1/2) = \{0\}$。
3. 证明：$P \subseteq i\mathbb{R}$；并且，如果$i\mathbb{R}$的一个子群在$D(0, 1/2)$中唯一的点是$0$，则该子群具有$i t \mathbb{Z}$的形式，其中$t \ge 0$。求$t$。
:::

::: exercise exr:cps-no-sqrt {level=3}
1. 假设$g$在单位圆$|z| = 1$上连续，且满足$g(z)^2 = z$。证明$h(t) = g(e^{it}) e^{-it/2}$在$[0, 2\pi]$上连续，且取值于$\{1, -1\}$。
2. 推导出$h$为常数，并从$h(0)$和$h(2\pi)$导出矛盾。
3. 证明一个开集上的对数分支$L$可给出平方根$e^{L/2}$。因此，第2部分给出了@prop:cps-no-global-log的第二个证明。
:::

::: exercise exr:cps-recentering-radius {level=3}
1. 求关于点$b$的$f(z) = 1/(1 - z)$的级数，其中包含$|b| < 1$，并证明其收敛半径为$|1 - b|$。对于哪些$b$，该级数的收敛半径等于@thm:cps-recentering所承诺的$1 - |b|$？
2. 设$f(z) = \sum_{n \ge 0} z^{2^n}$，$\eta = e^{2\pi i j/2^m}$。证明当$t \to 1$从下方趋于 1 时，$f(t\eta) \to \infty$，且$f$关于$b = r\eta$（$0 \le r < 1$）的级数的收敛半径为$1 - r$。
3. 求$\operatorname{Log}$关于$c$的级数的收敛半径，其中$c \in \mathbb{C}^-$；并证明当$\operatorname{Re} c < 0$时，该级数在割线下方与$\operatorname{Log}$不同。
:::

::: exercise exr:cps-fejer {level=4 source=landau1929}
我们构造一个收敛域为$1$、在单位圆上收敛但不一致收敛的幂级数。令$L_n(w) = \sum_{k=1}^{n} w^k / k$和$V_n(w) = (1 - w^n) L_n(w)$，得到一个次数为$2n$的多项式。

1. 证明$\left| \sum_{k=1}^{p} w^k/k \right| \le 2/|1 - w|$对$|w| = 1$、$w \ne 1$及所有$p$成立。使用@ex:cps-boundary。
2. 写出$V_n(w) = \sum_{m=1}^{2n} v_m w^m$。证明当$|w| = 1$、$w \ne 1$时，每个部分和$\sum_{m \le p} v_m w^m$的模至多为$\min(2 H_n, 4/|1 - w|)$，其中$H_n = \sum_{k \le n} 1/k$。
3. 令$\varepsilon_j = 1/j^2$，$n_j = \lceil e^{j^2} \rceil$，$\alpha_j = j^{-1/2}$。设$m_1 = 0$，$m_{j+1} = m_j + 2n_j$，并设$\sum c_m z^m$为各$\varepsilon_j z^{m_j} V_{n_j}(z e^{-i \alpha_j})$之和，它们的次数范围互不相交。证明该级数的收敛半径为$1$，并在圆周上每一点收敛。
4. 在$z = e^{i \alpha_j}$处计算部分和的值，证明收敛在圆周上不一致。
:::

::: exercise exr:cps-exp-unique {level=4 source=steinshakarchi2003}
1. 设$f$在$\mathbb{C}$上全纯，且满足$f' = f$和$f(0) = 1$。证明$f(z) = e^z$。对$f(z) e^{-z}$求导。
2. 证明$p_n(z) = \sum_{k=0}^{n} z^k / k!$满足$|e^z - p_n(z)| \le \frac{|z|^{n+1}}{(n+1)!} e^{|z|}$。
3. 证明$p_n$是次数不超过$n$的唯一多项式$p$，在小$|z|$时满足$|e^z - p(z)| \le C |z|^{n+1}$。
4. 设$g$在$\mathbb{C}$上全纯，且满足$g(z + w) = g(z) g(w)$与$g'(0) = a$，$g$不恒为$0$。证明$g(z) = e^{az}$。
:::
