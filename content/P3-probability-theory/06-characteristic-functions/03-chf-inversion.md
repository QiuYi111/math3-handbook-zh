---
title: 反演公式与唯一性
---

设$U_1$和$U_2$相互独立，且在$[0, 1]$上均匀分布。和$U_1 + U_2$具有三角密度，从$0$处的$x = 0$上升到$1$处的$x = 1$，再下降至$0$处的$x = 2$。由@prop:chf-basic和@prop:chf-sum可知，其特征函数为
$$ \varphi(t) = \Big( \frac{e^{it} - 1}{it} \Big)^2 . $$
我们能否从$\varphi$中恢复三角形？尝试使用截断积分。
$$ f_T(x) = \frac{1}{2\pi} \int_{-T}^{T} e^{-itx} \varphi(t) \, dt . $$
Go程序使用梯形法则计算，并将其与三角形在$[-0.5, 2.5]$处进行比较。最大误差为$0.10449$，对应$T = 5$，为$0.03320$对应$T = 20$，为$0.00633$对应$T = 100$。最差的点是顶部角点$x = 1$，此时$f_{100}(1) = 0.99367$。在$x = 0.5$和$x = 1.5$处，数值精确到小数点后五位$0.5$。@fig:chf-inversion绘制了三角形，而$f_T$分别对应$T = 2$、$5$和$20$。

::: figure fig:chf-inversion {fig=p3-chf-inversion width=0.8}
$U_1 + U_2$的三角密度（虚线）以及$T = 2$、$5$和$20$的截断反演积分$f_T$。当$T$增大时，$f_T$趋近于三角形。小波保持在三个顶点附近，因为在这些位置密度不光滑。
:::

差距呈现为$1/T$。事实上$\lvert e^{it} - 1 \rvert = 2 \lvert \sin(t/2) \rvert \le 2$，因此$\lvert \varphi(t) \rvert \le 4/t^2$，且包含$\lvert t \rvert > T$的部分积分至多为$\frac{1}{2\pi} \cdot 2 \int_T^\infty 4 t^{-2} \, dt = \frac{4}{\pi T}$。此上界为$0.255$，$0.0637$和$0.0127$，当$T = 5$、$20$和$100$时，约为实际测得差距的两倍。本节证明，该积分在所有情况下均能还原出规律，即使对于无密度的规律也是如此。

## 正弦积分

::: lemma lem:chf-sine-integral (正弦积分)
设 $S(T) = \int_0^T \frac{\sin x}{x} \, dx$ 对于 $T \ge 0$。则 $\lvert S(T) \rvert \le 4$ 对所有 $T$ 成立，且 $S(T) \to \frac{\pi}{2}$ 当 $T \to \infty$ 时成立。对于实数 $\theta$ 和 $T \ge 0$，
$$ \int_0^T \frac{\sin \theta x}{x} \, dx = \operatorname{sgn}(\theta) \, S(\lvert \theta \rvert T) , $$
其中$\operatorname{sgn}(\theta)$为$1$、$0$或$-1$，取决于$\theta$是正、零或负。
:::

::: proof
极限 $S(T) \to \frac{\pi}{2}$ 是 @exr:mct-sinc-limit。其第一部分结合 $h(x) = 1/x$ 得到 $\lvert S(T') - S(T) \rvert \le 2/T$ 对于 $T' > T > 0$，所以 $\lvert S(T) - \frac{\pi}{2} \rvert \le 2/T$。因此 $\lvert S(T) \rvert \le \frac{\pi}{2} + 2 < 4$ 对于 $T \ge 1$。对于 $T < 1$，$\lvert \sin x / x \rvert \le 1$ 得到 $\lvert S(T) \rvert \le 1$。对于 $\theta > 0$，代入 $y = \theta x$。对于 $\theta < 0$，使用 $\sin(\theta x) = -\sin(\lvert \theta \rvert x)$。对于 $\theta = 0$，两边都是 $0$。
:::

## 反演公式

::: theorem thm:chf-inversion (反演公式)
设$\mu$是定义在$\mathbb{R}$上的概率测度，其特征函数为$\varphi$。对于实数$a < b$，
$$ \lim_{T \to \infty} \frac{1}{2\pi} \int_{-T}^{T} \frac{e^{-ita} - e^{-itb}}{it} \, \varphi(t) \, dt = \mu\big((a, b)\big) + \tfrac12 \mu(\{a\}) + \tfrac12 \mu(\{b\}) . $$
在$t = 0$处，该分数的值为$b - a$，即其极限。
:::

我们称这个公式为**反演公式**。莱维于1925年证明了它。该分数是关于$[a, b]$的积分：
$$ \frac{e^{-ita} - e^{-itb}}{it} = \int_a^b e^{-itu} \, du . $$
所以，形式上来说，$(a, b)$的质量等于对$[a, b]$的积分$\frac{1}{2\pi} \int e^{-itu} \varphi(t) \, dt$。$T$中的极限以及两端的一半质量使得该公式对每种规律都成立。

::: proof
设$I_T$为左边的积分，不包含因子$\frac{1}{2\pi}$，且设$k(t) = \int_a^b e^{-itu} \, du$。由@lem:chf-modulus得$\lvert k(t) \rvert \le b - a$。写出$\varphi(t) = \int e^{itx} \, d\mu(x)$。函数$(t, x) \mapsto k(t) e^{itx}$在$[-T, T] \times \mathbb{R}$上连续且有界于$b - a$。该集合对勒贝格测度与$\mu$的乘积测度具有有限测度$2T$。因此，将弗比尼定理（@thm:fub-fubini）应用于实部与虚部，可交换积分顺序：
$$ I_T = \int_{\mathbb{R}} \Big( \int_{-T}^{T} \frac{e^{it(x - a)} - e^{it(x - b)}}{it} \, dt \Big) \, d\mu(x) . $$
在内层积分中，将$t$和$-t$的值合并。对于实数$c$，用@lem:chf-complex-exp乘以$\frac{e^{itc} - e^{-itc}}{it} = \frac{2 \sin tc}{t}$。所以内层积分是
$$ J_T(x) = 2 \int_0^T \frac{\sin t(x - a)}{t} \, dt - 2 \int_0^T \frac{\sin t(x - b)}{t} \, dt = 2 \operatorname{sgn}(x - a) S(\lvert x - a \rvert T) - 2 \operatorname{sgn}(x - b) S(\lvert x - b \rvert T) $$
由@lem:chf-sine-integral可知。因此$\lvert J_T(x) \rvert \le 16$对所有$x$和$T$成立，且当$T \to \infty$时，
$$ J_T(x) \to \pi \big( \operatorname{sgn}(x - a) - \operatorname{sgn}(x - b) \big) = \begin{cases} 0 & x < a \text{ or } x > b , \\ \pi & x = a \text{ or } x = b , \\ 2\pi & a < x < b . \end{cases} $$
由有界收敛定理（@cor:mct-bounded）沿任意序列 $T_n \to \infty$, $I_T \to 2\pi \mu((a, b)) + \pi \mu(\{a\}) + \pi \mu(\{b\})$。除以 $2\pi$。
:::

## 唯一性

::: theorem thm:chf-uniqueness (特征函数确定了分布律)
如果两个概率$\mu$和$\nu$在$\mathbb{R}$上具有相同的特征函数，则$\mu = \nu$。因此，具有相同特征函数的两个随机变量具有相同的分布。
:::

::: proof
一个概率在少于 $n$ 个点上具有超过 $1/n$ 的质量。因此，具有 $\mu(\{x\}) > 0$ 或 $\nu(\{x\}) > 0$ 的点的集合 $A$ 是可数的。其补集 $D$ 在 $\mathbb{R}$ 中是稠密的，因为没有区间是可数的。对于 $a < b$ 属于 $D$，等式 @thm:chf-inversion 的右边在 $\mu$ 处为 $\mu((a, b])$，在 $\nu$ 处为 $\nu((a, b])$，而左右两边相等。所以 $\mu((a, b]) = \nu((a, b])$。

固定 $b \in D$，让 $a_n \in D$ 逐渐减小到 $-\infty$。由测度从下方的连续性，得 $\mu((-\infty, b]) = \lim_n \mu((a_n, b]) = \nu((-\infty, b])$。因此，分布函数 $F_\mu$ 和 $F_\nu$ 在 $D$ 上一致。对于任意 $x$，选取 $b_n \in D$ 递减至 $x$。两个函数均从右连续，故有 $F_\mu(x) = F_\nu(x)$。由 @thm:pspace-law-unique 得 $\mu = \nu$。
:::

所以@prop:chf-sum现在说明了关于分布的性质。独立的泊松变量的和，其期望分别为$\lambda$和$\kappa$，其结果是均值为$\lambda + \kappa$的泊松分布。独立的正态变量$N(m_1, s_1^2)$和$N(m_2, s_2^2)$的和是$N(m_1 + m_2, s_1^2 + s_2^2)$，因为$e^{itm_1 - s_1^2 t^2/2} e^{itm_2 - s_2^2 t^2/2}$是该分布的特征函数。另外，$\varphi$是实数当且仅当$X$和$-X$具有相同的分布，由@prop:chf-basic的第2部分可知。

## 可积特征函数

::: proposition prop:chf-density (一个可积特征函数对应的密度)
若$\int_{\mathbb{R}} \lvert \varphi(t) \rvert \, dt < \infty$，则$\mu$具有有界连续密度
$$ f(x) = \frac{1}{2\pi} \int_{\mathbb{R}} e^{-itx} \varphi(t) \, dt . $$
:::

::: proof
设 $C = \int \lvert \varphi \rvert$。函数 $x \mapsto e^{-itx} \varphi(t)$在 $x$内连续，其包络为 $\lvert \varphi(t) \rvert$。由 @thm:mct-parameter-continuity，应用于实部与虚部，得 $f$连续，且 $\lvert f \rvert \le C / (2\pi)$。

在@thm:chf-inversion中，被积函数至多为$(b - a) \lvert \varphi(t) \rvert$，这是一个可积函数。由占优收敛定理（@thm:mct-dominated），极限等于对$\mathbb{R}$的积分：
$$ \mu\big((a, b)\big) + \tfrac12 \mu(\{a\}) + \tfrac12 \mu(\{b\}) = \frac{1}{2\pi} \int_{\mathbb{R}} \Big( \int_a^b e^{-itu} \, du \Big) \varphi(t) \, dt . $$ {#eq:chf-inversion-integrable}
右边至多为$(b - a) C / (2\pi)$。固定$a$，令$b$递减到$a$。左边至少为$\frac12 \mu(\{a\})$，所以$\mu(\{a\}) = 0$。因此$\mu$没有原子。在$[a, b] \times \mathbb{R}$上，被积函数$e^{-itu} \varphi(t)$被可积函数$\lvert \varphi(t) \rvert$所界，所以由@thm:fub-fubini，可在@eq:chf-inversion-integrable中交换积分次序：
$$ \mu\big((a, b]\big) = \int_a^b f(u) \, du . $$
左边是实数，且对所有$a < b$至少为$0$。由于$f$是连续的，其虚部为$0$，且$f \ge 0$：否则在一个短区间内积分将不是实数，或为负数。令$\lambda_f(B) = \int_B f \, du$。当$a \to -\infty$和$b \to \infty$时，由单调收敛定理（@thm:mct-monotone）得$\lambda_f(\mathbb{R}) = 1$。因此$\lambda_f$和$\mu$是概率，它们在区间$(a, b]$的π系统上一致。由@thm:pspace-law-unique得$\mu = \lambda_f$。
:::

$[-1, 1]$上的均匀分布有密度，但$\int \lvert \sin t / t \rvert \, dt = \infty$（@prop:lint-sinc）。所以该条件充分，但不必要。有跳跃的密度不可能有可积的$\varphi$，因为@prop:chf-density的密度是连续的。

::: example ex:chf-laplace-cauchy (柯西特征函数)
拉普拉斯分布有密度$\frac12 e^{-\lvert x \rvert}$。它是$\varepsilon E$的分布，其中$E$是均值为$1$的指数分布，$\varepsilon = \pm 1$是独立的随机符号。所以它的特征函数是$E$和$-E$的特征函数的平均值：
$$ \varphi(t) = \frac12 \Big( \frac{1}{1 - it} + \frac{1}{1 + it} \Big) = \frac{1}{1 + t^2} . $$
这是可积的，且$\int \frac{dt}{1 + t^2} = \pi$。由@prop:chf-density，对所有$x$，
$$ \frac12 e^{-\lvert x \rvert} = \frac{1}{2\pi} \int_{\mathbb{R}} \frac{e^{-itx}}{1 + t^2} \, dt , \qquad \text{so} \qquad e^{-\lvert s \rvert} = \int_{\mathbb{R}} e^{its} \, \frac{1}{\pi (1 + t^2)} \, dt $$
具有 $s = -x$。右边是标准柯西分布在 $s$ 处的特征函数。这证明了 @prop:chf-table 的最后一行。两种分布的角色互换：每个密度函数在常数倍下都是另一个的特征函数。
:::

## 原子

::: proposition prop:chf-atoms (由特征函数得到的原子)
对于每一个实数 $a$，
$$ \mu(\{a\}) = \lim_{T \to \infty} \frac{1}{2T} \int_{-T}^{T} e^{-ita} \varphi(t) \, dt . $$
:::

::: proof
依照弗比尼定理，如同在@thm:chf-inversion的证明中一样，极限之前的右边为$\int g_T(x - a) \, d\mu(x)$，其中$g_T(0) = 1$和
$$ g_T(y) = \frac{1}{2T} \int_{-T}^{T} e^{ity} \, dt = \frac{\sin Ty}{Ty} \qquad (y \ne 0) . $$
因此 $\lvert g_T \rvert \le 1$ 和 $g_T(y) \to 0$ 对于 $y \ne 0$ 成立。由有界收敛定理，极限为 $\mu(\{a\})$。
:::

对于$p = 0.3$和$a = 1$的伯努利分布，$e^{-it} \varphi(t) = 0.7 e^{-it} + 0.3$，在$[-T, T]$上取平均得$0.3 + 0.7 \frac{\sin T}{T}$。它趋于$0.3$，即在$1$处的质量。对于有密度的分布，每个极限都是$0$。

## 用计算机做反演

::: algorithm alg:chf-inversion (数值反演)
给定$\varphi$，一个点$x$，一个割线$T$和一个步数$m$，返回对$\frac{1}{2\pi} \int_{-T}^{T} e^{-itx} \varphi(t) \, dt$使用步长为$h = 2T/m$的梯形法则，保留实部。

```go file=examples/P3/charfn/charfn.go region=inversion
h := 2 * T / float64(m)
s := 0.0
for j := 0; j <= m; j++ {
    t := -T + h*float64(j)
    w := 1.0
    if j == 0 || j == m {
        w = 0.5
    }
    s += w * real(cmplx.Exp(complex(0, -t*x))*phi(t))
}
return s * h / (2 * math.Pi)
```
:::

结果有两种误差：截断误差，至多为$\frac{1}{2\pi} \int_{\lvert t \rvert > T} \lvert \varphi \rvert$，以及梯形法则的误差。对于标准正态分布，$T = 10$和$m = 2000$，Go 程序在$x = 0$、$1$和$2$处给出$0.398942$、$0.241971$和$0.053991$。它们与$e^{-x^2/2} / \sqrt{2\pi}$在小数点后六位完全一致，因为对$\lvert t \rvert > 10$，$e^{-t^2/2}$小于$10^{-21}$。

::: check chk:chf-inversion
1. 哪个分布的特征函数是$\cos t$？用@thm:chf-uniqueness。
2. 泊松分布的特征函数在$\mathbb{R}$上可积吗？@prop:chf-atoms在$a = 0$处给出它的值是多少？
3. 在$[-1, 1]$上的均匀分布具有密度，但$\sin t / t$不可积。这与@prop:chf-density相矛盾吗？
:::
