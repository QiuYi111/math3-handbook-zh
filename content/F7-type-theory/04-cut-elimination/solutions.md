---
title: 答案与解法
---

## 自我检测

::: answer chk:cutel-sequents
1. 在公理上两次应用$\mathrm{R}{\to}$：先由$\mathrm{Ax}$得到$p, q \Rightarrow p$，再由$\mathrm{R}{\to}$得到$p \Rightarrow q \to p$和$\Rightarrow p \to (q \to p)$。
2. 对$p \vee q$应用$\mathrm{L}{\vee}$，取$\mathrm{R}{\vee}_1$和$\mathrm{R}{\vee}_2$。只有$\mathrm{L}{\vee}$能导出：它的前提$p \Rightarrow q \vee p$和$q \Rightarrow q \vee p$分别由$\mathrm{R}{\vee}_2$和$\mathrm{R}{\vee}_1$在公理之上得到。$\mathrm{R}{\vee}_1$的前提$p \vee q \Rightarrow q$不可导出，因为它唯一的规则$\mathrm{L}{\vee}$需要$p \Rightarrow q$，而$p \vee q \Rightarrow p$也同样失败。
3. 不对：两个序贯的左边是不同的多重集，其中一个有两个$p$。两者都不可导出，因为各自都需要左边只有$p$的副本的$\Rightarrow q$，而没有规则以$p, \ldots, p \Rightarrow q$为结论。
:::

::: answer chk:cutel-structural
1. 推导中的每个序贯左边都加上$r$；规则和高度保持不变：$p \wedge q, r \Rightarrow q \wedge p$由$\mathrm{L}{\wedge}$从$p, q, r \Rightarrow q \wedge p$得到，再由$\mathrm{R}{\wedge}$从公理$p, q, r \Rightarrow q$和$p, q, r \Rightarrow p$得到。
2. 这个推导是对$p \to q$应用$\mathrm{L}{\to}$，前提是$p \to q, p \Rightarrow p$和$p, q \Rightarrow q$，两者都是公理。第3部分把$p \to q$换成$q$，得到$p, q \Rightarrow q$，即右前提。
3. 在收缩的情形$A = B \to D$中，右前提$\Gamma, A, D \Rightarrow C$中有一份$A$必须换成$D$，第3部分正是这样做的。左前提保留$A$的两份，因此归纳假设可以直接用于它。若对左前提也有类似的第3部分，它就会说$\Gamma, A \to B \Rightarrow C$给出$\Gamma, A \to B \Rightarrow A$，这是错的：$p \to q \Rightarrow p \to q$可导出，$p \to q \Rightarrow p$不可导出。
:::

::: answer chk:cutel-translation
1. 没有。项中的每次消去，其主部都是变量：$x$中的$x z$和$y$中的$y (x z)$。实参$x z$不是主部。
2. 对$x_1$应用$\mathrm{L}{\wedge}$，前提项是在上下文$x_2 : p, x_3 : q$中的$\langle x_3, x_2 \rangle$，其中的$\operatorname{fst} x_1$被替换为$x_2$，$\operatorname{snd} x_1$被替换为$x_3$：得到的项是$\langle \operatorname{snd} x_1, \operatorname{fst} x_1 \rangle$。
3. 若左前提有闭项$N$，右前提有$x : p \to p$中的项$P$，那么可约项是$(\lambda x{:}p \to p.P) N$。
:::

::: answer chk:cutel-hauptsatz
1. 情形 1，因为$d_1$以公理结尾。此时切公式$p$在$\Gamma$中，切就变成右前提中$p$的收缩。
2. 一个针对$q$的切，介乎$\mathrm{R}{\vee}_2$的前提$\Gamma \Rightarrow q$与$\mathrm{L}{\vee}$的右前提$\Gamma, q \Rightarrow C$之间。
3. $10 \cdot 2^{11} - 9 = 20471$，即`seq -growth 11`打印出的值。
:::

::: answer chk:cutel-consequences
1. 它的最后一条规则是对$\vee$的右规则，前提为$\Rightarrow p$或$\Rightarrow q$。两者都无法导出：左边是空的，右边是一个原子，而LJ中的任何规则都没有这样的结论。
2. $q$。左侧部分通过$\mathrm{L}{\wedge}$给出$q$，并通过$\mathrm{R}{\vee}_1$给出$q \Rightarrow q \vee r$。原子公式$q$是同时出现在$p \wedge q$和$q \vee r$中的唯一一个。程序给出的结果相同。
3. 子公式是$p \to p$和$p$，所以$s = 2$，界为$2 \cdot 2^2 = 8$。高度最小的推导高度为$2$。
:::

::: answer chk:cutel-g4ip
1. 先用$\mathrm{L}{\wedge}{\to}$，前提为$p \to (q \to r), p, q \Rightarrow r$。然后两次应用$\mathrm{L}0{\to}$，再加一个公理就完成了推导。
2. $w((p \vee q) \to r) = (1 + 1 + 1) + 1 + 1 = 5$，和$w(p \to r) = w(q \to r) = 3$。两者都小于$5$。
3. 在序$\prec$中，每个前提的权重都小于其结论的权重，且$\prec$是严格序，所以分支上的权重严格下降。两个相同的序贯权重相同。
:::

::: answer chk:cutel-lk
1. $\mathrm{R}{\vee}$给出$\Rightarrow p, \neg p$，$\mathrm{R}{\to}$给出$p \Rightarrow p, \bot$，这是公理。
2. $p = 1$和$q = 0$。搜索应用$\mathrm{L}{\to}$于$(p \to q) \to p$：左前提$\Rightarrow q, p \to q$通过$\mathrm{R}{\to}$变为$p \Rightarrow q, q$，这是一个没有公理的原子序列，该赋值使$p$为真且$q$为假。
3. 证明要求每条规则都可逆，这样，前提被反驳就等于结论被反驳，搜索失败时也能给出反驳赋值。在 LJ 中，规则$\mathrm{R}{\vee}_1$、$\mathrm{R}{\vee}_2$以及$\mathrm{L}{\to}$的左前提不可逆，因此，有些序列在每个赋值下都成立，却仍然不可导出，例如$\Rightarrow p \vee \neg p$。在 LJ 中，搜索失败不会给出反驳赋值；LJ 的反模型是第三章的克里普克模型。
:::

## 习题

::: solution exr:cutel-swap
最后一条规则可以在$(p \vee q) \wedge r$或$\mathrm{R}{\wedge}$上应用$\mathrm{L}{\wedge}$，两者都能导出。在`seq -prove "(p ∨ q) ∧ r ⇒ r ∧ (q ∨ p)"`打印出的推导中，先使用$\mathrm{L}{\wedge}$：

```text
L∧   (p ∨ q) ∧ r ⇒ r ∧ (q ∨ p)
  L∨   p ∨ q, r ⇒ r ∧ (q ∨ p)
    R∧   r, p ⇒ r ∧ (q ∨ p)
      Ax   r, p ⇒ r
      R∨2  r, p ⇒ q ∨ p
        Ax   r, p ⇒ p
    R∧   r, q ⇒ r ∧ (q ∨ p)
      Ax   r, q ⇒ r
      R∨1  r, q ⇒ q ∨ p
        Ax   r, q ⇒ q
rules 10, sequents tried 11
```

以$\mathrm{R}{\wedge}$结尾的推导有两个前提：一个是$(p \vee q) \wedge r \Rightarrow r$，由$\mathrm{L}{\wedge}$应用于公理得到；另一个是$(p \vee q) \wedge r \Rightarrow q \vee p$，由$\mathrm{L}{\wedge}$和$\mathrm{L}{\vee}$按上面的方式得到。
:::

::: solution exr:cutel-last-rule
1. 在$p \wedge q$上应用$\mathrm{L}{\wedge}$，得到$\mathrm{R}{\vee}_1$和$\mathrm{R}{\vee}_2$。这三条规则都能结束一个推导：例如，从公理$p, q \Rightarrow p$出发，先应用$\mathrm{L}{\wedge}$，再应用$\mathrm{R}{\vee}_1$。
2. 只能在$p \to q$上应用$\mathrm{L}{\to}$；公理还需要$q$在左边。它以公理$p \to q, p \Rightarrow p$和$p, q \Rightarrow q$为前提，结束一个推导。
3. $\mathrm{L}{\bot}$和$\mathrm{R}{\wedge}$都是终结导出：$\mathrm{L}{\bot}$直接得出，而$\mathrm{R}{\wedge}$则对每个前提使用$\mathrm{L}{\bot}$。
:::

::: solution exr:cutel-cut-formula
该术语指一个函数$\lambda x{:}p \to p.x$的参数不是变量，因此翻译过程首先证明该函数的类型，并将其切开。切开的公式即为此类型，$(p \to p) \to p \to p$。推导包含$13$条规则。去除切开操作对应步骤$(\lambda x{:}p \to p.x)(\lambda y{:}p.y) \to_\beta \lambda y{:}p.y$；程序报出`cut on (p → p) → p → p: premises of 5 and 7 rules, 13 steps, 2 rules after`，且无切开的推导具有项$\lambda x_1{:}p.x_1$，其归约结果为变量名称。
:::

::: solution exr:cutel-translate
两个抽象各产生$\mathrm{R}{\to}$两次。应用$x\,(\operatorname{snd} y)$以变量$x$为其主要部分，因此在$q \to r$上变为$\mathrm{L}{\to}$。其左前提证明了论证$\operatorname{snd} y$，该论证的主要部分是变量$y$，因此在$p \wedge q$上变为$\mathrm{L}{\wedge}$，基于一个公理。没有割。`seq -cut`打印

```text
R→   ⇒ (q → r) → p ∧ q → r
  R→   q → r ⇒ p ∧ q → r
    L→   q → r, p ∧ q ⇒ r
      L∧   q → r, p ∧ q ⇒ q
        Ax   q → r, p, q ⇒ q
      Ax   p ∧ q, r ⇒ r
rules 6, cuts 0
```

并回读出项$\lambda x_1{:}q \to r.\lambda x_2{:}p \wedge q.x_1\,(\operatorname{snd} x_2)$；除变量名称外，这个项与原项相同。
:::

::: solution exr:cutel-eliminate-hand
第一步：左前提以$\mathrm{R}{\wedge}$结尾，右前提以$\mathrm{L}{\wedge}$结尾于$p \wedge p$，因此适用情况3。合取消除变为在$p$上的合取消除，介于$p, p \Rightarrow p$（即$\mathrm{R}{\wedge}$的第一个前提，已被$p$弱化）与$\mathrm{L}{\wedge}$的前提$p, p, p \Rightarrow p$之间。接着是在$p$上的合取消除，介于$\mathrm{R}{\wedge}$的第二个前提$p \Rightarrow p$与结论之间。

第 2 步：第一个新切的左侧是公理，属于情形 1。它变成在$p, p, p \Rightarrow p$中收缩$p$，从而得到公理$p, p \Rightarrow p$。

第 3 步：第二个切的左侧是公理$p \Rightarrow p$，又属于情形 1，收缩后得到公理$p \Rightarrow p$。

三步之后只剩一条规则。下面用$\mathrm{R}{\to}$，推导就是用$\mathrm{R}{\to}$基于公理$p \Rightarrow p$得到的项$\lambda x_1{:}p.x_1$的推导。程序打印出`cut on p ∧ p: premises of 3 and 2 rules, 3 steps, 1 rules after`。
:::

::: solution exr:cutel-not-invertible
1. 取$(p \to q) \to r \Rightarrow (p \to q) \to r$。它在G4ip中可导出；`seq -prove`给出

```text
R→   (p → q) → r ⇒ (p → q) → r
  L→→  (p → q) → r, p → q ⇒ r
    R→   p → q, q → r ⇒ p → q
      L0→  p → q, q → r, p ⇒ q
        Ax   q → r, p, q ⇒ q
    Ax   p → q, r ⇒ r
rules 6, sequents tried 6
```

规则$\mathrm{L}{\to}{\to}$直接作用于最终序列$(p \to q) \to r$，左前提是$q \to r \Rightarrow p \to q$；而`seq -prove "q → r ⇒ p → q"`找不到推导，失败的分支是$q \to r \Rightarrow p \to q$，即$q \to r, p \Rightarrow q$。

2. 算法先应用$\mathrm{R}{\to}$，再应用$\mathrm{L}{\to}{\to}$，因为$\mathrm{R}{\to}$可逆。做完这一步后，$p \to q$在左边，并且$\mathrm{L}{\to}{\to}$的左前提可导出。
:::

::: solution exr:cutel-interpolant
1. $q$。左半部分给出$p$和$p \to q$，因此得到$q$；结合$q$，右半部分给出$r \wedge s$，因此得到$r$。$p \wedge (p \to q)$和$q \to r \wedge s$的公共原子，也就是$r$中的原子，只有$q$。
2. $q$，如@chk:cutel-consequences所示。
3. 该序列可导出，所以定理给出一个插值式。它的原子必须出现在$p$和$q \to q$中，但不存在这样的原子。公式$\top$是一个插值式：$p \Rightarrow \top$和$\top \Rightarrow q \to q$都可导出。
:::

::: solution exr:cutel-de-morgan
证明器推导出了前三个，所用规则数分别为$9$、$8$和$10$；但在$\neg(p \wedge q) \to \neg p \vee \neg q$上失败：

```text
no derivation, 8 sequents tried; a failed branch:
0  ⇒ ¬(p ∧ q) → ¬p ∨ ¬q
1  ¬(p ∧ q) ⇒ ¬p ∨ ¬q
2  p → ¬q ⇒ ¬p ∨ ¬q
3  p → ¬q ⇒ ¬p
4  p → ¬q, p ⇒ ⊥
5  p, ¬q ⇒ ⊥
```

规则$\mathrm{L}{\wedge}{\to}$把$\neg(p \wedge q)$变成$p \to \neg q$，接着搜索必须选择析取的一边。取$\neg p$的分支需要由$p$和$\neg q$得到$\bot$，但没有$q$就做不到；取$\neg q$的分支也同样失败。失败反映了析取性质：证明只能依据$\neg(p \wedge q)$来决定$\neg p$和$\neg q$中哪个成立。第三章的一个克里普克模型驳斥了这条定律：根处没有任何公式成立，上面有两个世界，一个满足$p$，另一个满足$q$。在 LK 中，`seq -lk`可导出它：

```text
R→   ⇒ ¬(p ∧ q) → ¬p ∨ ¬q
  L→   ¬(p ∧ q) ⇒ ¬p ∨ ¬q
    R∨   ⇒ ¬p ∨ ¬q, p ∧ q
      R∧   ⇒ p ∧ q, ¬p, ¬q
        R→   ⇒ ¬p, ¬q, p
          Ax   p ⇒ ¬q, p, ⊥
        R→   ⇒ ¬p, ¬q, q
          R→   p ⇒ ¬q, q, ⊥
            Ax   p, q ⇒ q, ⊥, ⊥
    L⊥   ⊥ ⇒ ¬p ∨ ¬q
```

每行显示其规则的结论，公式按程序保存的顺序排列。
:::

::: solution exr:cutel-growth-g4ip
`seq -growth 12`给出了第$1$列、第$9$列、第$27$列、第$75$列、第$195$列、第$483$列、第$1155$列、第$2691$列、第$6147$列、第$13827$列、第$30723$列、第$67587$列、第$147459$列。商$(g_n - 3)/2^n = 3n$表明
$$ g_n = 3n \cdot 2^n + 3 \qquad (n \geq 1), $$
它对从$1$到$12$的每个$n$都成立，例如$g_{12} = 36 \cdot 4096 + 3 = 147459$。在$n = 0$处它不成立，此时的推导只是一条公理。比值$g_n / (10 \cdot 2^n - 9)$趋于无穷，增长速度像$3n/10$一样，所以该证明器的推导比@prop:cutel-growth的无切推导大一个随$n$增长的因子。这只是对某一个证明器在一类公式上的测量，我们并不证明这个公式。
:::

::: solution exr:cutel-lean-term
```lean
import Mathlib.Tactic.ITauto

theorem f16 (A : Prop) : ¬¬(¬¬A → A) := by itauto
#print axioms f16  -- does not depend on any axioms

theorem f16term (A : Prop) : ¬¬(¬¬A → A) :=
  fun h => h (fun nna => (nna (fun a => h (fun _ => a))).elim)
#print axioms f16term  -- does not depend on any axioms
```

在项中，$h$反驳$\neg\neg A \to A$。要得到$\bot$，把$h$应用到一个函数上，该函数把$nna : \neg\neg A$映射为$A$的证明。这个证明把$nna$应用到一个对$A$的反驳上：给定$a : A$，到$a$的常函数是$\neg\neg A \to A$的证明，而$h$反驳它。结果是$\bot$的证明，`.elim`再把它变成$A$的证明。

在公式20中，`itauto`出现错误，提示为`itauto failed`，目标是`h0 : (A → B) → B, h1 : B → A ⊢ A`。该公式没有直觉主义证明：@prop:cutel-g4ip-equivalent结合@sec:cutel-g4ip的真值表，或第三章的克里普克反模型，均可说明这一点。它是一个经典重言式，且`seq -lk`可推导出它。
:::

::: solution exr:cutel-lk-tautology
1. $\mathrm{R}{\vee}$ 给出 $\Rightarrow p \to q, q \to p$。$\mathrm{R}{\to}$ 在 $p \to q$ 上给出 $p \Rightarrow q, q \to p$，而 $\mathrm{R}{\to}$ 在 $q \to p$ 上给出 $p, q \Rightarrow q, p$，这是一个公理。`seq -lk` 列出了相同的四条规则。
2. 如果 LJ 导出$\Rightarrow (p \to q) \vee (q \to p)$，那么由@prop:cutel-disjunction，它会导出$\Rightarrow p \to q$或$\Rightarrow q \to p$。赋值$p = 1$、$q = 0$反驳前者，$p = 0$、$q = 1$反驳后者。但 LJ 只导出在所有赋值下都成立的序列，因为 LJ 的每条规则都把在某赋值下成立的前提推出在该赋值下成立的结论。所以 LJ 不导出这个公式。`seq -prove`在它上面失败，分支是$\Rightarrow (p \to q) \vee (q \to p)$，以及$\Rightarrow p \to q$和$p \Rightarrow q$。
:::

::: solution exr:cutel-admissible-proof
1. 每一部分都对给定推导$d$的高度$h$作归纳，和第 1 部分一样。假设$d$的最后一条规则不作用于所讨论的公式，那么每个前提都在同一位置含有它（左规则只去掉自己的主公式，$\mathrm{L}{\to}$的左前提什么也不去掉；右规则保留左边）。所以归纳假设适用于这些前提，再用同一条规则即可完成。如果公理或$\mathrm{L}{\bot}$的原子是$\bot$，且这个原子不是所讨论的公式，那么它仍是公理或$\mathrm{L}{\bot}$。新的情形如下：

   - 第2部分：如果最后一条规则是$\mathrm{L}{\vee}$在$A \vee B$上，其前提就是所需的两个序贯。
   - 第3部分：如果最后一条规则是$\mathrm{L}{\to}$在$A \to B$上，其右前提为$\Gamma, B \Rightarrow C$。
   第 4 部分：如果最后一条规则是$\mathrm{R}{\to}$，其前提是$\Gamma, A \Rightarrow B$。如果它是左规则，就对前提应用归纳假设，并在右边加上$A \to B$。对于$\mathrm{L}{\to}$的左前提，改用$A$（@lem:cutel-weaken）来弱化它。它不可能是公理；结合$\mathrm{L}{\bot}$，取$\mathrm{L}{\bot}$作用于新得到的序列。
   第 5 部分：如果最后一条规则是$\mathrm{R}{\wedge}$，其前提就是那两个序列。左规则的处理和第 4 部分一样，不需要弱化。它不可能是公理；结合$\mathrm{L}{\bot}$，取$\mathrm{L}{\bot}$作用于新的右边。

   在每种情形下，新的推导都不比$d$高。
2. 如果最后一条规则是对形如$E \to F$的公式$\Gamma$应用$\mathrm{L}{\to}$，且带有$\Gamma = \Gamma', E \to F$，那么它的前提是$\Gamma, A, A \Rightarrow E$和$\Gamma', F, A, A \Rightarrow C$，两者的高度都小于$h$。由归纳假设可得$\Gamma, A \Rightarrow E$和$\Gamma', F, A \Rightarrow C$，再由$\mathrm{L}{\to}$可得$\Gamma, A \Rightarrow C$。如果最后一条规则是带有$C = E \to F$的$\mathrm{R}{\to}$，那么它的前提是$\Gamma, A, A, E \Rightarrow F$；由归纳假设可得$\Gamma, A, E \Rightarrow F$，再由$\mathrm{R}{\to}$可得$\Gamma, A \Rightarrow C$。
3. LJ 中相容式的右侧只有一个公式。如果在右侧进行弱化，就会产生两个公式；而在右侧进行收缩时，也没有两份公式可以合并。
:::

::: solution exr:cutel-hauptsatz-cases
1. $d_1$以对$A \to B$应用$\mathrm{L}{\to}$结束，并带有$\Gamma = \Gamma', A \to B$，因此它的前提分别推出$\Gamma \Rightarrow A$和$\Gamma', B \Rightarrow D$。@prop:cutel-inversion的第3部分把$\Gamma', A \to B, D \Rightarrow C$的一个推导$d_2$改造成$\Gamma', B, D \Rightarrow C$的一个推导$d_2'$，且高度不增加。在$d_1$的右前提和$d_2'$之间，对$D$作削除，得到$\Gamma', B \Rightarrow C$。削除公式相同，高度之和更小，因为该前提低于$d_1$，而$d_2'$不高于$d_2$。然后，用$\mathrm{L}{\to}$和$d_1$的左前提$\Gamma \Rightarrow A$（保持不变）得到$\Gamma \Rightarrow C$。
2. $d_1$以$D$的右规则结束，而$d_2$在$\Gamma = \Gamma', E \to F$中对$E \to F$应用$\mathrm{L}{\to}$结束。它们的前提分别推出$\Gamma, D \Rightarrow E$和$\Gamma', F, D \Rightarrow C$。在$d_1$和第一前提之间，对$D$作削除，得到$\Gamma \Rightarrow E$。@prop:cutel-inversion的第3部分把$d_1$改造成$\Gamma', F \Rightarrow D$的一个推导，且高度不增加；再用第二前提对$D$作削除，得到$\Gamma', F \Rightarrow C$。两次削除的公式都是$D$，右前提都低于$d_2$。然后，对$E \to F$应用$\mathrm{L}{\to}$，得到$\Gamma \Rightarrow C$。
3. $d_1$以$\Gamma \Rightarrow A$或$\Gamma \Rightarrow B$得到的$\mathrm{R}{\vee}_1$或$\mathrm{R}{\vee}_2$结束，而$d_2$在$A \vee B$上以$\mathrm{L}{\vee}$结束，前提是$\Gamma, A \Rightarrow C$和$\Gamma, B \Rightarrow C$。对于$\mathrm{R}{\vee}_1$，在$\Gamma \Rightarrow A$和$\Gamma, A \Rightarrow C$之间对$A$作削除，得到$\Gamma \Rightarrow C$和$|A| < |A \vee B|$。前提$\Gamma, B \Rightarrow C$没有用到。$\mathrm{R}{\vee}_2$与$B$相同。
:::

::: solution exr:cutel-interpolation-proof
1. 第2部分中，对$A \vee B$应用$\mathrm{L}{\vee}$：在$A$和$B$都存在的前提下，第2部分得到$I_1$和$I_2$，它们的原子分别在$\Gamma_1$和$\Gamma_2', A, C$中，也在$\Gamma_1$和$\Gamma_2', B, C$中。所以$I_1 \wedge I_2$的原子出现在$\Gamma_1$和$\Gamma_2', A \vee B, C$中。第2部分中，对$A \to B$应用$\mathrm{L}{\to}$：$J$的原子在$\Gamma_1$和$\Gamma_2, A$中，而$A$出现在$\Gamma_2$中的$A \to B$里。公式$K$的原子在$\Gamma_1$和$\Gamma_2', B, C$中，而$B$出现在$A \to B$中。所以$J \wedge K$的原子出现在$\Gamma_1$和$\Gamma_2, C$中。
2. 采用同样的划分，左前提会推出结合了$\Gamma_1 \Rightarrow J$和$\Gamma_2, J \Rightarrow A$的$J$。$J$的原子会出现在$\Gamma_2, A$中，但$A$来自第1部分，所以$J$可能含有不在$\Gamma_2, C$中的原子。另外，公式$A \to B$在第1部分中，所以$\Gamma_2, J \Rightarrow A$对第2部分没有用，第2部分无法对$A \to B$应用$\mathrm{L}{\to}$。
3. 设$I$是$A \mid \; \Rightarrow B$的一个插值式。它不含原子。对$I$作归纳，由$\bot$用$\wedge$、$\vee$和$\to$构造出的每个公式，在 LJ 中都等价于$\bot$或$\top$：例如$\top \to \bot$等价于$\bot$，而$\bot \to D$等价于$\top$。如果$I$等价于$\bot$，那么$A \Rightarrow I$再作一次削除，就得到$A \Rightarrow \bot$。如果$I$等价于$\top$，那么$\Rightarrow I$与$I \Rightarrow B$作一次削除，就得到$\Rightarrow B$。由@thm:cutel-hauptsatz可知，这些削除都可以去掉。
:::

::: solution exr:cutel-g4ip-terminates
1. $\mathrm{L}{\wedge}{\to}$。用新的权重，$w((A \wedge B) \to E) = w(A) + w(B) + w(E) + 2 = w(A \to (B \to E))$，因此前提与结论的权重相同。其他规则仍然递减。
2. 在$\mathrm{L}{\vee}{\to}$下，和从$w(A) + w(B) + w(E) + 2$变为$w(A) + w(B) + 2w(E) + 2$，增大了，因为$w(E) \geq 1$。所以这个和不是递减的度量；但每个新公式都比被去掉的公式更轻，多重集序能体现这一点。
3. 对$(p \to q) \to p$应用$\mathrm{L}{\to}$时，当它应用于同一个序列时，左前提是$(p \to q) \to p \Rightarrow p \to q$，因此前提与结论相同，它们的权重也相同。
:::

::: solution exr:cutel-gentzen1935
1. 设$d_2$以从$\Gamma, D, D \Rightarrow C$到$\Gamma, D \Rightarrow C$的收缩结束。为了把削除向上推，把$d_1$（用$D$弱化后）与前提作削除；这得到$\Gamma, D \Rightarrow C$，其右前提更低。但$D$仍有一份，还需要在$d_1$和这个结果之间再作一次削除。它的右前提是第一次削除的结果，其高度不受$d_2$的高度限制。因此，这一对$(|D|, h(d_1) + h(d_2))$未必会下降。
2. 一次混合会一次性去掉右前提中$D$的所有副本。把$d_1$与$\Gamma, D, D \Rightarrow C$作混合，结果与用$\Gamma, D \Rightarrow C$作混合相同，并且右前提更低。不需要第二步。
3. 一次削除就是先作一次混合，再作弱化，补回混合去掉的$D$的副本中超出削除所去掉那一份的部分。一次混合就是一连串收缩，把$D$的副本减少到一份，然后再作一次削除。
4. 保持高度的收缩，@thm:cutel-admissible。我们的 LJ 没有收缩规则，所以第1种情形不会出现。当@lem:cutel-cut的证明遇到两份$D$时，在第1种情形中，它用该定理来收缩它们。
:::

::: solution exr:cutel-dyckhoff1992
1. 统计序列两侧的联结词个数。LJ$^-$的每条规则，前提中的联结词都比结论少。右规则以及$\mathrm{L}{\wedge}$、$\mathrm{L}{\vee}$各去掉一个，而新规则把左前提中的$A \to B$和$C$换成$A$，把右前提中的$A \to B$换成$B$。所以每条分支的长度至多等于末端序列的联结词数，搜索会停下来。
2. $\Rightarrow \neg\neg(p \vee \neg p)$的推导必须以$\mathrm{R}{\to}$结束，因为左边为空，所以它需要$\neg(p \vee \neg p) \Rightarrow \bot$。对此唯一的规则是$(p \vee \neg p) \to \bot$上的新规则，其左前提是$\Rightarrow p \vee \neg p$。这需要$\Rightarrow p$，而没有规则给出它；或者需要$\Rightarrow \neg p$，它又需要$p \Rightarrow \bot$，同样没有规则给出。所以 LJ$^-$不能导出该序列。LJ 能导出它，因为该公式有第 3 章的闭项，并且@thm:cutel-translation适用。
3. `seq -prove "¬¬(p ∨ ¬p)"`可给出证明

```text
R→   ⇒ ¬¬(p ∨ ¬p)
  L∨→  ¬(p ∨ ¬p) ⇒ ⊥
    L→→  ¬p, ¬¬p ⇒ ⊥
      R→   ¬p, ⊥ → ⊥ ⇒ ¬p
        L0→  ¬p, ⊥ → ⊥, p ⇒ ⊥
          L⊥   ⊥ → ⊥, p, ⊥ ⇒ ⊥
      L⊥   ¬p, ⊥ ⇒ ⊥
rules 7, sequents tried 7
```

在兰兰（LJ）的证明中，公式$\neg(p \vee \neg p)$被使用了两次：一次用来反驳$\neg p$，另一次则在$p$内部使用。在本（G4ip）的规则中，规则$\mathrm{L}{\vee}{\to}$将$\neg(p \vee \neg p)$拆分为$\neg p$和$\neg\neg p$，每部分各被使用一次：$\mathrm{L}{\to}{\to}$使用了$\neg\neg p$，$\mathrm{L}0{\to}$在$p$上使用了$\neg p$。因此，$\mathrm{L}{\vee}{\to}$完成了第二次使用的功能。
:::
