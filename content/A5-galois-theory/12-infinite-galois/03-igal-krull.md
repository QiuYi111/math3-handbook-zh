---
title: 无限伽罗瓦群与克鲁尔拓扑
---

对于$\overline{\mathbb{F}}_p$，其自同构是从有限子域中读出的。本节对任何正规且可分离的代数扩张也做同样的处理。它还赋予伽罗瓦群基本定理所需要的拓扑。

## 伽罗瓦群作为逆极限

代数扩张$L/K$无论有限与否，若它是正规的（@def:sepn-normal）且是可分的，就称为伽罗瓦扩张。这就是@def:ftgt-galois-extension，去掉了$L/K$有限这一条件。我们把$\operatorname{Aut}(L/K)$记作$\operatorname{Gal}(L/K)$。扩张$\overline{\mathbb{F}}_p/\mathbb{F}_p$、$\mathbb{Q}(\zeta_{p^k} : k \geq 1)/\mathbb{Q}$和$\overline{\mathbb{Q}}/\mathbb{Q}$（@ex:fext-algebraic-numbers）都是伽罗瓦扩张，其中$\zeta_{p^k} = e^{2\pi i/p^k}$。

::: proposition prop:igal-finite-pieces (有限伽罗瓦片段)
设$L/K$是伽罗瓦扩张，设$\mathcal{E}$是所有这样的中间域$E$的集合：$E/K$是有限伽罗瓦扩张。

1. 每一个$\alpha \in L$都在某个$E \in \mathcal{E}$中。
2. 若$E, E' \in \mathcal{E}$，则复合域$EE'$属于$\mathcal{E}$。
3. 每个$\sigma \in \operatorname{Gal}(L/K)$都把每个$E \in \mathcal{E}$映到自身。
:::

::: proof
1. 最小多项式$m_\alpha$是可分的，并且在$L$上完全分解，因为$L/K$是可分离且正规的。设$E$是它的根在$K$上生成的域。它是某个可分离多项式的分裂域，因此由@thm:ftgt-galois-equiv得$E \in \mathcal{E}$。

2. 这是@prop:ftgt-compositum的第二部分。

3. 把$E$写成$f \in K[x]$的分裂域。那么$\sigma$置换$f$在$L$中的根，因此$\sigma(E) \subseteq E$。从有限维空间$E$到它自身的单射$K$-线性映射是满射。
:::

::: lean prop:igal-finite-pieces
:::

由第 3 部分，限制给出同态$\operatorname{Gal}(L/K) \to \operatorname{Gal}(E/K)$，对每个$E \in \mathcal{E}$都有一个。按包含关系给$\mathcal{E}$排序。由第 2 部分，它是有向集，并且对每个$E \subseteq E'$，限制给出映射$\operatorname{Gal}(E'/K) \to \operatorname{Gal}(E/K)$。

::: theorem thm:igal-galois-limit (伽罗瓦群作为逆极限)
设$L/K$是伽罗瓦的。限制给出一个同构
$$ \operatorname{Gal}(L/K) \to \varprojlim_{E \in \mathcal{E}} \operatorname{Gal}(E/K) . $$
因此$\operatorname{Gal}(L/K)$是投射有限群。
:::

::: proof
这些限制$\sigma|_E$是相容的，并且限制保持乘积。若每个$\sigma|_E$都是恒等映射，则由@prop:igal-finite-pieces的第 1 部分，$\sigma$固定$L$。

设$(\sigma_E)$是相容族。对$\alpha \in L$，选择$E \ni \alpha$，并令$\sigma(\alpha) = \sigma_E(\alpha)$。若还有$\alpha \in E'$，则$\sigma_{EE'}$限制到$\sigma_E$和$\sigma_{E'}$上，因此两种选择一致。任意两个元素都包含在同一个$E$中，其中$\sigma_E$是域自同构。因此$\sigma$是保持$K$不变的同态，而族$(\sigma_E^{-1})$给出它的逆。
:::

::: lean thm:igal-galois-limit
:::

对于$\overline{\mathbb{F}}_p$，$\mathcal{E}$中的域是$\mathbb{F}_{p^n}$，该定理是@thm:igal-galois-fp。

## 扩展自同构

基本定理还需要更多：有限片段上的每个自同构都必须延拓到$L$上。我们在$L$可数时证明这一点。这涵盖了本章中的每一个扩张，只有一般的$K^{\mathrm{sep}}$例外，即@sec:igal-absolute的情形。可数域的代数扩张是可数的，因为多项式只有可数多个，而每个多项式只有有限多个根（@prop:card-countable-union）。

::: proposition prop:igal-extend (扩展嵌入)
设$L/K$是伽罗瓦扩张且$L$可数，并设$F$是中间域。每个固定$K$的同态$\rho \colon F \to L$都可以延拓成$L$的自同构。
:::

::: proof
把$L$的元素列出为$\alpha_1, \alpha_2, \dots$。设$M_n$是$m_{\alpha_1}\cdots m_{\alpha_n}$的根在$K$上生成的域。那么$M_1 \subseteq M_2 \subseteq \cdots$在$K$上都是有限伽罗瓦扩张，并且它们的并是$L$。

我们把$\rho$扩展到$FM_1$，再扩展到$FM_2$，依此类推，每一步都基于前一步进行扩展。假设$\tau$在域$A$上定义，满足$F \subseteq A$和$\beta \in L$。$\beta$关于$A$的最小多项式$g$整除$m_\beta$。因此$g^\tau$整除$m_\beta^\tau = m_\beta$，其根位于$L$。选取$g^\tau$在$L$中的一个根$\beta'$。由@thm:splf-extension可知，$\tau$可扩展至$A(\beta)$，且满足$\beta \mapsto \beta'$。依次添加$M_n$的有限多个生成元，将$\tau$从$FM_{n-1}$扩展到$FM_n$。

这些映射的并是保持$K$不变的同态$\sigma \colon L \to L$。如@prop:igal-finite-pieces的第 3 部分那样，它把每个$M_n$映入$M_n$，从而是映入$M_n$的满射。因此$\sigma$是满射到$L$上的。
:::

::: lean prop:igal-extend
:::

当$L$不可数时，同样的证明用佐恩引理（@thm:fld-zorn）代替归纳法即可进行。@thm:aclo-uniqueness的第 1 部分给出了这一论证。取$F = E \in \mathcal{E}$，该命题说明限制映射$\operatorname{Gal}(L/K) \to \operatorname{Gal}(E/K)$是满射。

## 克鲁尔拓扑

设 $G = \operatorname{Gal}(L/K)$。对于 $E \in \mathcal{E}$，写出 $N_E = \operatorname{Gal}(L/E)$，即限制到 $E$的核。它是正规子群，且当限制是满射时，$G/N_E \cong \operatorname{Gal}(E/K)$的阶为 $[E : K]$。

::: definition def:igal-krull (克鲁尔拓扑)
设$L/K$是伽罗瓦扩张，其群为$G$。子集$U \subseteq G$在**克鲁尔拓扑**中是开集，是指对每个$\sigma \in U$，都存在$E \in \mathcal{E}$使得$\sigma N_E \subseteq U$。子集是闭集，是指它的补集是开集。包含$A \subseteq G$的闭包$\overline{A}$是所有这样的$\sigma$组成的集合：每个$\sigma N_E$都与$A$相交。
:::

::: lean def:igal-krull
:::

集合$\sigma N_E$由那些在$E$上与$\sigma$一致的元素组成。因此，$\sigma$属于$A$的闭包，是指对每个有限片段$E$，$A$中都有某个元素与$\sigma$一致。对于子群$H$，这写作
$$ \overline{H} = \{\sigma \in G : \sigma|_E \in H|_E \text{ for every } E \in \mathcal{E}\} , $$
其中$H|_E$是$H$在$\operatorname{Gal}(E/K)$中的像。当$\overline{H} = H$时，子群是闭的。由@prop:igal-finite-pieces的第2部分，$N_E \cap N_{E'} = N_{EE'}$，这使得开集构成一个拓扑。

::: proposition prop:igal-closed-open (开子群与闭子群)
设$L/K$是伽罗瓦扩张，其伽罗瓦群为$G$，设$H$是子群。

1. $\overline{H}$是包含$H$的子群，且$\overline{\overline{H}} = \overline{H}$。如果$H \subseteq H'$，那么$\overline{H} \subseteq \overline{H'}$。
2. 对每个中间域$F$，无论它在$K$上是否有限，$\operatorname{Gal}(L/F)$都是闭的。
3. $H$是开子群当且仅当它包含某个$N_E$。开子群是闭的，且指数有限。
4. 有限指数的闭子群是开子群。
:::

::: proof
1. 如果$\sigma|_E, \tau|_E \in H|_E$，那么$(\sigma\tau^{-1})|_E \in H|_E$。如果$\sigma \in \overline{\overline{H}}$且$E \in \mathcal{E}$，则有$\tau \in \overline{H}$在$E$上与$\sigma$一致，且有$h \in H$在$E$上与$\tau$一致。最后一条由该公式得出。

2. 设$\sigma \in \overline{\operatorname{Gal}(L/F)}$且$\alpha \in F$。取$E \in \mathcal{E}$使得$\alpha \in E$，取$\tau \in \operatorname{Gal}(L/F)$使得$\tau|_E = \sigma|_E$。那么$\sigma(\alpha) = \tau(\alpha) = \alpha$。

3. 开子群$H$包含$1$，所以它包含某个$N_E$。反之，如果$N_E \subseteq H$，那么对每个$\sigma \in H$都有$\sigma N_E \subseteq H$。$H$的指数不超过$N_E$的指数，而后者不超过$\lvert\operatorname{Gal}(E/K)\rvert$。如果$\sigma \in \overline{H}$，则有$h \in H$在$E$上与$\sigma$一致，所以$\sigma \in hN_E \subseteq H$。

4. 设$\sigma_1 H, \dots, \sigma_r H$为除$H$以外的陪集，设$\tau \in H$。那么$\sigma_i^{-1}\tau \notin H = \overline{H}$。所以某个$\sigma_i^{-1}\tau N_{E_i}$不在$H$中，即$\tau N_{E_i}$不在$\sigma_i H$中。取$E = E_1\cdots E_r$，集合$\tau N_E$不在任何$\sigma_i H$中，所以$\tau N_E \subseteq H$。
:::

::: lean prop:igal-closed-open
:::

## 前有限整数环的开子群

取$L = \overline{\mathbb{F}}_p$，加上$G \cong \widehat{\mathbb{Z}}$。核$N_{\mathbb{F}_{p^n}}$是具有$a_n = 0$的家族集合。这是$n\widehat{\mathbb{Z}}$，即$n$的倍数（@exr:igal-finite-index）。所以开子群是包含某个$n\widehat{\mathbb{Z}}$的子群，基本开集是陪集$a + n\widehat{\mathbb{Z}}$。

陪集随着$n$在整除关系下增大而嵌套。2进部分的嵌套如@fig:igal-cosets所示。$2^k\mathbb{Z}_2$的每个陪集分裂成两个$2^{k+1}\mathbb{Z}_2$的陪集，每个元素是这条不断缩小的陪集链中的唯一点。

::: figure fig:igal-cosets {fig=a5-igal-cosets width=0.95}
$k = 0, \dots, 4$的$\mathbb{Z}_2$中$2^k\mathbb{Z}_2$的陪集，画成嵌套的条形。每条条形按其模$2^k$的剩余类标记，并分裂成两条，对应两个提升。标出的条形$0, 1, 3, 3, 11$收缩到元素$1/3$。
:::

子群$\langle\operatorname{Fr}\rangle = \{\operatorname{Fr}^k : k \in \mathbb{Z}\}$不是闭的。对每个族$(a_n)$和每个层级$n$，幂$\operatorname{Fr}^{a_n}$都与之在$\mathbb{F}_{p^n}$上一致。所以$\overline{\langle\operatorname{Fr}\rangle} = G$，但由@ex:igal-not-power知$\langle\operatorname{Fr}\rangle \neq G$。闭包为$G$的子群称为稠密子群。所以$\operatorname{Fr}$是$G$的拓扑生成元：它生成的群的闭包是$G$。

::: check chk:igal-krull
1. 设 $L = \overline{\mathbb{F}}_p$。哪些 $G$ 的元素位于开集 $\operatorname{Fr}\,N_{\mathbb{F}_{p^6}}$ 中？给出它们在第 2、3 和 6 层的族。
2. 子群$\{0\}$是$\widehat{\mathbb{Z}}$的开子群吗？是闭子群吗？
3. 为什么限制映射$\operatorname{Gal}(\overline{\mathbb{F}}_p/\mathbb{F}_p) \to \operatorname{Gal}(\mathbb{F}_{p^n}/\mathbb{F}_p)$的核的指数恰好是$n$？
:::
