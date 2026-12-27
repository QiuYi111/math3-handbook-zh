---
title: 答案与解法
---

## 自我检测

::: answer chk:ahier-classes
1. $\Pi_2$，带有块$\forall \forall$和$\exists \exists$。
2. 是的：$W_e \ne \emptyset \iff \exists x \, \exists s \, T(e, x, s)$，收缩可得$\exists$。
3. 证人$v$依赖于$y$，一个数字必须包含所有证人$v_0, \dots, v_{z - 1}$。
:::

::: answer chk:ahier-index-sets
1. $e \in E \iff \forall x \, \forall s \, \neg T(e, x, s)$，所以 $\Pi_1$。
2. $W_{g(x)} = \mathbb{N}$：每次搜索都结束于 $z = 0$。
3. 那样就需要$\mathrm{Tot}$等于$\Sigma_2$，而@sec:ahier-post表明它并不相等。
:::

::: answer chk:ahier-oracles
1. 它询问了$14$、$15$、$16$和$17$四个问题，并输出$17$。
2. 借助预言$\emptyset$，该程序是一个普通程序，且$K$是不可判定的（@thm:halt-halting）。
3. 是的，由@prop:ahier-preorder。并非总是$\le_m$：$K \le_m \overline{K}$会使$K$成为共递归可枚举（co-c.e.），因而可判定（@thm:cenum-complement）。
:::

::: answer chk:ahier-jump
1. $\emptyset'$是可计算枚举的，由@thm:ahier-jump可知。$\emptyset''$不是$\Pi_2$（@thm:ahier-proper），所以也不是$\Sigma_1$。
2. $A \equiv_T \emptyset$，所以 $A' \equiv_T \emptyset' \equiv_T K$ 由 @prop:ahier-jump-monotone。
3. 是的：$A \le_m B$得到$A \le_T B$，然后得到$A' \le_1 B'$。
:::

::: answer chk:ahier-post
1. $\mathrm{Tot}$等于$\Pi_2$，因此$\Delta_3$，所以$\mathrm{Tot} \le_T \emptyset''$。$\mathrm{Tot} \le_T \emptyset'$会使它变为$\Delta_2$，因此$\Sigma_2$，但它并非如此。
2. 否则$D$可以检查一个运行，其中$\sigma$对$C$的成员回答“否”。
3. 它们是$\Delta_3$集合，其中包含$\mathrm{Fin}$和$\mathrm{Tot}$。
:::

::: answer chk:ahier-limit
1. $1 - g(e, s)$，以$g$作为$K$的猜测值。它最多仅改变一次。
2. 对每个$s$，$0$：$P_{22}$在任何输入上都不停机。
3. $g(x, s)$仅运行$s$步。
:::

::: answer chk:ahier-truth
1. 它是$\Sigma_1$，因此是 c.e. 的。它的补集不是：由@prop:ahier-truth的第 1 部分，$K \le_m \mathrm{Tr}_{\Sigma_1}$，因此$\overline{K}$会是 c.e. 的。
2. 不同的$x$对应不同的数字符号$\bar{x}$。
3. 是的，将 $\neg$ 通过 $\Pi_2$ 句子 $\psi$ 可计算地移动，得到一个与 $\neg \psi$ 逻辑等价的 $\Sigma_2$ 句子 $\psi^*$。然后 $\psi$ 成立当且仅当 $\ulcorner \psi^* \urcorner \notin \mathrm{Tr}_{\Sigma_2}$，这是一个 $\Pi_2$ 条件。
:::

::: answer chk:ahier-link-ordinals
1. 第$\emptyset^{(n + 1)} \le_m \emptyset^{(\omega)}$项，因此会得到$\emptyset^{(n + 1)} \le_T \emptyset^{(n)}$，与@thm:ahier-jump相矛盾。
2. 这对$(1, 0)$。
3. $x \prec y$若 $x \ne 0$ 且（$y = 0$ 或 $x < y$）：则 $0$ 最后出现。
:::

## 练习题

::: solution exr:ahier-place
1. 有界，所以 $\Delta_1$：$\bar{1} < x \wedge \forall y < x \, \forall z < x \, \neg (y \cdot z = x)$。
2. $\forall n \, \exists x \, \exists s \, (n < x \wedge T(e, x, s))$，所以 $\Pi_2$。这是 $\overline{\mathrm{Fin}}$，它是 $\Pi_2$-完全的，由 @prop:ahier-fin可知，因此不是 $\Sigma_2$。
3. $\exists s \, (T(e, 0, s) \wedge U(s) = 7)$，所以它是$\Sigma_1$。不是$\Pi_1$：程序$h(e)$忽略其输入，在$e$上运行$P_e$，并输出$7$，把$K$归约到它（s-m-n）。
:::

::: solution exr:ahier-one-quantifier
$\forall w \, R(\pi_1(w), \pi_2(w), z)$。第二个变成$\exists x \, \forall v \, \exists w \, R(x, \pi_1(v), \pi_2(v), w)$，这是一个$\Sigma_3$形式。一般说来不存在更短的形式：$\mathrm{Cof}$具有这种形状，并且是$\Sigma_3$-完全的。
:::

::: solution exr:ahier-sigma-two
是：在末尾为新变量添加一个$\forall$。否：$\mathrm{Fin}$是$\Sigma_2$而不是$\Pi_2$（@sec:ahier-post），并且每个$\Sigma_1$集都是$\Pi_2$。
:::

::: solution exr:ahier-both
$\mathrm{ask}(1, 6), \mathrm{inc}(1), \mathrm{ask}(1, 6), \mathrm{inc}(0), \mathrm{halt}, \mathrm{halt}$。回答“否”就跳转到指令$6$，此时$R_0 = 0$。测试`TestBoth`用对应于$x < 40$的素数来检查它。
:::

::: solution exr:ahier-rec
$W_e$可判定当且仅当$\exists d \, \forall x \, \big( (x \in W_e \vee x \in W_d) \wedge \neg (x \in W_e \wedge x \in W_d) \big)$。括号部分是$\Sigma_1 \wedge \Pi_1$，因此是$\Delta_2$，所以由@thm:ahier-closure，它的$\forall x$是$\Pi_2$，整个式子是$\Sigma_3$。
:::

::: solution exr:ahier-eq
$\pi(a, b) \in \mathrm{Eq}$当且仅当：对所有$x$和$s$，$T(a, x, s)$蕴含$\exists t \, (T(b, x, t) \wedge U(t) = U(s))$，并且把$a$和$b$互换后同样成立。这是$\Pi_2$。由 s-m-n 定理，令$h(e)$在$x$上运行$P_e$并输出$0$，再令$z$计算常数$0$。于是$e \in \mathrm{Tot} \iff \pi(h(e), z) \in \mathrm{Eq}$。然后用@thm:ahier-tot和@prop:rice-transitive。
:::

::: solution exr:ahier-empty
由@chk:ahier-index-sets，$E$是$\Pi_1$。如果$\overline{A} = W_a$，令$f(x)$忽略其输入，并在$x$上运行$P_a$。于是$W_{f(x)} = \emptyset \iff x \in A$。
:::

::: solution exr:ahier-delta-two
用预言$K$，询问$\lfloor x / 2 \rfloor$，并对奇数$x$把答案取反。所以$A \le_T K \le_T \emptyset'$（@prop:ahier-empty-jump），且由@thm:ahier-limit，$A$是$\Delta_2$。映射$x \mapsto 2x + 1$把$\overline{K}$归约到$A$，而$x \mapsto 2x$把$\overline{K}$归约到$\overline{A}$，所以$A$和$\overline{A}$都不是 c.e. 的。
:::

::: solution exr:ahier-once
如果$A = W_e$，令$g(x, 0) = 0$，并且对$s \ge 1$，当$P_e$在$x$上于$s - 1$步内停机时令$g(x, s) = 1$。反过来，这样的猜测从不会从$1$回到$0$，所以$x \in A \iff \exists s \, g(x, s) = 1$，因此由@prop:cenum-projection，$A$是 c.e. 的。
:::

::: solution exr:ahier-pairs-jump
$e \mapsto \pi(e, e)$把$A'$归约到$A'_0$。由 s-m-n 定理和填充，令$f$是可计算的单射，使得预言程序$f(z)$忽略其输入并计算$\varphi^A_{\pi_1(z)}(\pi_2(z))$。于是$f(z) \in A' \iff z \in A'_0$。
:::

::: solution exr:ahier-tot-jump
$\mathrm{Tot}$是$\Delta_3$，所以由@thm:ahier-post，$\mathrm{Tot} \le_T \emptyset''$。又$\overline{\emptyset''}$是$\Pi_2$，所以由@thm:ahier-tot，$\overline{\emptyset''} \le_m \mathrm{Tot}$，并且由@prop:ahier-preorder，$\emptyset'' \le_T \mathrm{Tot}$。
:::

::: solution exr:ahier-two-changes
猜测至少改变一次的$x$组成 c.e. 集$C$，改变两次的组成 c.e. 集$D$，并且$A = C \setminus D$。反过来，令$C_s$和$D_s$为$C$和$D$的程序在$s$步内停机时的数。令$g(x, 0) = 0$，并且对$s \ge 1$，$g(x, s) = 1$恰好当$x \in C_{s - 1} \setminus D_{s - 1}$时成立。这个猜测最多改变两次，极限为$\chi_{C \setminus D}(x)$。所以由@thm:ahier-limit，$A$是$\Delta_2$。
:::

::: solution exr:ahier-low
如果$A$是可判定的，则$A' \equiv_T \emptyset'$由@prop:ahier-jump-monotone得出。如果$A$是低的，则$A \le_T A' \le_T \emptyset'$，因此$A$是$\Delta_2$。如果$\emptyset'$是低的，那么$\emptyset'' \le_T \emptyset'$将与@thm:ahier-jump矛盾。
:::

::: solution exr:ahier-limit-direct
关系$Q(x, s) \iff \exists t \ge s \, g(x, t) \ne g(x, s)$是$\Sigma_1$，所以由@exr:rice-k-complete，通过配对函数，存在可计算的$f$使$Q(x, s) \iff f(x, s) \in K$。询问对$s = 0, 1, 2, \dots$是否有$f(x, s) \in K$，并在第一次出现“否”时输出$g(x, s)$。这样的$s$存在，此时$g(x, s)$就是极限$\chi_A(x)$。
:::

::: solution exr:ahier-kleene1943
令$U_1(e, x) \iff x \in W_e$和$U_{n + 1}(e, x) \iff \exists y \, \neg U_n(e, \pi(x, y))$。由归纳法，$U_n$是$\Sigma_n$，并列出$\Sigma_n$集。如果$x \in B \iff \exists y \, P(x, y)$其中$P$属于$\Pi_n$，那么$\{ \pi(x, y) : P(x, y) \}$的补集对某个$e$是$\{ z : U_n(e, z) \}$，于是$x \in B \iff U_{n + 1}(e, x)$。如果$\{ x : \neg U_n(x, x) \} = \{ x : U_n(e, x) \}$，那么$U_n(e, e) \iff \neg U_n(e, e)$。
:::

::: solution exr:ahier-shoenfield1959
@thm:ahier-limit的证明可相对化：如果$A \le_T B'$，就用$\{ d < s : \varphi^B_d(d) \text{ halts within } s \text{ steps} \}$近似$B'$。反过来，@exr:ahier-limit-direct的问题在$B$中是 c.e. 的，所以由@thm:ahier-jump，$B'$能回答它们。对最后一个断言，取$B = \emptyset'$，并用同样的函数证明把全函数$g \le_T \emptyset'$写成$\lim_t h(x, s, t)$。
:::

::: solution exr:ahier-compute
1. $450$个$500$猜测在阶段$100000$达到$1$：$418$个改变一次，$32$个从阶段$0$起为$1$。最后一次改变在阶段$749$。
2. $P_{374} = \mathrm{dec}(1, 0), \mathrm{dec}(0, 1)$。每轮两步把$R_1$减$1$。经过$374$轮后，$\mathrm{dec}(1, 0)$跳到$0$并停机：共$2 \cdot 374 + 1 = 749$步。
3. 对$P_{1298}$，猜测在不超过$60$的奇数阶段（从阶段$30$起）为$1$，在第$60$阶段发生改变。对`Three`，猜测在阶段$1$、$2$和$3$为$1$，在第$2$阶段发生改变，这些阶段都不超过$20$。
:::

::: solution exr:ahier-lean
```lean
open Nat.Partrec in
example : REPred (fun c : Code => (c.eval 0).Dom) ∧
    ¬ComputablePred (fun c : Code => (c.eval 0).Dom) :=
  ⟨ComputablePred.halting_problem_re 0, ComputablePred.halting_problem 0⟩
```
这是Mathlib代码的对应情形，相当于$\{ e : \varphi_e(0) \downarrow \}$，它通过@exr:ahier-place的约化$h$在没有输出$7$的情况下是$\Sigma_1$-完备的。
:::
