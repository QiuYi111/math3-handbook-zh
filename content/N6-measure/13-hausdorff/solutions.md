---
title: 答案与解法
---

## 自我检测

::: answer chk:haus-thin
1. $\sum_j d_j = 2^k 3^{-k} = (2/3)^k \to 0$ 与 $m(C) = 0$（@prop:omeas-cantor）一致。
2. $\sum_j d_j^{\,s} = k \cdot k^{-s} = k^{1 - s}$. 对于 $s = \frac12$ 是 $\sqrt k \to \infty$，对于 $s = 1$ 是 $1$，对于 $s = 2$ 是 $1/k \to 0$。
3. 每一次计算都对每个$k$使用一个覆盖。另一个覆盖可能会得到更小的和，而该测度取所有覆盖下的下确界。
:::

::: answer chk:haus-metric-outer
1. 直径是$\sqrt2$，指两个相对角落之间的距离。距离是$1$。
2. 不。它们的距离是$0$，因此定义对它们没有任何要求。
3. 在第$\operatorname{dist}(x, A) > 0$步中，因为$x \notin A$。它使$E \setminus A$成为$E_k$和环$R_j$（$j \ge k$）的并集。
:::

::: answer chk:haus-measure
1. $\mathcal{H}^0 = 3$由@prop:haus-counting得出。$\mathcal{H}^1 = 0$，因为这三个点对每个$\delta$构成一个δ覆盖，其和为$0$。
2. 每条边都是一个具有 $\mathcal{H}^1 = 1$（@ex:haus-segment）的线段，角点有 $\mathcal{H}^1 = 0$。因此，四个边去掉角点后是互不相交的博雷尔集，并且由 @thm:haus-properties得到 $\mathcal{H}^1 = 4$。
3. $\mathcal{H}^2 = \kappa_2 m_2 = \frac4\pi \cdot \pi = 4$.
:::

::: answer chk:haus-dimension
1. 由@thm:haus-jump得$\mathcal{H}^{1/2}(E) = \infty$和$\mathcal{H}^2(E) = 0$，且有$\dim_H E = 1$。
2. 线段的维数是$1$，$\mathbb{Q}^2$是可数的，因此并集的维数是$\max(1, 0) = 1$，依据是@prop:haus-countable-stability。
3. 映射$(x, y) \mapsto (x, 0)$在$L = 1$下是利普希茨的，并将维度为$2$的正方形映射到一个维度为$1$的线段上。
:::

::: answer chk:haus-self-similar
1. $5 \cdot 3^{-s} = 1$给出$s = \log 5/\log 3 \approx 1.4650$。
2. $\operatorname{diam} U = 0.07$ 和 $3^{-3} \le 0.07 < 3^{-2}$，所以 $k = 2$ 和 $\mu_c(U) \le 2^{-2} = \frac14$。
3. 取$V = (0, 1)$，像$(0, \frac12)$和$(\frac12, 1)$位于$V$内且互不相交。吸引子是$[0, 1] = [0, \frac12] \cup [\frac12, 1]$，维数为$1$，由$2 \cdot 2^{-1} = 1$得$s = 1$。
:::

::: answer chk:haus-box
1. $5$：当$j = 0, \dots, 4$时，方块为$[\frac j4, \frac{j+1}4) \times [0, \frac14)$。最后一个只在$(1, 0)$处与线段相交。
2. $0$。由$k$个点组成的集合满足$N_\delta \le k$，所以$\log N_\delta / \log(1/\delta) \to 0$。
3. $P$个点最多落在$P$个盒子中，因此$N_\delta \le P$。当$\delta$很小时，计数不再增长，斜率趋向$0$。
:::

::: answer chk:haus-next
1. 卡塔赫罗迪测试（@thm:omeas-caratheodory）出现在@thm:haus-metric-borel的证明中。翻译不变测度的唯一性（@thm:omeas-translation-unique）也出现在@prop:haus-lebesgue-line中。
2. 测度$\frac{\alpha_n}{2^n} \mathcal{H}^n$，用精确常数$\kappa_n = 2^n/\alpha_n$。
:::

## 练习题

::: solution exr:haus-middle-half
由$2 \cdot 4^{-s} = 1$得$s = \log 2/\log 4 = \frac12$。取$V = (0, 1)$，像$(0, \frac14)$和$(\frac34, 1)$位于$V$内且互不相交。因此满足开集条件，由@thm:haus-self-similar得$\dim_H = \frac12$。
:::

::: solution exr:haus-finite
由@prop:haus-counting得$\mathcal{H}^0(E) = k$。对于$s > 0$，$k$个单点集对每个$\delta$构成一个δ覆盖，其和为$k \cdot 0^s = 0$。因此$\mathcal{H}^s(E) = 0$，且有$\dim_H E = 0$。
:::

::: solution exr:haus-delta-not-metric
$\operatorname{dist}(A, B) = \frac12 > 0$。集合$\{0, \frac12\}$的直径是$\frac12 \le 1$，它覆盖$A \cup B$，因此$\mathcal{H}^0_1(A \cup B) = 1$。但$\mathcal{H}^0_1(A) + \mathcal{H}^0_1(B) = 2$。
:::

::: solution exr:haus-heuristic
每个$f_i(F)$都是紧集，因此是博雷尔集。由@thm:haus-properties和@prop:haus-scaling，
$$ \mathcal{H}^t(F) = \sum_i \mathcal{H}^t(f_i(F)) = \sum_i r_i^t \, \mathcal{H}^t(F) . $$
除以$\mathcal{H}^t(F) \in (0, \infty)$。然后$\varphi(t) = 1$，$\varphi$有一个根。
:::

::: solution exr:haus-even-digits
令$f_a(x) = (x + a)/10$，其中$a \in \{0, 2, 4, 6, 8\}$，是相似比为$\frac1{10}$的相似映射。集合$E$是紧集，因为它是紧空间$\{0, 2, 4, 6, 8\}^{\mathbb{N}}$在连续映射$(a_k) \mapsto \sum_k a_k 10^{-k}$下的像。数属于$E$，当且仅当它等于$(a_1 + y)/10$，其中$y \in E$，因此$E = \bigcup_a f_a(E)$，由@thm:cmap-hutchinson知$E$是吸引子。取$V = (0, 1)$，像$(\frac{a}{10}, \frac{a + 1}{10})$互不相交，因此满足开集条件。于是$5 \cdot 10^{-s} = 1$，$\dim_H E = \log 5/\log 10 \approx 0.6990$。Go测试通过二分法找到$0.698970004336$。
:::

::: solution exr:haus-carpet
地毯是由$a \in \{0, \frac13, \frac23\}^2$和$a \ne (\frac13, \frac13)$中的$8$个映射$x/3 + a$生成的吸引子。事实上，各阶段是$[0, 1]^2$在@thm:cmap-hutchinson的哈钦森算子各次幂下的像。这些集合逐渐缩小，因此趋于它们的交集。取$V = (0, 1)^2$，这些像在$V$中是互不相交的开方块。因此由$8 \cdot 3^{-s} = 1$得$\dim_H = \log 8/\log 3 \approx 1.8928$。
:::

::: solution exr:haus-one-over-n
$E$是可数的，所以 $\dim_H E = 0$。设 $M = \lfloor \delta^{-1/2} \rfloor$。对于 $1 \le n < n' \le M$，
$$ \frac1n - \frac1{n'} \ge \frac{1}{n(n+1)} > \frac{1}{M^2} \ge \delta , $$
两个网格区间内的点相差小于 $\delta$。因此，点 $1/n$ 与 $n \le M$ 位于 $M$ 个不同的区间内，且 $N_\delta(E) \ge M$。其余的点位于 $[0, \frac{1}{M+1}] \subseteq [0, \delta^{1/2}]$，最多跨越 $\delta^{1/2}/\delta + 1$ 个网格区间。所以 $N_\delta(E) \le 2\delta^{-1/2} + 1$。两个界限都给出 $\log N_\delta(E)/\log(1/\delta) \to \frac12$。Go 测试对 $N_\delta = 2^{k/2 + 1}$ 计数，对应于 $\delta = 2^{-k}$ 和 $k = 10, 12, \dots, 24$，斜率为 $0.5000$。
:::

::: solution exr:haus-cantor-box
$C_k$的区间是$[a, a + 3^{-k}]$，其中$a = \sum_{j \le k} e_j 3^{-j}$与$e_j \in \{0, 2\}$是$3^{-k}$的倍数。两个端点都在$C$中。因此，每个$2^k$区间在其自身的网格区间$[a, a + 3^{-k})$中放置一个点$a$，并且$N_{3^{-k}}(C) \ge 2^k$。每个区间仅与起始于$a$和$a + 3^{-k}$的网格区间相交，所以$N_{3^{-k}}(C) \le 2^{k+1}$。然后
$$ \frac{k \log 2}{k \log 3} \le \frac{\log N_{3^{-k}}(C)}{\log 3^k} \le \frac{(k + 1) \log 2}{k \log 3} , $$
并且由@sec:haus-box可知，幂次$\delta = 3^{-k}$已经足够。Go 测试检查的是混沌游戏中点的两个界$k = 1, \dots, 7$。
:::

::: solution exr:haus-unequal
令$u = 2^{-s}$。则$2^{-s} + 4^{-s} = u + u^2 = 1$，所以$u = (\sqrt5 - 1)/2$，且$2^s = 1/u = (1 + \sqrt5)/2$。取$V = (0, 1)$，则像$(0, \frac12)$和$(\frac34, 1)$不相交，所以由@thm:haus-self-similar得$\dim_H F = \log\frac{1 + \sqrt5}{2}/\log 2 \approx 0.6942$。
:::

::: solution exr:haus-graph
映射$g(x) = (x, f(x))$满足$|g(x) - g(y)| \le \sqrt{1 + L^2} \, |x - y|$。所以由@prop:haus-lipschitz和@prop:haus-lebesgue-line得$\mathcal{H}^1(G) \le \sqrt{1 + L^2} \, \mathcal{H}^1([0, 1]) = \sqrt{1 + L^2}$。投影$(x, y) \mapsto x$是利普希茨的，常数为$L = 1$，并把$G$映满$[0, 1]$，所以$1 \le \mathcal{H}^1(G)$。于是$\dim_H G = 1$。
:::

::: solution exr:haus-metric-converse
设$\operatorname{dist}(A, B) > 0$，并设$K = \overline{A}$，它是闭集。$K$中的每一点到$A$的距离为$0$，所以$K \cap B = \varnothing$。取$E = A \cup B$作为$K$的测试集：$E \cap K = A$，且$E \setminus K = B$。所以$\mu^*(A \cup B) = \mu^*(A) + \mu^*(B)$。
:::

::: solution exr:haus-content
由于$\mathcal{H}^s_\infty \le \mathcal{H}^s_\delta \le \mathcal{H}^s$，一个方向是显然的。对于$s = 0$，只有当$E = \varnothing$时，两者才都等于$0$。设$s > 0$和$\mathcal{H}^s_\infty(E) = 0$，并设$\varepsilon > 0$。某个覆盖满足$\sum_j (\operatorname{diam} U_j)^s < \varepsilon$。于是每个$(\operatorname{diam} U_j)^s < \varepsilon$，因此该覆盖是一个$\varepsilon^{1/s}$-覆盖，且$\mathcal{H}^s_{\varepsilon^{1/s}}(E) < \varepsilon$。对固定的$\delta$和$\varepsilon \le \delta^s$，这得到$\mathcal{H}^s_\delta(E) \le \mathcal{H}^s_{\varepsilon^{1/s}}(E) < \varepsilon$。所以对每个$\delta$都有$\mathcal{H}^s_\delta(E) = 0$，且$\mathcal{H}^s(E) = 0$。
:::

::: solution exr:haus-hausdorff
坎托函数满足$c(x/3) = c(x)/2$和$c(\frac23 + \frac{x}{3}) = \frac12 + c(x)/2$，其中$x \in [0, 1]$，并且$3^s = 2$。

1. 当$k = 0$时，端点是$0$和$1$，且$c(1) - c(0) = 1 = 1^s$。当$x'$是$C_k$的端点时，$C_{k+1}$的端点是$x'/3$和$\frac23 + x'/3$。若$x = x'/3$且$y = y'/3$，则$c(y) - c(x) = \frac12 (c(y') - c(x')) \le \frac12 (3(y - x))^s = (y - x)^s$。$x, y \ge \frac23$的情形同理。若$x = x'/3$且$y = \frac23 + y'/3$，则同理得$c(\frac13) - c(x) = \frac12 (c(1) - c(x')) \le u^s$和$c(y) - c(\frac23) = \frac12 (c(y') - c(0)) \le v^s$，其中$u = \frac13 - x$，$v = y - \frac23$，且两者都在$[0, \frac13]$中。由于$c(\frac13) = c(\frac23)$，且$t^s$是凹的，
$$ c(y) - c(x) \le u^s + v^s \le 2 \Big( \frac{u + v}{2} \Big)^s = \Big( \frac{3 (u + v)}{2} \Big)^s \le \Big( u + v + \frac13 \Big)^s = (y - x)^s , $$
其中用到了$2 = 3^s$，而$\frac32 (u + v) \le u + v + \frac13$是因为$u + v \le \frac23$。
2. 端点在$C$中稠密，且$c$连续，所以对$C$中的$x \le y$有该界成立。对于$0 \le x \le y \le 1$，若$[x, y]$不含$C$，则$c(x) = c(y)$。否则，设$x^*$和$y^*$是$C \cap [x, y]$中的最小点和最大点。则$c(x) = c(x^*)$、$c(y) = c(y^*)$和$y^* - x^* \le y - x$。

现在设$U \subseteq \mathbb{R}$是闭集，且$[x_0, x_1] = [\inf U, \sup U] \cap [0, 1]$。则$\mu_c(U) \le \mu_c([x_0, x_1]) = c(x_1) - c(x_0) \le (\operatorname{diam} U)^s$；若$U$不含$[0, 1]$，则$\mu_c(U) = 0$。由@thm:haus-mass-distribution取$b = 1$可得$\mathcal{H}^s(C) \ge 1$，而@prop:haus-cantor给出$\mathcal{H}^s(C) \le 1$。
:::

::: solution exr:haus-hutchinson
由$3 \cdot 2^{-s} = 1$得$s = \log 3/\log 2 \approx 1.585$。由于$[0, 1] = [0, \frac12] \cup [\frac14, \frac34] \cup [\frac12, 1]$，吸引子是$[0, 1]$，其维数为$1 < s$。若开集条件成立，则@thm:haus-self-similar的第(2)部分会给出$\dim_H [0, 1] = s > 1$。所以开集条件不成立。直接证明：若存在非空有界开集$V$，使像$f_i(V) \subseteq V$互不相交，则@eq:omeas-dilation会给出$m(V) \ge 3 \cdot \frac12 m(V)$，而这与$0 < m(V) < \infty$矛盾。
:::

::: solution exr:haus-compute
Go 测试以种子$1$运行`ChaosGame`，在前$100$步之后统计$10^6$个点，并以基数$2$运行`BoxDim`。$k = 4, \dots, 14$的计数为$8, 13, 21, 34, 55, 89, 144, 233, 377, 610, 987$，即斐波那契数。拟合斜率为$0.6944$，而理论值为$\log\frac{1 + \sqrt5}{2}/\log 2 \approx 0.6942$。斐波那契数并非巧合。由于$F = f_1(F) \cup f_2(F)$，其中有两份比例为$\frac12$和$\frac14$的拷贝，可以预期$N_{2^{-k}} = N_{2^{-k+1}} + N_{2^{-k+2}}$。这些计数的比值趋于$\frac{1 + \sqrt5}{2}$，所以斜率趋于维数。
:::

::: solution exr:haus-lean
该证明用到了：从可数类型出发的映射，其像也是可数的。

```lean
import Mathlib.Topology.MetricSpace.HausdorffDimension

theorem dimH_rationals : dimH (Set.range ((↑) : ℚ → ℝ)) = 0 :=
  (Set.countable_range _).dimH_zero
```

该代码使用 Lean 4.36.0 和 Mathlib 进行了检查。
:::
