---
title: 一滴墨水
---

## 缩放

设$u(x, t)$为墨水的密度，或物体的温度，则
$$ u_t = \Delta u . $$ {#eq:pht-heat}
设$u$为一个解，设$\lambda > 0$，并令$v(x, t) = u(\lambda x, \lambda^2 t)$。则在点$(\lambda x, \lambda^2 t)$处有$v_t = \lambda^2 u_t$和$\Delta v = \lambda^2 \Delta u$，所以$v$也是一个解。数值$\frac{|x|^2}{t}$保持不变，我们预计答案将依赖于它。

墨水的总量保持不变，设为$\int u(x, t) \, dx = 1$。函数$u(\lambda x, \lambda^2 t)$的积分是$\lambda^{-n}$，因此$\lambda^n u(\lambda x, \lambda^2 t)$仍然是一个总量为$1$的解，其初始状态是一个在$0$处的滴落。如果该滴落只有一个未来，那么
$$ \lambda^n u(\lambda x, \lambda^2 t) = u(x, t) \qquad \text{for all } \lambda > 0 . $$ {#eq:pht-scaling}
取 $\lambda = t^{-1/2}$，则 $u(x, t) = t^{-n/2} \, u\big( t^{-1/2} x, 1 \big)$。

::: definition def:pht-similarity (相似解)
热方程的一个**相似解**是如下形式的解：
$$ u(x, t) = t^{-\alpha} \, v\Big( \frac{x}{\sqrt t} \Big) , \qquad t > 0 , $$ {#eq:pht-similarity}
其中$\alpha$是一个数，$v$是定义在$\mathbb{R}^n$上的函数，称为轮廓。
:::

::: lean def:pht-similarity
:::

在所有时刻，其图像都是同一条曲线，只是坐标轴发生了伸缩。设$\alpha = \frac n2$，并寻找只依赖于距离的轮廓$v(y) = w(|y|)$。取$r = \frac{|x|}{\sqrt t}$，得到
$$ u_t = -t^{-n/2 - 1} \Big( \frac n2 w + \frac r2 w' \Big) , \qquad \Delta u = t^{-n/2 - 1} \Big( w'' + \frac{n-1}{r} w' \Big) , $$
其中第二个公式由链式法则对$r = |x| t^{-1/2}$应用两次得到（同样的计算也给出@eq:plp-radial-laplacian）。因此，$u$在$x \ne 0$上满足@eq:pht-heat当且仅当$w'' + \frac{n-1}{r} w' + \frac r2 w' + \frac n2 w = 0$。乘以$r^{n-1}$，左边就是一个导数：
$$ \Big( r^{n-1} w' + \tfrac12 r^n w \Big)' = 0 . $$ {#eq:pht-profile}
括号内的函数是常数。如果当$r \to 0$且$n \ge 2$时，$w$和$w'$保持有界，则该常数为$0$。当$n = 1$时，它是$w'(0)$，对于光滑偶轮廓，它等于$0$。所以$w' = -\frac r2 w$，且$w(r) = b \, e^{-r^2/4}$。总量$1$确定了数$b$，因为由@prop:cvar-gaussian和代换$y = 2z$可得$\int_{\mathbb{R}^n} e^{-|y|^2/4} \, dy = (4\pi)^{n/2}$。

## 热核

在$\mathbb{R}^n$上的热核是函数
$$ K_t(x) = \frac{1}{(4\pi t)^{n/2}} \, e^{-|x|^2/(4t)} , \qquad x \in \mathbb{R}^n , \; t > 0 . $$ {#eq:pht-kernel}
N8 通过傅里叶变换（@def:fpde-heat-kernel）求得它，并给出它在圆上的对应物（@def:fwrk-heat-kernel）。@fig:pht-scaling显示了@fig:pht-opening的曲线如何落到同一条曲线上。

::: figure fig:pht-scaling {fig=n9-pht-scaling width=0.95}
(a) $n = 1$且$t = \frac14, 1, 4$时的核$K_t(x)$。(b) 同样的三条曲线，把$\sqrt t \, K_t(x)$画在$\frac{x}{\sqrt t}$上。它们是一条曲线，即轮廓$(4\pi)^{-1/2} e^{-y^2/4}$。标记是三条曲线的值。
:::

::: proposition prop:pht-kernel (热核) {lean="none: this library has only that the kernel is positive with integral `1`, not the heat equation or the rule for `K_s * K_t`"}
1. $K_t(x)$在$\mathbb{R}^n \times (0, \infty)$上为正，且所有阶偏导数均连续。它在该区域上满足$u_t = \Delta u$。
2. $\int_{\mathbb{R}^n} K_t(x) \, dx = 1$ 和 $\int_{\mathbb{R}^n} |x|^2 K_t(x) \, dx = 2nt$ 对于每一个 $t > 0$ 成立。
3. 对每个$\delta > 0$，当$t \to 0$时$\int_{|x| > \delta} K_t(x) \, dx \to 0$。
4. $K_s * K_t = K_{s+t}$对于$s, t > 0$。
:::

::: proof
第 1 部分。公式表明$K_t(x)$为正且光滑。上面的计算给出了关于$x \ne 0$的方程。两边都连续，所以它在$x = 0$处也成立。

第 2 部分。代换$x = \sqrt{4t} \, z$由@prop:cvar-gaussian得到$\int K_t \, dx = \pi^{-n/2} \int e^{-|z|^2} \, dz = 1$。同样地，$\int |x|^2 K_t \, dx = 4t \, \pi^{-n/2} \int |z|^2 e^{-|z|^2} \, dz$。由富比尼定理（@thm:fub-fubini），最后一个积分等于$n \pi^{(n-1)/2} \int_{\mathbb{R}} z^2 e^{-z^2} \, dz$。一次分部积分得到$\int_{\mathbb{R}} z^2 e^{-z^2} \, dz = \frac12 \int_{\mathbb{R}} e^{-z^2} \, dz = \frac12 \sqrt\pi$。因此结果是$4t \cdot \frac n2 = 2nt$。

第 3 部分。在$|x| > \delta$上，$1 \le \frac{|x|^2}{\delta^2}$，所以由第 2 部分，该积分至多为$\frac{2nt}{\delta^2}$。

第 4 部分。由@thm:ftr-gaussian和尺度变换规则（@prop:ftr-rules），$K_t$的傅里叶变换是$e^{-4\pi^2 t |\xi|^2}$。傅里叶变换把卷积变为乘积（@thm:ftr-convolution），所以两边的变换都是$e^{-4\pi^2 (s + t) |\xi|^2}$。由@cor:ftr-injective，它们几乎处处相等，并且两者都连续。@exr:pht-semigroup给出了一个不用傅里叶变换的证明。
:::

由第 4 部分，一个先扩散时间$s$、再扩散时间$t$的液滴，总体扩散时间为$s + t$。由第 3 部分，在小时间下，几乎所有的墨水都在$0$附近。所以$K_t$是该液滴的相似解。

::: example ex:pht-ink (墨水扩散了多远？)
由第 2 部分，离起点的平方距离的平均值是$2nt$；用扩散系数$k$表示时是$2nkt$。对于水中的小分子，$k$约为$10^{-9} \, \mathrm{m^2/s}$。在细管中，$n = 1$，一天后均方根距离为$\sqrt{2 \cdot 10^{-9} \cdot 86400} \, \mathrm{m} = 0.0131 \, \mathrm{m}$。经过$100$天后，它达到$13$厘米。对$10^{-5} \, \mathrm{m}$这个细胞大小的距离，扩散大约需要$0.05 \, \mathrm{s}$。在杯子里墨水扩散快得多，因为水在流动。

管内一半的墨水在$|x| \le 0.954 \sqrt{kt}$之内，$90$%的墨水在$|x| \le 2.326 \sqrt{kt}$之内。当$kt = 1$时，这些数分别是$r$时的$\int_{-r}^r K_1 \, dx = 0.5$和$0.9$。
:::

墨水没有真正的前锋。距离$\sqrt{2kt}$以速度$\sqrt{k/(2t)}$增长，该速度起初很大，然后趋于$0$。第 2 章的运输方程中，速度是常数。

::: check chk:pht-opening
1. 墨水要过一小时，才有一半离起点超过一厘米。什么时候一半墨水离起点超过三厘米？
2. 证明$u(x, t) = x$和$u(x, t) = x^2 + 2t$是$n = 1$的解。对@eq:pht-similarity中的哪些$\alpha$，它们是相似解？
3. 计算$n = 1$和$t = 1$时的$K_t(0)$。当$t$增大为原来的$100$倍时，它缩小为原来的几分之一？
:::
