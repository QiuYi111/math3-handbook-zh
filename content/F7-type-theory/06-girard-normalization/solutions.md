---
title: 答案与解法
---

## 自我检查

::: answer chk:girsn-candidates
1. $(\lambda x.x)\,y$在$\mathrm{N}_0$中：它的化简以$(\lambda x.x)\,y$或$y$结束。$(\lambda x.x)\,(\lambda y.y)$不是，因为它化简为抽象$\lambda y.y$。
2. 项$x\,y$是中性且正规的，因此它没有归约结果，CR3 把它放入每个候选。
3. CR2 不成立：$(\lambda x.x)\,(\lambda y.y)$是中性项且属于 SN，而它的归约结果$\lambda y.y$不是中性项。
:::

::: answer chk:girsn-interpretation
1. 不对。这个集合包含$\mathrm{SN} \to \mathrm{SN}$和$\lambda x.x\,x \in \mathrm{SN}$，而$(\lambda x.x\,x)\,(\lambda x.x\,x)$是$\Omega$，不在 SN 中。
2. $[\![\forall Y.X]\!]\rho[X \mapsto R] = \bigcap_{S \in \mathcal{C}} R = R$，因为$Y$在$X$中不是自由变量。所以$[\![\forall X.\forall Y.X]\!]\rho = \bigcap_{R \in \mathcal{C}} R = \mathrm{N}_0$由@prop:girsn-forall成立。
3. 由@prop:girsn-substitution的第 1 部分：两个赋值在空集$\operatorname{FTV}(A)$上一致。
:::

## 解答

::: solution exr:girsn-sets
1. 不是候选。CR3 在$(\lambda x.x)\,y$处失败：如`ExampleUniverse`所示，该点中性，且集合中包含它在$y$处的唯一约化结果。
2. 不是候选。CR2 在$(\lambda x.x)\,(\lambda y.y)$处失败，其约化结果为$\lambda y.y$。
3. 是候选。CR1 依定义成立；CR2 成立，因为一个项和它的约化结果具有相同的范式。对 CR3，设$M$是中性的，且它的所有约化结果都在集合中。则$M \in \mathrm{SN}$。若$M$是正规的，其范式就是$M$，而它是中性的；否则它的范式是某个约化结果的范式，且该范式不是$\lambda x.\lambda y.y$。
4. 不是候选。CR3 在$(\lambda z.z)^4\,x$处失败：该点是把$\lambda z.z$的四个副本依次应用于$x$，记作$(\lambda z.z)\,((\lambda z.z)\,(\cdots\,x))$。它是中性的，且$\nu = 4$；它的每个约化结果都只剩三个副本，且有$\nu = 3$。
:::

::: solution exr:girsn-universe
$(\lambda x.x\,x)\,(\lambda y.y)$的论域是这个项、$(\lambda y.y)\,(\lambda y.y)$和$\lambda y.y$，它们都不在$\mathrm{N}_0$中：这个抽象不是中性的，而这两个应用项都约化到它。$(\lambda x.\lambda y.y)\,((\lambda z.z)\,w)$的论域是这个项、$(\lambda x.\lambda y.y)\,w$和$\lambda y.y$，同样地，它们都不在$\mathrm{N}_0$中。在$x\,((\lambda y.y)\,z)$的论域中，给定项和$x\,z$都在$\mathrm{N}_0$中：它们是中性的，且每个约化结果的头部变量都是$x$。
:::

::: solution exr:girsn-arrow-example
设$N \in \mathrm{N}_0$。项$(\lambda x.x\,x)\,N$是中性的，所以要对$\mathrm{N}_0$用 CR3，只需其约化结果都属于$\mathrm{N}_0$；我们对$\nu(N)$作归纳。这些约化结果是带$N \to_\beta N'$的$(\lambda x.x\,x)\,N'$，由归纳假设它属于$\mathrm{N}_0$，以及$N\,N$。项$N\,N$属于 SN：$N\,N$的任何约化都不会在根处形成可约式，因为$N$永不约化为抽象，所以它由$N$的两个副本各自的约化组成。同理，它永不以抽象结束。因此$N\,N \in \mathrm{N}_0$。对于第二部分，$\lambda x.x\,x \in \mathrm{SN}$和$(\lambda x.x\,x)\,(\lambda x.x\,x) = \Omega \notin \mathrm{SN}$。
:::

::: solution exr:girsn-church-steps
设$z : B$，且$M = (\Lambda X.\lambda x{:}X.x)\,[B]\,((\Lambda Y.\lambda y{:}Y.y)\,[B]\,z)$的类型为$B$。约化先收缩第一个$\beta\forall$可约式，再收缩第二个，最后收缩$\beta$可约式$(\lambda x{:}B.x)\,((\lambda y{:}B.y)\,z)$，由此得到$(\lambda y{:}B.y)\,z$。这四个项抹去类型后分别是$(\lambda x.x)\,((\lambda y.y)\,z)$，其中两个相同，以及$(\lambda y.y)\,z$：一步。两个$\beta\forall$步把$\Lambda$从$2$降到$1$，再降到$0$，而$\beta$步使它保持为$0$。
:::

::: solution exr:girsn-k
设$R$和$S$是候选。对$N \in R$，项$\lambda y.N$属于$S \to R$，由@lem:girsn-abstraction得，因为对每个$P \in S$，$N[y := P] = N \in R$，其中经重命名后$y$在$N$中不是自由变量。于是再由该引理，$x[x := N] = N$给出$\lambda x.\lambda y.x \in R \to (S \to R)$。这对所有$R$和$S$都成立，所以该词项同时属于两个集合的交。对$\lambda x.\lambda y.y$，取$R = \mathrm{N}_0$、$S = \mathrm{SN}$、$N = x \in \mathrm{N}_0$和$P = \lambda z.z \in \mathrm{SN}$。项$(\lambda x.\lambda y.y)\,x\,(\lambda z.z)$约化为抽象$\lambda z.z$，所以它不在$\mathrm{N}_0$中。
:::

::: solution exr:girsn-neutral
中性项是$x$$x\,(\lambda y.y)$$(\lambda x.\lambda y.y)\,z$和$(\lambda x.x\,x)\,y$：一个变量和三个应用。项$\lambda x.x$和$\lambda x.(\lambda y.y)\,x$是抽象。项的空归约以该项本身为终点，因此没有抽象在$\mathrm{N}_0$中。项$x$和$x\,(\lambda y.y)$是正规的且不是抽象，因此它们属于$\mathrm{N}_0$。项$(\lambda x.x\,x)\,y$有唯一归约结果$y\,y$，它是正规的，因此它属于$\mathrm{N}_0$。项$(\lambda x.\lambda y.y)\,z$是中性项，但它归约到抽象$\lambda y.y$，因此它不在$\mathrm{N}_0$中。
:::

::: solution exr:girsn-cr-graph
记$I$表示$\lambda z.z$，也表示$\lambda u.u$，两者只差约束变量的名称，因此$M = (\lambda x.x\,y)\,(I\,(I\,w))$。图中有六个项。项$M$有两个约化结果：$I\,(I\,w)\,y$来自外层可约式，以及$(\lambda x.x\,y)\,(I\,w)$，来自$I\,(I\,w)$的任一个可约式。$I\,(I\,w)\,y$的两个可约式都得到$I\,w\,y$。项$(\lambda x.x\,y)\,(I\,w)$的约化结果是$I\,w\,y$和$(\lambda x.x\,y)\,w$。$I\,w\,y$和$(\lambda x.x\,y)\,w$各有唯一约化结果$w\,y$，且它是正规的。于是$\nu(w\,y) = 0$，它上方的两个项有$\nu = 1$，$M$的两个约化结果有$\nu = 2$，并且$\nu(M) = 3$。六个项都是应用，所以它们都是中性的。设$R$为候选。CR3 把$w\,y$放入$R$，因为它没有约化结果。接着$I\,w\,y$和$(\lambda x.x\,y)\,w$的所有约化结果都在$R$中，所以 CR3 把它们放入。然后 CR3 放入$M$的两个约化结果，最后放入$M$。这个顺序是按$\nu$递增的顺序。
:::

::: solution exr:girsn-tait-agree
对$A$作归纳。对原子情形，$[\![X]\!]\rho = \mathrm{SN} = \mathrm{Red}_X$。对$A \to B$，两边都是这样的$M$组成的集合：对$A$中每个$N$，$M N$都在$B$的集合中。归纳假设使$A$和$B$的集合相等。于是由@prop:stlc-reducible-sn的$A \to B$情形得@prop:girsn-arrow，@lem:stlc-abstraction是@lem:girsn-abstraction，而@thm:girsn-adequacy就是在$\forall$的情形之外，对这个$\rho$而言的@thm:stlc-tait。
:::

::: solution exr:girsn-reach
1. CR1 依定义成立。对 CR2：$M$有约化结果$M'$，把一步$M \to_\beta M'$加在前面，就是$M$的约化。对 CR3：设$M$是中性的，且它的所有约化结果都在$R_E$中。则$M \in \mathrm{SN}$。空约化以$M$结束，它不是抽象，所以不在$E$中；$M$的任何其他约化都从某个约化结果继续，所以不会以$E$结束。
2. 对$E$，所有抽象组成的集合就是$\mathrm{N}_0$的定义。对$E$为空的情形，该条件对每个项都成立。
3. $E = \{\lambda a.a\}$和$E' = \{\lambda a.\lambda b.b\}$。项$\lambda a.\lambda b.b$属于$R_E$而不属于$R_{E'}$，项$\lambda a.a$属于$R_{E'}$而不属于$R_E$。
:::

::: solution exr:girsn-nu
设$I = \lambda y.y$和$M = (\lambda x.x\,x)\,(I\,z)$。约化$M \to (I\,z)\,(I\,z) \to z\,(I\,z) \to z\,z$有三步。没有更长的约化：另一个第一步得到$(\lambda x.x\,x)\,z$，接着得到$z\,z$，而从$(I\,z)\,(I\,z)$起每步消去两个可约式中的一个。所以$\nu(M) = 3$，并且`girsn -nu`给出有$6$个项的$\nu = 3$。对$\overline{2}\,\overline{0} = (\lambda f.\lambda x.f\,(f\,x))\,(\lambda f.\lambda x.x)$，最长约化是
$$ \overline{2}\,\overline{0} \to \lambda x.\overline{0}\,(\overline{0}\,x) \to \lambda x.\overline{0}\,(\lambda x'.x') \to \lambda x.\lambda x'.x', $$
（三步完成）常规序先收缩外层$\overline{0}\,(\cdots)$，从而舍弃内层可约式，需要两步。`girsn -nu`给出$\nu = 3$，共$4$个项。
:::

::: solution exr:girsn-ack-steps
`girsn -ack 3,4`给出$A(3, 4) = 125$，需$15765$步；`girsn -ack 4,0`给出$A(4, 0) = 13$，需$195$步。沿$m = 3$这一行，步数与数值之比约为$7.4$、$14.7$、$30.4$、$62.2$和$126.1$。所以它增长得和数值差不多快，而步数增长约为数值的平方。$A(4, 1) = A(3, 13) = 2^{16} - 3 = 65533$。因此按这个比例，符号数超过$10^5$的项需要超过$10^9$步，因为单是$65533$的数词就已有超过$1.3 \cdot 10^5$个符号。
:::

::: solution exr:girsn-ack-stlc
在$G = \lambda f.\lambda n.n\,f\,(f\,\overline{1})$中，取$f : N_A \to N_A$，项$n$被应用于$f$和$f\,\overline{1} : N_A$，所以$n : (N_A \to N_A) \to N_A \to N_A = N_{N_A}$，并且$G : (N_A \to N_A) \to N_{N_A} \to N_A$。对类型$B \to B$取$B = N_A \to N_A$，我们就需要$N_{N_A} = N_A$。类型$N_{N_A}$以$N_A$为真部分，所以两种类型不同。在$\mathrm{ack}$中，两个实例用到了非直谓性。在$m\,[\mathrm{Nat} \to \mathrm{Nat}]$和$n\,[\mathrm{Nat}]$中，$\mathrm{Nat} = \forall X.(X \to X) \to X \to X$的量词由一个包含$\mathrm{Nat}$的类型实例化。阻止上述简单类型化的正是实例$n\,[\mathrm{Nat}]$，因为它使$n$的类型等于结果的类型。
:::

::: solution exr:girsn-lean-cr2
在@sec:girsn-lean的命名空间`Girsn`内：

```lean
variable (App : T → T → T)

def Arrow (R S : T → Prop) : T → Prop :=
  fun m => ∀ n, R n → S (App m n)

theorem arrow_cr2 (hApp : ∀ m m' n, Step m m' → Step (App m n) (App m' n))
    (R S : T → Prop) (hS : Candidate Step Neutral S) :
    ∀ m m', Arrow App R S m → Step m m' → Arrow App R S m' :=
  fun m m' h hs n hn => hS.cr2 _ _ (h n hn) (hApp m m' n hs)
```

证明就是@prop:girsn-arrow的 CR2 情形：对`R`中的`n`，`App m n`属于`S`，并且它走到`App m' n`。用 Lean 4.36.0 可以成功检查该文件，且`#print axioms Girsn.arrow_cr2`报告无公理。CR1 需要`R`中有一个变量；CR3 需要对$\nu$作归纳，这需要`App m n`的约化结果，因而需要给`T`更多结构。
:::

::: solution exr:girsn-closed
1. CR1 依定义成立。闭项的约化结果仍是闭项，因为约化不增加自由变量；属于 SN 的项的约化结果仍属于 SN，所以 CR2 成立。变量$x$是中性项，没有约化结果，所以它的所有约化结果都在$S_c$中，但$x$不是闭项。所以 CR3 在$x$处失败。
2. CR1 和 CR2 对空集成立，因为它们都是关于集合中元素的陈述。如第 1 部分，CR3 在$x$处失败。$\emptyset \to \mathrm{SN}$的条件要求每个$N \in \emptyset$都满足某性质，所以每个项都属于$\emptyset \to \mathrm{SN}$，其中包括$\Omega$，而它不在 SN 中。
3. 证明@prop:girsn-arrow时，将变量$x$代入$R$得到$M\,x \in S$。证明@thm:girsn-girard时，将变量$x_i$代入$[\![A_i]\!]\rho$，以应用@thm:girsn-adequacy和$N_i = x_i$。这两步都通过@def:girsn-candidate后的注记使用了CR3。
:::

::: solution exr:girsn-adequacy-trace
设$\Gamma = f : X \to X, x : X$。该推导有七个不同的判断：$\Gamma \vdash f : X \to X$用两次，$\Gamma \vdash x : X$由变量规则得出，$\Gamma \vdash f\,x : X$和$\Gamma \vdash f\,(f\,x) : X$由${\to}\mathrm{E}$得出，$f : X \to X \vdash \lambda x.f\,(f\,x) : X \to X$和$\vdash \lambda f.\lambda x.f\,(f\,x) : (X \to X) \to X \to X$由${\to}\mathrm{I}$得出，$\vdash \lambda f.\lambda x.f\,(f\,x) : \mathrm{Nat}$由${\forall}\mathrm{I}$得出，因为上下文为空。设$R$为一个候选集，并设$\rho X = R$。取$F \in R \to R$和$N \in R$，其中$x$在$F$中不是自由变量。变量规则的三种情况再次给出$F$、$N$和$F$。第一种情况${\to}\mathrm{E}$推出$F\,N \in R$，第二种情况推出$F\,(F\,N) \in R$。这对每个$N \in R$都成立，所以第一种情况${\to}\mathrm{I}$由@lem:girsn-abstraction推出$\lambda x.F\,(F\,x) \in R \to R$。这对每个$F \in R \to R$都成立，所以第二种情况${\to}\mathrm{I}$再次由该引理推出$\lambda f.\lambda x.f\,(f\,x) \in (R \to R) \to R \to R$。情况${\forall}\mathrm{I}$取遍所有候选集$R$，并把该项放入$\bigcap_{R \in \mathcal{C}} (R \to R) \to R \to R = [\![\mathrm{Nat}]\!]\rho$，即@fig:girsn-interpretation根部的集合。
:::

::: solution exr:girsn-predicative
设$d(A)$为符号$\forall$在$A$中出现的次数。若$C$不含$\forall$，则$d(A[X := C]) = d(A) < d(\forall X.A)$，因此对$d(A)$的递归、以及其中对$A$的递归都是良基的。按同样的顺序归纳可知，每个集合$\mathrm{Red}_A$都是候选集。SN 是候选集（@prop:girsn-sn-candidate）；箭头集由@prop:girsn-arrow得出；该族非空（取$C = X$），所以交集由@prop:girsn-forall的第1部分得出。设一个代换$\theta$：它为每个类型变量指定一个不含$\forall$的类型。我们对$x_1 : A_1, \dots, x_n : A_n \vdash M : B$在系统F$_0$中的推导做归纳，证明：对每个这样的$\theta$和所有$N_i \in \mathrm{Red}_{A_i\theta}$，都有$|M|[\vec{x} := \vec{N}] \in \mathrm{Red}_{B\theta}$。变量、情况${\to}\mathrm{I}$（含@lem:girsn-abstraction）和情况${\to}\mathrm{E}$与@thm:girsn-adequacy中的相同。对于类型$\forall X.A$，把$X$重命名，使它不出现在任何$\theta Y$中，其中$Y \ne X$；并令$\theta_X$为$\theta$，而$X$保持不变；于是有$(\forall X.A)\theta = \forall X.A\theta_X$。在情况${\forall}\mathrm{I}$中，$B = \forall X.A$，其中$X$在$A_i$中不是自由变量。对每个不含$\forall$的$C$，使用$\theta[X \mapsto C]$处的归纳假设；它不改变$A_i\theta$，由此得到该项属于$\mathrm{Red}_{(A\theta_X)[X := C]}$，所以它属于交集$\mathrm{Red}_{\forall X.A\theta_X}$。在情况${\forall}\mathrm{E}$中，$B = A[X := C]$，其中$C$不以$\forall$中的变量为自由变量；由于$C\theta$不含$\forall$，归纳假设使该项属于$\mathrm{Red}_{\forall X.A\theta_X} \subseteq \mathrm{Red}_{(A\theta_X)[X := C\theta]} = \mathrm{Red}_{B\theta}$。取$\theta$为恒等代换，并取$N_i = x_i$；由 CR3，它属于每个候选集。于是$|M| \in \mathrm{Red}_B \subseteq \mathrm{SN}$，再由@lem:girsn-erasure得到$M \in \mathrm{SN}$。$\forall$条款中的交集，取遍以不含$\forall$的类型为索引的族，而该族中的每个集合都在$\forall X.A$的集合之前定义；它并不取遍所有候选集。因此每个$\mathrm{Red}_A$都按 Tait 方法定义，所用集合都在它之前。
:::

::: solution exr:girsn-monotone
1. 对$A$作归纳，对所有满足$\rho$$\rho'$的数对，陈述同时成立。若$A = X$，则该出现是正的，且$\rho X \subseteq \rho' X$。若$A = Y \ne X$，则两边都是$\rho Y$。设$A = B \to C$，其中$X$没有负自由出现。则$B$没有正出现，$C$没有负出现，所以归纳假设给出$[\![B]\!]\rho' \subseteq [\![B]\!]\rho$和$[\![C]\!]\rho \subseteq [\![C]\!]\rho'$。设$M \in [\![B \to C]\!]\rho$和$N \in [\![B]\!]\rho'$。则$N \in [\![B]\!]\rho$，所以$M\,N \in [\![C]\!]\rho \subseteq [\![C]\!]\rho'$。因此$M \in [\![B \to C]\!]\rho'$。设$A = \forall Y.B$，并把$Y$重命名，使其不同于$X$。对每个候选集$R$，赋值$\rho[Y \mapsto R]$和$\rho'[Y \mapsto R]$除在$X$处外都相同，归纳假设给出$[\![B]\!]\rho[Y \mapsto R] \subseteq [\![B]\!]\rho'[Y \mapsto R]$。对所有$R$取交集，仍保持包含关系。没有正出现的情况相同，只是包含方向相反；此时$A = X$不可能出现，因为$X$在$X$中是正的。
2. 在$(X \to Y) \to Y$中，$X$在$X \to Y$中的出现是负的，所以在整个类型中是正的。它在$\forall Y$下保持为正，因此适用第1部分。
3. 由@exr:girsn-arrow-example，项$\lambda x.x\,x$在$\mathrm{N}_0 \to \mathrm{N}_0$中，不在$\mathrm{SN} \to \mathrm{SN}$中。项$\lambda x.\lambda y.y$在$\mathrm{SN} \to \mathrm{SN}$中：因为$N \in \mathrm{SN}$，对$(\lambda x.\lambda y.y)\,N$的归约先归约$N$若干步，然后可能收缩头部归约，得到正规项$\lambda y.y$，所以归约是有限的。它不在$\mathrm{N}_0 \to \mathrm{N}_0$中，因为$x \in \mathrm{N}_0$，而$(\lambda x.\lambda y.y)\,x$归约为抽象项$\lambda y.y$。这里$X$在$X \to X$中既有正出现，也有负出现。
:::

::: solution exr:girsn-gallier1990
SN 包含所有满足$N_i \in \mathrm{SN}$的$x\,N_1 \cdots N_k$，因为它的归约都是$N_i$的归约。对第三个条件：$(\lambda x.P)\,N\,\vec{N}$的归约要么在某处收缩头部归约，并从$P[x := N]\,\vec{N}$的一个归约项继续；要么只归约$P$、$N$和$N_i$，而它们都在 SN 中。所以不可能有无限归约。对饱和集上的箭头$S \to T$：变量$x$在$S$中，所以由$M \in S \to T$得到$M\,x \in T \subseteq \mathrm{SN}$和$M \in \mathrm{SN}$。项$x\,\vec{N}$作用于$P \in S \subseteq \mathrm{SN}$得到$x\,\vec{N}\,P \in T$。若$P[x := N]\,\vec{N} \in S \to T$，则对$Q \in S$，项$P[x := N]\,\vec{N}\,Q$在$T$中，所以$(\lambda x.P)\,N\,\vec{N}\,Q \in T$。每个条件都传递到非空交集。对@lem:girsn-abstraction，若对所有$N \in S$都有$P[x := N] \in T$，则由第三个条件（取$k = 0$，因为$N \in \mathrm{SN}$）得$(\lambda x.P)\,N \in T$。用这三个事实代替@prop:girsn-arrow、@prop:girsn-forall和@lem:girsn-abstraction，并用饱和集的集合代替$\mathcal{C}$，@thm:girsn-adequacy和@thm:girsn-girard原样成立。每个候选集$R$都是饱和的。项$x\,\vec{N}$是中性的，它的归约项也同形，所以由 CR3 和对$\sum \nu(N_i)$的归纳，它在$R$中。对满足$P[x := N]\,\vec{N} \in R$和$N \in \mathrm{SN}$的$(\lambda x.P)\,N\,\vec{N}$，用 CR3 和对$\nu(P[x := N]\,\vec{N}) + \nu(N)$的归纳。头部一步得到$R$中的项；其他每一步得到同形的项，由 CR2，其头部归约项在$R$中，且测度更小。逆命题不成立：包含$\lambda a.(\lambda b.b)\,a$的最小饱和集不包含它的归约项$\lambda a.a$，所以它不是候选集。
:::
