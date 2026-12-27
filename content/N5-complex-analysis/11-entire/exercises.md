---
title: 练习
---

::: exercise exr:ent-products-converge {level=1}
判断哪些乘积收敛，并尽可能求出其值。

1. $\prod_{n \ge 2} \frac{n^3 - 1}{n^3 + 1}$. 提示：因式分解$n^3 \pm 1$，寻找相消的项。
2. $\prod_{n \ge 1} \big( 1 + \frac{i}{n} \big)$. 提示：查看部分积的模和幅角。
3. $\prod_{n \ge 2} \big( 1 + \frac{(-1)^n}{\sqrt{n}} \big)$，尽管 $\sum (-1)^n/\sqrt{n}$收敛。提示：将 $n = 2k$ 和 $n = 2k + 1$ 的因子配对。
:::

::: exercise exr:ent-zeros-order {level=1}
求零点及其阶数、函数的阶数以及零点的收敛指数。

1. $e^{z} - 1$.
2. $\sin(z^2)$.
3. $\cosh \sqrt{z} = \sum_{n \ge 0} \frac{z^n}{(2n)!}$.
4. $\prod_{n \ge 1} (1 - z/2^n)$. 证明当$r$很大时，$\log M(r) \le C (\log r)^2$成立。
:::

::: exercise exr:ent-jensen-polynomial {level=1}
设$p(z) = z^2 - 3z + 2$。计算$r = \frac{3}{2}$和$r = 3$时@eq:ent-jensen的两边。利用$\log |z - a|$在$|z| = r$上的平均值为$\log \max(r, |a|)$这一事实，并用@eq:ent-jensen在只有一个零点时证明该事实。
:::

::: exercise exr:ent-dyadic {level=2}
证明对$|z| < 1$
$$ \prod_{n = 0}^{\infty} \big( 1 + z^{2^n} \big) = \frac{1}{1 - z} . $$
提示：将部分积乘以$1 - z$。该公式表达了关于整数二进制数字的哪个事实？
:::

::: exercise exr:ent-cos-product {level=2}
1. 利用$\sin 2\pi z = 2 \sin \pi z \cos \pi z$和@eq:ent-sine-product证明
$$ \cos \pi z = \prod_{k=1}^{\infty} \Big( 1 - \frac{4z^2}{(2k - 1)^2} \Big) . $$
2. 由$z^2$的系数推导出$\sum_{k \ge 1} \frac{1}{(2k - 1)^2} = \frac{\pi^2}{8}$。
3. 对$\pi \tan \pi z$求对数导数以求得其部分分式。
:::

::: exercise exr:ent-order-sum-product {level=2}
设$f$和$g$为整函数，阶数分别为$\rho_f$和$\rho_g$。

1. 证明$fg$和$f + g$的阶至多为$\max(\rho_f, \rho_g)$。
2. 证明当$\rho_f \ne \rho_g$时，$f + g$的阶为$\max(\rho_f, \rho_g)$。
3. 证明$f'$的阶等于$f$的阶。提示：在半径为$r + 1$的圆上使用柯西估计，并结合$f(z) = f(0) + \int_0^z f'$。
4. 给出阶为$1$的$f$和$g$，使$f + g$的阶为$0$。
:::

::: exercise exr:ent-blaschke-two {level=2}
1. 求零点为$\frac{1}{2}$和$-\frac{1}{2}$及$B(0) > 0$、次数为$2$的布拉施克乘积$B$。
2. 证明对圆盘的自同构$\varphi$有$B(z) = \varphi(z^2)$，并求出$\varphi$。
3. 找出$\mathbb{D}$中$B$只取一次（不计重数）的取值点。在这些点处验证@cor:ent-finite-blaschke。
:::

::: exercise exr:ent-sinh-product {level=2}
1. 将$z = i$代入@eq:ent-sine-product求得$\prod_{n \ge 1} (1 + \frac{1}{n^2})$。
2. 令$z = ix$，其中$x$为实数，取对数并求导，求出$\sum_{n \ge 1} \frac{1}{n^2 + x^2}$。
3. 求这个和当$x \to 0$时的极限，并与$\sum 1/n^2$比较。
:::

::: exercise exr:ent-gamma-preview {level=2}
设 $G(z) = z \prod_{n \ge 1} (1 + \frac{z}{n}) e^{-z/n}$。

1. 证明$G$是整函数，亏格为$1$，在$0, -1, -2, \dots$处有单零点。
2. 证明 $G(z) G(-z) = -\frac{z \sin \pi z}{\pi}$。
3. 证明$\frac{G(z - 1)}{(z - 1) G(z)}$可延拓为一个无零点的整函数。第12章表明，它是一个常函数，等于$e^{\gamma}$，其中$\gamma$是欧拉常数。
:::

::: exercise exr:ent-compute-sine {level=2 compute=true}
使用@alg:ent-sine-product，在Go或其它语言中。

1. 计算 $P_N(z)$ 及误差 $|P_N(z) - \sin \pi z|$，对于 $z = 0.5$、$2.5$ 和 $0.5 + i$，以及 $N = 10$、$100$、$1000$ 和 $10^4$。
2. 验证$N$乘以相对误差是否接近$|z|^2$。
3. $n > N$的因式乘积接近$e^{-z^2/N}$。用此结果修正$P_N$，并找出新的误差。
:::

::: exercise exr:ent-lean-euler {level=2 lean=true}
Mathlib 将正弦乘积公式表述为`Complex.tendsto_euler_sin_prod`：对每个复数$z$，部分乘积$\pi z \prod_{j < n} (1 - z^2/(j + 1)^2)$趋近于$\sin \pi z$。在 Lean 中为一般复数$z$表述此结论。再推导出在$z = \frac{1}{2}$处，部分乘积趋近于$1$。
:::

::: lean exr:ent-lean-euler
:::

::: exercise exr:ent-weierstrass-proof {level=3}
本题探讨$p_n$在@thm:ent-weierstrass中的选择。

1. 设 $\sum_n |a_n|^{-(p + 1)} < \infty$，其中 $p \ge 0$ 为整数。证明常数选择 $p_n = p$ 满足 @eq:ent-weierstrass-condition。
2. 设 $a_n = \log(n + 1)$。证明没有常数 $p$满足 @eq:ent-weierstrass-condition，而 $p_n = n - 1$满足。
3. 构造一个整函数，使其在每个点 $\sqrt{n}$ 处有阶数为 $n$ 的零点，对所有 $n \ge 1$ 成立，且没有其他零点。可以使用哪个常数 $p$？
:::

::: exercise exr:ent-mittag-leffler-proof {level=3}
设 $\Lambda = \{ m + ni : m, n \in \mathbb{Z} \}$。

1. 证明$\sum_{\omega \in \Lambda, \, \omega \ne 0} |\omega|^{-s} < \infty$当且仅当$s > 2$。提示：$\Lambda$中满足$\max(|m|, |n|) = k$的点共有$8k$个。
2. 证明
$$ \wp(z) = \frac{1}{z^2} + \sum_{\omega \ne 0} \Big( \frac{1}{(z - \omega)^2} - \frac{1}{\omega^2} \Big) $$
在$\mathbb{C} \setminus \Lambda$上局部一致收敛，并且在$\Lambda$的每一点处有二阶极点。该级数使用哪些多项式$q_n$属于@thm:ent-mittag-leffler？
3. 证明去掉项$-\frac{1}{\omega^2}$后的级数不绝对收敛。
:::

::: exercise exr:ent-jensen-proof {level=3}
1. 证明 $\int_0^{2\pi} \log |1 - e^{it}| \, dt = 0$。提示：将 @eq:ent-jensen 应用于圆周 $|z| = r < 1$ 上的 $1 - z$，并令 $r \to 1$，在 $t = 0$ 附近对 $\log|1 - re^{it}|$ 给出界。
2. 推导出当$f$在圆周$|z| = r$上存在零点时，@eq:ent-jensen成立，且该积分作为反常积分收敛。
3. 利用第1部分的结论和因式分解$f(z) = c \prod (z - a_k)$，给出关于@thm:ent-jensen的第二种证明（针对多项式）。
:::

::: exercise exr:ent-noninteger-proof {level=3}
1. 设$P$为非常数多项式，$g$为次数为$d$的多项式。证明$P e^{g}$的阶为$d$。
2. 由@thm:ent-hadamard证明@cor:ent-noninteger-order。将第一个命题应用于$f - w$。
3. 求解$\cos \sqrt{z} = 2$的所有解，并验证解有无穷多个。
:::

::: exercise exr:ent-hadamard-borel {level=4 source=titchmarsh1939}
本题概述了蒂奇马什书中@thm:ent-hadamard的证明。

1. 证明 Borel–Carathéodory 引理。设$g$在$\bar D(0, R)$和$A(R) = \max_{|z| = R} \operatorname{Re} g(z)$的邻域内全纯。则对$r < R$
$$ \max_{|z| = r} |g(z)| \le \frac{2r}{R - r} A(R) + \frac{R + r}{R - r} |g(0)| . $$
提示：应用@prop:harm-schwarz-formula，或当$g(0) = 0$成立时将Schwarz引理应用于$(g - g(0)) / (2A - g)$。
2. 设$P$是阶为$\rho$的整函数的零点所构成的正规乘积。证明$\log |P(z)| \ge -|z|^{\rho + \varepsilon}$在序列$r \to \infty$上对$|z| = r$成立。
3. 将第1部分应用于$g = \log(f/P)$，可得$|g(z)| \le C r^{\rho + \varepsilon}$在这些圆上成立，并由此得出柯西估计。
:::

::: exercise exr:ent-quotient-region {level=4 source=weierstrass1876}
设$U$是有界区域，$f$在$U$上亚纯。本题证明：在$g$和$h$上全纯，且在$U$上全纯，其中$f = g/h$。该结论对所有区域都成立，一般情形可归结为此情形。

1. 设$b_1, b_2, \dots$为$f$的极点，每个极点按其阶数重复。对每个$n$，取一个最接近$b_n$的点$c_n \in \mathbb{C} \setminus U$。证明当极点有无穷多个时，$|b_n - c_n| \to 0$成立。
2. 证明乘积 $\prod_n E_n \big( \frac{b_n - c_n}{z - c_n} \big)$ 在 $U$ 上局部均匀收敛，且其零点是 $f$ 的极点及其阶数。
3. 如@thm:ent-quotient所示得出。
:::
