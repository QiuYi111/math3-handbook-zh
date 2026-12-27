---
title: 答案与解法
---

## 自我检测

::: answer chk:cum-stages
1. 集合$\{\{\emptyset\}\}$有编码$2^1 = 2$，所以$\{\{\{\emptyset\}\}\}$有编码$2^2 = 4$。集合$V_3$的成员有编码$0$到$3$，所以该集合不在$V_3$中。它在$V_4$中，其编码为$0$到$15$。
2. 集合$\{\{\emptyset\}\}$和$\{\emptyset, \{\emptyset\}\}$，编码分别为$2$和$3$。
3. $V_\omega$的每个成员都在某个$V_n$中，$V_n$的成员都是有限集。集合$V_\omega$是无限集。此外，没有集合是自身的成员。
:::

::: answer chk:cum-rank
1. 秩分别是$2$、$3$和$\omega$。对第二个集合，$\operatorname{rank}(\{\{\emptyset\}\}) = 2$，所以该集合的秩是$\max(0 + 1, 2 + 1) = 3$。
2. $\{\{\{\emptyset\}\}, \{\emptyset\}, \emptyset\}$.
3. $x \in V_\alpha$当且仅当$\alpha > 5$，所以$x$在$V_6, V_7, \dots$中，也在每个满足$\alpha \ge 6$的$V_\alpha$中。
:::

::: answer chk:cum-epsilon-induction
1. 假设每个$y \in x$处于某个阶段，设$\alpha_y$为这样的最小序号。替换得到集合$\{\alpha_y : y \in x\}$，其上确界为$\alpha$。则有$x \subseteq V_\alpha$，因此$x \in V_{\alpha + 1}$。该步骤使用了替换法则。通过$\in$-归纳法，可得@thm:cum-foundation-hierarchy的第二个证明。
2. 不。由归纳法得$F(n) = n$对于$n \in \omega$，但$F(\omega) = \omega + 1$，而$\operatorname{rank}(\omega) = \omega$。两者在成员具有最大序数的集合上一致，并在$\emptyset$上一致。
:::

::: answer chk:cum-where
1. $\omega + 2$.
2. 否。一对实数的序数是$\omega + 6$，所以$\mathbb{R} \times \mathbb{R}$的序数是$\omega + 7$。它是$V_{\omega + 7}$的子集，也是$V_{\omega + 8}$的成员。
3. 不对。集合$\mathcal{P}(\omega)$的秩是$\omega + 1$，所以它属于$V_{\omega + 2}$，但它的幂集的秩是$\omega + 2$。该证明使用了$\operatorname{rank}(x) + 1 < \lambda$，这需要一个极限$\lambda$。
:::

::: answer chk:cum-inaccessible
1. $\aleph_\omega$是奇异的，因为它的紧致性是$\omega$。$\aleph_1$不是强极限，因为$2^{\aleph_0} \ge \aleph_1$。
2. 都同意。$\mathbb{R} \in V_{\omega + 6}$和$V_{\omega + \omega} \in V_{\omega + \omega + 1}$，且两个阶段均低于$\kappa$。
3. 正则性限制了$F$在$\kappa$以下的值的秩，以及极限阶段的大小。强极限性质给出$|V_{\alpha + 1}| = 2^{|V_\alpha|} < \kappa$，由此可得对每个$x \in V_\kappa$都有$|x| < \kappa$。
:::

::: answer chk:cum-reflection
1. 第一个是肯定的：$V_\omega$具有传递性，因此$x \in V_\omega$中的每一个元素属于$V_\omega$。第二个是否定的：该命题在$V$中为真，但在$V_\omega$中为假。每个$x$属于$V_\omega$，都是有限的，且存在一个从某个$n \in \omega$到$x$的双射，这个双射本身属于$V_\omega$，所以$x$在$V_\omega$中也是有限的。
2. 在$V_{\omega + \omega}$中成立，在@prop:cum-zermelo-model中成立，也在$V$中成立。它没有参数，因此$V_{\omega + \omega}$反映了它。
3. 证明需要一个句子 $\sigma$ 来证明全部的 ZFC。ZFC 证明了 ZFC 的每一个有限部分都有一个模型 $V_\alpha$，一次一个有限部分。但它并未证明某个模型 $V_\alpha$ 是所有公理的模型。
:::

## 练习题

::: solution exr:cum-list-stages
$V_2 = \{\emptyset, \{\emptyset\}\}$，带有代码$0$和$1$。$V_3 = \{\emptyset, \{\emptyset\}, \{\{\emptyset\}\}, \{\emptyset, \{\emptyset\}\}\}$，带有代码$0$、$1$、$2$和$3$。这些树分别为：一个单节点；一个根节点带一个子节点；一个根节点带一个子节点，该子节点又带一个子节点；以及一个根节点带两个子节点，其中一个是带有一个子节点的。@fig:cum-small-stages展示了它们。
:::

::: solution exr:cum-small-ranks
1. $3$. 2. $\{\emptyset, \{\emptyset\}\}$ 的秩是 $2$，因此该集合的秩是 $3$。3. $\max(5 + 1, 4 + 1) = 6$，因为 $\{3\}$ 的秩是 $4$。4. $\{\omega\}$ 和 $\omega + 1 = \omega \cup \{\omega\}$ 的秩都是 $\omega + 1$。5. 每一对 $(m, n)$ 都有有限秩 $\max(m, n) + 2$，且这些秩是无界的，因此 $\omega \times \omega$ 的秩是 $\omega$。
:::

::: solution exr:cum-v4-size
$|V_4| = 2^4 = 16$。秩恰好为$3$的元素，是$V_4$中不在$V_3$里的那些，所以共有$16 - 4 = 12$个。由$V_5$中的两个成员构成的元素，是$V_4$中两个不同成员组成的一对，所以共有$\binom{16}{2} = 120$个。
:::

::: solution exr:cum-stage-transitive
设$x$传递，且$z \in y \in \mathcal{P}(x)$。则$y \subseteq x$，所以$z \in x$，所以$z \subseteq x$，且$z \in \mathcal{P}(x)$。反之，设$\mathcal{P}(x)$传递，且$z \in y \in x$。则$y \in \{y\} \in \mathcal{P}(x)$，所以$y \in \mathcal{P}(x)$，即$y \subseteq x$，且$z \in x$。第二个证法对$\alpha$用归纳法：$V_0$传递；$V_\alpha$传递时，$V_{\alpha + 1} = \mathcal{P}(V_\alpha)$传递；传递集的并仍传递。
:::

::: solution exr:cum-rank-powerset
由@exr:cum-subset-rank可知，$y \subseteq x$蕴含$\operatorname{rank}(y) \le \operatorname{rank}(x)$。每个$y \in \mathcal{P}(x)$的秩至多为$\operatorname{rank}(x)$，且$x$本身属于$\mathcal{P}(x)$。因此，由@prop:cum-rank-properties的第3部分可知$\operatorname{rank}(\mathcal{P}(x)) = \operatorname{rank}(x) + 1$。同一部分也给出$\operatorname{rank}(\{x\}) = \operatorname{rank}(x) + 1$。$\bigcup x$中的每一个成员属于某个$y \in x$，因而其秩低于$\operatorname{rank}(y) < \operatorname{rank}(x)$；故得$\operatorname{rank}(\bigcup x) \le \operatorname{rank}(x)$。对于$x = \omega$、$\bigcup \omega = \omega$，它们的秩相等。
:::

::: solution exr:cum-subset-rank
由@def:cum-rank可知，$\operatorname{rank}(x) \le \alpha$推出$x \subseteq V_{\operatorname{rank}(x)} \subseteq V_\alpha$。反之，若$x \subseteq V_\alpha$，则$\alpha$是定义中的一个序数，因此最小的序数至多为$\alpha$。若$x \subseteq y$，则$x \subseteq y \subseteq V_{\operatorname{rank}(y)}$，所以$\operatorname{rank}(x) \le \operatorname{rank}(y)$。最后，$V_\alpha \subseteq V_\alpha$推出$\operatorname{rank}(V_\alpha) \le \alpha$，且由@prop:cum-rank-properties，第一部分知$\alpha \subseteq V_\alpha$，故得$\alpha = \operatorname{rank}(\alpha) \le \operatorname{rank}(V_\alpha)$。
:::

::: solution exr:cum-v-omega-countable
由@thm:zfc-ackermann，$V_\omega$到$\omega$的阿克曼编码是一个双射，所以$V_\omega$可数，且这个双射的构造不需要选择公理。第二个结论对$\alpha$用归纳法证明。当$\alpha = 0$时，$|V_\omega| = \aleph_0 = \beth_0$。后继情形，$|V_{\omega + \alpha + 1}| = 2^{|V_{\omega + \alpha}|} = 2^{\beth_\alpha} = \beth_{\alpha + 1}$。极限情形$\lambda$，$V_{\omega + \lambda}$是满足$\alpha < \lambda$的各个$V_{\omega + \alpha}$的并。它的大小至少是每个$\beth_\alpha$，至多是$|\lambda| \cdot \sup_{\alpha < \lambda} \beth_\alpha = \beth_\lambda$，这由@thm:crd-union-bound得出。并集大小估计要用选择公理，为并集中的每个集合各选一个双射；对未良序化的集合使用基数，同样要用选择公理。
:::

::: solution exr:cum-compute-sizes
该程序给出$|V_n| = 0, 1, 2, 4, 16, 65536$。在$V_5$中，有$1, 1, 2, 12, 65520$个属于等级$0, 1, 2, 3, 4$的成员。这些是$|V_{r+1}| - |V_r|$对于$r = 0, \dots, 4$的差集，因为等级$r$的成员是属于$V_{r+1}$但不在$V_r$中的成员。
:::

::: solution exr:cum-compute-rank
码$0$到$20$的秩依次为$0, 1, 2, 2, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 4, 4, 4, 4, 4$。码$1000$和$65535$的秩为$4$，码$2^{40}$的秩为$5$，因为$40$的成员是$3$和$5$，它们的秩分别为$2$和$3$。只有码$0$到$7$，秩才恰好等于比特长度。从$8$起，码$t(r)$到$t(r + 1) - 1$的秩都是$r$，增长远慢于比特长度。
:::

::: solution exr:cum-compute-closure
$\operatorname{TC}(4) = 7$，其成员为$0, 1, 2$。$\operatorname{TC}(16) = 23$，其成员为$0, 1, 2, 4$。$\operatorname{TC}(100) = 103$，其成员为$0, 1, 2, 5, 6$。$\operatorname{TC}(1000) = 1007$，其成员为$0, 1, 2, 3, 5, 6, 7, 8, 9$。小于$64$的传递码是$0, 1, 3, 7, 11, 15, 23, 31, 39, 47, 55, 63$。冯·诺伊曼数$0, 1, 2, 3, 4$的码为$0, 1, 3, 11, 2059$，所以其中前四个在这个列表里。其余的是不是序数的传递集，例如码$7 = \{0, 1, \{1\}\}$，即$\{\emptyset, \{\emptyset\}, \{\{\emptyset\}\}\}$。
:::

::: solution exr:cum-foundation-converse
假设每个集合都在$\mathrm{WF}$中，设$x$为非空集合。$x$的每个成员都有秩，所以总有某个$y \in x$的秩最小。若$z \in x \cap y$，则由@prop:cum-rank-properties第2部分得$\operatorname{rank}(z) < \operatorname{rank}(y)$，与$y$的取法矛盾。所以$x \cap y = \emptyset$，基础公理成立。@prop:cum-rank-properties各部分的证明只用到阶段，不用基础公理，所以在$\mathrm{WF}$中不假设它也成立。
:::

::: solution exr:cum-omega-one
每个关系$R \subseteq \omega \times \omega$的秩至多为$\omega$，故$R \in V_{\omega + 1}$，且$\omega$的良序集$W$属于$V_{\omega + 2}$。每个无限可数序数$\beta$都是某个$R \in W$的序型，而某个$R \in W$的每个序型都是无限且可数的。对$R$的 Mostowski 塌缩是到$\beta$的同构，后者是一个秩低于$\omega_1$的数对集合，故它在$V_{\omega_1}$中。因此公式“$\beta$是$R$的序型”在$V_{\omega_1}$中与在$V$中含义相同。在$V_{\omega_1}$中使用替换公理会使命题中该映射的值域$\omega_1 \setminus \omega$成为$V_{\omega_1}$的成员，但这个值域的秩是$\omega_1$。
:::

::: solution exr:cum-inaccessible-model
1. 幂集：若$x \in V_\kappa$，则$\operatorname{rank}(\mathcal{P}(x)) = \operatorname{rank}(x) + 1 < \kappa$，因为$\kappa$是极限。$x$在$V_\kappa$中的子集都是$x$的子集，因此$\mathcal{P}(x)$在$V_\kappa$中意义相同。这仅使用了$\kappa$是极限序数这一事实。替换公理用于证明@thm:cum-inaccessible-model。它利用强极限性质得到$|x| < \kappa$，并利用正则性来限制值的秩。
2. 设$\mu < \kappa$为一个基数。则$\mu \in V_\kappa$，且$\mathcal{P}(\mu) \in V_\kappa$由$V_\kappa$中的幂集公理得出，其含义同$V$中的定义。由$V_\kappa$中的选择公理，存在一个从$\mathcal{P}(\mu)$到序数$\beta \in V_\kappa$的双射，属于$V_\kappa$。则$2^\mu = |\beta| \le \beta < \kappa$。
:::

::: solution exr:cum-reflection-one
对于每个满足$\exists y\, \psi(x, y)$的$x$，令$f(x)$为存在见证$y \in V_\gamma$的最小序数$\gamma$，并对其他$x$令$f(x) = 0$。对于序数$\delta$，令$g(\delta) = \sup\{f(x) + 1 : x \in V_\delta\} + \delta + 1$；由替换公理，它存在。令$\beta_0 = \beta$、$\beta_{m+1} = g(\beta_m)$和$\alpha = \sup_m \beta_m$。对于$x \in V_\alpha$，若$\varphi(x)$，则见证位于$V_\alpha$中，且$\psi^{V_\alpha}(x, y)$成立，因为$\psi$有界且$V_\alpha$传递。反之，$\varphi^{V_\alpha}(x)$给出一个满足$\psi(x, y)$的$y \in V_\alpha$。对于闭类，令$\alpha$为具有该性质的序数$\alpha_i$的极限。每个$x \in V_\alpha$都位于某个$V_{\alpha_i}$中，因此见证位于$V_{\alpha_i} \subseteq V_\alpha$中。
:::

::: solution exr:cum-zermelo-paper
Zermelo的边界数是其公理模型的高度；替换公理对这些模型的所有子类成立，而不只对可定义的子类成立。没有原子元素时，这样的模型是一个阶段$V_\kappa$。在ZFC中，基数$\kappa$不可达，当且仅当$V_\kappa$以二阶意义是ZFC的模型；这就是Zermelo的分类定理。@thm:cum-inaccessible-model是从$\kappa$推出该模型这一方向，针对一阶公理。原子元素只改变底层阶段：以原子元素集合$U$为基础的层级从$U$开始，而不是从$\emptyset$开始。
:::

::: solution exr:cum-levy-paper
论文中的原理比@thm:cum-reflection要求的更多。我们的原理给出一个阶段$V_\alpha$，其中$\alpha$是极限序数，而且它是ZF的定理。若一个原理要求反射阶段$V_\alpha$具有额外性质，例如不可达基数$\alpha$，它便证明了具有该性质的序数存在。如果它证明了不可达基数存在，那么当ZFC一致时，它不是ZFC的定理，见第10.5节。这样的原理是新的公理，正如论文标题所说，是强无穷公理。
:::
