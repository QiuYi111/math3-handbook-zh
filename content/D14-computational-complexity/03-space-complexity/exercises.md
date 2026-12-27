---
title: 练习
---

::: exercise exr:spcx-palindromes {level=1}
证明由$\{0, 1\}$中符号组成的所有回文串构成的集合属于$\mathrm{L}$。处理$n = 1000$时，你的计数器需要多少个单元？
:::

::: exercise exr:spcx-addition {level=1}
输入是两个数$x$和$y$组成的一对，每个数有$n$个二进制位。在对数空间中计算$x + y$的各位，从最高位开始。
:::

::: exercise exr:spcx-l-complement {level=1}
设$A, B \in \mathrm{L}$。证明$A$的补集、$A \cup B$以及$A \cap B$都属于$\mathrm{L}$。这三个证明中，哪一个对$\mathrm{NL}$不成立？
:::

::: exercise exr:spcx-tqbf-values {level=1}
哪些公式是正确的？在每种情况下，为E或A提供一个获胜策略。

1. $\forall x \, \exists y \, \forall z \, \bigl( (x \vee \neg y \vee z) \wedge (\neg x \vee y) \bigr)$
2. $\forall x \, \exists y \, \forall z \, \bigl( (y \vee z) \wedge (x \vee \neg y \vee \neg z) \bigr)$
3. $\exists y \, \forall x \, \forall z \, \bigl( (x \vee \neg y \vee z) \wedge (\neg x \vee y) \bigr)$
:::

::: exercise exr:spcx-two-sat {level=2}
证明 2-SAT 是 NL-完全的。使用@prop:ckl-two-sat和@thm:spcx-immerman-szelepcsenyi中的蕴含图。
:::

::: exercise exr:spcx-strongly-connected {level=2}
有向图若从每个顶点到其他每个顶点都存在路径，则称其为强连通的。证明强连通有向图的集合是 NL-完全的。
:::

::: exercise exr:spcx-loglog {level=2}
设 $w_m = \operatorname{bin}(1) \# \operatorname{bin}(2) \# \dots \# \operatorname{bin}(m) \#$，其中每个符号均以两个比特表示。证明 $\{ w_m : m \geq 1 \}$属于 $\mathrm{SPACE}(\log \log n)$，且不是正则语言。（总是，对数表示至少 $1$。）
:::

::: exercise exr:spcx-complete-sets {level=2}
1. 设$K_{\mathrm{P}}$为所有满足$M_\alpha$在至多$t$步内接受$x$的$\langle \langle \alpha, x \rangle, 1^t \rangle$的集合。证明$K_{\mathrm{P}} \in \mathrm{P}$，且对每个$A \in \mathrm{P}$有$A \le_{\ell} K_{\mathrm{P}}$。
2. 可得$\mathrm{L} = \mathrm{P}$当且仅当$K_{\mathrm{P}} \in \mathrm{L}$。
3. 找出一个与机器相关的、类似的NL完全集$K_{\mathrm{NL}}$，而不依赖图问题$\mathrm{PATH}$。为什么仅仅限制机器的单元格数量是不够的？
:::

::: exercise exr:spcx-nspace-hierarchy {level=2}
设$g$为空间可构造的，且具有$g(n) \geq \log n$，设$f(n) \geq 1$且具有$f(n) = o(g(n))$。证明$\mathrm{NSPACE}(f) \subsetneq \mathrm{NSPACE}(g)$。
:::

::: exercise exr:spcx-padding {level=2}
证明$\mathrm{L} = \mathrm{NL}$蕴含$\mathrm{SPACE}(n) = \mathrm{NSPACE}(n)$。
:::

::: exercise exr:spcx-mod-three-game {level=2}
设$m \geq 1$。在博弈$\forall x_1 \, \exists x_2 \, \forall x_3 \, \exists x_4 \dots \forall x_{2m-1} \, \exists x_{2m}$中，若$x_1 + x_2 + \dots + x_{2m}$能被$3$整除，则玩家 E 获胜。对哪些$m$，E 有获胜策略？如果 E 在每一对中先选，从而使量词变为$\exists x_1 \, \forall x_2 \dots \exists x_{2m-1} \, \forall x_{2m}$，又会怎样？
:::

::: exercise exr:spcx-power-sums {level=2}
设$p$为素数，且$i \geq 0$。计算$\sum_{\lambda \in \mathbb{F}_p} \lambda^i$，其中规定$0^0 = 1$。然后对一元多项式$P(x) = x^{p-1}$，求$P(\lambda \tau + v)$在$\lambda = 1, \dots, p - 1$上取值的和。
:::

::: exercise exr:spcx-squaring {level=3}
有限字母表$\Delta$上的正则表达式由字母和$\varepsilon$经并、连接和星号运算构成。我们也允许用平方$E^2$，它表示$EE$。设$\mathrm{EQ}_\Delta$为所有描述同一语言的正则表达式对组成的集合。

1. 证明$\mathrm{EQ}_\Delta$可以在空间$2^{O(n)}$内决定。
2. 设单带机决定$A$，且只用其磁带的前$2^N$个单元，其中$N = n + c$。选取一个只依赖于该机器的字母表$\Delta$。对长度为$n \geq 1$的输入$x$，构造$\Delta$上长度为$O(n^2)$的表达式$E_x$，使得当$x \in A$成立时，它恰好描述$\Delta^*$。它描述的是除作为一次拒绝运行的格局序列之外的所有串。
3. 推得 $\mathrm{EQ}_\Delta \notin \mathrm{SPACE}(2^{n^{1/3}})$ 对某个 $\Delta$ 成立。因此 $\mathrm{EQ}_\Delta \notin \mathrm{PSPACE}$ 对此 $\Delta$ 成立。
:::

::: exercise exr:spcx-three-registers {level=3}
三个寄存器$R_1, R_2, R_3$存放比特。一条指令的形式为$R_i \leftarrow R_i + R_j \cdot c$模$2$，其中$i \neq j$，而$c$是变量$x_l$或常数$1$。公式由变量和常数$1$通过$\wedge$、$\oplus$（模$2$的加法）以及$\neg$构成。取一个深度为$d$且$i \neq j$的公式$f$。证明存在一个至多含$4^d$条指令的程序，它把$R_j \cdot f(x)$加到$R_i$上，并使另外两个寄存器保持初始状态。运行该程序需要多少存储？
:::

::: exercise exr:spcx-one-tape-tree {level=3}
设$M$为单带机，输入写在它的磁带上，并设它在时间$T(n) \geq n$内决定$A$。

1. 回顾@thm:spcx-williams对$M$的证明。证明每个区间至多有两个子区间。
2. 证明对$T \geq 16$，无论$b \geq 2$如何选取，界$b + \frac Tb \log b$都不小于$\frac12 \sqrt{T \log T}$。所以，减少子区间的数量并不足以改进该定理。
:::

::: exercise exr:spcx-one-tape-root {level=4}
设$M$如@exr:spcx-one-tape-tree所述。假设$\operatorname{bin}(T(n))$可在空间$O(\sqrt{T(n)})$内计算。证明$A \in \mathrm{SPACE}(\sqrt T)$。在间隔约为$\sqrt T$处把磁带切开，并使读头总共至多穿过这些切口约$\sqrt T$次。列出经过这些切口时的状态，再分别检查磁带的每一段。
:::

::: exercise exr:spcx-count-calls {level=2 compute=true}
利用包`examples/D14/space`中的类型`Registers`，计算高度从$0$到$4$、且$p = 5$的满二叉树中`Add`的调用次数。找出这些次数的公式。然后试$p = 3$，找出一个有两个叶子作为子节点的顶点，使结果出错。
:::

::: exercise exr:spcx-lean-sum {level=2 lean=true}
在单变量多项式中，用$\tau = 1$和$v = 0$在Lean中证明@lem:spcx-dirty-sum。

```lean
import Mathlib.Algebra.Polynomial.Eval.Degree
import Mathlib.FieldTheory.Finite.Basic

open Polynomial

theorem sum_eval (p : ℕ) [Fact p.Prime] (P : (ZMod p)[X]) (h : P.natDegree < p - 1) :
    ∑ x ∈ Finset.univ.erase 0, P.eval x = -P.eval 0 := by
  sorry
```
:::
