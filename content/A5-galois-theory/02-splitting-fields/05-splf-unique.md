---
title: 分裂域的唯一性
---

克罗内克构造中有选择：先用哪个不可约因式，以及把哪个根称为$\alpha_1$。在$\mathbb{Q}$上，我们也可以取$\mathbb{C}$中的根。本节说明所有这些选择都给出同构的域。证明对每个根重复@thm:splf-extension，分三步：

1. 把$f$的一个不可约因式$p$（其次数至少为 2）的一个根$\alpha$添入；
2. 用@thm:splf-extension把$\sigma$延拓到$K(\alpha)$，最多有$\deg p$种方式；
3. 对更大的基域$K(\alpha)$上的$L$用归纳法，其次数$[L : K(\alpha)]$更小。

::: theorem thm:splf-uniqueness (分裂域的唯一性)
设$\sigma \colon K \to K'$是域的同构，且$f \in K[x]$的次数至少为1。设$L$是$f$在$K$上的分裂域，$L'$是$f^\sigma$在$K'$上的分裂域。则：

1. $\sigma$延伸为一个同构 $L \to L'$；
2. 将 $L \to L'$ 延拓到 $\sigma$ 的同构个数最多为 $[L : K]$；
3. 当$f^\sigma$在$L'$中的根互异时，这个数等于$[L : K]$。
:::

::: proof
对$[L : K]$归纳。若$[L : K] = 1$，则$L = K$，且$f$在$K$上分裂，形如$c\prod(x - \alpha_i)$。于是$f^\sigma = \sigma(c)\prod(x - \sigma(\alpha_i))$在$K'$上分裂。由于$L'$在$K'$上由根$\sigma(\alpha_i)$生成，$L' = K'$。所以$\sigma$本身是唯一的延拓，三部分都成立。

设$[L : K] > 1$。$f$在$L$中有一个根不在$K$中，因为$L$由这些根生成。这个根的最小多项式$p$是$f$的一个不可约因式，次数为$d \geq 2$。取$p$的一个根$\alpha \in L$。多项式$p^\sigma$整除$f^\sigma$，所以它在$L'$上分裂（@prop:splf-split-factors）。设$\alpha'_1, \dots, \alpha'_r$是它在$L'$中的不同根，于是$1 \le r \le d$。

由@thm:splf-extension，每个$\alpha'_j$给出一个延拓$\sigma$的同构$\tau_j \colon K(\alpha) \to K'(\alpha'_j)$。现在$L$是$f$在$K(\alpha)$上的分裂域，因为它在$K(\alpha)$上由同样的根生成。同样，$L'$是$f^{\tau_j} = f^\sigma$在$K'(\alpha'_j)$上的分裂域。由扩域塔公式，$[L : K(\alpha)] = [L : K]/d < [L : K]$。因此由归纳法，每个$\tau_j$可延拓为同构$L \to L'$，这就证明了第1部分。它最多有$[L : K]/d$种延拓方式，当$f^\sigma$的根互异时取等号。

每个延拓$\sigma$的同构$\rho \colon L \to L'$都把$\alpha$映到$p^\sigma$的一个根，因此它恰好是某一个$\tau_j$的延拓。所以$\sigma$的延拓个数至多为
$$ r \cdot \frac{[L : K]}{d} \le d \cdot \frac{[L : K]}{d} = [L : K] . $$
当$f^\sigma$的根互异时，它的因式$p^\sigma$的根也互异。于是$r = d$，上述每个计数都取等号，这个数为$[L : K]$。
:::

::: lean thm:splf-uniqueness
:::

::: corollary cor:splf-unique-over-k (同一个域上的分裂域)
$f \in K[x]$在$K$上的任意两个分裂域$L_1$和$L_2$是同构的，且存在固定$K$中每个元素的同构。
:::

::: proof
对@thm:splf-uniqueness取$K' = K$，且$\sigma$为恒等映射，则$f^\sigma = f$。
:::

::: lean cor:splf-unique-over-k
:::

所以可以说$f$在$K$上的分裂域，只要记住两个副本之间的同构不唯一。对于$\mathbb{Q}$上的$f$，我们取$\mathbb{C}$中的那个副本。

::: example ex:splf-two-routes (得到 x³ − 2 的分裂域的两条途径)
克罗内克构造可以从任意一个根开始。从$\theta = \sqrt[3]{2}$开始得到扩域塔$\mathbb{Q} \subset \mathbb{Q}(\theta) \subset \mathbb{Q}(\theta, \omega)$；从$\omega\theta$开始得到$\mathbb{Q} \subset \mathbb{Q}(\omega\theta) \subset \mathbb{Q}(\omega\theta, \theta)$，它是$\mathbb{C}$中的同一个域。从$x^3 - 2$的一个抽象根$t$开始，得到@ex:splf-kronecker-cbrt2中的域$K_2$。推论说明$K_2 \cong \mathbb{Q}(\theta, \omega)$。定理说明了更多：恰好有$6 = [K_2 : \mathbb{Q}]$个这样的同构，因为$x^3 - 2$的根互异。
:::

第2部分的计数是伽罗瓦理论的开端。当$L' = L$时，保持$K$不变的$L \to L$构成一个群，第2部分对这个群的阶作了界。这个群是下一节的主题。

::: pitfall pit:splf-not-canonical (这个同构不是唯一确定的。)
两个分裂域是同构的，但没有首选的同构。域$\mathbb{Q}(\theta, \omega)$自身有六个保持$\mathbb{Q}$不变的同构，任何其中一个与同构$K_2 \to \mathbb{Q}(\theta, \omega)$复合都会得到另一个。因此，“在$K_2$中的$x^3 - 2$的根$t$”并不对应于一个特定的复立方根。它可能被映射到三个立方根中的任意一个。
:::

::: check chk:splf-unique
1. 在证明中，为什么$L$是一元多项式$f$在$K(\alpha)$上的分裂域？
2. 设$f = (x^2 - 2)^2$。有多少个同构$\mathbb{Q}(\sqrt 2) \to \mathbb{Q}(\sqrt 2)$固定$\mathbb{Q}$？与定理给出的上界比较。
3. 在$\mathbb{F}_2$上，多项式$x^2 + x + 1$的分裂域是$\mathbb{F}_4$。有多少个同构$\mathbb{F}_4 \to \mathbb{F}_4$固定$\mathbb{F}_2$？
:::
