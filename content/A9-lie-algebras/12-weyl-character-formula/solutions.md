---
title: 答案与解法
---

## 自我检测

::: answer chk:wchf-opening
1. $\dim L(4, 0) = \tfrac12 \cdot 5 \cdot 1 \cdot 6 = 15$ 和 $\dim L(1, 4) = \tfrac12 \cdot 2 \cdot 5 \cdot 7 = 35$。
2. 每个根的重数是$1$，因此$0$的重数是$8 - 6 = 2$。
3. $(x - x^{-1})(x^3 + x + x^{-1} + x^{-3}) = x^4 - x^{-4}$，因为其他所有项都相互抵消了。
:::

::: answer chk:wchf-characters
1. $(x^2 + 1 + x^{-2})^2 = x^4 + 2x^2 + 3 + 2x^{-2} + x^{-4}$。减去 $\operatorname{ch} V(4) = x^4 + x^2 + 1 + x^{-2} + x^{-4}$。剩下的 $x^2 + 2 + x^{-2}$ 是 $\operatorname{ch} V(2) + \operatorname{ch} V(0)$。所以 $V(2) \otimes V(2) \cong V(4) \oplus V(2) \oplus V(0)$。
2. 否。一个字符由$W$和$s_1\omega_1 = \omega_1 - \alpha_1 \neq \omega_1$确定。
3. 是的，这两个模具有相同的特征，因此它们是同构的，由@prop:wchf-character-determines得出。
:::

::: answer chk:wchf-denominator
1. 正根是$\alpha_i + \dots + \alpha_j$与$1 \leq i \leq j \leq 3$的和。根$\alpha_1$在其中三项中出现，$\alpha_2$在四项中出现，$\alpha_3$在三项中出现。所以$\rho = \tfrac12(3\alpha_1 + 4\alpha_2 + 3\alpha_3)$。
2. $A_{\omega_1} = 0$，因为$\langle\omega_1, \alpha_2\rangle = 0$。反射$s_2$固定了$\omega_1$，所以项成对抵消。
3. 两边都变成 $0$。左边每个因子都是 $1 - 1$。右边满足 $\varepsilon(w) = 1$ 的 $w$ 与满足 $\varepsilon(w) = -1$ 的一样多。
:::

::: answer chk:wchf-infinitesimal
1. 仅对$\lambda = -1$，解$\lambda = -\lambda - 2$。
2. 根据哈里-查德拉定理，它们是权重 $w\rho - \rho$。$\rho$在$W$中的稳定子是$\{1\}$，因此共有六个。它们是@ex:hwm-six的六个权重。
:::

::: answer chk:wchf-freudenthal
1. 伴随模是 $L(\theta)$。所以 $(\theta, \theta + 2\rho) = 1$ 对应于来自凯利形式的型。
2. 取$(\alpha, \alpha) = 2$，设$\mu$具有$h$-特征值$m - 2j$且满足$1 \leq j \leq m$。特征值为$a$的权重的范数是$\tfrac12a^2$。因此，该因子为$\tfrac12\bigl((m + 1)^2 - (m - 2j + 1)^2\bigr) = 2j(m + 1 - j)$。若所有更高重数均为$1$，则右边为$2\sum_{k=1}^{j} (m - 2j + 2k) = 2j(m + 1 - j)$。所以，在$\mu$处的重数为$1$。
3. $\alpha_1$、$\alpha_2$和$\alpha_1 + \alpha_2$。重根不是权重。
:::

::: answer chk:wchf-character-formula
1. 同态 $\mathbb{Z}[\Lambda] \to \mathbb{Z}$ 伴 $e^\mu \mapsto 1$ 将 $D$ 映射为 $0$。 可逆元素不能映射到 $0$。
2. 它说明了$\operatorname{ch} L(0) = 1$，因为分子和分母相等。
3. 这些是$\mu$在$-Q^+$中的$\lvert\mu + \rho\rvert = \lvert\rho\rvert$。向量$\mu + \rho$位于$Q$中，长度为$\rho = \alpha_1 + \alpha_2$，因此它们是六个根。所以$S$由$0$、$-\alpha_1$、$-\alpha_2$、$-2\alpha_1 - \alpha_2$、$-\alpha_1 - 2\alpha_2$和$-2\alpha_1 - 2\alpha_2$组成。
:::

::: answer chk:wchf-dimension
1. $A = 4$和$B = 1$代入@eq:wchf-g2-dimension得$\tfrac1{120} \cdot 4 \cdot 1 \cdot 5 \cdot 6 \cdot 7 \cdot 11 = 77$。
2. 该定理给出$\dim V(m) = m + 1$。借助$(\alpha, \alpha) = 2$，@eq:wchf-principal是$\sum_{i=0}^{m} e^{t(m - 2i)/2} = (e^{t(m + 1)/2} - e^{-t(m + 1)/2})/(e^{t/2} - e^{-t/2})$。
3. $\dim L(k\rho) = (k + 1)^N$与$N = \lvert\Phi^+\rvert$相乘，因为每个因数都是$(k + 1)(\rho, \alpha)/(\rho, \alpha)$。
:::

::: answer chk:wchf-kostant
1. 设 $\lambda$ 和 $\mu$ 的特征值分别为 $m$ 和 $a$。若 $m - a$ 为奇数，则两项均为 $0$；否则为 $m_\lambda(\mu) = p(\tfrac{m - a}2\alpha) - p(\tfrac{-m - a - 2}2\alpha)$，且 $p(k\alpha) = 1$ 对应 $k \geq 0$，$0$ 对应 $k < 0$。对于 $a > m$，结果为 $0 - 0$；对于 $-m \leq a \leq m$，结果为 $1 - 0$；对于 $a \leq -m - 2$，结果为 $1 - 1$。
2. 对于$w = 1$，该项是$p(k\rho) = k + 1$。对于$w \neq 1$，根$w\rho$是$\alpha_1$、$\alpha_2$或负根之一。那么$(k + 1)w\rho - \rho$的系数为负数。所以$m_\lambda(0) = k + 1$。
:::

::: answer chk:wchf-tensor
1. 这里 $\mu + \rho = (3, 1)$。三个重量分别给出 $(4, 1)$、$(2, 2)$ 和 $(3, 0)$。最后一个放在镜子上。所以 $L(2, 0) \otimes L(1, 0) \cong L(3, 0) \oplus L(1, 1)$，且 $18 = 10 + 8$。
2. 一次。张量积的所有权重都是 $\leq \lambda + \mu$，且 $\lambda + \mu$ 的重数为 $1$。
:::

::: answer chk:wchf-link-a8
1. 权重是产品$e_ie_j$与$i \leq j$的乘积。因此值为$t_1^2 + t_2^2 + t_3^2 + t_1t_2 + t_1t_3 + t_2t_3 = 3 - 1 - 1 + 1 = 2$。
2. 由$x = e^{iu}$，当$u$不是$\pi$的倍数时，@eq:wchf-sl2-character得出$\sin((m + 1)u)/\sin u$。
:::

## 练习题

::: solution exr:wchf-dims-sl3
1. $1$在$(0, 0)$。$3$在$(1, 0)$和$(0, 1)$。$6$，$8$，$6$在$(2, 0)$，$(1, 1)$，$(0, 2)$。$10$，$15$，$15$，$10$在$(3, 0)$，$(2, 1)$，$(1, 2)$，$(0, 3)$。
2. 如果$a + 1$和$b + 1$都是奇数，那么它们的和$a + b + 2$是偶数。因此三个因数中有一个是偶数。
:::

::: solution exr:wchf-product-sl2
1. $(x^2 + 1 + x^{-2})(x + x^{-1}) = x^3 + 2x + 2x^{-1} + x^{-3}$.
2. 这是$(x^3 + x + x^{-1} + x^{-3}) + (x + x^{-1})$。所以$V(2) \otimes V(1) \cong V(3) \oplus V(1)$除以@prop:wchf-character-determines。
:::

::: solution exr:wchf-rho-g2
正根为 $\alpha_1$、$\alpha_2$、$\alpha_1 + \alpha_2$、$2\alpha_1 + \alpha_2$、$3\alpha_1 + \alpha_2$ 和 $3\alpha_1 + 2\alpha_2$。$\alpha_1$的系数之和为 $1 + 0 + 1 + 2 + 3 + 3 = 10$，$\alpha_2$的系数之和为 $0 + 1 + 1 + 1 + 1 + 2 = 6$。因此 $\rho = 5\alpha_1 + 3\alpha_2$。接着 $\langle\rho, \alpha_1\rangle = 5 \cdot 2 + 3 \cdot (-3) = 1$和$\langle\rho, \alpha_2\rangle = 5 \cdot (-1) + 3 \cdot 2 = 1$。
:::

::: solution exr:wchf-tensor-other-side
我们有 $(1, 1) + \rho = (2, 2)$。权重 $(1, 0)$、$(-1, 1)$ 和 $(0, -1)$ 分别给出 $(3, 2)$、$(1, 3)$ 和 $(2, 1)$。这三个都是严格主导的。减去 $\rho$ 后，它们变为 $(2, 1)$、$(0, 2)$ 和 $(1, 0)$。因此 $L(1, 1) \otimes L(1, 0) \cong L(2, 1) \oplus L(0, 2) \oplus L(1, 0)$。在例子中，共有八个项，其中三个在镜像上，一个带有符号 $-$。取较小模块的权重会更简便。
:::

::: solution exr:wchf-rho-pairs
1. 由@lem:wgrp-simple-permutes可知，$s_i$对除$\alpha_i$外的正根集合$P$进行置换。对于$\beta \in P$，有$\langle s_i\beta, \alpha_i\rangle = \langle\beta, s_i\alpha_i\rangle = -\langle\beta, \alpha_i\rangle$，因为$s_i$保持其形式。所以对$P$的求和等于其相反数，因此它为$0$。
2. 剩下的正根是 $\alpha_i$，具有 $\langle\alpha_i, \alpha_i\rangle = 2$。因此 $\langle2\rho, \alpha_i\rangle = 2$。映射 $v \mapsto (\langle v, \alpha_i\rangle)_i$ 在 $E$ 上是单射的，因为 $\alpha_i$ 张成 $E$。$\rho$ 和 $\omega_1 + \dots + \omega_\ell$ 的像都是 $(1, \dots, 1)$，所以它们相等。
:::

::: solution exr:wchf-casimir-lowest
1. 元素$w_0$将$\Phi^+$映射到$-\Phi^+$（@prop:wgrp-longest）。因此$w_0\lambda - \alpha = w_0(\lambda - w_0\alpha)$对$\alpha \in \Phi^+$成立，且$-w_0\alpha$是一个正根。向量$\lambda - w_0\alpha$不等于$\leq \lambda$，所以它不是权重，$w_0\lambda - \alpha$也不是。因此$y_\alpha u = 0$。在@eq:wchf-casimir中，有$x_\alpha y_\alpha + y_\alpha x_\alpha = 2x_\alpha y_\alpha - t_\alpha$，它作用于$u$的方式为$-(w_0\lambda, \alpha)$。所以值为$(w_0\lambda, w_0\lambda) - (w_0\lambda, 2\rho)$。由于$w_0\rho = -\rho$和$w_0$保持形式，这便是$(\lambda, \lambda) + (w_0\lambda, 2w_0\rho) = (\lambda, \lambda + 2\rho)$。
2. 对于$i \neq j$，矩阵$E_{ij}$和$E_{ji}$是形式$\operatorname{tr}(xy)$的对偶。和$\sum_{i \neq j} E_{ij}E_{ji}e_1$包含带有$i = 1$和$j = 2, 3$的项，因此它是$2e_1$。来自$H$的部分给出$(\varepsilon_1, \varepsilon_1)$。矩阵$H$的元素$t = E_{11} - \tfrac13I$满足$\operatorname{tr}(th) = \varepsilon_1(h)$对于$h \in H$，因此这是$\operatorname{tr}(t^2) = \tfrac49 + \tfrac19 + \tfrac19 = \tfrac23$。其值为$\tfrac83$。@eq:wchf-casimir-sl3在$(1, 0)$处给出$\tfrac23 + 2 = \tfrac83$。
:::

::: solution exr:wchf-zero-weight
取 $(\alpha, \alpha) = 2$。这里 $\lambda = \rho = \alpha_1 + \alpha_2$。在 $\mu = 0$ 处的因子是 $\lvert2\rho\rvert^2 - \lvert\rho\rvert^2 = 8 - 2 = 6$。非零主导权重 $\leq \rho$ 只有 $\rho$，因此所有非零权重都位于 $\rho$ 的轨道上。它们是六个根，重数为 $1$，而 $k\alpha$ 与 $k \geq 2$ 不是权重。右边是 $2 \cdot 3 \cdot (\alpha, \alpha) = 12$。所以 $6m(0) = 12$ 和 $m(0) = 2$。
:::

::: solution exr:wchf-a2-denominator
积是 $(a - a^{-1})(b - b^{-1})(ab - a^{-1}b^{-1})$。前两个因数相乘得 $ab - ab^{-1} - a^{-1}b + a^{-1}b^{-1}$。乘以 $ab$，再乘以 $-a^{-1}b^{-1}$：
$$ (a^2b^2 - a^2 - b^2 + 1) + (-1 + b^{-2} + a^{-2} - a^{-2}b^{-2}) . $$
$1$与$-1$项相消。利用$a^2 = e^{\alpha_1}$、$b^2 = e^{\alpha_2}$和$\rho = \alpha_1 + \alpha_2$，得
$$ e^\rho - e^{\alpha_1} - e^{\alpha_2} + e^{-\alpha_1} + e^{-\alpha_2} - e^{-\rho} . $$
现在$s_1\rho = \rho - \alpha_1 = \alpha_2$和$s_2\rho = \alpha_1$，两者都有符号$-$。然后$s_1s_2\rho = s_1\alpha_1 = -\alpha_1$和$s_2s_1\rho = -\alpha_2$，带有符号$+$。最后一个元素$s_1s_2s_1$将$\rho$映射到$s_1(-\alpha_2) = -\alpha_1 - \alpha_2 = -\rho$，带有符号$-$。因此，总和是$A_\rho$。
:::

::: solution exr:wchf-g2-dims
由$(\alpha_1, \alpha_1) = 2$和$(\alpha_2, \alpha_2) = 6$得$d_1 = 1$和$d_2 = 3$。对于$A = a + 1$和$B = b + 1$，@eq:wchf-pairing给出列向量。

| $\lambda$ | $A$ | $3B$ | $A + 3B$ | $2A + 3B$ | $3A + 3B$ | $3A + 6B$ | 产品 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $0$ | $1$ | $3$ | $4$ | $5$ | $6$ | $9$ | $3240$ |
| $(1, 0)$ | $2$ | $3$ | $5$ | $7$ | $9$ | $12$ | $22680$ |
| $(0, 1)$ | $1$ | $6$ | $7$ | $8$ | $9$ | $15$ | $45360$ |
| $(2, 0)$ | $3$ | $3$ | $6$ | $9$ | $12$ | $15$ | $87480$ |
| $(1, 1)$ | $2$ | $6$ | $8$ | $10$ | $12$ | $18$ | $207360$ |

除以$3240$得到$7$、$14$、$27$和$64$。
:::

::: solution exr:wchf-linked
1. $s_i(\tau + \rho) = \tau + \rho - \langle\tau + \rho, \alpha_i\rangle\alpha_i$.
2. 由于 $\langle\rho, \alpha_i\rangle = 1$，$k = \langle\tau, \alpha_i\rangle + 1$是整数。若 $k = 0$，则 $\tau' = \tau$。设 $k \geq 1$。则 $\langle\tau, \alpha_i\rangle = k - 1 \geq 0$，且由 @lem:hwm-simple-step可知，$M(\tau)$有一个最高权向量，其权为 $\tau - k\alpha_i = \tau'$。元素 $z \in Z(\mathfrak{g})$作用于该向量为 $\chi_{\tau'}(z)$，作用于整个 $M(\tau)$为 $\chi_\tau(z)$。因此数值相等。若 $k < 0$，则 $\langle\tau' + \rho, \alpha_i\rangle = -k \geq 1$且 $s_i(\tau' + \rho) - \rho = \tau$。因此前一情形适用，只是将 $\tau$与 $\tau'$互换。
3. 元素$s_i$生成$W$。多次应用第2部分，即可对$\tau \in \Lambda$和所有$w$得到结论。现在固定$z \in Z(\mathfrak{g})$。由PBW定理，$z$是乘积$y^ah^bx^c$的组合，其中$h^b$是$H$的基$h_{\alpha_1}, \dots, h_{\alpha_\ell}$下的单项式。在$v_\tau$上，$c \neq 0$的乘积给出$0$；$c = 0$和$a \neq 0$的乘积给出权更低的向量；$a = c = 0$的乘积给出$\prod_i \tau(h_{\alpha_i})^{b_i}v_\tau$。所以$\chi_\tau(z)$是数$\tau(h_{\alpha_i})$的多项式。对固定的$w$，函数$\tau \mapsto \chi_\tau(z) - \chi_{w(\tau + \rho) - \rho}(z)$也是多项式。当所有$\tau(h_{\alpha_i})$都是整数时，它为$0$。由对变量个数的归纳，在$\mathbb{Z}^\ell$上为$0$的多项式必为$0$。所以结论对所有$\tau \in H^*$成立。
:::

::: solution exr:wchf-strings
1. 在@eq:sltw-action的基下，对$i < m$、$fv_m = 0$和$ev_{i+1} = (m - i)v_i$而言，有$fv_i = (i + 1)v_{i+1}$成立。因此$efv_i = (i + 1)(m - i)v_i$也成立，对$i = m$同样成立。$h$在$v_0, \dots, v_i$上的特征值是$m, m - 2, \dots, m - 2i$。它们的平均值为$m - i$，所以和为$(i + 1)(m - i)$。
2. 和$X = \bigoplus_k V_{\mu + k\alpha}$由$e$、$h$、$f$固定。$h$在$V_{\mu + k\alpha}$上具有特征值$n + 2k$，其中$n = \langle\mu, \alpha\rangle$。对不同的$k$，这些特征值互不相同。因此，将$X$分解为不可约分量之和时，$X$的每个权重空间是各分量权重空间之和。设$Y \cong V(m)$为一个分量。我们要证明，$Y$对等式两边给出相同的数。
$$ \operatorname{tr}_{V_\mu}(ef) = \sum_{k \geq 0} \langle\mu + k\alpha, \alpha\rangle\, m(\mu + k\alpha) . $$
如果$n$是$h$在$Y$上的特征值，结论第一部分成立。否则，$Y$把$0$移到左边。$Y$上的所有特征值都与$n$同奇偶，所以$m < \lvert n\rvert$。如果$n > m$，那么$Y$上没有特征值为$\geq n$的特征值，$Y$把$0$移到右边。如果$n < -m$，那么$Y$上的所有特征值都$> n$。它们之和为$m + (m - 2) + \dots + (-m) = 0$，所以$Y$再次给出$0$。
3. 取$x_\alpha = e$。那么$y_\alpha = \tfrac12(\alpha, \alpha)f$，因为$[e, f] = h_\alpha = 2t_\alpha/(\alpha, \alpha)$和$[x_\alpha, y_\alpha] = t_\alpha$。将第2部分的方程乘以$\tfrac12(\alpha, \alpha)$，得到
$$ \operatorname{tr}_{V_\mu}(x_\alpha y_\alpha) = \sum_{k \geq 0} (\mu + k\alpha, \alpha)\, m(\mu + k\alpha) . $$
又$x_\alpha y_\alpha + y_\alpha x_\alpha = 2x_\alpha y_\alpha - t_\alpha$。所以由@eq:wchf-casimir，Casimir 元素在$V_\mu$上的迹为
$$ (\mu, \mu)m(\mu) + \sum_{\alpha \in \Phi^+} \Bigl(2\sum_{k \geq 0} (\mu + k\alpha, \alpha)\, m(\mu + k\alpha) - (\mu, \alpha)m(\mu)\Bigr) . $$
含$k = 0$的项与最后一项合起来得$\sum_\alpha (\mu, \alpha)m(\mu) = (\mu, 2\rho)m(\mu)$。由@prop:wchf-casimir-value，迹为$(\lambda, \lambda + 2\rho)m(\mu)$。减去$(\mu, \mu + 2\rho)m(\mu)$，并且对$\nu = \lambda$和$\nu = \mu$用$(\nu, \nu + 2\rho) = \lvert\nu + \rho\rvert^2 - \lvert\rho\rvert^2$。这就是该公式。
:::

::: solution exr:wchf-laplacian
1. 对$f = e^\mu$和$g = e^\nu$，这个式子是$(\mu + \nu, \mu + \nu) = (\mu, \mu) + 2(\mu, \nu) + (\nu, \nu)$。两边关于$f$和$g$都是双线性的。
2. $e^\mu$在$e^{-\alpha}G_\alpha$中的系数是$g_\alpha(\mu + \alpha)$。$x_\alpha : V_\mu \to V_{\mu + \alpha}$和$y_\alpha$的逆映射给出$\operatorname{tr}_{V_\mu}(y_\alpha x_\alpha) = g_\alpha(\mu + \alpha)$。括号$[x_\alpha, y_\alpha] = t_\alpha$在$(\mu, \alpha)$上等于$V_\mu$。所以$g_\alpha(\mu) - g_\alpha(\mu + \alpha) = (\mu, \alpha)m_\lambda(\mu)$，这是第一个等式。Casimir 元素在$V_\mu$上的迹是$(\lambda, \lambda + 2\rho)m_\lambda(\mu)$，由@eq:wchf-casimir可知它等于$(\mu, \mu)m_\lambda(\mu) + \sum_\alpha (g_\alpha(\mu) + g_\alpha(\mu + \alpha))$。这是第二个等式。
3. 设$D_\alpha$为因子$e^{\beta/2} - e^{-\beta/2}$对所有正根$\beta \neq \alpha$的乘积。对固定的$g$，映射$f \mapsto B(f, g)$满足乘积法则。另外$B(e^{\pm\alpha/2}, \chi) = \pm\tfrac12e^{\pm\alpha/2}\nabla_\alpha(\chi)$。所以
$$ 2B(D, \chi) = \sum_{\alpha \in \Phi^+} D_\alpha\,(e^{\alpha/2} + e^{-\alpha/2})\nabla_\alpha(\chi) . $$
另一方面，$D = D_\alpha e^{\alpha/2}(1 - e^{-\alpha})$，所以由第2部分
$$ D(1 + e^{-\alpha})G_\alpha = D_\alpha e^{\alpha/2}(1 + e^{-\alpha})\nabla_\alpha(\chi) = D_\alpha(e^{\alpha/2} + e^{-\alpha/2})\nabla_\alpha(\chi) . $$
所以$D\sum_\alpha (1 + e^{-\alpha})G_\alpha = 2B(D, \chi)$，由第2部分得$2B(D, \chi) = (\lambda, \lambda + 2\rho)D\chi - D\mathcal{L}(\chi)$。由分母恒等式，$D$的所有项都是$\pm e^{w\rho}$，所以$\mathcal{L}(D) = \lvert\rho\rvert^2D$。由第1部分
$$ \mathcal{L}(D\chi) = \lvert\rho\rvert^2D\chi + 2B(D, \chi) + D\mathcal{L}(\chi) = \bigl(\lvert\rho\rvert^2 + (\lambda, \lambda + 2\rho)\bigr)D\chi = \lvert\lambda + \rho\rvert^2D\chi . $$
4. 由第3部分，$D\chi$中系数非零的每个$\nu$都满足$\lvert\nu\rvert = \lvert\lambda + \rho\rvert$。$D$的权重是$\leq \rho$，$\chi$的权重是$\leq \lambda$，所以$\nu \leq \lambda + \rho$。$\lambda + \rho$处的系数是$1$。乘积$D\chi$是交替的，所以由@lem:wchf-alternating，它是这类严格主控的、形如$A_\nu$的项（其$\nu$）的线性组合。对这样的$\nu$，写成$\lambda + \rho - \nu = \sum k_i\alpha_i$，其中$k_i \geq 0$。则$0 = \lvert\lambda + \rho\rvert^2 - \lvert\nu\rvert^2 = \sum k_i(\lambda + \rho + \nu, \alpha_i)$。所有数$(\lambda + \rho + \nu, \alpha_i)$都是正的，所以所有$k_i$都是$0$。因此$\nu = \lambda + \rho$，且$D\chi = A_{\lambda + \rho}$。由于$D = A_\rho$，这就是特征标公式。
:::

::: solution exr:wchf-q-dimension
1. 余根$\alpha^\vee = 2\alpha/(\alpha, \alpha)$构成$E$中的一个根系，反射相同，所以群$W$也相同。如果$\gamma$是正则向量，且$\Phi^+ = \{\alpha : (\gamma, \alpha) > 0\}$，那么对$\alpha \in \Phi^+$而言，$\alpha^\vee$是$\Phi^\vee$的一组正根。设$\rho^\vee$为它们之和的一半。一个$\alpha_i^\vee$不是两个正余根之和：正倍数这些余根是正根$\beta$，若$\beta'$是$\beta$和$\beta'$的正系数组合，那么$\alpha_i$也会是正系数的线性组合。于是两者都是$\alpha_i$的倍数，这就矛盾了。所以满足上述条件的$\alpha_i^\vee$是$\Phi^\vee$的简单根。这样的根共有$\ell$个，所以它们构成基。由@prop:wchf-rho，对$\Phi^\vee$和@eq:rsys-dual-pairing得到
$$ (\alpha_i, \rho^\vee) = 2(\rho^\vee, \alpha_i^\vee)/(\alpha_i^\vee, \alpha_i^\vee) = 1 . $$
所以权重$\mu$（深度为$j$）满足$(\lambda - \mu, \rho^\vee) = j$。

   $\Phi^\vee$的分母恒等式是$\sum_w \varepsilon(w)e^{w\rho^\vee} = \prod_{\alpha \in \Phi^+} (e^{\alpha^\vee/2} - e^{-\alpha^\vee/2})$。对$\nu \in \Lambda$，把$e^\sigma$换成$q^{-(\sigma, \nu)}$。这保持乘法。由于$(\alpha^\vee, \nu) = \langle\nu, \alpha\rangle$，我们得到
$$ \sum_{w \in W} \varepsilon(w)q^{-(w\nu, \rho^\vee)} = \prod_{\alpha \in \Phi^+} \bigl(q^{-\langle\nu, \alpha\rangle/2} - q^{\langle\nu, \alpha\rangle/2}\bigr) = q^{-(\nu, \rho^\vee)}\prod_{\alpha \in \Phi^+} \bigl(1 - q^{\langle\nu, \alpha\rangle}\bigr) , $$
其中我们在左边把$w$换成了$w^{-1}$，在右边用了$\sum_{\alpha} \tfrac12\langle\nu, \alpha\rangle = (\nu, \rho^\vee)$。左边是$A_\nu$在$e^\mu \mapsto q^{-(\mu, \rho^\vee)}$下的值。把这个映射作用在$A_\rho \cdot \operatorname{ch} L(\lambda) = A_{\lambda + \rho}$上。对$q > 0$，$q \neq 1$，$A_\rho$的值不是$0$，因为所有$\langle\rho, \alpha\rangle$都是正的。所以
$$ \sum_\mu m_\lambda(\mu)q^{-(\mu, \rho^\vee)} = q^{-(\lambda, \rho^\vee)}\prod_{\alpha \in \Phi^+} \frac{1 - q^{\langle\lambda + \rho, \alpha\rangle}}{1 - q^{\langle\rho, \alpha\rangle}} . $$
乘以$q^{(\lambda, \rho^\vee)}$。
2. 当$q \to 1$时，左边趋于$\sum d_j = \dim L(\lambda)$。商$(1 - q^r)/(1 - q)$对每个实数$r$都趋于$r$。所以右边趋于$\prod \langle\lambda + \rho, \alpha\rangle/\langle\rho, \alpha\rangle$。
3. 数$\langle\lambda + \rho, \alpha\rangle$是$3, 3, 6$，数$\langle\rho, \alpha\rangle$是$1, 1, 2$。所以和是
$$ (1 + q + q^2)^2(1 + q^2 + q^4) = 1 + 2q + 4q^2 + 4q^3 + 5q^4 + 4q^5 + 4q^6 + 2q^7 + q^8 . $$
数$d_0, \dots, d_8$是$1, 2, 4, 4, 5, 4, 4, 2, 1$，和为$27$。
:::

::: solution exr:wchf-kostant-recursion
1. 比较$e^{\mu + \rho}$在$A_\rho \cdot \operatorname{ch} L(\lambda) = A_{\lambda + \rho}$两边的系数。左边是$\sum_w \varepsilon(w)m_\lambda(\mu + \rho - w\rho)$。右边的各点$u(\lambda + \rho)$互不相同，因为$\lambda + \rho$是严格主控的。所以系数是$\varepsilon(u)$或$0$。
2. 由@lem:wchf-verma-character（取$\lambda = 0$）和@eq:wchf-partition，在$\mathcal{E}$中有$D \cdot \sum_\gamma p(\gamma)e^{-\gamma} = e^\rho$。这里$D = \sum_w \varepsilon(w)e^{w\rho}$。左边$e^{\rho - \gamma}$的系数是：在所有满足$w\rho - \gamma' = \rho - \gamma$及其配对中，对满足条件的各配对把$\varepsilon(w)p(\gamma')$相加，其和即$\gamma' = \gamma - (\rho - w\rho)$。
3. 设$K(\mu) = \sum_u \varepsilon(u)p(u(\lambda + \rho) - (\mu + \rho))$。则
$$ \sum_{w \in W} \varepsilon(w)K(\mu + \rho - w\rho) = \sum_{u \in W} \varepsilon(u)\sum_{w \in W} \varepsilon(w)\,p\bigl(u(\lambda + \rho) - (\mu + \rho) - (\rho - w\rho)\bigr) . $$
如果$u(\lambda + \rho) - (\mu + \rho)$在$Q$中，则由第2部分，内层和为$1$（当$u(\lambda + \rho) = \mu + \rho$时），否则为$0$。如果它不在$Q$中，那么内层和的所有项都是$0$，因为$\rho - w\rho \in Q$。所以$K$具有第1部分的性质。

   设$\delta = m_\lambda - K$。则$\sum_w \varepsilon(w)\delta(\mu + \rho - w\rho) = 0$，所以
$$ \delta(\mu) = -\sum_{w \neq 1} \varepsilon(w)\,\delta(\mu + (\rho - w\rho)) . $$
每个$\rho - w\rho$（其中$w \neq 1$）都是$Q^+$中的非零元素，因为$\rho$是严格主控的。如果$\mu \leq \lambda$不成立，则$\delta(\mu) = 0$。对$m_\lambda$，这由@thm:hwm-structure推出。对$K$，这由$u(\lambda + \rho) \leq \lambda + \rho$推出。对$\mu = \lambda - \sum k_i\alpha_i$，对$\sum k_i \geq 0$用归纳法。右边的每一项要么和更小，要么不$\leq \lambda$，所以它们都是$0$。因此$\delta = 0$。
:::

::: solution exr:wchf-kostant-source
1. 由@eq:wchf-kostant（取$\nu = \lambda + \rho$），我们必须证明：对$w \neq 1$，向量$w\nu - \nu + \gamma$不在$Q^+$中。向量$w\nu$不能是主控向量，因为每个轨道只有一个主控向量，而$\nu$的稳定子是$\{1\}$。所以存在$i$满足$\langle w\nu, \alpha_i\rangle < 0$。令$\beta = -w^{-1}\alpha_i$。则$n = \langle\nu, \beta\rangle = -\langle w\nu, \alpha_i\rangle > 0$。而且$\beta$是正根，因为$\nu$是主控向量。$\beta$的余根是简单余根的和，系数为整数$\geq 0$，不全为$0$。所以$n \geq \min_j \langle\nu, \alpha_j\rangle \geq k_i + 1$。现在
$$ \nu - w\nu = (\nu - s_iw\nu) + (s_iw\nu - w\nu) = (\nu - s_iw\nu) + n\alpha_i . $$
第一个括号属于$Q^+$，因为$\nu$是主控的。所以$\gamma - (\nu - w\nu)$中$\alpha_i$的系数至多为$k_i - n < 0$。只剩$w = 1$，对应项为$p(\gamma)$。
2. 令$A = a + 1$，$B = b + 1$。向量$\nu - w\nu$对$w = 1, s_1, s_2$是$0$、$A\alpha_1$和$B\alpha_2$。对其他三个$w$，它们分别是$(A + B)\alpha_1 + B\alpha_2$、$A\alpha_1 + (A + B)\alpha_2$和$(A + B)(\alpha_1 + \alpha_2)$。由于$\mu$是主控的，
$$ a - 2k + l \geq 0, \qquad b - 2l + k \geq 0 . $$
两倍第一个加第二个得$3k \leq 2a + b$，所以$k < A + B$。同样地，$l < A + B$。因此，最后三个$w$给出$0$，并且
$$ m_\lambda(\mu) = p(k\alpha_1 + l\alpha_2) - p((k - A)\alpha_1 + l\alpha_2) - p(k\alpha_1 + (l - B)\alpha_2) . $$
由@eq:hwm-partition-a2可知，第一项为$\min(k, l) + 1$。若$k \leq a$且$l \leq b$，则其余各项为$0$。于是$\min(k, l) \leq a$且$\min(k, l) \leq b$，结论成立。设$k > a$。第一个不等式给出$l \geq k + (k - a) > k$，第二个不等式给出$b \geq l + (l - k) > l$。因此第三项为$0$，且$m_\lambda(\mu) = (k + 1) - (k - A + 1) = A = a + 1$。由于$a < k < l < b$，此式为$\min(k, l, a, b) + 1$。情形$l > b$与将两根互换的情形相同。
3. 权重$(2, 2)$、$(0, 3)$、$(3, 0)$、$(1, 1)$和$(0, 0)$具有$(k, l) = (0, 0)$、$(1, 0)$、$(0, 1)$、$(1, 1)$和$(2, 2)$。因此，重数为$1, 1, 1, 2, 3$，如@ex:wchf-freudenthal-22所示。
:::

::: solution exr:wchf-adjoint-zero
1. 兰兰对基灵形式定义的卡西米尔元作用于$\mathfrak{g} = L(\theta)$时是一个数$s$。在其上取对偶基时，它的迹为$\sum_i \operatorname{tr}(\operatorname{ad} x_i \operatorname{ad} y_i) = \sum_i \kappa(x_i, y_i) = \dim \mathfrak{g}$，因此$s = 1$。在@eq:wchf-freudenthal中，当$\mu = 0$时，该因子为$\lvert\theta + \rho\rvert^2 - \lvert\rho\rvert^2 = 1$。非零权重就是根，其重数为$1$。对于根$\alpha$，向量$k\alpha$满足$k \geq 2$，不是根。因此$m(0) = 2\sum_{\alpha \in \Phi^+} (\alpha, \alpha) = \sum_{\alpha \in \Phi} (\alpha, \alpha)$。此处$m(0) = \dim H$。

   对于另一种证明，设$u_1, \dots, u_\ell$为$E$的一个标准正交基。由@eq:rtsp-form-as-sum得$1 = (u_j, u_j) = \sum_{\alpha \in \Phi} (\alpha, u_j)^2$。对$j$求和得$\ell = \sum_{\alpha \in \Phi} (\alpha, \alpha)$。
2. 短根所在的轨道包含一个支配向量，而且这个向量是短根。假设$\beta \neq \beta'$是两个支配短根。支配根$\beta = \sum k_i\alpha_i$是正的，且所有$k_i$都是正的。设$k_i = 0$。则$(\beta, \alpha_i) = \sum_j k_j(\alpha_j, \alpha_i) \leq 0$。因此这是$0$，且$\alpha_i$与所有满足$k_j > 0$的$\alpha_j$正交。于是基分裂成两个正交部分，这与不可约性矛盾（@prop:rsys-irreducible-base）。所以$(\beta, \beta') = \sum k_i(\alpha_i, \beta') > 0$，因为$\beta' \neq 0$是支配的。长度相同、内积为正的两个不同根满足$\langle\beta, \beta'\rangle = 1$。所以$\beta - \beta' = s_{\beta'}\beta$是根。若它是负的，就把名称互换，使它为正。则$(\beta', \beta - \beta') \geq 0$，因为$\beta'$是支配的。但$(\beta', \beta) - (\beta', \beta') = -\tfrac12(\beta', \beta') < 0$，矛盾。
3. $L(\theta_s)$的每一个权重$\mu$都满足$(\mu, \mu) \leq (\theta_s, \theta_s)$，见@eq:hwm-norm。该模由最高权向量经简单根的$f_i$作用得到的向量张成（@lem:hwm-generators）。所以，每一个权重都可以从$\theta_s$出发，逐个减去简单根，到达该权重。我们证明每一步都从短根或$0$到短根或$0$。

   - 设$\nu$为短根，$\nu - \alpha_i$为权重。若$\nu = \alpha_i$，结果为$0$。设$\nu \neq \alpha_i$。由$\lvert\nu - \alpha_i\rvert^2 \leq \lvert\nu\rvert^2$得$2(\nu, \alpha_i) \geq (\alpha_i, \alpha_i)$，因此$\langle\nu, \alpha_i\rangle \geq 1$。由于$\nu$不超过$\alpha_i$，且不是它的倍数，由柯西-施瓦茨不等式得$\langle\nu, \alpha_i\rangle < 2$。所以$\nu - \alpha_i = s_i\nu$是短根。
   - 设$\nu = 0$，$-\alpha_i$为权重。则$(\alpha_i, \alpha_i) \leq (\theta_s, \theta_s)$，所以$-\alpha_i$是短根。

   根据第2部分，所有短根都在$\theta_s$的轨道中。所以它们都是权重，重数为$1$。现在在弗雷德塔尔公式中取$\mu = 0$。满足$k \geq 1$和$\alpha \in \Phi^+$的权重$k\alpha$就是正短根，且$k = 1$。所以
$$ (\theta_s, \theta_s + 2\rho)\,m(0) = 2 \cdot \tfrac12N_s\,(\theta_s, \theta_s) . $$
除以$(\theta_s, \theta_s)$，并使用$2(\rho, \theta_s)/(\theta_s, \theta_s) = \langle\rho, \theta_s\rangle$。
4. 维度是 $N_s + m(0)$。

   - $B_n$：短根是$\pm\varepsilon_i$，所以$N_s = 2n$和$\theta_s = \varepsilon_1$。这里$\rho = (n - \tfrac12, \dots, \tfrac12)$，所以$\langle\rho, \varepsilon_1\rangle = 2n - 1$和$m(0) = 1$。维数为$2n + 1$。
   - $C_n$且$n \geq 2$：短根是满足$i < j$的$\pm\varepsilon_i \pm \varepsilon_j$，所以$N_s = 2n(n - 1)$和$\theta_s = \varepsilon_1 + \varepsilon_2$。这里$\rho = (n, n - 1, \dots, 1)$，所以$\langle\rho, \theta_s\rangle = 2n - 1$和$m(0) = n - 1$。维数为$(n - 1)(2n + 1)$。
   - $F_4$：短根是$8$个根$\pm\varepsilon_i$以及$16$个带半整数坐标的根，所以$N_s = 24$。支配的是$\varepsilon_1$，因为$(\varepsilon_1, \rho)$是短根与$\rho$的内积中最大的一项。于是$\langle\rho, \varepsilon_1\rangle = 11$和$m(0) = 2$。维数为$26$。
   - $G_2$：$N_s = 6$和$\theta_s = 2\alpha_1 + \alpha_2$。由$(\alpha_1, \alpha_1) = 2$得$(\rho, \theta_s) = 2 + 3 = 5$，所以$\langle\rho, \theta_s\rangle = 5$和$m(0) = 1$。维数为$7$。
:::

::: solution exr:wchf-compute
1. `examples/A9/characters`中的函数`Freudenthal`和`Dimension`给出以下表格。$(a, b)$的轨道：$a, b > 0$时有$6$个元素；恰好有一个为$0$时有$3$个元素；$(0, 0)$时有$1$个元素。

   | $L(2, 2)$ | $(2, 2)$ | $(3, 0)$ | $(0, 3)$ | $(1, 1)$ | $(0, 0)$ |
   | --- | --- | --- | --- | --- | --- |
   | 轨道 | $6$ | $3$ | $3$ | $6$ | $1$ |
   | 重数 | $1$ | $1$ | $1$ | $2$ | $3$ |

   总和为$6 + 3 + 3 + 12 + 3 = 27$。

   | $L(3, 3)$ | $(3, 3)$ | $(4, 1)$ | $(1, 4)$ | $(2, 2)$ | $(3, 0)$ | $(0, 3)$ | $(1, 1)$ | $(0, 0)$ |
   | --- | --- | --- | --- | --- | --- | --- | --- | --- |
   | 轨道 | $6$ | $6$ | $6$ | $6$ | $3$ | $3$ | $6$ | $1$ |
   | 重数 | $1$ | $1$ | $1$ | $2$ | $2$ | $2$ | $3$ | $4$ |

   总和为$18 + 12 + 12 + 18 + 4 = 64$。
2. $\dim L(\omega_8) = 248$和$\dim L(\omega_1) = 3875$。
:::

::: solution exr:wchf-lean
```lean
import Mathlib

example :
    ((2 + 1) / 1 * ((2 + 1) / 1) * ((2 + 2 + 2) / 2) : ℚ) = 27 ∧
      ((3 + 1) / 1 * ((3 + 1) / 1) * ((3 + 3 + 2) / 2) : ℚ) = 64 := by
  constructor <;> norm_num
```

因子为$\langle\lambda + \rho, \alpha\rangle/\langle\rho, \alpha\rangle$，分别对应$\alpha_1$、$\alpha_2$和$\alpha_1 + \alpha_2$。策略`norm_num`计算两个有理数。
:::
