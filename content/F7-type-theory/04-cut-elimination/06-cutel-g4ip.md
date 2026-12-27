---
title: 无循环的演算
---

在LJ中搜索可能永不停止，而@prop:cutel-decidable的证明只能用一个随$s \cdot 2^s$增长的上界来终止它。本节给出Dyckhoff [@dyckhoff1992]提出的演算G4ip，Hudelmaier [@hudelmaier1993]也发现了它，其中每个前提都比结论小。在其中搜索每个序列都会停止，无需上界，也无需检查循环。

## LJ在何处循环

取序列$(p \to q) \to p \Rightarrow p$，它是皮尔士定律的核心。它不是公理，唯一适用的规则是$\mathrm{L}{\to}$作用于$(p \to q) \to p$。右前提$p \Rightarrow p$是公理，左前提是
$$ (p \to q) \to p \Rightarrow p \to q. $$
有两条规则适用。规则$\mathrm{R}{\to}$给出$(p \to q) \to p, p \Rightarrow q$，对它应用$\mathrm{L}{\to}$得到左前提$(p \to q) \to p, p \Rightarrow p \to q$，再应用$\mathrm{R}{\to}$又得到同一序列，但多了一个$p$的副本。规则$\mathrm{L}{\to}$以该序列本身作为左前提。@fig:cutel-loop画出了这两条路径。先试$\mathrm{L}{\to}$的搜索永不返回；先试$\mathrm{R}{\to}$的搜索会产生越来越长的序列。两种情形的根源都是$\mathrm{L}{\to}$的左前提，它保留了主公式。

::: figure fig:cutel-loop {fig=f7-cutel-loop width=1.0}
左边是从下往上在LJ中对$(p \to q) \to p \Rightarrow p$的搜索。对$(p \to q) \to p \Rightarrow p \to q$应用$\mathrm{L}{\to}$所得的左前提就是箭头所指的同一序列，而$\mathrm{R}{\to}$不断添加$p$的副本。右边是在G4ip中对同一序列的搜索。规则$\mathrm{L}{\to}{\to}$把$(p \to q) \to p$换成$q \to p$，经过三个序列后，没有规则适用于$q \to p, p \Rightarrow q$，于是搜索停止，没有得到推导。
:::

补救办法是：在对$A \to E$应用$\mathrm{L}{\to}$之前先看$A$的内部，并对$A$的每种形式使用不同的规则。

::: definition def:cutel-g4ip (G4ip)
演算G4ip有公理$\mathrm{L}{\bot}$，有LJ的右规则和规则$\mathrm{L}{\wedge}$和$\mathrm{L}{\vee}$（@def:cutel-lj）。它用四条规则代替$\mathrm{L}{\to}$，这些规则按蕴含式左边公式的形式而定，其中$p$是一个原子：
$$ \dfrac{\Gamma, p, E \Rightarrow C}{\Gamma, p, p \to E \Rightarrow C}\ \mathrm{L}0{\to} \qquad \dfrac{\Gamma, A \to (B \to E) \Rightarrow C}{\Gamma, (A \wedge B) \to E \Rightarrow C}\ \mathrm{L}{\wedge}{\to} $$
$$ \dfrac{\Gamma, A \to E, B \to E \Rightarrow C}{\Gamma, (A \vee B) \to E \Rightarrow C}\ \mathrm{L}{\vee}{\to} \qquad \dfrac{\Gamma, B \to E \Rightarrow A \to B \qquad \Gamma, E \Rightarrow C}{\Gamma, (A \to B) \to E \Rightarrow C}\ \mathrm{L}{\to}{\to} $$
:::

::: lean def:cutel-g4ip
:::

演算 G4ip 是**无收缩的相继演算**：任何规则的前提都不再含有其主公式，所以没有规则隐含收缩。公式$\bot \to E$没有对应规则；它等价于$\top$，留在左侧而不用。这四条规则都是可靠的：每个前提中新的左侧公式在 LJ 中都可由结论的左侧推出，所以结论可由前提推出。在$\mathrm{L}0{\to}$中，原子$p$和$p \to E$给出$E$；在$\mathrm{L}{\wedge}{\to}$和$\mathrm{L}{\vee}{\to}$中，新公式可由旧公式推出。在$\mathrm{L}{\to}{\to}$中，公式$B \to E$可由$(A \to B) \to E$推出，并且如果$A \to B$可由它推出，那么$E$也可推出。

规则$\mathrm{L}{\to}{\to}$就是消除循环的那一条。它的意思是：要用$(A \to B) \to E$，就证明$A \to B$，但用较弱的$B \to E$代替$(A \to B) \to E$。这已经足够，因为假设$(A \to B) \to E$只在$A$到手之后证明$A \to B$时才有用，而此时$A \to B$和$B$相同，所以$B \to E$起同样的作用。

## 搜索停止

我们给每个公式赋一个权重：
$$ \begin{gathered} w(p) = w(\bot) = 1, \quad w(A \wedge B) = w(A) + w(B) + 2, \\ w(A \vee B) = w(A) + w(B) + 1, \quad w(A \to B) = w(A) + w(B) + 1. \end{gathered} $$
设$M$和$N$是两个有限数多重集。若$N$由$M$得到：移除其中至少一个元素，并对每个被移除的元素加入有限多个比它小的元素，则记作$N \prec M$。序列$\Gamma \Rightarrow C$的*权重*是$\Gamma$和$C$中公式的权重所组成的多重集。

::: theorem thm:cutel-g4ip-terminates (G4ip终止)
对G4ip的每条规则，每个前提的权重在$\prec$下都小于结论的权重。因此，G4ip中推导的每个分支，以及寻找推导的每次搜索的每个分支，都是有限的，于是在G4ip中对一个序列寻找推导的搜索会停止。
:::

::: proof
对每条规则，我们列出前提失去的公式和获得的公式，并检查每个获得的公式都比失去的轻。

右法则失去$C$而获得其部分，且$\mathrm{L}{\wedge}$与$\mathrm{L}{\vee}$失去主公式而获得其部分。每一部分都比整体轻。法则$\mathrm{L}0{\to}$失去$p \to E$而获得$E$。法则$\mathrm{L}{\wedge}{\to}$失去$(A \wedge B) \to E$，重量为$w(A) + w(B) + w(E) + 3$，而获得$A \to (B \to E)$，重量为$w(A) + w(B) + w(E) + 2$；此即在$\wedge$重量中需要$2$之处。法则$\mathrm{L}{\vee}{\to}$失去$(A \vee B) \to E$，重量为$w(A) + w(B) + w(E) + 2$，而获得$A \to E$与$B \to E$，二者均较轻。$\mathrm{L}{\to}{\to}$的左前提失去$(A \to B) \to E$，重量为$w(A) + w(B) + w(E) + 2$，以及$C$，并获得$B \to E$与$A \to B$，二者均比$(A \to B) \to E$轻；右前提失去$(A \to B) \to E$而获得$E$。

关系$\prec$在序式的权重上是良基础的。从一个序式$S$出发的搜索中，所有权重都不超过$S$中的最大权重$n$，因为每次获得的权重都比损失的轻。将$\{1, \ldots, n\}$中的数字多重集$M$映射到向量$(c_n, c_{n-1}, \ldots, c_1)$，其中$c_k$是$k$在$M$中的出现次数。若$N \prec M$和$k$是被移除的最大元素，则$N$中$k$的副本数少于$M$，且对所有更大的元素副本数相同。因此，$N$的向量在字典序中更小。字典序下$n$个自然数的向量没有无限递减链，由归纳法可知$n$。在这样的链中，第一个分量永远不会增大，因此从某一点开始保持不变。从该点之后，其余分量构成一个$n - 1$自然数向量的无限递减链。因此，分支中不存在无限递减的权重链。

序式的搜索树是有限分支的：每个节点上只有有限条规则和有限个主公式可供尝试。每条分支都是有限的，因此根据柯尼希引理（@thm:psc-konig），该树也是有限的，搜索就会停止。
:::

::: lean thm:cutel-g4ip-terminates
:::

::: proposition prop:cutel-g4ip-equivalent (G4ip 和 LJ) {lean="none: the proof of the equivalence of G4ip and LJ by the method of Dyckhoff is long"}
一个序式在 G4ip 中可导出，当且仅当它在 LJ 中可导出。
:::

::: proof
如果一个序式在 G4ip 中可导出，就把 G4ip 中不属于 LJ 的每条规则替换成 LJ + Cut 中的一段推导。规则$\mathrm{L}0{\to}$就是$\mathrm{L}{\to}$，其左前提是公理$\Gamma, p, p \to E \Rightarrow p$。对其余三条规则中的每一条，LJ 都从主公式推出新公式，再对每个新公式做一次切（cut），引出 G4ip 的前提，并使其被主公式弱化。例如，对于$\mathrm{L}{\to}{\to}$，LJ 能推出$\Gamma, (A \to B) \to E \Rightarrow B \to E$，因为$B$能推出$A \to B$；用左前提对$B \to E$做切得到$\Gamma, (A \to B) \to E \Rightarrow A \to B$，再用右前提对$\mathrm{L}{\to}$做切得到结论。然后@thm:cutel-hauptsatz消去这些切。

逆命题是@dyckhoff1992中的主要定理，这里不予证明。@exr:cutel-dyckhoff1992说明了为什么一种更简单的办法——使用左前提删去$A \to B$的规则$\mathrm{L}{\to}$——会丢掉可导出的序式，以及 G4ip 如何保住它们。
:::

函数`ToLJ`是证明的前一半，然后`Eliminate`再在 LJ 中做出推导。后一半我们只提供证据，不给证明。测试`TestG4ip`在原子$p$、$q$和$r$中随机选取$3000$个公式。G4ip 的证明器能证明其中$674$个。对其余$2326$个，第 3 章的程序能找到至多含五个世界的克里普克反模型，因此由可靠性（@prop:cuho-kripke-sound），LJ 也推不出它们。该测试还检查这$674$个推导中的每一个，把它转成 LJ 推导，消去切，并验证该项的类型正是该公式。

## 证明器

证明者以一种节省工作量的顺序尝试规则：搜索可以应用可逆规则（@sec:cutel-structural），并永远不再回头。在G4ip中，除了$\mathrm{R}{\vee}_1$、$\mathrm{R}{\vee}_2$和$\mathrm{L}{\to}{\to}$之外，所有规则都是可逆的，且规则$\mathrm{L}{\to}{\to}$的右前提在结论为@dyckhoff1992时是可导出的。因此，只有这三个规则需要第二次尝试。

::: algorithm alg:cutel-g4ip (在G4ip中搜索) {lean="none: the search needs the list of all premises of each rule on a multiset, which is long to write in Lean"}
输入：一个序式$\Gamma \Rightarrow C$。输出：G4ip 中的一个推导，或一条搜索失败的分支。

1. 如果$C$是$\Gamma$中的原子，或$\bot$在$\Gamma$中，返回公理或$\mathrm{L}{\bot}$。
2. 如果$\Gamma$中有公式能适用$\mathrm{L}{\wedge}$、$\mathrm{L}{\vee}$、$\mathrm{L}0{\to}$、$\mathrm{L}{\wedge}{\to}$或$\mathrm{L}{\vee}{\to}$，就对第一个这样的公式应用相应规则，搜索它的前提，并返回结果。
3. 如果$C$是$A \wedge B$或$A \to B$，应用$\mathrm{R}{\wedge}$或$\mathrm{R}{\to}$并查找其前提。
4. 如果$C$是$A \vee B$，则搜索$\Gamma \Rightarrow A$，然后搜索$\Gamma \Rightarrow B$，并返回找到的第一个导出结果。
5. 对$\Gamma$中的每个$(A \to B) \to E$，搜索$\mathrm{L}{\to}{\to}$的两个前提，并返回找到的第一个推导。
6. 返回失败，以第一个失败的分支为准。
:::

由@thm:cutel-g4ip-terminates可知，递归终止。该程序会统计它尝试的蕴涵式数量。以下是函数`Prove`中的第2至第5步，其中`step`依次搜索规则的前提，而`try`保存首次失败的分支。

```go file=examples/F7/seq/g4ip.go region=cutel-g4ip
for _, m := range g {
    rest := without(g, m)
    switch {
    case m.Kind == cuho.And:
        return step(LAnd, m, Sequent{with(rest, m.A, m.B), c})
    case m.Kind == cuho.Or:
        return step(LOr, m, Sequent{with(rest, m.A), c}, Sequent{with(rest, m.B), c})
    case m.Kind != cuho.Imp:
    case m.A.Kind == cuho.Atom && index(rest, m.A) >= 0:
        return step(L0Imp, m, Sequent{with(rest, m.B), c})
    case m.A.Kind == cuho.And:
        return step(LAndImp, m, Sequent{with(rest, cuho.Im(m.A.A, cuho.Im(m.A.B, m.B))), c})
    case m.A.Kind == cuho.Or:
        return step(LOrImp, m, Sequent{with(rest, cuho.Im(m.A.A, m.B), cuho.Im(m.A.B, m.B)), c})
    }
}
switch c.Kind {
case cuho.And:
    return step(RAnd, nil, Sequent{g, c.A}, Sequent{g, c.B})
case cuho.Imp:
    return step(RImp, nil, Sequent{with(g, c.A), c.B})
}
var first []Sequent
try := func(d *Deriv, f []Sequent) *Deriv {
    if d == nil && first == nil {
        first = f
    }
    return d
}
if c.Kind == cuho.Or {
    if d := try(step(ROr1, nil, Sequent{g, c.A})); d != nil {
        return d, nil
    }
    if d := try(step(ROr2, nil, Sequent{g, c.B})); d != nil {
        return d, nil
    }
}
for _, m := range g {
    if m.Kind == cuho.Imp && m.A.Kind == cuho.Imp {
        rest := without(g, m)
        p0 := Sequent{with(rest, cuho.Im(m.A.B, m.B)), m.A}
        if d := try(step(LImpImp, m, p0, Sequent{with(rest, m.B), c})); d != nil {
            return d, nil
        }
    }
}
```

在皮尔士的序式上，`seq -prove "(p → q) → p ⇒ p"`输出

```text
no derivation, 3 sequents tried; a failed branch:
0  (p → q) → p ⇒ p
1  q → p ⇒ p → q
2  q → p, p ⇒ q
```

这是@fig:cutel-loop的右半部分。在最后一个序式处，$q \to p$需要$q$，但没有任何东西能给出它。对于一个有推导的公式，`seq -prove "((p → q) → p) → (p → q) → q"`在尝试$8$个序式之后，找到了用$8$条规则写成的推导：

```text
R→   ⇒ ((p → q) → p) → (p → q) → q
  R→   (p → q) → p ⇒ (p → q) → q
    L→→  (p → q) → p, p → q ⇒ q
      R→   p → q, q → p ⇒ p → q
        L0→  p → q, q → p, p ⇒ q
          Ax   q → p, p, q ⇒ q
      L0→  p → q, p ⇒ q
        Ax   p, q ⇒ q
rules 8, sequents tried 8
```

加上标志`-lj`后，命令会继续：`ToLJ`在 LJ 中做出推导，共$16$条规则，并对$q \to p$做一次切；`Eliminate`（@alg:cutel-eliminate）消去这次切，剩下$10$条规则。从这个无切推导中，`ToTerm`（@sec:cutel-translation）读出该项：
$$ \lambda x_1{:}(p \to q) \to p.\,\lambda x_2{:}p \to q.\,x_2\,(x_1\,(\lambda x_3{:}p.\,x_2\,x_3)). $$

命令`seq -twenty`在第 3 章的二十个公式上运行证明器，并比较它尝试的序式数与在那里搜索证据项时搜索树的节点数（@alg:cuho-inhabit）：

```text
1  p → p                                    G4ip true     2 sequents   search    2 nodes
2  p → q → p                                G4ip true     3 sequents   search    3 nodes
3  (p → q → r) → (p → q) → p → r            G4ip true     7 sequents   search    7 nodes
4  (p → q) → (q → r) → p → r                G4ip true     6 sequents   search    6 nodes
5  ((p → q) → p) → p                        G4ip false    4 sequents   search    4 nodes
6  ¬¬p → p                                  G4ip false    4 sequents   search    6 nodes
7  p → ¬¬p                                  G4ip true     4 sequents   search    5 nodes
8  ¬¬¬p → ¬p                                G4ip true     7 sequents   search    7 nodes
9  (p → q) → ¬q → ¬p                        G4ip true     6 sequents   search    7 nodes
10 (¬q → ¬p) → p → q                        G4ip false    5 sequents   search    7 nodes
11 p ∧ q → q ∧ p                            G4ip true     5 sequents   search    4 nodes
12 (p → q ∧ r) → (p → q) ∧ (p → r)          G4ip true    10 sequents   search    8 nodes
13 (p ∧ q → r) → p → q → r                  G4ip true     7 sequents   search    7 nodes
14 (p → q → r) → p ∧ q → r                  G4ip true     6 sequents   search    5 nodes
15 ¬(p ∧ ¬p)                                G4ip true     4 sequents   search    3 nodes
16 ¬¬(¬¬p → p)                              G4ip true     9 sequents   search   12 nodes
17 (¬¬p → ¬¬q) → ¬¬(p → q)                  G4ip true    17 sequents   search   15 nodes
18 ((p → q) → r) → q → r                    G4ip true     7 sequents   search    5 nodes
19 (¬p → p) → p                             G4ip false    4 sequents   search    4 nodes
20 ((p → q) → q) → (q → p) → p              G4ip false    5 sequents   search    8 nodes
```

两种方法在每一个公式上都一致，且在这些小规模输入上成本相近。第三章中的搜索过程需要检查重复的目标以终止，但它不处理$\vee$；G4ip证明程序既不需要检查也不需要界限，能够处理所有连接词。

## Lean 的 itauto

Mathlib 是 Lean 的数学库，其中有一个策略`itauto`，是直觉命题逻辑的判定过程。它的文档说它实现了 G4ip，并引用 [@dyckhoff1992]。它返回一个证明项，而该项不使用任何公理，所以按第 3 章的意义，它是直觉证明。Mathlib 的策略`tauto`证明经典重言式，并使用选择公理。下面的文件已用 Lean 4 和 Mathlib 检查过：

```lean
import Mathlib.Tactic.Tauto
import Mathlib.Tactic.ITauto

theorem g4ipTerm (A B : Prop) : ((A → B) → A) → (A → B) → B :=
  fun x1 x2 => x2 (x1 (fun x3 => x2 x3))
#print axioms g4ipTerm  -- does not depend on any axioms

theorem byITauto (A B : Prop) : ((A → B) → A) → (A → B) → B := by itauto
#print axioms byITauto  -- does not depend on any axioms

theorem byTauto (A B : Prop) : ((A → B) → A) → (A → B) → B := by tauto
#print axioms byTauto  -- [propext, Classical.choice, Quot.sound]

theorem nnem (A : Prop) : ¬¬(A ∨ ¬A) := by itauto
#print axioms nnem  -- does not depend on any axioms
```

第一个定理是我们的程序找到的项，用 Lean 写出。在皮尔士定律$((A \to B) \to A) \to A$上，`itauto`失败，给出信息`itauto failed`和目标`h0 : (A → B) → A ⊢ A`，这正是 G4ip 搜索失败之处，而`tauto`用经典公理证明了它。

::: check chk:cutel-g4ip
1. 哪条 G4ip 规则适用于$(p \wedge q) \to r, p, q \Rightarrow r$？它的前提是什么？
2. 计算$(p \vee q) \to r$的权重，以及$\mathrm{L}{\vee}{\to}$替换它时放入的公式的权重。
3. 为什么在 G4ip 中搜索时，同一条分支上不会两次遇到同一个序式？
:::
