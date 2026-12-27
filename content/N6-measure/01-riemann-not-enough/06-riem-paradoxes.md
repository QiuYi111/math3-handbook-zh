---
title: 悖论性分解
---

维塔利集破坏可数可加性。在三维空间中，有限可加性也被破坏：一个球可以切成有限多块，经刚性移动拼成两个同样大小的球。我们先用词树来看这个机制，它可以用图画出。

## 由两个字母构成的词

以字母$a$、$b$、$a^{-1}$、$b^{-1}$构成的约化词，是不含相邻互逆字母的有限字符串，例如$a b^{-1} a a$；空词记作$e$。两个词相乘，就是把它们依次写在一起并约去相邻的互逆字母，如$(a b) \cdot (b^{-1} a) = a a$。这样得到由$a$和$b$生成的自由群$F$。@fig:riem-free-group把词画成一棵树，每个词与比它长一个字母的词相连。

::: figure fig:riem-free-group {fig=n6-riem-free-group width=0.95}
长度不超过$4$的约化词构成的树：从$w$出发，到$wa$的边向右，到$w a^{-1}$的边向左，到$wb$的边向上，到$w b^{-1}$的边向下。左图：以$a$、$a^{-1}$、$b$、$b^{-1}$开头的词，构成空词$e$周围的四块$W(a)$、$W(a^{-1})$、$W(b)$、$W(b^{-1})$。右图：在$W(a^{-1})$左边乘$a$得到$a W(a^{-1})$，即所有不以$a$开头的词；乘$W(a)$则得到整棵树。
:::

设$W(x)$为以字母$x$开头的约化词的集合。则$F$是不相交并集
$$ F = \{e\} \cup W(a) \cup W(a^{-1}) \cup W(b) \cup W(b^{-1}) . $$
现在把片段$W(a^{-1})$左乘$a$。词$a^{-1} w$变成$w$，而$w$是任意不以$a$开头的约化词，包括$e$。所以$a W(a^{-1})$是所有不以$a$开头的词的集合，并且
$$ F = W(a) \cup a W(a^{-1}) = W(b) \cup b W(b^{-1}) , $$ {#eq:riem-free-halves}
第二项同样如此。把这个群切成四块、移动其中两块，就得到了它的两倍。

## 悖论集合

同样的模式可以出现在任何有群作用的集合上。设$X$是一个集合，$G$是$X$的一群双射，即一个双射集合，其中每个映射的逆以及任意两个映射的复合都仍在其中。

::: definition def:riem-paradoxical (悖论性分解)
一个集合$E \subseteq X$在$G$下具有**悖论性分解**，如果存在不相交的集合$A_1, \dots, A_n, B_1, \dots, B_k \subseteq E$以及映射$g_1, \dots, g_n, h_1, \dots, h_k \in G$，使得
$$ E = g_1 A_1 \cup \dots \cup g_n A_n = h_1 B_1 \cup \dots \cup h_k B_k . $$
则称集合$E$为悖论集。
:::

由@eq:riem-free-halves可知，自由群$F$在其自身元素的左乘法下是悖论性的。悖论性集合没有合理的大小。

::: proposition prop:riem-paradox-no-measure (悖论集合没有大小)
设$m$定义在$X$的所有子集上，取值于$[0, \infty]$，有限可加，并且在$G$下不变：对所有$g \in G$和$A \subseteq X$有$m(gA) = m(A)$。若$E$在$G$下是悖论性的，则$m(E) = 0$或$m(E) = \infty$。
:::

::: proof
有限可加性推出单调性（同@prop:riem-wish-consequences），并且对所有$C$和$D$有$m(C \cup D) \le m(C) + m(D)$，因为$C \cup D$是$C$与$D \setminus C$的不相交并集。取@def:riem-paradoxical中的集合，
$$ m(E) \ge \sum_{i=1}^{n} m(A_i) + \sum_{j=1}^{k} m(B_j) = \sum_{i=1}^{n} m(g_i A_i) + \sum_{j=1}^{k} m(h_j B_j) \ge m(E) + m(E) . $$
所以$m(E) \ge 2 m(E)$，只剩下$0$和$\infty$。
:::

## 巴拿赫-塔尔斯基定理

豪斯多夫于1914年发现空间的两个旋转，它们的行为如同$a$和$b$：由它们构成的任何非空约化词都不是恒等旋转@hausdorff1914。选择公理从球面上每个旋转轨道中选一个点，每个轨道像树一样被切开，巴拿赫和塔尔斯基再推广到球体@banachtarski1924。

::: theorem thm:riem-banach-tarski (巴拿赫-塔斯基)
$\mathbb{R}^3$的闭单位球在刚体运动群（$\mathbb{R}^3$的旋转与平移及其复合）下有悖论性分解。五块就够了。
:::

@tomkowiczwagon2016给出了完整的证明。利用@prop:riem-paradox-no-measure可得：

::: corollary cor:riem-no-volume-on-all-sets (空间中并非所有子集上都有体积)
在所有$\mathbb{R}^3$的子集上，不存在在刚体运动下不变的有限可加函数，能给单位球赋一个$(0, \infty)$中的大小。
:::

在直线上和平面中，这样的函数存在@banach1923。差别在于群：直线的平移彼此可交换且$ab \ne ba$，所以不含$F$的副本；而空间的旋转由豪斯多夫定理含有。

所以在$\mathbb{R}^3$中，即使在所有子集上，有限可加性也无法保持；从第二章起，我们只考虑可测集。

::: check chk:riem-paradoxes
1. 计算$(a b^{-1} a) \cdot (a^{-1} b a)$及其逆元。
2. 列出长度不超过 $1$ 的 $b W(b^{-1})$ 的所有词，并说明为什么 $b W(b^{-1})$ 和 $W(b)$ 互不相交。
3. 在@eq:riem-free-halves中，五个集合$\{e\}$、$W(a)$、$W(a^{-1})$、$W(b)$、$W(b^{-1})$中的哪一个未被使用？这对@def:riem-paradoxical有影响吗？
:::
