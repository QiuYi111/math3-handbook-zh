---
title: 答案与解法
---

## 自我检测

::: answer chk:ps-radius
1. 系数之比是$\frac{(n + 1)^2}{3 n^2} \to \tfrac13$，所以由@prop:ps-ratio-radius得$R = 3$。
2. $R = 2$。在$x = 4$处级数$\sum \frac1n$发散，在$x = 0$处级数$\sum \frac{(-1)^n}{n}$收敛，所以区间是$[0, 4)$。
3. 不是，由@lem:ps-domination可知。
:::

::: answer chk:ps-uniform
1. $\bigl|\frac{x^4}{1 - x}\bigr| \le \frac{0.2^4}{0.8} = 0.002$.
2. 在$[-\tfrac12, \tfrac12]$上，$|x^n/n| \le 2^{-n}$，由M判别法（@thm:weierstrass-m-test）知收敛是一致的。在$[-1, 0]$上，各项交替且绝对值递减，所以由@eq:ser-alternating-bound知，在$n$项之后的余项至多为$1/(n + 1)$，且收敛是一致的。
3. 它对$[-r, r]$只给出$r < 1$时的一致收敛性，而这样的区间都不包含$-1$。第2部分结合@thm:uniform-limit-continuous给出连续性。
:::

::: answer chk:ps-termwise
1. $\frac{2}{(1 - x)^3} = \sum_{n=0}^\infty (n + 2)(n + 1) x^n$，对$|x| < 1$成立。
2. 由@eq:ps-coefficient得$f^{(5)}(0) = 5! \, c_5 = 120 \cdot 36 = 4320$。
3. 对$|t| < 1$有$\frac{1}{1 - t^2} = \sum t^{2n}$，由@prop:ps-integrate得$\sum_{n=0}^\infty \frac{x^{2n+1}}{2n + 1}$。
:::

::: answer chk:ps-taylor-series
1. 由@cor:ps-uniqueness得$\frac{1}{2 - x} = \sum_{n=0}^\infty \frac{x^n}{2^{n+1}}$，半径为2。
2. 在1处的导数是$1, 3, 6, 6$，所以$x^3 = 1 + 3(x - 1) + 3(x - 1)^2 + (x - 1)^3$。
3. 由@thm:taylor-series-converges取$M = 1$和$K = 2$得$f = 0$。
:::

::: answer chk:ps-binomial
1. $(1 + x)^{1/3} = 1 + \frac{x}{3} - \frac{x^2}{9} + \frac{5 x^3}{81} - \cdots$.
2. $(1 + u)^{-1/2} = 1 - \frac{u}{2} + \frac{3 u^2}{8} - \cdots$。代入$u = -x^2$得$1 + \frac{x^2}{2} + \frac{3 x^4}{8} + \cdots$，对$|x| < 1$成立。
3. 点9在该级数的半径1之外。写出$\sqrt{10} = 3 \sqrt{1 + 1/9}$，并使用$x = \frac19$处的级数。
:::

::: answer chk:ps-abel
1. $\sum 1$发散，且$\frac{1}{1 - x} \to \infty$。
2. 极限是$\frac12$，而$\sum (-1)^n$发散。
3. 循环在$2k + 1 \le 110/\log_{10} 5 \approx 157.4$时运行，因此有$K_5 = 79$项。
:::

::: answer chk:ps-product
1. $x^n$的系数是偶数$k \le n$的个数，当$n = 0, 1, 2, 3$时，这些个数是$1, 1, 2, 2$。
2. 由$e_n = e_{n-1} - e_{n-2}$得$1, 1, 0, -1$。
3. 由@prop:ps-product可知半径至少为2。它可能更大：$\frac{1 - x/3}{1 - x/2}$和$\frac{1 - x/2}{1 - x/3}$的半径分别为2和3，而它们的乘积为1。
:::

## 练习题

::: solution exr:ps-radii
1. 系数之比是$\frac{n}{3(n + 1)} \to \frac13$，所以$R = 3$。
2. $\frac{c_{n+1}}{c_n} = \frac{n^n}{(n + 1)^n} = \frac{1}{(1 + 1/n)^n} \to \frac1e$，所以$R = e$。
3. 这个级数是几何级数 $\sum (x^3/8)^n$。它在 $|x^3| < 8$时收敛，即 $|x| < 2$，因此 $R = 2$。
4. 对$x \ne 0$，相邻两项绝对值之比为$\frac{x^2}{(2n + 2)(2n + 3)} \to 0$，所以由@thm:ratio-test得$R = \infty$。
:::

::: solution exr:ps-interval-ends
1. $R = 1$，中心为$-1$。在$x = 0$处级数$\sum 1/\sqrt n$由@prop:p-series发散，在$x = -2$处级数$\sum (-1)^n/\sqrt n$由@thm:alternating-series-test收敛。区间为$[-2, 0)$。
2. $R = 1$，且在$x = \pm 1$处，项$n (\pm 1)^n$不趋于0。区间为$(-1, 1)$。
3. $R = 4$，在$x = \pm 4$处级数$\sum (\pm 1)^n/n^2$绝对收敛。区间为$[-4, 4]$。
:::

::: solution exr:ps-coefficients
1. 对$|x| < 1$有$f(x) = \sum (-1)^n x^{2n}$。$x^3$的系数是0，所以$f'''(0) = 0$。$x^{10}$的系数是$(-1)^5 = -1$，所以$f^{(10)}(0) = -10! = -3628800$。
2. 对$|x| < 1$有$g(x) = \sum_{n \ge 2} x^n$。$x^5$的系数是1，所以$g^{(5)}(0) = 5! = 120$。
:::

::: solution exr:ps-differentiate-geometric
1. 由@thm:power-series-differentiable，$\sum_{n \ge 1} n x^{n-1} = \frac{1}{(1 - x)^2}$。乘以$x$，再代入$x = \frac12$。
2. 对$\sum n x^n = \frac{x}{(1 - x)^2}$求导：
$$ \sum_{n \ge 1} n^2 x^{n-1} = \frac{(1 - x)^2 + 2x(1 - x)}{(1 - x)^4} = \frac{1 + x}{(1 - x)^3} . $$
乘以 $x$。在 $x = \frac12$处，和为 $\frac{(1/2)(3/2)}{1/8} = 6$。
:::

::: solution exr:ps-artanh
1. $L(-x) = -\sum \frac{x^n}{n}$，所以$L(x) - L(-x) = \sum \frac{(-1)^{n+1} + 1}{n} x^n$。它的系数当$n$为奇数时为$\frac2n$，当$n$为偶数时为0。
2. $L(\frac13) - L(-\frac13) = \ln \frac43 - \ln \frac23 = \ln 2$.
3. 每一项至多是前一项的$\frac19$，所以余项至多等于被省略的第一项乘以$1 + \frac19 + \frac{1}{81} + \dots = \frac98$。当$N = 9$时这个界是$1.02 \times 10^{-10}$，当$N = 10$时是$1.02 \times 10^{-11}$，所以10项就够了。它们的和为$0.6931471805498\ldots$，误差为$1.01 \times 10^{-11}$。@ex:ps-ln2的20项只给出$4.6 \times 10^{-8}$，因为该级数的比值是$\frac12$。
:::

::: solution exr:ps-ratio-not-enough
1. 当$n$为偶数时，$\frac{c_{n+1}}{c_n} = \frac{1}{3^n} \to 0$。当$n$为奇数时，$\frac{c_{n+1}}{c_n} = 3^{n+1} \to \infty$。所以比值没有极限。
2. $\sqrt[n]{c_n}$当$n$为偶数时是3，当$n$为奇数时是1，所以$R = \frac13$。
3. 在$x = \pm \frac13$处，$n$为偶数的项是1，所以级数在两个端点都发散。
:::

::: solution exr:ps-cube-root
1. $\bigl(\frac54\bigr)^3 \cdot \frac{128}{125} = \frac{125}{64} \cdot \frac{128}{125} = 2$.
2. 系数是$1, \frac13, -\frac19, \frac{5}{81}, -\frac{10}{243}$，接下来的两个是$\frac{22}{729}$和$-\frac{154}{6561}$。因为$\binom{1/3}{n+1} = \binom{1/3}{n} \cdot \frac{1/3 - n}{n + 1}$，且当$n \ge 1$时这个因子为负、绝对值小于1，所以各项交替且递减。由@thm:alternating-series-test知，误差至多为被省略的第一项。
3. 设$S_n$为直到$x^n$的各项之和。$\frac54 S_n$的误差至多为$\frac54 \bigl|\binom{1/3}{n+1}\bigr| x^{n+1}$。当$n = 4$时它是$3.0 \times 10^{-10}$，当$n = 5$时它是$5.6 \times 10^{-12}$。所以六项就够了，并且
$$ \frac54 S_5 = \frac{23069843443}{18310546875} = 1.2599210499003\ldots , $$
其真实误差为$5.5 \times 10^{-12}$。
:::

::: solution exr:ps-ode
1. 由@thm:power-series-differentiable和@cor:ps-uniqueness，$y' = y$意味着$(n + 1) c_{n+1} = c_n$。代入$c_0 = 1$得$c_n = \frac{1}{n!}$，且$R = \infty$，这个级数是一个解。
2. $y'' = -y$表示$c_{n+2} = -\frac{c_n}{(n + 2)(n + 1)}$。这给出了第一种情况下的$c_{2k+1} = \frac{(-1)^k}{(2k + 1)!}$和$c_{2k} = 0$，以及第二种情况下的$c_{2k} = \frac{(-1)^k}{(2k)!}$和$c_{2k+1} = 0$，两者均具有$R = \infty$。
:::

::: solution exr:ps-machin
1. 该函数对$n = 10$返回$(K_5, K_{239}, E) = (14, 4, 260)$，对$n = 100$返回$(79, 23, 1376)$，对$n = 1000$返回$(722, 212, 12420)$。当$t = \lfloor S/m^{2k+1} \rfloor = 0$时循环停止，即对满足$m^{2k+1} > S$的最小$k$停止，所以$2K_m + 1 \approx (n + g)/\log_{10} m$。当$n = 1000$和$g = 10$时，预测值为$1010/1.398 \approx 722.5$和$1010/4.757 \approx 212.3$。
2. $E = 16(K_5 + 1) + 4(K_{239} + 1)$的增长类似于$12(n + g)$，大约在$1.2 \times 10^7$范围内持续$n = 10^6$时间，因此$E/10^g \approx 10^{-3}$。第9步仅在$n$位之后的$g$个数字距离某个$10^g$的倍数不超过$E$时才会失败，这种情况很少见。然后`Pi`返回`ErrUndecided`，由更大的$g$作出决定。
3. $b_k = \frac{1}{2k + 1}$项是凸的，因此尾部$R_K = b_K - b_{K+1} + \cdots$递减，且$R_K + R_{K+1} = b_K$得出$R_K \ge \frac{b_K}{2}$。$K$项的误差至少为$\frac{2}{2K + 1}$，因此需要$K > 10^{1000}$才能达到1000位数字。
:::

::: solution exr:ps-fibonacci
1. $\frac{F_{n+2}}{F_{n+1}} \to \varphi$，所以 $R = \frac{1}{\varphi}$ 由 @prop:ps-ratio-radius。
2. $1 - x - x^2$的零点是$\frac{-1 \pm \sqrt 5}{2}$，也就是$0.618\ldots$和$-1.618\ldots$，且$\frac{\sqrt 5 - 1}{2} = \frac{2}{1 + \sqrt 5} = \frac{1}{\varphi}$。由@ex:ps-fibonacci可知，当$|x| < \frac{1}{\varphi}$时，和为$\frac{1}{1 - x - x^2}$。如果级数在$\frac{1}{\varphi}$处收敛，且和为$s$，那么由于各项均为正，对$0 < x < \frac{1}{\varphi}$，有$\frac{1}{1 - x - x^2} \le s$。但当$x \to \frac{1}{\varphi}$时，$1 - x - x^2 \to 0^+$。
:::

::: hint exr:ps-binomial-end
1. 使用$\binom{1/2}{n+1} = \binom{1/2}{n} \frac{1/2 - n}{n + 1}$和$\bigl|\binom{1/2}{n}\bigr| \le \frac{1}{2n}$，再使用@thm:alternating-series-test和@thm:abel。2. 对于$0 < y < 1$，由$\sum_{n=1}^N \bigl|\binom{1/2}{n}\bigr| y^n \le 1 - \sqrt{1 - y} \le 1$可知，部分和在$x = -1$处递减，并且始终至少为0。然后使用@thm:abel。
:::

::: hint exr:ps-log2-direct
$\frac{1}{1 + t} = \sum_{k=0}^{n-1} (-t)^k + \frac{(-t)^n}{1 + t}$。在$[0, 1]$上积分，得到$\ln 2 = \sum_{k=0}^{n-1} \frac{(-1)^k}{k + 1} + (-1)^n \int_0^1 \frac{t^n}{1 + t} \, dt$，且$0 \le \int_0^1 \frac{t^n}{1 + t} \, dt \le \int_0^1 t^n \, dt = \frac{1}{n + 1}$。
:::

::: hint exr:ps-recenter
将$(a + h)^n$用二项式定理展开。绝对值的双重级数和为$\sum |c_n| (|a| + |h|)^n < \infty$，因此可以任意交换求和顺序[@knopp1990]。然后将@cor:ps-smooth应用于$h \mapsto f(a + h)$。
:::

::: hint exr:ps-harmonic-product
1. 与$\sum x^n$和$\sum n x^n$比较。2. 和为$\frac{\ln 2}{1/2} = 2 \ln 2 \approx 1.3863$。3. 当$H_0 = 0$时，$(1 - x) \sum H_n x^n$的系数为$H_n - H_{n-1} = \frac1n$。所以$(1 - x) \sum H_n x^n = \sum_{n \ge 1} \frac{x^n}{n}$，其导数为$\frac{1}{1 - x}$。与$-\ln(1 - x)$的导数比较，并使用@prop:zero-derivative-constant。
:::

::: hint exr:ps-tauber
设 $s_N = \sum_{n \le N} c_n$。则 $s_N - f(x) = \sum_{n \le N} c_n (1 - x^n) - \sum_{n > N} c_n x^n$。第一个和式使用 $1 - x^n \le n(1 - x)$，第二个和式在 $n$ 较大时使用 $|c_n| \le \varepsilon/n$，并代入 $x = 1 - \frac1N$。平均值 $\frac1N \sum_{n \le N} n |c_n|$ 趋于 0，因为 $n c_n \to 0$。对于第二部分，当 $n$ 是平方数时设为 $c_n = \frac1n$，否则设为 $c_n = 0$。
:::
