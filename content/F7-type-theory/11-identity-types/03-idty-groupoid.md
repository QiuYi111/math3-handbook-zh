---
title: 路径构成一个群胚
---

相等是对称的，也是传递的；在 Lean 中，它们对应定理`Eq.symm`和`Eq.trans`。对恒等类型来说，它们是对路径的运算，而它们的定律在更高层的路径下成立。每一个都由路径归纳证明，每个证明都是内核检查的项。

::: proposition prop:idty-symm (对称)
存在一个项$\mathrm{sym} : \Pi x\,y{:}A.\,\mathrm{Id}_A(x, y) \to \mathrm{Id}_A(y, x)$，并满足$\mathrm{sym}(\mathrm{refl}_x) \equiv \mathrm{refl}_x$。
:::

::: proof
用动机$C\,x\,y\,p = \mathrm{Id}_A(y, x)$作路径归纳。情形$C\,x\,x\,\mathrm{refl}_x = \mathrm{Id}_A(x, x)$取项$\mathrm{refl}_x$。因此$\mathrm{sym}(p) = \mathrm{J}_C(\lambda x.\,\mathrm{refl}_x, x, y, p)$，J 的计算规则给出$\mathrm{sym}(\mathrm{refl}_x) \equiv \mathrm{refl}_x$。∎
:::

::: lean prop:idty-symm
:::

以下各处，若可从路径读出端点，则省略端点，并用$\mathrm{sym}(p)$表示$\mathrm{sym}\,x\,y\,p$。

::: proposition prop:idty-trans (群律)
每个$p : \mathrm{Id}_A(x, y)$都有一个项$\mathrm{trans} : \Pi x\,y\,z{:}A.\,\mathrm{Id}_A(x, y) \to \mathrm{Id}_A(y, z) \to \mathrm{Id}_A(x, z)$和$\mathrm{trans}(p, \mathrm{refl}_y) \equiv p$。
:::

::: proof
固定 $x$ 和 $p : \mathrm{Id}_A(x, y)$，对第二条路径 $q$ 使用基于路径的归纳，以基点 $y$ 和动机 $C\,w\,q = \mathrm{Id}_A(x, w)$ 为基准。情形 $C\,y\,\mathrm{refl}_y = \mathrm{Id}_A(x, y)$ 中的项是 $p$。因此 $\mathrm{trans}(p, q)$ 是将 $\mathrm{Id.rec}$ 应用于 $p$ 和 $q$，计算规则给出 $\mathrm{trans}(p, \mathrm{refl}_y) \equiv p$。∎
:::

::: lean prop:idty-trans
:::

该定义选择对$q$进行归纳。对$p$进行归纳会给出一个以$\mathrm{trans}(\mathrm{refl}_x, q) \equiv q$代替的第二项，而对两者同时进行归纳则会产生第三个项，该项仅在两条路径都为$\mathrm{refl}$时才能计算。这三个项在路径意义下相等，但在$\equiv$的意义下不相等。按我们的选择，当$q$是变量时，$\mathrm{trans}(\mathrm{refl}_x, q)$会卡住，内核拒绝把$\mathrm{refl}$当作$\mathrm{Id}(\mathrm{trans}(\mathrm{refl}_x, q), q)$的证明来接受。该等式需要单独的证明。

::: theorem thm:idty-groupoid (群状律)
对任意$p : \mathrm{Id}_A(w, x)$、$q : \mathrm{Id}_A(x, y)$和$r : \mathrm{Id}_A(y, z)$，都存在路径，每条路径都是“恒等类型的恒等类型”的一个项：

1. $\mathrm{trans}(p, \mathrm{refl}_x) = p$ 和 $\mathrm{trans}(\mathrm{refl}_w, p) = p$；
2. $\mathrm{trans}(p, \mathrm{sym}(p)) = \mathrm{refl}_w$ 和 $\mathrm{trans}(\mathrm{sym}(p), p) = \mathrm{refl}_x$；
3. $\mathrm{sym}(\mathrm{sym}(p)) = p$;
4. $\mathrm{trans}(p, \mathrm{trans}(q, r)) = \mathrm{trans}(\mathrm{trans}(p, q), r)$.

这里$u = v$表示两条路径$u, v : \mathrm{Id}_A(a, b)$的类型$\mathrm{Id}_{\mathrm{Id}_A(a, b)}(u, v)$。
:::

::: proof
第一条定律的第一个等式由$\equiv$（@prop:idty-trans）成立，因此$\mathrm{refl}_p$证明了它。其余每个等式通过路径归纳法证明，固定其他路径，每次归纳中计算规则都将基例化简为路径的$\mathrm{refl}$。

对于$\mathrm{trans}(\mathrm{refl}_w, p) = p$，对$p$使用基于归纳，以$w$为基点，以$C\,v\,s = \mathrm{Id}(\mathrm{trans}(\mathrm{refl}_w, s), s)$为动机。在基础情形中$\mathrm{trans}(\mathrm{refl}_w, \mathrm{refl}_w) \equiv \mathrm{refl}_w$，于是$C\,w\,\mathrm{refl}_w \equiv \mathrm{Id}(\mathrm{refl}_w, \mathrm{refl}_w)$，它有项$\mathrm{refl}_{\mathrm{refl}_w}$。

对于第2条定律，对$p$进行归纳，动机陈述的是$p$的定律。在基础情形中$\mathrm{sym}(\mathrm{refl}_w) \equiv \mathrm{refl}_w$且$\mathrm{trans}(\mathrm{refl}_w, \mathrm{refl}_w) \equiv \mathrm{refl}_w$，所以两边都是$\mathrm{refl}_w$。第3条定律同理：$\mathrm{sym}(\mathrm{sym}(\mathrm{refl}_w)) \equiv \mathrm{refl}_w$。

对于第4条法则，固定$p$和$q$，基于$r$进行归纳，以$y$为基点。在基础情形中，左边是$\mathrm{trans}(p, \mathrm{trans}(q, \mathrm{refl}_y)) \equiv \mathrm{trans}(p, q)$，右边是$\mathrm{trans}(\mathrm{trans}(p, q), \mathrm{refl}_y) \equiv \mathrm{trans}(p, q)$。因此$\mathrm{refl}_{\mathrm{trans}(p, q)}$证明了它。∎
:::

::: lean thm:idty-groupoid
:::

这些定律是一个群律的定律；群律是一种范畴，其中每个箭头都有逆。 $A$的点是对象，路径是箭头，$\mathrm{trans}$是复合，$\mathrm{refl}$是恒等，$\mathrm{sym}$是逆。@fig:idty-groupoid画出了它们。但这些定律只在路径意义下成立，而不是作为项的等式；而这些路径又满足下一层路径意义下的定律。路径之间的路径，以及这些路径之间的路径，构成一座没有顶端的塔。这种结构叫作高阶群律，即∞-群律。Lumsdaine，以及独立地，van den Berg 和 Garner，证明了 Martin-Löf 类型理论中的每个类型都带有这样的结构 [@lumsdaine2010；@vandenberg2011]。

::: figure fig:idty-groupoid {fig=f7-idty-groupoid width=1.0}
群律作为路径的图像。左：$p$和$q$分别是从$w$到$x$以及从$x$到$y$的路径，它们给出从$w$到$y$的$\mathrm{trans}(p, q)$。中：$p$和$\mathrm{sym}(p)$往返而行，它们的复合是在$w$处的环路，通过一条连接$\mathrm{refl}_w$的路径之间的路径与它相连。右：三条路径$p$、$q$、$r$排成一行，以及它们两种复合方式之间的结合路径。
:::

一个函数作用于路径。对于$f : A \to B$，对动机$\mathrm{Id}_B(f\,x, f\,y)$应用J。

::: proposition prop:idty-ap (函数作用于路径)
对于$f : A \to B$有一个项$\mathrm{ap}_f : \Pi x\,y{:}A.\,\mathrm{Id}_A(x, y) \to \mathrm{Id}_B(f\,x, f\,y)$带有$\mathrm{ap}_f(\mathrm{refl}_x) \equiv \mathrm{refl}_{f\,x}$。对于$p : \mathrm{Id}_A(x, y)$和$q : \mathrm{Id}_A(y, z)$有路径$\mathrm{ap}_f(\mathrm{trans}(p, q)) = \mathrm{trans}(\mathrm{ap}_f(p), \mathrm{ap}_f(q))$和$\mathrm{ap}_f(\mathrm{sym}(p)) = \mathrm{sym}(\mathrm{ap}_f(p))$。
:::

::: proof
该项为$\mathrm{J}$，动机为$\mathrm{Id}_B(f\,x, f\,y)$，基础情形为$\mathrm{refl}_{f\,x}$。对于第一条路径，固定$p$，对$q$进行基于归纳法：在基础情形下，左右两边均化为$\mathrm{ap}_f(p)$，因为$\mathrm{trans}(p, \mathrm{refl}_y) \equiv p$和$\mathrm{ap}_f(\mathrm{refl}_y) \equiv \mathrm{refl}_{f\,y}$。对于第二条路径，对$p$进行归纳：两边均化为$\mathrm{refl}_{f\,x}$。∎
:::

::: lean prop:idty-ap
:::

所以$f$是群律之间的函子，Lean 对$\mathrm{ap}_f$的命名是`congrArg f`。最后一个运算沿着路径移动一个项，把它从族在某一点上的纤维移到另一点上的纤维。

::: definition def:idty-transport (搬运)
设$P : A \to \mathrm{Type}$是一个族。**沿路径搬运**是如下项
$$ \mathrm{transport}^P : \Pi x\,y{:}A.\,\mathrm{Id}_A(x, y) \to P\,x \to P\,y, $$
对固定的$u : P\,x$，用基于路径归纳来定义，动机为$\lambda y\,p.\,P\,y$，基础情形为$u$。我们记作$\mathrm{transport}^P(p, u)$。
:::

::: lean def:idty-transport
:::

::: proposition prop:idty-transport (搬运定律)
对于$u : P\,x$、$p : \mathrm{Id}_A(x, y)$和$q : \mathrm{Id}_A(y, z)$：

1. $\mathrm{transport}^P(\mathrm{refl}_x, u) \equiv u$;
2. 有一条路径 $\mathrm{transport}^P(\mathrm{trans}(p, q), u) = \mathrm{transport}^P(q, \mathrm{transport}^P(p, u))$；
3. 有路径
   $$ \begin{aligned} \mathrm{transport}^P(\mathrm{sym}(p), \mathrm{transport}^P(p, u)) &= u, \\ \mathrm{transport}^P(p, \mathrm{transport}^P(\mathrm{sym}(p), v)) &= v \end{aligned} $$
   对于$v : P\,y$，所以$\mathrm{transport}^P(p, {-})$在路径意义下有逆。
:::

::: proof
第一部分是计算规则。第二部分，固定$p$，对$q$进行基于归纳法；在基础情形下，左右两边都化为$\mathrm{transport}^P(p, u)$。第三部分的每条路径，对$p$进行归纳，动机中使用$u$或$v$；在基础情形下，左右两边分别化为$u$或$v$。∎
:::

::: lean prop:idty-transport
:::

@fig:idty-transport把一族对象画在$A$上方，作为一列纤维。位于$x$上方纤维中的点$u$沿$p$移动到$y$上方的纤维。 transporte（传输）就是莱布尼茨法则“等量可以互相替换”，把它看作一个函数：关于$x$具有性质$P$的证明，变成关于$y$具有该性质的证明。

::: figure fig:idty-transport {fig=f7-idty-transport width=1.0}
族中的搬运。下方是底类型$A$，带有一条从$x$到$y$的路径$p$。上方是族$P$，纤维$P\,x$在$x$之上，纤维$P\,y$在$y$之上。$P\,x$的点$u$沿着$p$的提升移到$P\,y$的点$\mathrm{transport}^P(p, u)$。
:::

## 内核中的法则

运算与定律都是术语，因此第九章会检验它们。包`examples/F7/idty`以内核的符号表示法保存这些术语。

::: algorithm alg:idty-paths (群状运算作为校验项) {lean="none: the kernel of Chapter 9 has no inductive declarations, so the terms cannot be checked by it"}
输入：@alg:idty-j的环境。输出：`sym`、`trans`、`ap`和`transport`的定义，以及@thm:idty-groupoid每条定律和@prop:idty-ap第一条路径的已验证证明。

1. 用一次`Id.rec.{1}`定义每个运算，并说明其证明中的动机与基础情形，且验证运算体与其类型是否一致。
2. 每条定律，将陈述写成类型，证明写成项：`Id.refl`为第一定律的路径，其余定律的证明则以动机形式写出`Id.rec.{1}`。
3. 检查每项证明与其陈述是否相符，并打印检查结果的转换。
:::

命令`idty -laws`运行该算法，并完整打印每次检查的每个转换。用`Id.rec`给出的证明需要两次转换。第一次转换中，证明的基础情形（其类型是`Id (Id α x x) (Id.refl α x) (Id.refl α x)`或类似形式）必须与基点处的动机匹配。第二次转换经两个 β 步，把终点处的动机与陈述匹配。包的测试`Example_laws`打印每条定律第一次转换的步骤：

```text
trans_refl true: δ trans, β, β, β, β, β, β, ι Id.rec
refl_trans true: β, β, δ trans, β, β, β, β, β, β, ι Id.rec
trans_sym  true: β, β, δ trans, β, β, β, β, β, β, δ sym, β, β, β, β, ι Id.rec, ι Id.rec
sym_trans  true: β, β, δ trans, β, β, β, β, β, β, ι Id.rec, δ sym, β, β, β, β, ι Id.rec
sym_sym    true: β, β, δ sym, β, β, β, β, δ sym, β, β, β, β, ι Id.rec, ι Id.rec
assoc      true: β, β, δ trans, β, β, β, β, β, β, ι Id.rec, δ trans, β, β, β, β, β, β, δ trans, β, β, β, β, β, β, ι Id.rec, δ trans, β, β, β, β, β, β
ap_trans   true: β, β, δ trans, β, β, β, β, β, β, ι Id.rec, δ ap, β, β, β, β, β, β, δ trans, β, β, β, β, β, β, δ ap, β, β, β, β, β, β, ι Id.rec, ι Id.rec, δ ap, β, β, β, β, β, β
```

读取`trans_sym`那一行。两个 β 步分别把动机应用于基点和`Id.refl α x`。内核随后展开`trans`，并给它六个参数。`trans`的 ι 步在等它的主前提，即`sym α x x (Id.refl α x)`，所以内核展开`sym`，一个 ι 步把它归约为`Id.refl α x`。然后`trans`的 ι 步触发。现在两边是同一个项。对于`refl_trans`，内核也拒绝较短的证明`Id.refl`，回答说`Id (Id α x y) p p ≢ Id (Id α x y) (trans α x x y (Id.refl α x) p) p`（在内核的绑定之下），正如@prop:idty-trans之后的注记所说。

## 精益中的运输

Lean 中用三个名称表示搬运。`cast : α = β → α → β`是类型自身族中的搬运，$P\,X = X$，而`Eq.mpr : α = β → β → α`是沿反向路径的同样的搬运。两者都是`Eq.rec`的应用。对于族`P`和`h : a = b`，项`h ▸ u`是把`u : P a`沿`h`搬运。Lean 打印

```text
@cast : {α β : Sort u_1} → α = β → α → β
@Eq.mpr : {α β : Sort u_1} → α = β → β → α
```

并且对每一个而言，@prop:idty-transport的第一定律由`rfl`成立。

运输也解释了`HEq`，即Lean中的异质相等性。对于`a : α`和`b : β`，类型`a = b`只有在$\alpha \equiv \beta$成立时才成立，但`HEq a b`成立，其类型为`@HEq : {α : Sort u_1} → α → {β : Sort u_1} → β → Prop`。它的一个构造函数是`HEq.refl a : HEq a a`。对于`e : α = β`，定理`cast_eq_iff_heq`使`cast e a = b`与`HEq a b`等价，而`heq_iff_eq`则在类型相同时使`HEq a b`与`a = b`等价。Lean 4.36.0将`HEq a b`打印为`a ≍ b`。在具有路径的类型理论中，这被写成一条路径上的路径：从`transport h a`到`b`的终点纤维上的路径。

::: check chk:idty-groupoid
1. 若$\mathrm{trans}$通过对它的第二条路径作归纳来定义，那么对变量$p$而言，$\mathrm{trans}(p, \mathrm{refl})$和$\mathrm{trans}(\mathrm{refl}, p)$中哪一个会归约到$p$？
2. 当$P$是常值族$\lambda x.\,B$时，在路径意义下$\mathrm{transport}^P(p, u)$是什么？
:::
