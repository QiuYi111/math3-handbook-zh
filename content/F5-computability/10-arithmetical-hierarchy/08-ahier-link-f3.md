---
title: 链接：沿序数跳跃
---

跳跃$\emptyset, \emptyset', \emptyset'', \dots$越过有限的层级，沿着F3中的序数继续下去。本卷后面的章节不依赖本节。

## 超越算术集合 {#sec:ahier-link-ordinals link=F3}

将有限跳跃合并成一个集合，
$$ \emptyset^{(\omega)} = \{ \pi(n, x) : x \in \emptyset^{(n)} \} . $$
由于$x \mapsto \pi(n, x)$把$\emptyset^{(n)}$归约到它，$\emptyset^{(\omega)}$不是算术的（@thm:ahier-proper，@thm:ahier-closure）。它的跳跃是$\emptyset^{(\omega + 1)}$，由一个序数索引（@def:wo-ordinal）。要继续下去，程序需要更大序数的名称。

可计算良序是指域和关系都可判定的良序（@def:wo-well-order）。$\mathbb{N} \times \mathbb{N}$上的字典序是良序（@prop:wo-lex-product），序型为（@def:wo-order-type）$\omega^2$：形如$(0, b)$的对子构成$\omega$的一个副本，接着是形如$(1, b)$的对子，依此类推。通过配对函数（@alg:rgm-pair），它是可计算的（@fig:ahier-ordinals）。

::: figure fig:ahier-ordinals {fig=f5-ahier-ordinals width=1.0}
$\mathbb{N} \times \mathbb{N}$上的字典序。每一列都是$\omega$的一个副本，列依次排列，因此其类型为$\omega^2$。每个点都标注了其编码$\pi(a, b)$。
:::

沿一个可计算的良序，迭代跳跃运算，在极限处有上述的求和。Kleene的$\mathcal{O}$给出了此类序数的名称[@kleene1938]，递归定理（@thm:cenum-recursion）定义了沿名称的跳跃运算。在这样的迭代跳跃中可计算的集合称为超算术集合。Kleene证明了这些集合正是分析层次中的$\Delta^1_1$集合，其量词也作用于集合[@kleene1955]。F13 用可计算序数来度量理论。

::: check chk:ahier-link-ordinals
1. 是否存在某个$n$，使得$\emptyset^{(\omega)}$在$\emptyset^{(n)}$中可计算？
2. 在@fig:ahier-ordinals的序中，哪一对是排在所有对$(0, b)$之上的最小元素？
3. 在$\mathbb{N}$上给出一个序型为$\omega + 1$的可计算良序。
:::
