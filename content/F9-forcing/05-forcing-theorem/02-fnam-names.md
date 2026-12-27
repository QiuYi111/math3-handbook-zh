---
title: 名字及其值
---

$M$中的人想用一串数对来描述集合$\{0, 1\}$或滤子$G$本身。本节说明怎么做到，并把所有名称的值收集到一个集合$M[G]$里。

## 姓名

::: definition def:fnam-name (名称)
设$\mathbb{P}$是力迫偏序集。$\mathbb{P}$-名称按秩递归定义。集合$\tau$称为$\mathbb{P}$-*名称*，或称力迫中的**名称**，如果$\tau$的每个元素都是有序对$(\sigma, p)$，其中$\sigma$是$\mathbb{P}$-名称，且$p \in \mathbb{P}$。名称的*定义域*是$\operatorname{dom}(\tau) = \{\sigma : (\sigma, p) \in \tau \text{ for some } p \in \mathbb{P}\}$。

若$M$是 ZFC 的传递模型且$\mathbb{P} \in M$，则$M^{\mathbb{P}}$是所有属于$M$的$\mathbb{P}$-名称组成的集合。
:::

这个递归是允许的：若$(\sigma, p) \in \tau$，则$\sigma$的秩小于$\tau$的秩。同一个名称$\sigma$可以配上若干个条件$p$，与$(\sigma, p)$成对。定义不依赖$\mathbb{P}$的序。特别地，我们并不要求：当$(\sigma, p)$时，对更强的条件$q \le p$也成立$(\sigma, q)$属于$\tau$。

*谁决定一个名称是什么？* 对名称取$1$、对其他所有集合取$0$的那个函数，是沿着关系“$\sigma$是$\tau$中某个成员的前件”递归定义的。秩沿这个关系下降，而且定义中的所有概念都是绝对的。因此由@thm:absm-recursion，“$\tau$是$\mathbb{P}$-名称”对$M$是绝对的。在$M$中的人和我们是一致的，并且$M^{\mathbb{P}} = \{\tau \in M : \tau \text{ is a } \mathbb{P}\text{-name}\}$。对$M$来说这不是集合，而是一个类。

名称的*层次*表示递归要走的步数。空名称的层次为$0$，$\operatorname{level}(\tau)$是大于每个$\operatorname{level}(\sigma)$（其中$\sigma \in \operatorname{dom}(\tau)$）的最小序数。第 5.1 节的 8 个名称是$\{\mathbb{1}, a, b\}$上层次至多$1$的名称。层次至多是集合$\tau$的秩；通常它更小，因为秩还把数对和条件都计算在内。

@fig:fnam-name-tree展示了一个层次为$2$的名称。

::: figure fig:fnam-name-tree {fig=f9-fnam-name-tree width=0.8}
名称$\rho = \{(\sigma, \mathbb{1}), (\emptyset, a), (\nu, b)\}$（其中$\sigma = \{(\emptyset, a)\}$，$\nu = \{(\emptyset, \mathbb{1})\}$）画成一棵树。每条边从一个名称指向其定义域中的一个名称，边旁标出该条件。
:::

## 数值

::: definition def:fnam-value (值与广义扩张)
设$M$是满足ZFC及$\mathbb{P} \in M$的传递模型，且设$G \subseteq \mathbb{P}$。$\mathbb{P}$-名$\tau$的*值*通过递归定义：
$$ \tau_G = \{\sigma_G : (\sigma, p) \in \tau \text{ for some } p \in G\} . $$ {#eq:fnam-value}
若$G$是$\mathbb{P}$上关于$M$的泛滤子，则集合$M[G] = \{\tau_G : \tau \in M^{\mathbb{P}}\}$是$M$由$G$得到的**泛扩张**。
:::

::: example ex:fnam-level-two (两个谁也无法区分的名称)
取@fig:fnam-name-tree的名称$\rho$。对滤子$G_a = \{\mathbb{1}, a\}$，条件为$\mathbb{1}$和$a$的项都算数，且$\sigma_{G_a} = \{\emptyset\} = 1$。所以$\rho_{G_a} = \{1, 0\} = 2$。对$G_b = \{\mathbb{1}, b\}$，条件为$\mathbb{1}$和$b$的项算数。这时$\sigma_{G_b} = \emptyset = 0$，$\nu_{G_b} = 1$，所以$\rho_{G_b} = \{0, 1\} = 2$。@fig:fnam-evaluation的左右两部分分别展示这两种计算。

名称$\{(\emptyset, \mathbb{1}), (\nu, \mathbb{1})\}$对两个滤子也都取值为$\{0, 1\} = 2$。因此，它是一个在每个泛滤子下取值都相同的不同名称。
:::

::: figure fig:fnam-evaluation {fig=f9-fnam-evaluation width=0.95}
@fig:fnam-name-tree两个滤波器的名称。不满足滤波条件的边会被剪裁。节点的值是剩余边两端节点值的集合。
:::

## 模型中集合的名称

哪个名称对每个滤子都取值为$2$？只保留条件为最大元$\mathbb{1}$的数对，因为$\mathbb{1}$在每一个滤子中。对集合$x$，令
$$ \check{x} = \{(\check{y}, \mathbb{1}) : y \in x\} . $$
这又是沿$\in$的递归。名称$\check{x}$是$x$的**标准名称**。记号读作“$x$ 的 check”。例如$\check{0} = \emptyset$和$\check{1} = \{(\emptyset, \mathbb{1})\}$。

滤子也有一个名称。令$\dot{G} = \{(\check{p}, p) : p \in \mathbb{P}\}$。条目$p$说的是：“$p$是元素，当且仅当$p$在滤子中”。

::: lemma lem:fnam-check (旧集合的名称和滤子的名称)
设$\mathbb{P} \in M$，且设$G \subseteq \mathbb{P}$满足$\mathbb{1} \in G$。

1. 对于每一个$x \in M$，我们有$\check{x} \in M^{\mathbb{P}}$和$\check{x}_G = x$。
2. $\dot{G} \in M^{\mathbb{P}}$ 和 $\dot{G}_G = G$。
:::

::: proof
*第一部分。* 函数$x \mapsto \check{x}$由带参数$\mathbb{1}$的绝对概念递归定义。因此由@thm:absm-recursion它是绝对的，且$\check{x} \in M$对所有$x \in M$成立。其值可沿$\in$归纳求得。设对所有$y \in x$都有$\check{y}_G = y$。由于$\mathbb{1} \in G$，$\check{x}$的所有条目都算数，于是$\check{x}_G = \{\check{y}_G : y \in x\} = x$。

*第二部分。* $\dot{G}$属于$M$，这是由函数$p \mapsto (\check{p}, p)$在$M$中用替换公理得到的。它的值为$\{\check{p}_G : p \in G\} = \{p : p \in G\} = G$。
:::

最大的条件在这里起了作用。如果没有一个属于每个滤子的条件，就不会有总在起作用的简单条目。

新集合也需要名称。对于名称$\sigma$和$\tau$令
$$ \operatorname{up}(\sigma, \tau) = \{(\sigma, \mathbb{1}), (\tau, \mathbb{1})\} , \qquad \operatorname{op}(\sigma, \tau) = \operatorname{up}(\operatorname{up}(\sigma, \sigma), \operatorname{up}(\sigma, \tau)) . $$ {#eq:fnam-pairs}
若$\mathbb{1} \in G$，则$\operatorname{up}(\sigma, \tau)_G = \{\sigma_G, \tau_G\}$。所以$\operatorname{op}(\sigma, \tau)_G = \{\{\sigma_G\}, \{\sigma_G, \tau_G\}\}$，这是有序对$(\sigma_G, \tau_G)$。

::: example ex:fnam-cohen-name (一个新实数的名称)
设$\mathbb{P} = \operatorname{Fn}(\omega, 2)$。泛滤子$G$给出从$\omega$到$2$的函数$g = \bigcup G$，而集合$c = \{n \in \omega : g(n) = 1\}$不属于$M$（@prop:fpos-generic-function）。哪个名称的值为$c$？数$n$属于$c$，当且仅当条件$\{(n, 1)\}$属于$G$。所以这个名称是
$$ \dot{c} = \{(\check{n}, \{(n, 1)\}) : n \in \omega\} . $$
函数的名称是$\dot{g} = \{(\operatorname{op}(\check{n}, \check{i}), \{(n, i)\}) : n \in \omega,\ i < 2\}$。

两个名称都在$M$中，而它们的值不在。在$M$中的人能看到$\dot{c}$的全部条目，每个$n$对应一个。缺少的是：哪些条目算数的知识。
:::

在字母上加一点，如$\dot{c}$，表示正文中取值为$c$的那个名称。这只是一种习惯写法，不是一种运算。

## 通用扩张

::: theorem thm:fnam-extension (通用扩张)
设$M$是ZFC的一个可数传递模型，设$\mathbb{P} \in M$是一个forcing偏序集，设$G$在$\mathbb{P}$上关于$M$是通用的。

1. $M \subseteq M[G]$，且$G \in M[G]$。
2. $M[G]$是可数的，也是传递的。
3. $M[G]$与$M$有相同的序数。
4. 如果$N$是具有$M \subseteq N$和$G \in N$的ZF的传递模型，则$M[G] \subseteq N$。
:::

@fig:fnam-extension展示了这一结果。扩张比$M$更宽，但高度不更高。

::: figure fig:fnam-extension {fig=f9-fnam-extension width=0.62}
模型$M$嵌在它的泛扩张$M[G]$之内。新集合都在着色部分中。两个模型有相同的序数，所以高度相同。如果每个条件都有两个不相容的扩张，那么滤子$G$就是新的。
:::

::: proof
*第一部分。* 这就是@lem:fnam-check。

*第二部分。* 映射$\tau \mapsto \tau_G$把可数集$M^{\mathbb{P}}$映到$M[G]$上，所以$M[G]$是可数的。设$y \in x \in M[G]$和$x = \tau_G$且$\tau \in M^{\mathbb{P}}$。由@eq:fnam-value知，对某个$\sigma \in \operatorname{dom}(\tau)$有$y = \sigma_G$。因为$M$是传递的且$\tau \in M$，所以也有$\sigma \in M$。因此$y \in M[G]$。

*第三部分。* 首先，对每个名称有$\operatorname{rank}(\tau_G) \le \operatorname{rank}(\tau)$。这是归纳：$\tau_G$的每个元素都是$\sigma_G$配上$\sigma \in \operatorname{dom}(\tau)$，且$\operatorname{rank}(\sigma_G) \le \operatorname{rank}(\sigma) < \operatorname{rank}(\tau)$。现设$\alpha \in M[G]$为序数，$\alpha = \tau_G$且$\tau \in M^{\mathbb{P}}$。则$\alpha = \operatorname{rank}(\alpha) \le \operatorname{rank}(\tau)$。秩由@prop:absm-recursive-notions是绝对的，所以$\operatorname{rank}(\tau) \in M$。因为$M$是传递的，所以$\alpha \in M$。另一方向见第一部分。

*第四部分。* 函数$\tau \mapsto \tau_G$由带参数$G$的绝对概念递归定义。集合$N$是满足$G \in N$的 ZF 传递模型。因此由@thm:absm-recursion，$N$正确地计算名称的值。对$\tau \in M^{\mathbb{P}}$，有$\tau \in M \subseteq N$，故$\tau_G \in N$。
:::

所以$M[G]$是包含$M$和$G$的模型的最小候选。这个证明没有用到$G$与稠密集相交这一性质，只需$\mathbb{1} \in G$；而且定理这时对$M[G]$中的公理还什么也没有说。泛性将在第 5.5 节中出现。

::: pitfall
名称$\tau$在$M$中，值$\tau_G$在$M[G]$中。在$M$中的人知道$\tau$，却不知道$\tau_G$。所以“集合$\dot{c}$是无限的”是关于这个名称的真命题，因为它有无穷多个条目。这句话对值什么也没说：名称$\{(\check{n}, a) : n \in \omega\}$是无限的，而它对$G_b$的值为空。
:::

::: check chk:fnam-names
1. 用 $\check{0}$、$\check{1}$ 和 $\check{2}$ 写出名称 $\check{3}$。它的等级是多少？
2. 设 $\mathbb{P} = \{\mathbb{1}, a, b\}$。列出 $\dot{G}$ 的各项，并根据定义从 $G_a$ 中求出 $\dot{G}$ 的值。
3. 将$\dot{c}$改为补集$\omega \setminus c$的名称。
4. 兰兰对@thm:fnam-extension的证明中，在哪里用到了$M$的传递性？
:::
