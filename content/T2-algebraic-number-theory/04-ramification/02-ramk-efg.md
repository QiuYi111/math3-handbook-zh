---
title: 素数之上的素数
---

设$K \subseteq L$为数域。$K$的素理想$\mathfrak{p}$生成$\mathcal{O}_L$的理想$\mathfrak{p}\mathcal{O}_L$，而这个理想是$L$的素理想之积。本节给描述这个乘积的数命名，并证明它们之间总成立的一个关系。

## 分歧指数与剩余次数

由@lem:idfn-extension，$\mathfrak{p}\mathcal{O}_L \cap K = \mathfrak{p}$，因此$\mathfrak{p}\mathcal{O}_L \neq \mathcal{O}_L$。所以至少有一个素因子。$L$的一个素$\mathfrak{P}$是$\mathfrak{p}\mathcal{O}_L$的因子，当且仅当$\mathfrak{P} \cap \mathcal{O}_K = \mathfrak{p}$。如果$\mathfrak{P}$整除$\mathfrak{p}\mathcal{O}_L$，那么$\mathfrak{P} \cap \mathcal{O}_K$是一个包含极大理想$\mathfrak{p}$的素理想，所以它是$\mathfrak{p}$。反之亦成立，因为包含即整除（@prop:idfn-divides）。在这种情况下，我们说$\mathfrak{P}$*位于* $\mathfrak{p}$*之上*。包含关系$\mathcal{O}_K \subseteq \mathcal{O}_L$于是给出剩余域之间的有限域包含$\mathcal{O}_K/\mathfrak{p} \to \mathcal{O}_L/\mathfrak{P}$。

::: definition def:ramk-ef (分歧指数与剩余次数)
设$L$的素理想$\mathfrak{P}$落在$K$的素理想$\mathfrak{p}$之上。素理想$\mathfrak{P}$在$\mathfrak{p}$上的**分歧指数**是指数
$$ e(\mathfrak{P}/\mathfrak{p}) = v_{\mathfrak{P}}(\mathfrak{p}\mathcal{O}_L) \geq 1 . $$ {#eq:ramk-e}
$\mathfrak{P}$在$\mathfrak{p}$上的**剩余次数**是次数$f(\mathfrak{P}/\mathfrak{p}) = [\mathcal{O}_L/\mathfrak{P} : \mathcal{O}_K/\mathfrak{p}]$。
:::

::: lean def:ramk-ef
:::

所以$\operatorname{N}\mathfrak{P} = (\operatorname{N}\mathfrak{p})^{f(\mathfrak{P}/\mathfrak{p})}$。当$K = \mathbb{Q}$且$\mathfrak{p} = p\mathbb{Z}$时，我们说$\mathfrak{P}$落在$p$之上，而$f$是$\operatorname{N}\mathfrak{P} = p^f$中的指数。当素理想很明确时，我们写作$e$和$f$。剩余次数$f$与多项式$f(x)$无关，后者总显示它的变量。

在一座塔形结构中，$F \subseteq K \subseteq L$以质数$\mathfrak{P}$在$\mathfrak{p}$之上，位于$\mathfrak{q}$的上方，处于$F$的位置，两个数字相乘：
$$ e(\mathfrak{P}/\mathfrak{q}) = e(\mathfrak{P}/\mathfrak{p})\,e(\mathfrak{p}/\mathfrak{q}) , \qquad f(\mathfrak{P}/\mathfrak{q}) = f(\mathfrak{P}/\mathfrak{p})\,f(\mathfrak{p}/\mathfrak{q}) . $$ {#eq:ramk-tower-ef}
对于$f$，这就是域的次数的塔律。对于$e$，把$\mathfrak{q}\mathcal{O}_K$分解成素理想，再将每个因子扩张到$\mathcal{O}_L$。只有$\mathfrak{p}\mathcal{O}_L$含有因子$\mathfrak{P}$，因为$\mathfrak{P}$只落在$K$的一个素理想之上。

## 乘积之和

::: theorem thm:ramk-fundamental (素数之上的次数相加)
设$K \subseteq L$为数域，$\mathfrak{p}$为$K$的素理想。设$\mathfrak{P}_1, \dots, \mathfrak{P}_g$为$L$中落在$\mathfrak{p}$之上的素理想，其中$e_i = e(\mathfrak{P}_i/\mathfrak{p})$，$f_i = f(\mathfrak{P}_i/\mathfrak{p})$。则
$$ \sum_{i=1}^{g} e_if_i = [L : K] . $$ {#eq:ramk-fundamental}
:::

::: lean thm:ramk-fundamental
:::

对于$K = \mathbb{Q}$，用范数一行就能证明：$p^n = \operatorname{N}(p\mathcal{O}_L) = \prod \operatorname{N}\mathfrak{P}_i^{e_i} = p^{\sum e_if_i}$。一般情况下，我们要把环$\mathcal{O}_L/\mathfrak{p}\mathcal{O}_L$看作$k = \mathcal{O}_K/\mathfrak{p}$上的向量空间，得到同样的计数。困难在于$\mathcal{O}_L$未必有$\mathcal{O}_K$上的基（参见A7，@thm:dede-steinitz）。对$\mathfrak{p}$局部化后，它就有了基。

::: proof
设$n = [L : K]$，$S = \mathcal{O}_K \setminus \mathfrak{p}$。设$A = S^{-1}\mathcal{O}_K$为在$\mathfrak{p}$处的局部化，$B = S^{-1}\mathcal{O}_L$，二者都在$L$内。

*步骤1：$B$是秩为$n$的自由$A$模。* 环$A$是离散赋值环（A7，@prop:dede-local），所以是主理想整环。群$\mathcal{O}_L$是有限生成的（@thm:nfld-integral-basis），所以$B$是有限生成的$A$模。它是无挠的，因为它位于域$L$中。所以它是自由的（A4，@cor:snf-torsion-free）。$B$在$A$上的一组基在$K$上也线性无关。它在$K$上生成$L$，因为$L$的每个元素都是$L$中的整数除以一个正整数（@prop:nfld-fractions）。所以它恰有$n$个元素。因此$B/\mathfrak{p}B$是$A/\mathfrak{p}A$上维数为$n$的向量空间。

*步骤2：局部化不改变商。* 我们证明映射$\mathcal{O}_L/\mathfrak{p}\mathcal{O}_L \to B/\mathfrak{p}B$是同构。设$y \in \mathcal{O}_L$，$s \in S$。由于$\mathfrak{p}$是极大理想，存在$t \in \mathcal{O}_K$使$1 - st \in \mathfrak{p}$。那么$y/s - ty = (1 - st)y/s$属于$\mathfrak{p}B$，所以映射是满射。现在设$y \in \mathcal{O}_L \cap \mathfrak{p}B$。则对某个$s \in S$有$sy \in \mathfrak{p}\mathcal{O}_L$；取前面同样的$t$，可知$y = t(sy) + (1 - st)y$属于$\mathfrak{p}\mathcal{O}_L$。所以映射是单射。同理，$k = \mathcal{O}_K/\mathfrak{p}$同构于$A/\mathfrak{p}A$。所以
$$ \dim_k \mathcal{O}_L/\mathfrak{p}\mathcal{O}_L = n . $$ {#eq:ramk-dimension}

*步骤3：另一种计数。* 由中国剩余定理（A4，@thm:rcrt-crt），
$$ \mathcal{O}_L/\mathfrak{p}\mathcal{O}_L \cong \mathcal{O}_L/\mathfrak{P}_1^{e_1} \times \dots \times \mathcal{O}_L/\mathfrak{P}_g^{e_g} . $$ {#eq:ramk-crt}
设$\mathfrak{P}$是$\mathfrak{P}_i$中的一个，指数为$e$，剩余次数为$f$。环$\mathcal{O}_L/\mathfrak{P}^e$有子空间链$\mathfrak{P}^j/\mathfrak{P}^e$，其中$j = 0, \dots, e$。我们断言，对每个$j \geq 0$，
$$ \mathfrak{P}^j/\mathfrak{P}^{j+1} \cong \mathcal{O}_L/\mathfrak{P} \quad \text{as } \mathcal{O}_L\text{-modules}. $$ {#eq:ramk-graded}
选取$\alpha \in \mathfrak{P}^j$，使$\alpha \notin \mathfrak{P}^{j+1}$。把$x \in \mathcal{O}_L$映到$\alpha x$的陪集。这个映射的像是理想$\alpha\mathcal{O}_L + \mathfrak{P}^{j+1}$，它在$\mathfrak{P}$处的指数为$j$，其他处的指数为$0$，所以它等于$\mathfrak{P}^j$，映射是满射。核由满足$x$且$v_{\mathfrak{P}}(\alpha x) \geq j + 1$的$\mathfrak{P}$组成。这就证明了断言。所以链中$e$个步骤的每一步在$k$上维数都是$f$，并且$\dim_k \mathcal{O}_L/\mathfrak{P}^e = ef$。再由@eq:ramk-dimension和@eq:ramk-crt得到定理。
:::

::: corollary cor:ramk-norm-extension (扩张理想的范数)
设$\mathfrak{a}$是$\mathcal{O}_K$的非零理想。则$\operatorname{N}(\mathfrak{a}\mathcal{O}_L) = (\operatorname{N}\mathfrak{a})^{[L : K]}$。
:::

::: proof
两边关于$\mathfrak{a}$都是乘性的（@thm:idfn-norm-multiplicative），所以设$\mathfrak{a} = \mathfrak{p}$为素理想。此时左边是$\prod \operatorname{N}\mathfrak{P}_i^{e_i} = \prod (\operatorname{N}\mathfrak{p})^{e_if_i}$。再用@eq:ramk-fundamental。
:::

::: lean cor:ramk-norm-extension
:::

## 形状的名称

::: definition def:ramk-splitting (分裂、惰性、分歧)
设$\mathfrak{p}$为$K$的素理想，并设$e_i$、$f_i$和$g$如@thm:ramk-fundamental所述。

1. 如果$g = [L : K]$，就称$\mathfrak{p}$在$L$中**完全分裂**。此时所有$e_i$和$f_i$都等于$1$。
2. 如果$\mathfrak{p}\mathcal{O}_L$是$L$的素理想，就称$\mathfrak{p}$在$L$中是**惰性素数**。此时$g = 1$，$e_1 = 1$，$f_1 = [L : K]$。
3. 如果某个$e_i$大于$1$，就称$\mathfrak{p}$在$L$中是**分歧素数**；如果所有$e_i$都等于$1$，就称它在$L$中是*不分歧的*。
4. 如果$g = 1$且$e_1 = [L : K]$，就称$\mathfrak{p}$在$L$中是*完全分歧的*。此时$f_1 = 1$。
:::

::: lean def:ramk-splitting
:::

在二次域中，这些情形涵盖了每个$p$。$e_if_i$的和为$2$，所以$p$要么完全分裂，要么是惰性，要么完全分歧。A7中$\mathbb{Z}[\sqrt{-5}]$的规则（@prop:dede-quadratic-primes）现在可以这样读：$2$和$5$分歧，$3$和$7$完全分裂，$11$是惰性（@fig:ramk-spec）。

::: figure fig:ramk-spec {fig=t2-ramk-spec width=0.95}
$\mathbb{Z}[\sqrt{-5}]$在$2$、$3$、$5$、$7$和$11$之上的素理想。在$2$和$5$之上，两个层片相接，有一个素理想满足$e = 2$。在$3$和$7$之上有两个素理想，满足$e = f = 1$。在$11$之上，层片也在一个大点处相接，但那里$e = 1$：它是素理想$(11)$，满足$f = 2$。
:::

次数为$3$的域有更多形状，其中三种见@fig:ramk-efg。下一节介绍如何找到它们。在$5$之上有两个剩余次数不同的素理想。所以$5$既不惰性，也不完全分裂。

::: figure fig:ramk-efg {fig=t2-ramk-efg width=0.95}
$K = \mathbb{Q}(\sqrt[3]{2})$中落在$5$、$7$和$31$之上的素理想。它们都不分歧，每个分支的剩余次数都是$f$。在每棵树中，数字$f$之和为$[K : \mathbb{Q}] = 3$。
:::

::: pitfall pit:ramk-relative
这些名称属于扩张，而不属于素数。$2$在$\mathbb{Q}(\sqrt5)$中是惰性的，在$\mathbb{Q}(\sqrt{-7})$中完全分裂，在$\mathbb{Q}(i)$中分歧。而且，分歧的素数不一定完全分歧。在一个分歧的$p$之上，可以既有满足$e = 2$的素理想，又有满足$e = 1$的素理想，正如我们将在@sec:ramk-discriminant中看到$p = 503$的情况。
:::

::: check chk:ramk-efg
1. 素数$\mathfrak{p}$在次数为$4$的扩张中不分歧。列出可能的分歧指数$f_1 \leq \dots \leq f_g$。
2. 设$[L : K] = 5$，且$\mathfrak{p}$在其上恰好有两个素理想，满足$f_1 = f_2 = 1$。可能的对$(e_1, e_2)$是什么？$\mathfrak{p}$是否分歧？
3. 设$p$在$L$中完全分解，且设$K \subseteq L$。利用@eq:ramk-tower-ef证明$p$在$K$中完全分解。
:::
