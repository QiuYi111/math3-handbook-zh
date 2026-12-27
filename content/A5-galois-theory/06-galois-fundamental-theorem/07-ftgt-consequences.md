---
title: 直接推论
---

基本定理把关于域的问题转化为关于有限群的问题。本节三次使用它。它用Sylow定理证明了代数基本定理。它完成了第3章在@sec:rcc-converse中留下未解决的可构造数判别准则。它还计算了由两个较小域构成的域的Galois群。

## 代数基本定理

S23 指出，每一个非常数的复系数多项式都有一个复数根（@thm:fta-fundamental）。下面给出一个证明：只用分析中的两个事实，其余部分都交给群论。

1. 一个实系数奇次多项式必有实根。当$\lvert x\rvert$很大时，其符号与最高次项相同，因此取到正负两种符号，由中间值定理（N1，@thm:intermediate-value）可知存在一个根。
2. 每一个复数都有一个复平方根：$re^{i\varphi}$的平方根是$\sqrt r\,e^{i\varphi/2}$。

由第一个事实可知，$\mathbb{R}$没有奇数次扩张$m > 1$。根据本原元定理（@thm:sepn-primitive-element），这样的扩张$E$必为$\mathbb{R}(\alpha)$，其中$\alpha$是某个元素。$\alpha$的最小多项式是奇数次不可约多项式$m$。由第一个事实，它有实根，所以$m = 1$。由第二个事实，$\mathbb{C}$没有二次扩张。根据@thm:rcc-tower之前的说明，这样的扩张必形如$\mathbb{C}(\sqrt d)$，其中$d \in \mathbb{C}$；而$d$中已经有$\mathbb{C}$的平方根。

::: theorem thm:ftgt-fta (代数基本定理)
每一个非常数多项式$f \in \mathbb{C}[x]$在$\mathbb{C}$中都有一个根。
:::

::: proof
设$E$是$f$关于$\mathbb{C}$的分裂域。只需证明：$\mathbb{C}$的每个有限扩张$E$都等于$\mathbb{C}$本身。

由塔律，$E/\mathbb{R}$是有限扩张。又因特征为0，它是可分扩张。设$L$是$E/\mathbb{R}$的一个正规闭包（@def:sepn-normal-closure）。由@sec:ftgt-galois末尾的结论，$L/\mathbb{R}$是伽罗瓦扩张，且$\mathbb{R} \subset \mathbb{C} \subseteq E \subseteq L$。设$G = \operatorname{Gal}(L/\mathbb{R})$，并写$\lvert G\rvert = 2^km$，其中$m$为奇数。

由第一个Sylow定理（A3，@thm:syl-first），$G$有一个阶为$2^k$的子群$P$。由@thm:ftgt-fundamental，其固定域$L^P$关于$\mathbb{R}$的次数为$[G : P] = m$。这个次数是奇数，所以$m = 1$，且$G$是一个2-群。

现在设$H = \operatorname{Gal}(L/\mathbb{C})$。它是$G$的子群，阶为$2^{k-1}$，因为$[\mathbb{C} : \mathbb{R}] = 2$。假设$k \geq 2$。由@prop:jh-p-group-series，$H$有一个指数为2的子群$H_1$。其固定域$L^{H_1}$关于$\mathbb{C}$的次数为$[H : H_1] = 2$，这是不可能的。所以$k = 1$且$L = \mathbb{C}$。由$E \subseteq L$，得$E = \mathbb{C}$。
:::

::: lean thm:ftgt-fta
:::

@fig:ftgt-fta画出了证明的两部分。分析只用在那两个事实中。Sylow定理把次数中的奇数部分降到$\mathbb{R}$处，此处它必须消失；而剩下的2-群需要$\mathbb{C}$有一个二次扩张。

::: figure fig:ftgt-fta {fig=a5-ftgt-fta width=0.7}
@thm:ftgt-fta的证明可在伽罗瓦扩张$L$中看成$\mathbb{R}$上方的两个塔，其中$\lvert\operatorname{Gal}(L/\mathbb{R})\rvert = 2^km$，$m$为奇数。右图：一个Sylow 2-子群的固定域$L^P$关于$\mathbb{R}$的次数为奇数$m$，所以$m = 1$。左图：$\mathbb{C}$上次数为2的域$E'$应来自一个指数为2的子群，但这样的子群不存在，所以$L = \mathbb{C}$。
:::

## 可构造数

@sec:rcc-converse未加证明地指出，一个数可构造当且仅当它的最小多项式的分裂域的次数是 2 的幂。基本定理给出了证明。

::: theorem thm:ftgt-constructible-2group (可构造数与2-群) {lean="none: the proof rests on the link between the steps of ruler and compass and quadratic extensions, which is long and left to a later pass"}
设 $z \in \mathbb{C}$ 关于 $\mathbb{Q}$ 是代数的，且 $L \subset \mathbb{C}$ 是其最小多项式关于 $\mathbb{Q}$ 的分裂域。则 $z$ 是可构造的，当且仅当 $[L : \mathbb{Q}]$ 是 2 的幂，即当 $\operatorname{Gal}(L/\mathbb{Q})$ 是一个 2-群。
:::

::: proof
假设$[L : \mathbb{Q}] = 2^k$，并令$G = \operatorname{Gal}(L/\mathbb{Q})$。由于$L/\mathbb{Q}$是伽罗瓦扩张，$\lvert G\rvert = 2^k$。由@prop:jh-p-group-series，存在子群$G = G_0 \supseteq G_1 \supseteq \dots \supseteq G_k = \{1\}$满足$\lvert G_i\rvert = 2^{k-i}$。令$K_i = L^{G_i}$。由@thm:ftgt-fundamental，$\mathbb{Q} = K_0 \subset K_1 \subset \dots \subset K_k = L$且$[L : K_i] = 2^{k-i}$，所以每一步的次数都是2。这是一个二次扩张塔，最上面是$z \in L$，所以由@thm:rcc-tower，$z$可构造。

反过来，设$z$可构造。由@thm:rcc-tower，$\mathbb{C}$中存在塔$\mathbb{Q} = K_0 \subset \dots \subset K_n$，满足$z \in K_n$和$K_i = K_{i-1}(\alpha_i)$，其中$\alpha_i^2 = d_i \in K_{i-1}$。设$M \subset \mathbb{C}$是如下乘积关于$\mathbb{Q}$的分裂域：该乘积由$m_{\alpha_1}, \dots, m_{\alpha_n}$中互不相同的多项式相乘得到。它在$\mathbb{Q}$上是伽罗瓦扩张；令$G = \operatorname{Gal}(M/\mathbb{Q})$。由@prop:ftgt-orbit-minpoly，$m_{\alpha_i}$的根恰为$\sigma(\alpha_i)$，其中$\sigma \in G$，所以这些根生成$M$。

令$F_i = \mathbb{Q}(\sigma(\alpha_j) : \sigma \in G, \ j \leq i)$，于是$F_0 = \mathbb{Q}$且$F_n = M$。元素$d_i$是$\alpha_1, \dots, \alpha_{i-1}$中系数为有理数的多项式。因此$\sigma(d_i)$是把该多项式中的变量换成$\sigma(\alpha_1), \dots, \sigma(\alpha_{i-1})$所得的同一个多项式，它在$F_{i-1}$中。每个$\sigma(\alpha_i)$都是$\sigma(d_i)$的一个平方根。因此$F_i$可由$F_{i-1}$逐个添加平方根得到，且每一步的次数为1或2。所以$[M : \mathbb{Q}]$是2的幂。

域$M$对$\mathbb{Q}$是正规的，并且包含$z \in K_n$，因此它包含$z$的最小多项式的每一个根，以及$L \subseteq M$。由塔法则可知，$[L : \mathbb{Q}]$整除$[M : \mathbb{Q}]$，所以它是2的幂。
:::

该定理回答了单靠次数无法回答的问题。$x^4 - x - 1$的一个根的次数为4。第10章表明，它的分裂域的群是$S_4$，阶为24，所以该根不可构造。另一方面，$x^4 - 4x^2 + 2$的一个根是$\sqrt{2 + \sqrt 2} = 2\cos(\pi/8)$。它的分裂域$\mathbb{Q}(\sqrt{2 + \sqrt 2})$的次数为4，这与用两次平方根构造的结果一致。

## 复合域

当两个伽罗瓦扩张结合在一起时，它们的群也会合并。下一条命题是工具，第7章和第8章经常使用它。

::: proposition prop:ftgt-compositum (复合域的伽罗瓦群) {lean="none: the proof is long and is left to a later pass"}
设$K \subseteq L$和$K \subseteq F$是一个公共域中的子域，其中$L/K$为有限伽罗瓦扩张。

1. $LF/F$是伽罗瓦扩张，且限制映射$\sigma \mapsto \sigma|_L$是一个同构$\operatorname{Gal}(LF/F) \to \operatorname{Gal}(L/L \cap F)$。特别地，$[LF : F] = [L : L \cap F]$。
2. 如果$F/K$也是有限伽罗瓦扩张，那么$LF/K$是伽罗瓦扩张，且$\sigma \mapsto (\sigma|_L, \sigma|_F)$是单射同态$\operatorname{Gal}(LF/K) \to \operatorname{Gal}(L/K) \times \operatorname{Gal}(F/K)$。它是满射，当且仅当$L \cap F = K$。
:::

::: proof
1. 由@thm:ftgt-galois-equiv，$L$是可分多项式$f \in K[x]$关于$K$的分裂域。于是$LF$在$F$上由$f$的根生成，所以它是$f$关于$F$的分裂域，从而$LF/F$是伽罗瓦扩张。每个$\sigma \in \operatorname{Gal}(LF/F)$固定$K$，并置换$f$的根，而这些根生成$L$，所以$\sigma(L) = L$且$\sigma|_L \in \operatorname{Gal}(L/K)$。限制是一个同态。若$\sigma|_L = 1$，则$\sigma$固定$L$和$F$，从而固定$LF$，所以$\sigma = 1$。

设$H$是像。我们证明$L^H = L \cap F$。$F$中每个元素都被每个$\sigma$固定，所以$L \cap F \subseteq L^H$。反之，若$a \in L$被$H$固定，则对每个$\sigma \in \operatorname{Gal}(LF/F)$，有$\sigma(a) = \sigma|_L(a) = a$。对$LF/F$应用@thm:ftgt-galois-equiv中的条件（d），得$a \in F$。所以$L^H = L \cap F$；再由@thm:ftgt-fundamental，得$H = \operatorname{Gal}(L/L \cap F)$。次数由条件（c）得出。

2. 设$L$和$F$分别是可分多项式$f$和$g$关于$K$的分裂域。则$LF$是如下多项式的分裂域：它是$fg$中互不相同的不可约因子的乘积，且可分。因此$LF/K$是伽罗瓦扩张。与第1部分相同，每个$\sigma \in \operatorname{Gal}(LF/K)$把$L$映到$L$，把$F$映到$F$。所以该映射有定义，且是同态。核中的元素固定$L$和$F$，所以是恒等映射。由第1部分和塔律，
$$ [LF : K] = [LF : F][F : K] = [L : L \cap F][F : K] . $$
这个映射是满射当且仅当$[LF : K] = [L : K][F : K]$，也就是当且仅当$[L : L \cap F] = [L : K]$，也就是当且仅当$L \cap F = K$。
:::

::: example ex:ftgt-compositum (两个复合域)
1. 设$L = \mathbb{Q}(\sqrt 2, \sqrt 3)$，$F = \mathbb{Q}(\sqrt 5)$。由@prop:ftgt-v4，$L$的二次子域是$\mathbb{Q}(\sqrt 2)$、$\mathbb{Q}(\sqrt 3)$和$\mathbb{Q}(\sqrt 6)$，其中没有一个等于$\mathbb{Q}(\sqrt 5)$。因此$L \cap F = \mathbb{Q}$；再由第2部分，$\operatorname{Gal}(\mathbb{Q}(\sqrt 2, \sqrt 3, \sqrt 5)/\mathbb{Q}) \cong V_4 \times \mathbb{Z}/2$，其阶为8。
2. 设$L = \mathbb{Q}(\omega)$，$F = \mathbb{Q}(\sqrt[3]{2})$。它们的次数2和3互素，所以由塔律得$L \cap F = \mathbb{Q}$。由第1部分，$\operatorname{Gal}(\mathbb{Q}(\sqrt[3]{2}, \omega)/\mathbb{Q}(\sqrt[3]{2})) \cong \operatorname{Gal}(\mathbb{Q}(\omega)/\mathbb{Q})$，其阶为2。这里$F$不是$\mathbb{Q}$上的伽罗瓦扩张，而第1部分并不要求它是。
:::

::: pitfall pit:ftgt-compositum-not-product (乘积需要交为平凡子域)
$\mathbb{Q}(\sqrt 2)$和$\mathbb{Q}(\sqrt 2, \sqrt 3)$关于$\mathbb{Q}$是伽罗瓦扩张，其伽罗瓦群的阶分别为2和4。它们的复合域是$\mathbb{Q}(\sqrt 2, \sqrt 3)$，次数为4，而非8。交域是$\mathbb{Q}(\sqrt 2)$，不是$\mathbb{Q}$，因此第2部分的映射不是满射。
:::

::: check chk:ftgt-consequences
1. 在@thm:ftgt-fta的证明中，为什么$[L^P : \mathbb{R}]$的次数是奇数？
2. $2\cos(2\pi/7)$是否可构造？使用$\mathbb{Q}(\zeta_7)$和@thm:ftgt-constructible-2group的次数。
3. 用@prop:ftgt-compositum的第一部分求$[\mathbb{Q}(\sqrt 2, i) : \mathbb{Q}(i)]$。
:::
