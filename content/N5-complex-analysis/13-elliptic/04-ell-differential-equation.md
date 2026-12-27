---
title: 微分方程
---

函数$\wp$和$\wp'$不是独立的。$\wp'$的平方是关于$\wp$的三次多项式，每一个椭圆函数都可以表示为这两个量的有理表达式。它们将椭圆函数的分析转化为一个三次方程的代数问题。

## 方程

我们记$g_2 = 60 G_4$和$g_3 = 140 G_6$，其中用到@def:ell-eisenstein的艾森斯坦级数。这两个数是格的*不变量*；当需要指明格时，我们写作$g_2(\Lambda)$和$g_3(\Lambda)$。

::: theorem thm:ell-differential-equation (℘ 的微分方程)
对所有 $z \notin \Lambda$，
$$ \wp'(z)^2 = 4 \wp(z)^3 - g_2 \wp(z) - g_3 . $$ {#eq:ell-differential-equation}
:::

::: proof
由@eq:ell-wp-laurent知，在$0$附近，
$$ \wp(z) = z^{-2} + 3 G_4 z^2 + 5 G_6 z^4 + O(z^6) , \qquad \wp'(z) = -2 z^{-3} + 6 G_4 z + 20 G_6 z^3 + O(z^5) . $$
将这些级数平方和立方，只保留到$z^0$的项：
$$ \wp'(z)^2 = 4 z^{-6} - 24 G_4 z^{-2} - 80 G_6 + O(z^2) , \qquad \wp(z)^3 = z^{-6} + 9 G_4 z^{-2} + 15 G_6 + O(z^2) . $$
所以
$$ \wp'(z)^2 - 4 \wp(z)^3 = -60 G_4 z^{-2} - 140 G_6 + O(z^2) = -g_2 \wp(z) - g_3 + O(z^2) , $$
因为$g_2 \wp(z) = 60 G_4 z^{-2} + O(z^2)$。函数$F = \wp'^2 - 4\wp^3 + g_2 \wp + g_3$是椭圆函数，其唯一的极点可能是格点。在$0$处它为$O(z^2)$，因此奇点是可去的，且$F(0) = 0$。由周期性可知，在每一个格点处都成立。由@thm:ell-liouville-constant可知$F$为常数，该常数为$F(0) = 0$。
:::

::: lean thm:ell-differential-equation
:::

用同样的方法，可以得到更多关系。将@eq:ell-differential-equation求导，再除以非零函数$2\wp'$：
$$ \wp'' = 6 \wp^2 - \frac{g_2}{2} . $$ {#eq:ell-wp-second}
比较@eq:ell-wp-second中的系数，可得所有$k \ge 4$的$G_{2k}$为$G_4$和$G_6$的多项式。@exr:ell-g8求得$G_8 = \frac37 G_4^2$。

这个方程用于检验数值计算。@alg:ell-wp通过截断和计算$\wp$、$\wp'$、$g_2$和$g_3$，@exr:ell-wp-compute则用它们来检验@eq:ell-differential-equation。

## 三个根

::: proposition prop:ell-distinct-roots (三个半周期) {lean="none: this library has only that the derivative is zero at the half periods, not that the three values are distinct"}
设$e_1 = \wp(\frac{\omega_1}{2})$、$e_2 = \wp(\frac{\omega_1 + \omega_2}{2})$和$e_3 = \wp(\frac{\omega_2}{2})$。则$\wp'$在三个半周期处有单零点，且在一个基本平行四边形内无其他零点。数$e_1, e_2, e_3$互不相同，且
$$ 4x^3 - g_2 x - g_3 = 4 (x - e_1)(x - e_2)(x - e_3) . $$ {#eq:ell-roots}
所以 $e_1 + e_2 + e_3 = 0$，判别式 $\Delta = g_2^3 - 27 g_3^2$ 不是 $0$。
:::

::: proof
设$u$是一个半周期，因此$2u \in \Lambda$且$u \notin \Lambda$。则$-u \equiv u$，又因为$\wp'$是奇函数且是椭圆函数，所以$\wp'(u) = \wp'(-u) = -\wp'(u)$。因此$\wp'(u) = 0$。三个半周期互不同余。由@thm:ell-zeros-poles可知，$\wp'$在一个基本平行四边形内恰有三个零点，因为它的阶为$3$。所以这些就是它的全部零点，且每个都是单零点。

函数$\wp - e_1$在$\frac{\omega_1}{2}$处为零，它的导数$\wp'$也在该处为零。因此$\frac{\omega_1}{2}$是至少$2$阶零点。$\wp - e_1$的阶为$2$，所以由@thm:ell-zeros-poles可知，它在一个基本平行四边形内没有其他零点。特别地，$\wp(\frac{\omega_1 + \omega_2}{2}) \ne e_1$且$\wp(\frac{\omega_2}{2}) \ne e_1$。对$e_2$作同样的论证，可得$e_2 \ne e_3$。

由@eq:ell-differential-equation可知，每个$e_j$都是$4x^3 - g_2 x - g_3$的根，因为$\wp'$在半周期处为零。以三个不同根$e_1, e_2, e_3$为零点、首项系数为$4$的三次多项式是@eq:ell-roots。$x^2$项的系数为$0$，因此$e_1 + e_2 + e_3 = 0$。三次多项式的判别式（差一个正因子）为$\Delta$，它不为$0$，因为根互不相同。
:::

对于满足$\bar\Lambda = \Lambda$的格，例如矩形格$\mathbb{Z} \omega_1 + \mathbb{Z} \omega_2$，其中$\omega_1 > 0$且$\omega_2 \in i \mathbb{R}$，不变量$g_2$和$g_3$是实数。在@fig:ell-wp-real中，三个根为$e_1 > e_2 > e_3$，其中$e_1$是$\wp$在实轴上的最小值。

## 每一个椭圆函数都来自 ℘

::: theorem thm:ell-rational-in-wp (椭圆函数是 ℘ 和 ℘′ 的有理函数。) {lean="none: needs the zeros and poles of the Weierstrass function with their orders; the proof is long"}
每个关于$\Lambda$的椭圆函数$f$都可以写成
$$ f = R_1(\wp) + \wp' \, R_2(\wp) $$ {#eq:ell-rational-in-wp}
其中有理函数为$R_1$和$R_2$。如果$f$是偶函数，则$f = R_1(\wp)$。
:::

::: proof
写成$f(z) = \frac{f(z) + f(-z)}{2} + \frac{f(z) - f(-z)}{2}$。第一部分是偶函数。第二部分是奇函数，它除以奇函数$\wp'$所得的商是偶函数。因此只需证明：偶椭圆函数$f \ne 0$（非零）是$\wp$的有理函数。

考察$f$的不在格点上的零点和极点。记$\operatorname{ord}_a f$为$a$处零点的阶，或极点阶的相反数。由于$f$是偶函数，故$\operatorname{ord}_{-a} f = \operatorname{ord}_a f$。若$a$是半周期，则$f(a + u) = f(-a - u) = f(a - u)$，所以$u \mapsto f(a + u)$是偶函数，从而$\operatorname{ord}_a f$是偶数。

现在收集这些因子。在一个基本平行四边形内，从每一对$\{ a, -a \}$中取一个不在半周期处的点$a$；这里的每对由两个不同余的零点或极点组成（都不是半周期）。给它配上因子$(\wp - \wp(a))^{\operatorname{ord}_a f}$。对每个满足$\operatorname{ord}_u f \ne 0$的半周期$u$，取因子$(\wp - \wp(u))^{\operatorname{ord}_u f / 2}$。令$g$为所有这些因子的乘积。当$a$不是半周期时，$\wp - \wp(a)$在$a$和$-a$处有单零点，且这两点不同余。当$u$是半周期时，它在$u$处有二重零点。在这两种情况下，它仅有的极点都是格点。

所以$f/g$是椭圆函数，它的零点和极点只能是格点。如果它不是常数，那么它在$0$处有极点，并且由@thm:ell-zeros-poles可知，在基本平行四边形内也有一个零点。这个零点也必须出现在$0$处，这是不可能的。因此$f/g$是常数$c$，而$f = c \, g$是$\wp$的有理函数。
:::

这个证明是构造性的：它只需要$f$的零点和极点。例如，$\wp(2z)$是偶椭圆函数，因此是$\wp(z)$的有理函数；@exr:ell-duplication可以求出它。奇函数$\wp'(z)^{-1}$等于$\wp' \cdot \frac{1}{\wp'^2} = \wp' \cdot \frac{1}{4\wp^3 - g_2\wp - g_3}$，这是@eq:ell-rational-in-wp形式，其中$R_1 = 0$。

::: check chk:ell-differential-equation
对于正方形格$\mathbb{Z} + \mathbb{Z} i$，我们求得$e_2 = 0$和$e_3 = -e_1$。（a）用$e_1$表示$g_2$和$g_3$。（b）利用由@fig:ell-wp-real得到的$e_1 \approx 6.8752$，计算$g_2$。（c）在半周期$\frac12$处，$\wp''$的值是多少？
:::
