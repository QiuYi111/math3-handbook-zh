---
title: 一般公式
---

第三章陈述了柯西定理对循环的情形（@thm:cint-general），并将证明留待本章完成。下面的证明出自狄克森[@dixon1971]。它仅使用了盘上的公式、莫雷拉定理和利奥维尔定理，并且同时证明了循环的积分公式。

## 陈述

回顾@eq:cint-cycle可知，循环$\Gamma$是闭的分段光滑曲线的形式和，积分和指标按各条曲线相加。定理的条件是：$\Gamma$不绕$U$外的任何点。@fig:cif-cycle画出了在一个有两个洞的区域中的循环。

::: figure fig:cif-cycle {fig=n5-cif-cycle width=0.55}
区域$U$是圆盘$|z| < 2.5$（虚线）去掉两个半径为$0.3$的闭圆盘，这两个小圆盘画成灰色。循环$\Gamma = C(0, 2) - C(-1, 0.6) - C(1, 0.6)$沿大圆逆时针走，沿两个小圆顺时针走。它在阴影集上的指标为$1$，在两个小圆内部且在大圆外部处指标为$0$，因此在$U$外的每一点处指标为$0$。
:::

::: theorem thm:cif-general-formula (柯西定理及循环的柯西公式) {lean="none: Mathlib has no cycles and no winding numbers in the plane, and no homology form of the formula of Cauchy"}
设$U$为开集，$\Gamma$是$U$中的循环，且对每个$a \notin U$有$n(\Gamma, a) = 0$。则对每个在$U$上全纯的$f$，
$$ n(\Gamma, z) f(z) = \frac{1}{2\pi i} \oint_\Gamma \frac{f(\zeta)}{\zeta - z} \, d\zeta \quad (z \in U \setminus \Gamma^*), \qquad \oint_\Gamma f(\zeta) \, d\zeta = 0 . $$ {#eq:cif-general}
:::

取@fig:cif-cycle中的循环和阴影区域中的一点$z$。公式表明，$f(z)$等于沿大圆的积分减去沿两个小圆的积分，其中两个小圆各自带权$1/(\zeta - z)$。对于圆盘中的圆$C(a, r)$，它仍然等于@thm:cif-integral-formula。

## 狄克森的证明

证明需要一个二元函数。设$f$在$U$上全纯，在$U \times U$上定义$g$为
$$ g(\zeta, z) = \frac{f(\zeta) - f(z)}{\zeta - z} \quad (\zeta \neq z), \qquad g(z, z) = f'(z) . $$

::: lemma lem:cif-difference-quotient (差商是连续的) {lean="none: this library has only that the quotient is holomorphic in one variable, not that it is continuous in both"}
函数$g$在$U \times U$上连续。对于每个固定的$\zeta \in U$，函数$z \mapsto g(\zeta, z)$在$U$上全纯。
:::

::: proof
在对角线 $\zeta = z$ 之外，函数 $g$ 是两个连续函数的商。设 $z_0 \in U$ 且 $D(z_0, \delta) \subseteq U$。对此圆盘内的$\zeta, z$，线段$[z, \zeta]$也在此圆盘内，且$f$是$f'$在该圆盘上的原函数。因此，对$\zeta \neq z$，
$$ g(\zeta, z) = \frac{1}{\zeta - z} \int_{[z, \zeta]} f'(w) \, dw = \int_0^1 f'\big(z + t(\zeta - z)\big) \, dt , $$
并且当$\zeta = z$时右边也等于$f'(z)$。由@cor:cif-smooth知$f'$连续，且它在以$z_0$为圆心的较小闭圆盘上一致连续。因此当$(\zeta, z) \to (z_0, z_0)$时，积分趋于$f'(z_0)$。对固定的$\zeta$，函数$z \mapsto g(\zeta, z)$在$U \setminus \{\zeta\}$上全纯，且在$\zeta$处连续，所以由有一个例外点的古尔萨定理（@thm:cint-goursat）和@thm:cif-morera知，它在$U$上全纯。
:::

::: proof
（证明@thm:cif-general-formula）对$z \in U$，定义
$$ h(z) = \frac{1}{2\pi i} \oint_\Gamma g(\zeta, z) \, d\zeta . $$
对于$z \in U \setminus \Gamma^*$的指数定义给出
$$ h(z) = \frac{1}{2\pi i} \oint_\Gamma \frac{f(\zeta)}{\zeta - z} \, d\zeta - n(\Gamma, z) f(z) , $$ {#eq:cif-dixon-h}
所以公式@eq:cif-general说明$h = 0$在$U \setminus \Gamma^*$上成立。我们证明$h$是某个有界在整个复平面的函数的限制，该函数在无穷远处趋于$0$。

第一步：$h$在$U$上是全纯的。将$\Gamma$中的每条曲线分割成光滑线段$\gamma \colon [\alpha, \beta] \to U$。在每一条线段上，被积函数$g(\gamma(t), z) \gamma'(t)$关于$(t, z)$连续，关于$z$全纯，这由@lem:cif-difference-quotient可得。因此，@prop:cif-integral-holomorphic可应用于每条线段，且$h$在$U$上是全纯的。

步骤2：推广。令$V = \{ z \in \mathbb{C} \setminus \Gamma^* : n(\Gamma, z) = 0 \}$。它是开集，因为绕数在开集$\mathbb{C} \setminus \Gamma^*$的各个连通分支上保持不变（@thm:cint-index-integer）。根据假设，$V$包含$U$之外的所有点，因此$U \cup V = \mathbb{C}$。在$V$上定义
$$ h_1(z) = \frac{1}{2\pi i} \oint_\Gamma \frac{f(\zeta)}{\zeta - z} \, d\zeta . $$
由@prop:cif-integral-holomorphic再次可知，它在$V$上全纯。在$U \cap V$上绕数为$0$，因此由@eq:cif-dixon-h可得在该处$h = h_1$。所以，在$U$上等于$h$、在$V$上等于$h_1$的函数$\varphi$是良定义的，并且是整函数。

步骤3：$\varphi$等于$0$。集合$V$包含$\mathbb{C} \setminus \Gamma^*$的无界连通分支，因此它包含所有满足$|z| > \rho$的$z$，其中$\rho$取某个正数。对于这样的$z$，长度估计给出
$$ |\varphi(z)| = |h_1(z)| \le \frac{L(\Gamma) \max_{\Gamma^*} |f|}{2\pi \, \operatorname{dist}(z, \Gamma^*)} \to 0 \quad (|z| \to \infty) , $$
其中$L(\Gamma)$是$\Gamma$中各条曲线长度之和。因此，$\varphi$在大圆盘之外有界，并且由连续性，在该闭圆盘上也有界。由@thm:cif-liouville知，$\varphi$是常数，且它在无穷远处的极限为$0$。因此，在$U$上$h = 0$，公式成立。

对于该定理，固定一点$z \in U \setminus \Gamma^*$；这样的点存在，因为$U$是开集，且迹$\Gamma^*$不包含任何圆盘。将公式应用于$F(\zeta) = (\zeta - z) f(\zeta)$，它在$z$处为零：
$$ 0 = n(\Gamma, z) F(z) = \frac{1}{2\pi i} \oint_\Gamma \frac{F(\zeta)}{\zeta - z} \, d\zeta = \frac{1}{2\pi i} \oint_\Gamma f(\zeta) \, d\zeta . $$
:::

该证明只用到绕数的两个性质：它是整数，在连通分支上保持不变，且在无界分支上为$0$。证明不需要同伦，也不需要区域的拓扑结构，只需要绕数满足的条件。

## 两个特例

如果$U$中的每条闭曲线$\gamma$都是零同伦的，那么由@thm:cint-homotopy可得，对任意$a \notin U$都有$n(\gamma, a) = 0$，且该公式对$U$中的每条闭曲线都成立。对于圆环$A = \{ r < |z - c| < R \}$和$r < \rho_1 < \rho_2 < R$，闭链$C(c, \rho_2) - C(c, \rho_1)$满足这一条件，正如@sec:cint-general所证明的那样。因此，对于$\rho_1 < |z - c| < \rho_2$，
$$ f(z) = \frac{1}{2\pi i} \oint_{C(c, \rho_2)} \frac{f(\zeta)}{\zeta - z} \, d\zeta - \frac{1}{2\pi i} \oint_{C(c, \rho_1)} \frac{f(\zeta)}{\zeta - z} \, d\zeta . $$ {#eq:cif-annulus}
第五章参照@thm:cif-analytic的方法，将两个积分分别展开为$z - c$和$1/(z - c)$的幂级数，并求出$f$的洛朗级数。

::: check chk:cif-general
1. 在@fig:cif-cycle所示的区域内，令$\Gamma' = C(0, 2) - C(-1, 0.6)$。对每个$a \notin U$，是否成立$n(\Gamma', a) = 0$？在@eq:cif-general中，对于$f(z) = 1/(z - 1)$，哪里出了问题？
2. 设$f$在$\mathbb{C} \setminus \{0\}$上全纯。证明由@thm:cif-general-formula可得$\oint_{C(0, 1)} f = \oint_{C(0, 5)} f$。
3. 在@thm:cif-general-formula的证明中，条件$n(\Gamma, a) = 0$（对所有$a \notin U$成立）用在了哪里？
:::
