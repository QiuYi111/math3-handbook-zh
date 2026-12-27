---
title: 链接：环面上的流与连分数
---

本节回到庞加莱关于环面上流的问题，并像 T1 中那样，由旋转数的连分数找出无理旋转的最近返回点。后续章节不依赖本节。

## 环面上的流 {#sec:rotn-torus-flows link=T1}

设$v(x, y)$是在$x$和$y$方向上都以$1$为周期的$C^1$函数，考虑环面$\mathbb{R}^2/\mathbb{Z}^2$上的系统$x' = 1$、$y' = v(x, y)$。满足$x(0) = 0$的解具有$x(t) = t$，且$y(t)$满足$y' = v(t, y)$。设$F(s)$为满足$y(0) = s$的解在$t = 1$处的值。那么$F$是返回映射到圆$\{ x = 0 \}$的提升。它连续且单调递增，因为解不能相交；又因只要$y$是解，$y + 1$就是解，所以$F(s + 1) = F(s) + 1$。因此$F$是一个圆同胚的提升，正如@sec:rotn-homeomorphisms中的 Prüfer 映射那样，并且实际上是一个$C^1$微分同胚的提升。它的旋转数是轨道的平均斜率，
$$ \rho(F) = \lim_{t \to \infty} \frac{y(t)}{t} . $$
由@thm:rotn-rational，当$\rho$为有理数时，环面上有闭轨道；由 Denjoy 定理，当$\rho$为无理数且$v$为$C^2$时，每条轨道都稠密。这回答了庞加莱提出的开启这一研究的问题[@poincare1885; @denjoy1932]。

最简单的情况是线性流，其速度为$v = \alpha$常数。其返回映射是旋转$R_\alpha$，如@sec:orb-flows-maps所示。@fig:rotn-torus-flow展示了一条轨道及其与截面的交点。

::: figure fig:rotn-torus-flow {fig=n10-rotn-torus-flow panels=2 width=1.0}
在环面上画出的线性流$x' = 1$、$y' = \alpha$，用对边粘合的单位正方形表示，其中黄金比例$\alpha = (\sqrt5 - 1)/2$。（a）点$(0, 0)$在$0 \le t \le 8$下的轨道；它与左侧边的交点为$y_n = n\alpha \bmod 1$。（b）截面上的点$y_0, \ldots, y_8$，以及$R_\alpha$一条轨道的最初几步；最接近$y_0 = 0$的返回出现在$n = 1, 2, 3, 5, 8$。
:::

## 最近返回与收敛项

设$\rho$是无理数，其连分数为$\rho = [a_0; a_1, a_2, \ldots]$，见@def:cfr-continued-fraction；其渐近分数为$p_k/q_k$，见@def:cfr-convergent。在@sec:rotn-denjoy中定义过$\rho$的最接近返回时间：满足$\| q\rho \| < \| j\rho \|$对$1 \le j < q$成立的$q \ge 1$。连分数列出了它们。

::: proposition prop:rotn-closest-returns (最近返回时间是收敛项的分母)
设$\rho$为无理数，其收敛项为$p_k/q_k$。

1. 每个满足$k \ge 1$的分母$q_k$都是$\rho$的最近返回时间，并且$\| q_k \rho \| = |q_k \rho - p_k|$。
2. 每一个最接近的返回时间$q \ge 2$都是$q_k$之一。
3. 差值$q_k \rho - p_k$的符号交替变化，因此$0$的轨道在$R_\rho$作用下，其最近返回轮流从两侧趋近$0$。
:::

::: proof
1. 设 $k \ge 1$ 和 $1 \le j < q_k$。对任意整数 $p$，分数 $p/j$ 与 $p_k/q_k$ 不同，因为 $p_k/q_k$ 为最简形式且 $j < q_k$。将 @thm:cfr-best-approximation 应用于 $n = k$，得 $|j\rho - p| > |q_k\rho - p_k|$ 对每个 $p$ 成立，因此 $\| j\rho \| > |q_k \rho - p_k|$。由 @thm:cfr-error 知，$|q_k\rho - p_k| < 1/q_{k+1} \le \frac12$ 对 $k \ge 1$ 成立，所以该数是 $\| q_k\rho \|$。
2. 用圆的语言来说，@exr:cfr-best-converse，这就是“每个最佳逼近都是收敛项”这一命题（T1）。
3. 由@thm:cfr-error可知，$\rho - p_k/q_k$的符号为$(-1)^k$。
:::

对于黄金比例，所有部分商都是$1$，且$q_k$是斐波那契数。对于$\sqrt2 = [1; 2, 2, 2, \ldots]$，它们为$1, 2, 5, 12, 29, 70, \ldots$。程序包`rotation`中的函数`ClosestReturns`直接找出轨道的最近返回，并检查这两个列表。较大的部分商$a_{k+1}$意味着等待时间从$q_k$到$q_{k+1} = a_{k+1} q_k + q_{k-1}$较长，并且在$q_k$处会有接近的返回，因为$\| q_k \rho \| < 1/q_{k+1}$。因此，部分商有界的数$\rho$，例如黄金比例，是分数逼近最差的数，$R_\rho$的轨道分布得最均匀。这些数出现在阿诺德和赫尔曼的光滑共轭定理中。

## 三距离定理

点$0, \rho, 2\rho, \ldots, (N - 1)\rho$把圆分成$N$段弧。它们的长度由最近返回决定。这一结论由施泰因豪斯提出，并由薇拉·绍什、斯坦尼斯瓦夫·希维尔奇科夫斯基等人于20世纪50年代末证明[@swierczkowski1958]。

::: proposition prop:rotn-three-distance (三距离定理)
对于每一个实数$\rho$和每一个$N \ge 1$，点$j\rho \bmod 1$、$0 \le j < N$将圆分割成至多三种不同长度的弧。当有三种时，最长的弧等于另外两条弧的和。
:::

这里不证明。最短的长度很容易找出：两点相差$d\rho$，其中$1 \le d < N$。因此，最短弧长为$\| q\rho \|$，对应最大的最近返回时间$q < N$，由@prop:rotn-closest-returns可知它是$q_k$。@exr:rotn-three-gaps计算了$\rho = \sqrt2 - 1$和小$N$时其余弧长。@fig:rotn-three-distance画出了黄金比例对应的弧长。程序包`rotation`中的函数`Gaps`计算这些弧长，它的测试检验了$N \le 400$中的定理。

::: figure fig:rotn-three-distance {fig=n10-rotn-three-distance panels=1 width=0.8}
点 $j\alpha \bmod 1$、$0 \le j < N$、黄金比例 $\alpha = (\sqrt5 - 1)/2$ 和 $2 \le N \le 40$ 在对数尺度上所截取的弧长。对于每个 $N$，至多有三个长度，当 $N$ 是斐波那契数 $2, 3, 5, 8, 13, 21, 34$ 时，恰好有两个长度。所有长度都是 $\alpha$ 的幂 $\alpha^j$。
:::

::: check chk:rotn-link-t1
1. 求$\rho = \sqrt3 - 1 = [0; 1, 2, 1, 2, \ldots]$的前五个最近返回时间。
2. 环面上的流$x' = 1$、$y' = \frac25$有闭合轨道。每条轨道在闭合前沿$x$方向绕行多少圈？
3. 点$0, \frac13, \frac23$把圆分成多少种不同的长度？
:::
