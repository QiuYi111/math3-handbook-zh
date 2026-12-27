---
title: 级数的和
---

由@ex:res-cot，函数$\pi \cot \pi z$在每个整数处有一阶极点，留数为$1$。若$f$在整数$n$处全纯，则由@prop:res-simple-pole，乘积$\pi \cot(\pi z) f(z)$在该整数处的留数为$f(n)$。因此和$\sum f(n)$可以写成留数之和。若大闭合曲线上的积分趋于$0$，则整数处和$f$的极点处的留数之和等于$0$。

## 正方形

设$C_N$是顶点为$(N + \frac12)(\pm 1 \pm i)$的正方形的边界，沿逆时针方向，其中$N = 1, 2, \dots$。各边从相邻两整数中间穿过，不与$\pi \cot \pi z$的任何极点相交，如图@fig:res-squares所示。

::: figure fig:res-squares {fig=n5-res-squares width=0.55}
正方形$C_1$、$C_2$和$C_3$的顶点为$(N + \frac12)(\pm 1 \pm i)$；图中还画出了$\pi \cot \pi z$在整数处的极点，以及$\frac{1}{z^2 + 1}$的极点$\pm i$。在每个正方形上，$|\cot \pi z| \le \coth \frac{\pi}{2} \approx 1.090$。
:::

::: lemma lem:res-cot-bound (正方形上的余切)
对任意$N \ge 1$和$z \in C_N^*$，有$|\cot \pi z| \le \coth \frac{\pi}{2} < 2$。
:::

::: proof
在竖直边上，$z = \pm (N + \frac12) + iy$。余切满足$\pi$和$\cot(w + \frac{\pi}{2}) = -\tan w$，所以$\cot \pi z = -\tan(i\pi y) = -i \tanh \pi y$，其模小于$1$。在水平边上，$z = x + iy$，且$|y| = N + \frac12 \ge \frac12$。令$q = e^{2\pi i z}$，则$\cot \pi z = i \frac{q + 1}{q - 1}$和$|q| = e^{-2\pi y}$。当$y \ge \frac12$时，$|q| \le e^{-\pi}$，$|\cot \pi z| \le \frac{1 + e^{-\pi}}{1 - e^{-\pi}} = \coth \frac{\pi}{2}$。当$y \le -\frac12$时，同样的界成立，只需把$q$换成$1/q$。
:::

::: lean lem:res-cot-bound
:::

## 有理函数的求和

::: theorem thm:res-series-sum (用留数求和) {lean="none: rests on thm:res-residue-theorem"}
设$f = P/Q$是有理函数，且$\deg Q \ge \deg P + 2$，其极点为$a_1, \dots, a_k$。则
$$ \sum_{n \in \mathbb{Z}, \, n \ne a_j} f(n) = -\sum_{j=1}^{k} \operatorname{Res}\big( \pi \cot(\pi z) f(z), a_j \big) , $$ {#eq:res-series-sum}
其中左边的和遍历不是$f$的极点的那些整数，并且绝对收敛。
:::

::: proof
对于大的$|z|$，$|f(z)| \le K/|z|^2$，因此通过与$\sum 1/n^2$比较，该级数绝对收敛。令$g(z) = \pi \cot(\pi z) f(z)$。它的极点是整数以及$a_j$。取$N$足够大，使得所有$|a_j| < N$。曲线$C_N$关于整数$n$的指标为$1$，其中$|n| \le N$，并且关于每个$a_j$的指标也如此。根据@thm:res-residue-theorem，
$$ \oint_{C_N} g(z) \, dz = 2\pi i \Big( \sum_{|n| \le N, \, n \ne a_j} f(n) + \sum_{j=1}^{k} \operatorname{Res}(g, a_j) \Big) . $$
在$C_N$上，$|z| \ge N + \frac12$，所以由@lem:res-cot-bound得$|g| \le 2\pi K/N^2$。$C_N$的长度为$4(2N + 1)$，其积分至多为$\frac{8\pi K (2N + 1)}{N^2} \to 0$。令$N \to \infty$。
:::

::: example ex:res-sum-squares-plus (求$1/(n^2 + b^2)$的和)
设$b > 0$和$f(z) = \frac{1}{z^2 + b^2}$，极点为$\pm ib$。由@eq:res-simple-pole和$\cot(iw) = -i \coth w$，
$$ \operatorname{Res}(g, ib) = \frac{\pi \cot(i\pi b)}{2ib} = -\frac{\pi \coth \pi b}{2b} , $$
在$-ib$处的留数相同。所以
$$ \sum_{n \in \mathbb{Z}} \frac{1}{n^2 + b^2} = \frac{\pi}{b} \coth \pi b . $$ {#eq:res-sum-b}
当$b = 1$时，其值为$\pi \coth \pi \approx 3.1533$。
:::

::: proposition prop:res-basel (平方倒数之和)
$$ \sum_{n=1}^{\infty} \frac{1}{n^2} = \frac{\pi^2}{6} . $$
:::

::: proof
把@thm:res-series-sum用于$f(z) = \frac{1}{z^2}$，其唯一的极点是$0$。由@sec:res-residues，$\frac{\pi \cot \pi z}{z^2}$在$0$处的留数为$-\frac{\pi^2}{3}$，这由@eq:res-cot-series得出。所以$\sum_{n \ne 0} \frac{1}{n^2} = \frac{\pi^2}{3}$，且$n$与$-n$两项相等。
:::

::: lean prop:res-basel
:::

图@fig:res-basel显示了该级数收敛得多么慢。取$N$项后的误差为$\sum_{n > N} \frac{1}{n^2}$，由N1的积分判别法可知，它介于$\frac{1}{N + 1}$与$\frac{1}{N}$之间。留数计算则直接给出极限。

::: figure fig:res-basel {fig=n5-res-basel width=0.6}
部分和$s_N = \sum_{n=1}^{N} \frac{1}{n^2}$对应$N = 1, \dots, 30$，极限为$\frac{\pi^2}{6} \approx 1.6449$。误差$\frac{\pi^2}{6} - s_N$约为$\frac1N$：当$N = 10$时为$0.0952$，当$N = 30$时为$0.0328$。
:::

同样的方法也能求和在非整数点有二阶极点的级数。

::: example ex:res-shifted-squares (求$1/(n + a)^2$的和)
设$a$是实数且不是整数，令$f(z) = \frac{1}{(z + a)^2}$，它在$-a$处有二阶极点。由@eq:res-higher-pole，$\frac{\pi \cot \pi z}{(z + a)^2}$在$-a$处的留数是$\pi \cot \pi z$在$-a$处的导数，即$-\frac{\pi^2}{\sin^2 \pi a}$。所以由@thm:res-series-sum得
$$ \sum_{n \in \mathbb{Z}} \frac{1}{(n + a)^2} = \frac{\pi^2}{\sin^2 \pi a} . $$ {#eq:res-shifted-squares}
当$a = \frac12$时，左边为$4 \sum_{n \in \mathbb{Z}} \frac{1}{(2n + 1)^2} = 8 \sum_{n \ge 0} \frac{1}{(2n + 1)^2}$，右边为$\pi^2$。所以奇数平方倒数的和为$\frac{\pi^2}{8}$，这与@prop:res-basel一致：偶数项是总和的$\frac14$，且$\frac34 \cdot \frac{\pi^2}{6} = \frac{\pi^2}{8}$。
:::

交错和要用$\frac{\pi}{\sin \pi z}$代替$\pi \cot \pi z$。由@ex:res-cot，它在整数$n$处的留数为$(-1)^n$，并且在正方形$C_N$上有同样的界。所以$\sum (-1)^n f(n)$等于$\frac{\pi f(z)}{\sin \pi z}$在$f$的极点处的留数之和的相反数。细节见@exr:res-mitrinovic。

@eq:res-cot-series中$z^3$的系数给出$\sum 1/n^4 = \pi^4/90$（@exr:res-zeta-four）。第12章将把这些值作为zeta函数值再次讨论。

::: check chk:res-sums
1. 计算$\operatorname{Res}\big( \frac{\pi \cot \pi z}{z^2 + 4}, 2i \big)$。
2. 为什么@prop:res-basel中的和不包括$n = 0$？
3. @eq:res-cot-series的哪个系数给出$\sum_{n=1}^\infty \frac{1}{n^4}$？
:::
