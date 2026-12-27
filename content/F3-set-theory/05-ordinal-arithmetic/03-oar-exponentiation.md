---
title: 幂
---

幂是重复乘积，每遇到极限都取上确界。$\omega$的幂最重要：接下来的各节把每个序数写成$\omega$的幂之和。本节定义幂，给出它们的序型，并证明它们的运算律。

## 定义

::: definition def:oar-exponentiation (序数指数运算)
对于序数$\alpha$和$\beta$，幂$\alpha^\beta$通过关于$\beta$的递归定义。

1. $\alpha^0 = 1$;
2. $\alpha^{\beta + 1} = \alpha^\beta \cdot \alpha$;
3. 对于极限序数$\lambda$，若$\alpha > 0$，则$\alpha^\lambda = \sup \{\alpha^\beta : \beta < \lambda\}$；而$0^\lambda = 0$。

此运算称为**序数乘方**。
:::

::: lean def:oar-exponentiation
:::

情况$\alpha = 0$在情况3中很特殊。若取上确界，$0^\omega$会是$\sup \{1, 0, 0, \dots\} = 1$；而定义把它设为$0$，使得对每个$\beta > 0$，都有$0^\beta = 0$。

对于自然数，这就是通常的幂。情况3带来一个意外：

$$
2^\omega = \sup \{2^n : n < \omega\} = \omega .
$$

对每个自然数$n \ge 2$都成立：$n^\omega = \omega$。$\omega$本身的幂不断增大：$\omega^2 = \omega \cdot \omega$，$\omega^3 = \omega^2 \cdot \omega$，还有$\omega^\omega = \sup \{\omega^n : n < \omega\}$。在字典序中，第3章称为$\omega^2$的$\mathbb{N} \times \mathbb{N}$的序型，由@prop:oar-mul-type可知是$\omega \cdot \omega$。因此那个名称也是一个真正的等式。

## 幂作为序类型

幂的类型是一组函数。设$\alpha$和$\beta$是序数。函数$f : \beta \to \alpha$具有*有限支撑*，如果$f(x) \ne 0$只对有限多个$x \in \beta$成立。设$F(\beta, \alpha)$是这些函数构成的集合。对于$F(\beta, \alpha)$中的不同函数$f \ne g$，集合$\{x : f(x) \ne g(x)\}$是有限非空的，因此它有一个最大元$x$。令

$$
f < g \iff f(x) < g(x) \text{ at the greatest } x \text{ with } f(x) \ne g(x).
$$ {#eq:oar-finite-support}

这是一个严格的线性序。比较用数字书写的数：在两个数不同的最高位上，该位的数字决定哪个数更大。这里$\beta$表示各位位置，$\alpha$表示各位数字。

::: proposition prop:oar-finite-support (幂作为有限支撑的函数)
对于序数$\alpha$和$\beta$，集合$F(\beta, \alpha)$配备顺序@eq:oar-finite-support构成类型为$\alpha^\beta$的良序。
:::

::: proof
一个与序数同构的线性序是良序，因此只需确定其类型。对于$\alpha = 0$，集合$F(\beta, 0)$在$\beta = 0$时有一个元素，即空函数，在$\beta > 0$时没有元素。这与$0^0 = 1$和$0^\beta = 0$一致。设$\alpha > 0$。我们对$\beta$进行归纳。

1. 集合$F(0, \alpha)$有一个元素，且$\alpha^0 = 1$。
2. 一个函数$f \in F(\beta + 1, \alpha)$是数对：它的值$f(\beta)$及其在$\beta$上的限制。顺序@eq:oar-finite-support先比较$f(\beta)$，再比较限制。因此$F(\beta + 1, \alpha)$与$F(\beta, \alpha) \otimes \alpha$同构，类型为$\alpha^\beta \cdot \alpha = \alpha^{\beta + 1}$，依据@prop:oar-mul-type。
3. 设$\lambda$为极限序数。对$\gamma < \lambda$，令$I_\gamma$为满足以下条件的$f \in F(\lambda, \alpha)$构成的集合：对每个$x \ge \gamma$，都有$f(x) = 0$；限制到$\gamma$上，是从$I_\gamma$到$F(\gamma, \alpha)$的同构。集合$I_\gamma$是初始段。事实上，设$g < f$满足$f \in I_\gamma$，令$x$为它们最大的不同位置。则$f(x) > g(x) \ge 0$，所以$x < \gamma$；而在$x$之上，函数$g$等于$f$，后者从$\gamma$起就是$0$。每个$f$都属于某个$I_\gamma$：它的支集有限，因此有最大元素$m$，且$m + 1 < \lambda$。由@lem:oar-union，类型为$\sup \{\alpha^\gamma : \gamma < \lambda\} = \alpha^\lambda$。
:::

当$\beta = n$有限时，$F(n, \omega)$中的函数是自然数的列表$(k_0, \dots, k_{n - 1})$，从最后一项开始比较。因此，$\omega^n$是$\mathbb{N}^n$在这种顺序下的类型。@fig:oar-finite-support展示了$\omega^3$的情况。当$\beta = \omega$时，集合$F(\omega, \omega)$包含从某个位置起恒为$0$的自然数序列，其类型为$\omega^\omega$。

::: figure fig:oar-finite-support {fig=f3-oar-finite-support width=0.95}
序数$\omega^3$作为自然数列表$(k_0, k_1, k_2)$，先按$k_2$比较，再按$k_1$比较，最后按$k_0$比较。每个区块包含$k_2$取某个值的所有列表；在区块内，每一行包含$k_1$取某个值的所有列表；沿每一行，$k_0$递增。图中只画出了首项的值。
:::

## 指数运算的法则

::: proposition prop:oar-exp-laws (指数运算定律)
对所有序数 $\alpha$、$\beta$ 和 $\gamma$：

1. $\alpha^1 = \alpha$、$1^\beta = 1$和$0^\beta = 0$用于$\beta > 0$；
2. $\alpha^{\beta + \gamma} = \alpha^\beta \cdot \alpha^\gamma$;
3. $(\alpha^\beta)^\gamma = \alpha^{\beta \cdot \gamma}$;
4. 如果$\alpha > 1$和$\beta < \gamma$，那么$\alpha^\beta < \alpha^\gamma$；
5. 如果 $\alpha \le \alpha'$，那么 $\alpha^\beta \le \alpha'^\beta$；
6. 如果 $\alpha > 1$，那么 $\beta \le \alpha^\beta$；
7. 若$\alpha > 0$，则对非空序数集$S$，$\alpha^{\sup S} = \sup \{\alpha^\beta : \beta \in S\}$成立。
:::

::: proof
第一部分是对$\beta$的简单归纳。对于第4部分，定义中的情况2以及@prop:oar-mul-laws的第4部分给出$\alpha^{\delta + 1} = \alpha^\delta \cdot \alpha > \alpha^\delta \cdot 1 = \alpha^\delta$。现在对$\gamma$作归纳，证明$\beta < \gamma$蕴含$\alpha^\beta < \alpha^\gamma$。若$\gamma = \delta + 1$，则$\beta \le \delta$；又由当$\beta < \delta$时的假设可得$\alpha^\beta \le \alpha^\delta < \alpha^{\delta + 1}$。若$\gamma$是极限序数，则$\beta + 1 < \gamma$，且$\alpha^\beta < \alpha^{\beta + 1} \le \alpha^\gamma$。

第7部分由第4部分推出：@prop:oar-add-laws的第7部分由其第3部分推出；对于$\alpha = 1$，两边都是$1$。第6部分是对$\beta$的归纳：若$\beta \le \alpha^\beta$，则由第4部分得$\beta < \alpha^{\beta + 1}$，所以$\beta + 1 \le \alpha^{\beta + 1}$；而对于极限$\lambda$，每个$\xi < \lambda$都有$\xi \le \alpha^\xi \le \alpha^\lambda$，所以$\lambda \le \alpha^\lambda$。第5部分是对$\beta$的归纳，使用了@prop:oar-mul-laws的第4和第6部分。

对于第2部分，固定$\alpha > 0$和$\beta$，对$\gamma$作归纳。当$\gamma = 0$时，两边都是$\alpha^\beta$。在后继步骤中，

$$
\alpha^{\beta + \gamma + 1} = \alpha^{\beta + \gamma} \cdot \alpha = \alpha^\beta \cdot \alpha^\gamma \cdot \alpha = \alpha^\beta \cdot \alpha^{\gamma + 1} ,
$$

由乘法的结合律可得。若$\lambda$是极限序数，则由@prop:oar-add-laws的第7部分，序数$\beta + \lambda$是满足$\xi < \lambda$的$\beta + \xi$的上确界。再结合本命题第7部分和@prop:oar-mul-laws的第8部分，可得

$$
\alpha^{\beta + \lambda} = \sup_{\xi < \lambda} \alpha^{\beta + \xi} = \sup_{\xi < \lambda} \alpha^\beta \cdot \alpha^\xi = \alpha^\beta \cdot \sup_{\xi < \lambda} \alpha^\xi = \alpha^\beta \cdot \alpha^\lambda .
$$

对于 $\alpha = 0$，除非满足 $\beta = \gamma = 0$，否则第2部分的两边都是 $0$，此时两边均为 $1$。第3部分以相同方式对 $\gamma$ 进行归纳，其在后继步骤中使用第2部分：$(\alpha^\beta)^{\gamma + 1} = \alpha^{\beta \cdot \gamma} \cdot \alpha^\beta = \alpha^{\beta \cdot \gamma + \beta} = \alpha^{\beta \cdot (\gamma + 1)}$。
:::

::: lean prop:oar-exp-laws
:::

由第4部分和第7部分可知，映射$\beta \mapsto \alpha^\beta$对$\alpha > 1$而言是正规函数。自然数的一条定律不成立：$(\alpha \cdot \beta)^\gamma$不一定等于$\alpha^\gamma \cdot \beta^\gamma$。例如，

$$
(\omega \cdot 2)^2 = \omega \cdot 2 \cdot \omega \cdot 2 = \omega \cdot (2 \cdot \omega) \cdot 2 = \omega \cdot \omega \cdot 2 = \omega^2 \cdot 2 ,
$$

而$\omega^2 \cdot 2^2 = \omega^2 \cdot 4$。

::: check chk:oar-exponentiation
1. 计算$3^\omega$、$3^{\omega + 1}$和$\omega^{1 + \omega}$。
2. $F(3, \omega)$中的哪个函数表示序数$\omega^2 \cdot 4 + \omega \cdot 7 + 1$？
3. $(\omega^\omega)^\omega$等于$\omega^{\omega^2}$还是等于$\omega^{\omega^\omega}$？
:::
