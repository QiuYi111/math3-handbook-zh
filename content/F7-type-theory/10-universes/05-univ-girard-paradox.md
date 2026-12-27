---
title: 吉拉德悖论
---

本节兑现 F4 的承诺：一个含有一切类型的类型论是不一致的（@prop:typ-no-type-in-type）。我们给出 Hurkens 的简短项，用手工和程序分别检验它，并证明它永远没有正规形。

## 系统

纯类型系统 λ* 只有一个类型$*$、公理$* : *$和规则$(*, *)$（@def:dept-pts）。它是马丁-洛夫 1971 年的理论，去掉了其他类型。**吉拉德悖论**是指 λ* 不一致这一事实，也指证明这一点的项。Hurkens 在一个更弱的系统 λU⁻ 中工作，该系统有类型$*$、$\square$和$\triangle$，公理$* : \square$和$\square : \triangle$，以及规则$(*, *)$、$(\square, *)$、$(\square, \square)$和$(\triangle, \square)$[@hurkens1995]。λU⁻ 中没有任何类型是自身的项。规则$(\triangle, \square)$是构造演算所缺少的：它构造出一个能对所有类型（kind）做量化的类型（kind）。

写出$\bot = \Pi q{:}*.\,q$和$\neg A = A \to \bot$，并对于类型（kind）$X$，把$X$上的谓词$X \to *$记作$\mathcal{P}X$。Hurkens 的项由下列定义构成
$$ U = \Pi X{:}\square.\,((\mathcal{P}\mathcal{P}X \to X) \to \mathcal{P}\mathcal{P}X), \qquad \sigma = \lambda s{:}U.\,s\,U\,\tau, $$
$$ \tau = \lambda t{:}\mathcal{P}\mathcal{P}U.\,\lambda X{:}\square.\,\lambda f{:}\mathcal{P}\mathcal{P}X \to X.\,\lambda p{:}\mathcal{P}X.\,t\,(\lambda x{:}U.\,p\,(f\,(x\,X\,f))), $$
$$ \Delta = \lambda y{:}U.\,\neg\,\Pi p{:}\mathcal{P}U.\,(\sigma\,y\,p \to p\,(\tau\,(\sigma\,y))), \qquad \Omega = \tau\,(\lambda p{:}\mathcal{P}U.\,\Pi x{:}U.\,(\sigma\,x\,p \to p\,x)). $$ {#eq:univ-hurkens-defs}
这里由规则$(\triangle, \square)$有$U : \square$，而$\tau : \mathcal{P}\mathcal{P}U \to U$，$\sigma : U \to \mathcal{P}\mathcal{P}U$，$\Delta : \mathcal{P}U$和$\Omega : U$。在 λ* 中，同样的项以$*$代替$\square$进行类型化。

## 解读这些项

把$U$的元素看作一个点，把谓词$p : \mathcal{P}U$看作一个点的类，把$\sigma\,x$看作类的类。如果$y$属于$\sigma\,x$的每个类，就称$y$是$x$的前驱；如果对每个$x$，$\sigma\,x\,p$都蕴含$p\,x$，就称类$p$是归纳的。点$\Omega$是归纳类的$\tau$，而$\Delta$包含那些$\tau\,(\sigma\,y)$不是其前驱的点$y$。

映射$\sigma$几乎是$U$到$\mathcal{P}\mathcal{P}U$的收缩，其截面为$\tau$。一步 β 归约得到$\sigma\,(\tau\,t) \to \tau\,t\,U\,\tau$，再走三步得到$\lambda p{:}\mathcal{P}U.\,t\,(\lambda x{:}U.\,p\,(\tau\,(x\,U\,\tau)))$，而$x\,U\,\tau$是$\sigma\,x$的归约结果。因此对$t : \mathcal{P}\mathcal{P}U$和$p : \mathcal{P}U$，
$$ \sigma\,(\tau\,t)\,p =_\beta t\,(\lambda y{:}U.\,p\,(\tau\,(\sigma\,y))). $$ {#eq:univ-sigma-tau}

所以，如果一个类在$\tau \circ \sigma$下的原像落在$t$中，这个类就落在$\sigma\,(\tau\,t)$中。在集合中，没有$U$带有这样的映射。在 λU⁻ 中，类型$\mathcal{P}\mathcal{P}U$是谓词的类型，而不是子集的集合，而且这些映射是存在的。

## 悖论

::: theorem thm:univ-hurkens (霍肯斯) {lean="none: this library has only a form of the argument in Lean itself, not the statement on the system λU⁻"}
在 λU⁻ 中，借助@eq:univ-hurkens-defs的定义，各项
$$ \ell_1 = \lambda p{:}\mathcal{P}U.\,\lambda h_1{:}\Pi x{:}U.\,(\sigma\,x\,p \to p\,x).\,h_1\,\Omega\,(\lambda x{:}U.\,h_1\,(\tau\,(\sigma\,x))) $$
$$ \ell_2 = \lambda h_0.\,h_0\,\Delta\,(\lambda x{:}U.\,\lambda h_2{:}\sigma\,x\,\Delta.\,\lambda h_3.\,h_3\,\Delta\,h_2\,(\lambda p{:}\mathcal{P}U.\,h_3\,p')) \, (\lambda p{:}\mathcal{P}U.\,h_0\,p'), $$
利用$p' = \lambda y{:}U.\,p\,(\tau\,(\sigma\,y))$以及在证明中给出的$h_0$和$h_3$的定义域，具有如下类型
$$ \ell_1 : \Pi p{:}\mathcal{P}U.\,(\Pi x{:}U.\,\sigma\,x\,p \to p\,x) \to p\,\Omega, \qquad \ell_2 : \neg\,\Pi p{:}\mathcal{P}U.\,(\Pi x{:}U.\,\sigma\,x\,p \to p\,x) \to p\,\Omega. $$
所以$\ell_2\,\ell_1 : \bot$是λU⁻的一个闭合项。
:::

::: proof
第一种类型表明，$\Omega$ 属于每一个归纳类。设 $p$ 为一个类，$h_1$ 为它是归纳类的证明。那么 $h_1\,\Omega$ 需要 $\sigma\,\Omega\,p$ 的证明。根据 @eq:univ-sigma-tau，$\sigma\,\Omega\,p$ 与 $\Pi x{:}U.\,\sigma\,x\,p' \to p'\,x$ 是 β-相等的，而后者表明 $p'$ 是归纳的。因此，我们取 $x : U$ 以及 $\sigma\,x\,p'$ 的证明 $h$，并且必须证明 $p'\,x$，也就是 $p\,(\tau\,(\sigma\,x))$。项 $h_1\,(\tau\,(\sigma\,x))$ 由 $\sigma\,(\tau\,(\sigma\,x))\,p$ 的证明推得它，而该证明借助 $t = \sigma\,x$ 由 @eq:univ-sigma-tau 与 $\sigma\,x\,p'$ 是 β-相等的。所以，$h_1\,(\tau\,(\sigma\,x))$ 本身具有类型 $\sigma\,x\,p' \to p'\,x$（由转换得到），并且 $\ell_1$ 是良类型的。

对于$\ell_2$，设$h_0$证明$\Omega$属于每个归纳类。首先，$\Delta$是归纳的。设$x : U$和$h_2 : \sigma\,x\,\Delta$，再设$h_3 : \Pi p{:}\mathcal{P}U.\,\sigma\,x\,p \to p\,(\tau\,(\sigma\,x))$；我们推出$\bot$，这就证明了$\Delta\,x$。项$h_3\,\Delta\,h_2$证明了$\Delta\,(\tau\,(\sigma\,x))$，即一个否定命题，所以它需要对每个$p$证明：若$\sigma\,(\tau\,(\sigma\,x))\,p$则$p\,(\tau\,(\sigma\,(\tau\,(\sigma\,x))))$。由@eq:univ-sigma-tau，假设就是$\sigma\,x\,p'$，而$h_3\,p'$把它映到$p'\,(\tau\,(\sigma\,x))$，即结论。因此$h_0\,\Delta\,(\dots)$证明了$\Delta\,\Omega$，也就是$\neg\,\Pi p.\,\sigma\,\Omega\,p \to p\,(\tau\,(\sigma\,\Omega))$。最后，对每个$p$，$\sigma\,\Omega\,p$的证明由@eq:univ-sigma-tau说明$p'$是归纳的，而$h_0\,p'$把它变成$p'\,\Omega = p\,(\tau\,(\sigma\,\Omega))$。这正是$\Delta\,\Omega$所反驳的论证，于是$\ell_2$得到类型。每一步只用到 λU⁻ 的规则和 β 转换。
:::

按上面的解读，$\Omega$是良基的，因为它属于每个归纳类；$\ell_2$的证明表明$\tau\,(\sigma\,\Omega)$是$\Omega$的前驱，而$\Delta\,\Omega$表明它不是。这是所有良基序构成的序，它良基，并且比自身小，正如 Burali-Forti 悖论（@thm:wo-burali-forti）那样。@fig:univ-hurkens画出了项的链条。

::: figure fig:univ-hurkens {fig=f7-univ-hurkens width=1.0}
Hurkens 悖论的各个步骤，以项的链条画出。自左向右：宇宙$U$和映射$\tau$、 $\sigma$，等式$\sigma\,(\tau\,t)\,p = t\,(\lambda y.\,p\,(\tau\,(\sigma\,y)))$，然后是点$\Omega$和类$\Delta$。下面两个方框分别是$\ell_1$“$\Omega$属于每个归纳类”和$\ell_2$“这是假的”；两者都用到该等式，以虚线箭头表示。链条终结于$\ell_2\,\ell_1 : \bot$。
:::

::: theorem thm:univ-girard (吉拉德) {lean="none: the closed term of the paradox in a pure type system and the proof of its type are long"}
设一个纯类型系统有类型$s$、公理$s : s$和规则$(s, s)$。那么类型$\Pi q{:}s.\,q$有一个闭项，因此在任何上下文中，每个类型$A : s$都有一个项。在 λ* 中，这个项没有正规形。
:::

::: proof
把$*$、$\square$和$\triangle$都映到$s$。这个映射把 λU⁻ 的公理和规则映到公理$s : s$和规则$(s, s)$。λU⁻ 中的推导逐步变成新系统中的推导，因为@def:dept-pts的每条规则都映到同一条规则。因此$\ell_2\,\ell_1$的像是类型$\Pi q{:}s.\,q$的项，把它作用于$A$就得到类型为$A$的项。

假设这个项在 λ* 中有正规形$n$。由主提取（@thm:dept-subject-reduction），$\vdash n : \Pi q{:}*.\,q$。正规应用的头只能是变量、类型（sort）或 Π 类型。在带类型的项中，头不可能是类型（sort）或 Π 类型，因为它的类型是类型（sort），而根据 Church–Rosser 定理，类型（sort）不与 Π 类型 β 相等。所以带类型的闭正规项只能是类型（sort）、Π 类型或抽象。类型（sort）和 Π 类型的类型都是类型（sort），而$\Pi q{:}*.\,q$是一个不是类型（sort）的正规项。由 Church–Rosser 定理（@thm:ulc-church-rosser），不同的正规项不 β 相等，所以$n = \lambda q{:}B.\,m$。生成性和 Π-单射性（@lem:dept-pts-basic）给出$q : * \vdash m : q$，其中$m$是正规的。同样，$m$不是类型（sort）、Π 类型或抽象，因为后三者的类型是类型（sort）或 Π 类型。所以由上面的说明，$m$是带参数的变量，而唯一的变量是$q$，它的类型$*$不是 Π 类型。因此$m = q$，而它的类型$*$不与$q$ β 相等。这就得到了矛盾。
:::

## 运行悖论

第 7 章的检验器`examples/F7/dept`把一个系统的类型（sort）、公理和规则作为数据（@alg:dept-pts）。只有一个类型`*`和公理`* : *`时，它就是 λ*；有三个类型时，它就是 λU⁻。`univ`写出@eq:univ-hurkens-defs的定义，给结果标注类型，并按正规序归约，同时限制步数。

::: algorithm alg:univ-hurkens (带 Type : Type 的 Hurkens 项) {lean="none: the algorithm runs the reduction of the term of Hurkens, which is not written as a term in Lean"}
输入：步骤的极限$N$，以及轨迹的步长$K$。输出：项的类型、每$K$步的项大小，以及运行如何结束。

1. 展开$P$的定义，形成一个闭合表达式。
2. 用 @alg:dept-pts 在 λ* 和 λU⁻ 中推断 $P$ 的类型，并在构造算术中尝试该过程。
3. 约简$P$中最左侧最外层的β-红ex，最多约简$N$次。每经过$K$步，打印$P$的节点数。
4. 停在正常形式，或在$N$步之后。
:::

第3步和第4步是`Hurkens`的循环，其中`Step`收缩一个红化子：

```go file=examples/F7/univ/hurkens.go region=univ-hurkens
for n := 1; n <= limit; n++ {
    u, ok := Step(t)
    if !ok {
        return append(out, fmt.Sprintf("normal form after %d steps", n-1))
    }
    t = u
    if n%report == 0 {
        out = append(out, fmt.Sprintf("step %d: size %d", n, Size(t)))
    }
}
return append(out, fmt.Sprintf("no normal form within %d steps", limit))
```

`univ -hurkens 20000 -every 1000`开始

```text
λ*: paradox : Π(q : *). q (size 2553)
λU⁻: paradox : Π(q : Type0). q
λC: Π(X : *). (((X → *) → *) → X) → (X → *) → * does not fit *
step 1000: size 19175
step 2000: size 26083
```

以`step 20000: size 79239`和`no normal form within 20000 steps`结束。在λU⁻中，程序为$*$、$\square$和$\triangle$分别写入`Type0`、`Type1`和`Type2`。构造算术拒绝$\sigma$将$s : U$应用于$U$自身的情形：其中$X$遍历$*$的类型，而$U$是一种类型。@fig:univ-loop描绘了运行过程。通过@thm:univ-girard，没有任何界限是足够的。

::: figure fig:univ-loop {fig=f7-univ-loop width=1.0}
跳棋在 Hurkens 术语上的运行情况（`* : *`）。坐标轴表示 β 步和术语的节点数量，每 1000 步一个刻度。规模从 2553 开始，最终达到 79239，途中仅有小幅下降。右下角的方框记录了该术语在 λ* 和 λU⁻ 中的类型，但在构造算术中失败。
:::

## Lean 中的一个形式

lean 没有“所有类型”的类型，但可以采用塔斯基风格的宇宙（@sec:univ-hierarchy）来发挥作用。假设一个类型 `V : Type` 包含每个类型 `Type` 的代码，带有解码函数 `El` 以及映射 `enc` 和 `dec`，它们在某一侧互为逆操作。那么，命题 @thm:univ-hurkens 的证明在将 `El (code A)` 替换为 `A` 后依然成立，并证明了该命题。

```lean
def HurkensStatement : Prop :=
  ∀ (V : Type) (El : V → Type) (code : Type → V)
    (enc : ∀ A, A → El (code A)) (dec : ∀ A, El (code A) → A),
    (∀ A a, dec A (enc A a) = a) → False
```

兰兰对`UT := ∀ X : V, (P (P (El X)) → El X) → P (P (El X))`取`P X := X → Prop`，并设定`U := El (code UT)`。方程@eq:univ-sigma-tau随即用`h`进行改写，其余部分依照上述证明。Lean 4.36.0 接受该证明，且`#print axioms`报告它不依赖任何公理。因此，没有任何`Type`类型的类型能容纳`Type`类型的所有代码。

::: check chk:univ-girard-paradox
1. 在 λ* 中，$\Pi q{:}*.\,q$的类型是什么？为什么这种类型的闭合项能产生每个类型 $A : *$的项？
2. 构造演算缺少λU⁻的哪一条规则？Hurkens 的项中哪个类型需要这条规则？
:::
