---
title: 唯一分解整环
---

算术基本定理（@thm:fundamental-theorem-arithmetic）包含两部分：每个整数$n \geq 2$都是素数的乘积，且这个乘积除顺序外是唯一的。在整环中，“除顺序外唯一”变为“除顺序和相伴元外唯一”，因为$6 = 2 \cdot 3 = (-2)(-3)$。

## 定义

::: definition def:ufd-ufd (唯一分解整环)
**唯一分解整环**，或称UFD，是具有两个性质的整环$R$。

1. 每一个非零元素$a$ of $R$，若不是单位，则是不可约元素$a = p_1 p_2 \cdots p_n$的乘积。
2. 若也$a = q_1 q_2 \cdots q_m$且$q_j$不可约，则$m = n$，经对$q_j$重新排序后，对每个$i$有$q_i \sim p_i$。
:::

::: lean def:ufd-ufd
:::

$\mathbb{Z}$根据F1是唯一分解整环，$F[x]$根据@prop:minp-unique-factorization是唯一分解整环。环$\mathbb{Z}[\sqrt{-5}]$满足第1部分，因为因子的范数小于乘积的范数（@exr:ufd-factor-length）。它不满足第2部分，依据@prop:ufd-sqrt-minus-five。

在唯一分解整环中，合并相伴的因子。如同@ex:ufd-associates所示，从每组相伴元素中选取一个不可约元。于是每个非零的$a$都是
$$ a = u \, p_1^{e_1} p_2^{e_2} \cdots p_k^{e_k} $$
其中$u$是单位，$p_j$是互不相同的已选不可约元，$e_j \geq 1$是指数；这种形式除因子的顺序外是唯一的。

## 不可约元素是素元

唯一分解等于欧几里得引理，一旦分解存在。

::: proposition prop:ufd-ufd-irreducible-prime (唯一分解整环中的不可约元素是素元。)
在唯一分解整环中，每一个不可约元都是素元。
:::

::: proof
设$p$不可约，且$p \mid ab$，因此$ab = pc$。若$a = 0$或$b = 0$，则$p$整除它。若$a$是单位，则$p \mid b = a^{-1}pc$，单位$b$的情况相同。否则将$a$、$b$和$c$分解为不可约因数（单位情况无因数$c$）。然后
$$ (a_1 \cdots a_r)(b_1 \cdots b_s) = p \, (c_1 \cdots c_t) , $$
差一个单位因子，我们把它吸收到其中一个不可约元中。两边都是$ab$的因式分解，因此$p$是某个$a_i$或某个$b_j$的相伴元。于是$p$整除$a$或$b$。
:::

::: lean prop:ufd-ufd-irreducible-prime
:::

::: proposition prop:ufd-prime-criterion (唯一分解的判定方法)
设$R$是整环，其中每个非零非单位的元素都是不可约元素的乘积，且每个不可约元素都是素元。则$R$是唯一分解整环。
:::

::: proof
我们通过关于$n$的归纳法证明@def:ufd-ufd的第2部分。设$p_1 \cdots p_n = q_1 \cdots q_m$的所有因子都是不可约的。则$p_n$是素元，且整除$q_j$的乘积。因此它整除其中一个，经过重新排序后，有$p_n \mid q_m$。由于$q_m$是不可约的，而$p_n$不是单位，故有$q_m = u p_n$，其中$u$是单位。约去$p_n$：
$$ p_1 \cdots p_{n-1} = (u q_1) q_2 \cdots q_{m-1} . $$
若$n = 1$，左边为$1$，所以$m = 1$，因为不可约元的乘积不是单位。否则归纳假设适用，因为$uq_1$是不可约元。
:::

::: lean prop:ufd-prime-criterion
:::

在唯一分解整环中，最大公因式存在（@exr:ufd-lcm）。若$a = u \prod p_j^{e_j}$和$b = v \prod p_j^{f_j}$，其中指数$0$允许出现，则$\gcd(a, b) = \prod p_j^{\min(e_j, f_j)}$，与F1中的整数情形相同。

## 主理想链

要证明主理想整环是唯一分解整环，需要先保证因式分解存在。把元素一次次分解下去，必须会停止。从理想来看，每个真因子对应一个更大的主理想，所以问题就是：越来越大的理想链能不能一直延续下去。

::: lemma lem:ufd-ascending-principal (主理想整环中的递增链)
设$R$为一个PID，$I_1 \subseteq I_2 \subseteq I_3 \subseteq \cdots$是$R$的若干理想。则存在一个$n$，使得对所有$m \geq n$都有$I_m = I_n$。
:::

::: proof
设$I$为所有$I_k$的并集。它是一个理想：若$a \in I_k$和$b \in I_l$，则二者均属于$I_{\max(k, l)}$，因此$a - b$和$ra$均属于$I$。由于$R$是PID，故$I = (d)$成立。生成元$d$属于某个$I_n$。对于$m \geq n$，
$$ I = (d) \subseteq I_n \subseteq I_m \subseteq I , $$
所以$I_m = I_n$。
:::

::: lean lem:ufd-ascending-principal
:::

在$\mathbb{Z}$中，主理想链会终止，因为每严格前进一步，都要把生成元除以一个大于1的数。@fig:ufd-chain展示了这样的链。

::: figure fig:ufd-chain {fig=a4-ufd-chain width=0.9}
$\mathbb{Z}$中的主理想链$(360) \subset (120) \subset (40) \subset (20) \subset (10) \subset (5) \subset (1)$。每一步把生成元除以一个素数，如右图所示。每一行标记该理想中不超过360的正元素，所以每一行的标记数都比上一行多。链经过六步后终止于$(1) = \mathbb{Z}$，每步对应$360 = 2^3 \cdot 3^2 \cdot 5$的一个素因数。
:::

## 主理想整环是唯一分解整环

::: theorem thm:ufd-pid-ufd (主理想整环是唯一分解整环)
每一个主理想整环都是唯一分解整环。
:::

::: proof
首先，每个非零非单位元素$a$都是不可约元素的乘积。假设$a_0$是非零非单位元素，且不是这样的乘积。那么$a_0$不是不可约的，所以$a_0 = bc$，其中$b$和$c$都不是单位。如果$b$和$c$都是不可约元素的乘积，那么$a_0$也会是。所以二者之一不是，记为$a_1$。于是$(a_0) \subseteq (a_1)$，而且包含是严格的：如果$(a_0) = (a_1)$，则由@prop:ufd-associates-ideal可得$a_0 \sim a_1$，另一个因子就会是单位。用$a_1$代替$a_0$重复这个过程，以此类推。这样就得到一条永不停止的链$(a_0) \subsetneq (a_1) \subsetneq (a_2) \subsetneq \cdots$，与@lem:ufd-ascending-principal矛盾。

其次，由@prop:ufd-pid-irreducible-maximal可知，每个不可约元素都是素元。因此由@prop:ufd-prime-criterion可知，$R$是唯一分解整环。
:::

::: lean thm:ufd-pid-ufd
:::

以@thm:ufd-euclidean-pid为依据，可得@fig:ufd-hierarchy中的域类链：
$$ \text{fields} \subset \text{Euclidean domains} \subset \text{PIDs} \subset \text{UFDs} \subset \text{domains} . $$
每个包含关系都是严格的。环$\mathbb{Z}$是欧几里得环，但不是域。环$\mathbb{Z}[\tfrac{1 + \sqrt{-19}}{2}]$是主理想整环，但不是欧几里得环。环$\mathbb{Z}[x]$是唯一分解整环，但不是主理想整环：第五章证明，当$R$是唯一分解整环时，$R[x]$也是唯一分解整环；而$(2, x)$不是主理想。环$\mathbb{Z}[\sqrt{-5}]$是整环，但不是唯一分解整环。

::: figure fig:ufd-hierarchy {fig=a4-ufd-hierarchy width=0.9}
各整环类别像嵌套的盒子，从最内层的域到最外层的整环。每一层列举属于这一层、但不属于任何更小类别的例子。域包括$\mathbb{Q}$和$\mathbb{F}_p$，欧几里得整环包括$\mathbb{Z}$、$F[x]$和$\mathbb{Z}[i]$。主理想整环包括$\mathbb{Z}[\tfrac{1 + \sqrt{-19}}{2}]$，唯一分解整环包括$\mathbb{Z}[x]$和$F[x, y]$，整环包括$\mathbb{Z}[\sqrt{-5}]$。
:::

::: check chk:ufd-ufd
1. 将$-360$在$\mathbb{Z}$中的因式分解写成$u \, p_1^{e_1} \cdots p_k^{e_k}$的形式。
2. 将$x^4 - 1$在$\mathbb{Q}[x]$、$\mathbb{R}[x]$和$\mathbb{C}[x]$中分解为不可约因式。
3. 在$\mathbb{Z}$中，找出一条从$(72)$开始、到$\mathbb{Z}$结束且步骤尽可能多的主理想链。
4. 利用指数，求$\gcd(x^3 - x, x^3 + x^2)$在$\mathbb{Q}[x]$中的最大公因式。
:::
