---
title: 从增长到更大的区域
---

@thm:anzr-zeta的证明仅在半径为$\frac12$的圆盘中使用了$|\zeta(s)| \le 2.4 |t|^{7/16}$。离直线更近的边界会给出更大的区域。但此时圆盘必须更小，误差$\frac{16M}{R}$的分母中出现了$R$。

## 一般定理

::: theorem thm:anzr-general-region (由界得到区域)
设 $t_0 \ge 2$，且设 $\varphi$ 和 $\theta$ 为定义在 $[t_0, \infty)$ 上的函数，具有如下性质：$\varphi$ 是非减函数且 $\varphi \ge 1$，$\theta$ 是非增函数且满足 $0 < \theta \le \frac12$，以及 $\log \frac1\theta \le \varphi$。假定
$$ |\zeta(\sigma + it)| \le e^{\varphi(t)} \qquad \big( t \ge t_0 , \ \sigma \ge 1 - \theta(t) \big) . $$ {#eq:anzr-growth}
则对$t \ge \max(t_0 + 1, 14)$以及$\zeta(\sigma + it) \neq 0$成立：
$$ \sigma \ge 1 - \frac{1}{5600} \cdot \frac{\theta(2t + 1)}{\varphi(2t + 1)} . $$ {#eq:anzr-general-region}
:::

::: proof
设$\beta + i\gamma$为零点，且具有$\gamma \ge \max(t_0 + 1, 14)$，记$\theta = \theta(2\gamma + 1)$和$\varphi = \varphi(2\gamma + 1)$。可假设$1 - \beta \le \frac\theta8$。我们沿用@thm:anzr-zeta的证明，但使用更小的圆盘：$R = \theta$，以及中心为$1 + \frac\theta8 + i\gamma$和$1 + \frac\theta8 + 2i\gamma$的圆盘。

*圆盘。* 它们的点的高度在$\gamma - \frac12 \ge t_0$到$2\gamma + \frac12$之间，实部至少为$1 - \frac78 \theta$。由于$\theta(t)$递减而$\varphi(t)$递增，因此@eq:anzr-growth在两个圆盘中给出$|\zeta| \le e^\varphi$。在中心处，$\frac{1}{|\zeta(s_0)|} \le \zeta(1 + \frac\theta8) \le 1 + \frac8\theta \le \frac9\theta$。所以我们可取$M = \varphi + \log\frac9\theta \le 2\varphi + \log 9 \le 5\varphi$，并有$\frac{16M}{R} \le \frac{80 \varphi}{\theta}$。

不等式。零点在第一个中心的$\frac\theta4$之内。因此对于$0 < \delta \le \frac{3\theta}{8}$，局部公式和@eq:anzr-three-four-one给出，如前所述，
$$ \frac{4}{\delta + 1 - \beta} < \frac3\delta + 5 \cdot \frac{80 \varphi}{\theta} = \frac3\delta + \frac{400 \varphi}{\theta} . $$
取$\delta = \frac{u \theta}{400 \varphi}$，其中$u = \sqrt{12} - 3$。如@eq:anzr-choice，有$1 - \beta > \frac{0.0717 \, \theta}{400 \varphi} > \frac{\theta}{5600 \varphi}$。
:::

所以宽度是某个常数乘以$\frac\theta\varphi$。

| $\zeta$的上界 | $\theta(t)$ | $\varphi(t)$ | 宽度 |
|---|---|---|---|
| $t$的幂（@cor:anzf-polynomial-growth） | $\frac12$ | $C \log t$ | $\frac{c}{\log t}$ |
| $\log t$的幂（Littlewood） | $\frac{(\log\log t)^2}{\log t}$ | $C \log\log t$ | $\frac{c \log\log t}{\log t}$ |
| @eq:anzr-richert（维诺格拉多夫、科罗博夫） | $\big( \frac{\log\log t}{\log t} \big)^{2/3}$ | $C \log\log t$ | $\frac{c}{(\log t)^{2/3} (\log\log t)^{1/3}}$ |

每一行的假设对$t \ge t_0$成立，其中 $t_0$ 选择适当：当 $t$ 足够大时，函数$\theta$至多为$\frac12$，且不增长，并且$\log \frac1\theta \le \varphi$。第二行中，我们假设在$\sigma \ge 1 - \theta(t)$上$\zeta(s)$至多是$\log t$的幂。第九章用指数和证明了这一点。从界到区域的这一步见@exr:anzr-littlewood。

## 目前已知的最大区域

维诺格拉多夫和科罗博夫在1958年发现了一种指数和方法，该方法导出
$$ |\zeta(\sigma + it)| \le A \, t^{B (1 - \sigma)^{3/2}} (\log t)^{2/3} \qquad \big( \tfrac12 \le \sigma \le 1 , \ t \ge 3 \big) . $$ {#eq:anzr-richert}
福特用$A = 76.2$和$B = 4.45$证明了它[@ford2002]。我们只陈述，不加证明。对于$\sigma \ge 1$，使用@prop:anzf-near-one。对于$0 \le 1 - \sigma \le \theta(t)$，$t$的幂至多为$e^{B \log\log t}$。因此$\varphi(t) = (B + 1) \log\log t + C$成立，而@thm:anzr-general-region给出了表格的最后一行。在这里，对于$\zeta(s) \neq 0$，福特也给出了一个数：
$$ \sigma \ge 1 - \frac{1}{57.54 \, (\log|t|)^{2/3} (\log\log|t|)^{1/3}} , \qquad |t| \ge 3 $$ {#eq:anzr-vinogradov-korobov}
[@ford2002b]。截至2026年12月，尚无更好的形式的证明经过同行评审。OpenAI于2026年9月30日发布的一篇预印本声称，$\zeta(s)$及每个狄利克雷 L 函数都没有满足$\sigma > \frac78$的零点[@openai2026m]。该预印本并未声称证明了黎曼猜想，本卷也没有使用它。三种宽度的比较见@fig:anzr-regions。

::: figure fig:anzr-regions {fig=t3-anzr-regions width=0.8}
宽度$\frac{1}{\log t}$（实线）、$\frac{\log\log t}{\log t}$（虚线）和$\frac{1}{(\log t)^{2/3} (\log\log t)^{1/3}}$（点线）相对于$\log t$的对数坐标图。所有常数都取$1$。在$\log t = 5504$处的点之前，虚线曲线一直最高。从该点起，点线曲线领先。
:::

常数决定在给定高度处哪个区域更大。区域@eq:anzr-vinogradov-korobov大于卡迪里区域的充要条件是$\big( \frac{\log t}{\log\log t} \big)^{1/3} > \frac{57.54}{5.69693}$。这意味着$\log t > 9429$。

::: check chk:anzr-general
1. 如果对$\sigma \ge 1 - \theta$有$|\zeta(s)| \le C \log t$，其中常数$\theta > 0$，那么定理给出什么结果？（这样的界目前还不知道。）
2. 为何$\theta$和$\varphi$必须取在$2t + 1$而不能取在$t$？
:::
