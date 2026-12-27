---
title: 答案与解法
---

## 自我检测

::: answer chk:stlc-rules
1. 当$\Gamma = x : o, y : o \to o$时，
$$ \dfrac{\dfrac{\dfrac{\dfrac{}{\Gamma \vdash y : o \to o}\ \mathrm{var} \quad \dfrac{}{\Gamma \vdash x : o}\ \mathrm{var}}{\Gamma \vdash y x : o}\ {\to}\mathrm{E}}{x : o \vdash \lambda y{:}o \to o.y x : (o \to o) \to o}\ {\to}\mathrm{I}}{\vdash \lambda x{:}o.\lambda y{:}o \to o.y x : o \to (o \to o) \to o}\ {\to}\mathrm{I} $$
2. 只有第二个。第一个中，${\to}\mathrm{E}$需要$x : A \to o$和$x : A$，而上下文给$x$的是唯一的类型$o \to o$。于是$A \to o = o \to o$给出$A = o$，而$A = o \to o$合起来给出$o = o \to o$。第二个的推导过程是：var、var、${\to}\mathrm{E}$给出$f x : o$在$f : o \to o, x : o$中，然后是${\to}\mathrm{I}$。第三个中，内层的$\lambda x$绑定了体中的$x$。上下文要求变量各不相同，所以要把变量改名为$\lambda x{:}o.\lambda x'{:}o \to o.x'$；改名后体的类型是$o \to o$，因此整个项的类型是$o \to (o \to o) \to o \to o$，而不是$o \to (o \to o) \to o$。
3. $M = \lambda x{:}o \to o.x$.
:::

::: answer chk:stlc-properties
1. 设$\vdash \lambda x.\lambda y.x y(y x) : C$。@prop:stlc-generation的第3部分用两次，得到$x : A, y : B \vdash x y(y x) : D$。第2部分给出$x y$和$y x$的类型，再用一次第2部分和第1部分，就得到$A = B \to E$用于$x y$，以及$B = A \to F$用于$y x$，其中$E$和$F$是某些类型。于是$A = (A \to F) \to E$，而$A$会成为自身的一部分，正如同@prop:stlc-no-omega的证明中那样。这样的类型不存在。
2. 项$(\lambda x.x)(\lambda y.y)$也有主类型$\alpha \to \alpha$：参数取某个类型$A \to A$，函数取类型$(A \to A) \to A \to A$。这两个项的类型相同，都是所有类型$A \to A$，所以这一步不会使集合变大。
3. 在情形$M = \lambda y.P$下，$y \notin \operatorname{FV}(N)$使$M[x := N] = \lambda y.P[x := N]$成立，不需要按@def:ulc-substitution做改名；$y \notin \operatorname{dom}(\Gamma)$使$\Gamma, y : C$成为一个上下文，在其中$N$按@prop:stlc-weakening保持其类型。
:::

::: answer chk:stlc-inference
1. 以$t_1$代$x$，以$t_2$代$y$，以$t_3$代$y x$，得$\tau = t_1 \to t_2 \to t_3$和$E = \{ t_2 = t_1 \to t_3 \}$。第五步将$t_1 \to t_3$代$t_2$，主类型为$t_1 \to (t_1 \to t_3) \to t_3$，重命名为$\alpha \to (\alpha \to \beta) \to \beta$。
2. 是：把$o$代入$\alpha$和$\beta$。否：$\alpha \to \beta \to \alpha$是$\alpha \to (\beta \to \alpha)$，把它与$(o \to o) \to (o \to o)$匹配需要$\alpha = o \to o$和$\alpha = o$。否：一个类型的实例中，原子的出现次数不少于该类型本身，而$\alpha \to \alpha$只有两次，不是三次。
3. 第五步，在出现检查处（occurs check）。方程是$t_1 = t_2 \to t_3$、$t_2 = t_1 \to t_4$和$t_3 = t_4 \to t_5$。第一个方程把$t_2 \to t_3$代入$t_1$，第二个方程变成$t_2 = (t_2 \to t_3) \to t_4$，两边都有$t_2$。
:::

::: answer chk:stlc-weak
1. $\delta(o \to o \to o) = 3$、$\delta((o \to o) \to o) = 3$和$\delta(N_{o \to o}) = 4$，因为$N_{o \to o} = N \to N$和$\delta(N) = 3$。
2. 这一步得到$(\lambda z{:}o.z)\,y$，这是一个新的可归约式，属于情形3：体$x y$含有子项$x\,y$，而$Q = \lambda z{:}o.z$是一个抽象。它的度为$\delta(o \to o) = 2$，小于被约去的可归约式的度$\delta((o \to o) \to o) = 3$。
3. 度最大的最左可归约式，其参数中可能还有另一个同度的可归约式；这一步会按该变量的出现次数，把这个可归约式各复制一份。于是数$n$增加，而这一对数值不会减少。@exr:stlc-creation给出了一个例子。
:::

::: answer chk:stlc-tait
1. 设$N \in \mathrm{Red}_o = \mathrm{SN}$。$(\lambda x.x) N$的归约中，各步发生在$N$内部，或者至多有一次发生在根处，得到一个$N$的归约结果；此后的步骤都是$N$的某个归约结果的步骤。由于$N$及其归约结果都在SN中，$(\lambda x.x) N$的每个归约都是有限的。所以$(\lambda x.x) N \in \mathrm{Red}_o$，且$\lambda x.x \in \mathrm{Red}_{o \to o}$。
2. 是：$\lambda x.x x$是正规的，所以它在$\mathrm{SN} = \mathrm{Red}_o$中。否：$\lambda x.x x \in \mathrm{SN} = \mathrm{Red}_o$，而$(\lambda x.x x)(\lambda x.x x) = \Omega$不在SN中。
3. 对$A$用CR1得到$N \in \mathrm{SN}$，所以$\nu(N)$存在。对$A$用CR2得到$N' \in \mathrm{Red}_A$。
:::

::: answer chk:stlc-expressive
1. $\mathit{zero}\,\overline{0} \to_\beta \lambda f.\lambda x.\overline{0}\,(\lambda y.x)\,(f x) \to_\beta \lambda f.\lambda x.(\lambda x'.x')(f x) \to_\beta \lambda f.\lambda x.f x = \overline{1}$，经过$3$步，省略类型标注。以及$\mathit{zero}\,\overline{2} \to_\beta \lambda f.\lambda x.\overline{2}\,(\lambda y.x)\,(f x)$，它归约到$\lambda f.\lambda x.(\lambda y.x)((\lambda y.x)(f x))$，再归约到$\lambda f.\lambda x.x = \overline{0}$。
2. 它把$\lambda y.f x$作用于$x$，共$n$次。当$n = 0$时，结果是$x$；当$n \ge 1$时，结果是$f x$。所以它是这样一个函数：在$0$处取$0$，在其他地方取$1$，即扩展多项式$\operatorname{ifzero}(n, 0, 1)$。
3. 一个数有两$\lambda$在它的根部，而$\lambda f{:}o \to o.f$只有一个。它与$\overline{1} = \lambda f{:}o \to o.\lambda x{:}o.f x$η-相等，且η-约化为它。
:::

## 练习题

::: solution exr:stlc-first-types
1. 用$\Gamma = x : o \to o, y : o$：var 给出$\Gamma \vdash x : o \to o$和$\Gamma \vdash y : o$，${\to}\mathrm{E}$给出$\Gamma \vdash x y : o$，${\to}\mathrm{I}$两次得出判断。
2. 设$\Gamma = x : o, f : o \to o \to o$：var 给出$\Gamma \vdash f : o \to o \to o$和$\Gamma \vdash x : o$，${\to}\mathrm{E}$给出$\Gamma \vdash f x : o \to o$，${\to}\mathrm{E}$再配合$\Gamma \vdash x : o$给出$\Gamma \vdash f x x : o$，${\to}\mathrm{I}$用两次得到该判断。
3. 由$\Gamma = g : (o \to o) \to o$：var 给出$\Gamma, z : o \vdash z : o$，${\to}\mathrm{I}$给出$\Gamma \vdash \lambda z{:}o.z : o \to o$。var 给出$\Gamma \vdash g : (o \to o) \to o$，${\to}\mathrm{E}$给出$\Gamma \vdash g(\lambda z{:}o.z) : o$，${\to}\mathrm{I}$给出判定。
4. 不可推导。最后一条规则将是${\to}\mathrm{I}$，由$x : o \to o \vdash x x : o$推出，而后者又来自${\to}\mathrm{E}$以及$x : A \to o$和$x : A$。@prop:stlc-generation的第1部分使两种类型均成为$o \to o$，因此得到$A = o$，继而得到$A = o \to o$，这是不可能的。命令`stlc`输出`(→E) x needs an argument of type o, but x has type o → o`。
:::

::: solution exr:stlc-typable
1. $\alpha \to (\alpha \to \beta) \to \beta$.
2. $((\alpha \to \alpha) \to \beta) \to \beta$.
3. $(\alpha \to \alpha \to \beta) \to \alpha \to \beta$：$x$的两个参数都是$y$，所以它们具有同一类型。
4. 没有类型：子项$z z$没有类型（@prop:stlc-no-omega）。@alg:stlc-infer在$z z$的等式$t_3 = t_3 \to t_4$处未通过出现检查。其归约结果$\lambda y.y$具有类型$\alpha \to \alpha$。
5. $\alpha \to \beta \to \beta$.

命令`stlc -infer`输出这些类型和错误信息。
:::

::: solution exr:stlc-twice
1. $\overline{0} : \alpha \to \beta \to \beta$、$\overline{1} : (\alpha \to \beta) \to \alpha \to \beta$以及$\overline{2}$和$\overline{3}$都具有$(\alpha \to \alpha) \to \alpha \to \alpha$。在$\overline{1}$中，函数$f$仅被应用一次，因此其返回值的类型与输入参数的类型之间没有关联。在$\overline{2}$中，$f$的值再次作为$f$的参数出现，而$f(f x)$的定义使两个类型相等。
2. $\mathit{twice}\,\mathit{twice}$的主类型是$(\alpha \to \alpha) \to \alpha \to \alpha$。在它的推导中，第二个副本的类型是$N_\alpha = (\alpha \to \alpha) \to \alpha \to \alpha$，第一个副本的类型是$N_{\alpha \to \alpha} = ((\alpha \to \alpha) \to \alpha \to \alpha) \to (\alpha \to \alpha) \to \alpha \to \alpha$，正如@sec:stlc-weak中$2_{o \to o}\,2_o$的情形。在 Curry 风格中，一个项可以同时具有这两种类型；在 Church 风格中，两个副本是不同的项。
:::

::: solution exr:stlc-church-s
$S_{A,B,C} = \lambda x{:}A \to B \to C.\lambda y{:}A \to B.\lambda z{:}A.x z(y z)$的类型是$(A \to B \to C) \to (A \to B) \to A \to C$，$K_{A,B} = \lambda x{:}A.\lambda y{:}B.x$的类型是$A \to B \to A$。对于$S K K : A \to A$，取$C = A$。第一个$K$必须具有类型$A \to B \to A$，第二个必须具有类型$A \to B$，所以$B$必须是第二个$K$的箭头类型$B' \to A$，即$K_{A,B'}$。所以
$$ S_{A,\,B' \to A,\,A}\;K_{A,\,B' \to A}\;K_{A,\,B'} : A \to A $$
对每一种类型$B'$。对于$A = B' = o$，命令`go run ./F7/stlc/cmd/stlc '(λx:o->(o->o)->o.λy:o->o->o.λz:o.xz(yz))(λx:o.λy:o->o.x)(λx:o.λy:o.x)'`输出一个推导，其第一行即结论，以`: o → o`结尾。
:::

::: solution exr:stlc-expansion
1. $(\lambda x.\lambda y.y)(\lambda z.z z) \to_\beta \lambda y.y$，类型为$\alpha \to \alpha$。该项有子项$z z$，所以根据@prop:stlc-no-omega，它没有类型。
2. 归约结果$(\lambda x.x)(\lambda x.x)$的类型是$\alpha \to \alpha$，两个副本分别位于$(\alpha \to \alpha) \to \alpha \to \alpha$和$\alpha \to \alpha$。该项有子项$i\,i$，所以它没有类型：在归约步骤之前，两个副本是一个参数，只有一种类型。
3. 对$P$归纳，对所有$\Gamma$和$B$同时成立。若$P = x$，则$\Gamma \vdash Q : B$，所以由@prop:stlc-unique-type得$B = A$，var 给出$\Gamma, x : A \vdash x : A$。若$P = y \ne x$，弱化给出$\Gamma, x : A \vdash y : B$。若$P = P_1 P_2$或$P = \lambda y{:}C.P_1$，把$y$改名为与$x$和$\operatorname{dom}(\Gamma)$都不同的名字，@prop:stlc-generation的第 2、3 部分就拆解$P[x := Q]$的推导。归纳假设（第二种情形中把$Q$弱化为$\Gamma, y : C$）在含$x : A$的语境中，对$P$的各部分给出相同的判断。规则${\to}\mathrm{E}$或${\to}\mathrm{I}$把它们组合起来。然后${\to}\mathrm{I}$和${\to}\mathrm{E}$给出$\Gamma \vdash (\lambda x{:}A.P) Q : B$。情形$P = x$要用@prop:stlc-unique-type，而它在 Curry 风格中不成立；正是这里，第 1、2 部分得以避开这一限制。
:::

::: solution exr:stlc-skk
$x$、$y$、$z$在$S$中的变量分别是$t_1$、$t_2$、$t_3$，三个应用分别得到$t_4$、$t_5$、$t_6$。第一个$K$具有$t_7$和$t_8$，应用$S K$得到$t_9$；第二个$K$具有$t_{10}$和$t_{11}$，整个项得到$t_{12}$。方程为
$$ \begin{gathered} t_1 = t_3 \to t_4, \quad t_2 = t_3 \to t_5, \quad t_4 = t_5 \to t_6, \\ t_1 \to t_2 \to t_3 \to t_6 = (t_7 \to t_8 \to t_7) \to t_9, \quad t_9 = (t_{10} \to t_{11} \to t_{10}) \to t_{12}. \end{gathered} $$
命令`go run ./F7/stlc/cmd/stlc -infer '(λx.λy.λz.xz(yz))(λx.λy.x)(λx.λy.x)'`输出它们和$15$步合一过程，最后以`type α → α`结束。过程中，它把$(t_7 \to t_8) \to t_7 \to t_7$赋给$t_9$，即$S K$的类型；然后把$t_{10}$赋给$t_7$，把$t_{11} \to t_{10}$赋给$t_8$，把$t_{10} \to t_{10}$赋给$t_{12}$。整个项的类型是$\tau(M) = t_{12}$，所以其类型为$t_{10} \to t_{10}$，命令输出为`α → α`。所以第一个$K$用于类型$t_{10} \to (t_{11} \to t_{10}) \to t_{10}$，第二个用于$t_{10} \to t_{11} \to t_{10}$，正如@exr:stlc-church-s中$A = t_{10}$和$B' = t_{11}$的情形。
:::

::: solution exr:stlc-weak-trace
两个可归约表达式（redex）的函数类型都是$(o \to o) \to o \to o$，所以度都为$3$：一个是根，其函数为$\lambda x{:}o \to o.\lambda y{:}o.x(x y)$；另一个是路径`a`上的参数$(\lambda z{:}o \to o.z)(\lambda w{:}o.w)$。命令`stlc -weak`输出

```text
0   (3,2)  contract degree 3 at "a"  (λx.λy.x(xy))((λz.z)(λw.w))
1   (3,1)  contract degree 3 at ""  (λx.λy.x(xy))(λw.w)
2   (2,2)  contract degree 2 at "ba"  λy.(λw.w)((λw.w)y)
3   (2,1)  contract degree 2 at "b"  λy.(λw.w)y
4   (0,0)  normal  λy.y
```

位于`a`的可归约表达式从根节点右侧开始，最先被归约。根处的归约按@lem:stlc-created的情形 3 生成两个度为$2$的可归约表达式，因为$x$两次出现在函数位置。经过$4$步，正规形为$\lambda y{:}o.y$。如果先归约根，结果是$\lambda y{:}o.((\lambda z.z)(\lambda w.w))(((\lambda z.z)(\lambda w.w))\,y)$，其中有两个度为$3$的可归约表达式，所以这一对仍为$(3, 2)$，不会下降。
:::

::: solution exr:stlc-closed-normal
如同证明@lem:stlc-closed-normal时一样，正规项是抽象，或在语境中有$m \ge 0$和$y$的$y\,Q_1 \cdots Q_m$，因为应用到参数的抽象是可归约表达式（redex）。在每一部分中，迄今绑定的变量类型都是$o$；但第 2、3 部分中的$f$是最后绑定的，此时剩余类型为$o$。所以只要剩余类型是箭头类型，项$y\,Q_1 \cdots Q_m$就会具有类型$o$，因此该项是抽象。这就是每个项在其类型最外层每有一个箭头，就以一个 λ 开头的原因。

1. 该项是$\lambda x{:}o.\lambda y{:}o.Q$，其中$Q$是正规的，在$x : o, y : o$中具有类型$o$。$Q$的头部具有类型$o$，所以$m = 0$，而$Q$是$x$或$y$。这些项是$\lambda x{:}o.\lambda y{:}o.x$和$\lambda x{:}o.\lambda y{:}o.y$。
2. 该项是$\lambda f{:}o \to o.Q$，其中$Q$在$f : o \to o$中具有类型$o$。于是$Q = f\,Q_1$，其中$Q_1$在同一语境中仍具有类型$o$；而最短的这样的$Q$会给出一个更短的项。所以不存在这样的项。第三章把这一点表述为$(o \to o) \to o$没有证明。
3. 该项是$\lambda x{:}o.\lambda f{:}o \to o.Q$，其中$Q$在$x : o, f : o \to o$中具有类型$o$，所以$Q = x$或$Q = f\,Q_1$，且$Q = f^n x$。这些项是$\lambda x{:}o.\lambda f{:}o \to o.f^n x$（对$n \ge 0$），即数字，但参数顺序相反。
:::

::: solution exr:stlc-infer-combinators
对于$C$，用$t_1, t_2, t_3$表示$x, y, z$，用$t_4, t_5$表示$x z$和$x z y$，方程为$t_1 = t_3 \to t_4$和$t_4 = t_2 \to t_5$，类型为$(t_3 \to t_2 \to t_5) \to t_2 \to t_3 \to t_5$。对于$B$，用$t_4$表示$y z$，用$t_5$表示$x(y z)$，方程为$t_2 = t_3 \to t_4$和$t_1 = t_4 \to t_5$。命令输出

| 项 | 主类型 |
| --- | --- |
| $S K$ | $(\alpha \to \beta) \to \alpha \to \alpha$ |
| $K I$ | $\alpha \to \beta \to \beta$ |
| $C$ | $(\alpha \to \beta \to \gamma) \to \beta \to \alpha \to \gamma$ |
| $B$ | $(\alpha \to \beta) \to (\gamma \to \alpha) \to \gamma \to \beta$ |
| $\lambda x.\lambda y.x(\lambda z.y)$ | $((\alpha \to \beta) \to \gamma) \to \beta \to \gamma$ |

$S K$的类型是$K I$的类型的实例，把$\alpha \to \beta$代入$\alpha$，把$\alpha$代入$\beta$。两个项都归约为返回第二个参数的项，但$S K$把它的第一个参数应用到第二个参数上，因此对第一个参数要求更多。其他类型之间都不是实例关系。实例的原子出现次数至少一样多，所以只有原子出现次数不多于它的类型才可能更一般。要把后三个中的每一个与$\alpha \to \beta \to \beta$或$(\alpha \to \beta) \to \alpha \to \alpha$匹配，都要求一个变量等于两个不同的类型。在后三个中，$C$和$B$的类型各有 6 个原子出现。所以，只有当代入给每个变量都代入了原子，其中一个才是另一个的实例；而这保持形状，但它们的形状不同。$\lambda x.\lambda y.x(\lambda z.y)$的类型有 5 个原子出现，所以它是唯一可能比另两个之一更一般的类型。它的第一个参数类型是$(\alpha \to \beta) \to \gamma$，而$C$和$B$的第一个参数类型以变量$\alpha \to \beta \to \gamma$和$\alpha \to \beta$开头。代入必须使箭头$\alpha \to \beta$等于那个变量，但没有代入能做到。
:::

::: solution exr:stlc-tower-count
命令如下：用`N`表示$2_o$的类型$(o \to o) \to o \to o$，$3_o$如@sec:stlc-weak所示，命令是`stlc -weak '(λf:N.λx:o->o.f(fx))(λf:o->o.λx:o.f(f(fx)))'`等。它们给出

| 项 | 步数 | 首对 | 正规形 |
| --- | --- | --- | --- |
| $2_{o \to o}\,3_o$ | $6$ | $(4,1), (3,2), (3,1), (2,3)$ | $\overline{9}$ |
| $3_{o \to o}\,2_o$ | $10$ | $(4,1), (3,3), (3,2), (3,1)$ | $\overline{8}$ |
| $3_{o \to o}\,3_o$ | $16$ | $(4,1), (3,3), (3,2), (3,1)$ | $\overline{27}$ |

以及$3^2 = 9$、$2^3 = 8$和$3^3 = 27$。第一步生成的度为$3$的可归约表达式个数，等于第一个数字中$f$的出现次数。之后的度为$2$的各轮分别有$3$、$6$、$12$步：项$3_{o \to o}\,2_o$的值比$2_{o \to o}\,3_o$小，但归约过程更长。
:::

::: solution exr:stlc-lean-numerals
下面的文件已使用 Lean 4 检查。

```lean
def Num (α : Type) := (α → α) → α → α

def num {α : Type} : Nat → Num α
  | 0 => fun _ x => x
  | n + 1 => fun f x => f (num n f x)

def two {α : Type} : Num α := fun f x => f (f x)
def four {α : Type} : Num α := fun f x => f (f (f (f x)))

example : two (α := Nat → Nat) two = (four : Num Nat) := rfl
example : (two : Num Nat) = num 2 := rfl

def pow {α : Type} (m : Num (α → α)) (n : Num α) : Num α := m n

example : pow (num 3) (num 2) = (num 8 : Num Nat) := rfl
example : pow (num 2) (num 3) = (num 9 : Num Nat) := rfl

def toNat (n : Num Nat) : Nat := n Nat.succ 0

example : toNat (pow (num 3) (num 3)) = 27 := rfl

#reduce two (α := Nat → Nat) two
```

最后一行输出`fun x x_1 => x (x (x (x x_1)))`，即数字$4$。函数`pow`从两种类型的数字计算出$n^m$，正如@sec:stlc-weak中$2_{o \to o}\,2_o$所做的那样；@sec:stlc-expressive表明，没有一个项能在单一类型上做到这一点。项`two (α := Nat) two`会报错：参数`two`的类型是`Num ?m.1`，但第一个`two`要求类型为`Nat → Nat`的参数。这正是$2_o\,2_o$没有类型这一事实：在单一类型上，数字不能被应用到一个数字上。
:::

::: solution exr:stlc-strengthening
对$\Gamma \vdash M : A$的推导式进行归纳，可同时对所有$\Gamma$和$A$证明该结论。对于 var，$\Gamma'$是$x : A$。对于${\to}\mathrm{E}$，在$M = P Q$下，归纳假设在$\Gamma$中给$P$和$Q$定型，同时考虑它们的自由变量。这两部分都包含在$\Gamma'$中，因为$\operatorname{FV}(P Q) = \operatorname{FV}(P) \cup \operatorname{FV}(Q)$，所以@prop:stlc-weakening的第2部分和${\to}\mathrm{E}$给出$\Gamma' \vdash P Q : A$。对于${\to}\mathrm{I}$，在$M = \lambda x.P$下，有$A = B \to C$和$x \notin \operatorname{dom}(\Gamma)$，其中，归纳假设在$\Gamma, x : B$的一部分中给$P$定型，而该部分包含在$\Gamma', x : B$中，因为$\operatorname{FV}(P) \subseteq \operatorname{FV}(\lambda x.P) \cup \{ x \}$。第2部分和${\to}\mathrm{I}$给出$\Gamma' \vdash \lambda x.P : B \to C$。
:::

::: solution exr:stlc-unify-size
1. 令$t_1, t_2$对应$y, f$，$t_3, t_4$对应$f y$和$f y y$，则相关方程为$t_2 = t_1 \to t_3$和$t_3 = t_1 \to t_4$，类型是$t_1 \to (t_1 \to t_1 \to t_4) \to t_4$，即$\alpha \to (\alpha \to \alpha \to \beta) \to \beta$。项$D$有$2$个抽象、$2$个应用和$3$个变量，所以它的大小为$7$。项$M_k$包含$\lambda x$、$k$个$D$的副本、$k$个应用和变量$x$，所以它的大小为$1 + 7k + k + 1 = 8k + 2$。
2. 设$A_0 = \alpha$和$A_{j + 1} = (A_j \to A_j \to \gamma_{j + 1}) \to \gamma_{j + 1}$，并引入新变量$\gamma_j$。一个$D$的副本具有类型$t \to (t \to t \to t') \to t'$，并带有各自的$t$和$t'$，所以将它作用于一个类型为$A_j$的项时，得到类型$A_{j + 1}$。因此，$M_k$的主类型是$\alpha \to A_k$。$A_j$中原子的个数$a_j$满足$a_0 = 1$和$a_{j + 1} = 2 a_j + 2$，所以$a_k = 3 \cdot 2^k - 2$，而$M_k$的类型有$3 \cdot 2^k - 1$个原子，这与该项的大小$8k + 2$不同。把相等的部分共享后看作一个图，该类型的规模与$k$成线性关系。
3. 命令`stlc -infer`对$\alpha \to (\alpha \to \alpha \to \beta) \to \beta$给出$M_1$，对$\alpha \to (((\alpha \to \alpha \to \beta) \to \beta) \to ((\alpha \to \alpha \to \beta) \to \beta) \to \gamma) \to \gamma$给出$M_2$，对$M_3$给出一个具有$23$个原子的类型，这与公式对$k = 1, 2, 3$所述一致：$5$、$11$和$23$。
:::

::: solution exr:stlc-creation
1. $M$有两个可归约式，两者函数的类型都是$N$，所以两者的度都是$3$：$3_o(2_o\,x)$位于路径`b`，$2_o\,x$位于路径`ba`。这一对是$(3, 2)$。
2. 最左边的一个位于`b`。收缩它得到$\lambda x{:}o \to o.\lambda y{:}o.(2_o\,x)((2_o\,x)((2_o\,x)\,y))$，其中包含三个度为$3$的可归约式$2_o\,x$。这一对是$(3, 3)$。
3. 设$R$是度为$d$的可归约式，其度最大，且其内部没有度为$d$的可归约式。度为$d$的其他可归约式位于$R$之外，或者包含$R$，因此每个都只有一个剩余项，且度为$d$。$R$内部的可归约式的剩余项度数都低于$d$，根据@lem:stlc-created，新产生的可归约式也是如此。因此$n$减少一，@thm:stlc-weak-normalization证明的其余部分不变。$R = (\lambda x.P) Q$内部的可归约式从$R$的第一个符号右侧开始。因此，若$R$是从最右侧开始的度为$d$的可归约式，则其内部没有度为$d$的可归约式。
:::

::: solution exr:stlc-products
1. 每种新形式都是某条规则的结论，因此生成过程可以扩展：从$\Gamma \vdash \operatorname{fst} \langle M, N \rangle : A$可得到$\Gamma \vdash \langle M, N \rangle : A \times B$，进而得到$\Gamma \vdash M : A$，这就是主体归约的新情形。$\operatorname{snd}$的情形相同，并且在序对或投影内部的归约步骤使用归纳假设。
2. CR1：若$M$有无限归约，就会得到$\operatorname{fst} M \in \mathrm{Red}_A \subseteq \mathrm{SN}$的一条无限归约。CR2：若$M \to M'$，则$\operatorname{fst} M \to \operatorname{fst} M'$，并且适用于$A$的CR2也适用。CR3：若$M$是中性项，则它不是序对，所以$\operatorname{fst} M$的一步归约项是形如$\operatorname{fst} M'$的项，其中$M \to M'$；这些项都属于$\mathrm{Red}_A$，而适用于$A$的CR3给出$\operatorname{fst} M \in \mathrm{Red}_A$。$\operatorname{snd}$的情况同样成立。原有的证明仍然成立，因为把一个既不是抽象也不是序对的项作为函数应用，不会在根部形成可归约式。
3. 用CR3并对$\nu(M) + \nu(N)$作归纳，证明$\operatorname{fst} \langle M, N \rangle \in \mathrm{Red}_A$：它的一步归约项是$M$，以及形如$\operatorname{fst} \langle M', N \rangle$和$\operatorname{fst} \langle M, N' \rangle$的项。$\operatorname{snd}$的情况同样成立。这给出了@thm:stlc-tait中的${\times}\mathrm{I}$情形；$\mathrm{Red}_{A \times B}$的定义给出了${\times}\mathrm{E}_1$和${\times}\mathrm{E}_2$的情形；而@thm:stlc-strong-normalization如前所述成立。
:::

::: solution exr:stlc-extended
省略类型后，有$\mathit{add}\,\overline{m}\,\overline{n} \twoheadrightarrow_\beta \lambda f.\lambda x.f^m(f^n x) = \overline{m + n}$和$\mathit{mul}\,\overline{m}\,\overline{n} \twoheadrightarrow_\beta \lambda f.\lambda x.(\lambda x.f^n x)^m x \twoheadrightarrow_\beta \overline{m n}$。项$\mathit{zero}\,\overline{n}$在$\overline{1}$时是$n = 0$，否则是$\overline{0}$；而$\mathit{nz}\,\overline{n}$恰好相反（@chk:stlc-expressive）。

写出$\lambda \vec{n}$，即$\lambda n_1{:}N \cdots \lambda n_k{:}N$。对规则作归纳：每个扩展多项式$f$都有一个项$F$来定义它。常量为$\lambda \vec{n}.\overline{0}$和$\lambda \vec{n}.\overline{1}$，投影为$\lambda \vec{n}.n_i$。若$F$和$G$分别定义$f$和$g$，则$\lambda \vec{n}.\mathit{add}\,(F \vec{n})\,(G \vec{n})$定义$f + g$，因为$=_\beta$是同余关系；用同样的方式，$\mathit{mul}$给出$f \cdot g$。对于规则3，有$\operatorname{ifzero}(f, g, h) = \mathit{zero}(f) \cdot g + \mathit{nz}(f) \cdot h$，项$\lambda \vec{n}.\mathit{add}\,(\mathit{mul}\,(\mathit{zero}\,(F \vec{n}))\,(G \vec{n}))\,(\mathit{mul}\,(\mathit{nz}\,(F \vec{n}))\,(H \vec{n}))$定义它。这些项都具有类型$N \to \cdots \to N \to N$。
:::

::: solution exr:stlc-tait1967
CR1至CR3对$\mathbb{N}$成立，就像对原子一样；对箭头类型也如前所述成立。这是因为新的中性项不是抽象：把一个中性项$M$应用于$N$不会在根部形成可归约式。对$n \in \mathrm{SN}$而言，项$0$和$S\,n$都在$\mathrm{SN} = \mathrm{Red}_{\mathbb{N}}$中。

一个项$n \in \mathrm{SN}$只有有限多个归约结果，因为每个项只有有限多个一步归约项，而且从$n$出发的归约树没有无限路径；因此由柯尼希引理可知，这棵树是有限的。对于这样的$n$（类型为$\mathbb{N}$），设$\ell(n)$为$n$的某个归约项开头处$S$的最大个数。若$n \to n'$，则$\ell(n') \le \ell(n)$，因为$n'$的归约项也是$n$的归约项。若$n = S\,m$，则$\ell(m) < \ell(n)$，因为$m \to^* m'$给出$S\,m \to^* S\,m'$。这一步不需要合流性。按字典序对序对$(\ell(n), \nu(a) + \nu(g) + \nu(n))$作归纳，证明$R_A\,a\,g\,n \in \mathrm{Red}_A$。该中性项，因此由CR3，只需证明它的一步归约项都属于$\mathrm{Red}_A$。在$a$、$g$或$n$内部的归约步骤使这三个项仍可由CR2归约，不增大$\ell(n)$，并且降低总和，所以归纳假设适用。若$n = 0$，在根部的归约步骤得到$a \in \mathrm{Red}_A$。若$n = S\,m$，在根部的归约步骤得到$g\,m\,(R_A\,a\,g\,m)$。这里$m \in \mathrm{SN}$且$\ell(m) < \ell(n)$，所以归纳假设给出$R_A\,a\,g\,m \in \mathrm{Red}_A$；进而$g\,m \in \mathrm{Red}_{A \to A}$且$g\,m\,(R_A\,a\,g\,m) \in \mathrm{Red}_A$。这里需要第一个分量：$\nu(m) = \nu(S\,m)$，所以总和从$R_A\,a\,g\,(S\,m)$到$R_A\,a\,g\,m$并没有下降。

于是@thm:stlc-tait的证明多了三种情形：$0$、$S\,n$和$R_A\,a\,g\,n$，每一种都由归纳假设和上述事实得出；而@thm:stlc-strong-normalization如前所述成立。吉拉尔用这种形式证明了系统T的强规范化[@girard1989，第7章]。
:::

::: solution exr:stlc-milner
1. 当$\Gamma = i : \forall \alpha.\alpha \to \alpha$时，var 规则给$i$提供两个实例$(\alpha \to \alpha) \to \alpha \to \alpha$和$\alpha \to \alpha$，而${\to}\mathrm{E}$给出$\Gamma \vdash i\,i : \alpha \to \alpha$。由于$\vdash \lambda x.x : \alpha \to \alpha$，并且$\alpha$在空上下文中不是自由变量，所以 let 规则给出$\vdash \operatorname{let} i = \lambda x.x \operatorname{in} i\,i : \alpha \to \alpha$。
2. 设$A$是$N$的主类型，且$\sigma = \forall \vec{\alpha}.A$。若该 let 项具有类型$B$，则每次对$x$使用 var 规则，都得到$N$的一个类型的实例，因此得到$N$的一个类型。在每个位置放上一个$N$的推导，就得到$\vdash M[x := N] : B$。反过来，若$\vdash N : A'$且$\vdash M[x := N] : B$，则每个$N$的副本都具有一个类型，该类型是$A$的实例；如@exr:stlc-expansion的第3部分那样，把这些副本替换为$x$，就得到$x : \sigma \vdash M : B$。然后 let 规则给出该判断。当$x$不出现在$M$中时，需要假设$\vdash N : A'$。
3. 对于变量，W 会取它类型格式的一个新实例。对于$\lambda x$和用于应用的情形，W 的做法与@alg:stlc-infer相同，但会一次性完成合一。对于$\operatorname{let} x = N \operatorname{in} M$，它找到代换$s_1$和$N$的类型$A$，把$A$中不在$s_1(\Gamma)$里自由出现的变量进行泛化，然后继续在$s_1(\Gamma), x : \forall \vec{\alpha}.A$中处理$M$。
:::
