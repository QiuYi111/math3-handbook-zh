---
title: 答案与解法
---

## 自我检测

::: answer chk:drot-opening
1. 误差是$\frac{29}{23} - \sqrt[3]2 = 9.485\cdot10^{-4}$，而$\log(1/(9.485\cdot10^{-4}))/\log23 = 2.22$（更精确的值是$2.2199\ldots$）。这里$a_4 = 1$和$q_3 = 23$，因此上界$2 + \log a_4/\log q_3$为$2$。指数略大，因为误差是$1/(tq_3^2)$与$a_4 < t < a_4 + 2$之和，且$\log t$并不比$\log23$小。
2. $\frac{\sqrt2}3$的原始最小多项式是$9x^2 - 2$，因此$a = 9$。然后$a\alpha = 3\sqrt2$，其最小多项式为$x^2 - 18$。
3. 是的：只有有限多个。如果$q^{\varepsilon/2} \geq 10$，则$10q^{-2-\varepsilon} \leq q^{-2-\varepsilon/2}$，且适用带有$\frac\varepsilon2$的定理。对于其余的$q$，各有有限多个$p$。
:::

::: answer chk:drot-index
1. $(1, 1, 1)$的值是$0$，而$\partial_{(1,0,0)}$给出$x_2x_3$，其值为$1$。因此索引是$1$。
2. 至少 $\frac m2 - \frac1{d_1}$，根据 @prop:drot-index-rules的规则3。
3. 取$P = (x_1 - \beta_1)^{d_1}\cdots(x_m - \beta_m)^{d_m}$。它在$\beta$处有一个非零的泰勒系数，权重为$1 + \dots + 1 = m$。
:::

::: answer chk:drot-counting
1. 在$25$个点中，有$1 + 2 + 3 + 4 = 10$个点。条件是$\frac{i_1}4 + \frac{i_2}4 \leq \frac34 = 1 - 2\varepsilon$，所以$\varepsilon = \frac18$。上界是$e^{-4/64}\cdot25 = e^{-1/16}\cdot25 \approx 23.5$。
2. 我们需要$m \geq 50\log6 = 89.58\ldots$，所以$m \geq 90$。
3. 它用$\cosh(ty_i)$的和替代$e^{ty_i}$的和。奇数阶项相互抵消，且当$t$较小时，界是$t$的二次函数。若没有这一项，指数中将包含$t$的一次项。
:::

::: answer chk:drot-polynomial
1. 由$\alpha^3 = 2$得$\alpha^4 = 2\alpha$和$\alpha^5 = 2\alpha^2$。最大系数为$2$。由于$H(f) = 2$，@eq:drot-powers的界为$3^4 = 81$和$3^5 = 243$。
2. 对于$\sqrt[3]2$我们有$f = x^3 - 2$、$H(f) = 2$和$c = 12$。对于$\frac{1+\sqrt5}2$我们有$f = x^2 - x - 1$、$H(f) = 1$和$c = 8$。
3. 两个因子在该点处都为零，且它们在该点的首导数均非零。因此每个因子的索引为$\frac12$，根据规则2，乘积的索引为$1$。直接计算：$(x - y)(xy - 2) = x^2y - xy^2 - 2x + 2y$，而$\partial_{(2,0)}$得出$y$，其值为$\sqrt2 \neq 0$，对应权重$\frac22 = 1$。
:::

::: answer chk:drot-small-value
1. 多项式$f$不可约，次数为$n \geq 2$，因此没有有理根。证明指出$q^nf(p/q)$是非零整数，所以$\lvert f(p/q)\rvert \geq q^{-n}$。这是刘维尔证明中的下界。
2. 这里 $q_1^{d_1} = 10^{12}$ 和 $q_1^{(1+\eta)d_1} = 10^{14}$。所以 $12 \leq 4d_2 \leq 14$ 和 $12 \leq 12d_3 \leq 14$。解是 $d_2 = 3$ 和 $d_3 = 1$。
3. 它是$\frac12 - \frac1{12} - \frac13\bigl(\frac{13}{12}\bigr)^2 = \frac{180 - 169}{432} = \frac{11}{432}$。
:::

::: answer chk:drot-lemma
1. 取 $J_1 = (0, 0)$、$J_2 = (1, 0)$ 和 $J_3 = (0, 1)$。行是 $(1, x, x^2 + y)$、$(0, 1, 2x)$ 和 $(0, 0, 1)$，行列式是 $1$。
2. 我们有 $P = (x_1 + 2) + (x_1 + 2)x_2$，所以 $P_0 = P_1 = x_1 + 2$。因此 $l = 1$、$\varphi_1 = x_1 + 2$和 $\psi_1 = 1 + x_2$。
3. 假设1允许$\omega \leq 10^{-2}$。对于$\omega = \frac1{100}$，其上界为$10\,\omega^{1/2} = 1$。
:::

::: answer chk:drot-proof
1. 我们需要$m > 144\log4 = 199.62\ldots$，所以$m = 200$是最佳选择。
2. @prop:drot-index-at-fractions的第一个假设需要$\lvert\alpha - p_h/q_h\rvert < q_h^{-2-\varepsilon}$对每一个$h$成立。一个不是解的分母的整数不会产生这样的分数。
3. 第五步：将第四步得到的$m$个解合并在一起，每个解都必须远超前一个解。
:::

::: answer chk:drot-places
1. 罗思定理是情形$S = T = \emptyset$和$\mu = \nu = 1$。对于分母$10^n$取$S = \emptyset$、$T = \{2, 5\}$、$\mu = 1$和$\nu = 0$。指数为$1 + \varepsilon$。
2. 我们有$e^{-16.3} \approx 8.3\cdot10^{-8}$，而$\lVert(3/2)^{163}\rVert \approx 0.0045$要大得多。
3. 对于$c > 2$。分母为$q$的部分和的误差约为$q^{-c}$，罗特定理需要一个高于$2$的指数。
:::

::: answer chk:drot-beyond
1. 它是$a_{35} = 534$。估计值是$2 + \log534/\log q_{34} = 2.1627\ldots$
2. 对于一个收敛的$\lvert\alpha - p_n/q_n\rvert > 1/((a_{n+1} + 2)q_n^2)$。如果$a_{n+1} \leq (\log q_n)^3$，右边至少为$1/(((\log q_n)^3 + 2)q_n^2)$。所以每一个$k > 3$对所有大的$n$都成立。
3. 它的连分数不会终止：每个$a_{n+1} = \lfloor q_n^{1/10}\rfloor$至少为$1$。
:::

## 练习题

::: solution exr:drot-quadratic
设$f = ax^2 + bx + e \in \mathbb{Z}[x]$为$\alpha$关于$a \geq 1$的原始最小多项式，且设$\alpha'$为另一根。设$p/q$为一个具有$q \geq 1$的分数。

若$\lvert\alpha - p/q\rvert \geq 1$，则$\lvert\alpha - p/q\rvert \geq 1/q^2$。否则$\lvert p/q - \alpha'\rvert < 1 + \lvert\alpha - \alpha'\rvert$。数$q^2f(p/q) = ap^2 + bpq + eq^2$是整数，且它不是$0$，因为$f$无有理根。因此
$$ \frac1{q^2} \leq \Bigl\lvert f\Bigl(\frac pq\Bigr)\Bigr\rvert = a\,\Bigl\lvert\frac pq - \alpha\Bigr\rvert\,\Bigl\lvert\frac pq - \alpha'\Bigr\rvert \leq a\,(1 + \lvert\alpha - \alpha'\rvert)\,\Bigl\lvert\frac pq - \alpha\Bigr\rvert . $$
两种情况下都成立 $\lvert\alpha - p/q\rvert > c/q^2$ 与 $c = \frac1{2a(1 + \lvert\alpha - \alpha'\rvert)}$。

现在设$p/q$满足@eq:drot-roth。则$c/q^2 < q^{-2-\varepsilon}$，所以$q^\varepsilon < 1/c$和$q < c^{-1/\varepsilon}$。对于这些有限个$q$，每一个都有有限个$p$。对$q$的这个界限是有效的。
:::

::: solution exr:drot-index-example
由$u = x - 1$和$v = y - 1$可知，该多项式是单一单项式$u^2v$。因此，在$(1, 1)$处唯一的非零泰勒系数属于$J = (2, 1)$，其索引为$\frac2{d_1} + \frac1{d_2}$。这是$1 + 1 = 2$对于$d = (2, 1)$，$2 + 1 = 3$对于$d = (1, 1)$，以及$\frac23 + \frac13 = 1$对于$d = (3, 3)$。
:::

::: solution exr:drot-three-power
对于$K \geq 0$设$q_K = 2^{3^K}$和$p_K = \sum_{k\leq K}2^{3^K - 3^k}$。则
$$ q_K^{-3} = 2^{-3^{K+1}} < \xi - \frac{p_K}{q_K} = \sum_{k>K}2^{-3^k} < 2\cdot2^{-3^{K+1}} = 2q_K^{-3} . $$

超越数。$\xi$的二进制数字在位置$3^k$处为1，且这些位置之间的距离逐渐增大。因此，该展开式从某一位起不是周期性的，所以$\xi$是无理数。对于$q_K \geq 4$，我们有$2q_K^{-3} \leq q_K^{-5/2}$。因此，有无穷多个不同的分数$p_K/q_K$满足@eq:drot-roth与$\varepsilon = \frac12$。由@thm:drot-roth可知，数$\xi$不是代数数。

*不是李欧维数。* 设$r/s$为一个分式，其中$s \geq 2$。我们证明$\lvert\xi - r/s\rvert \geq \frac1{16s^3}$。设$K \geq 0$为满足$q_K^2 \geq 4s$的最小整数。由于$q_0^2 = 4 < 4s$，我们有$K \geq 1$，且$q_{K-1}^2 < 4s$。因此$q_K = q_{K-1}^3 < (4s)^{3/2} = 8s^{3/2}$。

若$r/s \neq p_K/q_K$，则$\lvert r/s - p_K/q_K\rvert \geq 1/(sq_K)$，且$2q_K^{-3} \leq \frac1{2sq_K}$由$K$的选择得出。所以
$$ \Bigl\lvert\xi - \frac rs\Bigr\rvert \geq \frac1{sq_K} - \frac2{q_K^3} \geq \frac1{2sq_K} > \frac1{16s^{5/2}} . $$
若$r/s = p_K/q_K$，我们利用$p_K$是奇数，因为仅其末项$2^0$为奇数。所以$p_K/q_K$是最简分数，$s \geq q_K$，且$\lvert\xi - r/s\rvert > q_K^{-3} \geq s^{-3}$。

一个黎曼数对于每一个$n$，都存在一个分子为$s \geq 2$、分母为$\lvert\xi - r/s\rvert < s^{-n}$的分数。对于$n = 7$，这将得出$s^4 < 16$，而这对$s \geq 2$是错误的。因此$\xi$不是黎曼数，而黎曼定理并不能说明它是超越数。
:::

::: solution exr:drot-epsilon-zero
对于$\varepsilon = 0$不等式是$\lvert\alpha - p/q\rvert < 1/q^2$。由@prop:cfr-dirichlet可知，每一个无理数都有无穷多个具有这一性质的分数。因此，带有$\varepsilon = 0$的定理对每一个代数无理数$\alpha$都是错误的。
:::

::: solution exr:drot-thue-equation
设 $\beta = \sqrt[4]2$。多项式 $x^4 - 2$对素数 $2$满足艾森斯坦准则，因此 $\beta$是次数为 $4$的代数数。

若$y = 0$，则$x^4 = x$，所以$x = 0$或$x = 1$。现在设$(x, y)$为满足$y \neq 0$的解，并设$q = \lvert y\rvert$和$t = x/y$。

*首先$\lvert x\rvert < 2q$。* 若$\lvert x\rvert \geq 2q$，则$2y^4 \leq \frac18x^4$且$\lvert y\rvert \leq \frac12\lvert x\rvert$。于是$\frac78x^4 \leq \lvert x + y\rvert \leq \frac32\lvert x\rvert$，且$\lvert x\rvert^3 \leq \frac{12}7$。由此得$\lvert x\rvert \leq 1$，与$\lvert x\rvert \geq 2$矛盾。

于是$t$接近$\beta$或$-\beta$。除以$y^4$得$\lvert t^4 - 2\rvert = \lvert x + y\rvert/q^4 < 3/q^3$。我们有$t^4 - 2 = (t^2 + \sqrt2)(t - \beta)(t + \beta)$。第一个因子至少为$\sqrt2$，而$\lvert t - \beta\rvert$和$\lvert t + \beta\rvert$中较大的一个至少为$\beta$。所以较小的一个小于$\frac3{\sqrt2\,\beta\,q^3} < \frac2{q^3}$。因此分数$x/y$和$-x/y$中的一个（写成$p/q$）满足
$$ \Bigl\lvert\beta - \frac pq\Bigr\rvert < \frac2{q^3} \leq \frac1{q^{5/2}} \qquad\text{for } q \geq 4 . $$
由@thm:drot-roth（取$\varepsilon = \frac12$），只有有限多对$(p, q)$满足$q \geq 4$满足这一条件，且每一对只来自有限多个$(x, y)$。对于$q < 4$，有$\lvert x\rvert < 2q$，所以这些解也只有有限多个。

证明没有给出$\lvert y\rvert$的界。在$\lvert x\rvert, \lvert y\rvert \leq 400$的范围内搜索，只找到$(0, 0)$和$(1, 0)$。
:::

::: solution exr:drot-almost-all
Khinchin定理说：设$\psi$是正整数上的单调不增正值函数。则$\lvert\alpha - p/q\rvert < \psi(q)/q$对几乎每个$\alpha$都有无穷多个解，如果$\sum\psi(q)$发散；而如果$\alpha$收敛，则对几乎每个

先取$\psi(q) = \frac1{q\log q}$，其中$q \geq 2$、$\psi(1) = \psi(2)$。它是递减的，且由积分判别法$\sum\psi(q)$发散，因为$\int\frac{dt}{t\log t} = \log\log t$。所以对几乎每个$\alpha$，都有无穷多对$(p, q)$满足$\lvert\alpha - p/q\rvert < 1/(q^2\log q)$。若$\alpha$是无理数，则同一分数只对应有限多对，因为右边趋于$0$。所以有无穷多个分数满足它。

现在取$\psi(q) = \frac1{q(\log q)^{1+\varepsilon}}$，其中$q \geq 2$、$\psi(1) = \psi(2)$。该级数收敛，因为$\int\frac{dt}{t(\log t)^{1+\varepsilon}} = -\frac1{\varepsilon(\log t)^\varepsilon}$在$t \geq 2$上有界。所以对几乎每个$\alpha$，只有有限多个解。对于所有$\varepsilon > 0$的并集，取$\varepsilon = 1, \frac12, \frac13, \dots$：可数个测度为$0$的集合之并，测度为$0$。
:::

::: solution exr:drot-count-one
设$x = (\frac12 - \varepsilon)d \geq 0$。满足$0 \leq i \leq x$的整数$i$是$0, 1, \dots, \lfloor x\rfloor$，所以共有$\lfloor x\rfloor + 1 \leq x + 1$个。我们断言$x + 1 \leq (1 - 2\varepsilon^2)(d + 1)$。差为
$$ (1 - 2\varepsilon^2)(d + 1) - \Bigl(\frac12 - \varepsilon\Bigr)d - 1 = d\Bigl(\frac12 + \varepsilon - 2\varepsilon^2\Bigr) - 2\varepsilon^2 . $$
括号中的式子为$\frac12 + \varepsilon(1 - 2\varepsilon) \geq 0$，且$d \geq 1$。所以差至少为$\frac12 + \varepsilon - 4\varepsilon^2 = \frac12(1 - 2\varepsilon)(1 + 4\varepsilon) \geq 0$。取$1 - u \leq e^{-u}$（其中$u = 2\varepsilon^2$），该数至多为$e^{-2\varepsilon^2}(d + 1)$。

Lean 证明的步骤相同。筛出的集合是小于$\lfloor x\rfloor + 1$的数的子集。

```lean
import Mathlib.Analysis.SpecialFunctions.Exp

example (d : ℕ) (hd : 1 ≤ d) (ε : ℝ) (h0 : 0 ≤ ε) (h1 : ε ≤ 1 / 2) :
    (((Finset.range (d + 1)).filter (fun i : ℕ => (i : ℝ) ≤ (1 / 2 - ε) * d)).card : ℝ)
      ≤ Real.exp (-2 * ε ^ 2) * (d + 1) := by
  have hd' : (1 : ℝ) ≤ d := by exact_mod_cast hd
  have hx : 0 ≤ (1 / 2 - ε) * (d : ℝ) :=
    mul_nonneg (by linarith) (by linarith)
  have hsub : (Finset.range (d + 1)).filter (fun i : ℕ => (i : ℝ) ≤ (1 / 2 - ε) * d)
      ⊆ Finset.range (⌊(1 / 2 - ε) * (d : ℝ)⌋₊ + 1) := by
    intro i hi
    have h := (Finset.mem_filter.mp hi).2
    exact Finset.mem_range.mpr (Nat.lt_succ_of_le (Nat.le_floor h))
  have hcard := Finset.card_le_card hsub
  rw [Finset.card_range] at hcard
  have hcard' : (((Finset.range (d + 1)).filter
      (fun i : ℕ => (i : ℝ) ≤ (1 / 2 - ε) * d)).card : ℝ)
      ≤ (⌊(1 / 2 - ε) * (d : ℝ)⌋₊ : ℝ) + 1 := by exact_mod_cast hcard
  have hfloor := Nat.floor_le hx
  have hexp := Real.add_one_le_exp (-2 * ε ^ 2)
  have hb : 0 ≤ 1 / 2 + ε - 2 * ε ^ 2 := by nlinarith
  have hc : 0 ≤ 1 / 2 + ε - 4 * ε ^ 2 := by nlinarith
  have hkey : (1 / 2 - ε) * (d : ℝ) + 1 ≤ (-2 * ε ^ 2 + 1) * (d + 1) := by
    nlinarith [mul_nonneg hb (sub_nonneg.mpr hd')]
  have hmul := mul_le_mul_of_nonneg_right hexp (by linarith : (0 : ℝ) ≤ (d : ℝ) + 1)
  linarith
```
:::

::: solution exr:drot-chebyshev
设$w(I) = \sum_hi_h/d_h$和$u_h(I) = i_h/d_h - \frac12$，则$w - \frac m2 = \sum_hu_h$。我们估计$\sum_{I\in B}(w(I) - \frac m2)^2$。当$h \neq h'$时，框内$u_hu_{h'}$的和含因子$\sum_{i=0}^{d_h}(\frac i{d_h} - \frac12) = 0$。所以只剩平方项。取$d = d_h$，
$$ \frac1{d+1}\sum_{i=0}^d\Bigl(\frac id - \frac12\Bigr)^2 = \frac{2d + 1}{6d} - \frac14 = \frac{d + 2}{12d} \leq \frac14 . $$
因此$\sum_{I\in B}(w(I) - \frac m2)^2 \leq \frac m4N$。满足$w(I) \leq \frac m2 - \varepsilon m$的每个点对和的贡献至少为$\varepsilon^2m^2$。所以这样的点至多有$\frac{m}{4\varepsilon^2m^2}N = \frac N{4\varepsilon^2m}$个。

这足以证明罗特定理。该引理只在@prop:drot-polynomial中用到，那里方程个数$M$必须至多为$\frac N2$。现在$M \leq \frac{nN}{4\varepsilon^2m}$，若$m \geq \frac n{2\varepsilon^2}$，则它至多为$\frac N2$。这个条件取代了@eq:drot-m。证明的其余部分只用到：取代分数之前，$m$已由$\varepsilon$和$\alpha$固定。当$n$很大时，这个$m$比用$\log(2n)$时的大，所以罗特引理的常数更差。
:::

::: solution exr:drot-expansion
在框上写$P = \sum_Ip_Ix^I$。由@eq:drot-divided-monomial，
$$ \partial_JP(r) = \sum_{I\geq J}p_I\binom IJ\prod_h\Bigl(\frac{p_h}{q_h}\Bigr)^{i_h - j_h} . $$
因为$0 \leq i_h - j_h \leq d_h$，乘以$q_1^{d_1}\cdots q_m^{d_m}$后，每个乘积都成为整数。所以$q_1^{d_1}\cdots q_m^{d_m}\partial_JP(r)$是整数。

对于界，$\lvert r_h\rvert^{i_h-j_h} \leq \max(1, \lvert r_h\rvert)^{d_h}$，且$\lvert p_I\rvert \leq H(P)$。所以$\lvert\partial_JP(r)\rvert$至多为$H(P)\prod_h\max(1, \lvert r_h\rvert)^{d_h}$乘以
$$ \sum_{I\in B}\binom IJ = \prod_{h=1}^m\,\sum_{i=0}^{d_h}\binom i{j_h} = \prod_{h=1}^m\binom{d_h+1}{j_h+1} \leq 2^{d_1+\dots+d_m} . $$
第二个等式是帕斯卡三角形一条对角线上各项之和。不等式成立，因为$\binom{d+1}{j+1} = \binom dj + \binom d{j+1}$是第$d$行中两个不同项之和，而这一行的各项之和为$2^d$。

这比@prop:drot-index-at-fractions的证明中所用的界$2^D\cdot2^DH(P)$更好，但这一差别在那里无关紧要。
:::

::: solution exr:drot-derivative-index
对于$P = x^2 + y$和$d = (2, 2)$，两项的权重分别为$1$和$\frac12$，所以$\operatorname{ind}P = \frac12$。设$J = (1, 0)$。则$\partial_JP = 2x$的指标为$\frac12$，但规则3只给出$\frac12 - \frac12 = 0$。求导消去了权重最小的项$y$。

在一元情形下，设$P = (x - \beta)^kR$，其中$R(\beta) \neq 0$，且$k \geq j$。所以$P = \sum_{i\geq k}a_i(x - \beta)^i$，其中$a_k \neq 0$，且
$$ \partial_jP = \sum_{i\geq k}\binom ija_i(x - \beta)^{i-j} . $$
最低次项的系数是$\binom kja_k$。它不为$0$，因为$k \geq j$，且特征是$0$。所以指标为$\frac{k-j}d = \operatorname{ind}P - \frac jd$。
:::

::: solution exr:drot-wronskian-three
取$J_1 = (0, 0)$、$J_2 = (1, 0)$和$J_3 = (0, 1)$。对于$x$、$y$和$xy$，各行分别是$(x, y, xy)$、$(1, 0, y)$和$(0, 1, x)$，且
$$ \det = x(0\cdot x - y\cdot1) - y(1\cdot x - y\cdot0) + xy(1\cdot1 - 0\cdot0) = -xy - xy + xy = -xy \neq 0 . $$
对于第二个三元组，$(x + y) + (x - y) - 2x = 0$，所以这些多项式在$\mathbb{Q}$上线性相关。由@lem:drot-wronskian证明的第一部分，每个广义朗斯基行列式都是$0$。
:::

::: solution exr:drot-char-p
设$K$的特征为$p$，取$k = 1$、$\varphi_1 = 1$和$\varphi_2 = x^p$。它们在$K$上线性无关。广义朗斯基行列式有$J_1 = 0$和$J_2 \in \{0, 1\}$。当$J_2 = 0$时，两行相同，所以行列式为$0$。当$J_2 = 1$时，第二行是$(0, px^{p-1}) = (0, 0)$，行列式也是$0$。所以所有广义朗斯基行列式都为$0$，尽管这些多项式线性无关。

证明在第一步中断。链条并未从$W_0$增长到$W_1$，而是在$W_p$处再次增长，因为$\partial^{(p)}x^p = 1$。在那里，因子$j'_h + 1 = p$在$K$中是$0$。
:::

::: solution exr:drot-lemma-one
多项式$qx - p$是本原的，因为$\gcd(p, q) = 1$。由高斯引理（@thm:pring-gauss-lemma），它的幂$(qx - p)^k$也是本原的。所以它在$\mathbb{Z}[x]$中整除$P$（@lem:pring-divides-primitive），且$P = (qx - p)^kR$，其中$R \in \mathbb{Z}[x]$，$R \neq 0$。$P$的首项系数是$R$的$q^k$倍。因此$q^k \leq H(P)$。

这是$m = 1$时的罗特引理。设$P$的次数至多为$d_1$，$H(P) \leq q_1^{\omega d_1}$，且在$p_1/q_1$处有$k$阶零点，其中$q_1 > 1$。则$q_1^k \leq q_1^{\omega d_1}$，所以$k \leq \omega d_1$，且指标$k/d_1$至多为$\omega$。

现在设$P = (qx - p)^k$，其中$0 \leq p \leq q$。$x^i$的系数的绝对值为$\binom kiq^ip^{k-i}$。这些系数之和为$(q + p)^k \leq (2q)^k$，所以$H(P) \leq (2q)^k$，而取$i = k$得$H(P) \geq q^k$。
:::

::: solution exr:drot-ten-power
设$n_k = \lfloor2.5^k\rfloor$和$\xi = \sum_{k\geq1}10^{-n_k}$。数$n_k$严格递增，且$n_{k+1} - n_k \to \infty$。$\xi$的十进制数字在第$n_k$位为1，其余位为0，所以它从某一位起不是周期的，故$\xi$是无理数。

设$q = 10^{n_K}$和$p = q\sum_{k\leq K}10^{-n_k}$。则$n_{K+1} > 2.5^{K+1} - 1 \geq 2.5\,n_K - 1$，且
$$ 0 < \xi - \frac pq < 2\cdot10^{-n_{K+1}} < 20\,q^{-5/2} \leq q^{-9/4} \qquad\text{once } q^{1/4} \geq 20 . $$
这些都是无穷多个不同的分数。所以$\xi$由@thm:drot-roth和$\varepsilon = \frac14$是超越数。

以$1.5$代替$2.5$时，误差至少为$10^{-n_{K+1}} \geq 10^{-1.5(n_K+1)} = 10^{-1.5}q^{-1.5}$。当$q$很大时，这大于$q^{-2}$，所以这些分数不满足@eq:drot-roth。但由里杜定理取$T = \{2, 5\}$，如同@cor:drot-lacunary的证明中那样，这个和仍是超越数。
:::

::: solution exr:drot-tower
设$\delta = \varepsilon/4$。由@thm:dcfr-exponent和$\mu(\alpha) = 2$，对所有大的$n$，有$a_{n+1} \leq q_n^\delta$。由于$q_{n-1} \leq q_n$，且$q_n^\delta \geq 1$，
$$ q_{n+1} = a_{n+1}q_n + q_{n-1} \leq (a_{n+1} + 1)q_n \leq 2q_n^{1+\delta} \leq q_n^{1+2\delta} \qquad\text{once } q_n^\delta \geq 2 . $$
设这对所有$n \geq n_0$成立，其中$q_{n_0} > e$。由归纳法，$\log q_n \leq (1 + 2\delta)^{n-n_0}\log q_{n_0}$。因此
$$ \log\log q_n \leq (n - n_0)\log(1 + 2\delta) + \log\log q_{n_0} \leq 2\delta n + \log\log q_{n_0} . $$
因为$2\delta = \frac\varepsilon2$，当$n \geq \frac2\varepsilon\log\log q_{n_0}$时，右边至多为$\varepsilon n$。
:::

::: solution exr:drot-decreasing-degrees
设$0 < \omega < \frac1{100}$，设$p/q$是最简分数，其分母$q \geq 64^{1/\omega}$，并设$p_1/q_1 = p_2/q_2 = p/q$。设$d_1 = d_2 = d$和$P = (x_1 - x_2)^d$。我们来检验@thm:drot-roth-lemma对$m = 2$的假设。

- 假设1是$0 < \omega \leq 10^{-2}$，成立。
- 假设3成立：$q_2^{d_2} = q_1^{d_1}$和$q^\omega \geq 64$。
- 假设4成立：$H(P) = \max_i\binom di \leq 2^d \leq 64^d \leq q^{\omega d}$。

假设2不成立，因为$d_2 = d_1 > \omega d_1$。取$u = x_1 - \frac pq$和$v = x_2 - \frac pq$，有$P = (u - v)^d$。每一项$u^iv^{d-i}$的权重为$\frac id + \frac{d-i}d = 1$。所以$P$在$(\frac pq, \frac pq)$处的指标为$1$。但引理的结论应为$\operatorname{ind}P \leq 10\sqrt\omega < 1$。所以没有假设2时，引理不成立。
:::

::: hint exr:drot-window
对于两个解$q < q'$，用@lem:dsie-gap，取$\tau = 2 + \varepsilon$。
:::

::: solution exr:drot-window
一扇窗户。设$Q \geq 4^{1/\varepsilon}$，设$p/q \neq p'/q'$为两个最简形式的解，满足$Q \leq q \leq q'$。由@lem:dsie-gap与$\tau = 2 + \varepsilon$，
$$ q' > \tfrac12q^{1+\varepsilon} \geq q^{1+\varepsilon/2} , $$
因为$q^{\varepsilon/2} \geq Q^{\varepsilon/2} \geq 2$。所以不同的解有不同的分母。设$q^{(1)} < \dots < q^{(s)}$是$[Q, Q^k]$中的分母，且$s \geq 1$。于是$q^{(s)} \geq Q^{(1+\varepsilon/2)^{s-1}}$，而由$q^{(s)} \leq Q^k$得到$(1 + \frac\varepsilon2)^{s-1} \leq k$。因此$s \leq 1 + \log k/\log(1 + \frac\varepsilon2)$。

*窗口的个数。* 设$\alpha$为一个$n$次代数整数，并取第8.7节中的选择1至3。设$B$为满足$B^\eta \geq C_1$和$B^\omega \geq c^2$的最小整数。我们考虑最简形式下满足$q \geq B$的解。如果有这样的解，设$p_1/q_1$为分母最小的一个。如果选择了$p_h/q_h$，并且存在满足$q > q_h^{2/\omega}$的解，设$p_{h+1}/q_{h+1}$为其中分母最小的一个。

这个过程在某个 $p_s/q_s$ 处停止，且满足 $s \leq m - 1$。若不然，则得到 $p_1/q_1, \dots, p_m/q_m$，如第4步和第5步所示，结合第6步的次数，@thm:drot-roth 的证明会导致矛盾。现在设 $p/q$ 为任意最简形式的解，且满足 $q \geq B$。则有 $q \geq q_1$。设 $h$ 为满足 $q_h \leq q$ 的最大下标。若 $q > q_h^{2/\omega}$，则 $p_{h+1}/q_{h+1}$ 存在且 $q_{h+1} \leq q$，这与 $h$ 的选取相矛盾。因此 $q$ 位于窗口 $[q_h, q_h^{2/\omega}]$ 内，且至多有 $m - 1$ 个窗口。

*综合起来。* 如果还满足$B \geq 4^{1/\varepsilon}$，那么满足$q \geq B$的解的个数至多为
$$ (m - 1)\Bigl(1 + \frac{\log(2/\omega)}{\log(1 + \varepsilon/2)}\Bigr) . $$
这里的所有数都可以由$\varepsilon$和$f$算出，并且$q < B$只有有限个，每个$p$至多有两个。这就证明了代数整数的@thm:drot-davenport-roth。我们还不知道窗口在哪里。
:::

::: solution exr:drot-cube-root-compute
从$f_0 = x^3 - 2$开始。每一步中，$a$是大于$1$的根的整数部分，下一个多项式是$-x^3f(a + 1/x)$。对于首项系数为正、且有一个大于$1$的实根的三次多项式，$a$是最后一个满足$f(a) < 0$的整数。

- $f_0(1) = -1$和$f_0(2) = 6$，所以$a_0 = 1$。由$f_0(1 + y) = y^3 + 3y^2 + 3y - 1$得$f_1 = x^3 - 3x^2 - 3x - 1$。
- $f_1(3) = -10$和$f_1(4) = 3$，所以$a_1 = 3$。由$f_1(3 + y) = y^3 + 6y^2 + 6y - 10$得$f_2 = 10x^3 - 6x^2 - 6x - 1$。
- $f_2(1) = -3$和$f_2(2) = 43$，所以$a_2 = 1$。由$f_2(1 + y) = 10y^3 + 24y^2 + 12y - 3$得$f_3 = 3x^3 - 12x^2 - 24x - 10$。

下一步有$f_3(5) = -55$和$f_3(6) = 62$，所以$a_3 = 5$。程序给出$40$个商
$$ \begin{aligned} [1;\ &3, 1, 5, 1, 1, 4, 1, 1, 8, 1, 14, 1, 10, 2, 1, 4, 12, 2, 3, 2, \\ &1, 3, 4, 1, 1, 2, 14, 3, 12, 1, 15, 3, 1, 4, 534, 1, 1, 5, 1, \dots] . \end{aligned} $$

由@thm:dcfr-exponent可知，当$a_{n+1}$很大时，$p_n/q_n$的指数接近$2 + \log a_{n+1}/\log q_n$。对于$q_2 = 4$和$a_3 = 5$，这是$3.16$，而真正的指数是$3.33$。对于$q_{12} = 76504$和$a_{13} = 10$，它是$2.2047\ldots$，而真正的指数是$2.2155\ldots$；对于$q_{34}$和$a_{35} = 534$，两者都以$2.1627$开头。在这个范围内，$\log a_{n+1}/\log q_n$只在$n = 2$、$5$、$8$和$10$处大于$0.3$。因此，随着$q_n$增大，大商越来越少，正如罗特定理所说的极限。
:::
