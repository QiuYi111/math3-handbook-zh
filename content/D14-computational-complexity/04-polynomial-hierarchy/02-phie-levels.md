---
title: 带长度界的量词
---

第$k$层允许$k$个交替量词。对长度已知的词，我们把一组词写成一个词：$\langle x, y_1 y_2 \cdots y_k \rangle$是$x$与词$y_1 y_2 \cdots y_k$的配对（@sec:tihi-machines）。所有词都在$\{0, 1\}$上。

::: definition def:phie-hierarchy (多项式层次) {lean="none: Mathlib has no classes defined by time"}
设$k \geq 1$。集合$A$属于$\Sigma_k^p$，当且仅当存在多项式$q$和集合$D \in \mathrm{P}$，使得对每个词$x$
$$ x \in A \iff \exists y_1 \, \forall y_2 \, \exists y_3 \cdots \mathsf{Q} y_k \; \langle x, y_1 y_2 \cdots y_k \rangle \in D . $$ {#eq:phie-sigma}
这里每个$y_i$遍历长度为$q(|x|)$的词，$k$个量词交替出现，$\mathsf{Q}$在$k$为奇数时是$\exists$，$k$为偶数时是$\forall$。集合$D$称为*矩阵*。若一个集合的形式与上述相同，但量词从$\forall$开始，则它属于$\Pi_k^p$。我们记$\Sigma_0^p = \Pi_0^p = \mathrm{P}$。**多项式层次**是类$\mathrm{PH} = \bigcup_{k \geq 0} \Sigma_k^p$。
:::

由@def:npc-verifier，$\Sigma_1^p = \mathrm{NP}$（@exr:phie-sigma-one）。由于$\neg \exists$是$\forall \neg$，一个集合属于$\Pi_k^p$当且仅当它的补集属于$\Sigma_k^p$。所以$\Pi_1^p = \mathrm{coNP}$。@sec:phie-opening中的第4题属于$\Pi_2^p$：$y_1$是电路$D$，用填充把它写成长度只依赖于$|x|$的词，而$y_2$是输入$a$。

## 量词的规则

如果矩阵能算出这些长度，它们可以不同。因此，同类的两个量词可以合并为一个。

::: proposition prop:phie-rules (量词的规则) {lean="none: Mathlib has no classes defined by time"}
设 $k \geq 1$。

1. 设$p$为多项式，$\ell_1, \dots, \ell_k$为从词到数的函数，满足$\ell_i(x) \leq p(|x|)$，并且有机器能在多项式时间内由$x$算出$1^{\ell_i(x)}$。若$D \in \mathrm{P}$，且$x \in A$等价于@eq:phie-sigma，其中$y_i$遍历长度为$\ell_i(x)$的词，则$A \in \Sigma_k^p$。对$\Pi_k^p$也成立。
2. $\Sigma_k^p \cup \Pi_k^p \subseteq \Sigma_{k+1}^p \cap \Pi_{k+1}^p$.
3. 设$B \in \Pi_k^p$，$p$为多项式。则满足$\exists y \in \{0, 1\}^{p(|x|)} \; \langle x, y \rangle \in B$的$x$组成的集合属于$\Sigma_{k+1}^p$。若$B \in \Sigma_k^p$，同一集合属于$\Sigma_k^p$。
4. 如果$A \leq_p B$且$B \in \Sigma_k^p$，则$A \in \Sigma_k^p$。对$\Pi_k^p$也成立。
:::

::: proof
1. 令每个$y_i$遍历长度为$p(|x|)$的词。新矩阵$D'$把每个$y_i$截取为前$\ell_i(x)$个字母，然后询问$D$。关于$y$的前$\ell$个字母的陈述，对某个长度为$p(|x|)$的词$y$成立，当且仅当它对某个长度为$\ell$的词成立；“所有”也是这样。因此，量词的真值不变。矩阵$D'$属于$\mathrm{P}$，因为它能在多项式时间内算出$1^{\ell_i(x)}$。
2. 在最后或最前面，给矩阵忽略的词加一个量词。
3. 设$B$的多项式为$q$，矩阵为$E$。对$|y| = p(|x|)$，配对$\langle x, y \rangle$的长度为$r = 2|x| + 2 + p(|x|)$。因此$x$属于该集合当且仅当$\exists y \, \forall z_1 \, \exists z_2 \cdots \; \langle \langle x, y \rangle, z_1 \cdots z_k \rangle \in E$，其中$k$个词$z_i$的长度为$q(r)$。由第1部分，该集合属于$\Sigma_{k+1}^p$。若$B \in \Sigma_k^p$，则陈述以$\exists y \, \exists z_1 \, \forall z_2$开头，$\exists y \, \exists z_1$是对词$y z_1$的一个量词。因此该集合属于$\Sigma_k^p$。
4. 设$f$为约化，可在时间$r(n)$内计算，设$B$的多项式为$q$，可取非递减。则对于$f(x)$，$x \in A$等价于@eq:phie-sigma，其矩阵为$B$的矩阵，词的长度为$q(|f(x)|) \leq q(r(|x|))$。第1部分适用。
:::

@fig:phie-levels展示了第2部分的包含关系，所以$\mathrm{PH}$也是类$\Pi_k^p$的并集。机器在多项式空间内逐个检查量词化词的所有取值，因此$\mathrm{PH} \subseteq \mathrm{PSPACE}$（@exr:phie-ph-pspace）。

::: figure fig:phie-levels {fig=d14-phie-levels width=0.85}
多项式层次的各层。从一个类连到上方的另一个类的线表示包含关系。由@sec:phie-oracles得到的类$\Delta_{k+1}^p$位于第$k$层与第$k + 1$层之间。
:::

## 当层级停止时

::: theorem thm:phie-collapse (层级止于某一层) {lean="none: Mathlib has no classes defined by time; @exr:phie-lean proves the abstract step"}
设 $k \geq 1$，且设 $\Sigma_k^p \subseteq \Pi_k^p$ 或 $\Pi_k^p \subseteq \Sigma_k^p$。则 $\Sigma_k^p = \Pi_k^p = \mathrm{PH}$。
:::

::: proof
另一个包含关系。设 $\Sigma_k^p \subseteq \Pi_k^p$ 和 $A \in \Pi_k^p$。则 $\overline{A} \in \Sigma_k^p \subseteq \Pi_k^p$，所以 $A \in \Sigma_k^p$。情形 $\Pi_k^p \subseteq \Sigma_k^p$ 中两类互换后相同。因此 $\Sigma_k^p = \Pi_k^p$。

提升一个等级。设 $A \in \Sigma_{k+1}^p$，其中多项式为 $q$，矩阵为 $D$。设 $B$ 为满足 $|y| = q(|x|)$ 且 $\langle x, y \rangle$ 的数对集合。
$$ \forall y_2 \, \exists y_3 \cdots \mathsf{Q} y_{k+1} \; \langle x, y \, y_2 \cdots y_{k+1} \rangle \in D , $$
其中$y_i$的长度为$q(|x|)$。因此由@prop:phie-rules的第1部分，$B \in \Pi_k^p$；且$x \in A$当且仅当存在长度为$q(|x|)$的$y$，使$\langle x, y \rangle \in B$成立。由于$B \in \Pi_k^p = \Sigma_k^p$，第3部分给出$A \in \Sigma_k^p$。所以$\Sigma_{k+1}^p = \Sigma_k^p$，由补集得$\Pi_{k+1}^p = \Pi_k^p = \Sigma_k^p$。

所有层次。现在 $\Sigma_{k+1}^p \subseteq \Pi_{k+1}^p$，因此该论证适用于 $k + 1$。由归纳法可知 $\Sigma_j^p = \Sigma_k^p$ 对所有 $j \geq k$ 成立，并且 $\mathrm{PH} = \Sigma_k^p$。
:::

我们说层级在第$k$层*停止*，或*坍缩*到该层（@fig:phie-collapse）。对$k = 1$，定理说：若$\mathrm{NP} = \mathrm{coNP}$，则$\mathrm{PH} = \mathrm{NP}$。对$k = 0$，前提总是成立。但$\mathrm{P} = \mathrm{NP}$蕴含$\mathrm{PH} = \mathrm{P}$（@exr:phie-p-np）。

::: figure fig:phie-collapse {fig=d14-phie-collapse width=0.85}
在第$2$层坍缩后的各层。阴影部分是整个层次，其上方的类都等于$\Sigma_2^p$。第$2$层以下的各层仍可能不同。
:::

::: check chk:phie-levels
1. 把满足$\alpha(G) = k$的配对$\langle G, k \rangle$组成的集合写成@eq:phie-sigma的形式。这个形式给出哪一个层次？
2. 为什么@prop:phie-rules的第1部分需要$1^{\ell_i(x)}$可计算？给出一个函数$\ell$，使得截短后的词没有用。
3. 假设 $\Pi_3^p \subseteq \Sigma_3^p$。哪些类是相等的？
:::
