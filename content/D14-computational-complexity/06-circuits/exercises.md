---
title: 练习
---

::: exercise exr:ckts-adder {level=1}
给定两个各有$n \geq 1$个二进制位的数。描述一个用$5n - 3$个门计算它们和的$n + 1$个二进制位的电路。
:::

::: exercise exr:ckts-all-variables {level=1}
设$f$依赖它的全部$n \geq 1$个变量：对每个$i$，存在一个$x$，使得$f(x)$在$x_i$改变时改变。证明$f$的大小至少为$n - 1$。
:::

::: exercise exr:ckts-parity {level=1}
(a) 证明$n \geq 1$位的奇偶性的大小为$n - 1$。(b) 举出另外两个具有$n \geq 2$个变量且大小相同的函数。(c) 该电路至少可以有多大的深度？
:::

::: exercise exr:ckts-undecidable {level=1}
(a) 证明$\mathrm{P/poly}$是不可数的。再次推出：它包含一个没有机器能判定的集合。(b) 证明$\{0, 1\}^*$的某个子集不属于$\mathrm{P/poly}$。
:::

::: exercise exr:ckts-exp-hard {level=2}
设$\mathrm{P} = \mathrm{NP}$。证明存在集合$A \in \mathrm{E}$，使得对所有$n \geq 6$，每个在长度为$n$的字上判定$A$的电路都超过$2^n / (2n)$个门。提示：把具有$N = 2^n$个值的函数表看成一个长度为$N$的字。
:::

::: exercise exr:ckts-formula-depth {level=2}
*公式*是这样的电路：其中每个门至多是另一个节点的输入，并且只被使用一次。证明：一个由具有$s \geq 1$个门的公式所计算的函数，也存在深度至多为$2 \lceil \log_{3/2} (s + 1) \rceil + 1$的电路。
:::

::: exercise exr:ckts-monotone-cvp {level=2}
设$\mathrm{MCVP}$为所有$\langle C, x \rangle \in \mathrm{CVP}$的集合，使得$C$的所有门都是$\wedge$或$\vee$。证明$\mathrm{MCVP}$是P-完备的。
:::

::: exercise exr:ckts-bpp-advice {level=2}
设$M$是在多项式时间内运行的概率机器，设$q$是多项式，设$a_0, a_1, \dots$是满足$|a_n| \leq q(n)$的字。设$A$是集合，使得对每个$x$，$M$在输入$\langle x, a_{|x|} \rangle$时对“$x \in A$”的回答出错概率至多为$\frac13$。证明$A \in \mathrm{P/poly}$。
:::

::: exercise exr:ckts-conp-advice {level=2}
设$\mathrm{coNP} \subseteq \mathrm{NP/poly}$。证明$\mathrm{PH} = \Sigma_3^p$。提示：猜测建议串，并对某个固定长度的所有字进行检验。
:::

::: exercise exr:ckts-pspace {level=2}
证明$\mathrm{PSPACE} \subseteq \mathrm{P/poly}$蕴含$\mathrm{PSPACE} = \Sigma_2^p$。
:::

::: exercise exr:ckts-nc-closed {level=2}
设$A \leq_{\ell} B$，并且对某个$i \geq 1$有$B \in \mathrm{NC}^i$。证明$A \in \mathrm{NC}^j$且取$j = \max(i, 2)$。
:::

::: exercise exr:ckts-matrix-product {level=2}
给定$n \geq 2$个$\mathbb{F}_2$上的$n$行$n$列矩阵，证明深度为$\lceil \log n \rceil (1 + \lceil \log n \rceil)$且规模为多项式的电路可以计算其乘积的所有元素。
:::

::: exercise exr:ckts-a-four {level=2}
设$A_4$为$\{1, 2, 3, 4\}$的$12$个偶排列构成的群。（a）证明对任意$p, q \in A_4$，$p \, q \, p^{-1} q^{-1}$要么是单位元，要么是两个不相交对换的乘积，例如$(1\,2)(3\,4)$。（b）由此可知，$A_4 \setminus \{e\}$中不存在非空排列集合，具有@lem:ckts-commutator中5-循环的性质。
:::

::: exercise exr:ckts-log-advice {level=3}
设$S$为所有满足以下条件的$\langle \varphi, u \, 1 \, 0^{m - |u|} \rangle$构成的集合：$\varphi$是含$m$个变量的公式，$|u| \leq m$，且$\varphi$的某个满足赋值以$u$开头。该集合替代了$\mathrm{SAT}$，因为关于同一个$\varphi$的所有问题长度都相同。假设存在集合$D \in \mathrm{P}$、常数$c$和词$a_n$，满足$|a_n| \leq c \log n + c$对$n \geq 1$成立，且$w \in S \iff \langle w, a_{|w|} \rangle \in D$对所有$w$成立。证明$\mathrm{P} = \mathrm{NP}$。
:::

::: exercise exr:ckts-kannan-both {level=3}
（a）证明@thm:ckts-kannan中的集合$A$可以在$\Sigma_2^p \cap \Pi_2^p$中选取。（b）假设存在一个$k$，使得$\mathrm{P}$中的每个集合都可由至多$c \, n^k + c$个门的电路判定，其中$c$可以依赖于该集合。证明$\mathrm{P} \neq \mathrm{NP}$。
:::

::: exercise exr:ckts-two-ones {level=4 source=schnorr1974}
若$x$的$n \geq 2$位中至少有两位为$1$，则$T_n(x) = 1$。证明$T_n$的规模至少为$2n - 3$。提示：取门数最少的电路，考察第一个输入为$x_i$和$x_j$的门。这两个输入中至少有一个也是另一个门的输入。
:::

::: exercise exr:ckts-compute {level=2 compute=true}
使用包 `examples/D14/circuits` 中的 `Least` 和 `Formulas`。（a）如果一个门的输出值只能使用一次，那么一个三变量函数是否需要更多的门？（b）现在禁止门 $\oplus$ 和 $\leftrightarrow$，并且每个值只能使用一次。多少个函数需要 $0, 1, 2, \dots$ 门？三个比特的奇偶性需要多少个门？
:::

::: exercise exr:ckts-lean {level=2 lean=true}
设$D$为一个有限的描述集合，例如最多有$S$个门的电路。设`eval d`为$d$所描述的函数。在Lean中证明：若$2 |D| < 2^{2^n}$，则含$n$个变量的布尔函数中，超过一半没有描述。

```lean
import Mathlib.Data.Fintype.BigOperators

open Finset Classical in
theorem half_hard {n : ℕ} {D : Type*} [Fintype D]
    (eval : D → (Fin n → Bool) → Bool) (h : 2 * Fintype.card D < 2 ^ 2 ^ n) :
    2 ^ 2 ^ n < 2 * #{f : (Fin n → Bool) → Bool | ∀ d, eval d ≠ f} := by
  sorry
```
:::
