---
title: 实数与 p 进数
---

有理数上有两种度量：通常的距离 $|x - y|$，以及对每个素数 $p$ 的 $p$ 进距离 $|x - y|_p$（见第 1 章）。每一种都给出 $\mathbb{Q}$ 的一个完备化。通常的距离给出 $\mathbb{R}$，而 $p$ 进距离给出一种全新的域。

## 实数作为完备化

由于 $\mathbb{Q}$ 在完备空间 $\mathbb{R}$ 中是稠密的（@thm:reals-rationals-dense），直线 $\mathbb{R}$ 是 $\mathbb{Q}$ 的完备化。由 @thm:cmpl-completion-exists，在保持有理数不变的等距映射意义下，它是唯一的完备化。这里用到了实数，N1 则把实数当作公理，并用戴德金分割来构造（@def:reals-dedekind-cut）。

这种构造提供了从 $\mathbb{Q}$ 构造 $\mathbb{R}$ 的第二种方法，康托尔和梅雷用过它。有一个困难：度量取实数值，所以在得到实数之前，我们不能使用 @eq:cmpl-completion-metric 的度量 $\widehat{d}$。这种构造只使用有理数，从而避开了这个困难。一个有理数列称为柯西列，是指对每个有理数 $\varepsilon > 0$，都存在 $N$，使得对一切 $m, n \ge N$ 都有 $|x_m - x_n| < \varepsilon$。两个这样的序列等价，是指 $|x_n - y_n|$ 以同样的意义趋于 $0$。一个实数就是等价有理数柯西序列的一个类。两个类的和与积，分别是对应序列的和 $x_n + y_n$ 与积 $x_n y_n$ 所在的类。一个类是正的，是指存在某个有理数 $c > 0$，使得该类中的序列对一切充分大的 $n$ 都满足 $x_n > c$。

可以验证这些运算定义良好，它们使这些类构成有序域，并且每个柯西序列都收敛。完备有序域在同构意义下唯一（@prop:reals-unique-field），所以这些类与戴德金分割给出同样的实数。分割使上确界容易求得，柯西序列使算术运算简便。这些序列还表明，用另一种距离代替通常距离，同样的方法可以从 $\mathbb{Q}$ 构造其他域。

## p进数

固定一个素数 $p$。根据第一章，$p$进距离 $|x - y|_p$是定义在 $\mathbb{Q}$上的度量，实际上是一个超度量。

::: definition def:cmpl-p-adic-numbers (p 进数)
$\mathbb{Q}$ 关于 $p$ 进距离的完备化是**p 进数**空间 $\mathbb{Q}_p$。闭单位球 $\mathbb{Z}_p = \{ \xi \in \mathbb{Q}_p : |\xi|_p \le 1 \}$ 是**p 进整数**的集合。这里 $|\xi|_p$ 是 $\xi$ 到 $0$ 在 $\mathbb{Q}_p$ 中的距离。
:::

::: lean def:cmpl-p-adic-numbers
:::

有理数的和与积可以像实数那样延拓到 $\mathbb{Q}_p$。$(x_n)$ 与 $(y_n)$ 所在的类的和是 $(x_n + y_n)$ 所在的类，积是 $(x_n y_n)$ 所在的类。在这些运算下，$\mathbb{Q}_p$ 是域，并且规则 $|\xi \eta|_p = |\xi|_p |\eta|_p$ 和 $|\xi + \eta|_p \le \max(|\xi|_p, |\eta|_p)$ 在其中成立（@exr:cmpl-qp-field）。特别地，$\mathbb{Q}_p$ 是超度量空间。域 $\mathbb{Q}_p$ 与 $\mathbb{R}$ 有很多不同。本节最后一部分说明了一点：在 $\mathbb{Q}_5$ 中，数 $-1$ 有平方根，所以 $\mathbb{Q}_5$ 不是有序域。

$p$ 进整数的各位数字以 $p$ 为底，就像实数有十进制数字一样，只有一点不同：数字向左延伸。对于数字 $c_k \in \{0, 1, \dots, p - 1\}$，部分和 $s_n = c_0 + c_1 p + \dots + c_{n-1} p^{n-1}$ 是满足 $|s_{n+1} - s_n|_p = |c_n p^n|_p \le p^{-n}$ 的整数。由 @prop:cmpl-geometric-steps，它们构成柯西序列，因此级数
$$ c_0 + c_1 p + c_2 p^2 + \cdots $$
在 $\mathbb{Q}_p$ 中收敛，其极限属于 $\mathbb{Z}_p$。例如，数字 $p - 1, p - 1, \dots$ 给出 $s_n = p^n - 1$，极限是 $-1$，如 @ex:ms-2-adic-series 中 $p = 2$ 的情形。每个 $\mathbb{Z}_p$ 中的元素都是这种具有唯一数字的级数之和（@exr:cmpl-completion-examples 对应 $p = 2$）。两个 $p$ 进整数在右端有许多位数字相同时就接近：当且仅当它们的前 $k$ 位数字相同时，$|\xi - \eta|_p \le p^{-k}$。

## 5 进数中 $-1$ 的平方根

没有实数的平方是 $-1$。在 $\mathbb{Q}_5$ 中有一个平方根，我们逐位把它求出来。第一位必须满足 $x^2 + 1 \equiv 0 \pmod 5$，而 $x = 2$ 满足它，因为 $2^2 + 1 = 5$。下一步求一个模 $25$ 的解，使它模 $5$ 与 $2$ 同余，依此类推。这种把解从 $p^k$ 提升到 $p^{k+1}$ 的方法就是亨塞尔引理。

::: proposition prop:cmpl-hensel-five ($-1$在$\mathbb{Q}_5$中的平方根)
存在整数 $x_1 = 2$、$x_2 = 7$、$x_3 = 57$、$x_4 = 182$、$\dots$，使得
$$ x_k^2 + 1 \equiv 0 \pmod{5^k} \quad \text{and} \quad x_{k+1} \equiv x_k \pmod{5^k} $$
对每个 $k$ 都成立。它们关于 5 进距离构成柯西序列，其极限 $\xi \in \mathbb{Z}_5$ 满足 $\xi^2 = -1$。
:::

::: proof
我们用归纳法构造 $x_k$。设 $x_k^2 + 1 = 5^k c$，其中 $c$ 是整数，并设 $x_k \equiv 2 \pmod 5$。寻找 $x_{k+1} = x_k + t\, 5^k$，使得 $t \in \{0, 1, 2, 3, 4\}$ 成立。于是
$$ x_{k+1}^2 + 1 = 5^k (c + 2 x_k t) + t^2 5^{2k} . $$
最后一项能被 $5^{k+1}$ 整除，所以我们需要 $c + 2 x_k t \equiv 0 \pmod 5$。由于 $2 x_k \equiv 4 \equiv -1 \pmod 5$，条件就是 $c - t \equiv 0$，而 $t$ 是 $c$ 除以 $5$ 的余数。这就给出 $x_{k+1}$，并且 $x_{k+1} \equiv x_k \equiv 2 \pmod 5$。对于 $x_1 = 2$，有 $c = 1$，所以 $t = 1$ 和 $x_2 = 7$。然后 $50 = 25 \cdot 2$ 给出 $t = 2$ 和 $x_3 = 57$，而 $3250 = 125 \cdot 26$ 给出 $t = 1$ 和 $x_4 = 182$。

按构造，$|x_{k+1} - x_k|_5 \le 5^{-k}$，所以由 @prop:cmpl-geometric-steps，$(x_k)$ 是柯西序列，在 $\mathbb{Q}_5$ 中有极限 $\xi$。每个 $x_k$ 都是整数，所以 $|x_k|_5 \le 1$ 且 $|\xi|_5 \le 1$。$\mathbb{Q}_5$ 中的乘积是乘积所在的类，因此 $\xi^2 + 1$ 是 $x_k^2 + 1$ 的极限。由于 $|x_k^2 + 1|_5 \le 5^{-k} \to 0$，这个极限是 $0$，从而 $\xi^2 = -1$。
:::

::: lean prop:cmpl-hensel-five
:::

$\xi$ 的五进制数字就是证明中的数 $t$，如 @fig:cmpl-five-adic-digits 所示：
$$ \xi = 2 + 1 \cdot 5 + 2 \cdot 5^2 + 1 \cdot 5^3 + 3 \cdot 5^4 + 4 \cdot 5^5 + 2 \cdot 5^6 + 3 \cdot 5^7 + \cdots . $$
另一个平方根是 $-\xi$，它的第一位数字是 $3$。在 $\mathbb{Q}_3$ 中 $-1$ 没有平方根，因为 $x^2 + 1 \equiv 0 \pmod 3$ 已经无解（@exr:cmpl-squares-qp）。所以域 $\mathbb{Q}_3$、$\mathbb{Q}_5$ 和 $\mathbb{R}$ 都是同一个域 $\mathbb{Q}$ 的完备化，但彼此不同。

::: figure fig:cmpl-five-adic-digits {fig=n3-cmpl-five-adic-digits width=0.75}
$-1$ 的 5 进平方根中首位数字为 $2$ 的那一个。第 $k$ 行显示 $x^2 + 1$ 模 $5^k$ 的根 $x_k$，用五进制写成，最低位在最右边。每一行保留上一行的数字，并在左边新添一位数字，已用底纹标出。
:::

## 计算数字

这个证明是一个算法。对奇素数 $p$ 和整数 $a$，只要 $p$ 不整除第一个根，它就能把 $x^2 \equiv a$ 模 $p$ 的一个根提升为模 $p$ 的每个幂的根。

::: algorithm alg:cmpl-hensel (平方根的亨塞尔提升)
1. 给定一个奇素数 $p$，一个整数 $a$，一个整数 $x$ 满足 $x^2 \equiv a \pmod p$ 和 $p \nmid x$，以及一个数 $k \ge 1$
2. 对于$j = 1, 2, \dots, k - 1$
3. | 集合 $c = (x^2 - a)/p^j$，一个整数
4. | 将集合 $t = -c\,(2x)^{-1}$ 对 $p$ 取模，模 $p$ 下 $2x$ 的逆元
5. | 集合 $x = x + t\, p^j$
6. 返回 $x$，方程 $x^2 \equiv a \pmod{p^k}$的一个根
:::

第4步需要$2x$在模$p$下有逆元。由于$p$是奇数且不能整除$x$，这一点成立。每一步需要对约$k$位（以$p$为底）的数进行几次运算。Go 程序包使用`math/big`的任意大小整数，因此求出的根是精确的。循环体为：

```go file=examples/N3/padic/hensel.go region=lift
// x^2 - a = p^j c; find t with x + t p^j a root modulo p^(j+1).
c.Mul(x, x).Sub(c, a).Quo(c, pj)
inv.ModInverse(t.Lsh(x, 1), P) // the inverse of 2x modulo p
t.Mul(c, inv).Neg(t).Mod(t, P) // t = -c / (2x) modulo p
x.Add(x, t.Mul(t, pj))
pj.Mul(pj, P)
```

这些测试计算$-1$的两个 5 进平方根的前二十位数字。以$2$开头的根从低位起各位数字为$2, 1, 2, 1, 3, 4, 2, 3, 0, 3, 2, 2, 0, 4, 1, 3, 2, 4, 0, 4$。测试还验证：$x_k$与以$3$开头的根的前$k$位数字之和等于$5^k$。测试还对模$7$的幂求$2$的平方根，对模$13$的幂求$-1$的平方根，并逐次提升这些根。

::: check chk:cmpl-reals-padics
1. 求$x_3 = 57$与$x_4 = 182$之间、以及$57$与根$\xi$之间的 5 进距离。
2. 哪个有理数的 3 进数字是$2, 2, 2, \dots$？哪个有理数的数字是$1, 0, 1, 0, \dots$？
3. 从$x_1 = 3$开始，对$p = 5$和$a = -1$进行提升，计算$x_2$和$x_3$。
:::
