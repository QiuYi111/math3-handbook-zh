---
title: 练习
---

在这些练习中，若未作其他说明，$\kappa$是一个可测基数。若$U$是$\kappa$上的一个非主$\kappa$-完备超滤子，则$j : \mathbf{V} \to M$是第10.5节中它的嵌入。

::: exercise exr:msbl-principal {level=1}
设$S$为一个集合，且$a \in S$。证明主超滤子$U = \{A \subseteq S : a \in A\}$对每个无限基数$\mu$都是$\mu$-完备的。也证明其逆命题：若$S$上的一个超滤子对每个无限基数$\mu$都是$\mu$-完备的，则它是主超滤子。
:::

::: exercise exr:msbl-small-unions {level=1}
设$\mu$为一个无限基数，$U$是$S$上的超滤子。证明：$U$是$\mu$-完备的，当且仅当任意少于$\mu$个测度为$0$的集合的并集测度为$0$。然后证明：若$U$是$\mu$-完备的，且$S$被划分为少于$\mu$个部分，则恰好有一个部分是大的。
:::

::: exercise exr:msbl-omega {level=1}
证明$\omega$满足可测基数的定义，只是将“不可数”一词省略。在@thm:msbl-inaccessible的证明中，哪一部分对$\omega$也成立？是否存在一个在$\omega$上的非主超滤子，使得每个具有$f(n) < n$的函数在一大集合上都恒定于一大集合？
:::

::: exercise exr:msbl-not-moved {level=1}
设$f : \kappa \to \omega_5$为一个函数。证明存在$\beta < \omega_5$使得$[f] = \beta$成立。$j(\omega)$、$j(\omega_5)$和$j(\{3, \omega\})$是什么？证明对每个$\alpha < \kappa$都有$j(\kappa + \alpha) = j(\kappa) + \alpha$成立。
:::

::: exercise exr:msbl-small-sets {level=2}
设$U$是集合$S$上的一个非主$\kappa$-完备超滤子。证明：若$A \subseteq S$满足$|A| < \kappa$，则其测度为$0$。因此，若$|S| = \kappa$，则每个大集都有$\kappa$个元素。找出$S = \kappa^+$上的一个这样的$U$，它有一个只含$\kappa$个元素的大集。
:::

::: exercise exr:msbl-club {level=2}
设$U$是$\kappa$上的一个正规超滤子，$C \subseteq \kappa$是一个闭无界集。证明$C \in U$：先用函数$\xi \mapsto \sup(C \cap \xi)$，再用$j(C)$。
:::

::: exercise exr:msbl-regular-cardinals {level=2}
设$U$是$\kappa$上的一个正规超滤子。用第10.3节的方法证明$\{\alpha < \kappa : \alpha \text{ is a regular cardinal}\} \in U$。假设$\operatorname{cf} \alpha < \alpha$在一个大集上成立。对每个这样的$\alpha$选取一个共尾函数；证明时先对$\operatorname{cf}$用一次正规性，再对共尾函数的每个位置各用一次正规性。
:::

::: exercise exr:msbl-gch {level=2}
假设对每个无限基数$\alpha < \kappa$，都有$2^\alpha = \alpha^+$。证明$2^\kappa = \kappa^+$。只要该等式在某个正规超滤子的一个大集上成立就够了。
:::

::: exercise exr:msbl-v-kappa {level=2}
设$U$是$\kappa$上的一个非主$\kappa$-完备超滤子。证明$V_{\kappa + 1} \subseteq M$和$V_{\kappa + 2} \not\subseteq M$。
:::

::: exercise exr:msbl-principal-ult {level=2}
设$U$是$S$上的主超滤子，由所有包含点$a$的集合组成。证明$\operatorname{Ult}(\mathbf{V}, U)$的坍缩把$[f]$送到$f(a)$。因此$M = \mathbf{V}$，且$j$是恒等映射。
:::

::: exercise exr:msbl-limits {level=2}
证明存在$\kappa$个不可达基数$\alpha < \kappa$，使得$\alpha$是不可达基数的极限。再对新类型的基数不可达的极限证明同样的结论。
:::

::: exercise exr:msbl-tree-property {level=2}
设$T$是高度为$\kappa$的树，每一层都非空且节点数少于$\kappa$。证明$T$有一条与每一层都相交的分支。因此，在$\kappa$上不存在阿隆佐杰在$\omega_1$上所发现的那种树（@thm:gchl-aronszajn）。
:::

::: exercise exr:msbl-iterate {level=3}
设$U$是$\kappa$上的一个非主$\kappa$-完备超滤子。

1. 证明在$M$中，集合$j(U)$是$j(\kappa)$上的非主$j(\kappa)$-完备超滤子。设$k : M \to N$是由$M$在$j(U)$上定义的嵌入。它的临界点是什么？
2. 证明对每个集合 $x$，都有 $k(j(x)) = j(j(x))$；且限制 $j \restriction M$ 是 $M$ 到 $N$ 的初等嵌入。因此，$k$ 和 $j \restriction M$ 是 $M$ 到 $N$ 的两个嵌入，且在所有集合 $j(x)$ 上一致。证明它们是不同的。
3. 设$U^2$为所有满足$\{\alpha : \{\beta : (\alpha, \beta) \in X\} \in U\} \in U$的$X \subseteq \kappa \times \kappa$构成的集合族。证明$U^2$是非主$\kappa$-完备超滤子，且它的嵌入是$k \circ j : \mathbf{V} \to N$。
:::

::: exercise exr:msbl-l-of-u {level=3}
设$U$是$\kappa$上的一个正规超滤子，且设$W = U \cap \mathbf{L}[U]$。

1. 为什么$W$属于$\mathbf{L}[U]$？证明“$W$是$\kappa$上的正规超滤子”在$\mathbf{L}[U]$中为真。因此$\kappa$在那里是可测的。
2. 证明$\mathbf{L}[U] = \mathbf{L}[W]$。因此$\mathbf{L}[U]$满足语句“$\mathbf{V} = \mathbf{L}[D]$，对某个正规超滤子$D$”。
:::

::: exercise exr:msbl-real-valued {level=3 source=ulam1930}
设$m : \mathcal{P}(S) \to [0, 1]$具有第10.1节中的性质1至3，且设$m$没有原子。

1. 设$m(A) > 0$，且设$\varepsilon > 0$。找一个$B \subseteq A$，满足$0 < m(B) < \varepsilon$。
2. 设$m(A) > 0$。找一个$B \subseteq A$，满足$m(B) = m(A) / 2$。逐步挑出互不相交的$A$的子集。每一步都选取一个测度至少为可能值一半的集合。
3. 把$S$切成两半、四份，依此类推。把各部分的编号作为二进制数字，得到映射$\varphi : S \to [0, 1]$。证明$\nu(X) = m(\varphi^{-1}(X))$是$[0, 1]$的所有子集上的测度，并且对每个点$x$都有$\nu(\{x\}) = 0$，且它延拓了勒贝格测度。
4. 证明$\omega_1$上不存在具有性质1至3的函数。对$\beta < \omega_1$使用单射$f_\beta : \beta \to \omega$，并使用集合$A_{n, \xi} = \{\beta > \xi : f_\beta(\xi) = n\}$。如果存在第3部分中那样的测度，会对CH产生什么后果？
:::

::: exercise exr:msbl-kunen {level=4 source=kunen1971}
本题证明@thm:msbl-kunen。设在$j : \mathbf{V} \to \mathbf{V}$中定义一个非平凡的初等嵌入；其中“类”是指满足以下条件的任何类：对涉及$j$的公式，分离公理和替换公理成立。设$\kappa_0 = \operatorname{crit}(j)$、$\kappa_{n + 1} = j(\kappa_n)$和$\lambda = \sup_n \kappa_n$。

1. 证明$\lambda$是基数，$j(\lambda) = \lambda$和$j(\lambda^+) = \lambda^+$。
2. 设$S = \{\beta < \lambda^+ : \operatorname{cf} \beta = \omega\}$。证明$S$是不相交的平稳集$S_\alpha$的并集，其中$\alpha < \kappa_0$成立。对$\xi < \lambda^+$和$\eta < \lambda$使用单射$f_\beta : \beta \to \lambda$以及集合$\{\beta \in S : \beta > \xi, \ f_\beta(\xi) = \eta\}$。可以用到：在$\lambda^+$中，至多$\lambda$个闭无界集的交集仍是闭无界集。
3. 设$(T_\alpha)_{\alpha < \kappa_1}$是序列$(S_\alpha)_{\alpha < \kappa_0}$在$j$下的像。证明集合$T_\alpha$是平稳的，并且把$S$分割成互不相交的部分，并且对$\alpha < \kappa_0$有$T_\alpha = j(S_\alpha)$。
4. 证明：对每个$\beta \in C \cap S$，都存在一个闭无界集$C \subseteq \lambda^+$，使得$j(\beta) = \beta$。
5. 考察一个$\beta \in C \cap T_{\kappa_0}$，并找出矛盾。你在何处使用了选择公理？你在何处使用了$j$的取值为$\mathbf{V}$中的任意元素？
:::

::: exercise exr:msbl-sixty {level=2 compute=true}
使用工具包`examples/F9/measurable`。对种子$1, \dots, 20$，在`Points(60)`上的所有配对中取20种着色`Random(seed, 2)`。`Homogeneous`找到的最大同色集是什么？`Bound`保证了什么？与`Largest`比较，后者找到了最大规模的同色集。
:::

::: exercise exr:msbl-lean {level=2 lean=true}
在Lean中陈述并证明@prop:msbl-least。可数完备超滤子是带有实例`CountableInterFilter (U : Filter α)`的`U : Ultrafilter α`。“最小”一词变成一个假设：每个具有这种非主超滤子的类型至少有`#α`个元素。结论是`CardinalInterFilter (U : Filter α) #α`。
:::

## 谈谈它

- *向朋友解释。* 用@fig:msbl-scott解释可测基数为什么与$\mathbf{V} = \mathbf{L}$矛盾。不要使用“超幂”这个词。
- 我们无法证明大基数存在，也无法证明它们是一致的。为什么研究集合论的人相信它们呢？什么会改变你的看法？
- *讲给同学听。* 六个人围坐在桌旁，任意两人要么认识，要么不认识。找出三人彼此都认识，或者三人中任意两人都不认识。然后问：如果有$\kappa$个人，这个证明会怎样？
- 项目：修改工具包，让它选择颜色前先预看几步。对100个点，它找到的集合能好多少？
