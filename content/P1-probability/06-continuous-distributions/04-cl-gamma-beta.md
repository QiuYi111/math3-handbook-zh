---
title: 伽马分布与贝塔分布
---

在服务台，来电的速率是每分钟3次。第一次来电的等待时间是$\operatorname{Exp}(3)$。第三次来电的等待时间是多少？在第五章中，第$r$个成功事件的等待时间服从负二项分布。它在时间槽模型中的极限是伽马分布。贝塔分布描述0到1之间的比例。

## 第 r 个事件的等待时间

采用@sec:dl-rare-events的时间槽模型，速率是$\lambda$，设$T_r^{(n)}$为第$r$个事件发生的时间。第$r$个事件恰好在时间$t$之后到来，当且仅当到$t$为止至多有$r - 1$个事件发生。所以，用@prop:dl-slots-limit的计数$N_n(t)$，
$$ \mathbb{P}\big( T_r^{(n)} > t \big) = \mathbb{P}\big( N_n(t) \le r - 1 \big) \to \sum_{k=0}^{r-1} e^{-\lambda t} \frac{(\lambda t)^k}{k!} \qquad (n \to \infty) , $$
因为$r$个概率$\mathbb{P}(N_n(t) = k)$各自都趋于泊松概率。把极限记为$Q(t)$，$t \ge 0$。它的导数是一个望远镜求和：
$$ Q'(t) = \sum_{k=0}^{r-1} \Big( -\lambda e^{-\lambda t} \frac{(\lambda t)^k}{k!} + \lambda e^{-\lambda t} \frac{(\lambda t)^{k-1}}{(k-1)!} \Big) = -\lambda e^{-\lambda t} \frac{(\lambda t)^{r-1}}{(r-1)!} , $$
其中当$k = 0$时第二项不存在。所以$1 - Q$是分布函数，其密度$\lambda^r t^{r-1} e^{-\lambda t} / (r - 1)!$定义在$(0, \infty)$上。当$r = 1$时，这是指数密度。阶乘$(r - 1)! = \Gamma(r)$提示可以把$r$换成实数。

## 伽马分布

::: definition def:gamma-law (伽马分布)
设$\alpha > 0$和$\lambda > 0$。随机变量$X$具有形状$\alpha$和速率$\lambda$的**伽马分布**，若其密度为
$$ f(x) = \begin{cases} \dfrac{\lambda^\alpha}{\Gamma(\alpha)} \, x^{\alpha - 1} e^{-\lambda x} , & x > 0 , \\[1ex] 0 , & x \le 0 . \end{cases} $$
记作$X \sim \operatorname{Gamma}(\alpha, \lambda)$。
:::

::: lean def:gamma-law
:::

代换$t = \lambda x$把$\int_0^\infty \lambda^\alpha x^{\alpha - 1} e^{-\lambda x} \, dx$变为$\int_0^\infty t^{\alpha - 1} e^{-t} \, dt = \Gamma(\alpha)$，所以$f$是密度。$\operatorname{Gamma}(1, \lambda)$就是$\operatorname{Exp}(\lambda)$。当整数$\alpha = r$时，该分布是第$r$个事件等待时间的极限分布，我们上面已求得。第七章证明，$r$个独立$\operatorname{Exp}(\lambda)$变量之和服从$\operatorname{Gamma}(r, \lambda)$，它是@prop:dl-negative-binomial-sum的连续版本。

形状参数控制密度的形状（@fig:cl-gamma）。当$\alpha < 1$时，密度在0附近无界。当$\alpha = 1$时，密度从0处的值$\lambda$开始下降。当$\alpha > 1$时，密度从0开始，上升到$(\alpha - 1)/\lambda$处的最大值，然后下降。速率只改变尺度：若$X \sim \operatorname{Gamma}(\alpha, \lambda)$且$c > 0$，则$cX \sim \operatorname{Gamma}(\alpha, \lambda / c)$，由@thm:density-transform在$(0, \infty)$上取$g(x) = cx$得到。

::: figure fig:cl-gamma {fig=p1-gamma-family width=1}
伽马密度。(a) $\operatorname{Gamma}(\alpha, 1)$，$\alpha = \frac12$，1，2 和 5。(b) $\operatorname{Gamma}(\alpha, \alpha)$，$\alpha = 1$，4 和 16。三者均值都是1，方差为$1/\alpha$，$\alpha$越大，钟形越窄。
:::

::: theorem thm:gamma-mean-variance (伽马分布的矩)
设$X \sim \operatorname{Gamma}(\alpha, \lambda)$，设$s > -\alpha$为实数。则
$$ \mathbb{E}[X^s] = \frac{\Gamma(\alpha + s)}{\Gamma(\alpha) \, \lambda^s} . $$
特别地，$\mathbb{E}[X] = \dfrac{\alpha}{\lambda}$，$\operatorname{Var}(X) = \dfrac{\alpha}{\lambda^2}$。
:::

::: proof
由@thm:lotus及代换$t = \lambda x$，
$$ \mathbb{E}[X^s] = \frac{\lambda^\alpha}{\Gamma(\alpha)} \int_0^\infty x^{\alpha + s - 1} e^{-\lambda x} \, dx = \frac{\lambda^\alpha}{\Gamma(\alpha)} \cdot \frac{1}{\lambda^{\alpha + s}} \int_0^\infty t^{\alpha + s - 1} e^{-t} \, dt = \frac{\Gamma(\alpha + s)}{\Gamma(\alpha) \, \lambda^s} , $$
积分收敛，因为$\alpha + s > 0$。求均值和方差，需要对实数$x > 0$有$\Gamma(x + 1) = x \Gamma(x)$。像证明@prop:gamma-factorial时那样，在$[c, b]$上对$t^x e^{-t}$分部积分，取$0 < c < b$：边界项$c^x e^{-c}$和$b^x e^{-b}$趋于0，$x \int_c^b t^{x-1} e^{-t} \, dt$趋于$x \Gamma(x)$（@exr:tech-gamma-recursion）。所以$\mathbb{E}[X] = \Gamma(\alpha + 1) / (\Gamma(\alpha) \lambda) = \alpha / \lambda$，$\mathbb{E}[X^2] = (\alpha + 1) \alpha / \lambda^2$。由@prop:variance-formula，$\operatorname{Var}(X) = (\alpha^2 + \alpha - \alpha^2) / \lambda^2 = \alpha / \lambda^2$。
:::

::: lean thm:gamma-mean-variance
:::

第$r$次来电的等待时间，其均值和方差都是单次等待的$r$倍。第七章用独立等待时间之和解释这一点。

::: example ex:cl-third-call (例题：第三次来电)
来电的速率是每分钟$\lambda = 3$次。求第三次来电发生在一分钟之后的概率，以及其发生时间的均值和标准差。

时间为$T_3 \sim \operatorname{Gamma}(3, 3)$。由上面的尾部$Q$，取$\lambda t = 3$，
$$ \mathbb{P}(T_3 > 1) = e^{-3} \Big( 1 + 3 + \frac{9}{2} \Big) = 8.5 \, e^{-3} \approx 0.423 . $$
所以在42%的分钟里，服务台至多接到两次来电。由@thm:gamma-mean-variance，均值为$\frac33 = 1$分钟，标准差为$\sqrt 3 / 3 \approx 0.58$分钟。
:::

反例：办公室的邮件速率是每分钟3封，但邮件成批到来。不相交时间段内的计数不独立，所以第三封邮件的等待时间不是伽马分布。

## 贝塔函数与贝塔分布

一台机器灌装瓶子，有些瓶子没有装满。没装满的比例每天都在变，贝塔分布可以描述这种变化。贝塔分布也会从均匀分布的随机数中产生。若$U_1, \ldots, U_n$相互独立，且都在$[0, 1]$上服从均匀分布，则它们的最大值$M$的分布函数为$x^n$（定义在$[0, 1]$上），密度函数为$n x^{n-1}$（@exr:rv-max-uniforms）。这个密度函数相差一个常数就具有$x^{\alpha - 1} (1 - x)^{\beta - 1}$的形式，其中$\alpha = n$，$\beta = 1$。

对于$\alpha > 0$和$\beta > 0$，贝塔函数为
$$ \mathrm{B}(\alpha, \beta) = \int_0^1 x^{\alpha - 1} (1 - x)^{\beta - 1} \, dx . $$ {#eq:cl-beta-function}
当$\alpha < 1$时，积分在 0 处是反常的；当$\beta < 1$时，积分在 1 处是反常的。由比较法（@prop:improper-comparison）可知它收敛：在$(0, \frac12]$上，被积函数至多为$2^{\lvert \beta - 1 \rvert} x^{\alpha - 1}$；在$[\frac12, 1)$上，被积函数至多为$2^{\lvert \alpha - 1 \rvert} (1 - x)^{\beta - 1}$。

::: proposition prop:cl-beta-function (贝塔函数)
设$\alpha, \beta > 0$。则：

1. $\mathrm{B}(\alpha, \beta) = \mathrm{B}(\beta, \alpha)$;
2. $\mathrm{B}(\alpha + 1, \beta) = \dfrac{\alpha}{\alpha + \beta} \, \mathrm{B}(\alpha, \beta)$;
3. 对整数$m, n \ge 1$，有$\mathrm{B}(m, n) = \dfrac{(m - 1)! \, (n - 1)!}{(m + n - 1)!}$。
:::

::: proof
1. 把$x = 1 - u$代入@eq:cl-beta-function，在$[c, d]$上取$0 < c < d < 1$，再令$c \to 0$和$d \to 1$。
2. 由于$x^{\alpha} = x^{\alpha - 1} - x^{\alpha - 1}(1 - x)$，我们有$\mathrm{B}(\alpha + 1, \beta) = \mathrm{B}(\alpha, \beta) - \mathrm{B}(\alpha, \beta + 1)$。现在在$[c, d]$上对$\mathrm{B}(\alpha + 1, \beta)$分部积分，取因子$x^\alpha$和$(1 - x)^{\beta - 1} = \big( -(1 - x)^\beta / \beta \big)'$：
$$ \int_c^d x^\alpha (1 - x)^{\beta - 1} \, dx = \Big[ -\frac{x^\alpha (1 - x)^\beta}{\beta} \Big]_c^d + \frac{\alpha}{\beta} \int_c^d x^{\alpha - 1} (1 - x)^\beta \, dx . $$
当$c \to 0$且$d \to 1$时，括号趋于 0，因为$\alpha, \beta > 0$。所以$\mathrm{B}(\alpha + 1, \beta) = \frac\alpha\beta \mathrm{B}(\alpha, \beta + 1) = \frac\alpha\beta \big( \mathrm{B}(\alpha, \beta) - \mathrm{B}(\alpha + 1, \beta) \big)$。解出$\mathrm{B}(\alpha + 1, \beta)$：它等于$\frac{\alpha}{\alpha + \beta} \mathrm{B}(\alpha, \beta)$。
3. 当$m = 1$时，$\mathrm{B}(1, n) = \int_0^1 (1 - x)^{n - 1} \, dx = \frac1n = \frac{(n - 1)!}{n!}$。若公式对$m$成立，则由第 2 部分得$\mathrm{B}(m + 1, n) = \frac{m}{m + n} \cdot \frac{(m - 1)! (n - 1)!}{(m + n - 1)!} = \frac{m! \, (n - 1)!}{(m + n)!}$，这正是$m + 1$的公式。
:::

::: lean prop:cl-beta-function
:::

第三部分提出了一个一般恒等式
$$ \mathrm{B}(\alpha, \beta) = \frac{\Gamma(\alpha) \, \Gamma(\beta)}{\Gamma(\alpha + \beta)} , $$ {#eq:cl-beta-gamma}
它对所有$\alpha, \beta > 0$成立。其证明把$\Gamma(\alpha)\Gamma(\beta)$写成四分之一平面上的积分，再作变量替换。第七章给出了它，以及它需要的联合密度。

::: definition def:beta-law (贝塔分布)
设$\alpha > 0$和$\beta > 0$。随机变量$X$具有参数$\alpha$和$\beta$的**贝塔分布**，若其密度为
$$ f(x) = \begin{cases} \dfrac{x^{\alpha - 1} (1 - x)^{\beta - 1}}{\mathrm{B}(\alpha, \beta)} , & 0 < x < 1 , \\[1ex] 0 , & \text{otherwise.} \end{cases} $$
记作$X \sim \operatorname{Beta}(\alpha, \beta)$。
:::

::: lean def:beta-law
:::

$\operatorname{Beta}(1, 1)$是$\operatorname{Unif}(0, 1)$。对于$n$个相互独立的均匀分布随机数，它们的最大值服从$\operatorname{Beta}(n, 1)$，因为$\mathrm{B}(n, 1) = \frac1n$。若$X \sim \operatorname{Beta}(\alpha, \beta)$，则由@thm:density-transform和@prop:cl-beta-function的第 1 部分可得$1 - X \sim \operatorname{Beta}(\beta, \alpha)$。@fig:cl-beta展示了各种形状。当$\alpha = \beta$时，密度关于$\frac12$对称。两个参数都小于 1 时，它是 U 形的；两个参数都大于 1 时，它有一个峰。

::: figure fig:cl-beta {fig=p1-beta-family width=1}
贝塔密度。 (a) 对称分布 $\operatorname{Beta}(a, a)$，其中 $a = \frac12$分别取 1、2 和 8：U 形、平坦的均匀密度、一个峰，以及围绕 $\frac12$ 的窄峰。(b) $\operatorname{Beta}(2, 5)$ 及其镜像 $\operatorname{Beta}(5, 2)$，图中标出了它们的均值 $\frac27$ 和 $\frac57$。
:::

::: proposition prop:cl-beta-moments (贝塔分布的均值和方差)
如果 $X \sim \operatorname{Beta}(\alpha, \beta)$，那么
$$ \mathbb{E}[X] = \frac{\alpha}{\alpha + \beta} , \qquad \operatorname{Var}(X) = \frac{\alpha \beta}{(\alpha + \beta)^2 (\alpha + \beta + 1)} . $$
:::

::: proof
由@thm:lotus，$\mathbb{E}[X] = \mathrm{B}(\alpha + 1, \beta) / \mathrm{B}(\alpha, \beta) = \frac{\alpha}{\alpha + \beta}$，由@prop:cl-beta-function的第2部分。将第2部分应用两次：$\mathbb{E}[X^2] = \mathrm{B}(\alpha + 2, \beta) / \mathrm{B}(\alpha, \beta) = \frac{(\alpha + 1) \alpha}{(\alpha + \beta + 1)(\alpha + \beta)}$。然后
$$ \operatorname{Var}(X) = \frac{\alpha (\alpha + 1)}{(\alpha + \beta)(\alpha + \beta + 1)} - \frac{\alpha^2}{(\alpha + \beta)^2} = \frac{\alpha \big( (\alpha + 1)(\alpha + \beta) - \alpha (\alpha + \beta + 1) \big)}{(\alpha + \beta)^2 (\alpha + \beta + 1)} , $$
分子中的括号是$\beta$。
:::

::: lean prop:cl-beta-moments
:::

$\operatorname{Beta}(\alpha, \beta)$的均值是$\alpha + \beta$中$\alpha$所占的比例。当两个参数以固定比例增大时，方差趋于 0，分布集中在其均值附近。

::: pitfall pit:cl-gamma-parameters (两个伽马与两种约定)
伽马函数$\Gamma(x)$对每个$x > 0$都是一个数值。伽马分布$\operatorname{Gamma}(\alpha, \lambda)$是一种分布，而$\Gamma(\alpha)$只是它的归一化常数。另外，本书和 Mathlib 中伽马分布的第二个参数是速率（`ProbabilityTheory.gammaMeasure a r`），但很多书和程序使用的是尺度$\theta = 1/\lambda$。使用公式或程序前，请先确认用的是哪种约定。
:::

::: check chk:cl-gamma-beta
1. 设$X \sim \operatorname{Gamma}(4, 2)$。求$\mathbb{E}[X]$、$\operatorname{Var}(X)$和$\mathbb{E}[1/X]$。
2. 计算$\mathrm{B}(2, 3)$以及$\operatorname{Beta}(2, 3)$的密度。求它的均值和最大值。
3. 十个相互独立的数在$[0, 1]$上服从均匀分布。求它们最大值的分布，以及最大值小于 0.8 的概率。
:::
