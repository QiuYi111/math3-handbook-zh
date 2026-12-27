---
title: 小核
---

Go 包`examples/F7/cic`用自然数表示宇宙层，检查@def:cic-judgement的演算。它使用`examples/F7/dept`的项和解析器，加入常量，并使用`examples/F7/indt`的解析器读取归纳声明；严格正性检查也使用它的解析器。它写出显式列出所有参数的递归子，一如 Lean 的内核所做的那样。@fig:cic-kernel显示了数据的流动。

::: figure fig:cic-kernel {fig=f7-cic-kernel width=1.0}
核的数据流。声明被解析，并对照@def:cic-inductive检查，然后它的类型构造子、构造子和递归器进入环境。定义被检查后连同它的高度进入环境。判断$t : A$通过推导检查，推导调用弱头正规化和可转换性检验，两者都读取环境。
:::

::: algorithm alg:cic-kernel (构造演算的核)
输入：良构环境$\mathcal{E}$、上下文$\Gamma$和项$t$。输出：$t$的一个类型，或第一个失败的规则，并打印每个判断。

1. 若$t = \mathrm{Sort}\,u$，则返回$\mathrm{Sort}\,(u+1)$。
2. 若$t$是$\Gamma$中的变量，返回它的类型。若$t$是$\mathcal{E}$中的常量，打印并返回它的类型；递归器$T.\mathrm{rec}.\{u\}$得到把动机取为$\mathrm{Sort}\,u$的@def:cic-inductive的类型。
3. 若$t = \Pi x{:}A.B$，求$A$的层级$u$和$B$的层级$v$（加上$x : A$），并返回$\mathrm{Sort}\,(\mathrm{imax}(u, v))$。
4. 若$t = \lambda x{:}A.b$，检查$A$有排序；在$x : A$下推导出$b$的类型$B$，并返回$\Pi x{:}A.B$。
5. 若$t = f\,a$，则将$f$的类型通过@alg:cic-whnf化为$\Pi x{:}A.B$，推导出$a$的类型$A'$，用@alg:cic-defeq检验$A' \equiv A$，并返回$B[x := a]$。

为检查$t : A$，找出$A$的排序，推导出$t$的一个类型，并检验它与$A$可转换。添加声明时，依次检验@def:cic-inductive的五个条件。添加定义$c : A := d$时，检查$d : A$，然后给$c$一个高度，等于$d$中所有定义的最大高度加一。
:::

::: lean alg:cic-kernel
:::

第 5 步是核唯一比较类型的地方，位于`kernel.go`的`cic-infer-app`区域。

::: algorithm alg:cic-whnf (弱头正规形)
输入：项$t$。输出：满足$t \twoheadrightarrow t'$的项$t'$，其头部不是可归约式，以及步骤列表。

1. 把$t$拆成头部$h$和参数$a_1, \dots, a_n$。
2. 若$h$是 λ 项且$n \ge 1$，走一个 β 步，然后转到第 1 步。
3. 若$h$是定义，用一个 δ 步展开它，然后转到第 1 步。在不做头部 δ 的变体中（@alg:cic-defeq使用这一变体），跳过这一步。
4. 若$h$是$T.\mathrm{rec}$且参数足够，就把大前提化为弱头正规形。若它是$T$的构造子$c_j$并应用于它的全部参数，就走@def:indt-recursor的 ι 步，然后转到第 1 步。
5. 否则返回 $t$。
:::

::: lean alg:cic-whnf
:::

::: algorithm alg:cic-defeq (带步骤输出的可转换性检验) {lean="none: only the answer yes is proved correct; that the answer no means the terms are not convertible needs confluence, which is not yet in Lean"}
输入：两个项$a$和$b$。输出：是否$a \equiv b$，以及所用的步骤列表。

1. 若$a$和$b$在绑定变量改名意义下相等，返回 yes。
2. 把两者都化为不做头部 δ 的弱头正规形。
3. 若两个头部都是定义，展开高度较大的那个；若高度相等，两者都展开。若头部是同一个定义，先逐个比较参数，只有比较失败时才展开。若只有一个头部是定义，展开它。转到第 2 步。
4. 比较各部分：两个排序比较层级；两个 Π 类型或两个 λ 项比较定义域和体；两个头部分别是同一变量或常量的应用，比较参数。若一侧是 λ 项$\lambda x{:}A.c$，另一侧是不是 λ 项的项$f$，就比较$c$与$f\,x$，这是 η。否则回答 no。
:::

先展开高度较大的定义，就是 Lean 的惰性 δ 归约。对于`double 2 ≡ Nat.add 2 2`，其中`double n`定义为`Nat.add n n`，核展开`double`，走一个 β 步，两边就相等了。它打印步骤`δ double, β`，从不展开`Nat.add`。函数`Conv`在`defeq.go`的`cic-conv`区域运行这些步骤。

本章的环境包含`Nat`、`Bool`、`Eq`、`List`、`Vec`、`TF`，定义`Nat.add`如@eq:cic-add所示，以及`double`。对于`Nat`，核会打印

```text
inductive Nat : Type
  constructor Nat.zero : Nat
  constructor Nat.succ : Nat → Nat
  recursor Nat.rec.{1} : Π(motive : Nat → Type). motive 0 → (Π(n : Nat). motive n → motive (Nat.succ n)) → Π(t : Nat). motive t
```

其中，数字$k$表示将`Nat.succ`作用于`Nat.zero`共$k$次。将隐含的参数显式写出，并以`Sort u`替代`Type`后，`Nat.rec`的类型即为 Lean 4.36.0 中由`#print Nat.rec`所给出的类型，该类型也列出了两个 ι 规则。

::: proposition prop:cic-nat-add (n + 0 = n 的可转换性)
在本章的环境中，$\lambda (n : \mathrm{Nat}).\,\mathrm{Eq.refl}\,\mathrm{Nat}\,n : \Pi (n : \mathrm{Nat}).\,\mathrm{Eq}\,\mathrm{Nat}\,(\mathrm{Nat.add}\,n\,0)\,n$，核接受它，并给出下面的追踪。若用$\mathrm{Nat.add}\,0\,n$代替$\mathrm{Nat.add}\,n\,0$，核会拒绝这个判断。
:::

::: proof
核从最内层判断向外打印：

```text
      Eq.refl : Π(α : Type). Π(x : α). Eq α x x
      Nat : Type
    Eq.refl Nat : Π(x : Nat). Eq Nat x x
  Eq.refl Nat n : Eq Nat n n
λ(n : Nat). Eq.refl Nat n : Π(n : Nat). Eq Nat n n
Π(n : Nat). Eq Nat n n ≡ Π(n : Nat). Eq Nat (Nat.add n 0) n by δ Nat.add, β, β, ι Nat.rec
⊢ λ(n : Nat). Eq.refl Nat n : Π(n : Nat). Eq Nat (Nat.add n 0) n
```

每条规则对应一个@def:cic-judgement：两次常量、两次应用、λ，以及最后的转换规则，并附有证明$\mathrm{Nat.add}\,n\,0 \equiv n$的步骤。对于第二个判断，推导出的类型相同，转换测试在$\mathrm{Nat.rec}\,(\lambda \_.\,\mathrm{Nat})\,0\,(\lambda (k\,\mathit{ih} : \mathrm{Nat}).\,\mathrm{Nat.succ}\,\mathit{ih})\,n$与$n$之间进行。第一个是递归子，其主要前提是变量$n$，所以两者都是弱头范式，但头不同，测试结果为否。
:::

::: lean prop:cic-nat-add
:::

@fig:cic-trace把迹画成一棵树。没有 η 规则时，这两个项是不同的范式，因此根据@thm:cic-confluence的第一部分，它们不可转换，第二个判断不成立。内核停下，并给出消息`Π(n : Nat). Eq Nat n n ≢ Π(n : Nat). Eq Nat (Nat.add 0 n) n`。命题仍然成立，可以通过归纳法证明：含有$\mathrm{Nat.rec}.\{0\}$和`Eq.rec`的项证明了它，内核在 65 行迹中接受了它。在 Lean 中，`example (n : Nat) : n + 0 = n := rfl`被接受，而`0 + n`则因类型不匹配而失败。

::: figure fig:cic-trace {fig=f7-cic-trace width=1.0}
内核在$n + 0 = n$上的迹。判断树从叶节点往上读：两个常量、两个应用和一个 λ。在根节点，转换规则改变类型，转换测试的步骤为 δ、β、β 和 ι。
:::

::: proposition prop:cic-kernel-sound (内核是可靠的)
如果内核接受了环境$\mathcal{E}$的声明，并且接受了$t : A$，那么$\mathcal{E}$良构，且$\mathcal{E}; \cdot \vdash t : A$成立。
:::

::: proof
首先，@alg:cic-whnf的每一步都是$\to$的一步。@alg:cic-defeq每次回答“是”，都源于绑定名称下的相等、来自$\to$的步骤、各部分上的同余，或来自 η。因此，每当测试回答“是”时，$a \equiv b$成立。接下来，对@alg:cic-kernel的调用进行归纳：在$\Gamma$中为$t$返回的类型$B$，给出$\mathcal{E}; \Gamma \vdash t : B$。出现的上下文都是良构的，因为只有在$A$具有类型之后，才添加绑定$x : A$。第 1 至第 3 步是类型、变量、常量和 Π 的规则。第 4 步中，根据类型的类型性，体的类型$B$要么是类型，要么具有类型，因此$\Pi x{:}A.B$具有类型，λ 规则适用。第 5 步中，$f$的类型转换为$\Pi x{:}A.B$，$a$的类型转换为$A$。根据主体归约，Π 类型具有类型，两次使用转换规则和应用规则，得到$f\,a : B[x := a]$。检查$t : A$时，再加上一次转换规则的使用，先找到$A$的类型。对于环境，每个定义在进入之前都会检查。每个声明只有在以下情况下才被接受：前导和构造子具有类型；严格正性在统一参数下成立，按`indt.Positive`检查；并且层级满足条件 5。因此该声明是可容许的。
:::

::: lean prop:cic-kernel-sound
:::

逆命题是完备性：内核接受每个成立的判断。完备性需要规范化，以保证每次调用都会结束；而 Lean 不满足完备性，如@sec:cic-limits所示。

::: check chk:cic-kernel
1. 内核为`double 2 ≡ 4`打印哪些步骤？
2. 两个头的定义相同，为什么内核还在展开前比较参数？
:::
