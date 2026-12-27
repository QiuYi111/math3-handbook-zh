---
title: 伽马函数、沃利斯乘积与斯特林公式
---

阶乘$n! = 1 \cdot 2 \cdots n$只对整数定义。$(\tfrac12)!$有自然的值吗？欧拉用反常积分回答了这个问题。

## 伽马函数

::: definition def:gamma-function (伽马函数)
对实数$x > 0$，**伽马函数**定义为
$$ \Gamma(x) = \int_0^\infty t^{x-1} e^{-t} \, dt . $$ {#eq:tech-gamma}
:::

当$x < 1$时，该积分在两端都是反常的；对每个$x$，它在$\infty$处也是反常的。对每个$x > 0$，它都收敛。我们像@def:improper-converges那样在 1 处分开。在$(0, 1]$上，$0 < t^{x-1} e^{-t} \le t^{x-1}$，由@ex:tech-power-integrals的第 2 部分，取$p = 1 - x < 1$，可知$\int_0^1 t^{x-1} \, dt$对$x > 0$收敛。在$[1, \infty)$上，取整数$n \ge x + 1$。则在$t \ge 1$时$t^{x+1} \le t^n$，由@prop:exp-dominates-polynomials，当$t \to \infty$时$t^n e^{-t} \to 0$。所以存在$t_0$，使$t^{x+1} e^{-t} \le 1$对$t \ge t_0$成立，即$t^{x-1} e^{-t} \le t^{-2}$。与$t^{-2}$比较可知，在$[t_0, \infty)$上的积分收敛；而在$[1, t_0]$上的积分是连续函数的常义积分。

::: proposition prop:gamma-factorial (伽马函数是阶乘的推广)
$\Gamma(1) = 1$，且对每个整数$n \ge 1$有$\Gamma(n + 1) = n \, \Gamma(n)$。因此对每个整数$n \ge 0$有$\Gamma(n + 1) = n!$。
:::

::: proof
由@ex:tech-exponential-tail得$\Gamma(1) = \int_0^\infty e^{-t} \, dt = 1$。设$n \ge 1$。被积函数$t^n e^{-t}$在$[0, \infty)$上连续，所以该积分只在$\infty$处反常。在$[0, b]$上分部积分，取$f(t) = t^n$和$g(t) = -e^{-t}$：
$$ \int_0^b t^n e^{-t} \, dt = \big[ -t^n e^{-t} \big]_0^b + n \int_0^b t^{n-1} e^{-t} \, dt = -b^n e^{-b} + n \int_0^b t^{n-1} e^{-t} \, dt . $$
当$b \to \infty$时，由@prop:exp-dominates-polynomials得$b^n e^{-b} \to 0$，且积分趋于$\Gamma(n + 1)$和$\Gamma(n)$。当$n = 1$时，最后的积分是$\int_0^b e^{-t} \, dt$，极限又是$\Gamma(1)$。所以$\Gamma(n + 1) = n \, \Gamma(n)$，从$\Gamma(1) = 1 = 0!$起用归纳法得$\Gamma(n + 1) = n!$。
:::

::: lean prop:gamma-factorial
:::

对$[c, b]$作同样的分部积分，对每个实数$x > 0$可得$\Gamma(x + 1) = x \, \Gamma(x)$（@exr:tech-gamma-recursion）。@fig:tech-gamma画出了经过各阶乘点的图像。

::: figure fig:tech-gamma {fig=n1-gamma width=0.9}
$(0, 4.2]$上的伽马函数。它经过点$(n, (n - 1)!)$：$(1, 1)$、$(2, 1)$、$(3, 2)$和$(4, 6)$，此后增长很快，且$\Gamma(5) = 24$。它在$(0, \infty)$上的最小值约为$0.8856$，在$x \approx 1.4616$附近。在$x = \tfrac12$处取值为$\sqrt \pi \approx 1.7725$，当$x \to 0^+$时$\Gamma(x) \to \infty$。
:::

::: example ex:tech-gamma-half (二分之一处的值)
在$\Gamma(\tfrac12) = \int_0^\infty t^{-1/2} e^{-t} \, dt$中，在$[c, b]$上作代换$t = u^2$，其中$0 < c < b$（取@thm:substitution和$g(u) = u^2$，$g'(u) = 2u$）：
$$ \int_{c}^{b} t^{-1/2} e^{-t} \, dt = \int_{\sqrt c}^{\sqrt b} \frac{1}{u} e^{-u^2} \cdot 2u \, du = 2 \int_{\sqrt c}^{\sqrt b} e^{-u^2} \, du . $$
当$c \to 0^+$且$b \to \infty$时，由@thm:gaussian-integral，右边趋于$2 \cdot \frac{\sqrt \pi}{2}$。所以$\Gamma(\tfrac12) = \sqrt \pi$，再由递推公式得$(\tfrac12)! = \Gamma(\tfrac32) = \tfrac12 \sqrt \pi \approx 0.8862$。
:::

## 沃利斯乘积

对$n \ge 0$，令
$$ W_n = \int_0^{\pi/2} \sin^n x \, dx . $$
于是$W_0 = \pi/2$和$W_1 = [-\cos x]_0^{\pi/2} = 1$。对$n \ge 2$，对$\sin^{n-1} x \cdot \sin x$分部积分，取$g = -\cos$：
$$ W_n = \big[ -\sin^{n-1} x \cos x \big]_0^{\pi/2} + (n - 1) \int_0^{\pi/2} \sin^{n-2} x \cos^2 x \, dx = (n - 1)(W_{n-2} - W_n) , $$
因为$\cos^2 = 1 - \sin^2$，且边界项为 0。所以$n W_n = (n - 1) W_{n-2}$，且
$$ W_{2n} = \frac\pi2 \cdot \frac{1 \cdot 3 \cdots (2n - 1)}{2 \cdot 4 \cdots (2n)} , \qquad W_{2n+1} = \frac{2 \cdot 4 \cdots (2n)}{3 \cdot 5 \cdots (2n + 1)} . $$ {#eq:tech-wallis-integrals}
奇数项是$I_n = \int_0^1 (1 - x^2)^n \, dx$的积分@ex:ftc-parts-recursion。代换$x = \cos \theta$表明$I_n = W_{2n+1}$，与@exr:ftc-wallis-integrals的公式一致。数$\pi$只出现在偶数项中。比较这两类结果，得到$\pi$的乘积。

::: theorem thm:wallis-product (沃利斯乘积)
$$ \lim_{n \to \infty} \prod_{k=1}^{n} \frac{2k}{2k - 1} \cdot \frac{2k}{2k + 1} = \frac\pi2 , \qquad\text{that is}\qquad \frac21 \cdot \frac23 \cdot \frac43 \cdot \frac45 \cdot \frac65 \cdot \frac67 \cdots = \frac\pi2 . $$ {#eq:tech-wallis-product}
:::

::: proof
在$[0, \pi/2]$上有$0 \le \sin x \le 1$，所以$\sin^{n+1} x \le \sin^n x$，且由@thm:integral-properties的顺序性质得$W_{n+1} \le W_n$。因此$W_{2n+1} \le W_{2n} \le W_{2n-1}$。两边除以$W_{2n+1} > 0$，并利用$W_{2n-1}/W_{2n+1} = (2n + 1)/(2n)$：
$$ 1 \le \frac{W_{2n}}{W_{2n+1}} \le \frac{2n + 1}{2n} . $$
所以由夹逼定理得$W_{2n}/W_{2n+1} \to 1$。由@eq:tech-wallis-integrals，$W_{2n}/W_{2n+1} = \frac\pi2 / P_n$，其中$P_n$是@eq:tech-wallis-product中到$k = n$为止的乘积。因此$P_n \to \pi/2$。
:::

这个乘积收敛得很慢。证明给出$P_n \le \frac\pi2 \le P_n \frac{2n + 1}{2n}$，所以在$n$个因子之后，误差至多为$P_n/(2n) < \frac{\pi}{4n}$。取$n = 10$，$P_{10} \approx 1.5339$与$\pi/2 \approx 1.5708$相比，误差约为$0.037$。

## 斯特林公式

$n!$有多大？取对数把乘积变成和：$\ln n! = \sum_{k=1}^n \ln k$，而@sec:tech-integral-test则用积分来比较这类和。这里的比较用的是函数$\ln$的凹图像下的梯形面积。@fig:tech-stirling-ratio展示了结果。

::: theorem thm:stirling (斯特林公式)
$$ \lim_{n \to \infty} \frac{n!}{\sqrt{2\pi n} \, (n/e)^n} = 1 . $$ {#eq:tech-stirling}
此外，这个比值随$n$减小，所以对每个$n \ge 1$有$n! \ge \sqrt{2\pi n} \, (n/e)^n$。
:::

::: proof
第一步：梯形。函数$\ln$在$(0, \infty)$上是凹的，因为$\ln'' x = -1/x^2 < 0$（@prop:convex-second-derivative）。对$k \ge 1$，令
$$ a_k = \int_k^{k+1} \ln x \, dx - \frac{\ln k + \ln(k + 1)}{2} , $$
这是$\ln$的图像与其在$[k, k + 1]$上的弦之间的面积。凹的图像在其弦的上方，所以$a_k \ge 0$。它也在$m = k + \tfrac12$处的切线下方，所以在$[k, k + 1]$上$\ln x \le \ln m + (x - m)/m$（由@prop:convex-second-derivative的第 3 部分应用于$-\ln$）。线性项在$[k, k + 1]$上的积分为 0，所以
$$ a_k \le \ln\big( k + \tfrac12 \big) - \frac{\ln k + \ln(k + 1)}{2} = \frac12 \ln \Big( 1 + \frac{1}{4k(k + 1)} \Big) \le \frac{1}{8k(k + 1)} , $$
其中最后一步用了$\ln(1 + u) \le u$，即$e^u \ge 1 + u$（@prop:elem-exp-positive）。由于$\sum_{k \ge 1} \frac{1}{k(k + 1)} = 1$可裂项相消，$\sum_{k \ge 1} a_k$收敛，其和为$A \le \tfrac18$。

第二步：求和。@sec:tech-table的原函数是$x \ln x - x$，由此得$\int_1^n \ln x \, dx = n \ln n - n + 1$。在$[1, n]$上的梯形之和为$\sum_{k=1}^{n-1} \frac{\ln k + \ln(k + 1)}{2} = \ln n! - \frac12 \ln n$。所以
$$ \sum_{k=1}^{n-1} a_k = n \ln n - n + 1 - \ln n! + \frac12 \ln n . $$
令$s_n = \dfrac{n! \, e^n}{n^{n + 1/2}}$。最后一式表明$\ln s_n = 1 - \sum_{k=1}^{n-1} a_k$。所以$(s_n)$递减，且$s_n \to C = e^{1 - A}$，并有$C \ge e^{7/8} > 0$。

第三步：常数。由$s_n$的定义，$n! = s_n \, n^{n + 1/2} e^{-n}$和$(2n)! = s_{2n} (2n)^{2n + 1/2} e^{-2n}$成立。把这些代入一个由沃利斯乘积控制的商：
$$ \frac{2^{2n} (n!)^2}{(2n)! \sqrt n} = \frac{2^{2n} s_n^2 \, n^{2n+1} e^{-2n}}{s_{2n} \, 2^{2n + 1/2} \, n^{2n + 1/2} e^{-2n} \sqrt n} = \frac{s_n^2}{\sqrt 2 \, s_{2n}} \to \frac{C}{\sqrt 2} . $$
另一边，@eq:tech-wallis-product的乘积是$P_n = \frac{2^{4n} (n!)^4}{((2n)!)^2 (2n + 1)}$。写出$\prod (2k)^2 = (2^n n!)^2$和$\prod (2k - 1)(2k + 1) = \frac{(2n)! \, (2n + 1)!}{(2^n n!)^2}$来验证这一点。所以
$$ \Big( \frac{2^{2n} (n!)^2}{(2n)! \sqrt n} \Big)^2 = P_n \cdot \frac{2n + 1}{n} \to \frac\pi2 \cdot 2 = \pi . $$
由此得$C^2/2 = \pi$，以及$C = \sqrt{2\pi}$。最后，$\frac{n!}{\sqrt{2\pi n} (n/e)^n} = \frac{s_n}{\sqrt{2\pi}}$，它递减趋于 1。
:::

::: figure fig:tech-stirling-ratio {fig=n1-stirling-ratio width=0.9}
比值$n! / \big( \sqrt{2\pi n} \, (n/e)^n \big)$随$n = 1, \dots, 20$（点）的变化。它从$e/\sqrt{2\pi} \approx 1.0844$开始，递减趋于 1。虚线是@exr:tech-stirling-bounds的上界$e^{1/(12n)}$。当$n = 10$时，比值约为$1.00837$，所以公式的误差小于 1%。
:::

这个公式给出的是相对误差，不是绝对误差。当$n = 10$时，$10! = 3628800$，而$\sqrt{20\pi} (10/e)^{10} \approx 3598696$。差值约为 30000，但小于$10!$的 1%。相对误差接近$\frac{1}{12n}$，而@exr:tech-stirling-bounds证明了界限$e^{1/(12n)}$。由斯特林公式，$\binom{2n}{n} \approx \frac{4^n}{\sqrt{\pi n}}$（@exr:tech-central-binomial），因此抛一枚均匀硬币$2n$次，恰好出现$n$次正面的概率约为$1/\sqrt{\pi n}$。

::: check chk:tech-gamma-stirling
1. 计算 $\Gamma(4)$ 和 $\int_0^\infty t^3 e^{-2t} \, dt$。
2. 由@eq:tech-wallis-integrals计算$W_4$和$W_5$。
3. 用斯特林公式估算$20!$，并与$20! \approx 2.4329 \times 10^{18}$比较。
:::
