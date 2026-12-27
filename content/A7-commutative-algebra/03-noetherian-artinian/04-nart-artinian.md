---
title: 阿廷环
---

A4 给出了最早的一些阿廷环：有限环，以及域上的有限维代数，比如$k[x]/(f)$（A4，@prop:noeth-artinian-examples）。A4 还证明了阿廷整环是域（A4，@prop:noeth-artinian-domain）。本节证明阿廷环的谱是有限多个闭点组成的集合。

::: proposition prop:nart-primes-maximal (素理想都是极大理想)
在阿廷环中，每个素理想都是极大理想。所以非零阿廷环的维数是$0$。
:::

::: proof
设$\mathfrak{p}$是阿廷环$A$的一个素理想。$A/\mathfrak{p}$的理想与$A$中包含$\mathfrak{p}$的理想一一对应，所以$A/\mathfrak{p}$中的下降链都会终止。因此$A/\mathfrak{p}$是阿廷整环，由 A4，@prop:noeth-artinian-domain可知它是域，故$\mathfrak{p}$是极大理想。若存在素理想链$\mathfrak{p}_0 \subsetneq \mathfrak{p}_1$，则$\mathfrak{p}_0$就是一个包含在真理想中的极大理想，这是不可能的。所以由@def:prsp-krull-dimension得到$\dim A = 0$。
:::

::: lean prop:nart-primes-maximal
:::

@exr:nart-primes-maximal给出了直接证明，方法是考虑$A/\mathfrak{p}$中的链$(x) \supseteq (x^2) \supseteq \cdots$。

::: proposition prop:nart-finite-maximal (只有有限多个极大理想)
阿廷环只有有限多个极大理想。
:::

::: proof
考虑所有极大理想$\mathfrak{m}_1 \cap \dots \cap \mathfrak{m}_n$的有限交集组成的集合$A$。由最小条件可知，该集合有一个最小元$\mathfrak{m}_1 \cap \dots \cap \mathfrak{m}_n$。对每一个极大理想$\mathfrak{m}$，其交集$\mathfrak{m} \cap \mathfrak{m}_1 \cap \dots \cap \mathfrak{m}_n$属于该集合且不更小，因此等于$\mathfrak{m}_1 \cap \dots \cap \mathfrak{m}_n$。于是有$\mathfrak{m} \supseteq \mathfrak{m}_1 \cap \dots \cap \mathfrak{m}_n \supseteq \mathfrak{m}_1 \mathfrak{m}_2 \cdots \mathfrak{m}_n$。由于$\mathfrak{m}$是素理想，它包含某个$\mathfrak{m}_i$，进而得到$\mathfrak{m} = \mathfrak{m}_i$。
:::

::: lean prop:nart-finite-maximal
:::

因为每个素理想都是极大理想，所以阿廷环的雅各布森根（极大理想的交）等于所有素理想的交。由@thm:prsp-nilradical可知，它就是幂零根。A6 证明了它幂零（A6，@thm:jrad-artinian-nilpotent）。我们把这三条事实记下来。

::: corollary cor:nart-artinian-radical (阿廷环的根)
设$A$是阿廷环，极大理想为$\mathfrak{m}_1, \dots, \mathfrak{m}_r$。则
$$ \operatorname{nil}(A) = \mathfrak{m}_1 \cap \dots \cap \mathfrak{m}_r , $$ {#eq:nart-radical}
这个理想是幂零的，而且对某个$N \ge 1$，有$(\mathfrak{m}_1 \mathfrak{m}_2 \cdots \mathfrak{m}_r)^N = 0$。
:::

::: proof
前两条已在上面证明。对第三条，取$N$，满足$\operatorname{nil}(A)^N = 0$，并利用$\mathfrak{m}_1 \cdots \mathfrak{m}_r \subseteq \mathfrak{m}_1 \cap \dots \cap \mathfrak{m}_r$。
:::

::: lean cor:nart-artinian-radical
:::

所以$\operatorname{Spec} A$是有限集$\{\mathfrak{m}_1, \dots, \mathfrak{m}_r\}$。每个点都是闭集，因为由@eq:prsp-closure-point有$V(\mathfrak{m}_i) = \{\mathfrak{m}_i\}$。点是闭集的有限集，其每个子集都是闭集，所以拓扑是离散的。

::: example ex:nart-spec-eight ($\mathbb{Q}$上的维数为$8$的环)
设$A = \mathbb{Q}[x]/(f)$，其中$f = x^3 (x - 1) (x^2 + 1)^2$，这是$\mathbb{Q}$上的$8$维向量空间。$A$的素理想与$\mathbb{Q}[x]$中包含$f$的素理想一一对应。它们分别是$(x)$、$(x - 1)$和$(x^2 + 1)$，由$f$的不可约因式生成。剩余域分别是$\mathbb{Q}$、$\mathbb{Q}$和$\mathbb{Q}(i)$。幂零根为$(x (x - 1)(x^2 + 1))/(f)$，它的立方为$0$，因为$3$是$f$中的最大指数。
:::

@fig:nart-spec-artinian画出了这个谱。每个点上方有一个数，是该点处局部环的长度，其含义见@sec:nart-structure和@sec:nart-local。$f$的指数$3$、$1$、$2$在这里表现为这些长度。单看谱是看不出这些指数的：对于$\mathbb{Q}[x]/(x (x - 1)(x^2 + 1))$，即三个域的乘积，谱是相同的。

::: figure fig:nart-spec-artinian {fig=a7-nart-spec-artinian width=0.9}
$\mathbb{Q}[x]/(x^3 (x - 1)(x^2 + 1)^2)$的谱：三个闭点。某个点上方的点堆中，点的个数等于该点处局部环的长度。$(x^2 + 1)$处较大的点标出剩余域$\mathbb{Q}(i)$，其次数为$2$。
:::

单是维数为$0$并不能使环成为阿廷环。环$A = k[x_1, x_2, \dots]/(x_1^2, x_2^2, \dots)$，即@sec:nart-opening，只有一个素理想$(x_1, x_2, \dots)$，所以维数为$0$。它的幂零根不幂零（@sec:nart-noetherian），而@cor:nart-artinian-radical再次表明它不是阿廷环。它缺少的是诺特条件。

::: check chk:nart-artinian
1. 求$\mathbb{Z}/360$的极大理想和幂零根，以及使$\operatorname{nil}^N = 0$成立的最小$N$。
2. 由@prop:nart-primes-maximal，为什么$\mathbb{Z}$不是阿廷环？
3. 求$\mathbb{F}_2[x]/(x^4 - 1)$的谱。
:::
