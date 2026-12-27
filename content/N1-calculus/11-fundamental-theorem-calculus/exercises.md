---
title: 练习
---

::: exercise exr:ftc-antiderivatives {level=1}
用求原函数的方法计算积分。

1. $\int_{-1}^{2} (x^2 + 1) \, dx$
2. $\int_0^4 (x - 2)^2 \, dx$
3. $\int_1^8 x^{1/3} \, dx$
4. $\int_1^4 \Big( \frac{1}{\sqrt x} + x \Big) \, dx$
5. $\int_1^2 \frac{x^2 - 1}{x^2} \, dx$
6. 求$3x^2 - 2$在$\mathbb{R}$上的原函数$G$，使$G(1) = 4$。
:::

::: exercise exr:ftc-derivatives-of-integrals {level=1}
求下列函数的导数。不必计算积分。

1. $\int_0^x \sqrt{1 + t^4} \, dt$
2. $\int_x^2 \frac{t^3}{1 + t^2} \, dt$
3. $\int_0^{x^3} \frac{dt}{1 + t^2}$
4. $\int_{-x}^{x} \sqrt{1 + t^2} \, dt$
:::

::: exercise exr:ftc-parts-practice {level=1}
1. 用两次分部积分计算$\int_0^1 x^2 (1 - x)^2 \, dx$，并展开乘积来检验结果。
2. 用分部积分计算$\int_0^1 x \sqrt{1 - x} \, dx$。
3. 用分部积分计算$\int_1^2 x (x - 1)^5 \, dx$。
4. 设$f$和$g$在包含$[a, b]$的开区间上属于$C^2$类。证明
$$ \int_a^b f g'' = \big[ f g' - f' g \big]_a^b + \int_a^b f'' g . $$
:::

::: exercise exr:ftc-substitution-practice {level=1}
用代换法计算积分。

1. $\int_0^2 \frac{x}{(x^2 + 1)^2} \, dx$
2. $\int_0^1 \sqrt{3x + 1} \, dx$
3. $\int_1^4 \frac{dx}{\sqrt{x} \, (1 + \sqrt{x})^2}$
4. $\int_{-2}^{2} x^3 (4 + x^2)^7 \, dx$
:::

::: exercise exr:ftc-variable-limits {level=2}
1. 设$f$在$\mathbb{R}$上连续，且令$G(x) = \int_x^{x^2} f(t) \, dt$。证明$G'(x) = 2x \, f(x^2) - f(x)$。
2. 对$f(t) = t$计算$G$，以验证该公式。
3. 设$H(x) = \int_x^{2x} \frac{dt}{1 + t^2}$，其中$x > 0$。求$H'$，证明$H$在$x = 1/\sqrt2$处取最大值，并证明$H(x) \le x/(1 + x^2)$。
:::

::: exercise exr:ftc-jumps {level=2}
设$f$在$[a, b]$上可积，设$a < c < b$，且单侧极限$f(c^-) = \lim_{t \to c^-} f(t)$和$f(c^+) = \lim_{t \to c^+} f(t)$存在。设$F$为$f$的积分函数。

1. 证明$F$在$c$处的右导数是$f(c^+)$，左导数是$f(c^-)$。
2. 由此推出：$F$在$c$处可导，当且仅当$f(c^-) = f(c^+)$。与@ex:ftc-one-point和@fig:ftc-chain比较。
:::

::: exercise exr:ftc-needs-integrable {level=2}
设$G(x) = x^2 \sin(1/x^2)$，其中$x \ne 0$，且$G(0) = 0$；$\sin$和$\cos$如第16章所述。

1. 证明$G$在$\mathbb{R}$上可导，且$G'(0) = 0$，并求$x \ne 0$时的$G'(x)$。
2. 证明$G'$在$[0, 1]$上无界。取点$x_n = 1/\sqrt{2\pi n}$。
3. 说明为什么@thm:ftc-second不能用于$G$在$[0, 1]$上的情形，尽管$G$在那里是$G'$的原函数。
4. 说明为什么对连续函数不会发生这种情况：若$f$在$[a, b]$上连续，$G$是$f$在$[a, b]$上的原函数，则$\int_a^b f = [G]_a^b$。
:::

::: exercise exr:ftc-beta {level=2}
对整数$m, n \ge 0$，令$B(m, n) = \int_0^1 x^m (1 - x)^n \, dx$。

1. 证明：对$n \ge 1$，$B(m, n) = \frac{n}{m + 1} B(m + 1, n - 1)$成立。
2. 由此推出$B(m, n) = \frac{m! \, n!}{(m + n + 1)!}$。
3. 检查@ex:ftc-parts-polynomial的$\tfrac1{30}$和@chk:ftc-parts的$\tfrac1{20}$。
:::

::: exercise exr:ftc-wallis-integrals {level=2}
设$I_n = \int_0^1 (1 - x^2)^n \, dx$，如@ex:ftc-parts-recursion中那样。

1. 用归纳法证明$I_n = \frac{2^{2n} (n!)^2}{(2n + 1)!}$。
2. 将 $(1 - x^2)^n$ 用二项式定理展开，并推导出该恒等式。
$$ \sum_{k=0}^{n} \binom{n}{k} \frac{(-1)^k}{2k + 1} = \frac{2^{2n} (n!)^2}{(2n + 1)!} . $$
3. 不用公式，只用@thm:integral-properties的序性质证明$I_n$关于$n$递减，且$I_n \ge \frac{1}{n + 1}$。在$[0, 1]$上用$1 - x^2 \ge 1 - x$。
:::

::: exercise exr:ftc-functional-equation {level=2}
求$[0, \infty)$上所有连续函数$f$，满足对$x > 0$有$f(x) > 0$，并且
$$ f(x)^2 = 2 \int_0^x f(t) \, dt \qquad\text{for all } x \ge 0 . $$
先证明$f$在$(0, \infty)$上可导。
:::

::: exercise exr:ftc-log-rules {level=2}
设$\ell$为@eq:ftc-log中的函数。

1. 证明：对$x > 0$和每个有理数$r$，$\ell(x^r) = r \, \ell(x)$成立。
2. 证明：对$x > 0$，$1 - \frac1x \le \ell(x) \le x - 1$，且仅当$x = 1$时取等号。
3. 证明当$x \to \infty$时$\ell(x)/x \to 0$。利用$\ell(x) = 2 \, \ell(\sqrt x)$。
4. 证明：$n \big( 1 - x^{-1/n} \big) \le \ell(x) \le n \big( x^{1/n} - 1 \big)$对$x > 0$和$n \ge 1$成立；再对$x = 2$和$n = 10$计算这两个界。
:::

::: exercise exr:ftc-log-two {level=2 compute=true}
1. 运行@sec:ftc-logarithm的程序，或自己编写程序，重现$\ell(2)$的下和与上和表。要使差值小于$10^{-6}$，$n$至少要多大？
2. 证明含$n$段的左和满足
$$ \frac{1}{n + 1} + \frac{1}{n + 2} + \dots + \frac{1}{2n} = 1 - \frac12 + \frac13 - \frac14 + \dots - \frac{1}{2n} . $$
3. 推导出第4章的交错调和级数 $\sum_{k \ge 1} (-1)^{k+1}/k$ 的和为 $\ell(2)$。
:::

::: exercise exr:ftc-mean-value-link {level=2}
1. 设$f$在$[a, b]$上连续。对$f$的积分函数应用平均值定理（@thm:mean-value），得开区间$(a, b)$内一点$c$，满足$\int_a^b f = f(c)(b - a)$。与@prop:mean-value-integral比较。
2. 设$G$在$[a, b]$上可导，且导数连续。利用@thm:ftc-second和@prop:mean-value-integral证明：存在某个$c \in [a, b]$，使$G(b) - G(a) = G'(c)(b - a)$。
:::

::: exercise exr:ftc-log-characterization {level=2}
设$h : (0, \infty) \to \mathbb{R}$对所有$x, y > 0$满足$h(xy) = h(x) + h(y)$，且$h$在1处可导。

1. 证明 $h(1) = 0$。
2. 证明$h$在每个$x > 0$处可导，且$h'(x) = h'(1)/x$。写出$h(x + k) - h(x) = h(1 + k/x)$。
3. 由此推出$h = h'(1) \, \ell$。
:::

::: exercise exr:ftc-riemann-lebesgue {level=3}
利用第16章的$\sin$和$\cos$两个函数，它们满足$\cos' = -\sin$，且$|\sin|, |\cos| \le 1$。

1. 设$s$是$[a, b]$上的阶梯函数（@exr:ri-step-functions）。证明当$\lambda \to \infty$时$\int_a^b s(x) \sin(\lambda x) \, dx \to 0$。
2. 设$f$在$[a, b]$上可积。证明当$\lambda \to \infty$时$\int_a^b f(x) \sin(\lambda x) \, dx \to 0$。取一个划分$P$，使$\int_a^b f - L(f, P) < \varepsilon$；再取阶梯函数$s \le f$，使$\int_a^b s = L(f, P)$。
:::

::: exercise exr:ftc-young {level=3}
设$f$在$[0, \infty)$上连续且严格递增，且当$x \to \infty$时$f(0) = 0$，$f(x) \to \infty$。设$f^{-1}$是其定义在$[0, \infty)$上的反函数。

1. 画出$f$的图像、矩形$[0, a] \times [0, b]$，以及面积为$\int_0^a f$和$\int_0^b f^{-1}$的区域。根据图形说明为什么$ab \le \int_0^a f + \int_0^b f^{-1}$。
2. 设$f$也可导，且导数连续。通过换元$y = f(x)$和分部积分证明$\int_0^a f + \int_0^{f(a)} f^{-1} = a f(a)$。
3. 证明对所有$a, b \ge 0$成立的杨不等式$ab \le \int_0^a f + \int_0^b f^{-1}$，在第2部分的假设下成立，且仅当$b = f(a)$时取等号。
4. 设 $p, q > 1$ 与 $\frac1p + \frac1q = 1$。推得 $ab \le \frac{a^p}{p} + \frac{b^q}{q}$ 对于 $a, b \ge 0$。
:::

::: exercise exr:ftc-taylor-integral {level=3}
设$f$在包含$[a, x]$的开区间上属于类$C^{n+1}$。

1. 用归纳法对$n$进行证明，并利用分部积分法，证明
$$ f(x) = \sum_{k=0}^{n} \frac{f^{(k)}(a)}{k!} (x - a)^k + \frac{1}{n!} \int_a^x (x - t)^n f^{(n+1)}(t) \, dt . $$
2. 设 $|f^{(n+1)}| \le M$ 在 $[a, x]$ 上。证明最后一项的绝对值至多为 $M (x - a)^{n+1}/(n+1)!$，并与第九章的余项比较。
:::

::: exercise exr:ftc-integral-inequality {level=3}
设$f$在$[0, 1]$上可导，且导数连续，且$f(0) = 0$。

1. 使用@thm:ftc-second和@exr:ri-cauchy-schwarz证明$f(x)^2 \le x \int_0^1 f'^2$对于$x \in [0, 1]$。
2. 推导出 $\int_0^1 f^2 \le \frac12 \int_0^1 f'^2$。
3. 计算$f(x) = x$和$f(x) = x(2 - x)$两边的值。
:::

::: exercise exr:ftc-volterra {level=4 source=oconnor2013v}
1881年，维托·沃尔泰拉当时在比萨读书，构造了一个定义在$[0, 1]$上的函数$V$，该函数可导，其导数$V'$有界但不可积。依照以下思路进行。

1. 构造一个胖康托集 $C$。从 $[0, 1]$ 中移除长度为 $\tfrac14$ 的开中间区间。从剩下的两个闭区间中，每个都移除长度为 $\tfrac1{16}$ 的开中间区间。在第 $k$ 步，移除 $2^{k-1}$ 个长度为 $4^{-k}$ 的开区间。证明被移除区间的总长度为 $\tfrac12$，且 $C$ 中不包含任何区间。
2. 设 $k(x) = x^2 \sin(1/x)$ 对于 $x > 0$ 和 $k(0) = 0$。在被移除的区间 $(\alpha, \beta)$ 上，令 $\gamma$ 为 $(\alpha, \tfrac{\alpha + \beta}{2}]$ 中满足 $k'(\gamma - \alpha) = 0$ 的最大点。定义 $V(x) = k(x - \alpha)$ 在 $(\alpha, \gamma]$ 上，$V(x) = k(\gamma - \alpha)$ 在 $[\gamma, \alpha + \beta - \gamma]$ 上，以及 $V(x) = k(\beta - x)$ 在 $[\alpha + \beta - \gamma, \beta)$ 上。令 $V = 0$ 在 $C$ 上。证明 $V$ 在每个被移除的区间上可导，且导数为 $|V'| \le 3$。
3. 证明在每个$c \in C$处成立$V'(c) = 0$。利用$|V(x)| \le (x - c)^2$，因为从$x$到其被移除区间最近端点的距离至多为$|x - c|$。
4. 在$C$的每一点附近，存在一些点使得$V'$接近1，也存在一些点使得$V'$接近$-1$。由此可推得，$M_k - m_k \ge 1$在每一段划分中，若该段包含一个$C$的点，则成立。
5. 不含$C$任何点的片段位于被移除的区间内，因此它们的总长度至多为$\tfrac12$。由此可推得，对每个划分$P$，$U(V', P) - L(V', P)$至少约为$\tfrac12$，所以$V'$不可积。与@rem:ri-lebesgue比较。
:::

## 谈谈它

- 第一个形式说明微分消除了积分，第二个形式说明积分消除了微分。与同伴讨论，哪一个陈述需要哪个前提条件，并解释为何这两个不是同一个定理。
- 告诉朋友，用@fig:ftc-strip说明为什么图形下方面积的导数等于该图形的高度。再用@fig:ftc-chain说明在跳跃处会发生什么问题。
- 在证明@thm:ftc-second时，中值定理在每一段区间中选取一个标签。讨论为何这能得出精确等式而非近似值，以及证明中为何需要$G'$可积。
- 在学校里，$\int \frac{dx}{x} = \ln|x| + C$。与@pit:ftc-not-an-interval讨论这个公式隐藏了什么，以及为什么@eq:ftc-log从1开始积分。
- 一个小型项目：编写一个程序，计算函数$1/t$在区间$[1, x]$上的下和与上和，对许多$x$个子区间进行运算，并绘制区间中点相对于$x$的图像。然后在一组数值上检验规则$\ell(ab) = \ell(a) + \ell(b)$。要使检验结果精确到六位数字，区间长度必须小到什么程度？
