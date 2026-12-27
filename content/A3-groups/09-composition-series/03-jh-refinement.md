---
title: 加细
---

@thm:jh-jordan-holder的证明用对$|G|$的归纳法，所以需要有限群。奥托·施雷尔找到了一个证明，它比较任意两个次正规列，而不只是合成列，并且对任何群都成立。它在两个列中插入更多项，直到两列的因子相同。

::: definition def:jh-refinement (加细)
次正规列的一个**加细**是另一个次正规列，它按原顺序包含第一个列的所有项，并可在这些项之间插入更多项。
:::

列$\mathbb{Z}/12 \supseteq \langle 2 \rangle \supseteq \langle 4 \rangle \supseteq \{0\}$是列$\mathbb{Z}/12 \supseteq \langle 4 \rangle \supseteq \{0\}$的加细。加细可以重复某个项，此时它就多出一个平凡因子。每个列都是它自身的加细。

## 扎森豪斯引理

比较两个列的工具是一个关于四个子群的引理。对于群中的子群$H$和$N$，若$N$是正规子群，则$HN = \{hn : h \in H, n \in N\}$是子群（@thm:hom-second-isomorphism）。在这个引理中，$A^*$是$A$的正规子群，$A \cap B$和$A \cap B^*$是$A$的子群。所以$A^*(A \cap B)$和$A^*(A \cap B^*)$是$A$的子群；同样，$B^*(A \cap B)$和$B^*(A^* \cap B)$是$B$的子群。

::: lemma lem:jh-zassenhaus (扎森豪斯引理)
设$A$和$B$是群$G$的子群，$A^*$是$A$的正规子群，$B^*$是$B$的正规子群。则$A^*(A \cap B^*)$是$A^*(A \cap B)$的正规子群，$B^*(A^* \cap B)$是$B^*(A \cap B)$的正规子群，并且
$$ \frac{A^*(A \cap B)}{A^*(A \cap B^*)} \cong \frac{B^*(A \cap B)}{B^*(A^* \cap B)} . $$
:::

::: proof
令$C = A \cap B$，$D = (A^* \cap B)(A \cap B^*)$。对于$c \in C$和$x \in A \cap B^*$，我们有$c x c^{-1} \in A$；又因$B^*$是$B$的正规子群，有$c x c^{-1} \in B^*$。所以$A \cap B^*$是$C$的正规子群。同样，$A^* \cap B$是$C$的正规子群，所以$D$是$C$的子群；作为两个正规子群的乘积，它也是$C$的正规子群。

对$a \in A^*$和$c \in C$，用$f(ac) = cD$定义$f : A^* C \to C/D$。若$ac = a'c'$，则$a'^{-1} a = c' c^{-1}$属于$A^* \cap C = A^* \cap B$，而它是$D$的一部分。所以$c'D = cD$，且$f$是良好定义的。对两个元素$ac$和$a'c'$，
$$ (ac)(a'c') = \bigl(a \cdot c a' c^{-1}\bigr) \cdot c c' , $$
又因$c \in A$，且$A^*$是$A$的正规子群，有$c a' c^{-1} \in A^*$。所以$f((ac)(a'c')) = cc'D = f(ac) f(a'c')$，因此$f$是到$C/D$上的同态。

$f$的核是所有满足$c \in D$的$ac$的集合。写出这样的$c$为$c = uv$，其中$u \in A^* \cap B$和$v \in A \cap B^*$。那么$ac = (au)v$属于$A^*(A \cap B^*)$。反之，一个满足$a \in A^*$和$v \in A \cap B^*$的元素$av$有$f(av) = vD = D$，因为$v \in D$。所以核是$A^*(A \cap B^*)$，因此它是$A^*C$的正规子群，且第一同构定理（@thm:hom-first-isomorphism）给出
$$ A^*(A \cap B) / A^*(A \cap B^*) \cong (A \cap B)/D . $$
把$A$与$B$互换、把$A^*$与$B^*$互换时，子群$D$不变。所以同样的论证给出$B^*(A \cap B)/B^*(A^* \cap B) \cong (A \cap B)/D$，且这两个商群同构。
:::

@fig:jh-butterfly的图示给这个引理带来了另一个名字——蝴蝶引理。证明表明，两个翅膀都与躯干$(A \cap B)/D$同构。

::: figure fig:jh-butterfly {fig=a3-jh-butterfly width=0.75}
扎森豪斯引理中的各个子群，每个子群都用一条线连接到相邻的更大子群，$D = (A^* \cap B)(A \cap B^*)$。三条粗线分别是蝴蝶的左翼、躯干和右翼。它们对应的三个商群彼此同构。
:::

## 施雷尔定理

::: theorem thm:jh-schreier (施雷尔加细定理)
一个群的任意两个次正规列都有等价的加细。
:::

::: proof
设$G = H_0 \supseteq \dots \supseteq H_m = \{e\}$和$G = K_0 \supseteq \dots \supseteq K_n = \{e\}$是次正规列。对$0 \leq i < m$和$0 \leq j \leq n$，以及对$0 \leq j < n$和$0 \leq i \leq m$，令
$$ H_{i,j} = H_{i+1} (H_i \cap K_j), \qquad K_{j,i} = K_{j+1} (K_j \cap H_i) . $$
则$H_{i,0} = H_{i+1} H_i = H_i$且$H_{i,n} = H_{i+1}$，并且当$j$增大时，$H_{i,j}$递减。对$A = H_i$、$A^* = H_{i+1}$、$B = K_j$和$B^* = K_{j+1}$应用@lem:jh-zassenhaus。该引理说明$H_{i,j+1}$是$H_{i,j}$的正规子群，$K_{j,i+1}$是$K_{j,i}$的正规子群，并且
$$ H_{i,j} / H_{i,j+1} \cong K_{j,i} / K_{j,i+1} . $$ {#eq:jh-schreier-match}
所以这条链
$$ G = H_{0,0} \supseteq H_{0,1} \supseteq \dots \supseteq H_{0,n} = H_{1,0} \supseteq H_{1,1} \supseteq \dots \supseteq H_{m-1,n} = \{e\} $$
是第一个列的一个加细，长度为$mn$。同样，$K_{j,i}$给出第二个列的一个加细，长度为$nm$。由@eq:jh-schreier-match，第一个加细中位于位置$(i, j)$的因子与第二个加细中位于位置$(j, i)$的因子同构。所以这两个加细等价。
:::

::: example ex:jh-schreier-z60 (两个列$\mathbb{Z}/60$)
取@fig:jh-refinement-grid的阶为$60, 10, 1$和$60, 15, 3, 1$的两个列。在$\mathbb{Z}/60$中，阶为$a$和$b$的子群的和的阶为$\operatorname{lcm}(a, b)$，其交的阶为$\gcd(a, b)$。按行读出各项$H_{i,j}$的阶，得到第一个列的加细
$$ 60, \ 30, \ 30, \ 10, \ 5, \ 1, \ 1 $$
，其因子为$\mathbb{Z}/2, \{0\}, \mathbb{Z}/3, \mathbb{Z}/2, \mathbb{Z}/5, \{0\}$。各项$K_{j,i}$的阶为$60, 30, 15, 15, 3, 1, 1$，因子为$\mathbb{Z}/2, \mathbb{Z}/2, \{0\}, \mathbb{Z}/5, \mathbb{Z}/3, \{0\}$。这些是同样的六个因子，在网格中按格一一对应。
:::

::: figure fig:jh-refinement-grid {fig=a3-jh-refinement-grid width=0.9}
对列$\mathbb{Z}/60 \supseteq \langle 6 \rangle \supseteq \{0\}$和$\mathbb{Z}/60 \supseteq \langle 4 \rangle \supseteq \langle 20 \rangle \supseteq \{0\}$的施雷尔构造。行是第一个列的步骤，列是第二个列的步骤。第$i$行第$j$列的格子包含因子$H_{i,j}/H_{i,j+1}$，它同构于$K_{j,i}/K_{j,i+1}$。浅色格子对应平凡因子。
:::

## 一般群的若尔当-赫尔德定理

::: corollary cor:jh-any-group (任意群的若尔当-赫尔德定理)
若群$G$有合成列，则$G$的任意两个合成列等价。
:::

::: proof
设$G_i$是一个合成列的项，取它的一个加细。加细中紧接在$G_i$之后的项$M$是$G_i$的正规子群，并包含$G_{i+1}$。由@lem:jh-maximal-simple，它等于$G_i$或$G_{i+1}$。沿加细继续下去，可见每个新项都等于某个$G_i$。所以加细中的非平凡因子就是原合成列的因子，其余都是平凡因子。由@thm:jh-schreier，$G$的两个合成列有等价的加细。在对应中，平凡因子对应平凡因子。去掉两边的平凡因子，剩下的就对应两个合成列的因子。
:::

有些群根本没有合成列。

::: proposition prop:jh-z-no-series (整数)
群$\mathbb{Z}$没有合成列。
:::

::: proof
假设$\mathbb{Z} = G_0 \supseteq \dots \supseteq G_n = \{0\}$，则因$\mathbb{Z} \neq \{0\}$有$n \geq 1$，且最后一个因子$G_{n-1}/\{0\} \cong G_{n-1}$是单群。由@thm:cos-subgroups-of-z，对某个$m \geq 1$有$G_{n-1} = m\mathbb{Z}$，而$2m\mathbb{Z}$是$m\mathbb{Z}$的正规子群，且既不是$\{0\}$也不是$m\mathbb{Z}$。所以$G_{n-1}$不是单群，矛盾。
:::

群$\mathbb{Z}$有许多次正规列，例如$\mathbb{Z} \supseteq 4\mathbb{Z} \supseteq \{0\}$，其因子为$\mathbb{Z}/4$和$4\mathbb{Z} \cong \mathbb{Z}$。它的任何加细最后一步仍是$m\mathbb{Z} \supseteq \{0\}$，其因子是无限的。

::: check chk:jh-refinement
1. 对$\mathbb{Z}/12 \supseteq \langle 4 \rangle \supseteq \{0\}$和$\mathbb{Z}/12 \supseteq \langle 6 \rangle \supseteq \{0\}$施行施雷尔构造，并把因子对应起来。
2. 证明：$\mathbb{Q}$在加法下没有合成列。
3. 在@lem:jh-zassenhaus中取$A^* = \{e\}$、$B = G$，以及$G$的正规子群$B^* = N$。证明该引理给出第二同构定理。
:::
