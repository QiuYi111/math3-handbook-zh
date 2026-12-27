---
title: 类型推断、归约与定义相等
---

Lean 的内核有三个相互调用的函数：一个推断表达式的类型，一个把表达式化为弱头范式，一个判定定义相等。它们是第九章的三个算法（@alg:cic-kernel、@alg:cic-whnf、@alg:cic-defeq），但有更多的归约、更多的等式，以及一些针对数字的捷径。

## 类型推断

类型推断按照@def:lkern-expression的构造器进行，与@alg:cic-kernel中一样。常量的类型就是它声明中的类型，其中的层参数换成`const`节点的层。绑定器用一个新自由变量打开，算完后再重新闭合。应用`app f a`需要`f`的类型处于弱头范式，是一个 Π 类型$\Pi x{:}A.\,B$，并且`a`的类型必须与$A$定义相等。投影`proj S i e`需要`e`的类型处于弱头范式，是结构`S`对其参数的应用，然后从`S`唯一的构造器那里取字段$i$的类型。每个局部定义`letE x A v b`检查`v : A`，然后继续检查体，其中$x$是携带值`v`的新自由变量。

在定义相等性的检验中，内核只需要一个类型，所以它相信项是良类型的，跳过对每个参数的检查。

## 弱头归约形式

::: definition def:lkern-whnf (Lean 中的弱头范式) {lean="none: the steps for recursors, projections and literals on Lean.Expr need the full kernel environment, which is long to write"}
内核把表达式$e$化为弱头范式，方法是反复执行第一个适用的步骤，直到没有步骤适用：

1. β: $(\lambda x{:}A.\,b)\,a\,\vec{c} \to b[x := a]\,\vec{c}$;
2. ζ: $(\mathrm{let}\ x : A := v;\ b)\,\vec{c} \to b[x := v]\,\vec{c}$;
3. ι：递归子句应用于一个构造器，如@def:indt-recursor，以及`Quot.lift`和`Quot.ind`的计算规则（@def:lkern-quot）；
4. 投影：$\mathrm{proj}\,S\,i\,(S.\mathrm{mk}\,\vec{p}\,\vec{a}) \to a_i$，字段编号$i$；
5. 算术：作用于字面量的`Nat.succ`、`Nat.add`和@prop:lkern-nat-literals的其他运算，被替换为结果的字面量；
6. δ：开头处有值且定义为$c := t$的常量$c$，被替换为$t$，其中的层参数已实例化。

每一步都会丢弃元数据。内核函数`whnf_core`只做步骤 1 到 4；函数`whnf`做全部六步。
:::

步骤 6 是**δ-归约**，步骤 2 是**ζ-归约**。第九章讲了 β、δ 和 ι（@def:cic-judgement）。ζ 步是 Lean 新增的，它是$(\lambda x{:}A.\,b)\,v$的 β 步，只在类型上有一点不同。在`let`的体中，变量$x$按定义等于$v$，所以体可能需要$x$的值才能是良类型的。例如，`let n := 2; (rfl : n = 2)`是良类型的，但`(fun n => (rfl : n = 2)) 2`不是，因为在 λ 项`n`中，这个变量没有值。

在步骤 3 中，先把递归子句的主前提化为弱头范式。其中的字面量会变成构造器：$0$变成`Nat.zero`，$n + 1$变成`Nat.succ`应用于字面量$n$（@prop:lkern-nat-literals）。

## 定义相等

::: definition def:lkern-defeq (Lean 中定义等式的检查) {lean="none: this library has only seven examples of equations that hold by rfl, not the check itself"}
核根据下列步骤中首个给出答案的步骤决定 $t \equiv s$：

1. 一条快速测试：两个相同的表达式，或者两个排序、两个 λ 项、两个 Π 类型或两个字面量，逐个部分比较；
2. 若$s$是`Bool.true`，且$t$无自由变量，则当$t$的弱头归约形式为`Bool.true`时回答“是”，否则继续。
3. 两边用`whnf_core`归约，不包含 δ，然后重复快速测试；
4. 证明无关性：如果$t$的类型是命题，则判断$t$和$s$的类型是否相等。
5. 惰性 δ 展开：按@fig:lkern-lazy的顺序展开两边的定义，直到头部一致；先尝试对字面量做算术运算；
6. 相同的常量且层级相等；相同的自由变量；或同一字段的两个投影，其结构相等；
7. 头部相同的两个应用，且参数也相同；
8. 函数的 η：比较$\lambda x{:}A.\,b$与$f$，方法是比较$b$与$f\,x$；
9. 结构的 η（@prop:lkern-eta-structure）；
10. 展开字符串字面量并进行比较；
11. 如果$t$的类型是不含字段的结构，则在两者类型相等时回答“是”。
:::

这些是 Lean 4.36.0 的文件`type_checker.cpp`中函数`is_def_eq_core`的各个步骤，按顺序排列。第2步是`decide`的路径：它的证明项给出`Eq.refl true`的类型`decide p = true`，第2步把`decide p`计算到底。第1、3步和第5到第8步完成@alg:cic-defeq的工作，并使其更快。第4、9、11步是新的：它们是无法通过归约得到的等式。在 Lean 中，这些都由`rfl`证明：

```lean
example : (fun x : Nat => x) 3 = 3 := rfl                -- β
example : (let y := 5; y + y) = 10 := rfl              -- ζ, then arithmetic
example : 2 + 2 = 4 := by decide                       -- step 2
example (p : Nat × Nat) : p = (p.1, p.2) := rfl        -- η for structures
example (u v : Unit) : u = v := rfl                    -- a structure with no fields
example (f : Nat → Nat) : f = fun x => f x := rfl      -- η for functions
example (p : Prop) (h1 h2 : p) : h1 = h2 := rfl        -- proof irrelevance
```

Lean 4.36.0 接受每一行。@fig:lkern-defeq检查一对项。

::: figure fig:lkern-defeq {fig=f7-lkern-defeq width=1.0}
检查`(fun p : Nat × Nat => (p.1, p.2)) q ≡ q`，其中`q`为变量。β步得到`(q.1, q.2)`，即一个构造函数应用到两个投影上，而`q`处于弱头正规形。没有适用 δ 步，且头部不同，所以检查进入结构的 η，比较`q.1`与`q.1`，以及`q.2`与`q.2`。
:::

::: proposition prop:lkern-eta-structure (结构的 η)
设$S$为一个结构：一个归纳类型，只有一个构造函数$S.\mathrm{mk}$，没有索引，也没有递归参数，有$n$个字段。若$t : S\,\vec{p}$，则
$$ t \equiv S.\mathrm{mk}\,\vec{p}\,(\mathrm{proj}\,S\,0\,t) \dots (\mathrm{proj}\,S\,(n-1)\,t), $$ {#eq:lkern-eta-structure}
且对@def:lkern-defeq的检查证明了这一点。若$n = 0$，则$S\,\vec{p}$中任意两个项都定义相等。
:::

::: proof
称右边为$s$。设$t$处于弱头正规形：头部不是定义，也不是构造函数应用，变量就是这种情形；@exr:lkern-eta-structure-proof处理其他情况。于是内核在$t$和$s$上到达第9步：$s$是构造函数应用到$n$个字段上，而$t$不是；之前的步骤比较的头部不同。第9步检查：$s$是该构造函数应用到了其所有参数和字段上；$S$只有一个构造函数，没有索引，也没有递归字段；$t$和$s$的类型相等。两者的类型都是$S\,\vec{p}$。然后它比较$s$的字段$i$，即项$\mathrm{proj}\,S\,i\,t$，与$\mathrm{proj}\,S\,i\,t$，二者是同一表达式。所以所有比较都成功。若$n = 0$，第11步适用于任意$t, t' : S\,\vec{p}$，因为它们的类型相等。
:::

::: lean prop:lkern-eta-structure
:::

**结构的 η** 规则是方程@eq:lkern-eta-structure。它不是归约：@def:lkern-whnf的任何一步都不会把$t$变成$S.\mathrm{mk}\,\vec{p}\,\dots$，反过来也不会。Lean 要求给出该命题的条件，因为对于有两个构造函数或带索引的类型，这个等式会不成立：项`b : Bool`不按定义等于任何一个构造函数。

::: proposition prop:lkern-proof-irrelevance (内核中的证明无关性)
1. 如果$p$是一个命题，且$h_1, h_2 : p$，则对@def:lkern-defeq的检查在推断出$h_1$和$h_2$的类型之后，在第4步回答$h_1 \equiv h_2$，并且不查看证明。
2. 若$h_1 : p$且$h_2 : q$，且$p \not\equiv q$，则回答$h_1 \not\equiv h_2$。
:::

::: proof
第4步推断出$h_1$的类型$p$，并问$p$是否为命题，即$p$的类型是否归约为`Sort 0`。若是，它就对$h_2$的类型$q$回答$p \equiv q$问题，而该测试的答案就是$h_1 \equiv h_2$的答案。在第一部分中，$q$是$p$，快速测试回答“是”。在第二部分中，测试回答“否”，检查就此停止，返回这个答案。两种情况下，检查都不比较$h_1$与$h_2$。
:::

::: lean prop:lkern-proof-irrelevance
:::

第一部分就是正文第3.3节的@prop:univ-irrelevance（见核），经过对`Acc`的大消去，这条规则使定义相等不可判定[@carneiro2019]，所以 Lean 的检查是可靠的，但不完备（@sec:cic-limits）。

## 按高度进行懒惰展开

当第5步的两边头部都有定义时，内核必须选择展开哪一边。它读取@def:lkern-environment中的提示。如果两边都是 regular，就先展开高度较大的那个。如果高度相等且两边头部相同，就先比较参数，只有比较失败时才展开两边。提示为`abbrev`的定义先于 regular 定义展开，提示为`opaque`的定义（包括所有定理）在 regular 定义之后展开。这就是@alg:cic-defeq的第3步规则。

这条规则是一种启发式方法：高度较大的定义由高度较小的定义构造而成，所以先展开它能使两边更相似（@fig:lkern-lazy）。换一种顺序会得到相同的答案，因为 δ 步保持定义相等，但可能要多走很多步。

::: figure fig:lkern-lazy {fig=f7-lkern-lazy width=1.0}
按高度惰性展开的两个检查示例，其中`two := twice s z`。左例`two ≡ s (s z)`：右边头部没有定义，所以内核展开`two`，再展开`twice`，并执行两个 β 步。右例`two ≡ twice s z`：左边高度较大，所以先展开`two`。于是两边头部相同，都是`twice`，且参数相等，所以`twice`从未展开。
:::

## 字面量与算术

::: proposition prop:lkern-nat-literals (内核中的字面量与算术) {lean="none: the statement is about the checks of the kernel on literals, which a statement in Lean cannot express"}
把字面量`natVal n`读作$\mathrm{Nat.succ}^n\,\mathrm{Nat.zero}$，把`strVal s`读作对$s$的码点$c$逐个作用`String.ofList`所得的`Char.ofNat c`列表。然后：

1. 字面量的类型是`Nat`或`String`，当递归子或投影需要构造函数时，内核把它转成这个项；
2. 对于两个字面量$a$和$b$，内核把`Nat.add a b`替换为结果的字面量，用二进制数计算。它对`Nat.succ a`以及`Nat.sub`、`Nat.mul`、`Nat.div`、`Nat.mod`、`Nat.gcd`、`Nat.beq`、`Nat.ble`、`Nat.land`、`Nat.lor`、`Nat.xor`、`Nat.shiftLeft`、`Nat.shiftRight`和`Nat.pow`也做同样的处理；
3. 第2部分中的每次替换，在去掉该替换的规则中，所得项与被替换的项定义相等。
:::

::: proof
第1部分和第2部分描述内核的`infer_lit`、`nat_lit_to_constructor`、`string_lit_to_constructor`和`reduce_nat`这几个函数。第3部分，取`Nat.add`，按第二个参数递归定义：$a + 0 = a$和$a + \mathrm{succ}\,b = \mathrm{succ}\,(a + b)$。我们对$b$归纳来证明$\mathrm{Nat.add}\,a\,b \equiv \mathrm{succ}^{a+b}\,\mathrm{zero}$。该定义被编译为`Nat`的递归子（@prop:indt-compile）。对$b = 0$，δ、β 和 ι 步给出$a$。对$b + 1$，同样的步骤给出$\mathrm{succ}\,(\mathrm{Nat.add}\,a\,b)$，由归纳假设，它等于$\mathrm{succ}\,(\mathrm{succ}^{a+b}\,\mathrm{zero})$。`Nat.mul`、`Nat.pow`和`Nat.beq`同样以结构递归定义，同样的归纳适用。`Nat.div`和`Nat.mod`在一个大于被除数的燃料参数上递归，归纳针对燃料进行。`Nat.gcd`以良基递归定义，归纳针对其度量进行。δ 步到达`Acc.rec`，它的大前提是一个闭合证明，其中定理展开后，该证明归约到`Acc.intro`。内核用二进制计算出相同的值，所以每次替换都与归约一致。
:::

第3部分是关于`Init`中定义的一个定理，内核不检查它：内核信任`reduce_nat`的代码，认为它算出的就是那些定义算出的结果。收益很大：一个40位数的数的单目项至少有$10^{39}$个符号。其他操作，如`Nat.log2`，没有捷径，只能展开。

::: check chk:lkern-checking
1. @def:lkern-defeq的哪一步用`rfl`证明了`(fun x : Nat => x) 3 = 3`？哪一步用`p : Nat × Nat`证明了`(p.1, p.2) = p`？
2. 为何核不比较@prop:lkern-proof-irrelevance中的两个证明？
:::
