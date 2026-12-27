---
title: 练习
---

::: exercise exr:dept-replicate {level=1}
一个函数$\mathrm{replicate}$接受$n$和$a : \mathrm{Nat}$，返回一个长度为$n$且所有元素均为$a$的向量。写出它的Π型，并使用$\Pi\mathrm{E}$两次求出$\mathrm{replicate}\,(\mathrm{succ}\,\mathrm{zero})\,\mathrm{zero}$的类型。
:::

::: exercise exr:dept-arrow {level=1}
下列哪些 Π-型是箭头？将每个箭头写成 $A \to B$。

1. $\Pi n{:}\mathrm{Nat}.\,\mathrm{Vec}\,n$.
2. $\Pi n{:}\mathrm{Nat}.\,\mathrm{Nat}$.
3. $\Pi v{:}\mathrm{Vec}\,\mathrm{zero}.\,\mathrm{Vec}\,(\mathrm{succ}\,\mathrm{zero})$.
4. $\Pi A{:}\mathrm{Type}.\,A \to A$.
:::

::: exercise exr:dept-pair-projections {level=1}
设 $p = (\mathrm{succ}\,\mathrm{zero}, \mathrm{cons}\,\mathrm{zero}\,\mathrm{zero}\,\mathrm{nil}) : \Sigma n{:}\mathrm{Nat}.\,\mathrm{Vec}\,n$。求 $\mathrm{fst}\,p$ 和 $\mathrm{snd}\,p$ 的类型，并证明第二个与 $\mathrm{Vec}\,(\mathrm{succ}\,\mathrm{zero})$ 可约。
:::

::: exercise exr:dept-corner {level=1}
在情境$A : *$中，给出每一项的类型及其最小角落位置。

1. $\lambda F{:}* \to *.\,\lambda X{:}*.\,F\,(F\,X)$.
2. $\lambda P{:}A \to *.\,\lambda x{:}A.\,P\,x \to P\,x$.
3. $\lambda X{:}*.\,\lambda Y{:}*.\,\Pi Z{:}*.\,(X \to Y \to Z) \to Z$.
:::

::: exercise exr:dept-elim-from-proj {level=2}
将 η 规则 $p \equiv (\mathrm{fst}\,p, \mathrm{snd}\,p)$添加到强和中。证明$c[x := \mathrm{fst}\,p, y := \mathrm{snd}\,p]$于是具有类型$\Sigma\mathrm{E}$，并满足其计算规则。为何需要 η 规则？
:::

::: exercise exr:dept-place {level=2}
将系统 F、$F\omega$（带类型算子的系统 F）和逻辑框架 LF 放入 λ-立方体。对于每个系统，给出一个在该系统所在角落具有类型、在其下方的任何角落都没有类型的项。
:::

::: exercise exr:dept-conversion {level=2}
用@eq:dept-infer和@eq:dept-check的规则证明$\mathrm{cons}\,(\mathrm{succ}\,\mathrm{zero})\,\mathrm{zero}\,(\mathrm{cons}\,\mathrm{zero}\,\mathrm{zero}\,\mathrm{nil})$符合$\mathrm{Vec}\,((\lambda m.\,\mathrm{succ}\,m : \mathrm{Nat} \to \mathrm{Nat})\,(\mathrm{succ}\,\mathrm{zero}))$。两种类型在何种模式变化时写法出现差异？
:::

::: exercise exr:dept-exists-snd {level=2}
1. $\exists x{:}A.\,P\,x$的第二个投影的类型会是$P\,w$，它针对从证明$h$构造的、类型为$A$的项$w$；当$h$是$\langle n, q\rangle$时，该类型为$w = n$。用@prop:dept-exists证明：对$A = \mathrm{Nat}$，一般不存在这样的$w$。
2. 在 Lean 中，`fun h : ∃ n : Nat, n > 2 => match h with | ⟨n, _⟩ => n`被拒绝。消息强制执行了@sec:dept-sigma中的哪一条规则？
3. 证明在证明中使用见证值是被允许的：给出一个 Lean 证明，证明 `(∃ n : Nat, n > 2) → ∃ n : Nat, n > 1`。
:::

::: exercise exr:dept-leibniz {level=2}
证明莱布尼茨相等的对称性：给出一个$\Pi A{:}*.\,\Pi x\,y{:}A.\,\mathrm{Eq}\,A\,x\,y \to \mathrm{Eq}\,A\,y\,x$项，其中$\mathrm{Eq}$如@eq:dept-leibniz所示，并验证其类型。
:::

::: exercise exr:dept-nbe-hand {level=2}
手动对$(\lambda x\,y.\,x)\,y$运行@alg:dept-nbe，其中$y$为自由变量。给出值、读回（read back）所发起的调用，以及结果。为何必须重命名绑定变量？
:::

::: exercise exr:dept-compute {level=2}
在 Π 示例$\lambda n\,v.\,\mathrm{cons}\,n\,\mathrm{zero}\,v$对$\Pi n{:}\mathrm{Nat}.\,\mathrm{Vec}\,n \to \mathrm{Vec}\,(\mathrm{succ}\,n)$、Σ 示例$(\mathrm{one}, \mathrm{cons}\,\mathrm{zero}\,\mathrm{zero}\,\mathrm{nil})$对$\Sigma n{:}\mathrm{Nat}.\,\mathrm{Vec}\,n$上，分别运行`examples/F7/dept`的命令`dept -check`。统计每种模式的行数。在 Σ 示例的转换过程中，类型在哪一步、依据哪条规则在比较之前发生了变化？
:::

::: exercise exr:dept-sr-sigma {level=3}
将主体归约定理（@thm:dept-subject-reduction）推广到检查器系统中的强和投影规则。陈述你所使用的 Σ 的生成与单射情形。
:::

::: exercise exr:dept-decidable-go {level=3}
证明：对两个有类型项的类型$A$和$B$的值，`conv`回答“是”当且仅当$A \equiv B$，其余情况回答“否”。然后给出一个有正规型的无类型项，使`Normalize`在该正规型上不停机，并指出证明中失效的步骤。
:::

::: exercise exr:dept-bidir-annotate {level=3}
在检查器系统中，设$\Gamma \vdash t : A$，其中$t$不是规范的。给每个应用的 λ 和每个投影的对标注其类型，并删去所有 λ 的定义域。证明结果能针对$A$通过检查。
:::

::: exercise exr:dept-fomega {level=3}
将@prop:dept-system-f推广到$F\omega$：将其种类、类型和项翻译到$\lambda\omega$，并证明类型保持。
:::

::: exercise exr:dept-coquand1988 {level=4 source=coquand1988}
本内容参考 Coquand 和 Huet。在$\lambda C$中工作，并使用@thm:dept-coc-sn。

1. 证明没有闭正规项具有类型$\bot = \Pi C{:}*.\,C$，并由此得出$\lambda C$是一致的。
2. 求所有类型为$\Pi X{:}*.\,X \to X$且处于正常形式的闭合项。
:::

::: exercise exr:dept-barendregt1992 {level=4 source=barendregt1992}
参考 Barendregt。定义从$\lambda P$到$\lambda{\to}$的映射$|\cdot|$，它删去类型对项的依赖。种类为$P$的变量变成类型变量，$|P\,t| = |P|$、$|\lambda x{:}A.B| = |B|$用于族，$|\Pi x{:}A.B| = |A| \to |B|$用于 Π，在项上则是$|\lambda x{:}A.t| = \lambda x{:}|A|.\,|t|$和$|t\,u| = |t|\,|u|$。

1. 证明两个类型 $A$ 和 $B$ 的 $A \equiv B$ 得到 $|A| = |B|$。
2. 设$\Gamma \vdash t : A$，其中$A$是类型。证明$|\Gamma| \vdash |t| : |A|$，其中$|\Gamma|$保留项变量而擦除其类型。
3. 证明：对项的重写基（redex）作一个 β-步，映射后也是一个 β-步；并给出一个映射后为零步（不动）的 β-步。
:::

::: exercise exr:dept-lean-sigma {level=2 lean=true}
设 `p : (n : Nat) × Fin (n + 1)`为 `⟨3, 2⟩`。在 Lean 中通过 `rfl`证明 `p.fst = 3`和 `p.snd = 2`。为何第二个语句是良定义的？数字 `2`的类型是什么？
:::

::: lean exr:dept-lean-sigma
:::
