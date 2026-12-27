---
title: 等价关系
---

第7.2节和第7.3节从选择公理推出了良序定理和Zorn引理。本节证明它们的逆命题，并增加第四项陈述：任意两个集合的大小可以比较。这四个证明都在ZF中成立，除各自假设的命题外不使用选择公理。

::: proposition prop:cho-comparability (可比性推出良序)
在ZF中，假设对任意两个集合$A$和$B$，要么$A$单射到$B$，要么$B$单射到$A$。那么每个集合都有良序。
:::

::: proof
设$A$是一个集合，设$h(A)$是它的哈托格斯数，由@thm:crd-hartogs给出。根据定义，$h(A)$不能单射到$A$。由假设，$A$单射到$h(A)$。设$i \colon A \to h(A)$为单射，定义$a \prec b$当且仅当$i(a) < i(b)$。映射$i$是$(A, \prec)$到序数$h(A)$的一个子集上的同构。良序集的子集也是良序的，所以$\prec$是$A$上的良序。
:::

::: lean prop:cho-comparability
:::

该证明用到哈托格斯定理，而它不需要选择公理。哈托格斯是在不含选择公理的策梅洛公理体系中完成这一工作的，他的论文给出了这个证明[@hartogs1915]。

::: theorem thm:cho-equivalence (选择公理、良序、Zorn引理与可比性)
在ZF公理系统下，这些命题是等价的。

1. 选择公理。
2. 良序定理：每个集合都有一个良序。
3. Zorn引理：若每个链都有上界的偏序集，则它有极大元。
4. 可比性：对于任意两个集合$A$和$B$，$A$可以单射到$B$，或者$B$可以单射到$A$。
:::

::: proof
1 推出 2 是 @thm:cho-well-ordering，1 推出 3 是 @thm:cho-zorn。

2 蕴含 1。设 $\mathcal{F}$为一组非空集合，设 $\prec$为 $\bigcup \mathcal{F}$上的一个良序。设 $f(X)$是 $X$在 $\prec$下的最小元素。则 $f$是一个选择函数，且分离定义了它，无需选择。

由3推出1。设$\mathcal{F}$是一个由非空集合构成的集合。设$P$是部分选择函数的集合：即满足$\operatorname{dom} g \subseteq \mathcal{F}$、并对每个$X \in \operatorname{dom} g$都有$g(X) \in X$的函数$g$。把$P$按包含关系（看作有序对集合）排序。空函数属于$P$。设$C$是$P$中的一个链，则$C$中任意两个函数在其共同定义域上取值相同，因为一个包含另一个。所以$\bigcup C$是一个函数，它属于$P$，是$C$的上界。由Zorn引理，$P$有极大元$g$。若存在$X \in \mathcal{F}$不在$\operatorname{dom} g$中，取一个$x \in X$。则$g \cup \{(X, x)\}$属于$P$，且比$g$更大。所以$\operatorname{dom} g = \mathcal{F}$，而$g$是选择函数。

由2推出4。设$A$和$B$都有良序。则$|A|$和$|B|$是序数，且其中一个包含于另一个。若$|A| \subseteq |B|$，则$A \approx |A| \subseteq |B| \approx B$，因此$A$单射到$B$。另一种情形下，$B$单射到$A$。

4 推出 2 是 @prop:cho-comparability。

所以1、2和4等价，3与1等价。这就证明了@fig:cho-opening中的所有箭头。
:::

::: lean thm:cho-equivalence
:::

在证明“3 推出 1”的过程中，“选取一个$x \in X$”是从一个集合中作出的一个选择，无需公理（第7.1节）。Zorn引理则一次性完成无限多个选择。

::: pitfall
该等价关系在ZF中成立，在更弱的理论中不成立。上面每个证明都用到替换公理或幂集公理。1推出2的证明用到哈托格斯定理，该定理用替换公理收集序型。所以这个定理说的是：在ZF的其余公理成立时，这四条陈述中每一条都推出其余各条。
:::

::: check chk:cho-equivalence
1. 在证明“3 蕴含 1”时，为何一个偏序选择函数链的并集是一个函数？
2. 证明第六章中的@prop:crd-compare需要哪一条@thm:cho-equivalence来比较任意两个集合的大小？
3. 假设良序定理。借助$\mathbb{R}$的一个良序，给出$\mathbb{R}$的非空子集的选择函数。
:::
