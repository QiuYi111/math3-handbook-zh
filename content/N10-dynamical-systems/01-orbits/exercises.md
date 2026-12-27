---
title: 练习
---

::: exercise exr:orb-squaring-orbits {level=1}
设$f(x) = x^2$是$\mathbb{R}$上的映射。对每个$x \in \mathbb{R}$，描述$x$的正向轨道，判断$x$是不动点、周期点还是最终周期点，并求出$\omega(x)$。哪些点没有原像？哪些点有两个原像？
:::

::: exercise exr:orb-quadratic-minus-one {level=1}
设 $f(x) = x^2 - 1$。

1. 求$f$的不动点，并判断它们是吸引还是排斥。
2. 证明 $\{ 0, -1 \}$ 是一个 $2$-循环，并计算其乘数。
3. 解$f^2(x) = x$，并证明$f$没有其他$2$-循环。
:::

::: exercise exr:orb-classify {level=1}
求每个映射的不动点，并判断它们是吸引的、排斥的还是中性的。对每个映射，各自从一个初始点出发画蛛网图。

1. $x \mapsto \cos x$在$\mathbb{R}$上。
2. $x \mapsto x^3$在$\mathbb{R}$上。
3. $x \mapsto \frac12 x + \frac1x$在$(0, \infty)$上。
:::

::: exercise exr:orb-doubling-prime {level=2}
设$P_n$为二倍映射的素周期为$n$的点的个数。

1. 计算@eq:orb-divisor-sum给出的$P_n$，其中$n \le 8$。
2. 设$p$为质数。证明$P_p = 2^p - 2$，并证明$P_p / p$是素周期为$p$的循环的个数。
3. 推导出$p$整除$2^p - 2$。这是费马小定理的一个情形。
:::

::: exercise exr:orb-floyd {level=2}
1. 手动对翻倍映射和$x_0 = \frac{1}{10}$运行@alg:orb-orbit。记录$k$、$\mu$和$\lambda$的值。
2. 设$x = p/q$化为最简分数，其中$q = 2^e q'$且$q'$为奇数。证明$D^e(x)$的分母为奇数，且对$j < e$，$D^j(x)$的分母不是奇数。由此得出$x$的预周期为$e$。
3. 证明$x$的周期是最小的$\lambda \ge 1$，满足$2^\lambda \equiv 1 \pmod{q'}$。
:::

::: exercise exr:orb-power-conjugacy {level=2}
设$f(x) = 2x$和$g(x) = 3x$在$[0, \infty)$上。

1. 求$\gamma > 0$，使得$h(x) = x^\gamma$是$f$到$g$的共轭。
2. 证明$h$是$(0, \infty)$的微分同胚，但$h^{-1}$在$0$处不可导。
3. 证明从$f$到$g$在$[0, \infty)$上的共轭不是微分同胚。（提示：在$0$处对$h \circ f = g \circ h$求导。）
:::

::: exercise exr:orb-two-cycle-born {level=2}
对参数$\mu > 3$的逻辑斯蒂映射，设$q_1 < q_2$为@ex:orb-logistic-two-cycle的$2$-周期。

1. 证明$q_1$和$q_2$在$\mu \to 3$下趋近于固定点$p_3 = \frac23$。
2. 证明$\mu > 1 + \sqrt6$时周期轨道是排斥的，且当$\mu = 1 + \sqrt6$时其乘子为$-1$。
3. 求$\mu = 4$时的$2$-周期及其乘子，并与帐篷映射的$2$-周期$\{ \frac25, \frac45 \}$在$h$下的像比较。
:::

::: exercise exr:orb-degree-power {level=2}
通过$x \mapsto e^{2\pi i x}$将圆$\mathbb{R}/\mathbb{Z}$与$\mathbb{C}$的单位圆等同起来。

1. 证明：对整数$d$，$z \mapsto z^d$是圆映射$x \mapsto dx$，并求它的度数。
2. 求$z \mapsto \bar z$与$z \mapsto z^2 \bar z^5$的次数。
3. 证明：不满射的圆映射的度数为$0$。
:::

::: exercise exr:orb-degree-minus-one {level=2}
1. 证明：一个连续的圆映射若其度为$-1$，则至少有两个不动点。求出反射$x \mapsto -x$的不动点。
2. 证明：度数为$1$的同胚可能没有不动点，也可能有无穷多个不动点。
3. 设$f$是度数为$-1$的同胚。证明$f^2$的度数为$1$，且至少有两个不动点。
:::

::: exercise exr:orb-suspension {level=2}
1. 证明环面$\mathbb{R}^2/\mathbb{Z}^2$上的线性流$x' = 1$、$y' = \alpha$在圆$x = 0$上的庞加莱映射为$R_\alpha$，返回时间为$1$。
2. 证明这个流是$R_\alpha$的悬垂流。
3. 使用@thm:orb-irrational-rotation证明：对任意无理$\alpha$，该流的每条轨道在环面上都是稠密的。
:::

::: exercise exr:orb-count-periodic {level=2 compute=true}
统计帐篷映射和逻辑斯蒂映射$L(x) = 4x(1 - x)$的周期为$n$的点数，其中$n = 1, \ldots, 14$。

1. 对帐篷映射，用@alg:orb-periodic-count，借助程序包`iterate`或自己编写的程序，验证计数$2^n$。
2. 对于$L$，在$[0, 1]$的等距点网格上统计$L^n(x) - x$的符号变化，网格有$N + 1$个点，取$N = 10^5$和$N = 10^6$，并与$2^n$比较。
3. 解释这一差异。$L^n$的各个分支在$[0, 1]$的哪部分最窄？窄到什么程度？
:::

::: exercise exr:orb-lean {level=2 lean=true}
在Lean中证明$0$是函数$f(x) = x^2 - 1$在$\mathbb{R}$上的周期为$2$的周期点，形式为Mathlib中的`Function.IsPeriodicPt f 2 0`，且满足`norm_num`。然后证明$0$不是不动点，并且其最小周期为`Function.minimalPeriod f 0`，即$2$。
:::

::: exercise exr:orb-neutral-cases {level=3}
1. 证明$0$是$x \mapsto x - x^3$的吸引不动点，是$x \mapsto x + x^3$的排斥不动点，并求出第一个映射的轨道趋近于$0$的速率。
2. 通过研究二次迭代，证明$0$对$x \mapsto -x + x^3$是吸引的，对$x \mapsto -x - x^3$是排斥的。
3. 设$p$是区间上$C^1$映射的不动点。若$p$是吸引的，则$|f'(p)| \le 1$；若$p$是排斥的，则$|f'(p)| \ge 1$。
:::

::: exercise exr:orb-conjugacy-keeps {level=3}
设$h$是从$f \colon X \to X$到$g \colon Y \to Y$的共轭。

1. 证明@thm:orb-conjugacy-keeps的第3部分：$h(\omega(x)) = \omega(h(x))$。
2. 证明第4部分：$p$对$f$是吸引的，当且仅当$h(p)$对$g$是吸引的；排斥的情形同理。
3. 设$h$仅为半共轭。证明$h(\omega(x)) \subseteq \omega(h(x))$，当$X$紧致时取等号。
:::

::: exercise exr:orb-subgroup-rotation {level=3}
本题给出@thm:orb-irrational-rotation的另一种密度证明。

1. 设$G$是$(\mathbb{R}, +)$的一个子群，且不同于$\{ 0 \}$，并设$a = \inf \{ g \in G : g > 0 \}$。证明：若$a > 0$，则$G = a\mathbb{Z}$；若$a = 0$，则$G$在$\mathbb{R}$中稠密。
2. 设$\alpha$为无理数。证明$\mathbb{Z} + \alpha \mathbb{Z}$不具有$a\mathbb{Z}$的形式，因此是稠密的。
3. 由此推出$0$在$R_\alpha$下的正向轨道是稠密的，进而每条正向轨道都是稠密的。
:::

::: exercise exr:orb-chebyshev {level=3}
设$C(x) = 2x^2 - 1$在$[-1, 1]$上。

1. 证明$C(\cos \theta) = \cos 2\theta$，并证明$k(x) = \cos \pi x$是帐篷映射到$C$的共轭。
2. 找出一个仿射映射$a(x) = sx + t$，使其将$C$共轭到逻辑映射$L(x) = 4x(1 - x)$，并进行复合，从而得到@prop:orb-tent-logistic的第二个证明。
3. 以闭式求出$C$的所有$3$-周期点，并将它们分成循环。
:::

::: exercise exr:orb-newton-doubling {level=4 source=devaney2003}
$g(x) = x^2 + 1$的牛顿法是$\mathbb{R} \setminus \{ 0 \}$上的$N(x) = \frac12 (x - 1/x)$。德瓦尼的教科书把它当作动力系统来处理[@devaney2003]。

1. 证明：只要$2\theta \not\equiv 0$，$h(\theta) = \cot(\pi \theta)$就是$(0, 1)$到$\mathbb{R}$的同胚，且满足$N(h(\theta)) = h(2\theta \bmod 1)$。
2. 将$N$按$N(0) = N(\infty) = \infty$延拓到$\mathbb{R} \cup \{ \infty \}$，并证明它与圆上的二倍映射共轭。
3. 由此推出$N$的周期点在$\mathbb{R}$中稠密，且$N$有稠密轨道。以闭式求出$N$的一个$2$-周期。
4. 阅读德瓦尼对牛顿法的论述，并将其论证与你的方法进行比较。
:::

::: exercise exr:orb-poincare-torus {level=4 source=poincare1885}
在关于微分方程所定义曲线的回忆录第三部分[@poincare1885]中，庞加莱研究了环面上的积分曲线。

1. 阅读关于环面的这一章。他沿哪条截线切割环面？他怎样称呼截线上一点在返回映射下的像？
2. 他证明返回映射保持截线上各点的循环次序。请利用两条解轨不能相交这一事实，解释这为什么成立。
3. 他引入了一个数，用来度量返回映射的平均旋转。计算@exr:orb-suspension的返回映射$R_\alpha$的这个数，并将他对有理值和无理值所得的结论与@thm:orb-irrational-rotation比较。
:::
