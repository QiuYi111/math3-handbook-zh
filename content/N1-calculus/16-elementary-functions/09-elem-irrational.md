---
title: e 与 π 的界及其无理性的证明
---

现在我们已经有了$e$和$\pi$的精确定义。本节给出界，把每个数都限制在一个很短的区间内，然后证明它们都不是两个整数的商。

## e 的界

由@prop:elem-exp-one，$e = \sum_{k \ge 0} 1/k!$。项$1/n!$之后的部分小于一个几何级数：
$$ 0 < \sum_{k=n+1}^\infty \frac{1}{k!} = \frac{1}{(n+1)!} \Bigl(1 + \frac{1}{n+2} + \frac{1}{(n+2)(n+3)} + \cdots\Bigr) < \frac{1}{(n+1)!} \sum_{j=0}^\infty \frac{1}{(n+1)^j} = \frac{1}{n! \, n} . $$ {#eq:elem-e-tail}
所以$s_n < e < s_n + 1/(n!\,n)$，其中$s_n = \sum_{k=0}^n 1/k!$。取$n = 6$时，这给出$2.7180556 < e < 2.7182870$，而$e = 2.7182818$。这个界很好：当$n = 2$时，界给出$0.25$，而真实的尾部是$0.218$。

::: proposition prop:e-irrational (e 是无理数)
数$e$是无理数。
:::

::: proof
假设$e = p/q$，其中$p$和$q$是正整数。把@eq:elem-e-tail乘以$q!$，其中$n = q$：
$$ 0 < q!\,e - q!\,s_q < \frac{1}{q} \le 1 . $$
这里$q!\,e = (q - 1)!\,p$是整数，$q!\,s_q = \sum_{k=0}^q q!/k!$也是整数，因为对$k \le q$，$k!$整除$q!$。所以它们的差是严格介于 0 和 1 之间的整数。这样的整数不存在。
:::

::: lean prop:e-irrational
:::

该证明成立，是因为$e$的级数收敛得非常快，使得$q!$乘以余项仍小于1。大多数级数收敛得太慢，无法使用这个技巧。

## π 的界

$\pi$的界来自一个不等式。

::: proposition prop:elem-sin-x-tan
对于$0 < x < \pi/2$，$\sin x < x < \tan x$。
:::

::: proof
设$g(x) = x - \sin x$，$h(x) = \tan x - x$。由@eq:elem-tan-derivative，在$(0, \pi/2)$上有$g(0) = h(0) = 0$，而且$g'(x) = 1 - \cos x > 0$、 $h'(x) = \tan^2 x > 0$。余弦在$[0, \pi]$上严格递减，所以那里有$\cos x < 1$，并且$\tan x > 0$。由@prop:derivative-sign-monotone，$g$和$h$在$[0, \pi/2)$上严格递增，所以在$(0, \pi/2)$上为正。
:::

令$x = \pi/n$，其中$n \ge 3$，再乘以$n$：
$$ n \sin\frac\pi n < \pi < n \tan\frac\pi n . $$ {#eq:elem-pi-bounds}
由@fig:elem-pi-bounds可以看出它的含义。正$n$边形顶点在单位圆上，有$2n$条长度为$\sin(\pi/n)$的"半边"，所以它的半周长是$n \sin(\pi/n)$。边与圆相切的正$n$边形，其半周长为$n \tan(\pi/n)$。圆的半周长是$\pi$，介于两者之间；但在N2之前还不能用曲线长度，所以用命题代替这一步。

::: figure fig:elem-pi-bounds {fig=n1-pi-bounds width=1}
单位圆内接和外切的正多边形：（a）$n = 6$；（b）$n = 12$。内正多边形的半周长是$n \sin(\pi/n)$，外正多边形的半周长是$n \tan(\pi/n)$，$\pi$介于两者之间。
:::

要用@eq:elem-pi-bounds，需要求出$\sin(\pi/n)$，但不能事先知道$\pi$。从$n = 6$开始。由@eq:elem-addition可得$\sin 3x = 3 \sin x - 4 \sin^3 x$。取$x = \pi/6$，并利用$\sin(\pi/2) = 1$，数$s = \sin(\pi/6)$是$4s^3 - 3s + 1 = (2s - 1)^2 (s + 1)$的根，且$s > 0$，所以$s = 1/2$。于是$\cos(\pi/6) = \sqrt3/2$，$\tan(\pi/6) = 1/\sqrt3$。从$n$到$2n$，半角公式
$$ \cos\frac x2 = \sqrt{\frac{1 + \cos x}{2}} , \qquad \sin\frac x2 = \frac{\sin x}{2 \cos(x/2)} , $$ {#eq:elem-half-angle}
对$0 < x < \pi$成立，可以算出下一行。它们由$\cos x = 2\cos^2(x/2) - 1$和$\sin x = 2 \sin(x/2) \cos(x/2)$得到，也就是取$y = x$时的加法公式。阿基米德用笔算平方根，一直算到$n = 96$：

| $n$ | 6 | 12 | 24 | 48 | 96 |
| --- | --- | --- | --- | --- | --- |
| $n \sin(\pi/n)$ | 3.0000000 | 3.1058285 | 3.1326286 | 3.1393502 | 3.1410320 |
| $n \tan(\pi/n)$ | 3.4641016 | 3.2153903 | 3.1596599 | 3.1460862 | 3.1427146 |

当$n = 96$时，区间是$3.14103 < \pi < 3.14271$。阿基米德用简单分数给出： $3\tfrac{10}{71} = 3.1408451 < \pi < 3\tfrac17 = 3.1428571$。每当$n$加倍，区间宽度约缩小为原来的 1/4，所以每步约多得 0.6 位数字。@alg:machin中的马钦公式要快得多。

## π 是无理数

证明$\pi$是无理数比证明$e$难，因为没有哪个$\pi$的级数收敛得足够快。下面的证明由 Niven [@niven1947] 给出。它用一个多项式乘$\sin$的积分：这个积分是小于 1 的正数，同时又是整数。

::: theorem thm:pi-irrational (证明 π 是无理数)
数$\pi$是无理数。
:::

::: proof
假设 $\pi = a/b$，其中 $a$ 和 $b$ 为正整数。对每个 $n \ge 1$，令
$$ f(x) = \frac{x^n (a - bx)^n}{n!} , \qquad F(x) = f(x) - f''(x) + f^{(4)}(x) - \cdots + (-1)^n f^{(2n)}(x) . $$
我们证明四个事实。

1. *$f$在 0 和$\pi$处的导数都是整数。* 展开：$f(x) = \frac{1}{n!} \sum_{k=n}^{2n} c_k x^k$，其中$c_k$是整数。所以当$k < n$或$k > 2n$时$f^{(k)}(0) = 0$；当$n \le k \le 2n$时$f^{(k)}(0) = k!\,c_k / n!$，这是整数，因为$n!$整除$k!$。又有$a - b(\pi - x) = bx$，所以$f(\pi - x) = (\pi - x)^n (bx)^n / n! = x^n (a - bx)^n / n! = f(x)$。由链式法则，$f^{(k)}(\pi - x) (-1)^k = f^{(k)}(x)$；在$x = 0$处得$f^{(k)}(\pi) = (-1)^k f^{(k)}(0)$，是整数。所以$F(0)$和$F(\pi)$都是整数。
2. *$F'' + F = f$。* 和$F'' + F$逐项相消后剩下$f + (-1)^n f^{(2n+2)}$，并且有$f^{(2n+2)} = 0$，因为$f$是$2n$次多项式。
3. *$\int_0^\pi f(x) \sin x \, dx = F(\pi) + F(0)$.* 由第2部分及@thm:sin-cos-derivatives，得$(F' \sin - F \cos)' = F'' \sin + F' \cos - F' \cos + F \sin = f \sin$。因此由@thm:ftc-second可知，该积分等于$\big[F'(x)\sin x - F(x)\cos x\big]_0^\pi = F(\pi) + F(0)$。
4. *$0 < \int_0^\pi f(x) \sin x \, dx < 1$对于较大的$n$成立。* 在$(0, \pi)$上，$x > 0$和$a - bx = b(\pi - x) > 0$成立，因此被积函数连续且为正，积分值为正。此外，$x(a - bx) = b\,x(\pi - x) \le b\pi^2/4 = a\pi/4$成立，所以$0 \le f(x)\sin x \le (a\pi/4)^n / n!$成立，由@thm:integral-properties可知积分至多为$\pi (a\pi/4)^n / n!$。当$n \to \infty$时，该值趋于0，因为对每个$c$，都有$c^n/n! \to 0$成立，如@ex:ser-ratio所示。

取$n$足够大，使得第4部分中的界限小于1。由第1和第3部分可知，该积分是整数，而由第4部分可知，它严格介于0和1之间。这是一矛盾。
:::

@fig:elem-niven-integrand展示了第4部分的被积函数，其中包含$a = \pi$和$b = 1$（不存在整数$a$和$b$，但形状相同）。峰值位于$\pi/2$，高度为$(\pi^2/4)^n/n!$：2.467、3.044、1.544 和 0.313，对应$n = 1, 2, 4, 6$。最终阶乘占优势，如@prop:exp-dominates-polynomials所示。

::: figure fig:elem-niven-integrand {fig=n1-niven-integrand width=0.8}
尼文证明中的被积函数$f(x) \sin x$，用$a = \pi$和$b = 1$绘制，对应$n = 1, 2, 4, 6$。它在$(0, \pi)$上为正，且关于$\pi/2$对称。其高度先上升后下降，趋近于0，类似于$(\pi^2/4)^n / n!$。
:::

第4部分中的正性使用了这样一个事实：一个在$[c, d]$上至少为0且在某一点为正的连续函数，其积分是正的。由连续性可知，该函数在某个短区间内大于其在该点值的一半，而@thm:integral-properties则从下方界定了积分，即通过该区间的积分来界定。

::: check chk:elem-irrational
1. $e$的级数@eq:elem-e-tail至少取多少项，才能保证误差小于$10^{-10}$？
2. 计算 $\cos(\pi/12)$ 和 $\sin(\pi/12)$，利用 @eq:elem-half-angle，并验证 $12 \sin(\pi/12) = 3.1058285$。
3. 在兰兰的证明中使用$n = 1$，找出$f$、$F$，并验证$F(0) + F(\pi) = \int_0^\pi f(x) \sin x \, dx$对$a = \pi$、$b = 1$成立。
:::
