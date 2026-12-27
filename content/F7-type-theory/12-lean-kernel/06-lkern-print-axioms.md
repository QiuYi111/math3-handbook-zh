---
title: 「宣言使用了什么」
---

F4 把`#print axioms`的输出读作关于一个证明的事实（@fig:tac-axioms）。这里我们定义它计算什么，证明这个答案的含义与它看上去的一样，并依据 Lean 写出的一个文件，在 Lean 之外再计算一次。

## 声明的公理

命令`#print axioms`是文件`Lean/Util/CollectAxioms.lean`中的函数`CollectAxioms.collect`。它沿着下面的边，遍历声明所命名的常量。

::: definition def:lkern-axiom-dependency (声明的公理)
在环境中，一个声明$d$使用常量$c$，如果$c$出现在$d$的类型中。它也使用$c$，如果$d$是定义、定理或不可见常量，并且$c$出现在其值中，或者如果$d$是归纳类型且$c$是其构造函数之一。递归器仅使用其类型的常量，而四个商类型的常量均不使用任何内容。声明$d$的**公理**，记为$D(d)$，是由$d$通过一条零个或多个使用的链所得到的公理。
:::

::: lean def:lkern-axiom-dependency
:::

::: proposition prop:lkern-print-axioms (#print axioms 打印什么) {lean="none: the statement is about the output of a command, which a statement in Lean cannot express"}
对于环境中的声明$d$，`#print axioms d`会打印$D(d)$的名称，按`Name.lt`的顺序排列。格式为`'d' depends on axioms: [a, b, c]`；如果$D(d)$为空，则格式为`'d' does not depend on any axioms`。
:::

::: proof
函数`collect`对每个常量最多访问一次。对每个常量，它读取该声明属于哪一类：若是`defnInfo`、`thmInfo`或`opaqueInfo`，就访问其类型和值中的常量；若是`inductInfo`，就访问其类型和构造子中的常量。对`ctorInfo`和`recInfo`，只访问类型；对`quotInfo`，则什么都不访问。这些就是@def:lkern-axiom-dependency的使用关系。遇到公理时，把它自己的名字加入一个集合。当某个常量的访问结束时，把它的集合加入到调用它的那个常量的集合中。因此，最后$d$的集合恰好包含从$d$能到达的全部公理，不含别的名字。在访问某个常量的使用关系之前，`collect`先给它标上一个空列表，这样遇到循环（例如归纳类型和它的构造子）时就会停下，而不会无限循环。集合按`Name.lt`排序后打印。更早文件中的常量，则到一张表中查找；这张表是在编译那些文件时用同样的方法算出来的。
:::

顺序`Name.lt`把分量个数少的名称排在前面，分量个数相同时，从左到右比较。所以 F4 中那一行输出`[propext, Classical.choice, Quot.sound]`。

::: theorem thm:lkern-axiom-closure (声明的公理已经足够) {lean="none: this library has only the closure of the set of constants, not the claim that the kernel accepts the smaller environment"}
设$E$是内核接受的环境，$d$是$E$中的一个声明。从$E$中删去每个满足$D(e) \not\subseteq D(d)$的声明$e$，把结果记作$E'$。那么$d$属于$E'$，且内核接受$E'$，其中声明按$E$的顺序排列。因此，$d$是 Lean 的一个定理，它的公理为$D(d)$，没有别的公理。
:::

::: proof
由于$D(d) \subseteq D(d)$，声明$d$在$E'$中。如果$e$使用$c$，那么$D(c) \subseteq D(e)$，因为从$c$出发的使用链也是从$e$出发的使用链；所以如果$e$在$E'$中，那么$c$也在$E'$中。归纳类型$I$的递归子$R$，如果$I$，则$E'$。它的类型提到$I$，而它的小前提提到$I$的构造子以及这些构造子类型中的常量；这些都被$I$或它的构造子使用。设$K$是内核用自己的代码引入的常量：`Nat`、`Nat.zero`、`Nat.succ`、`String`、`String.ofList`、`Char`、`Char.ofNat`、`List`、`List.nil`、`List.cons`、`Bool`、`Bool.true`、`Bool.false`和`Eq`。在 Lean 4.36.0 中，对它们中的每一个，`#print axioms`都不列出任何公理，所以$D(k) = \emptyset$，且$K$在$E'$中。@prop:lkern-nat-literals的运算不在$K$中，因为内核只在项中提及某个运算时才用它来计算：`Nat.land`、`Nat.lor`和`Nat.xor`依赖于`propext`。

现在按顺序检查$E'$，并令$e$为它的下一个声明。在$E$中对$e$的检查，只查阅了$e$之前的声明，而我们证明它只查阅了$E'$中的声明。检查从$e$的类型和值出发，进行类型推导，把项化为弱头正规形，并比较它们（@def:lkern-defeq）。每一步只引入三类常量。第一类是已经出现的常量的类型或值中的常量（通过类型推导或 δ 步）。第二类是已经出现的递归子的规则中的常量，以及该规则遇到的构造子（通过 ι 步）。第三类是$K$中的常量（通过字面量、@prop:lkern-nat-literals的算术、@def:lkern-defeq的第 2 步或商规则）。对步数归纳，可知每个常量都在$E'$中。$E'$中的声明与$E$中的同名声明具有相同的类型和值，所以每一步得到的结果都相同，于是$e$在$E'$中检查成功，与它在$E$中一样。
:::

这个定理说明了为什么`#print axioms`可以作为一份可信的公理清单：如果有一个不在清单中的公理被用到，删去这个公理后，证明仍会被接受。它并没有说清单中每个公理都必不可少：`Classical.em`列出`Quot.sound`，只是因为`funext`是由它证明的。@fig:lkern-axioms展示了 Mathlib 中三个定理的公理封闭性。

::: figure fig:lkern-axioms {fig=f7-lkern-axioms width=1.0}
Mathlib 中三个定理的公理，由 math3-lean 中的`#print axioms`算出；每个公理各给出一条使用链。`Nat.Prime.two_le`通过`simp`的一个引理使用`propext`。`Nat.gcd_comm`也使用`Quot.sound`，途径是`Nat.gcd`和`funext`的等式引理。`Nat.exists_infinite_primes`使用了全部三个公理，而`Classical.choice`经由`Classical.propDecidable`而来。
:::

手册对每一处关联都做了这项测试：math3-lean 的`checkaxioms`步骤读取`#print axioms`的输出，一旦出现这三个公理之外的名称就失败（@prop:m3l-axioms-check）。

## 导出格式

工具`lean4export`把一个 Lean 文件的环境写入一个文本文件，每行一个 JSON 对象。每个名称、宇宙层级和表达式都得到一个编号，后面的行用这个编号引用它，因此出现多次的项只写一次。以`"in"`开头的一行添加一个名称，`"il"`添加一个层级，`"ie"`添加一个表达式；表达式是@def:lkern-expression的一个构造子，其中的组成部分用编号代替。其他行添加声明：`axiom`、`def`、`thm`、`opaque`、`quot`，或带有构造子和递归子的`inductive`。@fig:lkern-export把行与它们所编码的项放在一起。

::: figure fig:lkern-export {fig=f7-lkern-export width=1.0}
定义`twice`的导出末尾，与它的值树$\lambda f.\,\lambda x.\,f\,(f\,x)$并排。表达式表中的第 9 到第 14 行自下而上地构建这棵树：两个 de Bruijn 指标、两个应用和两个 λ 项，每一个都引用前面的编号。`def`行给出类型 8 和值 14，高度为 1。
:::

我们写了一个关闭 prelude（前置部分）的 Lean 文件`Tiny.lean`：其中有公理`N`、`z`、`s`、`P`和`p0`，@fig:lkern-lazy中的定义`twice`和`two`，以及两个定理。Lean 4.36.0 的`leanexport`，也就是`lean4export` 3.1.0，把它的导出写成 60 行。

::: algorithm alg:lkern-export (读取导出文件) {lean="none: the algorithm parses export files in JSON, and no such parser is written in Lean"}
输入：一个导出文件。输出：它所描述的环境，或者第一条出错的行。

1. 新建三张表，空名称和零层级都用数字 0 表示。
2. 对每一行，解析其中的 JSON 对象。
3. 如果该行有字段`in`、`il`或`ie`，就用其中的数字构建名称、层级或表达式，并存到该字段所给的编号下。这些数字必须已经在其对应的表中。
4. 否则它是一条声明：从表中构建它，检查它的名称是新的，然后按文件中的顺序把它加入环境。
:::

```go file=examples/F7/lkern/export.go region=lkern-read
// Read reads an export in the format of lean4export 3.1, one JSON object
// a line, in which each line refers only to numbers of earlier lines.
func Read(r io.Reader) (*Env, error) {
    rd := &reader{
        names:  map[int]Name{0: {}},
        levels: map[int]*Level{0: {Op: "zero"}},
        exprs:  map[int]Expr{},
        env:    &Env{ByName: map[string]*Decl{}},
    }
    sc := bufio.NewScanner(r)
    sc.Buffer(make([]byte, 1<<20), 1<<26)
    for sc.Scan() {
        rd.env.Lines++
        line := strings.TrimSpace(sc.Text())
        if line == "" {
            continue
        }
        var o rec
        if err := json.Unmarshal([]byte(line), &o); err != nil {
            return nil, fmt.Errorf("line %d: %v", rd.env.Lines, err)
        }
        if err := rd.line(o); err != nil {
            return nil, fmt.Errorf("line %d: %v", rd.env.Lines, err)
        }
    }
    return rd.env, sc.Err()
}
```

第 3 步和第 4 步是函数`line`。如果某一行引用了一个尚未定义的编号，读取就会停止，所以文件里不可能出现循环。对`Tiny.lean`，读取器按依赖顺序找到九个声明，其中`P`和`p0`排在`s`之前。

::: algorithm alg:lkern-axioms (每个声明的公理) {lean="none: the algorithm uses the method of Tarjan on the graph of uses, which is long to write in Lean"}
输入：一个环境。输出：每个声明$d$的$D(d)$，形式与`#print axioms`相同。

1. 用下面的函数`Deps`构建@def:lkern-axiom-dependency的使用图。
2. 用 Tarjan 方法求它的强连通分量，使每个分量都在它所使用的分量之后完成。
3. 按这个顺序，对每个分量，把它内部的公理集合和它所使用的分量的集合取并集，再把这个集合赋给该分量中的每个成员。
4. 每个集合按`Name.lt`排序，并像`#print axioms`那样打印出来。
:::

```go file=examples/F7/lkern/axioms.go region=lkern-deps
// Deps gives the constants that the declaration d uses, as #print axioms
// follows them.
func Deps(d *Decl) []Name {
    var out []Name
    add := func(n Name) { out = append(out, n) }
    if d.Kind != Quot {
        Consts(d.Type, add)
    }
    switch d.Kind {
    case Def, Thm, Opaque:
        Consts(d.Value, add)
    case Inductive:
        out = append(out, d.Ctors...)
    }
    return out
}
```

对`Tiny.lean`的导出文件，命令`lkern -axioms tiny.ndjson`打印

```text
read 60 lines, 9 declarations
'N' depends on axioms: [N]
'z' depends on axioms: [N, z]
'P' depends on axioms: [N, P]
'p0' depends on axioms: [N, P, p0, z]
's' depends on axioms: [N, s]
'twice' depends on axioms: [N]
'two' depends on axioms: [N, s, z]
'two_eq' depends on axioms: [N, P, s, z]
'lets' depends on axioms: [N, P, s, z]
```

而在 Lean 中，`#print axioms`打印同样的九行。我们还导出了一个使用了`Classical.em`、`Nat.add_comm`、`funext`和`native_decide`的文件，共 13,637 行。在这个文件上，该程序对每个命令能写出其名称的声明（共 397 个）都与`#print axioms`一致。

## 独立检查器

**独立检查器**是一个读取导出文件、并用自己的代码实现@sec:lkern-checking中规则、重新检查其中每个声明的程序。它与 Lean 内核不共享任何代码，所以内核中的错误只有在检查器也有同样错误时才会被放过。Lean 参考手册列出了这些@leanreference2026：

- `con-leche`用 Lean 编写，`con-ron`用 Rust 编写，手册称它们为“经核验的内核”。`con-leche`的帮助文本陈述了它的定理`ConLeche.no_proof_of_False`：被它接受的环境中，没有类型为`False`的常量；
- `nanoda`，由 Chris Bailey 用 Rust 编写；
- `lean4lean`，是 Carneiro 用 Lean 重新写出的 Lean 内核，其中部分内容已对照类型理论的规范@carneiro2024作了验证。

Lean 4.36.0 工具链的目录`bin`中包含全部四个，还有`leanchecker`，它用 Lean 自己的内核重新检查项目中的文件。

我们在`Classical.em`、`Nat.add_comm`、`funext`、`propext`和`Quot.sound`及其所有依赖项的导出上运行了`con-leche`、`con-ron`和`nanoda`，共3,981行。`con-leche`和`con-ron`各接受了126个声明：69个定义、37个定理、3个公理和17个归纳类型。`nanoda`检查了166个，没有类型错误，因为它还把19个构造子、17个递归子和4个商常量计算在内。`lean4lean`拒绝了Lean 4.36.0的文件，因为它的文件头不兼容。在`Tiny.lean`、`con-leche`和`con-ron`上，它们拒绝把公理`N`作为非标准公理。

::: algorithm alg:lkern-check (用第九章的内核检查一个导出) {lean="none: the algorithm needs the reader of export files, alg:lkern-export, which is not written in Lean"}
输入：由@alg:lkern-export读取的环境。输出：每个声明的检查轨迹，或首个不被接受或不在片段中的声明。

1. 对每个声明$d$依次处理：若$d$有宇宙参数，或者不是公理、定义、定理或不透明常量，则停止。
2. 把$d$的类型翻译为第九章的项：指标变为名字，`forallE`和`lam`变为Π和λ，`letE x A v b`变为β-redex$(\lambda x{:}A.\,b)\,v$。字面量或投影会使重放停止。
3. 如果$d$是公理，检查它的类型是否是一个类型，然后添加它。
4. 否则翻译它的值，用第九章的内核按类型检查，记录轨迹，再把$d$添加为定义；若它是不透明常量，则添加为公理。
:::

```go file=examples/F7/lkern/check.go region=lkern-check
val, err := Translate(d.Value, used)
if err != nil {
    return log, fmt.Errorf("%s: %v", name, err)
}
k := cic.NewKernel(env)
if err := k.Run(cic.Show(val), cic.Show(ty)); err != nil {
    return log, fmt.Errorf("%s %s rejected: %v", d.Kind, name, err)
}
log = append(log, fmt.Sprintf("%s %s : %s", d.Kind, name, cic.Show(ty)))
for _, l := range k.Log {
    log = append(log, "  "+l)
}
```

在`Tiny.lean`上，命令`lkern -check tiny.ndjson`在公理和两个定义之后打印：

```text
theorem two_eq : P (s (s z)) → P two
  λ(h : P (s (s z))). h : P (s (s z)) → P (s (s z))
  P (s (s z)) → P (s (s z)) ≡ P (s (s z)) → P two by δ two, δ twice, β, β
  ⊢ λ(h : P (s (s z))). h : P (s (s z)) → P two
theorem lets : P ((λ(y : N). s y) (s z)) → P two
  λ(h : P ((λ(y : N). s y) (s z))). h : P ((λ(y : N). s y) (s z)) → P ((λ(y : N). s y) (s z))
  P ((λ(y : N). s y) (s z)) → P ((λ(y : N). s y) (s z)) ≡ P ((λ(y : N). s y) (s z)) → P two by β, δ two, δ twice, β, β
  ⊢ λ(h : P ((λ(y : N). s y) (s z))). h : P ((λ(y : N). s y) (s z)) → P two
all declarations checked
```

定理通过转换检查，步骤见@fig:lkern-lazy的左栏。第2步比Lean更严格：它把`let`读作β-redex。因此，它拒绝那些需要借助变量定义才能类型正确的值，例如@sec:lkern-checking中的例子。定理`lets`没有这样的`let`，多一步β归约后便通过。

::: check chk:lkern-print-axioms
1. 为什么`twice`依赖于公理`N`，而它的值不使用任何公理？
2. 对于`#print axioms`不打印任何公理的定理，@thm:lkern-axiom-closure说明了什么？
:::
