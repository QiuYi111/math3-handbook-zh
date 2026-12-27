---
title: 收敛圆盘
---

以$c \in \mathbb{C}$为中心的幂级数是一个级数
$$ \sum_{n=0}^{\infty} a_n (z - c)^n = a_0 + a_1 (z - c) + a_2 (z - c)^2 + \cdots $$ {#eq:cps-power-series}
其中复系数 $a_n$，复变量 $z$。N1 找出了实幂级数收敛的集合：以中心为中心的一个区间，其长度由柯西-阿达马公式给出（@thm:cauchy-hadamard）。在平面上，区间变成圆盘，证明相同。

## 柯西-哈达玛定理

回忆，序列 $x_n \ge 0$ 的 $\limsup x_n$ 是其子列极限中最大的。若 $\rho = \limsup x_n$ 有限，则对每个 $q > \rho$，对所有充分大的 $n$ 有 $x_n < q$；对每个 $q < \rho$，有无穷多个 $n$ 使 $x_n > q$（@prop:limsup-characterization）。

::: theorem thm:cps-cauchy-hadamard (柯西-阿达马公式)
设$\rho = \limsup_{n \to \infty} |a_n|^{1/n}$，设$R = 1/\rho$，其中$1/0 = \infty$和$1/\infty = 0$。

1. 若$|z - c| < R$，则级数@eq:cps-power-series绝对收敛。
2. 若$|z - c| > R$，级数的项不趋于$0$，级数发散。
3. 对每个满足 $0 \le r < R$ 的 $r$，级数在闭圆盘 $|z - c| \le r$ 上一致收敛。
:::

::: proof
取 $c = 0$。令 $0 \le r < R$，选 $s$ 使 $r < s < R$。则 $1/s > \rho$，所以对所有 $n \ge N$ 有 $|a_n|^{1/n} < 1/s$，即 $|a_n| < s^{-n}$。对 $|z| \le r$ 和 $n \ge N$，这给出
$$ |a_n z^n| \le \left( \frac{r}{s} \right)^n , $$
而 $\sum (r/s)^n$ 是收敛的几何级数。对 $n \ge N$ 的项应用 M 判别法（@prop:cps-m-test），得每点绝对收敛，且在 $|z| \le r$ 上一致收敛。每个满足 $|z| < R$ 的 $z$ 都在这样的圆盘内，所以第1部分和第3部分成立。

设 $|z| > R$。则 $1/|z| < \rho$，所以 $|a_n|^{1/n} > 1/|z|$对无穷多个 $n$成立。对于这些 $n$，有 $|a_n z^n| > 1$。因此项不趋于 $0$，级数发散。
:::

::: lean thm:cps-cauchy-hadamard
:::

::: definition def:cps-disc-of-convergence (收敛圆盘)
$R \in [0, \infty]$的@thm:cps-cauchy-hadamard是幂级数@eq:cps-power-series的收敛半径。开圆盘$D(c, R) = \{ z : |z - c| < R \}$是它的**收敛圆盘**。若$R = \infty$，则收敛圆盘为整个平面；若$R = 0$，则为空集。圆$|z - c| = R$是收敛圆。
:::

::: lean def:cps-disc-of-convergence
:::

该定理未涉及收敛圆上的点（@ex:cps-boundary）。当系数之比的极限存在时，无需上极限即可由比值的极限得到半径。若当$n$充分大时$a_n \ne 0$成立，且$|a_n/a_{n+1}| \to L$，则由与 N1（@prop:ps-ratio-radius）相同的论证得$R = L$。

::: example ex:cps-radii (收敛半径)
1. 这个级数$\sum z^n/n!$有$|a_n/a_{n+1}| = n + 1 \to \infty$，所以$R = \infty$。
2. 这个级数$\sum (2i)^n z^n/(n + 1)$有$|a_n|^{1/n} = 2/(n + 1)^{1/n} \to 2$，所以$R = 1/2$。
3. 级数 $\sum z^{n^2}$ 在 $n$ 为平方数时有 $a_n = 1$，否则为 $a_n = 0$。比值未定义，但 $\limsup |a_n|^{1/n} = 1$，因此 $R = 1$。
:::

## 实级数为何不能延伸

函数$1/(1 + x^2)$在实轴上无限光滑，但其关于$0$的幂级数只在$|x| < 1$时收敛。复变量解释了其中的原因。

::: example ex:cps-disc ($1/(1 + z^2)$的圆盘)
当$|z| < 1$时，由$-z^2$的几何级数得
$$ \frac{1}{1 + z^2} = \sum_{n=0}^{\infty} (-1)^n z^{2n} = 1 - z^2 + z^4 - \cdots . $$
系数是$a_{2n} = (-1)^n$和$a_{2n+1} = 0$，所以$\limsup |a_n|^{1/n} = 1$，半径是$1$。函数在$z = \pm i$附近无界，而幂级数的和在其圆盘上连续（@pit:cps-uniform-open）。因此，圆盘无法到达$\pm i$，该点距离中心为$1$。
:::

@fig:cps-disc给出了这个圆盘。

::: figure fig:cps-disc {fig=n5-cps-disc width=0.45}
$1/(1 + z^2)$在$0$处的幂级数的收敛圆盘。其半径为$1$，等于$0$到函数无定义的点$\pm i$的距离。这个实级数在实轴上的区间$(-1, 1)$中收敛。
:::

## 关于收敛圆

::: example ex:cps-boundary (单位圆上的三个级数)
1. 几何级数$\sum z^n$在圆周上每一点都发散，因为其各项的模为$1$。
2. 级数$\sum_{n \ge 1} z^n/n^2$在闭圆盘上绝对且一致收敛，由M判别法结合$M_n = 1/n^2$可得。
3. 级数$\sum_{n \ge 1} z^n/n$在$z = 1$处发散，此时为调和级数。在圆上的其他点处，它收敛。
:::

::: proof
我们证明第 3 部分。设$|z| = 1$，其中$z \ne 1$，并设$S_k = z + z^2 + \dots + z^k = z(1 - z^k)/(1 - z)$，于是$|S_k| \le 2/|1 - z|$。取$z^k = S_k - S_{k-1}$，由分部求和，对$1 \le m < n$有
$$ \sum_{k=m}^{n} \frac{z^k}{k} = \frac{S_n}{n} - \frac{S_{m-1}}{m} + \sum_{k=m}^{n-1} S_k \left( \frac{1}{k} - \frac{1}{k + 1} \right) . $$
差$1/k - 1/(k + 1)$均为正，且总和为$1/m - 1/n$。因此，和的模至多为
$$ \frac{2}{|1 - z|} \left( \frac{1}{n} + \frac{1}{m} + \frac{1}{m} - \frac{1}{n} \right) = \frac{4}{m \, |1 - z|} . $$
当$m \to \infty$时，它趋于$0$，由柯西准则即得收敛。
:::

该界在远离$1$的圆周每一段弧上给出一致收敛。@sec:cps-logarithm表明盘内级数之和为$-\operatorname{Log}(1 - z)$，而N1中的阿贝尔定理（@thm:abel）说明该值在圆周上也成立。

@fig:cps-boundary展示了三个点处的部分和。每一项的模为$1/n$，且旋转角度为$z$。因此，部分和沿着一个螺旋线移动，该螺旋线绕极限点旋转并逐渐逼近它。

::: figure fig:cps-boundary {fig=n5-cps-boundary width=0.65}
$\sum z^n/n$在单位圆上三个点处的前 60 个部分和按顺序连接，图中点为它们的极限$-\operatorname{Log}(1 - z)$。在$z = -1$处，这些和在实轴上绕$-\ln 2 = -0.693$来回跳动。在$z = i$处，它们绕$-0.347 + 0.785i$旋转；在$z = e^{2\pi i/3}$处，它们绕$-0.549 + 0.524i$旋转。在$z = 1$处，这些和是调和数，它们无界增长。
:::

## 估算半径

上极限只依赖于数列的后段，所以没有程序能从有限个系数的列表求出半径，只能估计半径。

::: algorithm alg:cps-radius (收敛半径的估计)
1. 给定系数 $a_0, a_1, \dots, a_N$
2. 对每个满足$N/2 \le n \le N$和$a_n \ne 0$的$n$，计算$|a_n|^{-1/n} = \exp(-\ln |a_n| / n)$
3. 将根值估计设为这些数中的最小值。
4. 对每个满足$N/2 \le n < N$和$a_n, a_{n+1} \ne 0$的$n$，计算比值$|a_n/a_{n+1}|$
5. 将比值估计设为最后一个比值，将离散度设为最大比值减去最小比值。
6. 返回两个估计值和离散度。
:::

对于$a_n = n$和$N = 100$，根值估计为$50^{-1/50} = 0.925$，比值估计为$0.99$，而半径为$1$。

::: check chk:cps-disc
1. 求$\sum_{n \ge 0} \frac{(3 + 4i)^n}{n^2 + 1} z^n$的收敛半径。
2. 级数 $\sum a_n z^n$ 的收敛半径为 $2$。$\sum a_n z^{2n}$ 的收敛半径是多少？
3. 级数$\sum_{n \ge 1} z^n/n$在$z = -i$处收敛吗？
:::
