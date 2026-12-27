---
title: 关于球的两个不等式
---

一个集合可以把它的大部分边界隐藏在球$B$之外。那么它在球内必须有多少边界？如果$E$占据$B$的一半，那么$B$内的边界就必须把这两半分开。本节把这个说法精确化。这一结果是局部研究集合的主要工具。

对球$B$和$u \in L^1(B)$，设$u_B = \frac{1}{|B|} \int_B u \, dx$为平均值。

::: theorem thm:fper-poincare (BV函数的庞加莱不等式)
存在一个仅依赖于$n$的常数$C$，使得对于$\mathbb{R}^n$中的每个半径为$r$的球$B$和每个$u \in BV(B)$
$$ \int_B |u - u_B| \, dx \le C r \, |Du|(B) , $$ {#eq:fper-poincare}
以及对于$n \ge 2$也如此
$$ \Big( \int_B |u - u_B|^{n/(n-1)} \, dx \Big)^{(n-1)/n} \le C \, |Du|(B) . $$ {#eq:fper-sobolev-poincare}
:::

::: proof
对于$u \in W^{1,1}(B)$，两个不等式都在@cor:esm-sobolev-poincare中成立，其中$p = 1$，因为$|Du|(B) = \int_B |\nabla u|$。对于$u \in BV(B)$，按@thm:fper-approximation中的$U = B$取$u_h$。$u_h$的平均值趋于$u_B$，$(u_h)$的一个子列几乎处处收敛于$u$。由Fatou引理可知，$u$的左边不超过$u_h$左边对应的下极限。右边趋于$C r |Du|(B)$和$C |Du|(B)$。
:::

@eq:fper-sobolev-poincare中的常数没有因子$r$。两边以相同方式缩放：若$u_\lambda(x) = u(\lambda x)$，则两边都获得因子$\lambda^{1 - n}$。

::: theorem thm:fper-relative (相对等周不等式)
设 $n \ge 2$。存在一个常数 $C(n)$，使得对每个球 $B \subset \mathbb{R}^n$ 和每个可测集 $E$
$$ \min \big( |E \cap B|, |B \setminus E| \big)^{(n-1)/n} \le C(n) \, P(E; B) . $$ {#eq:fper-relative}
这是**相对等周不等式**。
:::

::: proof
设$P(E; B) < \infty$，否则无事可证。两个集合$E \cap B$和$B \setminus E$在$B$中具有相同的周长。因此可假设$m = \frac{|E \cap B|}{|B|} \le \frac12$。数$m$是$1_E$在$B$上的平均值，也是$1_E - m = 1 - m \ge \frac12$在$E$上的平均值。由$q = \frac{n}{n-1}$，不等式@eq:fper-sobolev-poincare成立。
$$ \tfrac12 |E \cap B|^{1/q} \le \Big( \int_B |1_E - m|^q \, dx \Big)^{1/q} \le C \, P(E; B) . $$
所以@eq:fper-relative成立，其中$C(n) = 2C$。
:::

“相对”表示我们只计算$B$内部的边界，如@fig:fper-relative(a)所示。常数与半径或中心无关。对于$n = 1$，左边的幂应为$0$。代替定理，对于一个区间$B$有：如果$E \cap B$和$B \setminus E$都具有正测度，则$P(E; B) \ge 1$。这由@prop:fper-line得出。

::: figure fig:fper-relative {fig=n20-fper-relative width=0.95}
(a) 圆心角为 $\alpha = 60°$ 的弦把圆盘分成不相等的两部分。在 $P(E; B)$ 中只计弦。(b) 商 @eq:fper-chord 作为 $\alpha$ 的函数。
:::

::: example ex:fper-chord (圆盘的弦)
设$B$为平面上半径为$r$的圆盘，设$E$是弦所截得的较小部分，如图@fig:fper-relative所示。若该弦从圆心看所对的角为$2\alpha \le \pi$，则$|E| = r^2(\alpha - \sin \alpha \cos \alpha)$和$P(E; B) = 2r \sin \alpha$成立。式@eq:fper-relative两边去掉常数后的商为
$$ \frac{|E|^{1/2}}{P(E; B)} = \frac{\sqrt{\alpha - \sin \alpha \cos \alpha}}{2 \sin \alpha} . $$ {#eq:fper-chord}
对于直径来说是$\frac12 \sqrt{\frac\pi2} = 0.6267$。所以$C(2)$不可能小于这个数值。对于短弦，商趋向于$0$，因为细小部分的面积相对于其弦很小。这个数不包含$r$。
:::

如果球扩展到整个空间，该定理会涉及$E$的大小。

::: corollary cor:fper-one-finite (一边是有限的)
设$n \ge 2$和$P(E) < \infty$。则$|E| < \infty$或$|\mathbb{R}^n \setminus E| < \infty$。
:::

::: proof
设 $M = (C(n) P(E))^{n/(n-1)}$。对每个 $r > 0$，$|E \cap B(0, r)|$ 和 $|B(0, r) \setminus E|$ 这两个数中必有一个不超过 $M$。在其中一个情形下，这对任意大的 $r$ 都成立。此时整个集合的测度不超过 $M$，因为这些数随 $r$ 增大而增大。
:::

$\mathbb{R}$中的半直线周长为$1$，因此对$n = 1$而言这是错误的。

::: check chk:fper-poincare
1. @eq:fper-relative在什么条件下成立？如果$P(E; B) = 0$呢？
2. 若把 $B$ 换成两个不相交的球之并，@eq:fper-relative 是否仍以某个常数成立？
3. 在@ex:fper-chord中，设$E$是$B$内的一个小圆盘。商是多少？
:::
