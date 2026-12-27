---
title: 答案与解法
---

## 自我检测

::: answer chk:dsub-opening
1. 当$z = 0$时，乘积为$(x^2 - 2y^2)(x + \sqrt2\,y)$。在$(577, -408)$处，有$x^2 - 2y^2 = 1$，所以乘积为$577 - 408\sqrt2 = 1/(577 + 408\sqrt2) = 0.000867$。由于$577 + 408\sqrt2 = 1153.999\ldots$，这与$1/1154$在前三位数字上一致。
2. 点$x = 1$满足$\lvert x/10\rvert = 0.1 < 1 = \lvert x\rvert^{-\delta}$，但不在$0$中。解只有有限多个，但它们并不全落在真子空间内。
3. 所用的步骤中，$\alpha$是无理数，这里可应用参数为$\varepsilon = \frac\delta2$的罗特定理。数$\alpha = -a/b$是代数数，因为它的系数都是代数数。
:::

::: answer chk:dsub-approximation
1. 整数$p_i$是最接近$q\alpha_i$的整数，因此$q$决定了这些整数。由于$\alpha_i$是无理数，最接近的整数是唯一的。
2. 这些数$1, \sqrt2, \sqrt8$线性相关，因为$\sqrt8 = 2\sqrt2$。所有点$q = k(2, -1)$都满足$q \cdot \alpha = 0$，所以有无穷多个$q$满足@eq:dsub-linear-form。
3. 两种说法都表明：$q^{1+\delta}\lVert q\alpha_1\rVert < 1$只有有限多个解$q \neq 0$。这就是罗特定理。
:::

::: answer chk:dsub-parametric
1. 矩阵的行向量为$(1, 0, 0)$、$(\sqrt2, -1, 0)$、$(\sqrt3, 0, -1)$，行列式为$1$。因此对所有$Q$，体积都是$2^3/1 = 8$。
2. 值$L_i(x) \neq 0$是$K$中的一个元素，其分母有界，且所有共轭的绝对值至多为$B\lvert x\rvert$。由刘维尔不等式，当$\lvert x\rvert$充分大时有$\lvert L_i(x)\rvert \geq \lvert x\rvert^{-d}$，因此$a_i \geq -d$。
3. 常数 $C_2/4$。这里 $C_2 = 4^2 \cdot 2/V_2 = 32/\pi$，所以 $C_2/4 = 8/\pi = 2.546\ldots$。
:::

::: answer chk:dsub-index
1. 这里$\beta = 1$，且$T_i(J) = j_{1i}/8 - \frac12$。条件$\lvert T_1(J)\rvert > \frac14$等价于$j_{11} \in \{0, 1, 7, 8\}$，而由$T_2$得到同样的$J$，因为$j_{12} = 8 - j_{11}$。因此坏的$J$为$(0, 8)$、$(1, 7)$、$(7, 1)$和$(8, 0)$。
2. 由于$Q_1 \leq Q_h$，我们有$\prod_hQ_h^{-\delta r_h/2} \leq Q_1^{-\delta\sum r_h/2}$。
3. 变量$y_{hk}$都属于全部$n - 1$个向量$v_{hk}$。界$\lvert u_{hik}\rvert \leq Q_h^{-\delta}$需要$\lambda_k(Q_h) \leq Q_h^{-\delta}$对每个$k \leq n - 1$都成立。
:::

::: answer chk:dsub-heights
1. $(1, 2, 0) \times (0, 1, 2) = (4, -2, 1)$是本原的，所以其高度为$\sqrt{21}$。
2. 由于$\sum c_i = 0$，存在某个$c_i \geq 0 \geq -\eta/2$。
3. 对所有$j \leq n - 1$，都有界$\lvert L_i(v_j)\rvert \leq \lambda_jQ^{c_i} \leq Q^{c_i-\delta}$。
:::

::: answer chk:dsub-roth-lemma
1. $H = 9$和$a = 3$。于是$g_1 = \gcd(9, 4) = 1$和$g_2 = \gcd(9, 6) = 3$。因为$H^{1/2} = 3$，所以$b = 1$（取自$q = 9$）和$b = 2$（取自$q = 3$）都是好的。
2. $P$的所有项都可能含有$X_D$。那么在$X_D = 0$处$P = 0$，而$G$将等于$0$。
3. 假设4不成立：$X_{1a}^{r_1}$的系数是$N_{1a}^{r_1}$，因此$H(P) \geq H_1^{r_1}$。在第1步的坐标中，有$P = y_1^{r_1}$，指标$r_1/r_1 = 1$。
:::

::: answer chk:dsub-three
1. $\sum c''_i = \sum c_i + \frac\delta2 - \frac\delta2 = 0$。$\Pi_{c''}(Q)$的界为：当$i \neq k$时是$Q^{\delta/6}Q^{c_i}$，当$R = Q^{\delta/2}$时是$Q^{\delta/6}Q^{c_k}/R$。这些界是$K'$的界的$Q^{\delta/6}$倍。
2. 点$x$满足两个独立的线性方程$w_1 \cdot x = w_2 \cdot x = 0$，它们在$\mathbb{Q}^3$中的解构成一条直线。
3. @lem:dsub-vanishing用$Q_1$的幂来界定系数，而这需要对所有$h$都有$Q_1 \leq Q_h$。
:::

::: answer chk:dsub-general
1. 这些集合为$\{1, 2\}$、$\{1, 3\}$、$\{1, 4\}$、$\{2, 3\}$、$\{2, 4\}$、$\{3, 4\}$，其中$c_I = c_i + c_j$。每个$c_i$都出现三次，所以总和为$3\sum c_i = 0$。
2. 这样的$I$有$p$个元素，且它不等于$\{q + 1, \dots, n\}$，所以它含有某个$i \leq q$。于是$v_I\wedge v_1\wedge\dots\wedge v_q$含有$v_i$两次，因而是$0$。
3. 在$\infty$处最大值为$6$，在$2$处为$\max(\frac14, \frac12) = \frac12$，在$3$处为$1$，而在所有其他位处为$1$。因此$H(x) = 3$。
:::

::: answer chk:dsub-uses
1. $N(5, 4, 3) = 125 + 128 + 108 - 360 = 1$.
2. 数$e$整除$d = 5$，且$e \leq 2$。因此$e = 1$。
3. $\xi = \frac14 + \frac1{16} + \dots = \frac13$。它是有理数，而该命题假设$\xi$是无理数。
:::

## 练习题

::: solution exr:dsub-one
当$x \neq 0$时，有$\lvert x\rvert^{-\delta} \leq 1$，所以$\lvert\alpha\rvert\lvert x\rvert < 1$和$\lvert x\rvert < 1/\lvert\alpha\rvert$。这些是有限多个整数。取$\alpha = \frac1{10}$时，整数$x = 1$是一个解，且它不在$0$中。
:::

::: solution exr:dsub-plane-y
这里$L_1 = 7 + 4\sqrt3$和$L_2 = L_3 = 7 - 4\sqrt3$。由于$49 - 48 = 1$，乘积为$7 - 4\sqrt3 = 0.071796\ldots$，并且有$7 \cdot 0.071796\ldots = 0.50257\ldots < 1$。
:::

::: solution exr:dsub-height-x2y
本原的范数形式是$(1, -2, 0)$，因此由@eq:dsub-height得$H = \sqrt5$。整数点为$(2y, y, z) = y\,(2, 1, 0) + z\,(0, 0, 1)$，所以这两个向量构成一组基。它们的叉积为$(1, -2, 0)$，这验证了指$1$。
:::

::: solution exr:dsub-subfield
在$y = 0$上，四个形式是$x \pm \sqrt3\,z$，每个符号各出现两次，因此$N = (x^2 - 3z^2)^2$。取$t_1 = (1, 0, 0)$和$t_2 = (0, 0, 1)$，得到$\gamma = \sqrt3$、$e = [K : \mathbb{Q}(\sqrt3)] = 2$、$f = 2$和$g = a^2 - 3b^2$。点$(2, 0, 1)$、$(7, 0, 4)$、$(26, 0, 15)$给出$N = 1$。
:::

::: solution exr:dsub-roth-back
设$\alpha$是代数数且是无理数，$\varepsilon > 0$，并且$\lvert\alpha - p/q\rvert < q^{-2-\varepsilon}$且$q \geq 1$。取$x = (q, p)$和独立形式$x_1$、$\alpha x_1 - x_2$。它们的乘积是$q\lvert q\alpha - p\rvert < q^{-\varepsilon}$。由$A = \lvert\alpha\rvert + 1$得$\lvert x\rvert \leq Aq$，所以当$\lvert x\rvert > A^2$时，该乘积小于$A^\varepsilon\lvert x\rvert^{-\varepsilon} < \lvert x\rvert^{-\varepsilon/2}$。根据@thm:dsub-subspace（取$\frac\varepsilon2$），这些$x$位于有限多条直线上，其余的点也只有有限多个。在同一条直线上、满足$q > 0$的所有点$(q, p)$给出同一个分数$p/q$。所以只出现有限个分数。
:::

::: solution exr:dsub-independent
对于收敛的$p/q$的$\sqrt2$，我们有$\lvert\sqrt2\,q - p\rvert < 1/q$和$p < 2q$，所以$\lvert x\rvert = p$和
$$ \lvert L_1L_2(q, p)\rvert < q^{-2} < 4\lvert x\rvert^{-2} \leq \lvert x\rvert^{-1} \qquad (\lvert x\rvert \geq 4) . $$
点$(q, p)$是原始点，且两两不成比例。一条直线至多包含两个原始点，因此任何有限条直线都不能包含所有这些点。
:::

::: solution exr:dsub-algebraic
设$q_k = 10^{k!}$，并令$p_k = q_k\sum_{j\leq k}10^{-j!}$（为整数）。则$0 < q_k\xi - p_k < 2q_k10^{-(k+1)!}$，且对$x = (q_k, p_k)$，$\lvert x\rvert = q_k$。所以这个乘积小于$2q_k^210^{-(k+1)!} = 2 \cdot 10^{-(k-1)k!}$，而当$k \geq 3$时，它小于$q_k^{-1} = 10^{-k!}$。分数$p_k/q_k$递增，所以这些点位于不同的直线上。这些形式线性无关，且$\xi$是Liouville数，因此它是超越数。
:::

::: solution exr:dsub-exceptional
该矩阵的行列式是$1$。在$x = 0$上和$y = 0$上，乘积为$0$，所以这两个平面上的每个整数点都是解。设$xy \neq 0$。因为$x + z$是整数，所以$\lvert x - \sqrt2\,y + z\rvert \geq \lVert\sqrt2\,y\rVert$。取离$\sqrt2\lvert y\rvert$最近的整数$p$，由$\lvert 2y^2 - p^2\rvert \geq 1$和$\sqrt2\lvert y\rvert + p < 4\lvert y\rvert$得$\lVert\sqrt2\,y\rVert > 1/(4\lvert y\rvert)$。所以乘积大于$\lvert x\rvert/4 \geq \frac14$。要成为解，必须满足$\lvert u\rvert^{-1/2} > \frac14$，即$\lvert u\rvert < 16$。这样的点只有有限个，例如$(1, 1, 0)$。
:::

::: solution exr:dsub-two-roots
我们有$41\sqrt2 = 57.98275\ldots$和$41\sqrt3 = 71.01408\ldots$，所以值为$41^{3/2} \cdot 0.017244 \cdot 0.014083 = 0.0637\ldots$。对于$q = 10864$，距离是$0.016141\ldots$和$0.00002657\ldots$，值为$0.4856\ldots$。推论仅说明该列表是有限的。较长的列表和较短的列表都符合它，因为证明中没有对$q$给出界限。
:::

::: solution exr:dsub-product-two
设$v_1, v_2$取得极小值。它们是独立的整数向量，因此$\lvert\det(v_1, v_2)\rvert \geq 1$。由于$\lvert L_i(v_j)\rvert \leq \lambda_jQ^{c_i}$和$c_1 + c_2 = 0$，
$$ \lvert D\rvert \leq \lvert\det(Mv_1, Mv_2)\rvert = \lvert L_1(v_1)L_2(v_2) - L_1(v_2)L_2(v_1)\rvert \leq 2\lambda_1\lambda_2 . $$
对于@fig:dsub-body的体，其在$Q = 3$处的范数为$\max(\lvert x_1\rvert/3, 3\lvert\sqrt2\,x_1 - x_2\rvert)$。它在$(2, 3)$处为$\frac23$，在$(3, 4)$处为$1$。具有$\lvert x_1\rvert \leq 1$的点其范数至少为$3(\sqrt2 - 1) = 1.24\ldots$，因此$\lambda_1 = \frac23$和$\lambda_2 = 1$。乘积$\frac23$介于$\frac12$与$8/\pi$之间。
:::

::: solution exr:dsub-dual-body
矩阵$M$的行是$(1, 0)$和$(\sqrt2, -1)$，以及$M^2 = I$。因此$M^{-\mathsf T} = M^{\mathsf T}$，且$L^*_1(y) = y_1 + \sqrt2\,y_2$，$L^*_2(y) = -y_2$。确实$L^*_1L_1 + L^*_2L_2 = y_1x_1 + y_2x_2$。体$\Pi^\dagger$是$\lvert y_1 + \sqrt2\,y_2\rvert \leq Q^{-1}$，$\lvert y_2\rvert \leq Q$。在$Q = 3$处范数为$\frac23$，在$(-3, 2)$和$1$处为$(-4, 3)$，具有$\lvert y_2\rvert \leq 1$的点其范数至少为$1.24\ldots$。所以$\mu_1 = \frac23$和$\mu_2 = 1$。然后$\lambda_1\mu_2 = \lambda_2\mu_1 = \frac23$位于$[\frac12, c(2)]$中。
:::

::: solution exr:dsub-cross-four
设$V$为$4 \times 3$矩阵，其列向量为$v_j$。去掉它的最后一行，得到单位矩阵，其余子式为$1$。去掉它的第一行，余子式为$\det\begin{pmatrix}0&1&0\\0&0&1\\1&1&1\end{pmatrix} = 1$，另两个余子式也为$\pm1$。该叉积与$v_j$正交，因此它是$\pm(1, 1, 1, -1)$。它是原始向量，所以下标为$k = 1$，这些向量构成一组基，且$H(S) = \lvert(1, 1, 1, -1)\rvert_2 = 2$。
:::

::: solution exr:dsub-dichotomy-lines
当$n = 2$时，平面$S(Q)$就是由$v_1 = (q, p)$给出的直线。向量$v_1$是原始向量，所以$N(Q) = \pm(p, -q)$和$H(S(Q)) = \lvert v_1\rvert_2$。这里$\eta = \frac12$和$I = \{i : c_i \geq -\frac14\} = \{1\}$。由@exr:dsub-dual-body，得$L^*_1(y) = y_1 + \sqrt2\,y_2$，且除$0$外没有整数零点，所以$V(I) = 0$。取$d = 2$，得$\gamma = \frac18$。

若$\lambda_1(Q) \leq Q^{-1/2}$，则$\lvert q\rvert \leq Q^{1/2}$和$\lvert\sqrt2\,q - p\rvert \leq Q^{-3/2}$，所以$q \neq 0$。和@exr:dsub-exceptional一样，有$\lvert\sqrt2\,q - p\rvert > 1/(4\lvert q\rvert)$。所以$Q^{3/2} < 4\lvert q\rvert \leq 4Q^{1/2}$，且$Q < 4$。因此集合$\mathcal{Q}$有界，正如@thm:dsub-penultimate的证明中关于$V(I) = 0$的情形所示。
:::

::: solution exr:dsub-quadratic
设$f(t) = x_2t^2 + x_1t + x_0$是$\beta$的原始最小多项式，$x = (x_0, x_1, x_2)$，所以$H(\beta) = \lvert x\rvert$且$x_2 \neq 0$。设$\beta'$为另一个根，并假设$\lvert\alpha - \beta\rvert \leq \lvert x\rvert^{-3-\delta}$。由$x_2(\beta + \beta') = -x_1$得$\lvert x_2(\alpha - \beta')\rvert \leq A\lvert x\rvert$，其中$A = 2\lvert\alpha\rvert + 2$。所以
$$ \lvert x_0 + x_1\alpha + x_2\alpha^2\rvert = \lvert x_2(\alpha - \beta)(\alpha - \beta')\rvert \leq A\lvert x\rvert^{-2-\delta} . $$
设$q = (x_1, x_2)$。则$\lvert q\rvert \leq \lvert x\rvert$，所以当$\lvert x\rvert$很大时$\lvert q\rvert^{2+\delta/2}\lVert q \cdot (\alpha, \alpha^2)\rVert \leq A\lvert x\rvert^{-\delta/2} < 1$成立。数$1, \alpha, \alpha^2$相互独立，因为次数至少是$3$。由@cor:dsub-linear-form（取$n = 2$）可知，只出现有限个$q$；这依赖@thm:dsub-three。每个$q$把最接近$-q \cdot (\alpha, \alpha^2)$的整数取作$x_0$；而$x$给出两个数$\beta$。只有有限个$x$具有有界的$\lvert x\rvert$。
:::

::: solution exr:dsub-two-forms
矩阵$M$的行是$(1, 0, 0)$、$(\alpha_1, -1, 0)$、$(\alpha_2, 0, -1)$和$M^2 = I$。因此$M^{-\mathsf T} = M^{\mathsf T}$，其对偶形式为$y_0 + \alpha_1y_1 + \alpha_2y_2$、$-y_1$和$-y_2$。借助$y_0 = -x_0$、$y_1 = x_1$、$y_2 = x_2$，这些是证明@cor:dsub-linear-form的$\alpha_1x_1 + \alpha_2x_2 - x_0$、$x_1$、$x_2$形式，仅相差符号。

设 $\lambda_1(Q) \leq Q^{-\delta}$ 对于 $\Pi_c(Q)$。由 @eq:dsub-dual-minima，得 $\mu_3 \geq 1/(3\lambda_1) \geq Q^\delta/3$。由于 $\det M^{-\mathsf T} = 1$，@eq:dsub-product 对于 $\Pi^\dagger$ 得到 $\mu_1\mu_2 \leq 9.93/\mu_3 \leq 30Q^{-\delta}$。系统的角色可以互换，因为双重系统的双重系统即为原系统。因此，关于 $n = 2$ 的两个推论均基于 @thm:dsub-three，该结论适用于两个互为对偶的系统。
:::

::: solution exr:dsub-lacunary
数字$a_j$是$1$，当且仅当$j$是$2$的幂。这样的$1$有无穷多个，而且它们之间的间隔无界。一个最终周期的序列若含有无穷多个$1$，其间隔有界，所以$\xi$是无理数。当$k \geq 2$时，设$U = a_1\cdots a_{2^k}$和$V = 0^{2^{k-1}}$。在$2^k + 1, \dots, 2^{k+1} - 1$这些位置上的数字是$0$，且$2^k + \frac32 \cdot 2^{k-1} \leq 2^{k+1} - 1$。所以数字以$UV^{3/2}$开头，并有$\lvert U\rvert = 2\lvert V\rvert$和$\lvert V\rvert \to \infty$。@prop:dsub-repetitions（取$w = \frac32$和$C = 2$）表明$\xi$是超越数。这依赖于@thm:dsub-p-adic，它已陈述。
:::

::: solution exr:dsub-two-places
将每个点乘以$\ell$的幂，再除以其坐标的最大公约数，使得$x \in \mathbb{Z}^3$为原始形式且$H(x) = \lvert x\rvert$。$\ell$的幂不会改变@eq:dsub-p-adic的两边。与$\ell$互素的因子$g$将左边除以$g^3$，而不会影响$H$。变化如下：

1. *体。* 存在指数$c_{iv}$对应于$i \leq 3$和$v \in \{\infty, \ell\}$，其和为$0$。条件$\lvert L_{i\ell}(x)\rvert_\ell \leq Q^{c_{i\ell}}$定义了$\mathbb{Z}^3$的子格$\Lambda(Q)$（若所有$c_{i\ell} \leq 0$；一般情形下是$\mathbb{Z}[\frac1\ell]^3$中的一个格）。它的余体积是各$\ell$-进因子的乘积；实数条件则给出一个平行六面体。@eq:dsub-product对该体和该格成立。
2. *约化。* 指数 $\log\lvert L_{iv}(x)\rvert_v/\log\lvert x\rvert$ 位于一个紧致集合中。利奥维尔不等式在 $\ell$ 处使用了值 $L_{i\ell}(x) \neq 0$ 的乘积公式。
3. *多项式。* 在每个位置对三种形式用@eq:dsub-count计数。Siegel引理不变。
4. *小，所以为零。* $G$在$\mathbb{Z}[\frac1\ell]$中的系数$r \neq 0$由乘积公式满足$\lvert r\rvert_\infty\lvert r\rvert_\ell \geq 1$。证明中给出了$\lvert r\rvert_\infty\lvert r\rvert_\ell < 1$。
5. 高度与罗特引理。平面是理性的，因此@prop:dsub-dichotomy需要在两个位置使用对偶形式，而@thm:dsub-roth-lemma保持不变。
6. *达文波特与对偶性。* 达文波特引理在取得第一最小值的位置改变指数$c_{kv}$。对偶体在$\infty$处使用极体，在$\ell$处使用对偶格。
:::

::: solution exr:dsub-one-lean
在Lean中证明@exr:dsub-one。

```lean
import Mathlib.Analysis.SpecialFunctions.Pow.Real

example (α δ : ℝ) (hα : α ≠ 0) (hδ : 0 < δ) :
    Set.Finite {x : ℤ | x ≠ 0 ∧ |α * x| < |(x : ℝ)| ^ (-δ)} := by
  obtain ⟨N, hN⟩ := exists_nat_gt (1 / |α|)
  apply (Set.finite_Icc (-(N : ℤ)) N).subset
  rintro x ⟨hx0, hx⟩
  have h1 : (1 : ℝ) ≤ |(x : ℝ)| := by
    rw [← Int.cast_abs]; exact_mod_cast Int.one_le_abs hx0
  have h2 : |(x : ℝ)| ^ (-δ) ≤ 1 :=
    Real.rpow_le_one_of_one_le_of_nonpos h1 (by linarith)
  have hpos : 0 < |α| := abs_pos.mpr hα
  have h3 : |(x : ℝ)| < 1 / |α| := by
    rw [lt_div_iff₀ hpos, mul_comm, ← abs_mul]; linarith
  have h4 : ((|x| : ℤ) : ℝ) < (N : ℤ) := by
    rw [Int.cast_abs]; push_cast; linarith
  obtain ⟨h5, h6⟩ := abs_lt.mp (by exact_mod_cast h4 : |x| < (N : ℤ))
  exact ⟨h5.le, h6.le⟩
```
:::
