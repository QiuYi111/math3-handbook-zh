---
title: 一个连续但没有导数的函数
---

N3 定义了魏尔斯特拉斯函数 $W(x) = \sum_{k \ge 0} a^k \cos(b^k \pi x)$，其中 $0 < a < 1$，$b > 1$（@def:baire-weierstrass-function）。它按照魏尔斯特拉斯的做法证明了：当 $b$ 为奇整数且 $ab > 1 + \frac{3\pi}{2}$ 时（@prop:baire-weierstrass-function），$W$ 处处没有导数。N3 还用贝尔定理证明了大多数连续函数都没有导数（@thm:baire-nowhere-differentiable）。本节对每个整数 $b \ge 2$ 和每个 $ab > 1$ 证明这一结果，方法是逐块读取 $W$ 的傅里叶系数。

## 延迟平均

费耶尔平均会衰减除$\hat f(0)$外的每一个系数。亚纯平均能精确保留低阶系数。

::: definition def:fwrk-vallee-poussin (de la Vallée Poussin 核)
对于$N \ge 0$，**de la Vallée Poussin核**是$T_N = 2 F_{2N+1} - F_N$，其中$F_N$是Fejér核。
:::

::: lean def:fwrk-vallee-poussin
:::

由@prop:fejr-fejer-formula的第2部分可知，$T_N$的系数为
$$ \hat T_N(n) = \begin{cases} 1 & |n| \le N + 1 , \\ 2 - \frac{|n|}{N + 1} & N + 1 \le |n| \le 2N + 2 , \\ 0 & |n| \ge 2N + 2 . \end{cases} $$ {#eq:fwrk-vallee-poussin}
所以$T_N * f = 2 \sigma_{2N+1} f - \sigma_N f$，它是偏和$S_k f$（$N + 1 \le k \le 2N + 1$）的平均值。这个平均开始得较晚，因此称为延迟平均。@exr:fejr-vallee-poussin证明了$(T_N)$是一列良好的核，上界为$A = 3$，尽管$T_N$取负值。@fig:fwrk-vallee-poussin将$T_5$与$F_5$以及狄利克雷核$D_5$作了比较。

::: figure fig:fwrk-vallee-poussin {fig=n8-fwrk-vallee-poussin panels=2 width=1.0}
(a) 在$[-\pi, \pi]$上的核：$T_5$（实线）、$F_5$（虚线）和$D_5$（点线），其峰值分别为$T_5(0) = 18$、$F_5(0) = 6$和$D_5(0) = 11$。(b) 它们的系数随$n$的变化。$T_5$的系数对$|n| \le 6$等于$1$，并在$|n| = 12$处线性下降到$0$。
:::

下一个估计说明，延迟平均在某点处能看到$f$的导数，至多相差一个因子$\log N$。

::: proposition prop:fwrk-vallee-poussin (可微点处的延迟平均) {lean="none: Mathlib has no de la Vallée Poussin kernel"}
设$f$在$\mathbb{T}$上连续，在$\theta_0$处可导。存在常数$C$，使得对任意$N \ge 0$
$$ |(T_N * f)(\theta_0) - f(\theta_0)| \le C \, \frac{\log(N + 2)}{N + 1} , \qquad |(T_N * f)'(\theta_0)| \le C \log(N + 2) . $$
:::

::: proof
差商$(f(\theta_0 - t) - f(\theta_0))/t$在$t \to 0$时有极限，因此对某个$\delta > 0$在$0 < |t| \le \delta$内有界。对$\delta \le |t| \le \pi$，差商至多为$2 \max |f| / \delta$。所以存在$K$，使$|f(\theta_0 - t) - f(\theta_0)| \le K |t|$对$|t| \le \pi$成立。

第一个界限。由@def:fejr-good-kernel的性质1对$T_N$，
$$ (T_N * f)(\theta_0) - f(\theta_0) = \frac{1}{2\pi} \int_{-\pi}^{\pi} T_N(t) \big( f(\theta_0 - t) - f(\theta_0) \big) \, dt , $$
所以它的绝对值至多是$K$乘以$\frac{1}{2\pi} \int |t| \, |T_N(t)| \, dt \le 2 m_{2N+1} + m_N$，其中$m_M = \frac{1}{2\pi} \int_{-\pi}^{\pi} |t| F_M(t) \, dt$。在$|t| = \frac{1}{M + 1}$处分割，并使用@prop:fejr-fejer-formula的第4部分、$F_M \le M + 1$和$F_M(t) \le \pi^2/((M + 1) t^2)$：
$$ m_M \le \frac{1}{\pi} \Big( \int_0^{1/(M+1)} (M + 1) t \, dt + \int_{1/(M+1)}^{\pi} \frac{\pi^2}{(M + 1) t} \, dt \Big) = \frac{1}{\pi (M + 1)} \Big( \frac12 + \pi^2 \log\big( \pi (M + 1) \big) \Big) . $$
由$M = N$和$M = 2N + 1$可得第一个上界。

第二个上界。核$T_N$是三角多项式，因此可以在积分号下对$(T_N * f)(\theta) = \frac{1}{2\pi} \int T_N(\theta - \varphi) f(\varphi) \, d\varphi$求导。由于$T_N'$的周期为$2\pi$，它的积分为$0$，且
$$ (T_N * f)'(\theta_0) = \frac{1}{2\pi} \int_{-\pi}^{\pi} T_N'(t) \big( f(\theta_0 - t) - f(\theta_0) \big) \, dt . $$
所以 $|(T_N * f)'(\theta_0)| \le K (2 p_{2N+1} + p_N)$，其中 $p_M = \frac{1}{2\pi} \int_{-\pi}^{\pi} |t| \, |F_M'(t)| \, dt$。由 @prop:fejr-fejer-formula的第2部分得 $|F_M'| \le \sum_{|n| \le M} |n| = M (M + 1)$。对 @prop:fejr-fejer-formula的第3部分求导，使用 $s = \sin\frac t2$ 和 $S = \sin\frac{(M + 1) t}{2}$。
$$ F_M'(t) = \frac{S \cos\frac{(M+1)t}{2}}{s^2} - \frac{S^2 \cos\frac t2}{(M + 1) s^3} , \qquad |F_M'(t)| \le \frac{1}{s^2} + \frac{1}{(M + 1) |s|^3} . $$
对于$|t| \le \pi$我们有$|s| \ge |t|/\pi$，对于$|t| \ge \frac{1}{M + 1}$也有$\frac{1}{(M + 1)|t|} \le 1$。所以$|F_M'(t)| \le (\pi^2 + \pi^3)/t^2 \le 2\pi^3/t^2$在那里。像之前一样在$|t| = \frac{1}{M+1}$处分割，
$$ p_M \le \frac{1}{\pi} \Big( \int_0^{1/(M+1)} M (M + 1) t \, dt + \int_{1/(M+1)}^{\pi} \frac{2\pi^3}{t} \, dt \Big) \le \frac{1}{2\pi} + 2\pi^2 \log\big( \pi (M + 1) \big) . $$
由$M = N$和$M = 2N + 1$可得第二个上界。
:::

## 定理

填入$g(\theta) = W(\theta/\pi) = \sum_{k \ge 0} a^k \cos(b^k \theta)$。当$b$为整数时，$g$具有周期$2\pi$，且$W$在$x$处可导当且仅当$g$在$\pi x$处可导。

::: theorem thm:fwrk-nowhere (处处不可导的函数) {lean="none: Mathlib has no Weierstrass function and no proof that it is nowhere differentiable"}
设$0 < a < 1$，设$b \ge 2$为整数，并设$ab > 1$。则魏尔斯特拉斯函数$W$在任何一点都没有有限导数。
:::

::: proof
假设$g$在$\theta_0$处可导。设$s_n = \sum_{k=0}^{n} a^k \cos(b^k \theta)$为级数$g$的前n项和。对$n \ge 0$取$N = b^n - 1$。由@eq:fwrk-vallee-poussin知，$\hat T_N(m) = 1$对$|m| \le b^n$成立，且$\hat T_N(m) = 0$对$|m| \ge 2b^n$成立。由于$T_N * e^{im\theta} = \hat T_N(m) e^{im\theta}$成立且$\hat T_N$为偶数，故$T_N * \cos(m \theta) = \hat T_N(m) \cos(m\theta)$成立。级数$g$一致收敛，因此可以逐项相乘。对于$k \le n$，其频率$b^k$至多为$b^n$，而对于$k \ge n + 1$，其频率至少为$b^{n+1} \ge 2 b^n$。因此
$$ T_{b^n - 1} * g = s_n . $$
现在将@prop:fwrk-vallee-poussin与$N + 1 = b^n$相乘得到一个常数$C$
$$ |s_n(\theta_0) - g(\theta_0)| \le C \, \frac{\log(b^n + 1)}{b^n} , \qquad |s_n'(\theta_0)| \le C \log(b^n + 1) . $$
因为$\log(b^n + 1) \le n \log(2b)$对于$n \ge 1$，存在一个常数$C_1$，满足$|s_n(\theta_0) - g(\theta_0)| \le C_1 n b^{-n}$和$|s_n'(\theta_0)| \le C_1 n$，对所有$n \ge 1$成立。两个连续部分和的差是一个单项式：
$$ a^n \cos(b^n \theta_0) = s_n(\theta_0) - s_{n-1}(\theta_0) , \qquad -(ab)^n \sin(b^n \theta_0) = s_n'(\theta_0) - s_{n-1}'(\theta_0) . $$
对于$n \ge 2$，第一个得到$a^n |\cos(b^n \theta_0)| \le C_1 (n + b(n - 1)) b^{-n}$，所以$|\cos(b^n \theta_0)| \le C_1 (1 + b) n (ab)^{-n}$。第二个得到$|\sin(b^n \theta_0)| \le 2 C_1 n (ab)^{-n}$。由于$ab > 1$，当$n \to \infty$时，两者都趋近于$0$，这与$\cos^2 + \sin^2 = 1$矛盾。
:::

证明仅用到系数的形态：它们位于稀疏频率$b^k$上，而$T_{b^n - 1}$在其中两个频率之间截断级数。本方法遵循 Stein 与 Shakarchi [@steinshakarchi2003a，第4章]。N3 的例子$\sum 2^{-k} \cos(3^k \pi x)$（其中$ab = \frac32$）已包含在内。@fig:fwrk-weierstrass以两次放大的方式绘制了它。

::: figure fig:fwrk-weierstrass {fig=n8-fwrk-weierstrass panels=3 width=1.0}
魏尔斯特拉斯函数$W(x) = \sum_{k \ge 0} 2^{-k} \cos(3^k \pi x)$（求和到$k = 14$）。(a) 在$[-1, 1]$上。(b) 在 (a) 中标记的、$x = 0.3$附近、宽度为$\frac29$的方框内。(c) 在 (b) 中标记的、宽度为$\frac{2}{81}$的方框内。三个视图的高度分别为$4.00$、$1.52$和$0.43$。每次放大$9$倍，高度减少不到$4$，图形仍和以前一样粗糙。
:::

在$ab = 1$处，上界$n (ab)^{-n} = n$不再趋于$0$，@prop:fwrk-vallee-poussin中的因子$\log N$使定理失效。哈代于1916年用更精细的论证证明，对每个满足$ab \ge 1$的实数$b > 1$，$W$在任何点都没有有限导数 [@hardy1916]。

::: check chk:fwrk-nowhere
1. 计算 $\hat T_2(n)$ 对所有 $n$ 的值，并验证 $T_2(0) = 2 F_5(0) - F_2(0)$。
2. 在证明@thm:fwrk-nowhere中，$T_{b^n - 1}$乘以一个严格介于$0$与$1$之间的数，是哪些系数？为何这无关紧要？
3. 当$ab < 1$成立时，@thm:fwrk-nowhere的证明在哪一步失败了？N3又说明了什么情况发生？
:::
