---
title: 分数次积分
---

设$0 < a < n$。我们研究算子
$$ T_a f(x) = \int_{\mathbb{R}^n} \frac{f(y)}{|x - y|^{n - a}} \, dy . $$ {#eq:hip-fractional}
当$n = 3$、$a = 2$时，它（差一个常数）就是电荷密度$f$的电势。核$|x|^{a - n}$属于弱$L^{n/(n-a)}$，但不属于任何$L^r$，所以杨氏不等式不适用。对哪些$p$和$q$，$T_a$从$L^p$到$L^q$有界？尺度变换只留下一个候选。

::: example ex:hip-scaling (伸缩鼓包)
设$f \ge 0$为鼓包：连续、有紧支集，且不恒为$0$；令$f_\lambda(x) = f(\lambda x)$，其中$\lambda > 0$。换元$y \mapsto y / \lambda$得$T_a f_\lambda(x) = \lambda^{-a} (T_a f)(\lambda x)$。所以
$$ \frac{\lVert T_a f_\lambda \rVert_q}{\lVert f_\lambda \rVert_p} = \lambda^{-a - \frac nq + \frac np} \, \frac{\lVert T_a f \rVert_q}{\lVert f \rVert_p} . $$
若$\lambda$的指数不为$0$，则比值无界。所以只有当$\frac1q = \frac1p - \frac an$时，才可能有界。
:::

赫德伯格对这个界的证明，把$T_a f$与每一点的极大函数作比较。

::: lemma lem:hip-hedberg (赫德伯格不等式) {lean="none: Mathlib has the maximal function but no fractional integrals"}
设$0 < a < n$，$1 \le p < \frac na$，$f \in L^p(\mathbb{R}^n)$。则对任意$x \in \mathbb{R}^n$
$$ \int_{\mathbb{R}^n} \frac{|f(y)|}{|x - y|^{n - a}} \, dy \le C \, \lVert f \rVert_p^{\frac{ap}{n}} \, Mf(x)^{1 - \frac{ap}{n}} , \qquad C = \frac{n \omega_n}{a} + B , $$ {#eq:hip-hedberg}
其中$B = \big( \frac{n \omega_n}{(n - a) p' - n} \big)^{1/p'}$对$p > 1$，而$B = 1$对$p = 1$。
:::

::: proof
我们把积分在半径$r$处截断。极大函数控制近部，$f$的范数控制远部（@fig:hip-hedberg）。

*近部。* 对$y \ne 0$，有$|y|^{a-n} = (n - a) \int_{|y|}^\infty s^{a - n - 1} \, ds$。由托内利定理
$$ \int_{B_r(0)} |f(x - y)| \, |y|^{a - n} \, dy = (n - a) \int_0^\infty s^{a - n - 1} \int_{\{|y| < \min(r, s)\}} |f(x - y)| \, dy \, ds . $$
内层积分至多为$\omega_n \min(r, s)^n \, Mf(x)$。所以近部至多为
$$ (n - a) \, \omega_n \, Mf(x) \Big( \int_0^r s^{a-1} \, ds + r^n \int_r^\infty s^{a-n-1} \, ds \Big) = \frac{n \omega_n}{a} \, r^a \, Mf(x) . $$

*远部。* 对$p = 1$，它至多为$r^{a-n} \lVert f \rVert_1$。对$p > 1$，我们用赫尔德不等式和极坐标。条件$p < \frac na$说明$(n - a) p' > n$，所以
$$ \int_{\{|y| \ge r\}} |f(x - y)| \, |y|^{a-n} \, dy \le \lVert f \rVert_p \Big( n \omega_n \int_r^\infty s^{(a - n) p' + n - 1} \, ds \Big)^{1/p'} = B \, r^{a - \frac np} \lVert f \rVert_p . $$

*半径。* 若$Mf(x) = 0$，则几乎处处$f = 0$；若$Mf(x) = \infty$，则无须证明。否则选取$r$满足$r^{n/p} = \lVert f \rVert_p / Mf(x)$。于是$r^a Mf(x)$和$r^{a - n/p} \lVert f \rVert_p$都等于$\lVert f \rVert_p^{ap/n} Mf(x)^{1 - ap/n}$。
:::

::: figure fig:hip-hedberg {fig=n13-hip-hedberg width=0.75}
对$n = 1$、$a = \frac12$、$p = \frac43$、$f = 1_{[-1, 1]}$、$x = 0$，证明中两个界的取值。近部至多为$4 r^{1/2}$，远部至多为$2 r^{-1/4}$。二者之和在$r = 4^{-4/3} = 0.157$处最小，此时为$4.762$。积分是$4$。
:::

::: theorem thm:hip-hls (Hardy-Littlewood-Sobolev 不等式) {lean="none: Mathlib has the Gagliardo-Nirenberg-Sobolev inequality but no fractional integrals"}
设$0 < a < n$，$1 \le p < \frac na$，$\frac1q = \frac1p - \frac an$。对$f \in L^p(\mathbb{R}^n)$，@eq:hip-fractional中的积分对几乎每个$x$绝对收敛。以下各界的常数$C$只依赖$n$、$a$和$p$。

1. 如果 $p > 1$，那么 $\lVert T_a f \rVert_q \le C \lVert f \rVert_p$。
2. 如果$p = 1$，那么$q = \frac{n}{n - a}$和$\lVert T_a f \rVert_{q,\infty} \le C \lVert f \rVert_1$。
:::

::: proof
极大函数$Mf$几乎处处有限，所以由@lem:hip-hedberg，积分在那里收敛。设$C_1$为引理中的常数。$p$与$q$的关系说明$1 - \frac{ap}{n} = \frac pq$。

1. 把@eq:hip-hedberg取$q$次幂并积分：
$$ \lVert T_a f \rVert_q \le C_1 \lVert f \rVert_p^{\frac{ap}{n}} \lVert Mf \rVert_p^{\frac pq} \le C_1 C_p^{\frac pq} \, \lVert f \rVert_p , $$
其中$C_p$是@prop:ldiff-maximal-lp的常数。

2. 设 $\alpha > 0$ 和 $\lVert f \rVert_1 > 0$。若 $|T_a f(x)| > \alpha$，则 $Mf(x)^{1/q} > \alpha / (C_1 \lVert f \rVert_1^{a/n})$。由 @thm:ldiff-maximal-inequality
$$ |\{ |T_a f| > \alpha \}| \le 3^n \lVert f \rVert_1 \Big( \frac{C_1 \lVert f \rVert_1^{a/n}}{\alpha} \Big)^q = 3^n \Big( \frac{C_1 \lVert f \rVert_1}{\alpha} \Big)^q , $$
因为 $1 + \frac{aq}{n} = q$。
:::

第一部分是**哈代-利特尔伍德-索博列夫不等式**。@fig:hip-hls展示了该不等式在类型图中的指数。在$p = 1$处没有强界，而在$p = \frac na$处函数$T_a f$未必有界（@exr:hip-hls-ends）。

::: figure fig:hip-hls {fig=n13-hip-hls width=0.62}
@thm:hip-hls的指数对于$n = 3$和$a = 2$：从$(1, \frac13)$到$(\frac23, 0)$的开线段。在$(1, \frac13)$处仅成立弱界。点是$L^{6/5} \to L^6$。
:::

::: check chk:hip-fractional
1. 设 $n = 1$ 和 $a = \frac12$。对于哪些 $p$，该定理给出一个强界？以及 $q$ 在 $p = \frac32$ 中的值是多少？
2. 证明中使用了$p < \frac na$的地方在哪里？
3. 是否存在$p$使$\lVert T_a f \rVert_p \le C \lVert f \rVert_p$成立？
:::
