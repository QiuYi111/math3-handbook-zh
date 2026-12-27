---
title: 练习
---

::: exercise exr:cum-list-stages {level=1}
列出$V_2$和$V_3$的成员，并给出每个成员的阿克曼编码。把$V_3$的成员画成树。
:::

::: exercise exr:cum-small-ranks {level=1}
求每个集合的秩。

1. $\{\{\{\emptyset\}\}\}$.
2. $\{\emptyset, \{\emptyset, \{\emptyset\}\}\}$.
3. $\{5, \{3\}\}$，其中$3$和$5$是冯·诺依曼数。
4. $\{\omega\}$ 和 $\omega + 1$。
5. $\omega \times \omega$.
:::

::: exercise exr:cum-v4-size {level=1}
$V_4$有多少个成员？其中秩恰好为$3$的成员有多少个？$V_5$中有多少个成员恰好包含两个成员？
:::

::: exercise exr:cum-stage-transitive {level=2}
证明一个集合$x$是传递的，当且仅当$\mathcal{P}(x)$是传递的。利用这一点，给出@prop:cum-stage-transitive的第一部分的另一种证明。
:::

::: exercise exr:cum-rank-powerset {level=2}
证明$\operatorname{rank}(\mathcal{P}(x)) = \operatorname{rank}(x) + 1$、$\operatorname{rank}(\bigcup x) \le \operatorname{rank}(x)$和$\operatorname{rank}(\{x\}) = \operatorname{rank}(x) + 1$。给出一个集合$x$，使得$\operatorname{rank}(\bigcup x) = \operatorname{rank}(x)$。
:::

::: exercise exr:cum-subset-rank {level=2}
证明$x \subseteq V_\alpha$当且仅当$\operatorname{rank}(x) \le \alpha$。由此推出$x \subseteq y$蕴含$\operatorname{rank}(x) \le \operatorname{rank}(y)$，并且$\operatorname{rank}(V_\alpha) = \alpha$。
:::

::: exercise exr:cum-v-omega-countable {level=2}
证明$V_\omega$是可数的，且不使用选择公理。然后证明$|V_{\omega + \alpha}| = \beth_\alpha$对每个序数$\alpha$成立。在哪个步骤中需要选择公理？
:::

::: exercise exr:cum-compute-sizes {level=2 compute=true}
使用@alg:cum-stage计算$n \le 5$时的$|V_n|$。对每个$n \le 5$，统计$V_n$中各秩的成员数，并与$|V_{r+1}| - |V_r|$比较。
:::

::: exercise exr:cum-compute-rank {level=2 compute=true}
使用@alg:cum-rank计算编码$0$至$20$以及编码$1000$、$65535$和$2^{40}$对应的集合的秩。对于哪些编码$c$，$\operatorname{rank}(c)$等于$c$的比特长度？
:::

::: exercise exr:cum-compute-closure {level=2 compute=true}
使用@alg:cum-transitive-closure计算编码为$x = 4, 16, 100, 1000$的集合的$\operatorname{TC}(x)$。小于$64$的编码中哪些是传递的？把它们与冯·诺依曼数$0, 1, 2, 3, 4$的编码比较。
:::

::: exercise exr:cum-foundation-converse {level=3}
在不假定基础公理的ZF系统中，设$\mathrm{WF} = \bigcup_\alpha V_\alpha$。证明：基础公理成立当且仅当每个集合都属于$\mathrm{WF}$。一个方向是@thm:cum-foundation-hierarchy；另一个方向，证明$\mathrm{WF}$的每个非空子集都有一个秩最小的成员。
:::

::: exercise exr:cum-omega-one {level=3}
证明$V_{\omega_1}$不是替换公理的模型。利用$\omega$上使其良序的关系：每个这样的关系都属于$V_{\omega + 2}$，且其序型是可数序数。
:::

::: exercise exr:cum-inaccessible-model {level=3}
设$\kappa$是不可达的。

1. 写出$V_\kappa$中幂集公理和替换公理模式的证明，并说明$\kappa$的每条性质用在哪里。
2. 设$\kappa$为一个不可数基数，且$V_\kappa$是ZFC的一个模型。证明$\kappa$是一个强极限基数。
:::

::: exercise exr:cum-reflection-one {level=3}
设$\psi(x, y)$是一个所有量词都有界的公式，并设$\varphi(x) = \exists y\, \psi(x, y)$。只对$\varphi$证明@thm:cum-reflection，用封闭论证，但不对公式作归纳。然后证明：对$\varphi$具有封闭性质的那些极限序数$\alpha$构成闭类：这类序数的极限也具有该性质。
:::

::: exercise exr:cum-zermelo-paper {level=4 source=zermelo1930}
策梅洛1930年的论文在一组原素对象（即不是集合的对象）上构建累积层次，其标题提到“边界数”（Grenzzahlen）。阅读该论文，说明它的边界数与@def:cum-inaccessible中的不可达基数以及@thm:cum-inaccessible-model有什么关系。
:::

::: exercise exr:cum-levy-paper {level=4 source=levy1960}
1960年Lévy的文章研究了反射原理和强无穷的公理方案。陈述其中一条原理，并与@thm:cum-reflection进行比较：哪一条是ZF中的定理，哪一条是新的公理？
:::
