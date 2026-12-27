---
title: 练习
---

::: exercise exr:hpri-limacon {level=1}
设$c(t) = (\cos t + 2 \cos 2t, \ \sin t + 2 \sin 2t)$，一条周期为$2\pi$的曲线。证明$c$是正则的，求其转向数，并求出它经过两次的点。
:::

::: exercise exr:hpri-one-double-point {level=1}
一条平面内的正则闭合曲线经过某一点两次，且在该点处有两条不同的切线，其余各点最多经过一次。证明其转向数为$0$、$2$或$-2$，且这三个数值均会出现。利用关于简单闭合曲线的G3定理：切线总共转过$2\pi$或$-2\pi$，其中拐点以其外角计，外角介于$-\pi$和$\pi$之间。
:::

::: exercise exr:hpri-det-ample {level=1}
设$M$和$N$为曲面。

1. 描述关系 $\det L \neq 0$在坐标下的切片。该关系是充分的吗？
2. 这个关系$L \neq 0$是丰富的吗？
3. @thm:hpri-ample对从闭曲面到$\mathbb{R}^2$的映射部分2说了什么？给出球面$S^2$的解。
:::

::: exercise exr:hpri-half-circle {level=1}
设$B = \{e^{i\theta} : |\theta| \leq \pi/2\}$为一个半圆。

1. 一个循环沿$B$从$-i$到$i$再返回，以恒定速度运行。求其平均值。
2. 找出在$B$中循环的点的平均值。
:::

::: exercise exr:hpri-eight-disc {level=2}
设$\overline{D} \subset \mathbb{R}^2$为闭单位圆盘，设$f \colon \overline{D} \to \mathbb{R}^2$为$\overline{D}$邻域内浸入的限制。设$c(s) = f(e^{2\pi i s})$。

1. 证明$c$是正则的，且$\operatorname{tn}(c) = 1$或$\operatorname{tn}(c) = -1$成立。因此，八字形不是浸入盘的边界。
2. 设$p$是不在$c$上的一个点。证明$c$围绕$p$的环绕数等于$f^{-1}(p)$中具有相同符号的点的个数，或是这个个数的相反数，且所有$p$具有相同的符号。
3. 证明$c(\theta) = (\cos \theta, \sin 3\theta)$的转向数为$1$，且它不是某个浸入盘的边界。
:::

::: exercise exr:hpri-rank-ample {level=2}
1. 设$S \subset \mathbb{R}^n$是有限多个仿射子空间的并，这些子空间的余维数至少为$2$。证明$\mathbb{R}^n \setminus S$是连通的，且其凸包是$\mathbb{R}^n$。
2. 设$1 \leq r \leq \min(m, n)$。证明从$M$到$N$的映射之间的关系$\operatorname{rank} L \geq r$是开关系，并且当且仅当$r < n$时，该关系是丰富的。
:::

::: exercise exr:hpri-genus-two {level=2}
1. 设$\Sigma$为一个闭定向曲面，其亏格为$2$，且设$q \in \Sigma$。由@ex:hpri-torus-point的浸入构造$\Sigma \setminus \{q\}$在平面上的浸入。
2. 证明开莫比乌斯带不能浸入平面。形式上的哪一个假设失效了？
:::

::: exercise exr:hpri-loop-plane {level=2}
设$\Omega \subseteq \mathbb{R}^2$为开且连通的区域，$b \in \Omega$，$g \in \operatorname{conv} \Omega$。按下述方法，在不改变速度、只用一个回路的情况下，证明此时@lem:hpri-loop成立。在$\Omega$中从$b$出发的闭合多边形经过有限个点$q_1, \dots, q_r$。回路用很短的时间$\varepsilon$沿多边形运动，并在每个$q_i$处*等待*一段时间$\tau_i$。

1. 选择$q_i$，并由$\tau_i$和$\varepsilon$计算平均值。
2. 证明$\varepsilon$和$\tau_i$可以选取使得均值为$g$。
3. 让曲线变得平滑，但不改变其平均值。
4. 证明中哪里用到了$\Omega$是连通的？哪里用到了它是开的？
:::

::: exercise exr:hpri-torus-curves {level=2}
设$T = \mathbb{R}^2 / \mathbb{Z}^2$。由$\mathbb{R}^2$的坐标可知，丛$TT$是平凡的。

1. 证明形式浸入$S^1 \to T$的同伦类与$\mathbb{Z}^2 \times \mathbb{Z}$的元素一一对应。
2. 推出浸入$S^1 \to T$在正则同伦下的分类。
3. 给出两个在$T$中作为回路同伦、但不正则同伦的浸入。找出类$(a, b, k)$中满足$k \neq 0$和$(a, b) = (0, 0)$的一个浸入，以及满足$k = 0$和$(a, b) \neq (0, 0)$的一个浸入。
:::

::: exercise exr:hpri-diffeo-turning {level=2}
设$\psi \colon \mathbb{R}^2 \to \mathbb{R}^2$为微分同胚，$c$为正则闭曲线。证明：当$\det d\psi > 0$时$\operatorname{tn}(\psi \circ c) = \operatorname{tn}(c)$，当$\det d\psi < 0$时$\operatorname{tn}(\psi \circ c) = -\operatorname{tn}(c)$。

*提示。* 首先证明$\psi_t(x) = \bigl( \psi(tx) - \psi(\mathbf{0}) \bigr)/t$可以光滑地延拓到$t = 0$。
:::

::: exercise exr:hpri-frames {level=2 compute=true}
@prop:hpri-explicit中满足$|t| \leq 3/2$的映射$F_{t,1}$是翻转的核心部分。$F_{t,1}$的一个*三重点*是空间中同时为球面上三个或更多点的像的点。

1. 设$F_{t,1} = E \circ C \circ G_{t,1}$。证明：$F_{t,1}$的三重点（两极的像除外）与$G_{t,1}$的三重点一一对应。证明$-t$有三重点恰有$t$个。
2. 证明当$t = 0$时，$(w, z)$空间的原点是圆柱面上四个点的像。
3. 编写程序，用牛顿法从多个初始点出发求$G_{t,1}$的三重点。对$100$的取值$t = 0.015 \, i$运行程序，其中$i = 1, \dots, 100$；再对$t = 0$运行。你找到多少个点？程序证明了什么，又没能证明什么？
:::

::: exercise exr:hpri-lean-loop {level=2 lean=true}
设$g \in \mathbb{R}^3$。在 Lean 中证明：存在一条光滑闭曲线，其平均值为$g$，且整条曲线位于第三坐标轴的补集中。（这里不加起点条件，相当于@ex:hpri-line-complement。）

```lean
import Mathlib.Analysis.SpecialFunctions.Integrals.Basic
import Mathlib.Analysis.SpecialFunctions.Trigonometric.Deriv

open Real

example (g : ℝ × ℝ × ℝ) : ∃ γ : ℝ → ℝ × ℝ × ℝ,
    ContDiff ℝ ⊤ γ ∧ (∀ s, γ (s + 1) = γ s) ∧
    (∀ s, (γ s).1 ≠ 0 ∨ (γ s).2.1 ≠ 0) ∧
    ∫ s in (0 : ℝ)..1, (γ s).1 = g.1 ∧
    ∫ s in (0 : ℝ)..1, (γ s).2.1 = g.2.1 ∧
    ∫ s in (0 : ℝ)..1, (γ s).2.2 = g.2.2 := by
  sorry
```
:::

::: exercise exr:hpri-space-classes {level=3}
1. 用@thm:hpri-smale-hirsch证明：对每个$n \geq 3$，所有浸入$S^1 \to \mathbb{R}^n$都正则同伦。
2. 设$N$是可平行化的$n \geq 3$维流形。证明：两个浸入$S^1 \to N$正则同伦，当且仅当它们作为回路同伦（基点可以移动）。再证明：$N$中的每条回路都同伦于某个浸入。
3. $S^1$的浸入在$S^3$、$SO(3)$和$S^1 \times \mathbb{R}^2$中各有多少个同伦类？
:::

::: exercise exr:hpri-sphere-two-classes {level=3}
$S^2$上的两条正则闭曲线正则同伦，当且仅当它们的@ex:hpri-sphere-curves有相同的符号$\varepsilon$。按以下步骤证明。设$\psi(z) = \bigl( 2z, |z|^2 - 1 \bigr) / (|z|^2 + 1)$为从北极出发的球极投影的逆映射。

1. 证明$\psi(1/z)$是$\psi(z)$经球面旋转后的像。由此可知，对$\mathbb{C} \setminus \{0\}$中的正则闭曲线$c$，曲线$\psi \circ c$与$\psi \circ (1/c)$在球面上正则同伦。
2. 证明$\operatorname{tn}(1/c) = \operatorname{tn}(c) - 2w$，其中$w$为$c$绕$0$的绕数。
3. 设$|k| \geq 2$。求一条转向数为$k$、绕$0$的绕数为$1$的曲线，以及一条转向数为$k$、绕数为$-1$的曲线。
4. 完成证明。对于经过北极的曲线，你该怎么做？
:::

::: exercise exr:hpri-twice-dimension {level=3}
设$M$为一个无边界的$m \geq 1$维流形，可能是紧致的，也可能不是紧致的。设$f \colon M \to \mathbb{R}^{2m}$为光滑函数，设$\delta \colon M \to (0, \infty)$为连续函数。

1. 设$M$为紧集。第二章的哪个结论给出了接近$f$的浸入？其中“接近”在什么距离意义下？
2. 证明$M$在$\mathbb{R}^{2m}$中有某个浸入$g_0$。取$M \subseteq \mathbb{R}^K$，并把线性映射$\mathbb{R}^K \to \mathbb{R}^{2m}$限制到$M$上。
3. 由@thm:hpri-ample可推得存在一个浸入$g$，满足$|g - f| < \delta$。
4. 设$f \colon S^1 \to \mathbb{C}$为光滑映射，$k$为整数，且$\varepsilon > 0$。证明存在一条正则闭曲线$c$，满足$|c - f| < \varepsilon$和$\operatorname{tn}(c) = k$。若$f$是另一条转向数不同的正则曲线，这为什么不与第1部分矛盾？
:::

::: exercise exr:hpri-corrugation-constant {level=3}
在@prop:hpri-corrugation的情形下，设$\chi = 1$，且假设对所有$q \in K$和所有$s$，都有$|\gamma_q(s)| \leq \ell$。

1. 证明对所有$u$成立$|\Gamma(q, u)| \leq \frac{1}{2} \int_0^1 |\gamma_q(s) - \partial_jf(q)| \, ds$。
2. 推导出 $|f_N(q) - f(q)| \leq \frac{1}{2N} \sqrt{\ell^2 - |\partial_jf(q)|^2}$。
3. 用$\mathbb{R}$中的光滑闭合曲线序列证明，第2部分中的数$\frac{1}{2}$不能被更小的数替代。
4. 在@ex:hpri-long-curve中对$\ell = 6\pi$的圆应用第2部分，并与表格比较。对哪些$N$，曲线$c_N$一定与圆相距不超过$0.01$？
:::

::: exercise exr:hpri-stable-range {level=3}
设$M$为无边界流形，维数为$m \geq 1$，且$n \geq 2m + 1$。不用Smale–Hirsch定理，证明任意两个浸入$f_0, f_1 \colon M \to \mathbb{R}^n$都正则同伦。特别地，这对$M = S^m$成立；而取$m = 1$、$n = 3$又得到@prop:hpri-space-curves的另一个证明。

*提示。* 取$M \subseteq \mathbb{R}^K$，考察$f_t(x) = (1 - t)f_0(x) + tf_1(x) + t(1 - t)Bx$，其中$B \colon \mathbb{R}^K \to \mathbb{R}^n$为线性映射。再用$m = 1$证明$2m + 1$不能换成$2m$。
:::

::: exercise exr:hpri-boy {level=4 source=francismorin1980}
Boy在1903年发现了射影平面$\mathbb{RP}^2 = S^2/\{\pm 1\}$到$\mathbb{R}^3$的一个浸入[@boy1903]。

1. 对$x \in S^2$和$v \in T_xS^2$，设$A_x(v) = x \times v$。证明$A$给出$\mathbb{RP}^2$到$\mathbb{R}^3$的一个形式浸入。由此推出$\mathbb{RP}^2$在$\mathbb{R}^3$中有一个浸入$b$。
2. 设$g \colon S^2 \to \mathbb{R}^3$为投影$S^2 \to \mathbb{RP}^2$与映射$b$的复合。设$H_t$为从包含映射$\iota$到$g$的正则同伦。由$H_t$构造一个球面翻转，使其在中间时刻具有$g$。
3. 设$\nu$是$g$关于@eq:hpri-normal的单位法向量。证明$\nu(-x) = -\nu(x)$。再证明当$|\varepsilon|$很小时，映射$g_\varepsilon = g + \varepsilon \nu$是浸入，且满足$g_\varepsilon(-x) = g_{-\varepsilon}(x)$。描述当$\varepsilon$由正变负时，$g_\varepsilon$的两片曲面怎样变化。
4. @prop:hpri-explicit的翻转也同样具有对称的中间时刻。把它与第2部分中的对称作比较。
:::

## 谈一谈

- 一位朋友说：“平面上的圆不能翻里朝外。用平面截球得到圆，所以空间中的球也不能翻里朝外。”这个论证错在哪里？浸入的球被平面所截时是什么样子？
- 把一根细绳在桌面上闭合成长环。绳子的哪些移动是正则同伦？摩擦力或急弯会怎样改变规则？试着把桌上的“8”字形变成圆，然后再把绳子的一部分提起离开桌面。
- 在你自己的专业中，有哪些条件已有大家都看得见的形式解，真正的解却很难找到？小波在那里会有帮助吗？

*项目。* 拍一部@sec:hpri-computing的翻转影片：画出@exr:hpri-frames的$100$帧，或打印其中若干阶段。找出一个着色规则，使三重点和四重点清楚可见。然后把你的影片与别处翻转过程的前半段比较，列出双曲线条数发生变化的帧。
