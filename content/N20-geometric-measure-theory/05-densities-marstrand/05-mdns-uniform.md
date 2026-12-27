---
title: 哪些测度是均匀的？
---

对于整数$m$，在维度为$m$的仿射平面$W$上的测度$\mathcal{H}^m \llcorner W$是$m$-均匀的。我们称这些测度及其倍数为*平坦的*。当$m = 1$和$m = 2$时，在每一个$\mathbb{R}^n$[@preiss1987]中，不存在其他测度。我们在平面中证明了$m = 1$的情况在@exr:mdns-plane-lines。当$m = 3$时，答案发生变化。Kowalski 和 Preiss 在一个锥体[@kowalskipreiss1987]上找到了一个均匀测度。

## 光锥

把$\mathbb{R}^4$中的点写成$(x', x_4)$，其中$x' \in \mathbb{R}^3$，并令
$$ K = \{ (x', x_4) : x_4^2 = x_1^2 + x_2^2 + x_3^2 \} , \qquad \nu = \mathcal{H}^3 \llcorner K . $$ {#eq:mdns-cone}
光锥$K$由两片$x_4 = |x'|$和$x_4 = -|x'|$组成，它们只在$0$处相交。

::: example ex:mdns-vertex (顶点附近的一个小球)
每片都是$\mathbb{R}^3$上函数$u$的图像，且在$0$之外满足$|Du| = 1$。由@prop:arco-surfaces中图像测度的公式，一片中某部分的测度$\nu$等于它投影到$\mathbb{R}^3$上的体积的$\sqrt2$倍。$K$中的点到$0$的距离为$\sqrt2 \, |x'|$。所以一片在$\overline{B}(0, r)$中的部分投影到一个球面$|x'| \le r/\sqrt2$上，并且
$$ \nu(\overline{B}(0, r)) = 2 \cdot \sqrt2 \cdot \frac{4\pi}{3} \Big( \frac{r}{\sqrt2} \Big)^3 = \frac{4\pi}{3} \, r^3 = \omega_3 r^3 . $$
在顶点处$\nu$的密度为$1$。
:::

在其他每个点处、对每个半径，都得到同样的质量。

::: proposition prop:mdns-light-cone (光锥是均匀的)
对于每一个$a \in K$和每一个$r > 0$，都有$\nu(\overline{B}(a, r)) = \frac{4\pi}{3} r^3$。因此$\nu$是$3$-均匀的，且它不是平坦的。
:::

::: proof
对$a = 0$，这就是@ex:mdns-vertex。设$a = (a', a_4) \ne 0$。锥面和公式按同样的方式缩放，并且反射$x_4 \mapsto -x_4$把$K$映到自身。所以设$|a'| = 1$，$a_4 = 1$。对$x' \ne 0$，令$\varrho = |x'|$和$x' \cdot a' = \varrho \cos \beta$，并设$v = 1 - \cos \beta \in [0, 2]$。在极坐标下，对绕轴$a'$的角度积分后，$\mathbb{R}^3$的体积元为$2\pi \varrho^2 \, d\varrho \, dv$。

$a$到上片上的点$(x', \varrho)$的距离的平方为
$$ \varrho^2 - 2 \varrho \cos \beta + 1 + (\varrho - 1)^2 = 2 (\varrho - 1)^2 + 2 \varrho v , $$
到下半片的点$(x', -\varrho)$的距离的平方为$2(\varrho - 1)^2 + 2\varrho v + 4\varrho$。令$A = r/\sqrt2$，$D = 2A^2 - 2(\varrho - 1)^2$。当$D < 0$时，球内没有这种$\varrho$的点。当$D \ge 0$时，上半片在球内的部分满足$v \le \frac{D}{2\varrho}$，下半片满足$v \le \frac{D}{2\varrho} - 2$。由于$v$取遍$[0, 2]$，$v$的两个长度之和为$\min(4, \frac{D}{2\varrho})$：第一片结束时，第二片才开始。当$D \ge 8 \varrho$时达到值$4$，即$A \ge \varrho + 1$。再乘上因子$\sqrt2$，得到
$$ \nu(\overline{B}(a, r)) = 2 \sqrt2 \, \pi \int_{|\varrho - 1| \le A , \, \varrho > 0} \min \big( 4 \varrho^2, \ \varrho \, (A^2 - (\varrho - 1)^2) \big) \, d\varrho . $$ {#eq:mdns-cone-integral}

设$A \le 1$。最小值取在第二项上；令$\varrho = 1 + t$，积分等于$\int_{-A}^{A} (1 + t)(A^2 - t^2) \, dt = \frac43 A^3$。

设$A > 1$。在$(0, A - 1)$上，最小值取在$4\varrho^2$，相应的积分为$\frac43 (A - 1)^3$。其余部分为$J(A) = \int_{A-2}^{A} (1 + t)(A^2 - t^2) \, dt$。被积函数在$t = A$处取值为$0$，所以
$$ J'(A) = 2A \int_{A-2}^{A} (1 + t) \, dt - (A - 1) \big( A^2 - (A - 2)^2 \big) = 4A^2 - 4 (A - 1)^2 . $$
由$J(1) = \frac43$即得$J(A) = \frac43 A^3 - \frac43 (A - 1)^3$。因此，@eq:mdns-cone-integral中的积分又是$\frac43 A^3$。在两种情况下，测度都是$2\sqrt2 \, \pi \cdot \frac43 A^3 = \frac{4\pi}{3} r^3$。

$\nu$的支持是$K$，且$K$不在任何维度为$3$的仿射平面内。因此$\nu$不是平坦的。
:::

@fig:mdns-light-cone展示了带有三个球的光锥的剖面。程序@sec:mdns-computing中的测试在四个半径处通过数值积分验证该公式。

::: figure fig:mdns-light-cone {fig=n20-mdns-light-cone width=0.95}
(a) 在$|x'|$和$x_4$坐标下，光锥上有一个位于顶点的球、一个与一张叶相交的小球，以及一个与两张叶都相交的较大球。(b) 设球心满足$|a'| = 1$，球在各张叶上的质量随$r$变化。两部分之和总是$\frac{4\pi}{3} r^3$。
:::

由于对所有$t > 0$都有$tK = K$，$\nu$在$0$处的每个切测度都是$\nu$的倍数。所以密度在每一点都可以是$1$，但仍可能存在没有切平面的点。尽管如此，集合$K$仍是$3$-可求长的，因为它是两个利普希茨图像的并。

一个$m$-均匀测度与$\mathbb{R}^k$上勒贝格测度的乘积，在半径为$r$的球上的质量为$\int_{|t| \le r} c \, (r^2 - |t|^2)^{m/2} \, dt$，它是$r^{m+k}$的倍数。所以$K \times \mathbb{R}^k$也带有均匀测度。在余维为1时，所有均匀测度都是这些。

::: theorem thm:mdns-kowalski-preiss (科瓦尔斯基和普赖斯)
设$n \ge 2$，并设$\nu$是$\mathbb{R}^n$上的一个$(n-1)$-均匀测度。那么$\nu$是平坦的，或者$n \ge 4$且$\nu$在$K \times \mathbb{R}^{n-4}$的一个等距副本上是$\mathcal{H}^{n-1}$的倍数。
:::

我们陈述这个定理和接下来两个定理，但不给出证明[@kowalskipreiss1987; @delellis2008]，并且此后的证明都不再用到它们。它们没有列出所有余维下的均匀测度。

## 密度可推出可求长性

设$\mu$具有正的有限$m$维密度。由@prop:mdns-uniform可知，几乎每一点处的切测度是$m$-均匀的。对于$m \ge 3$，它们未必是平坦的。即使它们是平面，当半径趋于$0$时，这些平面也可能转动。

第一个定理由贝西科维奇针对平面中长度有限的集合给出[@besicovitch1928a; @besicovitch1938]。马斯楚安尼和马里拉将其推广。

::: theorem thm:mdns-marstrand-mattila (正则集是可求长的)
设$1 \le m \le n$，并设$E \subset \mathbb{R}^n$是满足$\mathcal{H}^m(E) < \infty$的Borel集。假设对$\mathcal{H}^m$-几乎每个$x \in E$都有$\Theta^m(\mathcal{H}^m \llcorner E, x) = 1$。那么$E$是$m$-可求长的。
:::

在@thm:rcfb-tangent的条件下，一个具有有限正$\mathcal{H}^m$测度的Borel集是正则的，当且仅当它是$m$-可求长的[@mattila1995]。

::: theorem thm:mdns-preiss (普赖斯)
设$1 \le m \le n$，并设$\mu$是$\mathbb{R}^n$上的Radon测度。假设对$\mu$-几乎每个$x$，$\Theta^m(\mu, x)$存在且满足$0 < \Theta^m(\mu, x) < \infty$。那么存在一个$m$-可求长的Borel集$E$，使得对每个Borel集$B$都有$\mu(B) = \int_{B \cap E} \Theta^m(\mu, x) \, d\mathcal{H}^m(x)$。
:::

这是**普雷西定理**[@preiss1987]。这里的密度可以随点而变化。证明必须表明，在几乎每一个点处的切测度都是平坦的，尽管也存在其他均匀测度。

::: check chk:mdns-uniform
1. 对于光锥上的点$a$，若只计算$a$及其所在的那张叶，且$r$很小，那么$\nu(\overline{B}(a, r))$是什么？
2. 在$|a'| = 1$和$a_4 = 1$的条件下，对于哪些$r$，以该点为中心的球会与下叶相交？
3. 哪一组例子说明，如果只要求两个密度都为正且有限、而不要求它们相等，则@thm:mdns-preiss不成立？
:::
