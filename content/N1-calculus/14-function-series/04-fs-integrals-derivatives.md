---
title: 极限的积分与导数
---

兰兰的帐篷函数$g_n$在@sec:fs-pointwise处具有整数1，并且在每一点上趋于0。它们的范数是$\lVert g_n \rVert_{[0, 1]} = 2n$，因此收敛并非一致的。在一致收敛的情况下，$f_n$与$f$图形之间的面积位于高度为$2\lVert f_n - f \rVert$的条带内，该条带覆盖$[a, b]$，因而趋于0。下面的定理对连续函数的情况给出了精确描述，即@thm:continuous-integrable的情形。

::: theorem thm:uniform-limit-integral (均匀极限的积分)
设$f_n$在$[a, b]$上连续，且$f_n \to f$在$[a, b]$上一致成立。则$f$连续，且
$$ \left| \int_a^x f_n - \int_a^x f \right| \le (b - a)\, \lVert f_n - f \rVert_{[a, b]} \quad\text{for all } x \in [a, b] . $$ {#eq:fs-integral-bound}
特别地，$\int_a^b f_n \to \int_a^b f$，且函数$x \mapsto \int_a^x f_n$在$[a, b]$上一致收敛于$x \mapsto \int_a^x f$。
:::

::: proof
极限$f$由@thm:uniform-limit-continuous连续，因此所有积分都由@thm:continuous-integrable存在。代入$\varepsilon_n = \lVert f_n - f \rVert_{[a, b]}$。则对$t \in [a, x]$有$-\varepsilon_n \le f_n(t) - f(t) \le \varepsilon_n$。积分是线性的，并保持不等式（@thm:integral-properties），所以
$$ -(x - a)\varepsilon_n \le \int_a^x f_n - \int_a^x f \le (x - a)\varepsilon_n , $$
$x - a \le b - a$给出@eq:fs-integral-bound。@eq:fs-integral-bound的右边与$x$无关，并由@prop:fs-uniform-norm趋于0。
:::

::: lean thm:uniform-limit-integral
:::

::: example ex:fs-integral-limits (积分的极限)
1. 在$f_n(x) = \sqrt{x^2 + 1/n^2}$关于@ex:fs-uniform的$[0, 1]$上，该定理给出$\int_0^1 f_n \to \int_0^1 x \,dx = \tfrac12$，误差至多为$1/n$。我们无需$\int_0^1 f_n$的公式。
2. 这个定理给出的是充分条件，不是必要条件。在$[0, 1]$上，$\int_0^1 x^n\,dx = 1/(n + 1) \to 0 = \int_0^1 f$成立，其中$f$是逐点极限，尽管收敛不是一致的。
:::

导数需要更多条件。$f_n$的均匀收敛性说明图像彼此接近；但它对斜率一无所知。@fig:fs-uniform-not-derivative展示了$f_n(x) = \sin(nx)/n$，其中包含$\sin$（见第16章）。由于$|\sin| \le 1$，故$\lVert f_n \rVert \le 1/n$，因此$f_n \to 0$在$\mathbb{R}$上均匀成立。但$f_n'(x) = \cos(nx)$在大多数点上无极限；在$x = 0$处，对于每一个$n$，其值为1，而极限0的导数为0。

::: figure fig:fs-uniform-not-derivative {fig=n1-uniform-not-derivative width=1}
(a) 在$[0, \pi]$上，$n = 4$时$\sin(nx)/n$（虚线）和$n = 16$时的图像，都落在$-\tfrac14$与$\tfrac14$之间的带内。随着$n$增大，波变得越来越平，并且$f_n \to 0$一致收敛。(b) 同样这些$n$下的导数$\cos(nx)$。对每个$n$，它们都在$-1$与$1$之间摆动，并不趋于极限的导数 0。
:::

因此，假设必须建立在导数之上。我们对具有连续导数的函数（属于$C^1$类@def:class-ck）陈述该定理，其中微积分基本定理提供了简明的证明。@exr:fs-derivative-mvt消除了对导数连续性的要求。

::: theorem thm:uniform-limit-derivative (极限的导数)
设每个$f_n$在$[a, b]$上具连续导数，$f_n' \to g$在$[a, b]$上一致收敛，且$(f_n(c))$在某个$c \in [a, b]$处收敛。则$(f_n)$在$[a, b]$上一致收敛到函数$f$，且$f$在$[a, b]$上可导，其导数为$f' = g$。
:::

::: proof
设 $L = \lim f_n(c)$。由 @thm:ftc-second，得 $f_n(x) = f_n(c) + \int_c^x f_n'$ 对于 $x \in [a, b]$，其中 $\int_c^x = -\int_x^c$ 对于 $x < c$。极限 $g$ 由 @thm:uniform-limit-continuous 连续。定义
$$ f(x) = L + \int_c^x g . $$
对于$x \in [a, b]$，在$c$与$x$之间的区间上，由@thm:uniform-limit-integral的界可得，
$$ |f_n(x) - f(x)| \le |f_n(c) - L| + \left| \int_c^x (f_n' - g) \right| \le |f_n(c) - L| + (b - a)\lVert f_n' - g \rVert_{[a, b]} . $$
右边与$x$无关且趋于0，因此$f_n \to f$在整体上成立。由于$g$连续，@thm:ftc-first得出$f'(x) = g(x)$对$x \in [a, b]$成立。
:::

::: example ex:fs-derivative-limit (一个具有已知导数的极限)
设$f_n(x) = x + \dfrac{x^2}{2} + \dfrac{x^3}{3} + \cdots + \dfrac{x^n}{n}$在$[-\tfrac12, \tfrac12]$上。则$f_n(0) = 0$，且$f_n'(x) = 1 + x + \cdots + x^{n-1}$。对于$|x| \le \tfrac12$，
$$ \left| f_n'(x) - \frac{1}{1 - x} \right| = \frac{|x|^n}{1 - x} \le \frac{2^{-n}}{1/2} = 2^{1-n} , $$
所以$f_n' \to 1/(1 - x)$一致地成立。由@thm:uniform-limit-derivative可知，$f_n$一致收敛到一个函数$f$，且满足$f(0) = 0$和$f'(x) = 1/(1 - x)$。第16章指出$f(x)$等于$-\ln(1 - x)$。
:::

::: pitfall pit:fs-smooth-to-corner
可微函数列的逐点一致极限不一定可微。@ex:fs-uniform中的函数$\sqrt{x^2 + 1/n^2}$处处有导数，并且一致收敛到在 0 处没有导数的$|x|$。它们的导数$x/\sqrt{x^2 + 1/n^2}$在$x < 0$时趋于$-1$，在 0 处趋于 0，在$x > 0$时趋于 1。这个极限有跳跃，所以它们不可能一致收敛。@thm:uniform-limit-derivative不适用，其结论也不成立。
:::

::: check chk:fs-integrals-derivatives
1. 证明$\dfrac{x}{1 + x^n} \to x$在$[0, \tfrac12]$上一致成立，并求$\lim_n \int_0^{1/2} \dfrac{x}{1 + x^n}\,dx$。
2. 设 $f_n(x) = x^n/n$ 在 $[0, 1]$ 上。$f_n$ 是否一致收敛？导数 $f_n'$ 是否一致收敛？
3. 在证明@thm:uniform-limit-derivative时，哪里用到了$(f_n(c))$收敛？举例说明这一假设的必要性。
:::
