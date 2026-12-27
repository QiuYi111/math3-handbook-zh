---
title: e 与 π 作为极限
---

在S18中，我们把数$e$当作位于$a_n = \left(1 + \frac1n\right)^n$与$b_n = \left(1 + \frac1n\right)^{n+1}$之间所有区间中的那个数。在S19中，我们把$\pi$当作单位圆周长的一半。现在我们可以用极限的语言说出这两个事实，衡量数列趋近极限的速度，并证明$e$不是分数。

## 定义 e 的极限

::: proposition prop:sql-e-limit (复利趋于 e)
$$ \lim_{n \to \infty} \left(1 + \frac1n\right)^n = e \qquad \text{and} \qquad \lim_{n \to \infty} \left(1 + \frac1n\right)^{n+1} = e. $$
:::

::: proof
由@def:enum-e，对每个$n$都有$a_n \le e \le b_n$。还有$b_n - a_n = a_n\left(1 + \frac1n - 1\right) = \frac{a_n}{n}$，且由@prop:enum-between，$a_n < 3$。所以
$$ 0 \le e - a_n \le b_n - a_n < \frac{3}{n}, \qquad 0 \le b_n - e \le b_n - a_n < \frac3n. $$
两个界都趋于0，由夹逼@thm:sql-squeeze得两个极限。
:::

同样的区间给出带负号的极限。对$n \ge 2$，令$m = n - 1$。那么
$$ \left(1 - \frac1n\right)^n = \left(\frac{n - 1}{n}\right)^n = \frac{1}{\left(\frac{m + 1}{m}\right)^{m+1}} = \frac{1}{b_m}. $$
当$n$增大时，$m$也增大，且$b_m \to e$。由商法则，$\left(1 - \frac1n\right)^n \to \frac1e = 0.367\,879\ldots$。一笔贷款若每次损失其价值的分数$\frac1n$，损失$n$次后，当$n$很大时保留约37%。

::: pitfall pit:sql-one-power (1 的无穷次幂)
“底数$1 + \frac1n$趋于1，而1的任何次幂都是1，所以$\left(1 + \frac1n\right)^n \to 1$。”这是错的，因为指数在增长的同时，底数在向1缩小。@thm:sql-rules的规则处理的是固定个数因子的乘积，而这里因子的个数随$n$增长。计算器也会犯同样的错误。当$n = 10^{16}$时，它把$1 + 10^{-16}$存成1，显示$\left(1 + \frac1n\right)^n = 1$。
:::

## 有多快

界$e - a_n < \frac3n$如实地说明了速度：$a_n$的误差以$\frac1n$的速度缩小，不会更快。

| $n$ | 1 | 10 | 100 | 1000 |
|---|---|---|---|---|
| $a_n$ | 2 | 2.593\,742 | 2.704\,814 | 2.716\,924 |
| $e - a_n$ | 0.718 | 0.124\,5 | 0.013\,47 | 0.001\,358 |
| $n(e - a_n)$ | 0.718 | 1.245 | 1.347 | 1.358 |

最后一行似乎趋于$1.359 = \frac{e}{2}$，所以$e - a_n$大约是$\frac{e}{2n}$。每多一位正确数字，需要的复利次数是原来的十倍。S18 的和要好得多。设$s_n = 1 + 1 + \frac{1}{2!} + \dots + \frac{1}{n!}$。由@thm:enum-series，
$$ 0 < e - s_n \le \frac{1}{n! \cdot n}, $$
所以由夹逼法，$s_n \to e$成立；而且由@prop:sql-ladder，对每个$b > 1$，误差缩小得比$b^{-n}$还快。已有$s_{10} = 2.718\,281\,801$的七位正确小数。@fig:sql-e-speed比较了这两个误差。

::: figure fig:sql-e-speed {fig=s24-sql-e-speed width=0.9}
误差$e - \left(1 + \frac1n\right)^n$和$e - s_n$画在对数尺度上。第一个下降得慢，像$\frac{e}{2n}$那样。第二个比任何几何数列下降得都快，在$n = 12$时低于$10^{-9}$。
:::

## 数 e 是无理数

快速级数不仅能计算$e$。它的误差非常小，以至于$e$不可能是分数。

::: theorem thm:sql-e-irrational (e 是无理数。)
数字$e$不是两个整数的商$\frac{p}{q}$。
:::

::: proof
假设 $e = \frac{p}{q}$，其中 $p$ 和 $q \ge 1$ 是整数。由于 $2 < e < 3$，$e$ 不是整数，所以 $q \ge 2$。在 @thm:enum-series 中取 $j = q$：
$$ s_q < e \le s_q + \frac{1}{q! \cdot q}. $$
因数乘以 $q!$。数 $M = q!\,s_q = q! + q! + \frac{q!}{2!} + \dots + \frac{q!}{q!}$ 是整数，因为当 $\frac{q!}{k!}$ 时，每个 $k \le q$ 都是整数。数 $q!\,e = (q - 1)!\,p$ 也是整数。但
$$ M < q!\,e \le M + \frac{1}{q} \le M + \frac12, $$
且没有任何整数严格位于$M$之上且不超过$M + \frac12$。所以$e$不是分数。
:::

这个证明之所以成立，是因为级数收敛得很快。对于缓慢收敛的序列$a_n$，同样的思路失效：它的误差$\frac{e}{2n}$太大，无法困住一个整数。

## 圆周率作为多边形极限

阿基米德用圆内接和外切的正多边形计算了$\pi$。在单位圆内，一个有$n$条边的正多边形有$n$条相等的边，每条边所对的圆心角为$\frac{2\pi}{n}$。这条边的一半是$\sin\frac{\pi}{n}$，因此周长的一半是
$$ p_n = n\sin\frac{\pi}{n}. $$
六边形给出$p_6 = 6 \cdot \frac12 = 3$，十二边形给出$p_{12} = 3.105\,8\ldots$（@fig:sql-polygon）。

::: figure fig:sql-polygon {fig=s24-sql-polygon width=0.8}
单位圆内有边数为6和12的正多边形。周长的一半是$p_n = n\sin\frac{\pi}{n}$，这些多边形越来越紧密地填满圆。
:::

::: proposition prop:sql-pi (多边形趋向于圆。)
对每一个整数$n \ge 3$，
$$ \pi - \frac{\pi^3}{2n^2} \le n\sin\frac{\pi}{n} < \pi, \qquad \text{so} \qquad \lim_{n \to \infty} n\sin\frac{\pi}{n} = \pi. $$
:::

::: proof
设 $x = \frac{\pi}{n}$，则 $0 < x < \frac{\pi}{2}$。由 @thm:nfo-sinc得 $\cos x < \frac{\sin x}{x} < 1$。乘以 $\pi = nx$：$\pi\cos x < n\sin x < \pi$。由倍角公式及 $|\sin u| \le |u|$，
$$ 1 - \cos x = 2\sin^2\frac{x}{2} \le 2 \cdot \frac{x^2}{4} = \frac{x^2}{2}. $$
所以 $\pi\cos x \ge \pi - \frac{\pi x^2}{2} = \pi - \frac{\pi^3}{2n^2}$。两个界限都趋近于 $\pi$，夹逼法则得到极限。
:::

阿基米德将边数从6倍增到12、24、48和96。边数为96的内接多边形给出$p_{96} = 3.141\,03\ldots$，而外接多边形则给出了上界。他发现$\pi$介于$3\frac{10}{71}$与$3\frac17$之间。该命题的界限说明了加倍的作用：每次加倍会使误差界限除以4。

::: check chk:sql-e
1. 求 $\lim_{n \to \infty} \left(1 + \frac{1}{2n}\right)^{2n}$ 和 $\lim_{n \to \infty} \left(1 + \frac1n\right)^{n+5}$。
2. 利用表格估算$n$需多大，才能使$\left(1 + \frac1n\right)^n$精确到小数点后四位得到$e$。
3. 级数$s_n$要有多少项，误差界$\frac{1}{n! \cdot n}$才能低于$10^{-6}$？
4. 计算 $p_4 = 4\sin\frac{\pi}{4}$ 和 $p_8$，并与 @prop:sql-pi 的结论对照。
:::
