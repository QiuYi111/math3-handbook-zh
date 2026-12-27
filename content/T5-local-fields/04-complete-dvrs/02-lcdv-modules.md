---
title: 一个完备环上的模
---

环$\mathcal{O}_K$是离散赋值环：它的理想是$0$和$\pi^n\mathcal{O}_K$的幂（@thm:dede-dvr）。特别地，它是一个主理想整环。在这样一类完备环上，关于模的问题常常可以模$\pi$来解决。

::: lemma lem:lcdv-generators (提升生成元) {lean="none: Mathlib has Nakayama's lemma only for finitely generated modules"}
设$M$是$\mathcal{O}_K$-模，且满足$\bigcap_n \pi^nM = 0$。设$m_1, \dots, m_r \in M$是其类在$k$上生成$M/\pi M$的元素。则$m_1, \dots, m_r$生成$M$。若这些类是$M/\pi M$的一组基，且$\pi m = 0$仅对$m = 0$成立，则$m_1, \dots, m_r$是$M$的一组基。
:::

::: proof
设$x \in M$。我们逐位构造系数。令$x_0 = x$。若已找到$x_j \in M$，则存在$c_{ij} \in \mathcal{O}_K$和$x_{j + 1} \in M$使得
$$ x_j = c_{1j}m_1 + \dots + c_{rj}m_r + \pi x_{j + 1} . $$
级数$a_i = \sum_{j \geq 0} c_{ij}\pi^j$在$\mathcal{O}_K$中收敛，因为$K$是完备的。对每个$n$，到$j = n - 1$为止的部分和给出
$$ x - \sum_i a_im_i = \pi^nx_n - \sum_i \Bigl( \sum_{j \geq n} c_{ij}\pi^j \Bigr) m_i \in \pi^nM . $$ {#eq:lcdv-lifting}
所以左边属于$\bigcap_n \pi^nM = 0$。

现在设这些类构成一组基，设$\sum a_im_i = 0$的系数不全为$0$。设$\pi^s$是整除所有$a_i$的$\pi$的最高次幂，并写$a_i = \pi^sb_i$。则$\pi^s\sum b_im_i = 0$，所以由关于$\pi$的假设得$\sum b_im_i = 0$。某个$b_i$是单位。于是这些类之间有一个系数不为$0$的关系，这是矛盾。
:::

满足$\bigcap_n \pi^nM = 0$的模称为*分离的*。我们没有假设$M$是有限生成的。这是推论，这里引理比中山引理更强。

::: pitfall pit:lcdv-generators (两个假设都是必需的)
设$M = K$。则$\pi M = M$，所以$M/\pi M = 0$由空集生成，但$M \neq 0$。这个$M$不分离。现在设$\mathcal{O} = \mathbb{Z}_{(p)}$，即分母与$p$互素的分数环，且$M = \mathbb{Z}_p$。这个$M$是分离的，且$M/pM = \mathbb{F}_p$由$1$的类生成。但$1$在$\mathbb{Z}_{(p)}$上不生成$\mathbb{Z}_p$。这个$\mathcal{O}$不完备。
:::

## 特征为0的局部域

我们的第一个应用是关于环$\mathcal{O}_K$本身的。

::: proposition prop:lcdv-over-qp (包含$\mathbb{Q}_p$的局部域) {lean="none: the proof needs the closure of the rationals in a local field and its module structure over the p-adic integers, which this library has not stated yet"}
设$K$是特征为$0$的局部域，$k$有$q = p^f$个元素。则$\mathbb{Q}$在$K$中的闭包是$\mathbb{Q}_p$，且$\mathcal{O}_K$是秩为$e_Kf$的自由$\mathbb{Z}_p$-模。特别地，$K$是$\mathbb{Q}_p$的有限扩张，次数为$d = e_Kf$。
:::

::: proof
整数$p$在$k$中是$0$，所以$0 < \lvert p \rvert < 1$。$K$的绝对值在$\mathbb{Q}$上给出一个非平凡的非阿基米德绝对值，且$\lvert p \rvert < 1$。由奥斯特罗夫斯基定理（@thm:padl-ostrowski），它等价于$p$-进绝对值。$\mathbb{Q}$在完备域$K$中的闭包是$\mathbb{Q}$的完备化，所以它是$\mathbb{Q}_p$。$\mathbb{Z}$的闭包是$\mathbb{Z}_p$，且$\mathcal{O}_K$是$\mathbb{Z}_p$-模。

我们把引理应用于完备环$\mathbb{Z}_p$、一致化元$p$和$M = \mathcal{O}_K$。我们有$p\mathcal{O}_K = \pi^{e_K}\mathcal{O}_K$。所以$M$是分离的，乘以$p$是单射。每个商$\pi^i\mathcal{O}_K/\pi^{i + 1}\mathcal{O}_K$有$q$个元素，所以$\mathcal{O}_K/p\mathcal{O}_K$有$q^{e_K} = p^{e_Kf}$个元素。这是一个维数为$e_Kf$的$\mathbb{F}_p$-向量空间。一组基的提升是$\mathcal{O}_K$关于$\mathbb{Z}_p$的一组基。

$K$的每一个元素都是$\mathcal{O}_K$中的元素除以$p$的某次幂得到的。因此这个基是$K$关于$\mathbb{Q}_p$的基。
:::

## 更大的环

设$B$是包含$\mathcal{O}_K$的环，其中有元素$\Pi$整除$\pi$。什么时候$\Pi$的幂与各位数字的乘积能描述$B$？

::: proposition prop:lcdv-larger-ring (由数字与幂构成的基) {lean="none: the proof needs the lemma on lifting generators, which this library has not stated yet"}
设$B$是一个包含$\mathcal{O}_K$的交换环，使得$\pi$在$B$和$\bigcap_n \pi^nB = 0$中不是零因子。设$\Pi \in B$满足$\Pi^eB = \pi B$，其中$e \geq 1$为整数。假设$w_1, \dots, w_f \in B$是$B/\Pi B$关于$k$的一组基。则$ef$元素
$$ w_i\Pi^j , \qquad 1 \leq i \leq f , \quad 0 \leq j < e , $$ {#eq:lcdv-basis}
是$B$关于$\mathcal{O}_K$的一组基。
:::

::: proof
首先，$\Pi$不是零因子，因为对某个$b \in B$有$\pi = \Pi^eb$。所以乘以$\Pi^j$给出同构$B/\Pi B \to \Pi^jB/\Pi^{j + 1}B$，而$w_1\Pi^j, \dots, w_f\Pi^j$的类是此商关于$k$的一组基。链
$$ B \supseteq \Pi B \supseteq \Pi^2B \supseteq \dots \supseteq \Pi^eB = \pi B $$
对$j = 0, \dots, e - 1$有这些商。所以所有$w_i\Pi^j$的类是$B/\pi B$关于$k$的一组基。现在把@lem:lcdv-generators应用于$M = B$。
:::

::: example ex:lcdv-gaussian (环 $\mathbb{Z}_2[i]$)
设$B = \mathbb{Z}_2[i]$满足$i^2 = -1$。多项式$x^2 + 1$在$\mathbb{Z}_2$中无根，因为$-1$模$4$不是平方。所以$B$是整环，且在$\mathbb{Z}_2$上自由，基为$1, i$。令$\Pi = 1 + i$。则$\Pi^2 = 2i$，所以$\Pi^2B = 2B$且$e = 2$。我们有$B/\Pi B = \mathbb{Z}_2[x]/(x^2 + 1, x + 1) = \mathbb{F}_2$，故$f = 1$。该命题再次给出基$1, 1 + i$。$B$的每个元素都是和$\sum_{j \geq 0} s_j\Pi^j$，其中$s_j \in \{0, 1\}$，论证同@thm:lcmp-expansion。例如$2 = -i\Pi^2$，且$-i = 1 - \Pi$。
:::

第五章把该命题应用于$B = \mathcal{O}_L$，其中$L$是$K$的有限扩张。然后得到$ef = [L : K]$，其中$e$是分歧指数，$f$是剩余域的度数。第五章还表明，$\mathbb{Q}_p$的每个有限扩张都是局部域。我们的一些例子和练习对二次扩张用到了这一点，但没有定理的证明用到它。目前我们在@prop:lcdv-over-qp中有这一特例。特征为$0$的每个局部域都有一个确定的数对$(e_K, f)$，且$e_Kf = [K : \mathbb{Q}_p]$。

::: check chk:lcdv-modules
1. 设$M$是有限生成的$\mathbb{Z}_p$-模，且满足$M/pM \cong \mathbb{F}_p$。哪些模是可能的？
2. @lem:lcdv-generators的证明在哪里用到了$K$的完备性？
3. 设 $K = \mathbb{Q}_2(i)$。$e_K$、$f$ 和 $q$ 是什么？
:::
