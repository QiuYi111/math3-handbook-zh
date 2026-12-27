---
title: 消去切割
---

本节证明根岑的主定理 Hauptsatz，即其论文@gentzen1935中的主要定理。该证明是一个程序，每次去掉一个割，并显示其代价：一个推导可能呈指数增长。

::: theorem thm:cutel-hauptsatz (主定理，根岑) {lean="none: the proof of cut elimination by induction on the cut formula and the heights is long"}
若一个蕴含式在 LJ + Cut 中可导出，则它在 LJ 中也可导出。
:::

这个定理是**割消去**。其核心是一个关于单个割的引理，该割的两个前提都不含割。我们用公式$D$中连接词的个数$|D|$来衡量它，用高度$h(d)$（@def:cutel-height）来衡量推导$d$。

::: lemma lem:cutel-cut (单个割) {lean="none: the proof that removes one cut by induction on the cut formula and the heights is long"}
如果$d_1$在 LJ 中导出$\Gamma \Rightarrow D$，且$d_2$在 LJ 中导出$\Gamma, D \Rightarrow C$，那么$\Gamma \Rightarrow C$在 LJ 中可导出。
:::

::: proof
对数对$(|D|, h(d_1) + h(d_2))$按字典序进行归纳。该命题可用于连接词更少且高度任意的割公式，以及相同割公式但高度之和更小的情况。共有三种情形。

*情形1：$d_1$以公理或左规则结束。* 那么$D$在$d_1$的最后一条规则中不起作用，割上移到$d_1$。如果$d_1$是公理$\Gamma', p \Rightarrow p$，那么$D = p$在$\Gamma$中，收缩（@thm:cutel-admissible）把$\Gamma, D \Rightarrow C$变为$\Gamma \Rightarrow C$。如果$d_1$是$\mathrm{L}{\bot}$，那么$\bot$在$\Gamma$中，且$\Gamma \Rightarrow C$是$\mathrm{L}{\bot}$的一个实例。如果$d_1$以$\mathrm{L}{\wedge}$作用于$A \wedge B$结束，且$\Gamma = \Gamma', A \wedge B$，那么它的前提导出$\Gamma', A, B \Rightarrow D$，逆（@prop:cutel-inversion）把$d_2$变为$\Gamma', A, B, D \Rightarrow C$的一个不高出它的推导。归纳假设（高度和更小）给出$\Gamma', A, B \Rightarrow C$，再由$\mathrm{L}{\wedge}$得到$\Gamma \Rightarrow C$。规则$\mathrm{L}{\vee}$和$\mathrm{L}{\to}$同理：把右端为$D$的每个前提与按需求逆后的$d_2$相割，并保持$\mathrm{L}{\to}$的左前提不变。

*情形2：$d_1$以右规则结束，且$d_2$不以作用于$D$的左规则结束。* 现在$D$是复合公式，割上移到$d_2$。如果$d_2$是公理，其原子$C$在$\Gamma, D$中且不是$D$，所以它在$\Gamma$中，于是$\Gamma \Rightarrow C$是公理；$\mathrm{L}{\bot}$同理。如果$d_2$以右规则结束，先用$A$弱化$d_1$以得到$\mathrm{R}{\to}$的前提$\Gamma, D, A \Rightarrow B$，再把$d_1$分别与每个前提相割，然后应用该规则。如果$d_2$以作用于$\Gamma$中公式$E$的左规则结束，每个前提的左边仍有$D$。把它与求逆到该前提左侧的$d_1$（或对$\mathrm{L}{\to}$的左前提，就是$d_1$本身）相割，然后应用该规则。在这些割中，割公式都是$D$，由$d_1$得到的推导不高出$d_1$，而$d_2$的前提低于$d_2$。

*情形3：$d_1$以$D$的右规则结束，且$d_2$以$D$的左规则结束。* 这个割是*主割*，我们把它替换为对$D$各部分的割。

如果$D = A \wedge B$，则$d_1$的前提导出$\Gamma \Rightarrow A$和$\Gamma \Rightarrow B$，且$d_2$的前提导出$\Gamma, A, B \Rightarrow C$。在$A$上把$\Gamma, B \Rightarrow A$（弱化）与$\Gamma, B, A \Rightarrow C$相割，得到$\Gamma, B \Rightarrow C$；再把$B$与$\Gamma \Rightarrow B$相割，得到$\Gamma \Rightarrow C$。两个割公式的连接词都比$D$少。

如果$D = A \vee B$和$d_1$以$\mathrm{R}{\vee}_1$结尾，则其前提推出$\Gamma \Rightarrow A$，在$A$上对$\Gamma, A \Rightarrow C$（即$d_2$的左前提）进行割操作得到$\Gamma \Rightarrow C$。规则$\mathrm{R}{\vee}_2$与$B$相同。

若$D = A \to B$，则$d_1$的前提推出$\Gamma, A \Rightarrow B$，且$d_2$的前提推出$\Gamma, A \to B \Rightarrow A$和$\Gamma, B \Rightarrow C$。三个切口取代了$D$上的一个切口：

1. 在$D$上把$d_1$与$d_2$的左前提相割，得到$\Gamma \Rightarrow A$；割公式相同，但$d_2$的前提低于$d_2$；
2. 在$A$上把$\Gamma \Rightarrow A$的这个推导与$d_1$的前提$\Gamma, A \Rightarrow B$相割，得到$\Gamma \Rightarrow B$；
3. 在$B$上把$\Gamma \Rightarrow B$与$d_2$的右前提$\Gamma, B \Rightarrow C$相割，得到$\Gamma \Rightarrow C$。

第二和第三次割的前提可任意高，归纳法允许这样做，因为$|A| < |D|$且$|B| < |D|$。归纳假设依次去掉了每个割。
:::

@fig:cutel-principal画出了蕴含式的情形。与情形1和情形2一样，它可能使推导变大：推导$d_1$被用了两次，一次在第一次新割中，一次通过其前提在第二次割中。

::: figure fig:cutel-principal {fig=f7-cutel-principal width=1.0}
$A \to B$上的主割。上图是割：$d_1$以$\mathrm{R}{\to}$结束，它来自$\Gamma, A \Rightarrow B$的推导$f_1$；$d_2$以$\mathrm{L}{\to}$结束，它来自$\Gamma, A \to B \Rightarrow A$的推导$e_1$和$\Gamma, B \Rightarrow C$的推导$e_2$。下图是@lem:cutel-cut证明中替换它的三个割。首先是又一个在$A \to B$上的割，但这次与下面的前提$e_1$相割；然后是$A$与$f_1$的割；再是$B$与$e_2$的割。每个割的公式都标在其名称旁。
:::

::: proof (@thm:cutel-hauptsatz的证明)
对割的个数进行归纳。如果推导含有割，就取一个上方没有割的割。它的前提是 LJ 中的推导，因此@lem:cutel-cut把这个割及其上方的推导替换为同一个末相继的一个 LJ 推导。新推导少一个割。
:::

## 这个程序

该引理的证明是函数`elim`，分为相同的三种情况。

```go file=examples/F7/seq/cut.go region=cutel-elim
// elim takes cut-free derivations d1 of Γ ⇒ D and d2 of Γ, D ⇒ C and gives a cut-free derivation of Γ ⇒ C, by the
// cases of the proof of lem:cutel-cut: d1 does not end with a rule for D (the cut moves up into d1); d2 does
// not end with a rule for D (the cut moves up into d2); or both do, and the cut is replaced by cuts on the parts
// of D. Each call is one step; steps counts them.
func elim(d1, d2 *Deriv, steps *int) *Deriv {
    *steps++
    g, dd, c := d1.Seq.Gamma, d1.Seq.C, d2.Seq.C
    switch d1.Rule {
    case Ax: // D is an atom of Γ: contract the two copies in d2
        return Contract(d2, dd)
    case LBot:
        return mk(g, c, LBot, nil)
    case LAnd:
        return mk(g, c, LAnd, d1.Main, elim(d1.Prem[0], InvAnd(d2, d1.Main), steps))
    case LOr:
        r0 := elim(d1.Prem[0], InvOr(d2, d1.Main, 0), steps)
        r1 := elim(d1.Prem[1], InvOr(d2, d1.Main, 1), steps)
        return mk(g, c, LOr, d1.Main, r0, r1)
    case LImp:
        return mk(g, c, LImp, d1.Main, d1.Prem[0], elim(d1.Prem[1], InvImpL(d2, d1.Main), steps))
    }
    // d1 ends with the right rule for D
    if !acts(d2, dd) {
        switch d2.Rule {
        case Ax:
            return mk(g, c, Ax, c)
        case LBot:
            return mk(g, c, LBot, nil)
        case RAnd, ROr1, ROr2:
            prem := make([]*Deriv, len(d2.Prem))
            for i, p := range d2.Prem {
                prem[i] = elim(d1, p, steps)
            }
            return mk(g, c, d2.Rule, nil, prem...)
        case RImp:
            return mk(g, c, RImp, nil, elim(Weaken(d1, c.A), d2.Prem[0], steps))
        case LAnd:
            return mk(g, c, LAnd, d2.Main, elim(InvAnd(d1, d2.Main), d2.Prem[0], steps))
        case LOr:
            r0 := elim(InvOr(d1, d2.Main, 0), d2.Prem[0], steps)
            r1 := elim(InvOr(d1, d2.Main, 1), d2.Prem[1], steps)
            return mk(g, c, LOr, d2.Main, r0, r1)
        }
        // L→ on a formula M of Γ: the left premise keeps Γ, the right one has B for M
        r0 := elim(d1, d2.Prem[0], steps)
        r1 := elim(InvImpL(d1, d2.Main), d2.Prem[1], steps)
        return mk(g, c, LImp, d2.Main, r0, r1)
    }
    // both premises end with a rule for D: cut on the parts of D
    switch dd.Kind {
    case cuho.And: // Γ ⇒ A and Γ ⇒ B against Γ, A, B ⇒ C
        r := elim(Weaken(d1.Prem[0], dd.B), d2.Prem[0], steps) // Γ, B ⇒ C
        return elim(d1.Prem[1], r, steps)
    case cuho.Or: // Γ ⇒ A against Γ, A ⇒ C, or Γ ⇒ B against Γ, B ⇒ C
        side := 0
        if d1.Rule == ROr2 {
            side = 1
        }
        return elim(d1.Prem[0], d2.Prem[side], steps)
    }
    // Γ, A ⇒ B against Γ, A → B ⇒ A and Γ, B ⇒ C
    a := elim(d1, d2.Prem[0], steps)  // Γ ⇒ A, a cut on D with a lower d2
    b := elim(a, d1.Prem[0], steps)   // Γ ⇒ B, a cut on A
    return elim(b, d2.Prem[1], steps) // Γ ⇒ C, a cut on B
}
```

::: algorithm alg:cutel-eliminate (消去割) {lean="none: the algorithm needs the removal of one cut, lem:cutel-cut, which is not yet in Lean"}
输入：LJ + Cut 中的一个推导$d$。输出：同一末相继的一个 LJ 推导，以及每个割的记录。

1. 对$d$最后一条规则的每个前提，用本算法替换它的推导，即替换为该前提在本算法下的结果，使前提都不含割。
2. 如果最后一条规则不是割，返回$d$，其余前提不变。
3. 如果是割，就对两个前提应用@lem:cutel-cut（函数`elim`）的过程。记录割公式、前提的大小、步数和结果的大小，然后返回结果。
:::

```go file=examples/F7/seq/cut.go region=cutel-eliminate
// Eliminate removes every cut of d, the upper cuts first, and records each one.
func Eliminate(d *Deriv) (*Deriv, []CutStep) {
    var log []CutStep
    var walk func(d *Deriv) *Deriv
    walk = func(d *Deriv) *Deriv {
        prem := make([]*Deriv, len(d.Prem))
        for i, p := range d.Prem {
            prem[i] = walk(p)
        }
        if d.Rule != Cut {
            return mk(d.Seq.Gamma, d.Seq.C, d.Rule, d.Main, prem...)
        }
        steps := 0
        r := elim(prem[0], prem[1], &steps)
        r = mk(d.Seq.Gamma, d.Seq.C, r.Rule, r.Main, r.Prem...)
        log = append(log, CutStep{d.Main, prem[0].Size(), prem[1].Size(), r.Size(), steps})
        return r
    }
    return walk(d), log
}
```

在@sec:cutel-translation推导之后，运行`seq -cut`，它给出推导及其割记录、无割推导及其项：

```text
cut on q ∧ p: premises of 5 and 2 rules, 5 steps, 2 rules after
cut-free: rules 3
R→   ⇒ p ∧ q → q
  L∧   p ∧ q ⇒ q
    Ax   p, q ⇒ q
term: λx1:p ∧ q.snd x1
```

步骤如下。左前提以$\mathrm{R}{\wedge}$结束，右前提以$\mathrm{L}{\wedge}$在$q \wedge p$上结束，所以这一割是主割（情况3）。它先变成对$q$的割，再变成对$p$的割。对$q$的割，其左前提以$\mathrm{L}{\wedge}$在$p \wedge q$上结束，所以它上移到这个前提中（情况1），遇到公理$p, q \Rightarrow q$，该公理变为收缩。对$p$的割同理。总共五次调用，最终使$\mathrm{L}{\wedge}$位于一个公理之上，而该项正是第3章约化给出的正规形式$\lambda x_1{:}p \wedge q.\operatorname{snd} x_1$。@fig:cutel-opening画出了这两个推导。

## 去除切口的成本

一个切口是一个引理，移除它意味着在每次使用该引理的地方重新证明该引理。如果一个引理被用于两个分支，其证明会被复制；如果某个引理的证明中使用了另一个引理两次，则副本会倍增。下面是一组蕴含式，其中这种现象在每一层都发生。

对于$n \geq 0$，设$\Gamma_n$为包含$q_0$的多重集，对于$i = 1, \ldots, n$，这些公式
$$ a_i \vee b_i, \qquad q_{i-1} \to a_i \to q_i, \qquad q_{i-1} \to b_i \to q_i, $$
所有原子均不相同。序列$\Gamma_n \Rightarrow q_n$可导出：由$q_{i-1}$对$a_i \vee b_i$分情况讨论，两种情况都得到$q_i$。函数`Family`的推导$D_n$把每个$q_i$作为引理各证一次，并对它作割：
$$ \dfrac{L_1 \qquad \dfrac{L_2 \qquad \dfrac{\vdots}{\Gamma_n, q_1, q_2 \Rightarrow q_n}}{\Gamma_n, q_1 \Rightarrow q_n}\ \mathrm{Cut}}{\Gamma_n \Rightarrow q_n}\ \mathrm{Cut} $$
其中$L_i$借助$\mathrm{L}{\vee}$在$a_i \vee b_i$上导出$\Gamma_n, q_1, \ldots, q_{i-1} \Rightarrow q_i$，而在$a_i$分支中，$\mathrm{L}{\to}$在$q_{i-1} \to a_i \to q_i$和$a_i \to q_i$上，基于三个公理；$b_i$分支同理。右列的顶部是公理$\Gamma_n, q_1, \ldots, q_n \Rightarrow q_n$。

::: proposition prop:cutel-growth (消去切割的生长) {lean="none: the count of the rules that the algorithm makes needs the cut elimination algorithm, which is not yet in Lean"}
推导$D_n$有$n$次切分和$12n + 1$条规则。从它推出的无切分推导@alg:cutel-eliminate有$10 \cdot 2^n - 9$条规则。
:::

::: proof
每个引理$L_i$有$11$条规则：$\mathrm{L}{\vee}$以及$5$的两个分支。借助其割，每层有$12$条规则，顶层的公理产生$12n + 1$。

设$r_i$为算法对$D_n$中位于$q_{i-1}$的割之上的部分（即以$q_i$的割开头的部分）作无割消去后所得推导的大小。于是$r_{n+1} = 1$，而顶部公理的情形给出答案$r_1$。算法先消去上层的割，因此对$q_i$的割作用于$L_i$和大小为$r_{i+1}$的无割推导$R$。$R$的规则都不作用于$i$层或$q_i$的公式，所以对这些公式的逆反应和$q_i$的收缩只改变$R$的左侧而不改变其大小。现在$L_i$以$\mathrm{L}{\vee}$结尾，这是左规则（情况1），所以割进入两个分支，与$R$的两份逆反应副本相遇。在每个分支中，割两次经过$\mathrm{L}{\to}$，每次保留左前提的公理，并遇到公理$q_i \Rightarrow q_i$，后者变为$R$的收缩。每个分支给出$2 + 2 + r_{i+1}$条规则，再加上$\mathrm{L}{\vee}$，
$$ r_i = 2 r_{i+1} + 9. $$
所以$r_i + 9 = 2 (r_{i+1} + 9)$，且$r_1 + 9 = 2^n (r_{n+1} + 9) = 10 \cdot 2^n$。
:::

命令`seq -growth 10`为$n = 0, \ldots, 10$构建$D_n$，消去其中的割，并在$\Gamma_n \Rightarrow q_n$上运行@sec:cutel-g4ip的证明器：

```text
n  cuts  rules  cut-free  G4ip
0  0     1      1         1
1  1     13     11        9
2  2     25     31        27
3  3     37     71        75
4  4     49     151       195
5  5     61     311       483
6  6     73     631       1155
7  7     85     1271      2691
8  8     97     2551      6147
9  9     109    5111      13827
10 10    121    10231     30723
```

@fig:cutel-growth画出三列的数据。该命题说的是某一种算法的输出。它并未断言$\Gamma_n \Rightarrow q_n$的每个无割推导都很大，此处也不证明这一点。从$n = 3$起，G4ip 得到的推导更大，它与无割列之比随$n$增长（@exr:cutel-growth-g4ip），因为证明器不用引理，直接对析取进行拆分。$D_n$中的每个割都以原子为割公式，所以增长来自复制，而非主情形。割公式为复合公式时，以及在谓词逻辑中，增长可能大得多；@troelstra2000给出了相应的界。

::: figure fig:cutel-growth {fig=f7-cutel-growth width=0.8}
三个$\Gamma_n \Rightarrow q_n$的推导的大小（对数刻度），对应$n = 0, \ldots, 10$。三者是：带$n$个割的推导$D_n$（$12n + 1$条规则）、由@alg:cutel-eliminate从它得到的无割推导（$10 \cdot 2^n - 9$条规则），以及证明器 G4ip 找到的推导。数值为`seq -growth 10`打印的结果。
:::

::: check chk:cutel-hauptsatz
1. 在证明@lem:cutel-cut时，哪一个情况适用于左前提为公理$p \Rightarrow p$的割？它会变成什么？
2. $p \vee q$上的主割，其左前提以$\mathrm{R}{\vee}_2$结尾。哪条割替换了它？
3. 按@prop:cutel-growth，$n = 11$的无割推导的大小是多少？
:::
