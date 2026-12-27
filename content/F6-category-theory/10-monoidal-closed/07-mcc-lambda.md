---
title: 笛卡尔闭范畴与λ演算
---

把两个数相加的程序是带两个自由变量的项$x + y$。简单类型$\lambda$-演算写出这样的项，并通过$\lambda$-抽象用它们构造函数。本节把每个带自由变量的项读作笛卡尔闭范畴中的态射，把每个抽象读作转置。

## 类型与项

固定一组基本类型$o, o', \dots$。类型由三条规则从它们构造：$1$是类型，对类型$A$和$B$，积$A \times B$和函数类型$A \to B$也是类型。上下文$\Gamma = x_1 : A_1, \dots, x_n : A_n$列出不同变量及其类型。项及其类型由这些规则得到，其中$\Gamma \vdash t : B$读作“$t$在上下文$\Gamma$中具有类型$B$”。

1. 每个$x_i$的类型是$A_i$，空对$\langle\rangle$的类型是$1$。
2. 如果$s : A$和$t : B$，那么$\langle s, t \rangle : A \times B$。如果$t : A \times B$，那么$\operatorname{fst} t : A$和$\operatorname{snd} t : B$。
3. 若$s : A \to B$且$t : A$，则应用$s \, t$的类型为$B$。
4. 若$\Gamma, x : A \vdash t : B$，则$\Gamma \vdash \lambda x. t : A \to B$。

演算既有项也有等式。$\beta$规则$(\lambda x. t) \, s = t[s / x]$把$x$替换为$s$，而$\eta$规则$\lambda x. g \, x = g$在$x$不在$g$中自由出现时成立。对有规则$\operatorname{fst} \langle s, t \rangle = s$、$\operatorname{snd} \langle s, t \rangle = t$和$\langle \operatorname{fst} p, \operatorname{snd} p \rangle = p$，且每个类型为$1$的项等于$\langle\rangle$。

## 项作为态射

设$\mathcal{C}$是笛卡尔闭范畴，对每个基本类型有对象$[o]$。令$[1] = 1$、$[A \times B] = [A] \times [B]$和$[A \to B] = [B]^{[A]}$。上下文给出积$[\Gamma] = [A_1] \times \dots \times [A_n]$，空上下文的积是$1$。对规则归纳，项$\Gamma \vdash t : B$给出态射$[t] \colon [\Gamma] \to [B]$：
$$ [x_i] = \pi_i , \qquad [\langle s, t \rangle] = \langle [s], [t] \rangle , \qquad [\operatorname{fst} t] = \pi_1 \circ [t] , \qquad [s \, t] = \operatorname{ev} \circ \langle [s], [t] \rangle , \qquad [\lambda x. t] = \widehat{[t]} . $$ {#eq:mcc-interpretation}
这里$\langle\rangle$对应态射$[\Gamma] \to 1$，$\operatorname{snd}$类似于$\operatorname{fst}$。在最后一个公式中，$[t]$是态射$[\Gamma] \times [A] \to [B]$，其转置（@eq:mcc-transpose）是态射$[\Gamma] \to [B]^{[A]}$。

在$\mathsf{Set}$中，态射$[t]$是从自由变量的值计算$t$的值的映射。@fig:mcc-lambda画出上下文$y : B$中的项$\lambda x. f(x, y)$。

::: figure fig:mcc-lambda {fig=f6-mcc-lambda width=0.95}
作为笛卡尔闭范畴中的态射，术语$\lambda x. f(x, y)$及其在$\mathsf{Set}$中的取值。（a）在上下文$y : B, x : A$中，术语$f(x, y)$是态射$[f(x, y)] \colon B \times A \to C$。在上下文$y : B$中，术语$\lambda x. f(x, y)$是它的转置$B \to C^A$，即虚线箭头。（b）对于$A = \{0, 1\}$、$B = \{0, 1, 2\}$、$C = \{0, 1\}$和$f(x, y) = x + y \bmod 2$，表格列出了每个$y$对应的映射$\lambda x. f(x, y) \colon A \to C$，即在$0$和$1$处的取值对所成的映射。程序对所有$a$和$y$检验$\beta$规则，并对所有$64$的映射$g \colon B \to C^A$检验$\eta$规则。
:::

微积分的方程在每个笛卡尔闭范畴中都成立。证明用到代入规则$[t[s / x]] = [t] \circ \langle 1_{[\Gamma]}, [s] \rangle$，它由对$t$的归纳法推出。

::: proposition prop:mcc-beta-eta ($\beta$和$\eta$法则成立) {lean="none: Mathlib has no simply typed lambda calculus, no substitution of terms and no interpretation of terms in a cartesian closed category"}
设 $\Gamma, x : A \vdash t : B$、$\Gamma \vdash s : A$ 和 $\Gamma \vdash g : A \to B$。则 $[(\lambda x. t) \, s] = [t[s / x]]$，且 $[\lambda x. g \, x] = [g]$。
:::

::: proof
由@eq:mcc-interpretation和@eq:mcc-transpose可知，
$$ [(\lambda x. t) \, s] = \operatorname{ev} \circ \langle \widehat{[t]}, [s] \rangle = \operatorname{ev} \circ (\widehat{[t]} \times 1_{[A]}) \circ \langle 1_{[\Gamma]}, [s] \rangle = [t] \circ \langle 1_{[\Gamma]}, [s] \rangle , $$
这就是$[t[s / x]]$。在上下文$\Gamma, x : A$中，项$g$是$[g] \circ \pi_1$，因此$[g \, x] = \operatorname{ev} \circ \langle [g] \circ \pi_1, \pi_2 \rangle = \operatorname{ev} \circ ([g] \times 1_{[A]})$。它的转置是$[g]$，由@eq:mcc-transpose中的唯一性可知。
:::

关于配对和关于$1$的规则，由乘积与终对象的定义成立。因此，规则证明相等的项给出相等的态射。

## 证明、程序与态射

把类型读作命题：$A \times B$读作“$A$且$B$”，$A \to B$读作“$A$推出$B$”，$1$读作“真”。于是项的规则就变成这些联结词的自然演绎规则，而上下文$\Gamma$中类型为$B$的一个项，就是从假设$\Gamma$推出$B$的证明。这种证明与程序的对应归功于Curry和Howard。Lambek补上了第三个方面：证明与程序都是笛卡尔闭范畴中的态射。

Lambek的结果有两个方向[@lambek1986]。在满足上述等式的意义下，类型与项构成以基本类型为基的笛卡尔闭范畴，它给出的到$\mathcal{C}$的函子就是解释$t \mapsto [t]$。反过来，每个笛卡尔闭范畴都有内语言，其类型是它的对象，其项是它的态射。因此，项的一个等式在所有笛卡尔闭范畴中成立，当且仅当这些规则能证明它。

每个直觉代数都是笛卡尔闭范畴，其中任意两个对象之间至多有一个态射。此时$[A \to B] = [A] \Rightarrow [B]$，而一个项只表明$[\Gamma] \le [B]$：证明被遗忘，只保留可证性。

## 类型理论与 Lean {#sec:mcc-link-f7 link=F7,F4}

本节将本章与F7和F4联系起来，其余部分不依赖于此内容。

F7讲述带简单类型的$\lambda$演算，其类型为@def:stlc-type，上下文为@def:stlc-context，类型判断为@def:stlc-typing。它的规则就是本节中关于函数类型的规则。F7随后加入配对，并陈述Curry–Howard对应（@thm:cuho-curry-howard），使用@def:cuho-proof-term的证明项。解释@eq:mcc-interpretation把这些证明项送到每个笛卡尔闭范畴的态射，@prop:mcc-beta-eta则表明相等的项给出相等的态射。

兰兰是带有许多更多类型构造的带类型的$\lambda$-演算。F4 引入了其函数类型（@def:typ-function-type），并以两种方式书写具有两个参数的函数（@ex:typ-two-ways）：作为作用于对的函数，以及作为返回函数的函数。Mathlib 有类型之间的双射（@thm:mcc-set-ccc）对应于（`Equiv.curry`）。

```lean
example (A B C : Type) : (A × B → C) ≃ (A → B → C) := Equiv.curry A B C

example (A B C : Type) : (A × B → C) ≃ (A → B → C) :=
  ⟨fun f a b => f (a, b), fun g p => g p.1 p.2, fun _ => rfl, fun _ => rfl⟩
```

第二个证明写出@alg:mcc-curry中的两个映射。在Lean中，$\beta$规则和$\eta$规则由定义成立，因此`rfl`证明它们互为逆。

::: check chk:mcc-lambda
1. 在上下文$y : B$中，把态射$[B] \times [A] \to [A] \times [B]$的转置作为所求的态射$[\lambda x. \langle x, y \rangle] \colon [B] \to ([A] \times [B])^{[A]}$，并在$\mathsf{Set}$中描述它。
2. 在上下文$x : A, y : B$中，计算$[\operatorname{fst} \langle x, y \rangle]$，并检验它等于$[x]$。
3. 在He​yting代数$\{0, 1\}$中，对$[A]$和$[B]$的全部四种取值，计算类型$A \to (B \to A)$的$[\lambda x. \lambda y. x]$。
:::
