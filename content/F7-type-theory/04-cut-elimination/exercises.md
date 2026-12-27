---
title: 练习
---

::: exercise exr:cutel-swap {level=1}
手动找出 LJ 中 $(p \vee q) \wedge r \Rightarrow r \wedge (q \vee p)$ 的一个推导。哪些规则可以作为这个相继式推导的最后一条规则？用 `seq -prove` 检查你的推导。
:::

::: exercise exr:cutel-last-rule {level=1}
对每个相继式，列出结论具有这种形式的 LJ 规则及其主公式，并说明其中哪些可以作为该相继式推导的最后一步。

1. $p \wedge q \Rightarrow p \vee q$
2. $p \to q, p \Rightarrow q$
3. $\bot \Rightarrow p \wedge q$
:::

::: exercise exr:cutel-cut-formula {level=1}
命令 `seq -cut "(λx:p → p.x) (λy:p.y)"`打印一个包含一个割的推导。在运行它之前，根据@thm:cutel-translation的证明，说明割公式是什么以及为什么。这个割的消除对应于第二章的哪一个归约步骤？
:::

::: exercise exr:cutel-translate {level=2}
根据@thm:cutel-translation的证明，把项$\lambda x{:}q \to r.\lambda y{:}p \wedge q.x\,(\operatorname{snd} y)$翻译为 LJ 中的推导。它有多少个割？然后从你的推导再读回这个项。用`seq -cut`检查这两项。
:::

::: exercise exr:cutel-eliminate-hand {level=2}
项$\lambda x{:}p.\operatorname{fst}\langle x, x \rangle$翻译为在 $p \wedge p$ 上的含一个割的推导：一边是由 $\mathrm{R}{\wedge}$ 作用于两个公理得到的 $p \Rightarrow p \wedge p$ 的推导，另一边是由 $\mathrm{L}{\wedge}$ 作用于公理 $p, p, p \Rightarrow p$ 得到的 $p, p \wedge p \Rightarrow p$ 的推导。用@lem:cutel-cut证明中的各种情况手动消去这个割。说出每一步的情况名称，统计步数，并给出结果。与`seq -cut "λx:p.fst ⟨x, x⟩"`比较。
:::

::: exercise exr:cutel-not-invertible {level=2}
1. 证明 G4ip 中 $\mathrm{L}{\to}{\to}$ 的左前提不由结论决定：找出一个在 G4ip 中可推导的相继式 $\Gamma, (A \to B) \to E \Rightarrow C$，它的左前提 $\Gamma, B \to E \Rightarrow A \to B$ 不可推导。对两者都使用`seq -prove`。
2. 为什么@alg:cutel-g4ip仍能找到你的相继式的一个推导？
:::

::: exercise exr:cutel-interpolant {level=2}
手动求插值式，并用`seq -interpolate`检验。

1. $p \wedge (p \to q) \mid q \to r \wedge s \Rightarrow r$.
2. $p \wedge q \mid \; \Rightarrow q \vee r$.
3. 证明$p \Rightarrow q \to q$存在插值式，且它的每个插值式都不含原子。给出其中一个。
:::

::: exercise exr:cutel-de-morgan {level=2 compute=true}
对德摩根定律的四条 $\neg(p \vee q) \to \neg p \wedge \neg q$、$\neg p \wedge \neg q \to \neg(p \vee q)$、$\neg p \vee \neg q \to \neg(p \wedge q)$ 和 $\neg(p \wedge q) \to \neg p \vee \neg q$ 使用`seq -prove`。它能推导出哪几条？对推导失败的那一条，查看失败的分支，并据此解释为什么该定律没有直觉主义证明。然后用`seq -lk`在 LK 中推导出同一条定律。
:::

::: exercise exr:cutel-growth-g4ip {level=2 compute=true}
@sec:cutel-hauptsatz的表格的最后一列给出了 G4ip 为 $\Gamma_n \Rightarrow q_n$ 找到的推导的规模 $g_n$。运行`seq -growth 12`，用$n \geq 1$求出 $g_n$ 的封闭形式，并在所有取值上检验它。将它的大小增长与@prop:cutel-growth的增长$10 \cdot 2^n - 9$进行比较。
:::

::: exercise exr:cutel-lean-term {level=2 lean=true}
在带 Mathlib 的 Lean 中，用`itauto`证明$\neg\neg(\neg\neg A \to A)$（二十条中的第 16 条公式），并打印它的公理。然后手动为它写一个证明项，并用`#print axioms`检查。对第 20 条公式$((A \to B) \to B) \to (B \to A) \to A$运行`itauto`，并说明为什么失败。
:::

::: lean exr:cutel-lean-term
:::

::: exercise exr:cutel-lk-tautology {level=2}
1. 用手在LK中推导$(p \to q) \vee (q \to p)$，使用@alg:cutel-lk。用`seq -lk`检验。
2. 证明兰兰无法通过`seq -prove`和@prop:cutel-disjunction导出它。
:::

::: exercise exr:cutel-admissible-proof {level=3}
1. 证明@prop:cutel-inversion的第2至第5部分。
2. 在@thm:cutel-admissible的证明中，"最后一条规则不作用于$A$的某个副本"这种情况只用一句话带过了。请在$\mathrm{L}{\to}$作用于$\Gamma$中某个公式的情形，以及$\mathrm{R}{\to}$的情形中，把它完整写出。
3. 在LJ中，右侧公式的弱化和收缩是没有意义的。为什么？
:::

::: exercise exr:cutel-hauptsatz-cases {level=3}
在@lem:cutel-cut的证明中，详细列出这些情形，并在每次新的切割中检查数对$(|D|, h(d_1) + h(d_2))$是否下降。

1. 情形 1：$d_1$ 以 $\mathrm{L}{\to}$ 结尾。
2. 情形 2：$d_2$ 以作用于 $\Gamma$ 中某个公式的 $\mathrm{L}{\to}$ 结尾。
3. 情形 3：$D = A \vee B$。
:::

::: exercise exr:cutel-interpolation-proof {level=3}
1. 在@thm:cutel-interpolation的证明中，在第 2 部分检验$\mathrm{L}{\vee}$和$\mathrm{L}{\to}$的情形里关于$I$的原子所满足的条件。
2. 在第 1 部分中，对于在 $A \to B$ 上应用 $\mathrm{L}{\to}$ 的情形，证明把左前提按另一种方式分裂了。如果仍保持原来的分裂，会出什么问题？
3. 利用该定理证明：若$A \Rightarrow B$在LJ中可导出，且$A$与$B$没有共同原子，则$A \Rightarrow \bot$或$\Rightarrow B$可导出。
:::

::: exercise exr:cutel-g4ip-terminates {level=3}
1. 给 $\wedge$ 规定权 $w(A \wedge B) = w(A) + w(B) + 1$。那么 G4ip 的哪条规则有一个不比结论小的前提？
2. 证明相继式各权之和在 $\mathrm{L}{\vee}{\to}$ 下可能增大。为什么@thm:cutel-g4ip-terminates的证明使用多重集而不是权之和？
3. 用@fig:cutel-loop中的相继式，证明 LJ 的规则$\mathrm{L}{\to}$不会使权变小。
:::

::: exercise exr:cutel-gentzen1935 {level=4 source=gentzen1935}
Gentzen 的 LJ 把收缩作为一条规则。他没有直接证明割的可容许性，而是证明了一条他称为 *mix* 的规则的可容许性。由 $\Gamma \Rightarrow D$ 和 $\Delta \Rightarrow C$（其中 $D$ 出现在 $\Delta$ 中），混合规则给出 $\Gamma, \Delta^* \Rightarrow C$，其中 $\Delta^*$ 是 $\Delta$ 删去所有 $D$ 后得到的。

1. 在以收缩为规则的演算中，设一个割的右前提以两个$D$的收缩结束。将割推至收缩之上，并证明@lem:cutel-cut的度量不会减少。
2. 证明混规则没有这个问题：右前提以对 $D$ 的一次收缩结尾的混规则，会变成一个右前提更小的混规则。
3. 证明在弱化和收缩都存在时，割与混合规则可以互相推导。
4. 我们的 LJ 没有收缩规则。在证明中，@sec:cutel-structural的哪个结果代替了混合规则？
:::

::: exercise exr:cutel-dyckhoff1992 {level=4 source=dyckhoff1992}
LJ 的规则$\mathrm{L}{\to}$会循环，因为它的左前提中仍保留 $A \to B$。设 LJ$^-$ 是把$\mathrm{L}{\to}$替换为下述规则后得到的 LJ：
$$ \dfrac{\Gamma \Rightarrow A \qquad \Gamma, B \Rightarrow C}{\Gamma, A \to B \Rightarrow C}. $$

1. 证明 LJ$^-$ 中的每次搜索都会停止。
2. 证明 LJ$^-$ 不能推导出 $\Rightarrow \neg\neg(p \vee \neg p)$，而 LJ 能推导出它。
3. 手动在 G4ip 中推导$\Rightarrow \neg\neg(p \vee \neg p)$，并与`seq -prove`比较。G4ip 的哪条规则起到了 LJ 中第二次使用 $\neg(p \vee \neg p)$ 的作用？
:::
