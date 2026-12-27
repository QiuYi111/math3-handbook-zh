---
title: 层级表达式
---

像`List`这样的声明应该同时在所有宇宙中成立。Lean 给它一个层级变量`List.{u} : Type u → Type u`，并用这些变量上的表达式来计算类型的宇宙。本节定义这些表达式，给出把Π类型放入其宇宙的规则，并判定在所有变量取值下，一个表达式何时不大于另一个。

## 层级与 imax

::: definition def:univ-level (层级表达式)
**层级表达式**是语法中的一个项，
$$ l ::= 0 \mid u \mid l + 1 \mid \max\,l\,l \mid \mathrm{imax}\,l\,l, $$
其中$u$遍历层级变量。数词$n$表示$0 + 1 + \cdots + 1$。赋值$\rho$把每个变量映到一个自然数，$[\![l]\!]_\rho$是$l$的值，其中$\max$和$\mathrm{imax}$按@def:univ-imax中的方式理解。当对每个赋值$\rho$都有$[\![l]\!]_\rho \le [\![m]\!]_\rho$时，我们写$l \le m$；当$l \le m$且$m \le l$时，我们写$l \equiv m$。
:::

::: lean def:univ-level
:::

Lean 把层级$l$的宇宙写作`Sort l`，因此`Prop`是`Sort 0`，`Type u`是`Sort (u + 1)`。在 Lean 的类型论中，两个类型`Sort l`和`Sort m`定义相等，当且仅当$l \equiv m$[@carneiro2019]；每当比较两个类型时，内核都用层级的正规形式来检验这一点。新操作是`imax`。

::: definition def:univ-imax (i 的最大值)
对于自然数$a$和$b$，设$\mathrm{imax}\,a\,b = 0$若$b = 0$，且$\mathrm{imax}\,a\,b = \max\,a\,b$若$b \ge 1$。Lean 通过如下规则定义Π型。
$$ \dfrac{\Gamma \vdash A : \mathrm{Sort}\,u \qquad \Gamma, x : A \vdash B : \mathrm{Sort}\,v}{\Gamma \vdash \Pi x{:}A.\,B : \mathrm{Sort}\,(\mathrm{imax}\,u\,v)}. $$
:::

::: lean def:univ-imax
:::

在闭合的层级上，按照@def:dept-pts的意义，这条规则是一个纯类型系统，其类型为$\mathrm{Sort}\,n$，公理为$\mathrm{Sort}\,n : \mathrm{Sort}\,(n + 1)$，规则为$(\mathrm{Sort}\,m, \mathrm{Sort}\,n, \mathrm{Sort}\,(\mathrm{imax}\,m\,n))$。@fig:univ-imax给出了该运算的表格。

::: figure fig:univ-imax {fig=f7-univ-imax width=1.0}
$a, b \in \{0, 1, 2, 3\}$的$\mathrm{imax}\,a\,b$表。$b = 0$列全是零，用蓝色画出：以`Prop`为结果的Π类型是命题。其他列与$\max\,a\,b$一致。右侧是 Lean 的三种类型及其层级：`ℕ → Prop`在$\mathrm{imax}\,1\,1 = 1$，`∀ n : ℕ, n = n`在$\mathrm{imax}\,1\,0 = 0$，`∀ α : Type, α → α`在$\mathrm{imax}\,2\,1 = 2$。
:::

::: proposition prop:univ-imax-prop (最大值与命题)
对所有自然数$a$和$b$：

1. $\mathrm{imax}\,a\,b = 0$ 当且仅当 $b = 0$；
2. 若$b \ge 1$，则$\mathrm{imax}\,a\,b = \max\,a\,b$；并且$\mathrm{imax}\,a\,b \le \max\,a\,b$在所有情况下都成立。

一个Π型是命题，当且仅当它的余域是命题。当余域是一个类型时，该Π型处在定义域和余域两者的类型论宇宙中较大的那个宇宙里。
:::

::: proof
如果$b = 0$，那么$\mathrm{imax}\,a\,b = 0 \le \max\,a\,b$。如果$b \ge 1$，那么$\mathrm{imax}\,a\,b = \max\,a\,b \ge b \ge 1$。这就给出了两部分。对于定义域为$A : \mathrm{Sort}\,u$、余域为$B : \mathrm{Sort}\,v$的Π型，第一部分说明$\mathrm{imax}\,u\,v = 0$当且仅当$v = 0$，第二部分说明当$v \ge 1$时，该Π型的层级是$\max\,u\,v$。
:::

::: lean prop:univ-imax-prop
:::

## 判定约束

当 Lean 检查一个声明时，会遇到层级之间的约束。一个定义要求其主体的宇宙等于所声明的宇宙；而`Sort l`中归纳类型的一个构造子，若带有$l \ge 1$，则要求每个参数的宇宙至多为$l$。这些约束必须对变量的所有取值都成立。变量可以取无穷多个值，但下面的结论把检查归约到有限种情形。

::: algorithm alg:univ-levels (比较层级表达式)
输入：关于变量$u_1, \dots, u_n$的层级表达式$l$和$m$。输出：$l \le m$是否成立，每种情形输出一行追踪信息。

1. 对变量集$Z$的每一种，考虑$Z$中的变量取 0、其余变量取至少 1 的情形。
2. 在这种情形下，把$l$和$m$写成$\max(c, u_{i_1} + k_1, \dots, u_{i_r} + k_r)$，其中各个$u_{i_j}$互不相同且都在$Z$之外。$Z$中的变量给出常数 0，$l + 1$把每一部分和常数都加 1，$\max$对每个变量保留较大的部分。如果$m$的形式是$0$，则表达式$\mathrm{imax}\,l\,m$的值为$0$，否则为$\max\,l\,m$。如果某一部分$u + k$满足$k + 1 \ge c$，就去掉$c$。
3. 比较$\max(c, \dots)$（即$l$）与$\max(d, \dots)$（即$m$）。第一个形式的每一部分$u + k$，都需要第二个形式的某个部分$u + k'$满足$k' \ge k$；而$c$需要$d \ge c$，或者第二个形式的某个部分$u + k'$满足$k' + 1 \ge c$。
4. 如果每种情形下步骤 3 都成功，就返回“是”。
:::

::: lean alg:univ-levels
:::

::: theorem thm:univ-level-decidable (层级约束是可判定的)
@alg:univ-levels可判定$l \le m$。因此层级表达式之间的关系$l \le m$和$l \equiv m$都是可判定的。
:::

::: proof
在情形$Z$中，对该情形下的每个赋值$\rho$，步骤 2 所得形式的值都与原表达式的值相同；这可对表达式作归纳来证明。对于$\mathrm{imax}\,l\,m$，$m$的形式是$0$，或者含有某一部分$u + k$或某个常数$c \ge 1$。第一种情形下，$m$的值为 0；其余情形下，它的值至少为 1，因为在该情形中$u \ge 1$成立。所以步骤 2 的规则与@def:univ-imax一致。去掉$c$不会改变值，因为$u + k \ge k + 1 \ge c$。

如果步骤 3 成功，那么在每种情形的每个$\rho$下，第一种形式的每一部分都不超过第二种形式的某一对应部分，因此该处有$l \le m$。假设步骤 3 失败。如果某一部分$u + k$找不到满足$k' \ge k$的部分$u + k'$，就令$u = N$，并把$Z$之外的其余变量都设为 1。此时第一种形式至少为$N + k$，第二种形式至多为一个常数与$N + k - 1$中的较大者；如果$u$不存在，则至多为一个常数。当$N$足够大时，就得到$[\![l]\!]_\rho > [\![m]\!]_\rho$。如果$c$不成立，就把$Z$之外的所有变量都设为 1：第一种形式至少为$c$，而第二种形式为$\max(d, 1 + k'_1, \dots) < c$。因此，$l \le m$成立当且仅当在全部$2^n$种情形中步骤 3 都成功。
:::

::: lean thm:univ-level-decidable
:::

步骤 3 的检查是在`examples/F7/univ`中用`leq`实现的：

```go file=examples/F7/univ/levels.go region=univ-levels
func leq(a, b Norm) bool {
    for u, k := range a.Off {
        if k2, ok := b.Off[u]; !ok || k2 < k {
            return false
        }
    }
    if a.C == 0 || b.C >= a.C {
        return true
    }
    for _, k := range b.Off {
        if k+1 >= a.C {
            return true
        }
    }
    return false
}
```

`univ -leq "max u v" -than "imax u v"`会打印四种情形和结论。情形$u \ge 1$、$v = 0$不成立，因为$\max\,u\,0 = u$而$\mathrm{imax}\,u\,0 = 0$。

```text
u≥1 v≥1: max(u, v) ≤ max(u, v) yes
u=0 v≥1: v ≤ v yes
u≥1 v=0: u ≤ 0 no
u=0 v=0: 0 ≤ 0 yes
max u v ≤ imax u v: false
```

另一个方向在每种情形下都成立，这就是@prop:univ-imax-prop的第 2 部分，只是推广到带变量的情形。@fig:univ-constraints展示了程序在一组约束上的运行情况。Lean 内核用自己的一套范式来比较层级，不划分情形。我们采用划分情形的方法，因为它的证明很短。

::: figure fig:univ-constraints {fig=f7-univ-constraints width=1.0}
水平约束的图形以及@alg:univ-levels的判断结果。从$l$指向$m$的每条箭头都提出问题$l \le m$。蓝色箭头对所有值都成立：$u \le u + 1$、$\mathrm{imax}\,u\,v \le \max\,u\,v$和$1 \le \max\,1\,(u + 1)$。橙色箭头均不成立，每条箭头旁标注了其失效的情况：$\max\,u\,v \le \mathrm{imax}\,u\,v$在$u = 1$处失效，$v = 0$在$2 \le \max\,1\,(u + 1)$处失效，$u = 0$处失效。
:::

## 宇宙多态性

带有层级变量的声明是一族声明，层级每取一组值，就对应其中一个声明。这就是**宇宙多态性**。Lean 在声明名的后面列出它的变量：`List.{u}`，`ULift.{r, s}`。使用这个常量时要选择层级；如果用户没有写，Lean 就用合一求出这些层级。

::: proposition prop:univ-polymorphism (多态声明的实例) {lean="none: no kernel with level parameters is defined in Lean"}
设内核接受带有层级变量$u_1, \dots, u_n$的声明`c : A := t`。那么对任意层级表达式$l_1, \dots, l_n$，把$u_i := l_i$同时代入$A$和$t$所得的实例也会被接受。
:::

::: proof
设$\theta$为代换$u_i := l_i$。对赋值$\rho$，令$\rho'$把$u_i$映到$[\![l_i]\!]_\rho$，其余变量取它们在$\rho$下的值。对层级表达式作归纳可得$[\![k\theta]\!]_\rho = [\![k]\!]_{\rho'}$。类型规则有四处涉及层级：`Sort k : Sort (k + 1)`、@def:univ-imax的Π规则、常量的实例$d.\{\vec{k}\}$，以及检查$k \equiv k'$和$k \le k'$。前两处与$\theta$可交换。$d.\{\vec{k}\}$的类型，就是把$d$的类型中的变量换成$\vec{k}$后得到的类型；而$\theta$把它映到$d.\{\vec{k}\theta\}$的类型，因为两次代换可以复合。对所有赋值都成立的检查在$\rho'$处也成立，所以其实例在$\rho$处对每个$\rho$都成立。因此，$\theta$把$t$的推导中的每一步都映成同一条规则的一步。
:::

声明的变量是参数，不是项。Lean 中没有对层级进行量化的类型，`∀ u, Sort u`不是类型。哈珀和波拉克说明了检查器如何推断这类参数，并求解它们之间的约束[@harper1991]。

::: check chk:univ-levels
1. 计算$\mathrm{imax}\,3\,0$、$\mathrm{imax}\,0\,3$和$\mathrm{imax}\,u\,(v + 1)$。
2. $\max\,u\,u \equiv u$成立吗？$\mathrm{imax}\,u\,u \equiv u$成立吗？
:::
