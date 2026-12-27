---
title: 依赖类型下的类型检查
---

在依赖类型中，类型可以包含可计算的项，所以检查器不能按语法比较类型。它必须判定 Lean 所谓的定义相等（@def:typ-definitional-equality）。

::: definition def:dept-conversion (转换)
固定一个由常量和定义组成的签名 $c := d$。转换 $A \equiv B$ 是项上最小的同余关系，它包含 β 规则、规则 $\mathrm{fst}\,(a, b) \to a$ 和 $\mathrm{snd}\,(a, b) \to b$、注解的擦除 $(t : A) \to t$（下文定义），以及每个定义的 δ 规则 $c \to d$。用 $\twoheadrightarrow$ 表示这些步骤的自反传递闭包。**转换规则**是
$$ \dfrac{\Gamma \vdash t : A \quad \Gamma \vdash B : s \quad A \equiv B}{\Gamma \vdash t : B}\ \mathrm{conversion} $$
:::

::: lean def:dept-conversion
:::

没有 Σ 类型、没有定义时，$\equiv$ 就是 β 相等，这也是 @def:dept-pts 的转换规则。@fig:dept-conversion 展示了一个需要用到它的判断。

::: figure fig:dept-conversion {fig=f7-dept-conversion width=1.0}
一个需要转换规则的判断。预期类型经一步 β 归约得到范式，项的类型被推导出来，两个范式在约束变量重命名下相等。
:::

一个纯类型系统是函数式的，如果 $s : s'$ 和 $s : s''$ 推出 $s' = s''$，并且规则 $(s_1, s_2, s_3)$ 和 $(s_1, s_2, s_3')$ 推出 $s_3 = s_3'$。转换规则的结论与前提中的项相同，所以检查器必须知道在何处使用它，并且必须判定 $A \equiv B$。下面的定理解决第二个问题，双向检查则解决第一个问题。

::: theorem thm:dept-decidable (判定转换) {lean="none: the proof needs the confluence of beta reduction on all terms and the normalization of typed terms, which are long"}
1. @def:dept-conversion 中的步骤是合流的，并且 $A \equiv B$ 成立当且仅当 $A$ 和 $B$ 都可归约到同一个项。
2. 如果 $A$ 和 $B$ 都是强规范化的，那么 $A \equiv B$ 成立当且仅当它们的范式在约束变量重命名下相等。因此，转换在强规范化项上是可判定的。
3. 在一个函数式的纯类型系统中，如果其有类型的项都是强规范化的，例如 λ 立方体的每个角，那么判断 $\Gamma \vdash t : A$ 是可判定的。
:::

::: proof
对于第 1 部分，各步骤的左边互不重叠，也没有左边两次使用同一个变量。因此第一章的并行归约方法仍然适用（@lem:ulc-parallel，@thm:ulc-church-rosser）：并行归约同时收缩任意一组 β 归约、数对投影和常量，其完全展开具有三角形性质。所以 $\twoheadrightarrow$ 是合流的。如果 $A \equiv B$ 通过一串向前或向后的步骤成立，则对其长度归纳，结合合流性可得到公共归约项。反之显然。

对于第 2 部分，范式 $A'$ 和 $B'$ 存在，并且由合流性（@prop:ulc-unique-normal-form）可知它们是唯一的。如果 $A \equiv B$，第 1 部分给出公共归约项 $C$，而 $C$ 的范式既是 $A$ 的范式，也是 $B$ 的范式，所以 $A' = B'$ 在约束变量重命名下相等。反之成立，因为 $A \equiv A' = B' \equiv B$。任何策略都会到达范式，所以该检验会终止。

对于第 3 部分，用 $\equiv$ 代替 β 相等来运行 @alg:dept-pts。每一步都是生成（@lem:dept-pts-basic）的一种情形，所以当 $t$ 有类型时，算法返回 $t$ 的一个类型。它只规范化那些已有类型项的类型，而这些类型本身是有类型的，所以由第 2 部分可知它终止。在函数式系统中，每个项在 $\equiv$ 的意义下至多有一个类型 [@barendregt1992]，所以 $\Gamma \vdash t : A$ 成立当且仅当 $A$ 是一个种类或有类型的项，并且找到的类型与 $A$ 可转换。λ 立方体的各个角是函数式的，并且由 @thm:dept-coc-sn 可知是强规范化的。
:::

本章的检查器是 $\lambda C$，其种类为 $\mathrm{Type} : \mathrm{Kind}$，并在 $\mathrm{Type}$ 上有 Σ 类型。@thm:dept-decidable 第 3 部分的证明只有在它的有类型项是强规范化的情况下才能推广到它，而我们在此不证明这一点。

::: remark rem:dept-sn-hypothesis (强规范化假设)
本节假设：在 $\lambda C$ 中带有 $\mathrm{Type}$ 上的 Σ 类型的每个有类型项都是强规范化的。没有 Σ 类型时，这就是 @thm:dept-coc-sn [@coquand1988]。罗证明，扩展构造演算在非直谓种类之上的一列直谓宇宙中的 $\lambda C$ 上加入 Σ 类型后是强规范化的 [@luo1994]。我们的 Σ 类型直接定义在非直谓种类 $\mathrm{Type}$ 本身上，这是他的定理没有涵盖的情形。因此，类型检查的可判定性以及下文检查器的终止性依赖这一假设。
:::

## 检查与推导

@thm:dept-decidable 的第 3 部分需要每个 λ 的定义域。**双向类型检查**有两种判断：推导判断 $\Gamma \vdash t \Rightarrow A$，类型从项中推出；检查判断 $\Gamma \vdash t \Leftarrow A$，类型是给定的。λ 和数对采用检查模式，所以不需要定义域。可检查项的语法形式 $c$ 和可推导项的语法形式 $e$ 为
$$ c ::= \lambda x.\,c \mid (c, c) \mid e, \qquad e ::= x \mid e\,c \mid \mathrm{fst}\,e \mid \mathrm{snd}\,e \mid (c : e) \mid \mathrm{Type} \mid \Pi x{:}e.\,e \mid \Sigma x{:}e.\,e. $$
项 $(c : A)$ 是注解。规则为
$$ \begin{gathered} \dfrac{x : A \in \Gamma}{\Gamma \vdash x \Rightarrow A} \qquad \dfrac{\Gamma \vdash A \Rightarrow s \quad \Gamma \vdash c \Leftarrow A}{\Gamma \vdash (c : A) \Rightarrow A} \\[8pt] \dfrac{\Gamma \vdash e \Rightarrow \Pi x{:}A.B \quad \Gamma \vdash c \Leftarrow A}{\Gamma \vdash e\,c \Rightarrow B[x := c]} \qquad \dfrac{\Gamma \vdash e \Rightarrow \Sigma x{:}A.B}{\Gamma \vdash \mathrm{snd}\,e \Rightarrow B[x := \mathrm{fst}\,e]} \end{gathered} $$ {#eq:dept-infer}
这些是推导规则：其中关于 $\mathrm{fst}$ 的规则与最后一条类似，关于 $\mathrm{Type}$ 和 Π 的规则如在 @def:dept-pts 中，关于 Σ 的规则如在 @def:dept-sigma 中；而
$$ \dfrac{\Gamma, x : A \vdash c \Leftarrow B}{\Gamma \vdash \lambda x.\,c \Leftarrow \Pi x{:}A.B} \qquad \dfrac{\Gamma \vdash c_1 \Leftarrow A \quad \Gamma \vdash c_2 \Leftarrow B[x := c_1]}{\Gamma \vdash (c_1, c_2) \Leftarrow \Sigma x{:}A.B} \qquad \dfrac{\Gamma \vdash e \Rightarrow A' \quad A' \equiv A}{\Gamma \vdash e \Leftarrow A} $$ {#eq:dept-check}
这些是检查规则。类型保持为范式，所以前提 $e \Rightarrow \Pi x{:}A.B$ 表示：为 $e$ 推出的类型规范化后是一个 Π 类型。@fig:dept-modes 给出这些规则。

::: figure fig:dept-modes {fig=f7-dept-modes width=1.0}
双向规则。最后一条规则改变模式：它推导出一个类型，将其与给定的类型比较，并且是转换规则的唯一用法。
:::

对于 $c$ 针对 $A$ 的检查，记 $c^A$ 为这样的项：其中每个 λ 都加上它所检查的 Π 类型的定义域，每个注解 $(c : A)$ 变为 $c$。

::: theorem thm:dept-bidirectional (双向检查是可靠且完备的) {lean="none: this library has only soundness, not completeness"}
1. 可靠性：如果 $\Gamma \vdash e \Rightarrow A$，则 $\Gamma \vdash e^* : A$；如果 $\Gamma \vdash c \Leftarrow A$ 且 $A$ 是一个类型，则 $\Gamma \vdash c^A : A$。这里 $e^*$ 是 $e$，其中的定义域由推导补全；在类型中，可检查项 $c$ 代表 $c^A$。
2. 完备性：设 $t$ 为范式项，且 $\Gamma \vdash t : A$；设 $t^\circ$ 是从 $t$ 去掉 λ 的定义域后得到的项。则对每个 $A' \equiv A$ 都有 $\Gamma \vdash t^\circ \Leftarrow A'$。
:::

::: proof
第一部分对推导作归纳。变量用起始规则和弱化规则。对λ，归纳假设给出$\Gamma, x : A \vdash c^B : B$，抽象规则给出$\Gamma \vdash \lambda x{:}A.\,c^B : \Pi x{:}A.B$。对应用，转换把$e^*$的类型变成$\Pi x{:}A.B$，应用规则给出$\Gamma \vdash e^*\,c^A : B[x := c^A]$。注释直接可得。模式的改变就是转换规则。对对偶，归纳假设与$\Sigma\mathrm{I}$给出类型$\Sigma x{:}A.B$。投影类似应用。

第二部分：正常项是λ、对偶、类型、Π型、Σ型或中性项。中性项是$h\,u_1 \cdots u_n$，其中$h$是变量，每个$u_i$是参数或投影。通过对$t$归纳，我们还证明：中性项$t$在$\Gamma \vdash t : A$下推出类型$A'' \equiv A$。对变量，生成给出$x : B \in \Gamma$，其中$B \equiv A$，变量规则推出$B$。对中性项$f\,u$，归纳假设为$f$推出类型$C$，生成给出$C \equiv \Pi x{:}D.E$，其中$\Gamma \vdash u : D$和$A \equiv E[x := u]$。$C$和$\Pi x{:}D.E$（由@thm:dept-decidable）的公共约简是Π型，所以$C$归约到某个$\Pi x{:}D'.E'$，单射性给出$D' \equiv D$和$E' \equiv E$。归纳假设检验$u^\circ \Leftarrow D'$，所以应用规则推出$E'[x := u]$，它与$A$可转换。对$t = \lambda x{:}B.b$，生成给出$A' \equiv A \equiv \Pi x{:}B.E$，其中$\Gamma, x : B \vdash b : E$；因此同前，$A'$的正常形式是$\Pi x{:}B'.E'$，其中$B' \equiv B$和$E' \equiv E$。在上下文中转换得到$\Gamma, x : B' \vdash b : E$，归纳假设在那里给出$b^\circ \Leftarrow E'$，然后应用λ规则。中性项推出类型$A''$，其中$A'' \equiv A \equiv A'$，再应用模式变换。Σ型的生成和单射性证明相同，所以对偶类似λ，投影类似应用。类型、Π型和Σ型都类似中性项。
:::

非正常的项需要注释：在$(\lambda x.\,x)\,\mathrm{zero}$中，头部的λ只能检查，而$(\lambda x.\,x : \mathrm{Nat} \to \mathrm{Nat})\,\mathrm{zero}$推出$\mathrm{Nat}$。

::: algorithm alg:dept-check (Π和Σ的双向检查) {lean="none: the terms in Lean have no Sigma types, no pairs and no signature"}
输入：一个签名、一个上下文，以及带类型$A$的$c$，或$e$。输出：成功，或$e$的类型（附带模式日志），或第一个失败的规则。

1. 检查$c \Leftarrow A$：若$c$是λ且$A$是Π型，或$c$是对偶且$A$是Σ型，用@eq:dept-check的规则。否则推出$c \Rightarrow A'$并检验$A' \equiv A$。
2. 推出$e \Rightarrow {?}$：对$e$的外层形式用@eq:dept-infer的规则；若$e$是λ或对偶，则失败。
3. 检验$A' \equiv A$：用@alg:dept-nbe计算两边，再比较正常形式，忽略绑定变量的名称。
:::

`check.go`的检查模式把类型保持为@alg:dept-nbe的值；`conv`将两个值读回，再用`Alpha`比较它们。

```go file=examples/F7/dept/check.go region=dept-check
// Check is the mode ⇐: it tests t against the type a. A λ goes under a Π
// and a pair goes into a Σ; any other term changes mode, and its inferred
// type must be convertible with a.
func (k *Checker) Check(t Term, a Value) error {
    k.Log = append(k.Log, fmt.Sprintf("%scheck %s ⇐ %s", strings.Repeat("  ", k.depth), Show(t), k.show(a)))
    k.depth++
    defer func() { k.depth-- }()
    switch t := t.(type) {
    case *Lam:
        pi, ok := a.(*VPi)
        if ok && t.A == nil {
            x, done := k.bind(t.X, pi.A)
            defer done()
            return k.Check(t.Body, pi.B(x))
        }
    case *Pair:
        if sg, ok := a.(*VSigma); ok {
            if err := k.Check(t.L, sg.A); err != nil {
                return err
            }
            return k.Check(t.R, sg.B(k.eval(t.L)))
        }
    }
    b, err := k.Infer(t)
    if err != nil {
        return err
    }
    return k.conv(b, a)
}

```

一个对偶，如果第二部分的长度不对，就会在模式改变时失败：

```text
check (zero, nil) ⇐ Σ(n : Nat). Vec (succ n)
  check zero ⇐ Nat
    infer zero ⇒ Nat
    conv Nat ≡ Nat
  check nil ⇐ Vec (succ zero)
    infer nil ⇒ Vec zero
    conv Vec zero ≢ Vec (succ zero)
dept: Vec zero and Vec (succ zero) are not convertible
```

## 通过求值求正规形式

**通过求值求正规形式**：先给项在宿主语言中一个意义，再读回为正常项。λ 变成 Go 闭包，所以每个 β 步都由宿主语言完成。值可以是闭包、对偶、类型、Π 型或 Σ 型，或头部是变量的中性值。

::: algorithm alg:dept-nbe (归约求值) {lean="none: the evaluation into closures needs a domain of values, which is not yet defined in Lean"}
输入：项$t$，以及每个自由变量的值。输出：$t$的正常形式。

1. 求值。变量取其值；已定义的常量取其定义的值。λ 变成闭包，调用时把参数加入环境，再求值主体。对$f\,a$，用$a$的值调用$f$的闭包；若$f$不是闭包，则构造中性应用。投影同理。注释$(c : A)$按$c$求值。
2. 读回。对闭包，用一个新的中性变量$y$调用它，读回结果$N$，返回$\lambda y.\,N$；Π型和Σ型同理。其他值逐部分读回。
:::

求值的主要情形是

```go file=examples/F7/dept/nbe.go region=dept-eval
case *Lam:
    var a Value
    if t.A != nil {
        a = Eval(env, t.A)
    }
    return &VLam{t.X, a, func(v Value) Value { return Eval(env.Extend(t.X, v), t.Body) }}
case *App:
    return Apply(Eval(env, t.F), Eval(env, t.Arg))
```

其中`Apply`调用`VLam`的闭包，对其他值则构造`NApp`。读回`Quote`记录正在使用的名称集合`used`，闭包和应用的读回情形是

```go file=examples/F7/dept/nbe.go region=dept-quote
under := func(x string, f func(Value) Value) (string, Term) {
    y := Fresh(used, x)
    used[y] = true
    defer delete(used, y)
    return y, Quote(used, f(&NVar{y}))
}
switch v := v.(type) {
case *VLam:
    var a Term
    if v.A != nil {
        a = Quote(used, v.A)
    }
    y, b := under(v.X, v.F)
    return &Lam{y, a, b}
case *NApp:
    return &App{Quote(used, v.F), Quote(used, v.Arg)}
```

而`Normalize`先求值再读回。@fig:dept-nbe中的第一个对应这四个项中的第一个；第三个展示了避免捕获的重命名：

```text
(λf x. f (f x)) (λy. succ y)  ⇝  λx. succ (succ x)
λp. (snd p, fst p)  ⇝  λp. (snd p, fst p)
(λx y. x) y  ⇝  λy'. y
fst ((λz. z), w) a  ⇝  a
```

::: figure fig:dept-nbe {fig=f7-dept-nbe width=1.0}
$(\lambda f\,x.\,f\,(f\,x))\,(\lambda y.\,\mathrm{succ}\,y)$的通过求值求正规形式。求值得到闭包。读回时用新变量$x$调用它，得到中性值$\mathrm{succ}\,(\mathrm{succ}\,x)$，再在$\lambda x$下读回。
:::

::: proposition prop:dept-nbe (通过求值求正规形式是正确的。) {lean="none: the proof needs a model of normalization by evaluation, which is long"}
设$t$是强正规化的项。那么对$t$执行@alg:dept-nbe，把每个自由变量映射为它自身作为中性值，就会终止，并返回$t$的正常形式（只差绑定变量的名称）。
:::

::: proof
把每个值$v$读回为项$\lceil v \rceil$。若闭包在$\rho$扩展了$x$后在$b$下求值，结果为$(\lambda x.\,b)[\rho]$，其中$[\rho]$对每个自由变量$y$放入$\rho(y)$的项；其他值逐部分读回。第一，若在$\rho$中求值$u$得到$v$，则$u[\rho] \twoheadrightarrow \lceil v \rceil$。证明对求值归纳。主要情形是$u = f\,a$：$f$给出$\lambda x.\,b$在$\sigma$下的闭包，$a$给出$w$，调用得到$v$。于是$u[\rho] \twoheadrightarrow ((\lambda x.\,b)[\sigma])\,\lceil w \rceil$，走一个β步得到$b[\sigma, x := \lceil w \rceil]$，归纳假设给出$\twoheadrightarrow \lceil v \rceil$。对$u = (c : A)$，一次擦除得到$c[\rho]$。第二，$v$读回$N$得到$\lceil v \rceil \twoheadrightarrow N$：对闭包，这是$\lambda y$下的第一个断言，因为$(\lambda x.\,b)[\rho] = \lambda y.\,b[\rho, x := y]$只差绑定变量的名称；而且$N$是正常的，因为中性值的头部是变量。所以$t \twoheadrightarrow N$且$N$正常，由合流性，$N$是$t$的正常形式。关于终止：一次运行中调用闭包、投影对偶、擦除注释、展开定义，这些步骤组成从$t$出发的归约序列，它有限。两个这样的步骤之间，运行只做有界多个其他步骤。
:::

需要强正规化：求值先计算每个参数，所以在$(\lambda x.\,y)\,\Omega$上不会停止（@prop:ulc-omega）。检查器只规范化带类型的项，这些项由@rem:dept-sn-hypothesis强正规化；所以`conv`用@thm:dept-decidable的第2部分判定转换。

::: check chk:dept-checking
1. 转换规则为何不是语法导向的？
2. $\lambda x.\,x$、$x\,y$和$(\lambda x.\,x : A \to A)$中，哪些可以推出？
3. 如果名称$x$正在使用，读取$\lambda x.\,x$的值会返回什么？
:::
