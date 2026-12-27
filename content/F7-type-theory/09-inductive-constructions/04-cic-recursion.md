---
title: 递归器与受守卫的定点
---

Lean 和 Coq 对同一个问题给出两种回答：内核可以接受哪些递归定义？Lean 的内核只认识递归器，前端把每个定义编译成递归器（@prop:indt-compile）。Coq 的内核有一个一般的定点`fix`和一个模式匹配`match`；当递归调用通过语法检验时，它就接受这个定点。在 Coq 中，加法对第二个参数递归，写作：

```text
fix add (n m : nat) {struct m} : nat := match m with O => n | S k => S (add n k) end
```

在对`add n k`进行`k`的调用时，涉及了`m`的一部分。

::: definition def:cic-guard (守卫条件) {lean="none: the terms in Lean have no fixpoints and no match"}
取一个固定点 $\mathrm{fix}\,f\,(x_1 : A_1) \cdots (x_k : A_k) : B := t$，使用递归论证 $x_i$，其中 $A_i$ 是一个归纳类型 $T\,\vec{p}$。取一个关于 `match` 在 $x_i$ 上或在结构上比 $x_i$ 更小的项上的分支。该分支中绑定到递归参数的变量在结构上比 $x_i$ 更小，且该变量应用到参数后也如此。当 $t$ 中每个 $f$ 的出现都至少应用了 $i$ 个参数，且其第 $i$ 个参数在结构上比 $x_i$ 更小时，该固定点满足 **守卫条件**。当其第 $i$ 个参数是某个构造器应用到参数时，固定点才将其体替换为自身，其中 $f$ 被固定点所替代。
:::

一个随时展开的定点会无限展开，即使它受守卫。有了这一限制，每次展开之后都紧跟一个对构造函数的`match`，结果中的递归调用都作用于该构造函数的各部分。@fig:cic-guard展示了一个通过检查的定点和一个未通过的定点。

::: figure fig:cic-guard {fig=f7-cic-guard width=1.0}
的两个不动点`nat`。上图中，`add`在`k`上调用自身，而`match`在`m`上的`S k`分支中绑定了它，因此该调用通过了守卫。下图中，`f`在`S k`上调用自身，而`m`并不包含`f 1`，内核因而拒绝了它。若没有守卫，
:::

::: proposition prop:cic-recursor-guard (递归器与受守卫的定点) {lean="none: the terms in Lean have no fixpoints and no match"}
1. 对于每个无索引的可接受归纳类型$T$，$T.\mathrm{rec}$可由受守卫的定点和`match`定义，其ι规则通过转换成立。
2. 反之，每个满足 Giménez 守卫条件的定点都可以只用递归器写出 [@gimenez1995]。
:::

::: proof
第 1 部分。设
$$ R = \lambda \vec{p}\,M\,\vec{f}.\,\mathrm{fix}\,r\,(t : T\,\vec{p}) : M\,t := \mathrm{match}\,t\,\mathrm{with}\,\big(c_j\,\vec{a} \Rightarrow f_j\,\vec{a}\,h_{l_1} \cdots h_{l_q}\big)_j, \qquad h_l = \lambda \vec{y}.\,r\,(a_l\,\vec{y}). $$
每次递归调用都在$a_l\,\vec{y}$上进行，其中该变量绑定在`match`对$t$的某个分支中，并应用到参数，所以该定点受守卫。在$c_j\,\vec{a}$处，定点展开到其主体，`match`选出$c_j$的分支。这给出$f_j\,\vec{a}\,h_{l_1} \cdots h_{l_q}$以及$h_l = \lambda \vec{y}.\,R\,\vec{p}\,M\,\vec{f}\,(a_l\,\vec{y})$，正是@def:indt-recursor的ι规则的右边。第 2 部分是 [@gimenez1995] 的定理，这里给出而不证明。它的翻译像`brecOn`在@prop:indt-compile中那样，构造一张给出参数所有部分值的表，并从表中读取每个递归调用。
:::

Giménez 还证明，为马丁-洛夫类型论提出的守卫条件对构造演算不够，并修改了这些条件 [@gimenez1995]。两种方法都保持规范化，但原因不同。递归器是由固定ι规则给出的常量，所以规范化证明只需处理它一次，如 Werner 的定理。定点每次都是新的项，守卫是对语法的检验，所以一种形式能通过的定义，在与之转换相等的另一种形式中可能不通过。定点允许嵌套模式和经由其他函数的调用，例如嵌套类型上的`List.map`。递归器使内核保持小，前端必须生成`brecOn`或`WellFounded.fix`项。Lean 选择了这条路线，以信任一份简短的规则清单。
