---
title: 恒等类型
---

马丁-洛夫给出了恒等类型的四条规则：形成、引入、消去和计算[@martinlof1984]。这些规则是带一个构造子的归纳族规则，由手工写出。

::: definition def:idty-identity (恒等类型)
设 $\Gamma \vdash A : \mathrm{Type}$。**恒等类型** $\mathrm{Id}_A(a, b)$ 是具有以下规则的类型
$$ \dfrac{\Gamma \vdash a : A \quad \Gamma \vdash b : A}{\Gamma \vdash \mathrm{Id}_A(a, b) : \mathrm{Type}}\ \mathrm{IdF} \qquad \dfrac{\Gamma \vdash a : A}{\Gamma \vdash \mathrm{refl}_a : \mathrm{Id}_A(a, a)}\ \mathrm{IdI} $$
一个项$p : \mathrm{Id}_A(a, b)$是方程的证明，或从$a$到$b$的一条路径，而$\mathrm{refl}_a$是自反路径。
:::

::: lean def:idty-identity
:::

消去法则说明如何使用一条路径。其动机是一个可能同时依赖于端点和路径本身的族 $C$。

::: definition def:idty-j (消去子 J)
设$\Gamma, x : A, y : A, p : \mathrm{Id}_A(x, y) \vdash C : \mathrm{Type}$，且设$\Gamma, x : A \vdash c : C[x, y, p := x, x, \mathrm{refl}_x]$。则
$$ \dfrac{\Gamma \vdash a : A \quad \Gamma \vdash b : A \quad \Gamma \vdash q : \mathrm{Id}_A(a, b)}{\Gamma \vdash \mathrm{J}_C(c, a, b, q) : C[x, y, p := a, b, q]}\ \mathrm{IdE} $$
并具有计算规则$\mathrm{J}_C(c, a, a, \mathrm{refl}_a) \to c[x := a]$。作为一个常数，
$$ \begin{aligned} \mathrm{J} : {} & \Pi A{:}\mathrm{Type}.\,\Pi C{:}(\Pi x\,y{:}A.\,\mathrm{Id}_A(x, y) \to \mathrm{Type}). \\ &(\Pi x{:}A.\,C\,x\,x\,\mathrm{refl}_x) \to \Pi x\,y{:}A.\,\Pi p{:}\mathrm{Id}_A(x, y).\,C\,x\,y\,p. \end{aligned} $$
:::

::: lean def:idty-j
:::

读作一个推理规则，J 表示：要证明对所有 $x$，$y$以及从 $x$到 $y$的所有路径 $p$，成立 $C\,x\,y\,p$，只需证明对每个 $x$成立 $C\,x\,x\,\mathrm{refl}_x$。这个规则称为 **路径归纳**。它看起来像是自然数的归纳原理中的一种情形，其计算规则是它的 ι 步。@fig:idty-j展示了这一思想：一个具有自由终点的路径可以沿着自身拉回，直到变成常路径，而该性质也随之移动。

::: figure fig:idty-j {fig=f7-idty-j width=1.0}
路径归纳。左侧，一个点$x$和一条通往自由端点$y$的路径$p$，具有需证明的性质$C\,x\,y\,p$。中间，端点沿$p$滑回，路径也随之收缩。右侧，$y$已到达$x$，而$p$已变为$\mathrm{refl}_x$，此时性质成立$c\,x$，即J所要求的性质。两端点均固定的路径无法以这种方式被拉回。
:::

图片还说明了路径归纳无法给出的内容。路径的两个端点都在动机 $C\,x\,y\,p$ 中运动，或者至少 $y$ 是如此。一个两端固定于 $a$ 的环 $p : \mathrm{Id}_A(a, a)$ 无法被拉回，因为这要求动机在 $y$ 处固定于 $a$。因此 J 不能证明每个环等于 $\mathrm{refl}_a$。第11.4节对此作了精确说明。

有一种规则的另一种形式，其中一个端点是固定的。固定 $a : A$，让动机为 $C : \Pi y{:}A.\,\mathrm{Id}_A(a, y) \to \mathrm{Type}$。基于路径归纳法从 $c : C\,a\,\mathrm{refl}_a$ 出发，对所有 $y$ 和 $p : \mathrm{Id}_A(a, y)$，得到一个 $C\,y\,p$ 的项，且具有相同的计算规则。这便是归纳族 `inductive Id (α : Type) (x : α) : α → Type | refl : Id α x x` 在 @def:indt-recursor 意义下的递归器，其中 $a$ 是一个参数，$y$ 是一个索引。未基于的 J 可立即从基于形式推出：在点 $x$ 处将动机设为 $C\,x$。另一个方向也成立，且 @rem:idty-based 通过使用更大的宇宙给出一个简短的证明。

::: remark rem:idty-based (由 J 推出的基点形式)
设$D\,x\,y\,p$为类型$\Pi C{:}(\Pi z{:}A.\,\mathrm{Id}_A(x, z) \to \mathrm{Type}).\,C\,x\,\mathrm{refl}_x \to C\,y\,p$，且$d\,x = \lambda C\,c.\,c$是$D\,x\,x\,\mathrm{refl}_x$的一个项。则把$\mathrm{J}_D(d, a, b, q)$作用于$C$和$c$所得的项，正是基点路径归纳所要求的项，而 J 的计算规则给出了它的计算规则。族$D$量化所有从$C$到$\mathrm{Type}$的族，因此$D$存在于$\mathrm{Type}\,1$中，J 必须消去到$\mathrm{Type}\,1$。《HoTT 书》在第 1.12 节[@hottbook2013]中给出了这个证明。
:::

Lean 的`Eq.rec`是基点形式，其动机可以消去到任意排序$\mathrm{Sort}\,u$。由于`Eq`存在于`Prop`中，消去到`Type`的动机是对`Prop`的大消去。Lean 允许对`Eq`这样做，因为`Eq`有一个构造子，除参数外没有其他参数，这条规则在第十章研究。因此 Lean 有基点形式的 J，其计算规则`Eq.rec c (Eq.refl a) ≡ c`是 ι 步。

## 内核中的 J

第九章的内核已经接受了上面的`Id`的声明。其递归器`Id.rec.{1}`基于路径归纳，动机指向`Type`，本章所有关于路径的操作均建立在其之上。

::: algorithm alg:idty-j (内核中的恒等类型和 J) {lean="none: the kernel of Chapter 9 has no inductive declarations, so Id and its recursor cannot be checked by it"}
@alg:cic-kernel的环境包含`Nat`和`Bool`。输出：包含`Id`的环境、其递归器，以及定义`J`，每一项均经检查。

1. 添加`Id`的声明。内核检查@def:cic-inductive中的五个条件，并生成类型构造子`Id.refl`和递归器`Id.rec.{u}`。
2. 定义 $\mathrm{J}\,\alpha\,C\,c\,x\,y\,p$为 $\mathrm{Id.rec}.\{1\}\,\alpha\,x\,(\lambda z\,q.\,C\,x\,z\,q)\,(c\,x)\,y\,p$，并检验此部分是否符合 @def:idty-j的类型。
3. 对于每一个通过路径归纳定义的后续定义，都应以相同的方式检查其主体是否与其类型相符。
:::

命令`idty -env`运行该算法。其输出列出`Nat`和`Bool`，然后是核表示法中的这些行，接着是后续定义`sym`、`trans`、`ap`和`transport`。

```text
inductive Id : Π(α : Type). α → α → Type
  constructor Id.refl : Π(α : Type). Π(x : α). Id α x x
  recursor Id.rec.{1} : Π(α : Type). Π(x : α). Π(motive : Π(a : α). Id α x a → Type). motive x (Id.refl α x) → Π(a : α). Π(t : Id α x a). motive a t
def J : Π(α : Type). Π(C : Π(x : α). Π(y : α). Id α x y → Type). (Π(x : α). C x x (Id.refl α x)) → Π(x : α). Π(y : α). Π(p : Id α x y). C x y p
```

递归器是基点形式，其中`x`是一个参数，终点`a`是动机的一个索引。第 2 步检查`J`需要一次转换：`c x`的类型是`C x x (Id.refl α x)`，而次要前提必须具有类型`(λz q. C x z q) x (Id.refl α x)`，两个 β 步可将其化为同一项。计算规则是内核的一个 ι 步。命令`idty -whnf`在闭项`transport Nat (λ(_ : Nat). Bool) 2 2 (Id.refl Nat 2) Bool.true`上演示它，并打印其弱头正规形和各个步骤：

```text
Bool.true
δ transport, β, β, β, β, β, β, ι Id.rec
```

这里`transport`是下一节中@def:idty-transport的定义。一个δ步展开它，六个β步将其六个参数传递给函数体，一个ι步的`Id.rec`与构造器`Id.refl`相匹配。

::: check chk:idty-rules
1. 证明 J 的动机是 $C$，它证明了 $\Pi x\,y{:}A.\,\mathrm{Id}_A(x, y) \to \mathrm{Id}_A(y, x)$。
2. 为什么`Id`的声明存在于`Type`之中，而不是存在于`Prop`中，就像`Eq`那样？
:::
