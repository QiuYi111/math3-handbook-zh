---
title: 参数性
---

类型为$\forall X.X \to X$的项接收一个类型$B$和一个类型为$B$的元素，并且必须返回一个类型为$B$的元素。它对$B$一无所知：系统 F 没有"如果$X$是$\mathrm{Bool}$"这种判断。因此，它能返回的只有它的参数。雷诺兹把这个想法变成了一个定理。一个多态类型的项在两个类型上使用时，会把相关的参数映射到相关的结果，这适用于两个类型之间的每一种关系。

## 类型之间的关系

本节中，闭类型不含自由类型变量，所有项都是闭项，并且都有类型。对于闭类型$B$和$C$，关系$R : B \leftrightarrow C$是一个由对$(b, c)$组成的集合，其中$\vdash b : B$且$\vdash c : C$；它在转换下封闭：如果$(b, c) \in R$、$b =_\beta b'$和$c =_\beta c'$，且$\vdash b' : B$和$\vdash c' : C$，那么$(b', c') \in R$。

::: definition def:sysf-relation (关系解释)
环境$\rho$为有限集合$\operatorname{dom}(\rho)$中的每个类型变量$X$指定两个闭类型$\rho_1 X$和$\rho_2 X$，以及一个关系$\rho X : \rho_1 X \leftrightarrow \rho_2 X$。对于类型$A$，若$\operatorname{FTV}(A) \subseteq \operatorname{dom}(\rho)$，令$\rho_1 A$和$\rho_2 A$为$A$，其中每个自由$X$分别替换为$\rho_1 X$和$\rho_2 X$。关系$[\![A]\!]\rho : \rho_1 A \leftrightarrow \rho_2 A$按$A$递归定义：
1. $[\![X]\!]\rho = \rho X$;
2. $(f, g) \in [\![A \to B]\!]\rho$若 $(f\,a, g\,b) \in [\![B]\!]\rho$ 对所有 $(a, b) \in [\![A]\!]\rho$；
3. $(f, g) \in [\![\forall X.A]\!]\rho$成立，当且仅当$(f\,[B], g\,[C]) \in [\![A]\!]\rho[X \mapsto R]$对所有闭类型$B$、$C$和所有关系$R : B \leftrightarrow C$都成立。

这里$\rho[X \mapsto R]$是$\rho$，其中$X$被映射到$B$、$C$和$R$。对于闭类型$A$，我们用$[\![A]\!]$表示$[\![A]\!]\rho$，其中$\rho$任取。
:::

::: lean def:sysf-relation
:::

第 3 条说明：相关的多态项在任意两个类型上都会得到相关的实例，只要这两个类型之间有一个关系。@fig:sysf-relation给出了类型$X \to X$的第 2 条。

::: figure fig:sysf-relation {fig=f7-sysf-relation width=1.0}
$X \to X$的关系。左：关系$R : \mathrm{Nat} \leftrightarrow \mathrm{Bool}$，数词画成线，直到$\overline{4}$：当$n$为偶数时，$\overline{n}$与$\mathrm{true}$相关；当$n$为奇数时与$\mathrm{false}$相关。右：对$(\mathrm{succ}, \mathrm{not})$属于$[\![X \to X]\!]\rho$，其中$\rho X = R$。两条虚线是相关对$(\overline{1}, \mathrm{false})$和$(\overline{2}, \mathrm{true})$的结果。
:::

第 3 条对所有关系进行量化，其中包括$[\![\forall X.A]\!]\rho$本身。这是非直谓的，但并不循环：定义是按类型递归进行的，关系$R$只在更小的类型$A$上使用。

::: lemma lem:sysf-relation (解释的性质)
1. 每个$[\![A]\!]\rho$都是一个关系$\rho_1 A \leftrightarrow \rho_2 A$：它在转换下封闭。
2. 如果$X$在$A$中不是自由的，则$[\![A]\!]\rho[X \mapsto R] = [\![A]\!]\rho$。
3. $[\![A[X := B]]\!]\rho = [\![A]\!]\rho[X \mapsto [\![B]\!]\rho]$，其中$X$被映射到$\rho_1 B$、$\rho_2 B$和$[\![B]\!]\rho$。
:::

::: proof
每一部分均通过关于$A$的归纳法证明。
1. 对于$X$，这说明成立，因为$\rho X$是一个关系。如果$(f, g) \in [\![A \to B]\!]\rho$和$f =_\beta f'$，其中$g =_\beta g'$，那么$f'\,a =_\beta f\,a$和$g'\,b =_\beta g\,b$，因此对$B$的归纳假设给出$(f'\,a, g'\,b) \in [\![B]\!]\rho$。$\forall$的情形相同，只需将$f'\,[B] =_\beta f\,[B]$。
2. 一个类型的关系只取决于其自由变量在$\rho$中的取值。
3. 对于$A = X$，两边都是$[\![B]\!]\rho$；对于另一个变量，两边都是它的值。$\to$的情形由归纳假设推出。对于$A = \forall Y.D$，重命名$Y$，使得$Y \ne X$、$Y \notin \operatorname{dom}(\rho)$和$Y \notin \operatorname{FTV}(B)$。于是$A[X := B] = \forall Y.D[X := B]$，并且对每个$R$，归纳假设给出$[\![D[X := B]]\!]\rho[Y \mapsto R] = [\![D]\!]\rho[Y \mapsto R][X \mapsto [\![B]\!]\rho[Y \mapsto R]]$。由第 2 部分，$[\![B]\!]\rho[Y \mapsto R] = [\![B]\!]\rho$；因为$X \ne Y$，两次更新可交换。
:::

::: lean lem:sysf-relation
:::

## 抽象定理

对于项$M$，若$\operatorname{FTV}(M) \subseteq \operatorname{dom}(\rho)$，令$\rho_1 M$和$\rho_2 M$为$M$，其中每个自由$X$在其类型中都分别替换为$\rho_1 X$和$\rho_2 X$。

::: theorem thm:sysf-abstraction (抽象定理) {lean="none: the proof by induction on the typing, with closed substitutions of types and terms, is long"}
设$x_1 : C_1, \dots, x_k : C_k \vdash M : A$，再设$\rho$为一个环境，其定义域包含$M$、$A$和$C_i$的自由类型变量，并且对每个$i$都有$(a_i, b_i) \in [\![C_i]\!]\rho$。用$\vec{x} := \vec{a}$表示把每个$a_i$替换为$x_i$ 的替换，并设$M_1 = (\rho_1 M)[\vec{x} := \vec{a}]$和$M_2 = (\rho_2 M)[\vec{x} := \vec{b}]$。则$(M_1, M_2) \in [\![A]\!]\rho$。特别地，每个闭类型$A$的闭项$M$都有$(M, M) \in [\![A]\!]$。
:::

::: proof
对推导进行归纳：对所有$\rho$、$\vec{a}$和$\vec{b}$同时成立。对于子项$P$，$P_1$和$P_2$定义为$M_1$和$M_2$。

如果$M$是$x_i$，那么$(M_1, M_2) = (a_i, b_i)$，根据假设它在$[\![C_i]\!]\rho$中。如果$M = P\,N$，其中$P : B \to A$并且$N : B$，归纳假设给出$(P_1, P_2) \in [\![B \to A]\!]\rho$和$(N_1, N_2) \in [\![B]\!]\rho$，第 2 条给出$(P_1 N_1, P_2 N_2) \in [\![A]\!]\rho$。

如果$M = \lambda y{:}B.P$，其中$A = B \to D$，令$(a, b) \in [\![B]\!]\rho$。则$M_1\,a \to_\beta (\rho_1 P)[\vec{x} := \vec{a}, y := a]$；对$M_2\,b$也一样，只是$\vec{b}$和$b$。对$P$使用归纳假设，把对$(a, b)$用于$y$，可将这两个项放入$[\![D]\!]\rho$；由@lem:sysf-relation的第 1 部分，$(M_1\,a, M_2\,b)$也在其中。

如果$M = \Lambda X.P$，其中$A = \forall X.D$，且$X$在$C_i$中不自由，则重命名$X$，使得$X \notin \operatorname{dom}(\rho)$。设$B$和$C$为闭类型，$R : B \leftrightarrow C$，并设$\rho' = \rho[X \mapsto R]$。那么 $M_1\,[B] \to_\beta (\rho'_1 P)[\vec{x} := \vec{a}]$，因为这些$a_i$是闭项；$M_2\,[C]$也一样。由@lem:sysf-relation的第 2 部分，$(a_i, b_i) \in [\![C_i]\!]\rho'$，因为$X$在$C_i$中不自由。因此，用 $\rho'$ 的归纳假设和第 1 部分可得 $(M_1\,[B], M_2\,[C]) \in [\![D]\!]\rho'$。这对所有$B$、$C$和$R$都成立，所以$(M_1, M_2) \in [\![\forall X.D]\!]\rho$。

如果$M = P\,[B]$，其中$P : \forall X.D$和$A = D[X := B]$，归纳假设给出$(P_1, P_2) \in [\![\forall X.D]\!]\rho$。取类型$\rho_1 B$、$\rho_2 B$和关系$[\![B]\!]\rho$，第 3 条给出$(P_1\,[\rho_1 B], P_2\,[\rho_2 B]) \in [\![D]\!]\rho[X \mapsto [\![B]\!]\rho]$，由@lem:sysf-relation的第 3 部分它就是$[\![D[X := B]]\!]\rho$。这两个项是$M_1$和$M_2$。
:::

该定理指出，系统F中的每一个项都与自身相关：这就是**参数性**。该证明无需归约。

## 自由定理

抽象定理不查看项本身，仅凭类型就给出关于闭项的事实。Wadler 称它们为**自由定理** [@wadler1989b]。

::: theorem thm:sysf-identity (恒等) {lean="none: the proof needs the abstraction theorem, which is not yet in Lean"}
如果$\vdash M : \forall X.X \to X$，那么对每个闭类型$B$和每个类型$B$的闭项$b$，都有$M\,[B]\,b =_\beta b$。
:::

::: proof
由@thm:sysf-abstraction，有$(M, M) \in [\![\forall X.X \to X]\!]$。设$R : B \leftrightarrow B$是满足$u =_\beta b$和$v =_\beta b$的对$(u, v)$的集合，它是一个关系。取$B$、$B$和$R$，第 3 条给出$(M\,[B], M\,[B]) \in [\![X \to X]\!]\rho$，其中$\rho X = R$。因为$(b, b) \in R$，第 2 条给出$(M\,[B]\,b, M\,[B]\,b) \in R$，所以$M\,[B]\,b =_\beta b$。
:::

有了第 6 章的归一化，还可以用正规形式给出第二个证明，如@prop:sysf-booleans。

类型为$\forall X.\mathrm{List}\,X \to \mathrm{List}\,X$的项$r$不看元素查看列表，就能重新排列它们：它可以删除、复制或重排元素，但在每个类型上都以相同方式操作。因此它与$\mathrm{map}$交换。对于类型为$B$的闭$b_1, \dots, b_n$，标准列表$[b_1, \dots, b_n]_B$是$\mathrm{cons}\,[B]\,b_1\,(\cdots (\mathrm{cons}\,[B]\,b_n\,(\mathrm{nil}\,[B])) \cdots)$。

::: proposition prop:sysf-map (列表的自由定理) {lean="none: the proof needs the abstraction theorem, which is not yet in Lean"}
设$\vdash r : \forall X.\mathrm{List}\,X \to \mathrm{List}\,X$，设$f$是类型为$B \to C$的闭项，并设$l = [b_1, \dots, b_n]_B$和$l' = [f\,b_1, \dots, f\,b_n]_C$。则
$$ \mathrm{map}\,[B]\,[C]\,f\,(r\,[B]\,l) =_\beta r\,[C]\,l'\,[\mathrm{List}\,C]\,(\mathrm{cons}\,[C])\,(\mathrm{nil}\,[C]). $$
:::

::: proof
设$R : B \leftrightarrow C$是满足$f\,u =_\beta v$的对$(u, v)$的集合，它是一个关系，并设$\rho X = R$。

首先，$(l, l') \in [\![\mathrm{List}\,X]\!]\rho$。设$D$、$E$为闭类型，$S : D \leftrightarrow E$、$(c_1, c_2) \in [\![X \to Y \to Y]\!]\rho[Y \mapsto S]$和$(n_1, n_2) \in S$。由于$\mathrm{cons}\,[B]\,b\,t\,[D]\,c\,n$约化为$c\,b\,(t\,[D]\,c\,n)$，项$l\,[D]\,c_1\,n_1$在β意义下等于$c_1\,b_1\,(\cdots (c_1\,b_n\,n_1) \cdots)$，且$l'\,[E]\,c_2\,n_2$等于$c_2\,(f\,b_1)\,(\cdots (c_2\,(f\,b_n)\,n_2) \cdots)$。每一对$(b_i, f\,b_i)$均属于$R$，因此根据第2条，从内到外，这两个项通过$S$相关，使用@lem:sysf-relation的第一部分。

由@thm:sysf-abstraction及第3条和第2条，得$(r\,[B]\,l, r\,[C]\,l') \in [\![\mathrm{List}\,X]\!]\rho$。先对$D = E = \mathrm{List}\,C$和β-相等关系$S$使用第3条，再对
$$ c_1 = \lambda a{:}B.\lambda t{:}\mathrm{List}\,C.\mathrm{cons}\,[C]\,(f\,a)\,t, \qquad c_2 = \mathrm{cons}\,[C], \qquad n_1 = n_2 = \mathrm{nil}\,[C]. $$
这对$(c_1, c_2)$属于$[\![X \to Y \to Y]\!]\rho[Y \mapsto S]$：如果$f\,a =_\beta a'$且$t =_\beta t'$，则$c_1\,a\,t =_\beta \mathrm{cons}\,[C]\,a'\,t'$。所以$r\,[B]\,l\,[\mathrm{List}\,C]\,c_1\,n_1 =_\beta r\,[C]\,l'\,[\mathrm{List}\,C]\,c_2\,n_2$。左边β等于$\mathrm{map}\,[B]\,[C]\,f\,(r\,[B]\,l)$，根据$\mathrm{map}$的定义。
:::

右边用$\mathrm{cons}$和$\mathrm{nil}$重建列表$r\,[C]\,l'$。如果$r\,[C]\,l'$β-等于某个标准列表，重建就得到同一个列表。于是定理对标准列表给出$\mathrm{map}\,f \circ r_B = r_C \circ \mathrm{map}\,f$（@fig:sysf-free-theorem）。函数`FreeTheorem`检验消去类型后的项是否相等：

```go file=examples/F7/sysf/reduce.go region=sysf-free
// FreeTheorem gives the erased normal forms of map f (r l) and
// r l' [List] cons nil, for l = [u, v, w] and l' = [f u, f v, f w],
// and whether they are equal.
func FreeTheorem(r *Term) (lhs, rhs *ulc.Term, equal bool) {
    f, u, v, w := ulc.NVar("f"), ulc.NVar("u"), ulc.NVar("v"), ulc.NVar("w")
    l := list(u, v, w)
    l2 := list(app(f, u), app(f, v), app(f, w))
    left := app(Erase(defs["map"]), f, app(Erase(r), l))
    right := app(Erase(r), l2, Erase(defs["cons"]), Erase(defs["nil"]))
    lhs, rhs = nf(left), nf(right)
    return lhs, rhs, ulc.Equal(lhs, rhs)
}
```

命令`sysf -free`检验三个项。对于$r = \mathrm{rev}$，它打印两个正规形，二者相同：

```text
r = rev : ∀A.List A → List A
  map f (r l)    λc.λn.c(fw)(c(fv)(c(fu)n))
  r l′ cons nil  λc.λn.c(fw)(c(fv)(c(fu)n))
  equal true
```

::: figure fig:sysf-free-theorem {fig=f7-sysf-free-theorem width=1.0}
$r = \mathrm{rev}$的列表自由定理。上一行是$\mathrm{rev}\,[B]$作用于列表$[u, v, w]$，下一行是$\mathrm{rev}\,[C]$作用于$[f\,u, f\,v, f\,w]$，竖直箭头是$\mathrm{map}\,f$。从左上方出发的两条路径都得到$[f\,w, f\,v, f\,u]$，即`sysf -free`打印出的正规形。
:::

::: check chk:sysf-parametricity
1. 用条款3和条款2展开$(f, g) \in [\![\forall X.X \to X \to X]\!]$。
2. 在@thm:sysf-identity的证明中，为何$R$具有转换封闭性？
3. @prop:sysf-map对$r = \Lambda X.\lambda l{:}\mathrm{List}\,X.\mathrm{nil}\,[X]$说了什么？
:::
