---
title: 元理论
---

第 7 章的元理论对演算仍然成立，只需为常量和递归器各补一种情形，以及一个较难的定理——规范化，这里加以陈述。

::: theorem thm:cic-confluence (合流性) {lean="none: the proof of confluence for beta, delta and iota with eta on typed terms is long"}
1. 由β步、δ步和ι步组成的关系$\to$在所有项上合流。因此，在不含η的转换中，$A \equiv B$成立当且仅当$A$和$B$可归约到同一个项。
2. 加入η方程后，合流性对@thm:cic-sn的系统的类型化项成立，对未类型化项不成立 [@werner1994]。
:::

第 1 部分的想法是第 1 章中 Church 和 Rosser 证明里的并行归约。这些步不会重叠：β-归约式的首部是λ，δ-归约式的首部是定义，ι-归约式的首部是递归器，其主前提是构造函数。每个左式中的每个变量只出现一次。这样的系统按同样的方法合流。η方程在未类型化项上破坏了这一点。项$\lambda x{:}A.\,(\lambda y{:}B.\,y)\,x$通过λ下的一个β步得到$\lambda x{:}A.\,x$，通过η得到$\lambda y{:}B.\,y$。若$A$和$B$是不同的正常类型，则这两个结果没有公共归约形式。在类型化项中有$A \equiv B$，而 Werner 证明了类型化项在规范化之后合流。

第 1 部分给出Π-单射性：若在不含η的转换中$\Pi x{:}A.B \equiv \Pi x{:}A'.B'$，则两边都归约到一个Π型，所以$A \equiv A'$和$B \equiv B'$。它还表明$\mathrm{Sort}\,u \equiv \mathrm{Sort}\,v$只对$u = v$成立。代入引理、生成引理以及@lem:dept-pts-basic中对类型进行类型化的结论，对演算仍以相同的证明成立，其中$\equiv$表示β相等，并为常量规则增加一种情形。

::: theorem thm:cic-subject-reduction (主归约性) {lean="none: this library has only the case of a fragment with simple types and Nat, not the full calculus"}
如果$\mathcal{E}; \Gamma \vdash t : C$和$t \to t'$，那么$\mathcal{E}; \Gamma \vdash t' : C$。
:::

::: proof
我们对不含η的转换证明这一点，其中Π-单射性来自@thm:cic-confluence的第 1 部分。含η时，需要Π-单射性，而第 2 部分只对@thm:cic-sn的系统给出它。对推导进行归纳，当该步位于$t$的某个部分内部时，情形与@thm:dept-subject-reduction相同。归纳假设重新给该部分定型，该规则以相同的类型或与之转换相等的类型适用。还剩三种情形，该步在根部。

一个β步$(\lambda x{:}A.b)\,a \to_\beta b[x := a]$的情形与@thm:dept-subject-reduction相同。生成引理给出$\Gamma, x : A' \vdash b : B'$与$\Pi x{:}A'.B' \equiv \Pi x{:}A.B$，以及$\Gamma \vdash a : A$与$C \equiv B[x := a]$。Π-单射性给出$A \equiv A'$和$B \equiv B'$，代入引理给出$b[x := a] : B'[x := a]$，它转换等于$C$。

一个δ步$c \to_\delta d$，对应$\mathcal{E}$中的定义$c : A := d$。生成引理给出$C \equiv A$。环境是良构的，所以在$\mathcal{E}$中$c$之前有$d : A$，从而由弱化在$\mathcal{E}$和$\Gamma$中也有，再由转换得$d : C$。

一个 ι 步$T.\mathrm{rec}\,\vec{p}\,M\,\vec{f}\,\vec{\imath}\,(c_j\,\vec{q}\,\vec{a}) \to_\iota f_j\,\vec{a}\,\vec{h}$。由生成规则可知，各部分分别为类型$C \equiv M\,\vec{\imath}\,(c_j\,\vec{q}\,\vec{a})$。这是@thm:indt-recursor-type的情况，表明右边具有类型$M\,\vec{e}\,(c_j\,\vec{p}\,\vec{a})$，其中$\vec{e}$是$c_j$所给出的指标。大前提的类型给出$T\,\vec{q}\,\vec{e} \equiv T\,\vec{p}\,\vec{\imath}$，由@thm:cic-confluence的第 1 部分可知，两个参数彼此可转换，因此$\vec{q} \equiv \vec{p}$且$\vec{e} \equiv \vec{\imath}$，从而这两个类型可转换。
:::

::: proposition prop:cic-unique-type (类型唯一性)
如果$\mathcal{E}; \Gamma \vdash t : A$和$\mathcal{E}; \Gamma \vdash t : B$，那么$A \equiv B$。
:::

::: proof
对$t$作归纳，并利用生成规则。排序$\mathrm{Sort}\,u$的类型与$\mathrm{Sort}\,(u+1)$可转换；变量的类型是它在$\Gamma$中的类型；常量的类型是它在$\mathcal{E}$中的类型。对于$\Pi x{:}A_0.B_0$，两个类型都与排序$\mathrm{Sort}\,(\mathrm{imax}(u, v))$可转换，其中$u$和$v$分别是$A_0$和$B_0$的排序层级。由归纳假设，这两个排序可转换，因此由@thm:cic-confluence的第 1 部分知它们的层级相等。对于$\lambda x{:}A_0.b$，两个类型都与$\Pi x{:}A_0.B$可转换，其中$B$是$b$的类型；由归纳假设，这两个类型可转换。对于$f\,a$，$f$的两个类型都与 Π 类型可转换；由归纳假设，这两个 Π 类型彼此可转换。Π 单射性给出可转换的余域$B$和$B'$，进而得到$B[x := a] \equiv B'[x := a]$。
:::

::: lean prop:cic-unique-type
:::

下一个定理是最难的一个。构造演算的强正规化（@thm:dept-coc-sn）使用可归约候选，如第 6 章所述。到$\square$的递归器通过递归定义类型，因此候选也必须递归定义。Werner 在他的学位论文中对下面的系统做了这项工作。

::: theorem thm:cic-sn (强正规化（Werner 的结果）) {lean="none: the proof of strong normalization for the calculus with inductive types is long"}
取@def:dept-coc的构造演算，加入$*$中满足@def:cic-inductive的归纳类型，以及到$*$的递归器。对每个构造子不接收类型属于$\square$的参数的归纳类型，加入到$\square$的递归器。在 β、ι 和 η 转换下，每个有类型的项都强正规化于$\to$[@werner1994]。
:::

到$\square$的递归器就是强消去。该定理不涵盖本章的层级$\mathrm{Sort}\,u$、Coq 的理论或 Lean 的理论。对 Lean，它因@prop:cic-abel-coquand而失效。定义不增加内容：把每个常量替换成它的值，从最后一个声明倒推回第一个。这样每个 δ 步都消失，其他每一步至少变成一个步，并且连续 δ 步是有限的，因为每个定义只用它前面的常量。

::: theorem thm:cic-decidable (可判定的类型检查)
设$\mathcal{E}$是某系统的良构环境，该系统中每个有类型的项都强正规化，且这些项合流，如@thm:cic-sn和@thm:cic-confluence所述。那么，给定上下文$\Gamma$以及项$t$和$A$，可以判定是否$\mathcal{E}; \Gamma \vdash t : A$，也可以判定某个声明在$\mathcal{E}$中是否可接受。
:::

::: proof
@thm:dept-decidable第 3 部分的证明可以沿用。按自下而上的规则，推导出$t$的一个类型。排序、变量或常量都有其类型。对于 Π，推导出两部分的排序，取$\mathrm{imax}$。对于 λ，推导出体的类型。对于$f\,a$，把$f$的类型化约到 Π 类型$\Pi x{:}A'.B$，推导出$a$的类型，检验它与$A'$可转换，然后返回$B[x := a]$。每一步都是生成的情形，所以当$t$有类型时，找到的类型就存在；并且由@prop:cic-unique-type，除可转换外它是唯一的。算法只化约类型化项的类型，而这些类型本身也是有类型的，所以每次化约都会终止。对两个类型化项的可转换性检验，把它们都化约到正规形，再按 η 和绑定变量名比较；由合流性，这就判定了$\equiv$。于是，$\mathcal{E}; \Gamma \vdash t : A$成立当且仅当$A$有排序，且找到的类型与$A$可转换。

对声明而言，@def:cic-inductive中的条件 1、2、5 是类型检查和层级比较，条件 3、4 是语法上的检查，即检查构造子，由第 8 章的程序运行。
:::

::: lean thm:cic-decidable
:::

下一节的核不化约到完整正规形。它用弱头正规形并比较各部分，这样更快，而且对有类型的项给出相同结果。它的排序层级超出@thm:cic-sn，所以和@rem:dept-sn-hypothesis中一样，它的终止性依赖于强正规化假设。
