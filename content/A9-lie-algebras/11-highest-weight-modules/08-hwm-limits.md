---
title: 超越有限维
---

$\mathfrak{sl}_2$ 的 Verma 模的子模仍是 Verma 模。对于更大的代数，Verma 模之间的映射也已知道。本节证明初步的事实，并陈述两个主要定理。

## Verma 模之间的映射

::: proposition prop:hwm-verma-injective (映射是单射) {lean="none: Mathlib has no Verma modules and no PBW theorem"}
设 $\lambda, \mu \in H^*$。每个非零同态 $M(\mu) \to M(\lambda)$ 都是单射。若存在这样的同态，则 $\mu \leq \lambda$。
:::

::: proof
设 $\varphi$ 是这样的同态。由 @prop:hwm-verma-free，有 $\varphi(v_\mu) = uv_\lambda$，其中 $u \in U(\mathfrak{n}^-)$。由于 $v_\mu$ 生成 $M(\mu)$，故 $u \neq 0$。$M(\mu)$ 的每个元素都可以写成 $u'v_\mu$，其中 $u' \in U(\mathfrak{n}^-)$，它的像是 $u'uv_\lambda$。若 $u' \neq 0$，则由 @cor:pbw-domain 得 $u'u \neq 0$，所以像不是 $0$。第二个结论成立，因为 $\mu$ 是 $M(\lambda)$ 的权。
:::

由 @lem:hwm-simple-step 可知，当 $\lambda(h_\alpha)$ 是单根 $\alpha$ 对应的整数 $\geq 0$ 时，这样的映射存在：得到 $M(\lambda - (m + 1)\alpha) \subseteq M(\lambda)$，其中 $m = \lambda(h_\alpha)$。为了看清规律，令
$$ \rho = \tfrac12\sum_{\beta \in \Phi^+} \beta . $$ {#eq:hwm-rho}
对于$\mathfrak{sl}_2$这是$\rho = \tfrac12\alpha$，所以$\rho(h) = 1$。对于$\mathfrak{sl}_3$它是$\rho = \alpha_1 + \alpha_2$，并且$\rho(h_{\alpha_1}) = \rho(h_{\alpha_2}) = 2 - 1 = 1$。

一般地，对每个单根 $\alpha$ 都有 $\rho(h_\alpha) = 1$。映射 $s_\alpha$ 置换除 $\alpha$ 外的正根（@lem:wgrp-simple-permutes），并把 $\alpha$ 送到 $-\alpha$。由此得到 $s_\alpha(\rho) = \rho - \alpha$，并且 $\rho(h_\alpha) = 1$。所以上面的子模的最高权为
$$ \lambda - (\lambda + \rho)(h_\alpha)\,\alpha = s_\alpha(\lambda + \rho) - \rho . $$ {#eq:hwm-dot}
右端对每个正根 $\alpha$ 都有意义。当 $\mathfrak{sl}_2$ 时，它是反射 $\lambda \mapsto -\lambda - 2$。

## 两个定理

对 $\lambda, \mu \in H^*$ 和 $\alpha \in \Phi^+$，若 $(\lambda + \rho)(h_\alpha)$ 是整数 $\geq 1$ 且 $\mu = s_\alpha(\lambda + \rho) - \rho$，则称 $\mu$ 比 $\lambda$ 低一步。若存在从 $\lambda$ 到 $\mu$ 的这样一串步骤（对适当的 $\alpha$），就记作 $\mu \preceq \lambda$。这串步骤可以为空。

我们陈述两个定理，不给出证明。

Verma定理@verma1968指出：若$\mu \preceq \lambda$，则存在非零同态$M(\mu) \to M(\lambda)$，且它在相差一个因子的意义下唯一。由@prop:hwm-verma-injective可知它是单射。因此，$M(\lambda)$中恰好包含一个同构于$M(\mu)$的子模。

伯恩斯坦、盖尔范德与盖尔范德的一个定理@bernstein1971给出逆命题：若存在非零同态$M(\mu) \to M(\lambda)$，则$\mu \preceq \lambda$。他们还证明了更多内容。每个Verma模都有一条有限的子模链，其商模都是不可约的。每个商模都是某个$L(\mu)$，并且$L(\mu)$作为$M(\lambda)$的商模出现，当且仅当$\mu \preceq \lambda$。

这两个定理对$\mathbb{C}$上任意半单$\mathfrak{g}$以及所有$\lambda, \mu \in H^*$都成立。证明见@etingof2024中的引理15.9以及定理15.11和20.13。@exr:hwm-verma-maps证明了Verma定理中关于$\mathfrak{sl}_3$的存在性部分。

::: example ex:hwm-six ($\mathfrak{sl}_3$的六个Verma模$M(0)$)
设$\mathfrak{g} = \mathfrak{sl}_3$且$\lambda = 0$，于是$\lambda + \rho = \rho = \alpha_1 + \alpha_2$。把含三个反射的步骤尽可能重复，就得到这些权重
$$ 0, \quad -\alpha_1, \quad -\alpha_2, \quad -2\alpha_1 - \alpha_2, \quad -\alpha_1 - 2\alpha_2, \quad -2\alpha_1 - 2\alpha_2 . $$
经过$\rho$的平移后，它们就是六个根，因此这是六个不同的权重。由这两个定理可知，$M(0)$中恰好包含以这些权重为最高权重的六个Verma模。在$-2\alpha_1 - 2\alpha_2$处，没有$(\mu + \rho)(h_\alpha)$为正，因此$M(-2\alpha_1 - 2\alpha_2)$不可约。
:::

## 这些模构成的范畴

Verma模及其商模所在的范畴，是伯恩斯坦、盖尔范德与盖尔范德引入的一类模构成的范畴，称为范畴$\mathcal{O}$。它的对象是$\mathfrak{g}$-模$V$，满足三个性质@etingof2024。

- $V$由有限个向量生成。
- $V$是其权重空间的直和。
- 存在有限个$\lambda_1, \dots, \lambda_r \in H^*$，使得$V$的每一个权$\mu$都满足$\mu \leq \lambda_i$，对应某个$i$。

由@thm:hwm-structure可知，每一个最高权模都是一个对象，具有$r = 1$。

每个不可约对象$V$都形如某个$L(\lambda)$。这是因为：第三条性质保证在给定权重之上只有有限多个权重，所以$V$有最高权重$\lambda$。$V_\lambda$中的任意非零向量都是最高权重向量，并且生成$V$。

## 无限维代数

这一构造需要类似@eq:hwm-triangular的分解、PBW定理，以及权重上的一个序。它不需要$\dim \mathfrak{g}$有限。Kac-Moody代数有这样的分解，并且可能有无穷多个正根。它们也有Verma模，以及同类型的不可约商模$L(\lambda)$，见@kac1990第9章。A20卷讨论这类代数。

::: check chk:hwm-limits
1. 设$\mathfrak{g} = \mathfrak{sl}_2$。哪些$\lambda$能使存在满足$\mu \preceq \lambda$的$\mu \neq \lambda$？与@prop:hwm-sl2-verma比较。
2. 对$\mathfrak{sl}_3$，设$\lambda(h_{\alpha_1}) = \lambda(h_{\alpha_2}) = -\tfrac12$。可以沿哪个正根从$\lambda$向下走一步？会到达哪个权重？
:::
