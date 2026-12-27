---
title: 环的乘积
---

该定理将商环转化为环的乘积。本节研究乘积本身。乘积以简单方式由其因子构成，其单位、理想和幂等元均来自因子的相应元素。反之，除$0$和$1$外的其他幂等元可将环分解为乘积。

## 乘积环

::: definition def:rcrt-product-ring (环的乘积)
设$R_1, \dots, R_k$为环。环的**乘积**$R_1 \times \dots \times R_k$是所有元组$(r_1, \dots, r_k)$的集合，其中$r_i \in R_i$，各分量上的运算为：
$$ (r_i) + (s_i) = (r_i + s_i), \qquad (r_i)(s_i) = (r_i s_i) . $$
它的零是 $(0, \dots, 0)$，它的单位元是 $(1, \dots, 1)$。
:::

::: lean def:rcrt-product-ring
:::

环公理在每个分量上都成立，因此对元组也成立。当每个因子都可交换时，乘积也可交换。投影$\pi_i \colon (r_1, \dots, r_k) \mapsto r_i$是满同态，其核是所有第$i$个分量为$0$的元组。

乘积具有泛性质，如同A3中关于群的情形。同态$f_i \colon S \to R_i$给出一个同态
$$ f \colon S \to R_1 \times \dots \times R_k, \qquad f(s) = (f_1(s), \dots, f_k(s)) , $$
而映入乘积的每个同态都具有这种形式，其中$f_i = \pi_i \circ f$。映射$\varphi$就是@eq:rcrt-map的情形，此时各$f_i$是商映射。

两个非零环的乘积永远不是整环。在$R \times S$中，
$$ (1, 0) \cdot (0, 1) = (0, 0) , $$
且两个因子都不为零。所以$\mathbb{Z}/6 \cong \mathbb{Z}/2 \times \mathbb{Z}/3$有零因子，而$\mathbb{Q} \times \mathbb{Q}$不是域，尽管它的两个因子都是域。

## 单位、理想与幂等元

::: proposition prop:rcrt-units-product (乘积的单位、理想与幂等元)
设$R_1, \dots, R_k$为交换环，并设$P = R_1 \times \dots \times R_k$。

1. 元素$(r_1, \dots, r_k)$是$P$的单位，当且仅当每个$r_i$都是$R_i$的单位。因此，作为群，$P^\times = R_1^\times \times \dots \times R_k^\times$。
2. 每一个$P$的理想都具有形式$I_1 \times \dots \times I_k$，其中$I_i$是$R_i$的一个理想。
3. 一个元素$(e_1, \dots, e_k)$是幂等的，当且仅当每个$e_i$在$R_i$中都是幂等的。
:::

::: proof
1. 若$(r_i)(s_i) = (1, \dots, 1)$，则$r_i s_i = 1$在每一处，反之亦然。$P^\times$上的群运算是在每一处的乘积，即各群的乘积。
2. 理想的乘积$I_1 \times \dots \times I_k$是$P$的理想。反过来，设$K$是$P$的理想，并设$I_i = \pi_i(K)$。每个$I_i$都是$R_i$的理想，因为$\pi_i$是满射。于是$K \subseteq I_1 \times \dots \times I_k$，因为$K$中元素的每个坐标都落在$I_i$中。设$\epsilon_i$是这样的元组：第$i$个坐标是$1$，其余坐标为$0$。对$K$中的$(r_1, \dots, r_k)$，乘积$\epsilon_i (r_1, \dots, r_k)$的第$i$个坐标是$r_i$，其余坐标为$0$，且它属于$K$。现在设$(s_1, \dots, s_k)$属于$I_1 \times \dots \times I_k$。对每个$i$，$K$中都有某个元素的第$i$个坐标是$s_i$，所以第$i$个坐标是$s_i$、其余坐标为$0$的元组属于$K$。这$k$个元组的和是$(s_1, \dots, s_k)$，所以它属于$K$。
3. $(e_i)^2 = (e_i^2)$等于$(e_i)$当且仅当$e_i^2 = e_i$在每一位上成立。
:::

::: lean prop:rcrt-units-product
:::

第2部分给出了商环和极大理想。$P$模$I_1 \times \dots \times I_k$的商是$R_1/I_1 \times \dots \times R_k/I_k$，这是对逐分量取模的映射应用第一同构定理得到的。当且仅当某个因子$R_i/I_i$是域、其余因子全为零时，这个商环是域。因此，$R \times S$的极大理想是$M \times S$和$R \times N$，其中$M$是$R$的极大理想，$N$是$S$的极大理想。

第3部分数幂等元。整环$D$只有幂等元$0$和$1$：若$e^2 = e$，则$e(1 - e) = 0$，所以$e = 0$或$e = 1$。因此，$k$个整环的乘积恰好有$2^k$个幂等元，即由0和1组成的元组。@fig:rcrt-idempotents展示了$\mathbb{Z}/30 \cong \mathbb{Z}/2 \times \mathbb{Z}/3 \times \mathbb{Z}/5$的这些幂等元。

::: figure fig:rcrt-idempotents {fig=a4-rcrt-idempotents width=0.8}
$\mathbb{Z}/30$的八个幂等元，位于立方体的八个角上。角上的标号$abc$给出该幂等元模$2$、$3$和$5$的余数，每个余数都是$0$或$1$。角$000$对应$0$，角$111$对应$1$。角$100$、$010$和$001$分别对应$15$、$10$和$6$，即定理中的元素$e_i$。
:::

$\mathbb{Z}/30$的每个幂等元都是$15$、$10$和$6$中若干个的和。例如$25 = 15 + 10$位于$110$，且$25^2 = 625 = 20 \cdot 30 + 25$。

## 分解环

$R \times S$的幂等元$(1, 0)$和$(0, 1)$分别对应两个因子。反过来也成立：一个幂等元能把环分解成两个因子。

::: proposition prop:rcrt-idempotent-split (幂等元分解环)
设$R$为交换环，设$e$为$R$中的幂等元。则$1 - e$是幂等元，$e(1 - e) = 0$，且
$$ R \cong R/(1 - e) \times R/(e) . $$
集合$Re$是以$e$为单位元的环，同构于$R/(1 - e)$。若$e \neq 0, 1$，则两个因子都非零。因此，$R$是两个非零环的乘积，当且仅当它有除$0$和$1$以外的幂等元。
:::

::: proof
我们有$(1 - e)^2 = 1 - 2e + e^2 = 1 - e$和$e(1 - e) = e - e^2 = 0$。理想$(e)$和$(1 - e)$互素，因为$e + (1 - e) = 1$。它们的乘积是$(e(1 - e)) = (0)$。所以由@thm:rcrt-crt得$R \cong R/(1 - e) \times R/(e)$。

映射$R \to Re$，$r \mapsto re$，是可加的，并且保持乘法，因为当$e^2 = e$时$(rs)e = (re)(se)$。它把$1$映到$e$，而$e$是$Re$的单位元。它是满射，其核是满足$re = 0$的$r$的集合。$(1 - e)$的每个元素都满足$r(1 - e)e = 0$，且若$re = 0$，则$r = r(1 - e)$。因此，核是$(1 - e)$，且$Re \cong R/(1 - e)$。

设$e \neq 0, 1$。若$1 = r(1 - e)$，两边乘以$e$得$e = r(1 - e)e = 0$，这是不对的。所以$(1 - e) \neq R$，且$R/(1 - e)$不为零。同理，$R/(e) \neq 0$，其中$e$和$1 - e$的角色互换。最后一句：一个方向用$(1, 0)$，另一个方向用同构。
:::

::: lean prop:rcrt-idempotent-split
:::

所以 $R$分解为 $Re \times R(1 - e)$。集合 $Re$不是 $R$在第一章所定义的子环，因为它的单位元 $e$不是 $R$的单位元 $1$。但它本身是一个环。

::: example ex:rcrt-split-z6 (分解模6的整数环)
$\mathbb{Z}/6$的幂等元是$0$、$1$、$3$和$4$。取$e = 3$。则$Re = \{0, 3\}$，单位元是$3$，因为$3 \cdot 3 = 9 = 3$。这个环是$\mathbb{Z}/2$。又$R(1 - e) = 4R = \{0, 2, 4\}$，单位元是$4$，因为$4 \cdot 2 = 2$和$4 \cdot 4 = 4$。这个环是$\mathbb{Z}/3$。每个$r$都是$3r + 4r$，例如$5 = 3 + 2$，这就把$\mathbb{Z}/6$写成$\mathbb{Z}/2 \times \mathbb{Z}/3$。
:::

::: check chk:rcrt-products
1. 列出 $\mathbb{Z} \times \mathbb{Z}/4$ 的单位和幂等元。
2. 求$\mathbb{Q} \times \mathbb{Q}$的所有理想。其中哪些是极大理想？
3. 找出$\mathbb{Z}/10$中除$0$和$1$外的一个幂等元，用它来分解$\mathbb{Z}/10$。
:::
