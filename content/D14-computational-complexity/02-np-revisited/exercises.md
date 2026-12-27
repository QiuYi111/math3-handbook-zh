---
title: 练习
---

::: exercise exr:npcr-tally-sparse {level=1}
证明每个计数集都是稀疏的，并找出对所有计数集都成立的最小多项式$p$。给出一个既不是计数集、又对每种长度都有一个词的稀疏集。
:::

::: exercise exr:npcr-three-sat-padding {level=1}
写出$\varphi = (x_1 \vee \neg x_2 \vee x_3)$在填充函数下的$\mathrm{pad}(\varphi, 10)$，所用填充函数来自@prop:npcr-sat-paddable的证明中关于$\mathrm{3SAT}$的填充函数。然后检验这个函数满足@def:npcr-paddable的三个性质，也要对不是编码的词进行检验。
:::

::: exercise exr:npcr-primes {level=1}
设$\mathrm{PRIMES}$为素数的二进制表示的集合。证明$\mathrm{PRIMES} \in \mathrm{NP} \cap \mathrm{coNP}$。给出素数$29$的一个完整证书。
:::

::: exercise exr:npcr-factor {level=1}
假设 $\mathrm{FACTOR} \in \mathrm{P}$。证明存在一台机器，能在关于 $\log N$ 的多项式时间内求出 $N$ 的质因数分解。对于有 $600$ 个十进制位的数 $N$，多少个问题 $\langle N, d \rangle \in \mathrm{FACTOR}$ 就足够了？
:::

::: exercise exr:npcr-count-sets {level=2}
有多少个计数集，又有多少个稀疏集？然后在每个集合中只保留长度不超过$n$的词。由计数集得到多少个不同的集合？给出在给定多项式$p$下稀疏集个数的上界，并与所有集合的总数进行比较。
:::

::: exercise exr:npcr-exp-nexp {level=2}
证明$\mathrm{E} = \mathrm{NE}$蕴含$\mathrm{EXP} = \mathrm{NEXP}$。为何同样的论证不能说明$\mathrm{EXP} = \mathrm{NEXP}$蕴含$\mathrm{E} = \mathrm{NE}$？
:::

::: exercise exr:npcr-tally-converse {level=2}
证明@thm:npcr-tally的第二个方向表明了集合@eq:npcr-tally-set中的集合$U_A$上以下两个命题之一的半部分：$A \in \mathrm{NE}$当且仅当$U_A \in \mathrm{NP}$，以及$A \in \mathrm{E}$当且仅当$U_A \in \mathrm{P}$。证明另一部分。
:::

::: exercise exr:npcr-graph-padding {level=2}
证明$\mathrm{CLIQUE}$和$\mathrm{HAMILTONIAN\ PATH}$都是可填充的。

(a) 对于$\mathrm{CLIQUE}$，完成@prop:npcr-sat-paddable的证明。在新图中如何找到$y$的字母？

(b) 对于$\mathrm{HAMILTONIAN\ PATH}$，在$G$中添加一个顶点$u$，它与$G$的所有顶点相连，再添加一个顶点$v$，它与$u$相连。在$v$之后是一串三角形或三顶点路径，每个字母对应一个。
:::

::: exercise exr:npcr-finite {level=2}
设 $\mathrm{P} \neq \mathrm{NP}$。不借助 @thm:npcr-mahaney，直接证明：有限集不是 NP-难的。关于补集为有限集的集合，你能得出什么结论？
:::

::: exercise exr:npcr-tfnp-hard {level=2}
设 $\mathrm{NP} = \mathrm{coNP}$。证明 $\mathrm{TFNP}$ 中的某个问题是 NP-难的。因此 @prop:npcr-tfnp 的逆命题成立。
:::

::: exercise exr:npcr-sparse-conp {level=2}
设$S$为稀疏集，且$\mathrm{coNP}$中的每个集合都可约化为$S$。证明$\mathrm{P} = \mathrm{NP}$。修改@alg:npcr-pruning中的剪枝。
:::

::: exercise exr:npcr-slow-growth {level=2}
对于函数$h$，设$S_h$为由词$\varphi \, 0 \, 1^{n^{h(n)}}$组成的集合，其中$\varphi \in \mathrm{SAT}$且$n = |\varphi| \geq 1$。

(a) 设$h$可由$1^n$在多项式时间内计算，且对$n \geq 2$有$h(n) \geq \frac n{\log n}$。证明$S_h \in \mathrm{P}$。

(b)$H$中的函数@eq:npcr-ladner-h只在$\Pi$发现错误时才增长。@thm:npcr-ladner的证明在哪些地方用到了这一点？如果我们把$h(n) = \lceil \log \log n \rceil$改成$n \geq 4$，会失去什么？

(c) 有人把$H(n)$定义为最小的$i$，使得$P_i$在所有长度不超过$n$的词上都能正确地判定$S$。请指出这个定义的两个问题。
:::

::: exercise exr:npcr-incomparable {level=3}
设$\mathrm{P} \neq \mathrm{NP}$。构造$A, B \in \mathrm{NP}$，满足$A \not\le_p B$且$B \not\le_p A$。证明这两个集合都是 NP-中间类。（提示：把长度划分成区间。在每个区间内，两个集合中一个是$\mathrm{SAT}$，另一个是空集。像@thm:npcr-ladner的证明中那样的过程可以判断一个区间何时结束。）
:::

::: exercise exr:npcr-density {level=3}
设$A$和$B$为可判定集合，且$A \le_p B$、$B \not\le_p A$，其中$A$既不是空集，也不是所有词的集合。构造一个可判定集合$C$，满足$A \le_p C \le_p B$、$B \not\le_p C$和$C \not\le_p A$。（提示：令$C$由满足$x \in A$的词$0x$和满足$x \in B$的词$1x$组成，其中$|x|$落在某些区间内。）
:::

::: exercise exr:npcr-clause-count {level=3}
写出@ex:npcr-snapshots中的机器$N_{3,5}$的公式：$12$个状态各占$4$位，两个符号各占$2$位，选择占$1$位。状态有：猜测，因子$3$及其进位$0$到$2$，因子$5$及其进位$0$到$4$，错误，是，否。对六类条件，使用如@lem:npcr-determined中的完整判定树，并对$x$的每个字母再加一个子句。证明子句恰好有$58\,405 n + 29\,253$个。求出$n = 3$时的值。
:::

::: exercise exr:npcr-uniform-diagonal {level=4 source=schoening1982}
集合类$\mathcal{C}$称为*可递归表示的*，如果它是空的，或者它的集合恰好可按某个列表$C_1, C_2, \dots$枚举出来。算法必须根据$i$和$x$判定是否$x \in C_i$。如果在包含集合$C$时，它也包含所有与$C$只在有限多个词上不同的集合，就称它在有限修改下*封闭*。

(a) 设$\mathcal{C}_1$和$\mathcal{C}_2$是可递归表示的，并且在有限修改下封闭；设$A_1 \notin \mathcal{C}_1$和$A_2 \notin \mathcal{C}_2$可判定。构造一个集合$A$，满足$A \notin \mathcal{C}_1 \cup \mathcal{C}_2$。如果$A_1 \in \mathrm{P}$，且$A_2$既不是空集也不是所有词的集合，则你构造的集合还应满足$A \le_p A_2$。

(b) 证明$\mathrm{P}$是可递归表示的。证明 NP-完全集合的类是可递归表示的。

（c）推导@thm:npcr-ladner。
:::

::: exercise exr:npcr-compute-pruning {level=2 compute=true}
使用包`examples/D14/npsets`中的`Pruned`、`Labels`和`Random3`，处理具有$m = 8, 12, 16$个变量和$\lfloor 4.3 m \rfloor$个三文字子句的随机公式，以及$S$中的$B = 4$或$8$个标签。设在$S$之外有$9$个标签。给出$50$个公式中计算出的标签数的平均值和最大值，并与$2Bm$以及树的大小作比较。
:::

::: exercise exr:npcr-lean {level=2 lean=true}
设单射$f$把$A$约化到$B$，单射$g$把$B$约化到$A$，且$g$使每个词变长。在 Lean 中证明：存在双射$h$，使得$x \in A$当且仅当$h(x) \in B$，并且$|h(x)| \leq \max(|f(x)|, |x|)$。使用`Function.Embedding.schroeder_bernstein_of_rel`。这不能给出@thm:npcr-berman-hartmanis的哪一部分？

```lean
import Mathlib.SetTheory.Cardinal.SchroederBernstein

open Function in
theorem same_set {A B : Set (List Bool)} {f g : List Bool → List Bool}
    (hf : Injective f) (hg : Injective g)
    (hA : ∀ x, x ∈ A ↔ f x ∈ B) (hB : ∀ y, y ∈ B ↔ g y ∈ A)
    (hlen : ∀ y, y.length < (g y).length) :
    ∃ h : List Bool → List Bool, Bijective h ∧ (∀ x, x ∈ A ↔ h x ∈ B) ∧
      ∀ x, (h x).length ≤ max (f x).length x.length := by
  sorry
```
:::
