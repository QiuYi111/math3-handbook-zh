---
title: 练习
---

::: exercise exr:wchf-dims-sl3 {level=1}
1. 求$\dim L(a, b)$，对$\mathfrak{sl}_3$以及所有满足$a + b \leq 3$的$a, b \geq 0$。
2. 为什么$\tfrac12(a + 1)(b + 1)(a + b + 2)$总是整数？
:::

::: exercise exr:wchf-product-sl2 {level=1}
设$x = e^{\omega_1}$，其中$\mathfrak{sl}_2$。

1. 把$\operatorname{ch}(V(2) \otimes V(1))$写成$x$的洛朗多项式。
2. 将 $V(2) \otimes V(1)$ 分解为不可约模。
:::

::: exercise exr:wchf-rho-g2 {level=1}
设$\alpha_1$为$G_2$的短单根。列出正根，并证明$\rho = 5\alpha_1 + 3\alpha_2$。然后用$\langle\alpha_1, \alpha_2\rangle = -1$和$\langle\alpha_2, \alpha_1\rangle = -3$验证$\langle\rho, \alpha_1\rangle = \langle\rho, \alpha_2\rangle = 1$。
:::

::: exercise exr:wchf-tensor-other-side {level=2}
再次将$L(1, 1) \otimes L(1, 0)$对$\mathfrak{sl}_3$分解，这次在$(1, 1) + \rho$中加入$L(1, 0)$的权。与@ex:wchf-tensor-adjoint中的做法比较。
:::

::: exercise exr:wchf-rho-pairs {level=2}
用另一种方法证明@prop:wchf-rho，不计算$s_i\rho$。

1. 证明$\sum \langle\beta, \alpha_i\rangle = 0$，其中$\beta$取遍除$\alpha_i$外的所有正根。把$\beta$与$s_i\beta$配对。
2. 推出$\langle\rho, \alpha_i\rangle = 1$和$\rho = \omega_1 + \dots + \omega_\ell$。
:::

::: exercise exr:wchf-casimir-lowest {level=2}
设 $\lambda \in \Lambda^+$，设 $w_0$为 $W$的最长元素。

1. 用基灵型（Killing 型）的卡西米尔元作用在权为$w_0\lambda$的向量$u \neq 0$上，计算它在$L(\lambda)$上的作用值。证明这个值等于@prop:wchf-casimir-value的个数。
2. 用矩阵$E_{ij}$计算型$\operatorname{tr}(xy)$在$\mathfrak{sl}_3$上的卡西米尔元对向量$e_1 \in \mathbb{C}^3$的作用。与@eq:wchf-casimir-sl3比较。
:::

::: exercise exr:wchf-zero-weight {level=2}
用弗罗伊登塔尔公式证明：$\mathfrak{sl}_3$的模$L(1, 1)$中，权$0$的重数为$2$。
:::

::: exercise exr:wchf-a2-denominator {level=2}
通过展开乘积来证明$A_2$的分母恒等式。写出$a = e^{\alpha_1/2}$和$b = e^{\alpha_2/2}$，并对六个项分别找出元素$w$。
:::

::: exercise exr:wchf-g2-dims {level=2}
对$G_2$制作一张表，列出数字$(\lambda + \rho, \alpha)$，分别对应六个正根$\alpha$以及$\lambda = 0$、$(1, 0)$、$(0, 1)$、$(2, 0)$和$(1, 1)$。使用$(\alpha_1, \alpha_1) = 2$。由此推出维数$7$、$14$、$27$和$64$。
:::

::: exercise exr:wchf-linked {level=2}
本题证明@thm:wchf-harish-chandra的一个方向。

1. 设$\tau \in \Lambda$，设$\alpha_i$为单根，令$\tau' = s_i(\tau + \rho) - \rho$。证明$\tau' = \tau - k\alpha_i$满足$k = \langle\tau + \rho, \alpha_i\rangle$。
2. 证明$\chi_\tau = \chi_{\tau'}$。在$k \geq 1$时使用@lem:hwm-simple-step。
3. 证明$\chi_\tau = \chi_{w(\tau + \rho) - \rho}$对所有$w \in W$和所有$\tau \in H^*$成立。对固定的$z$，先证明$\chi_\tau(z)$是$\tau$的坐标的多项式。
:::

::: exercise exr:wchf-strings {level=3}
把@eq:wchf-trace-step换成$\mathfrak{sl}_2$中的模，证明@thm:wchf-freudenthal。设$V = L(\lambda)$，设$\mu \in \Lambda$和$\alpha \in \Phi^+$，设$e, h, f$是$\alpha$的对应三元组。

1. 在$V(m)$中，取基$v_0, \dots, v_m$，证明$efv_i = (i + 1)(m - i)v_i$，并且这个数是$h$在$v_0, \dots, v_i$上的特征值之和。
2. 将$\bigoplus_{k \in \mathbb{Z}} V_{\mu + k\alpha}$在$e, h, f$下分解。证明$ef$在$V_\mu$上的迹为$\sum_{k \geq 0} \langle\mu + k\alpha, \alpha\rangle\, m(\mu + k\alpha)$。要留意那些没有来自$V_\mu$中向量的项$V(m)$。
3. 证明弗罗伊登塔尔公式。
:::

::: exercise exr:wchf-laplacian {level=3}
不使用 Verma 模证明@thm:wchf-character-formula。在$\tfrac12\Lambda$的群环中取复系数进行计算，写出$\chi = \operatorname{ch} L(\lambda)$。用$\mathcal{L}(e^\mu) = (\mu, \mu)e^\mu$和$\nabla_\alpha(e^\mu) = (\mu, \alpha)e^\mu$定义线性映射，用$B(e^\mu, e^\nu) = (\mu, \nu)e^{\mu + \nu}$定义双线性映射。

1. 证明$\mathcal{L}(fg) = \mathcal{L}(f)g + 2B(f, g) + f\mathcal{L}(g)$。
2. 设$G_\alpha = \sum_\mu g_\alpha(\mu)e^\mu$，其中的迹$g_\alpha(\mu)$按@thm:wchf-freudenthal的证明中所用的记号。证明$(1 - e^{-\alpha})G_\alpha = \nabla_\alpha(\chi)$和$(\lambda, \lambda + 2\rho)\chi = \mathcal{L}(\chi) + \sum_{\alpha \in \Phi^+} (1 + e^{-\alpha})G_\alpha$。
3. 推出$\mathcal{L}(D\chi) = \lvert\lambda + \rho\rvert^2D\chi$。
4. 证明特征公式。
:::

::: exercise exr:wchf-q-dimension {level=3}
设 $\lambda \in \Lambda^+$。对于权重 $\mu = \lambda - \sum k_i\alpha_i$ 的 $L(\lambda)$，称 $\sum k_i$ 为其深度。令 $d_j$ 为深度为 $j$ 的权重的重数之和。

1. 对偶根系 $\Phi^\vee$ 应用分母恒等式，并证明：对实数 $q > 0$ 且 $q \neq 1$，有
$$ \sum_{j \geq 0} d_jq^j = \prod_{\alpha \in \Phi^+} \frac{1 - q^{\langle\lambda + \rho, \alpha\rangle}}{1 - q^{\langle\rho, \alpha\rangle}} . $$
2. 取极限推出@thm:wchf-dimension。
3. 求 $\mathfrak{sl}_3$ 的模 $L(2, 2)$ 的所有 $d_j$。
:::

::: exercise exr:wchf-kostant-recursion {level=3}
由特征公式证明@prop:wchf-kostant，不通过除以$D$。

1. 证明 $\sum_{w \in W} \varepsilon(w)\,m_\lambda(\mu + \rho - w\rho)$ 等于 $\varepsilon(u)$（当对某个 $u \in W$ 有 $\mu + \rho = u(\lambda + \rho)$ 时），否则等于 $0$。
2. 证明 $\sum_{w \in W} \varepsilon(w)\,p(\gamma - (\rho - w\rho))$ 等于 $1$（当 $\gamma = 0$ 时），对所有其他 $\gamma \in Q$ 等于 $0$。仅使用 @lem:wchf-verma-character 和分母恒等式。
3. 证明@eq:wchf-kostant右边具有第1部分所述的性质。从最高权重开始用归纳法推出该命题。
:::

::: exercise exr:wchf-kostant-source {level=4 source=kostant1959}
科斯坦的论文用分拆函数表示重数。下面是他公式的两个推论。

1. 设 $\lambda \in \Lambda^+$，$\gamma = \sum k_i\alpha_i \in Q^+$，并假设对所有 $i$ 和 $j$ 有 $\langle\lambda, \alpha_j\rangle \geq k_i$。证明 $m_\lambda(\lambda - \gamma) = p(\gamma)$。因此在最高权重附近，$L(\lambda)$ 类似于 Verma 模。
2. 设 $\mathfrak{g} = \mathfrak{sl}_3$，并设 $\mu = \lambda - k\alpha_1 - l\alpha_2$ 是主导的，满足 $\lambda = (a, b)$ 和 $k, l \geq 0$。证明 $m_\lambda(\mu) = \min(k, l, a, b) + 1$。
3. 对 $L(2, 2)$ 的五个主导权重验证第2部分。
:::

::: exercise exr:wchf-adjoint-zero {level=4 source=freudenthal1954}
本题使用弗雷登塔尔1954年论文中的公式。设 $\mathfrak{g}$ 为单李代数，于是 $\Phi$ 不可约。

1. 设 $\theta$ 为最高根，因此 $\mathfrak{g} \cong L(\theta)$。由 $\mu = 0$ 处的弗雷登塔尔公式证明 $\dim H = \sum_{\alpha \in \Phi} (\alpha, \alpha)$，并从 @eq:rtsp-form-as-sum 证明该等式。
2. 称长度最短的根为短根。证明恰有一个短根 $\theta_s$ 是主导的。
3. 证明$L(\theta_s)$中非零权重是短根，重数为$1$。然后证明权重$0$的重数为$N_s/(1 + \langle\rho, \theta_s\rangle)$，其中$N_s$是短根的个数。
4. 求 $B_n$、$C_n$、$F_4$ 和 $G_2$ 的 $\dim L(\theta_s)$。对于 $F_4$，使用根 $\pm\varepsilon_i$、$\pm\varepsilon_i \pm \varepsilon_j$ 和 $\tfrac12(\pm\varepsilon_1 \pm \varepsilon_2 \pm \varepsilon_3 \pm \varepsilon_4)$，其中 $\rho = \tfrac12(11, 5, 3, 1)$。
:::

::: exercise exr:wchf-compute {level=2 compute=true}
1. 编写一个程序用于@alg:wchf-freudenthal。求 $\mathfrak{sl}_3$ 的模 $L(2, 2)$ 和 $L(3, 3)$ 的各主导权重的重数。检查维数 $27$ 和 $64$。
2. 编写一个程序用于@alg:wchf-dimension。求 $E_8$ 的 $\dim L(\omega_8)$ 和 $\dim L(\omega_1)$。
:::

::: exercise exr:wchf-lean {level=2 lean=true}
用 Lean 证明：在韦伊维数公式中，对 $\mathfrak{sl}_3$ 的三个正根求乘积，在 $(2, 2)$ 处得 $27$，在 $(3, 3)$ 处得 $64$。

```lean
import Mathlib

example :
    ((2 + 1) / 1 * ((2 + 1) / 1) * ((2 + 2 + 2) / 2) : ℚ) = 27 ∧
      ((3 + 1) / 1 * ((3 + 1) / 1) * ((3 + 3 + 2) / 2) : ℚ) = 64 := by
  sorry
```
:::
