---
title: 二分法与收敛速度
---

第六章通过在$[1, 2]$上进行二分法求得$f(x) = x^3 - x - 1$的根$p = 1.3247\ldots$：经过@alg:bisection的20步，区间长度为$2^{-20} < 10^{-6}$。在@fig:num-digits中，中点的误差并不呈现规律性：第10步的中点比第11步的中点更接近$p$。而误差界则呈现规律性下降。

::: proposition prop:bisection-rate (二分法的速率)
设$f$在$[a, b]$上连续，且在$f(a) < 0 < f(b)$处有定义，令$m_n$为区间$[a_n, b_n]$的中点，该区间在@alg:bisection次$n$后被$[a_0, b_0] = [a, b]$分割，则方程$f$在$[a, b]$内存在一个根$p$。
$$ \lvert m_n - p \rvert \le \frac{b - a}{2^{n+1}} \qquad \text{for all } n \ge 0 . $$ {#eq:num-bisection-rate}
:::

::: proof
这些区间是嵌套的，$[a_{n+1}, b_{n+1}] \subseteq [a_n, b_n]$，且$b_n - a_n = (b - a)/2^n$。@thm:intermediate-value的证明表明它们有一个公共点$p$，并且$f(p) = 0$。由于$p$和$m_n$都在$[a_n, b_n]$中，而$m_n$是它的中点，因此$\lvert m_n - p \rvert \le (b_n - a_n)/2 = (b - a)/2^{n+1}$。
:::

::: lean prop:bisection-rate
:::

$B_n = (b - a)/2^{n+1}$的界限满足$B_{n+1} = B_n/2$。每步以固定因子缩小的界限，在实践中是最慢但仍具实用价值的速度。下一个定义命名这类速度，并以$e_n = x_n - p$表示第$n$项的误差。

::: definition def:order-of-convergence (收敛阶数)
设$x_n \to p$，$e_n = x_n - p$。如果存在常数$C > 0$和指标$N$，使得满足以下条件，那么就说这个数列具有**收敛阶** $q \ge 1$：
$$ \lvert e_{n+1} \rvert \le C \lvert e_n \rvert^q \qquad \text{for all } n \ge N , $$ {#eq:num-order}
成立。对于$q = 1$，要求$C < 1$。阶数1是**线性收敛**，收敛率为$C$；阶数2是**二次收敛**。
:::

::: example ex:num-orders (收敛阶数)
1. $x_n = 2^{-n}$趋于$0$，且$e_{n+1} = e_n/2$；这是线性收敛，收敛率为$\tfrac12$。二分法的界$B_n$也有同样的表现。
2. $x_n = 2^{-2^n}$趋于0，且$e_{n+1} = 2^{-2^{n+1}} = e_n^2$；这是二次收敛，$C = 1$。每一步正确的二进制位数都翻一倍。
3. 反例：$x_n = 1/n$趋近于0，但$e_{n+1}/e_n = n/(n+1) \to 1$，因此没有$C < 1$对所有大的$n$成立。收敛速度慢于线性。
:::

设$d_n = -\log_{10} \lvert e_n \rvert$为正确的小数位数。对@eq:num-order取$-\log_{10}$，得到
$$ d_{n+1} \ge q \, d_n - \log_{10} C . $$ {#eq:num-digits}
当$q = 1$时，每一步至少增加$-\log_{10} C > 0$位正确小数：二分法的收敛率$\tfrac12$对应$\log_{10} 2 \approx 0.30$位，所以每增加一位小数约需$3.3$步。当$q = 2$时，每一步正确的位数大约翻一倍。

对于任何连续且变号的函数$f$，二分法的界从第一步起就成立；后面几节中更快的方法没有这个性质。在根附近，$f(m)$的计算值很小，舍入误差可能比它本身还大，因此计算出的符号可能是错的。下面的命题说明还剩下什么结论成立。

::: proposition prop:num-bisection-rounding (用计算函数进行二分法)
设$f$在$[a, b]$上连续，又设$F$是$[a, b]$上的函数，对所有$x$都有$\lvert F(x) - f(x) \rvert \le \eta$；可以把$F$看作计算$f$的程序。从$F(a) < 0 < F(b)$开始运行@alg:bisection，用$F$的符号代替$f$的符号。设$[a_n, b_n]$是它经过$n$步后得到的区间。

1. 存在点$c \in [a_n, b_n]$，使得$\lvert f(c) \rvert \le \eta$。
2. 如果还有$f(a) < 0 < f(b)$，且$f$在$(a, b)$上可导，对所有$x$都有$\lvert f'(x) \rvert \ge \mu > 0$，那么$f$在$[a, b]$内恰有一个根$p$，并且$[a_n, b_n]$的中点$m_n$满足
$$ \lvert m_n - p \rvert \le \frac{b - a}{2^{n+1}} + \frac{\eta}{\mu} . $$ {#eq:num-bisection-computed}
:::

::: proof
1. 循环保持$F(a_n) < 0 \le F(b_n)$。因此$f(a_n) < F(a_n) + \eta < \eta$和$f(b_n) \ge F(b_n) - \eta \ge -\eta$。若$\lvert f(a_n) \rvert \le \eta$，取$c = a_n$；若$\lvert f(b_n) \rvert \le \eta$，取$c = b_n$。在其余情形$f(a_n) < -\eta$和$f(b_n) > \eta$中，@thm:intermediate-value得到一个$c \in [a_n, b_n]$，具有$f(c) = 0$。
2. @thm:intermediate-value给出一个根$p$。对于$x < y$在$[a, b]$中，中值定理（@thm:mean-value）给出它们之间的某个$\xi$，满足$\lvert f(y) - f(x) \rvert = \lvert f'(\xi) \rvert (y - x) \ge \mu (y - x)$。因此$f$是单射的，且$p$是它的唯一根。结合第1部分的$c$，
$$ \mu \lvert c - p \rvert \le \lvert f(c) - f(p) \rvert = \lvert f(c) \rvert \le \eta , $$
所以$\lvert c - p \rvert \le \eta/\mu$。由于$c$和$m_n$都在$[a_n, b_n]$中，并且$\lvert m_n - c \rvert \le (b - a)/2^{n+1}$，由三角不等式可得这一界。
:::

因此，考虑舍入的二分法只能把根确定到误差$\eta/\mu$，无法更精确。对于$f(x) = x^3 - x - 1$在$[1, 2]$上，有$f'(x) = 3x^2 - 1 \ge 2$，所以$\mu = 2$。统计`x*x*x - x - 1`的四个运算中的舍入次数，可得界$\eta = 30u < 4 \cdot 10^{-15}$，其中单位舍入误差$u = 2^{-53}$来自@prop:num-rounding；在$[1, 2]$的许多点上测试，误差最高约为$11.5u$。所以中点与$p$的距离不超过$2 \cdot 10^{-15}$，继续迭代也不会改善这个界。任何只能看到$f$的计算值的方法，都有同样的极限。

若$f'$在根附近很小，则$\eta/\mu$很大：图像很平缓，许多点的函数值小于舍入误差。重根是最坏的情况，此时$f(p) = f'(p) = 0$（@exr:num-double-root）。

::: pitfall pit:num-tolerance (一个低于浮动间距的公差)
如果循环在$b - a \le 10^{-20}$时停止，那么当根靠近$1.3$时，这个循环永远不会停止。该处浮点数之间的间隔为$2^{-52} \approx 2.2 \cdot 10^{-16}$，所以大约经过52步后，$a$和$b$相邻，计算出的中点等于$a$或$b$。安全的循环会统计步数（如@eq:int-bisection-steps那样），或在中点等于某个端点时停止。
:::

::: check chk:num-bisection
1. 在$[1, 2]$上，要使界@eq:num-bisection-rate小于$10^{-9}$，需要多少次二分？
2. 数列满足$\lvert e_{n+1} \rvert \le 10 \lvert e_n \rvert^2$和$\lvert e_0 \rvert = 10^{-2}$。求$\lvert e_3 \rvert$的界。
3. $x_n = 3^{-n^2}$是否线性收敛于0？是否二次收敛？
:::
