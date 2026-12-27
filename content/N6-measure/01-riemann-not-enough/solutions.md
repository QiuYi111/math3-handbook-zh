---
title: 答案与解法
---

## 自我检测

::: answer chk:riem-limits
1. 在$r_8 = \frac15$之后是$r_9 = \frac25$、$r_{10} = \frac35$、$r_{11} = \frac45$、$r_{12} = \frac16$、$r_{13} = \frac56$。
2. 极限在$[0, 1)$上取值为$0$，在点$1$取值为$1$；它是黎曼可积的，积分值为$0 = \lim \frac{1}{n+1}$。但收敛不是一致的，因为对每一个$n$都有$\sup_{[0, 1)} x^n = 1$。
3. $S_1 = [0, \frac38] \cup [\frac58, 1]$，而两段斜坡$[\frac38, \frac12]$和$[\frac12, \frac58]$各自增加一个面积为$\frac12 \cdot \frac18 = \frac1{16}$的三角形。所以$d_1(g_1, \varphi_1) = \frac18$。
:::

::: answer chk:riem-n3
1. 区间$(0, \frac1{200})$包含$\frac1n$中的各点，只要$n > 200$。把其余$200$个点各用一个长度为$\frac1{50000}$的区间覆盖。总长度为$0.005 + 0.004 < 0.01$。
2. 是的，它们是$k / 10^n$这些数，是一个可数集合，因此@prop:riem-rationals-null适用。
3. 这个积分是$0$。托马斯函数在无理数点连续，因此根据@thm:leb-criterion，它是黎曼可积的，且其下和为$0$，因为每一段都包含无理数。
:::

::: answer chk:riem-slicing
1. $E_1 = \{0 \le f < 2\} = [1, 2) \cup [3, 4]$和$E_2 = \{2 \le f < 4\} = [0, 1) \cup [2, 3)$，每段长度均为$2$。下和为$0 \cdot 2 + 2 \cdot 2 = 4$，上和为$2 \cdot 2 + 4 \cdot 2 = 12$，积分$7$介于两者之间。
2. $E_1 = [0, \frac12)$，$E_2 = [\frac12, 1]$，$E_3 = \emptyset$。下和为$0 \cdot \frac12 + \frac12 \cdot \frac12 + 1 \cdot 0 = \frac14$。在@eq:riem-layer-cake的右边，$\frac12 |\{f \ge \frac12\}| + \frac12 |\{f \ge 1\}| = \frac14 + 0$。
3. 不对：对于$f(x) = x$，集合$\{f \ge 0\} = [0, \infty)$不是开集。它是闭集，因为它是开集$\{f < t\}$的补集。
:::

::: answer chk:riem-length
1. $[0, 1]$是$[0, 1] \setminus \mathbb{Q}$与可数集$\mathbb{Q} \cap [0, 1]$的不相交并，因此$m([0, 1] \setminus \mathbb{Q}) = 1 - 0 = 1$。且$m(\mathbb{Q}) = 0$由@prop:riem-wish-consequences的第2部分得出。
2. 集合逐步增加，并趋于$[0, 1)$，且$m(A_n) = 1 - \frac1n \to 1 = m([0, 1))$。
3. 这些区间互不相交，因此 L3 和 L1 给出 $\sum_{n \ge 1} 2^{-n} = 1$。
:::

::: answer chk:riem-vitali
1. $\frac12 - \frac13 = \frac16$是有理数，所以是。$\frac12 - \frac{\sqrt 2}{2}$是无理数，所以不是。
2. 平移$q_n \ne 0$会让$[0, 1)$保持不变。取模$1$时，这些副本恰好填满$[0, 1)$；但 L2 讨论的是$\mathbb{R}$的平移，而圆周的旋转会让集合的两部分移动不同的量。直线上的做法避开了这一步。
3. 覆盖失败：对于$x \in [0, 1)$，有理数$x - v$位于$(-1, 1)$，并不总是位于$[-\frac12, \frac12]$，因此下界$1$丢失。
:::

::: answer chk:riem-paradoxes
1. $a b^{-1} a \, a^{-1} b a = a b^{-1} b a = a a$，其逆为$a^{-1} a^{-1}$。
2. $b W(b^{-1})$是不以$b$开头的词的集合；长度不超过$1$的词为$e$、$a$、$a^{-1}$、$b^{-1}$。其中没有一个词以$b$开头，因此缺失了$W(b)$。
3. $\{e\}$未被使用。这是允许的：@def:riem-paradoxical要求的是$E$的不相交子集，而不是一个划分。
:::

::: answer chk:riem-plan
1. 对于$0 < h \le 1$，窗子$[1 - h, 1 + h]$与$[0, 1]$在$[1 - h, 1]$相交，因此$A_h f(1) = \frac12$。
2. 积分号下的极限：第6章。完备性：第8章。沃尔泰拉函数：第10章。
3. 是的：$\{D > t\}$是$[0, 1]$对于$t < 0$，$\mathbb{Q} \cap [0, 1]$对于$0 \le t < 1$，以及$\emptyset$对于$t \ge 1$。中间这一组是可数个点的并集，这些点都是闭集。
:::

::: answer chk:riem-probability
1. 在圆上，$V$的旋转副本恰好填满$[0, 1)$，所以它们的概率加起来等于$1$。在直线上，平移副本会溢出$[0, 1)$，只能得到界$1$和$3$可用。
2. $\mathbb{P}(X > x)$在$[0, 1)$上等于$1$，在$[1, 2)$上等于$\frac23$，在$[2, 3)$上等于$\frac13$，之后等于$0$，因此积分为$1 + \frac23 + \frac13 = 2 = \mathbb{E}[X]$。
:::

## 练习题

::: solution exr:riem-step-sums
1. 黎曼和是$3 + 1 + 4 + 1 + 2 = 11$。取水平$0, \dots, 5$，各水平集为$E_1 = \emptyset$，$E_2 = [1, 2) \cup [3, 4)$，$E_3 = [4, 5]$，$E_4 = [0, 1)$，$E_5 = [2, 3)$，所以下勒贝格和是$1 \cdot 2 + 2 \cdot 1 + 3 \cdot 1 + 4 \cdot 1 = 11$。
2. $E_1 = \{\varphi < 2.5\}$的长度是$3$，$E_2 = \{2.5 \le \varphi < 5\}$的长度是$2$。两个和分别是$0 \cdot 3 + 2.5 \cdot 2 = 5$和$2.5 \cdot 3 + 5 \cdot 2 = 17.5$，积分$11$介于两者之间，它们相差$12.5 = 2.5 \cdot 5$。
:::

::: solution exr:riem-square-slices
$t = -1$时：$[-1, 2]$，长度为$3$。$t = 0$时：$[-1, 0) \cup (0, 2]$，长度为$3$。$t = \frac14$时：$[-1, -\frac12) \cup (\frac12, 2]$，长度为$2$。$t = 1$时：$(1, 2]$，长度为$1$，因为$f(-1) = 1$不大于$1$。$t = 4$时：$\emptyset$。这些集合相对于$[-1, 2]$都是开集。
:::

::: solution exr:riem-dirichlet-double-limit
1. $|\cos(m! \pi x)| \le 1$，等号当且仅当$m! x$是整数时成立。因此，若$m! x \in \mathbb{Z}$，极限为$1$；否则为$0$。
2. 若$x = p/q$，则$m! x$对所有$m \ge q$均为整数，因此$m$中的极限为$1$。若$x$是无理数，则$m! x$永远不是整数，极限为$0$。
:::

::: solution exr:riem-monotone-limits
映射 $x \mapsto \operatorname{dist}(x, S)$ 是利普希茨连续的，常数为 $1$，所以 $\psi_k$ 连续，而且它在 $S$ 上恒等于 $1$。对 $x \notin S$，由于 $S$ 是闭集，故 $\operatorname{dist}(x, S) > 0$。一旦 $k \ge 1/\operatorname{dist}(x, S)$，就有 $\psi_k(x) = 0$。此外，$\psi_{k+1} \le \psi_k$。因此 $\psi_k$ 单调递减到 $\mathbf 1_S$。由于 $S$ 不含任何非退化区间，$S$ 中每一点都可以用 $S$ 外的点逼近。因此 $\mathbf 1_S$ 在 $S$ 上处处不连续。根据 @prop:leb-fat-cantor，这个集合的测度不为零。由 @thm:leb-criterion 可知，$\mathbf 1_S$ 不可黎曼积分。
:::

::: solution exr:riem-countable-null
$\sum_{n \ge 1} \varepsilon 2^{-n-1} = \frac{\varepsilon}{2}$，且每一个点$x_n$都位于其区间内，因此可数集具有总长度至多为$\varepsilon/2 < \varepsilon$的覆盖。对于$\varepsilon = \frac1{10}$，区间为$(-0.0125, 0.0125)$、$(0.99375, 1.00625)$、$(0.496875, 0.503125)$、$(0.3317708, 0.3348958)$、$(0.6658854, 0.6674479)$，后两个向外延伸。
:::

::: solution exr:riem-thomae-slices
$T(x) \ge t > 0$表示$x = p/q$加上$q \le 1/t$，在$[0, 1]$中这样的$x$是有限的。因此$E_1 = \{T < \frac1m\}$等于$[0, 1]$减去一个有限集合，其长度为$1$，而其他每一个$E_k$都是有限的，长度为$0$。下和为$0$，上和为$\frac1m$，两者都趋近于$0$。
:::

::: solution exr:riem-finite-unions
1. 如果$E$是$I_1, \dots, I_n$的不相交并集，那么$\mathbf 1_E = \sum_j \mathbf 1_{I_j}$是阶梯函数，且$\int \mathbf 1_E = \sum_j |I_j|$，因此$|E| = \int \mathbf 1_E$只依赖于$E$。
2. 对于不相交的$E$和$F$，$\mathbf 1_{E \cup F} = \mathbf 1_E + \mathbf 1_F$，且积分是线性的。将每个$I_j$平移$x$后，其长度保持不变。
3. 点$r_1, r_2, \dots$位于$\mathcal{E}$中，但它们的并集$\mathbb{Q} \cap [0, 1]$并不在其中：有限个区间的并集要么是有限的，要么包含一个正长度的区间，而该区间包含无理数。
:::

::: solution exr:riem-compute
该程序给出这些数值。

| $m$ | 下勒贝格 | 上勒贝格 | 左黎曼 | 中点黎曼 |
| --- | --- | --- | --- | --- |
| $10$ | $0.289491$ | $0.389491$ | $0.285$ | $0.3325$ |
| $100$ | $0.328537$ | $0.338537$ | $0.32835$ | $0.333325$ |
| $1000$ | $0.332840$ | $0.333840$ | $0.332834$ | $0.33333325$ |

由@eq:riem-layer-cake结合$y_j - y_{j-1} = \frac1m$与$|\{x^2 \ge j/m\}| = 1 - \sqrt{j/m}$，下和为$\frac1m \sum_{j=1}^{m-1} (1 - \sqrt{j/m})$；项$j = m$是$0$。其误差$\frac13 - L_m$为$0.0438$，$0.0048$，$0.00049$，接近$\frac{1}{2m}$，左黎曼和的误差$\frac{3m - 1}{6m^2}$也相近。中点和的误差为$\frac{1}{12 m^2}$，效果更好。对于光滑函数，勒贝格和并无改进。
:::

::: solution exr:riem-lean
有理数的指示函数在零测集外等于$0$，因此其积分是$0$。该代码已使用 Lean 4.36.0 和 Mathlib 验证。

```lean
import Mathlib

open Set MeasureTheory

theorem countable_null {s : Set ℝ} (hs : s.Countable) : volume s = 0 :=
  hs.measure_zero volume

theorem translate_length (s : Set ℝ) (a : ℝ) :
    volume ((fun x => x + a) ⁻¹' s) = volume s :=
  measure_preimage_add_right volume a s

theorem dirichlet_integral :
    ∫ x in Icc (0 : ℝ) 1, (range ((↑) : ℚ → ℝ)).indicator (fun _ => (1 : ℝ)) x = 0 := by
  have h : volume (range ((↑) : ℚ → ℝ)) = 0 := (countable_range _).measure_zero volume
  apply integral_eq_zero_of_ae
  apply ae_restrict_of_ae
  exact indicator_ae_eq_zero.2 (measure_mono_null inter_subset_left h)
```
:::

::: solution exr:riem-vitali-weaker
设$c = m([0, 1))$。当所有集合为空时，L3 给出$m(\emptyset) \in \{0, \infty\}$；若$m(\emptyset) = \infty$，则会给出$m([0, 1)) = \infty$。因此$m(\emptyset) = 0$，有限可加性和单调性也随之成立。$[-1, 2)$是$[0, 1)$的三个不相交的平移之并，所以$m([-1, 2)) = 3c$，证明由此得到$c \le \sum_n m(V) \le 3c$，这与$0 < c < \infty$矛盾。对于第二部分，$[0, 1)$是$n$个$[0, \frac1n)$的不相交的并，所以$m([0, \frac1n)) = \frac1n$，而$[a, a + \frac pq)$是$p$个$[0, \frac1q)$的并。一个点的测度为$0$，因为它的无穷多个平移都在$[0, 1)$中，所以每个端点为有理数的区间都得到其长度。
:::

::: solution exr:riem-not-complete-direct
1. 对于$l > k$，$S_l \subseteq S_k$，所以$d_1(\varphi_k, \varphi_l) = |S_k| - |S_l| < 2^{-k-1}$。
2. 在$j$层移除的区间$J$上，对$k \ge j$有$\varphi_k = 0$，因此$\int_J |g| \le d_1(\varphi_k, g) \to 0$。设$g$在$x$处连续，且在$(x - \delta, x + \delta)$上有$|g - g(x)| < \varepsilon$。由于$S$不包含任何区间，某个被移除的$J$与$(x - \delta, x + \delta)$相交于一个正长度的区间$J'$，且$(|g(x)| - \varepsilon) |J'| \le \int_{J'} |g| = 0$。所以$g(x) = 0$。
3. 由@thm:leb-criterion可知$g$几乎处处连续，因此$|g| = 0$几乎处处成立，且$\int |g| = 0$由@prop:leb-ae-zero-integral得出。然后$d_1(\varphi_k, g) \ge \int \varphi_k - \int |g| = |S_k| \ge \frac12$，与$d_1(\varphi_k, g) \to 0$矛盾。
:::

::: solution exr:riem-vitali-inner
$q_n$ 和 @thm:riem-vitali 的集合 $A + q_n$ 互不相交，因为它们位于互不相交的集合 $V + q_n$ 中；它们属于 $\mathcal{A}$，其并集 $U$ 也属于 $[-1, 2)$。由于 $[-1, 2) \setminus U \in \mathcal{A}$，可得 $\sum_n m(A) = m(U) \le 3$，因此有 $m(A) = 0$。若 $V \in \mathcal{A}$，则得到 $m(V) = 0$，因此 $V + q_n$ 的并集的测度为 $0$。但它包含 $[0, 1)$，而 $[0, 1)$ 以及并集的其余部分属于 $\mathcal{A}$，因此其测度至少为 $1$。
:::

::: solution exr:riem-lebesgue-sums-converge
$\mathbf 1_{E_k}$是一个分段常数函数，因此$f \mathbf 1_{E_k}$是黎曼可积的，且$\int_a^b f = \sum_k \int_a^b f \mathbf 1_{E_k}$。在$E_k$上，$y_{k-1} \le f < y_k$，所以$y_{k-1} |E_k| \le \int_a^b f \mathbf 1_{E_k} \le y_k |E_k|$。相加得到两个界，差值为$\sum_k (y_k - y_{k-1}) |E_k| \le \max_k (y_k - y_{k-1}) (b - a)$。函数$x \sin(1/x)$，在$0$处取值为$0$，其零点集为$\{0\} \cup \{1/(k\pi) : k \ge 1\}$，该集合是无限的且不包含任何区间。
:::

::: solution exr:riem-vitali-note
维塔利把长度为$1$的线段按圆周处理，如@fig:riem-vitali-circle所示。他的集合的有理旋转互不相交，并铺满该线段，所以可数多个相等的测度之和应等于它的测度。他只需要这个测度为正且有限，L2 就变成旋转下的不变性。
:::

::: solution exr:riem-lebesgue-problem
由@exr:riem-vitali-weaker和$m([0, 1)) = 1$，端点为有理数的区间具有长度。端点为$a < b$的区间包含长度接近$b - a$的这种区间，也被这种区间所包含，所以由单调性得到其长度。勒贝格只对内外测度相等的集合解决了这个问题，并留下了一个开放问题：是否每个集合都是这样；@thm:riem-vitali表明并非如此。
:::
