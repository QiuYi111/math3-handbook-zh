---
title: 独立变量的和
---

掷两个骰子并相加。总和为7的情况有六种结果$(1, 6), (2, 5), \ldots, (6, 1)$，这些结果位于结果$6 \times 6$表的一条对角线上。因此$\mathbb{P}(S = 7) = \frac{6}{36}$。一般而言，要得到总和为$s$的概率，我们沿着对角线$x + y = s$行走，并将各个单元格的概率相加。当两个骰子相互独立时，每个单元格是两个概率的乘积。对两个概率分布进行“沿对角线相乘再相加”的操作有一个专有名词。

## 卷积

::: definition def:jd-convolution (卷积)
1. 设$p$和$q$是定义在整数$\mathbb{Z}$上的函数，满足$\sum_j |p(j)| < \infty$和$\sum_j |q(j)| < \infty$。它们的**卷积**是函数
$$ (p * q)(k) = \sum_{j \in \mathbb{Z}} p(j) \, q(k - j) , \qquad k \in \mathbb{Z} . $$
2. 设$f$和$g$是在区间$\mathbb{R}$上分段连续的函数，且满足$\int |f| < \infty$和$\int |g| < \infty$。它们的卷积是函数
$$ (f * g)(s) = \int_{-\infty}^{\infty} f(x) \, g(s - x) \, dx , \qquad s \in \mathbb{R} , $$
在每一点$s$处，若积分收敛。
:::

::: lean def:jd-convolution
:::

代入$j \mapsto k - j$可知$p * q = q * p$，且对具有$x \mapsto s - x$的密度也成立。

::: proposition prop:jd-convolution-pmf (和的概率质量函数)
设$X$和$Y$是取值于$\mathbb{Z}$的独立随机变量。则$X + Y$的概率质量函数为$p_{X+Y} = p_X * p_Y$：
$$ \mathbb{P}(X + Y = k) = \sum_{j \in \mathbb{Z}} \mathbb{P}(X = j) \, \mathbb{P}(Y = k - j) . $$
:::

::: proof
事件$\{X + Y = k\}$是事件$\{X = j, Y = k - j\}$与事件$j \in \mathbb{Z}$的不相交并。由可数可加性与独立性，得$\mathbb{P}(X + Y = k) = \sum_j \mathbb{P}(X = j) \, \mathbb{P}(Y = k - j)$。
:::

::: lean prop:jd-convolution-pmf
:::

对于两个公平的骰子，$p * p (k)$计算对角线$x + y = k$上的格子数，除以36：它是$(k - 1)/36$对应$2 \le k \le 7$，是$(13 - k)/36$对应$7 \le k \le 12$。

## 泊松变量的和

第五章将下一个定理留作@exr:dl-poisson-sum，现在我们来证明它。

::: theorem thm:jd-poisson-sum (独立泊松变量的和)
设$X \sim \operatorname{Poisson}(\lambda)$与$Y \sim \operatorname{Poisson}(\mu)$相互独立。则$X + Y \sim \operatorname{Poisson}(\lambda + \mu)$。更一般地，若$X_1, \ldots, X_n$相互独立且$X_i \sim \operatorname{Poisson}(\lambda_i)$，则$X_1 + \cdots + X_n \sim \operatorname{Poisson}(\lambda_1 + \cdots + \lambda_n)$。
:::

::: proof
由@prop:jd-convolution-pmf知，对于$k \ge 0$而言，仅有$0 \le j \le k$项有贡献，且
$$ \mathbb{P}(X + Y = k) = \sum_{j=0}^{k} e^{-\lambda} \frac{\lambda^j}{j!} \, e^{-\mu} \frac{\mu^{k-j}}{(k - j)!} = \frac{e^{-(\lambda + \mu)}}{k!} \sum_{j=0}^{k} \binom{k}{j} \lambda^j \mu^{k-j} = e^{-(\lambda + \mu)} \frac{(\lambda + \mu)^k}{k!} , $$
由二项式定理。对$n$个变量使用关于$n$的归纳法。和$S = X_1 + \cdots + X_{n-1}$是$(X_1, \ldots, X_{n-1})$的函数，因此它与$X_n$无关，由@prop:jd-functions-independent可知。由归纳法得$S \sim \operatorname{Poisson}(\lambda_1 + \cdots + \lambda_{n-1})$，两个变量的情况证明完毕。
:::

::: lean thm:jd-poisson-sum
:::

同样地，独立的$\operatorname{Bin}(m, p)$和$\operatorname{Bin}(n, p)$变量相加得到一个$\operatorname{Bin}(m + n, p)$变量（@exr:jd-binomial-sum）。

## 和的密度

对于具有密度的变量，对对角线的求和变为沿直线 $x + y = s$ 的积分。

::: theorem thm:convolution-density (密度的卷积)
设$X$与$Y$相互独立，其概率密度分别为$f_X$和$f_Y$。则$X + Y$的概率密度为$f_X * f_Y$：
$$ f_{X+Y}(s) = \int_{-\infty}^{\infty} f_X(x) \, f_Y(s - x) \, dx . $$
:::

::: proof
由@thm:independence-product-density可知，$(X, Y)$的联合密度为$f_X(x) f_Y(y)$。事件$\{X + Y \le t\}$是$(X, Y)$位于直线$x + y = t$下方的半平面内的事件。将其概率作为迭代积分计算，积分在$y$中从内层开始：
$$ \mathbb{P}(X + Y \le t) = \int_{-\infty}^{\infty} f_X(x) \Big( \int_{-\infty}^{t - x} f_Y(y) \, dy \Big) dx = \int_{-\infty}^{\infty} f_X(x) \Big( \int_{-\infty}^{t} f_Y(s - x) \, ds \Big) dx , $$
其中，我们将在内层积分中代入$y = s - x$（固定$x$）。被积函数$f_X(x) f_Y(s - x)$至少为0，因此可以交换两个积分的顺序：
$$ \mathbb{P}(X + Y \le t) = \int_{-\infty}^{t} \Big( \int_{-\infty}^{\infty} f_X(x) f_Y(s - x) \, dx \Big) ds = \int_{-\infty}^{t} (f_X * f_Y)(s) \, ds . $$
这对每个$t$都成立，因此$f_X * f_Y$是$X + Y$（@def:density）的密度。
:::

::: lean thm:convolution-density
:::

::: example ex:jd-uniform-sum (一个实例：两个均匀分布随机变量的和)
设$U_1$和$U_2$相互独立，且在$[0, 1]$上均匀分布，概率密度为$f = \mathbf{1}_{[0, 1]}$。被积函数$f(x) f(s - x)$在$0 \le x \le 1$和$0 \le s - x \le 1$成立时等于1，即当$x \in [0, 1] \cap [s - 1, s]$时为1，其余情况为0。因此$(f * f)(s)$是该区间的长度：
$$ f_{U_1 + U_2}(s) = \begin{cases} s , & 0 \le s \le 1 , \\ 2 - s , & 1 \le s \le 2 , \\ 0 & \text{otherwise.} \end{cases} $$
密度是一个顶点在1（即均值）的三角形。对于三个变量，将三角形与$f$卷积一次：$f_{U_1 + U_2 + U_3}(s) = \int_{s-1}^{s} f_{U_1 + U_2}(x) \, dx$，得到
$$ f_{U_1 + U_2 + U_3}(s) = \begin{cases} s^2 / 2 , & 0 \le s \le 1 , \\ (-2s^2 + 6s - 3)/2 , & 1 \le s \le 2 , \\ (3 - s)^2 / 2 , & 2 \le s \le 3 . \end{cases} $$
这里我们用了$U_1 + U_2$与$U_3$相互独立的事实。三部分连接处没有角点，图形已经看起来像一个钟形，如@fig:jd-convolution-uniforms所示。
:::

::: figure fig:jd-convolution-uniforms {fig=p1-convolution-uniforms width=1}
(a) 均匀密度$f$在$[0, 1]$上的卷积$(f * f)(s)$，等于$[0, 1]$与平移后的区间$[s - 1, s]$重叠部分的长度，此处取$s = 1.4$。(b) $U_1$、$U_1 + U_2$和$U_1 + U_2 + U_3$的密度：一个阶梯、一个三角形和三段抛物线。
:::

对于指数型等待时间，卷积得到第六章的伽马分布（@def:gamma-law）。若$X$和$Y$相互独立，其密度为$\lambda e^{-\lambda t}$在$t > 0$上定义，则$X + Y$的密度为$\lambda^2 s e^{-\lambda s}$在$s > 0$上定义（@exr:jd-exponential-sum）。

::: example ex:jd-normal-sum (独立正态变量的和)
设$X \sim \mathcal{N}(0, \sigma_1^2)$和$Y \sim \mathcal{N}(0, \sigma_2^2)$相互独立，其概率密度函数为@def:normal-law。令$\sigma^2 = \sigma_1^2 + \sigma_2^2$。$f_X(x) f_Y(s - x)$的指数部分为$-\frac12 Q$。
$$ Q = \frac{x^2}{\sigma_1^2} + \frac{(s - x)^2}{\sigma_2^2} = \frac{\sigma^2}{\sigma_1^2 \sigma_2^2} \Big( x - \frac{\sigma_1^2}{\sigma^2} s \Big)^2 + \frac{s^2}{\sigma^2} , $$
你可以通过展开两边来验证。$x$对$e^{-\frac12 Q}$的积分是一个普通积分，即$\sqrt{2\pi} \, \sigma_1 \sigma_2 / \sigma \cdot e^{-s^2 / (2\sigma^2)}$。带有两个密度的常数$1 / (2\pi \sigma_1 \sigma_2)$。
$$ f_{X+Y}(s) = \frac{1}{\sqrt{2\pi} \, \sigma} e^{-s^2 / (2\sigma^2)} . $$
所以 $X + Y \sim \mathcal{N}(0, \sigma_1^2 + \sigma_2^2)$。以 @thm:normal-affine为均值：独立正态变量的和仍是正态变量，其均值和方差分别是各个变量均值和方差的和。
:::

::: pitfall pit:jd-convolution-needs-independence (和的分布需要联合分布)
卷积仅在独立的$X + Y$和$X$、$Y$时给出分布规律。对于$Y = X$在$[0, 1]$上均匀分布的情况，其和$2X$在$[0, 2]$上均匀分布，而非三角分布。对于$Y = 1 - X$，其和为常数1。$X$与$Y$在三种情况下的分布规律相同。只有联合分布规律起决定作用。
:::

::: check chk:jd-sums
1. 设$X$和$Y$相互独立，各自在$\{0, 1, 2\}$上均匀分布。求$X + Y$的概率质量函数。
2. 呼叫来自三个独立的泊松源，其均值分别为每分钟0.5个、1个和1.5个。求一分钟内没有呼叫的概率。
3. 用@thm:convolution-density求两个独立的均匀分布数的$\mathbb{P}(U_1 + U_2 \le 0.5)$。用三角形的面积验证之。
:::
