---
title: 答案与解法
---

## 自我检测

::: answer chk:ulc-rules
1. 该函数是$\lambda x.\, 2x + 1$。把它作用于$4$，得到$(\lambda x.\, 2x + 1)\, 4$，再做一步β得到$2 \cdot 4 + 1$，算完算术后就是$9$。
2. $\lambda x.\, \lambda y.\, \lambda z.\, x + y z$.
3. 一步得到$\lambda y.\, 5 - y$，这个函数用$5$减去它的参数。
:::

::: answer chk:ulc-terms
1. $(\lambda x.(\lambda y.((x y) x)))$。它的树有两个$\lambda$节点、两个应用节点和三个叶子，所以它的大小是$7$。
2. $\{ y, z \}$。第一个$y$是自由的；$y$在$\lambda y.y z$中是约束的；$z$是自由的；$x$是约束的。
3. 不：自由变量是$\{ y \}$和$\{ x \}$，且 α-等价的项有相同的自由变量（@prop:ulc-alpha）。是：在两个项中，内层的$\lambda$都约束最后一个变量，且两者都翻译为$\lambda.\lambda.0$。
:::

::: answer chk:ulc-substitution
1. 第5条适用，因为$z$在$z w$中是自由的。$z', z'', \dots$中第一个不是$x$且不在$\{ x, z, w \}$中的项是$z'$，所以结果是$\lambda z'.z w z'$。
2. $y(\lambda x.x)$。第一个$x$是自由的，并被替换。第二个是约束的，且第3条在$\lambda x$处停止。
3. 第3条，因为$x \notin \operatorname{FV}(y)$。结果是$\lambda y.y$。
:::

::: answer chk:ulc-de-bruijn
1. $\lambda.\lambda.0\,1$ 和 $\lambda.\lambda.1\,(1\,0)$。
2. $\lambda x.\lambda y.y(x y)$.
3. 在$\lambda$之下，截止值为$2$，因此$0$和$1$保持不变，而$2$变为$4$：结果是$\lambda.0\,1\,4$。
:::

::: answer chk:ulc-beta-eta
1. $(\lambda x.\lambda y.y x)\,a\,(\lambda z.z) \to_\beta (\lambda y.y a)(\lambda z.z) \to_\beta (\lambda z.z)a \to_\beta a$.
2. 是：它是一个$\lambda x.M x$，包含$M = \lambda y.y$和$x \notin \operatorname{FV}(M)$，其约化结果为$\lambda y.y$。其中的β步得到相同的项。否：$\lambda x.f x x$需要$M = f x$，而$x$在$f x$中是自由的。
3. 它弱规范化，因为$K I \Omega \to_\beta (\lambda y.\lambda x.x)\,\Omega \to_\beta \lambda x.x$。它不强规范化，因为收缩$\Omega$又会得到$K I \Omega$，永远如此。
:::

::: answer chk:ulc-confluence
1. 这个项有两个可约项，根和$(\lambda z.z)w$。它的并行归约结果是它本身、$(\lambda x.y)w$和$y$；同时收缩两个可约项也得到$y$，因为根的步骤会删去参数。完全展开是$y[x := w] = y$。
2. 不对。项$\lambda x.f x$有一个η步，变为$f$。取这个步骤两次，分别为$M \to_\eta N_1$和$M \to_\eta N_2$，使用$N_1 = N_2 = f$。项$f$没有步骤，因此没有$P$具有$f \to_\eta P$。
3. 一个项可能没有归约式，如$\Omega$所示。该命题指出，归约式的个数是$0$或$1$。
:::

::: answer chk:ulc-strategies
1. $K I \Omega \to_\beta (\lambda y.\lambda x.x)\,\Omega \to_\beta \lambda x.x$按正常顺序求值。应用顺序也先走这一步，因为$K I$是最左边的、最内层的可约项，然后它永远把$\Omega$收缩成它自己。
2. $(\lambda z.z)w((\lambda y.y)((\lambda z.z)w))$，然后 $w((\lambda y.y)((\lambda z.z)w))$，然后 $w((\lambda z.z)w)$，然后 $w w$。
3. 是：它是λ-抽象，尽管里面有一个可约项。否：$(\lambda y.y)(\lambda x.x)$在头部是一个可约项，既不是λ-抽象，也不是作用于项的变量。
:::

## 练习题

::: solution exr:ulc-free-variables
1. $\lambda x.((x y)(\lambda y.(y x)))$。$x$都受$\lambda x$约束。第一个$y$是自由的，第二个受$\lambda y$约束。$\operatorname{FV} = \{ y \}$，大小为$9$。
2. $((\lambda x.(x x))(\lambda y.(y z)))\,x$。$\lambda x.x x$中的两个$x$是受约束的，$y$是受约束的，$z$和最后一个$x$是自由的。$\operatorname{FV} = \{ x, z \}$，大小为$11$。
3. $(x(\lambda x.(\lambda y.(x z))))\,y$。第一个$x$是自由的，第二个受$\lambda x$约束。$\lambda y$不约束任何出现，$z$是自由的，最后一个$y$也是自由的，因为它不在$\lambda y$的体内。$\operatorname{FV} = \{ x, y, z \}$，大小为$9$。
4. $\lambda x.(\lambda y.(y(\lambda z.(z x))))$。每个出现都是受约束的，因此该项是封闭的，其大小为$8$。

只有第四项是封闭的。
:::

::: solution exr:ulc-reduce-k
$(\lambda x.\lambda y.x)a b \to_\beta (\lambda y.a)b \to_\beta a$，且$(\lambda x.\lambda y.y)a b \to_\beta (\lambda y.y)b \to_\beta b$。因此$K$应用于两个参数会得到第一个参数。在正常顺序中，
$$ S K K a \to_\beta (\lambda y.\lambda z.K z(y z))K a \to_\beta (\lambda z.K z(K z))a \to_\beta K a(K a) \to_\beta (\lambda y.a)(K a) \to_\beta a, $$
在$5$步内。因为$a$是任意变量，$S K K$的行为与恒等函数$I$相同，而且确实有$S K K \twoheadrightarrow_\beta \lambda z.z$（@sec:ulc-strategies表中的第5行）。
:::

::: solution exr:ulc-indices
1. 先$\lambda.\lambda.1\,(\lambda.0\,1)$，再$\lambda.(\lambda.0\,1)\,(\lambda.1\,0)$，且$Y$是$\lambda.(\lambda.1\,(0\,0))\,(\lambda.1\,(0\,0))$。
2. $\lambda x.\lambda y.y(\lambda z.x y z)$和$(\lambda x.x x)(\lambda x.\lambda y.x)$，即$\omega K$。其他名称给出α等价的结果；该程序包对第一项输出$\lambda x.\lambda x'.x'(\lambda x''.x x' x'')$。
:::

::: solution exr:ulc-alpha
1. 是的。根据@def:ulc-alpha，把左边的$x$和$y$、右边的$y$和$x$重命名为新变量$u$和$v$；两个体分别变为$u v(\lambda z.z)$和$u v(\lambda x.x)$，它们α等价。两个项都翻译为$\lambda.\lambda.1\,0\,(\lambda.0)$。
2. 不对。自由变量是$\{ z \}$和$\{ x \}$。翻译分别是$\lambda.\lambda.1\,0\,z$和$\lambda.\lambda.1\,0\,x$。
3. 不。将外层变量重命名为$u$后，程序体变为$u(\lambda x.x)$和$u(\lambda x.u)$，且为$\lambda x.x \neq_\alpha \lambda x.u$。翻译结果为$\lambda.0\,(\lambda.0)$和$\lambda.0\,(\lambda.1)$。
4. 是的。在两个项中，内层$\lambda x$绑定$x$，外层$\lambda$不绑定任何内容。两者都翻译为$\lambda.\lambda.0$。
:::

::: solution exr:ulc-rename
1. $\lambda y$：$y \neq x$，$x$在$x y$中是自由的，$y$在$y z$中是自由的，因此条款5适用。第一个候选$y'$不是$x$，也不在$\{ x, y \} \cup \{ y, z \}$中。结果是$\lambda y'.(x y')[x := y z] = \lambda y'.y z y'$。
2. $\lambda x$：$x \neq z$，$z$在体中自由，$x$在$x y$中自由，因此条款5把$x$重命名为$x'$，即不在$\{ x, z \} \cup \{ x, y \}$中的第一个候选。重命名$(\lambda y.x y z)[x := x']$在$\lambda y$处使用条款4，因为$y \neq x$，$x$在$x y z$中自由，而$y$在$x'$中不自由，所以体变为$\lambda y.x' y z$。然后对$[z := x y]$，条款5在$\lambda y$处适用，因为$y$在$x y$中自由，于是把$y$重命名为$y'$。结果是$\lambda x'.\lambda y'.x' y'(x y)$。
3. 变量$x$在$y(\lambda x.x y)$中不自由，因此条款3适用于外层的$\lambda y$，该项不变：$\lambda y.y(\lambda x.x y)$。

函数`SubstNamed`给出同样的三个结果：第1部分把$\lambda y$重命名为$\lambda y'$，第2部分把$\lambda x$重命名为$\lambda x'$，把$\lambda y$重命名为$\lambda y'$。
:::

::: solution exr:ulc-develop
1. 对$M$归纳，按@def:ulc-development进行。变量由规则1得$x \Rightarrow x$。若$M = \lambda x.P$，由归纳假设$P \Rightarrow P^*$和规则2得$M \Rightarrow \lambda x.P^*$。若$M = (\lambda x.P) Q$，由假设$P \Rightarrow P^*$和$Q \Rightarrow Q^*$以及规则4得$M \Rightarrow P^*[x := Q^*]$。否则$M = P Q$，由规则3得$M \Rightarrow P^* Q^*$。
2. $\Omega^* = (x x)[x := \omega] = \Omega$，因为$\omega$是正规形式。对第二项，$((\lambda y.y x)z)^* = z x$，所以$M^* = (z x)[x := w] = z w$。对第三项，令$D = \lambda x.x x x$，有$M^* = (x x x)[x := D] = D D D$，该项是@prop:ulc-omega的$T_1$。
3. $(\lambda y.(\lambda z.z)y)^* = \lambda y.y$，所以$M^* = (x x)[x := \lambda y.y] = (\lambda y.y)(\lambda y.y)$，这是一个可归约式。然后$M^{**} = y[y := \lambda y.y] = \lambda y.y$，即@sec:ulc-strategies表中第13行的正规形式。$M^*$的可归约式是代入时产生的，所以$M$的发展无法归约它。
:::

::: solution exr:ulc-weak-not-strong
1. $K I \Omega$，它是封闭的。它经过两步到达$\lambda x.x$（表中第6行），再经过$\Omega$内的一步到达$K I \Omega \to_\beta K I \Omega$。
2. 设$P$是$M$的子项，且$P = P_0 \to_\beta P_1 \to_\beta \cdots$是无限的。@def:ulc-beta-eta的三条闭包规则允许在$M$中$P$所在的位置走这些步骤，所以$M$也有无限归约。由逆否命题，若$M$是强规范化的，则$P$也是。
3. $(\lambda x.y)\,\Omega$是弱规范化的，但它的子项$\Omega$没有正规形式。
4. $M = N = \omega = \lambda x.x x$。它处于正规形式，因此是强规范化的，而$\omega\,\omega = \Omega$没有正规形式。
:::

::: solution exr:ulc-eta
一个 η 步不会改变自由变量：$\operatorname{FV}(\lambda x.P x) = \operatorname{FV}(P)$，因为$x \notin \operatorname{FV}(P)$，且闭包规则保持其余部分。现在对$M$的大小进行归纳，并考察这两个步骤的位置。

如果两个步骤在同一位置，$N_1 = N_2$。如果$M = P Q$且两个步骤在不同部分，例如$P \to_\eta P'$和$Q \to_\eta Q'$，那么$P' Q$和$P Q'$都一步到达$P' Q'$。如果两个步骤都在应用的同一部分，或都在$\lambda$的体内，归纳假设给出$N_1 = N_2$或一步可达的公共归约式。闭包规则把它带到$M$。

剩下的一种情况是有一个步骤在根处：$M = \lambda x.P x \to_\eta P = N_1$，其中$x \notin \operatorname{FV}(P)$，另一步在体$P x$中。变量没有步骤，$P x$也不是λ抽象，所以该步骤在$P$内部：$P \to_\eta P'$和$N_2 = \lambda x.P' x$。由于$\operatorname{FV}(P') = \operatorname{FV}(P)$，变量$x$在$P'$中不自由，所以$N_2 \to_\eta P'$。又有$N_1 = P \to_\eta P'$。因此$P'$是公共归约式。
:::

::: solution exr:ulc-substitution-lemma-fails
取$M = y$，$N = z$和$L = x$，使得$x \in \operatorname{FV}(L)$。左边是$y[x := z][y := x] = y[y := x] = x$。右边是$y[y := x][x := z[y := x]] = x[x := z] = z$。两者不同。该证明在情况$M = y$中使用了这一条件，那里需要$L[x := N[y := L]] = L$。
:::

::: solution exr:ulc-twenty
用$K$表示$\lambda x.\lambda y.x$。第5行，正常顺序：
$$ S K K \to_\beta (\lambda y.\lambda z.K z(y z))K \to_\beta \lambda z.K z(K z) \to_\beta \lambda z.(\lambda y.z)(K z) \to_\beta \lambda z.z. $$
应用序也走同样的第一步。这时最左最内的可归约式是函数内部的$K z$，而不是根处的：
$$ (\lambda y.\lambda z.K z(y z))K \to_\beta (\lambda y.\lambda z.(\lambda y.z)(y z))K \to_\beta (\lambda y.\lambda z.z)K \to_\beta \lambda z.z. $$
兰兰和本都走$4$步。第13行，正常顺序：
$$ (\lambda x.x x)(\lambda y.(\lambda z.z)y) \to_\beta (\lambda y.(\lambda z.z)y)(\lambda y.(\lambda z.z)y) \to_\beta (\lambda z.z)(\lambda y.(\lambda z.z)y) \to_\beta \lambda y.(\lambda z.z)y \to_\beta \lambda y.y, $$
在$4$步内。应用序先归约参数：$(\lambda x.x x)(\lambda y.y) \to_\beta (\lambda y.y)(\lambda y.y) \to_\beta \lambda y.y$，共$3$步。第19行每一步都只有一个可归约式，所以两种策略一致：
$$ \begin{aligned} (\lambda n.\lambda f.\lambda x.f(n f x))(\lambda f.\lambda x.f x) &\to_\beta \lambda f.\lambda x.f((\lambda f.\lambda x.f x)f x) \\ &\to_\beta \lambda f.\lambda x.f((\lambda x.f x)x) \to_\beta \lambda f.\lambda x.f(f x), \end{aligned} $$
在$3$步内。命令`go run ./F7/ulc/cmd/ulc 'S K K'`和`go run ./F7/ulc/cmd/ulc -a 'S K K'`在`examples`中运行，打印这些轨迹；另外两行的命令也是如此。
:::

::: solution exr:ulc-lean-shift
下面的文件已用 Lean 4 检查。`Tm.size_shift`的证明是对项归纳，对所有截断同时进行，与@prop:ulc-shift的证明相同。对索引而言，`if`的两个分支都给出大小为$1$的项。

```lean
inductive Tm where
  | var : Nat → Tm
  | lam : Tm → Tm
  | app : Tm → Tm → Tm
  deriving Repr, DecidableEq

def Tm.shift (c : Nat) : Tm → Tm
  | .var i => if i < c then .var i else .var (i + 1)
  | .lam m => .lam (m.shift (c + 1))
  | .app m n => .app (m.shift c) (n.shift c)

def Tm.size : Tm → Nat
  | .var _ => 1
  | .lam m => m.size + 1
  | .app m n => m.size + n.size + 1

example : Tm.shift 0 (.var 3) = .var 4 := rfl
example : Tm.shift 1 (.var 0) = .var 0 := rfl
example : Tm.shift 0 (.app (.var 0) (.lam (.app (.var 0) (.var 1)))) =
    .app (.var 1) (.lam (.app (.var 0) (.var 2))) := rfl

theorem Tm.size_shift (m : Tm) (c : Nat) : (m.shift c).size = m.size := by
  induction m generalizing c with
  | var i =>
    simp only [Tm.shift]
    split <;> rfl
  | lam m ih => simp [Tm.shift, Tm.size, ih]
  | app m n ihm ihn => simp [Tm.shift, Tm.size, ihm, ihn]
```
:::

::: solution exr:ulc-substitution-alpha
1. 对$M$的大小归纳。若$M$是变量，它不是$x$，由条款1得$M$。若$M = P Q$，则$x$在两部分中都不自由，由条款2和归纳假设得$P Q$。若$M = \lambda y.P$，则$y = x$或$x \notin \operatorname{FV}(P)$，由条款3得$\lambda y.P$。

对自由变量，对$M$的大小归纳，其中$x \in \operatorname{FV}(M)$。若$M = x$，两边都是$\operatorname{FV}(N)$。若$M = P Q$，$x$自由的部分由归纳假设得到，$x$不自由的部分则由第1部分保持不变。若$M = \lambda y.P$，其中$y \neq x$且$x \in \operatorname{FV}(P)$，条款4得$\operatorname{FV}(P[x := N]) \setminus \{ y \} = ((\operatorname{FV}(P) \setminus \{ x \}) \cup \operatorname{FV}(N)) \setminus \{ y \}$，它等于$(\operatorname{FV}(M) \setminus \{ x \}) \cup \operatorname{FV}(N)$，因为$y \notin \operatorname{FV}(N)$。条款5是同样的计算，用$P[y := z]$代替$P$，用$z$代替$y$。归纳假设适用于$P[y := z]$，它与$P$大小相同，而$z$在$P$和$N$中都不自由。

2. 先证一个关于重命名的引理：若$w$不出现在$P$、$N$、$P[x := N]$、$x$中的任何一个里，且$y \neq x$和$y \notin \operatorname{FV}(N)$，则$(P[x := N])\{w/y\} =_\alpha P\{w/y\}[x := N]$。它对$P$的大小归纳成立。这里$N$不含自由的$y$，也不含$w$，而左边把$y$换成$w$不会被捕捉，因为$w$在$P[x := N]$中不出现。两边在条款5所选的名称上可能不同，所以它们只在α意义下一致。$P[x := N]$上的条件是必要的：对$P = \lambda u.x y$、$N = u$和$w = u'$，条款5把$\lambda u$重命名为$\lambda u'$，左边是$\lambda u'.u u'$，右边是$\lambda u''.u u'$。由引理，若$y \neq x$和$x \in \operatorname{FV}(P)$，则对每个这样的$w$，
$$ (\lambda y.P)[x := N] =_\alpha \lambda w.(P\{w/y\}[x := N]), $$
由于在第4条中，右边将$\lambda y.P[x := N]$中的$y$重命名为$w$，而在第5条中，将$z$重命名为$w$。

现在对$M$的大小进行归纳，设$M =_\alpha M'$。变量和应用的结论由@def:ulc-alpha的各条及归纳假设得出。设$M = \lambda y.P$和$M' = \lambda y'.P'$。若$x$在$M$中不自由，则它在$M'$中也不自由（@prop:ulc-alpha），由第1部分得$M[x := N] = M =_\alpha M' = M'[x := N]$。否则，选取$w$，使其不出现在$M$、$M'$、$N$、$M[x := N]$、$M'[x := N]$和$x$中。则$P\{w/y\} =_\alpha P'\{w/y'\}$，因为第3条中新变量的选取无关紧要。这些项比$M$小，所以由归纳假设得$P\{w/y\}[x := N] =_\alpha P'\{w/y'\}[x := N]$，再由上面的式子得$M[x := N] =_\alpha M'[x := N]$。
:::

::: solution exr:ulc-de-bruijn-proof
先给出两个事实。如果$\Gamma$中没有名称在$N$中是自由的，那么对$N$进行归纳可得$\ulcorner N \urcorner_\Gamma = \ulcorner N \urcorner$。并且$\ulcorner N \urcorner$中没有指向其外部的索引，所以每次移位都不改变它。事实上，在根节点下方深度为$e$处，索引小于$e$，而移位只改变至少为$c + e$的索引。

现在设$M$的约束变量不同于$x$，也不同于$N$中的自由变量。我们对$M$进行归纳：对$M$的、长度为$k$的任一约束变量名称列表$\Gamma$，证明$\ulcorner M[x := N] \urcorner_\Gamma = \ulcorner M \urcorner_{x, \Gamma}[k := \ulcorner N \urcorner]$。在列表$x, \Gamma$中，名称$x$的索引是$k$，且它不在$\Gamma$中。

若$M = x$，左边为$\ulcorner N \urcorner_\Gamma = \ulcorner N \urcorner$，右边为$k[k := \ulcorner N \urcorner] = \ulcorner N \urcorner$。若$M$是$y \neq x$在$\Gamma$中的变量，则两边索引相同$i < k$；若$y$不在$\Gamma$中，则两边为$y$。应用来自归纳假设。若$M = \lambda y.P$，则$y \neq x$且$y \notin \operatorname{FV}(N)$，因此由条款4，或由条款3及@exr:ulc-substitution-alpha的第一部分得$M[x := N] = \lambda y.P[x := N]$。左边为$\lambda.\ulcorner P[x := N] \urcorner_{\Gamma, y}$，根据归纳假设，对于长度为$k + 1$的列表$\Gamma, y$，其值为$\lambda.(\ulcorner P \urcorner_{x, \Gamma, y}[k + 1 := \ulcorner N \urcorner])$。右边为$(\lambda.\ulcorner P \urcorner_{x, \Gamma, y})[k := \ulcorner N \urcorner] = \lambda.(\ulcorner P \urcorner_{x, \Gamma, y}[k + 1 := \mathrm{shift}^1_0(\ulcorner N \urcorner)])$，平移保持$\ulcorner N \urcorner$不变。

取$k = 0$时，这给出$\ulcorner M[x := N] \urcorner = \ulcorner M \urcorner_x[0 := \ulcorner N \urcorner]$。在定理中，$\mathrm{shift}^1_0(\ulcorner N \urcorner) = \ulcorner N \urcorner$，而$\ulcorner M \urcorner_x$中指向其外部的索引只有$x$中的索引，它们被代换替换，所以$\mathrm{shift}^{-1}_0$不改变结果。由定理的第1部分，约束名称的选取也不改变等式两边。
:::

::: solution exr:ulc-triangle-proof
首先，对规则进行归纳可得，$M \Rightarrow M'$蕴含$\operatorname{FV}(M') \subseteq \operatorname{FV}(M)$。规则1至3是直接的。在规则4中，由@exr:ulc-substitution-alpha及其中的第1部分得$\operatorname{FV}(M'[x := N']) \subseteq (\operatorname{FV}(M') \setminus \{ x \}) \cup \operatorname{FV}(N')$，而由归纳假设，这包含于$\operatorname{FV}((\lambda x.M) N)$中。

现在固定$N \Rightarrow N'$，并对$M \Rightarrow M'$的规则进行归纳。按@sec:ulc-terms的约定，$M$的约束变量不是$x$，且在$N$中不自由，因此在$N'$中也不自由。

1. $M = M'$是变量。若它是$x$，则$M[x := N] = N \Rightarrow N' = M'[x := N']$。否则两边都是该变量，规则1适用。
2. $M = \lambda y.P \Rightarrow \lambda y.P'$。于是$M[x := N] = \lambda y.P[x := N]$，由归纳假设和规则2得$\lambda y.P[x := N] \Rightarrow \lambda y.P'[x := N'] = M'[x := N']$。
3. $M = P Q \Rightarrow P' Q'$. 两部分的归纳假设及规则3。
4. $M = (\lambda y.P) Q \Rightarrow P'[y := Q']$，其中$P \Rightarrow P'$且$Q \Rightarrow Q'$。于是$M[x := N] = (\lambda y.P[x := N])\, Q[x := N]$，由规则4和归纳假设得$M[x := N] \Rightarrow P'[x := N'][y := Q'[x := N']]$。代入引理（@thm:ulc-substitution-lemma），对变量$y \neq x$和条件$y \notin \operatorname{FV}(N')$，说明这一项等于$P'[y := Q'][x := N'] = M'[x := N']$。
:::

::: solution exr:ulc-church-rosser-proof
关系$\downarrow$是自反的（取$P = M$）且对称。对于传递性，设$M \twoheadrightarrow_\beta P_1$、$N \twoheadrightarrow_\beta P_1$、$N \twoheadrightarrow_\beta P_2$和$L \twoheadrightarrow_\beta P_2$。将@thm:ulc-church-rosser应用于$N$，存在$Q$，使得$P_1 \twoheadrightarrow_\beta Q$且$P_2 \twoheadrightarrow_\beta Q$，于是$M \twoheadrightarrow_\beta Q$且$L \twoheadrightarrow_\beta Q$。若$M \to_\beta N$，则$N$是公共归约项，所以$\downarrow$包含$\to_\beta$。由于$=_\beta$是包含$\to_\beta$的最小等价关系，所以它包含于$\downarrow$。反之，$M \twoheadrightarrow_\beta P$和$N \twoheadrightarrow_\beta P$给出$M =_\beta P =_\beta N$。这就是@prop:ulc-unique-normal-form的第1部分。

若$M =_\beta N$，且$N$是正规形，则第1部分给出$P$，满足$M \twoheadrightarrow_\beta P$和$N \twoheadrightarrow_\beta P$。正规形的项没有一步可走，所以$P = N$，从而$M \twoheadrightarrow_\beta N$。
:::

::: solution exr:ulc-nu
1. 设这棵树是无限的。根节点有有限个子节点，且除了根节点外，每个节点都位于某个子节点的子树中，因此存在某个子节点的子树是无限的。选取这样的一个子节点，然后在该节点上重复此过程。这样就得到一条从根出发的无限路径，而该树本身并不包含这条路径。
2. 设这棵树的节点为有限归约$M = M_0 \to_\beta \cdots \to_\beta M_n$，一个节点的子节点是它再走一步的扩展。一个项只有有限个可归约式，所以每个节点有有限个子节点；无限路径将是$M$的无限归约。由第1部分，这棵树是有限的，所以它的归约有一个最大长度$\nu(M)$。若$M \to_\beta N$，则$N \in \mathrm{SN}$，而把这一步$M \to_\beta N$放在$N$的最长归约前面，就说明$\nu(M) \ge \nu(N) + 1$。
3. 从@fig:ulc-opening的顶层项到$z z$的每条路径都需要$2$或$3$步，而$z z$没有一步，所以最长的归约需要$3$步。
:::

::: solution exr:ulc-church1941
1. 在$K = \lambda x.\lambda y.x$中，变量$y$在体$x$中不自由。在$I = \lambda x.x$和$\omega = \lambda x.x x$中，该变量在体中自由，而$\Omega$是两个λI项的应用。在$\lambda x.y$中，变量$x$在$y$中不自由。
2. 对步进行归纳。若一步发生在根处，则$(\lambda x.M) N \to_\beta M[x := N]$，其中$x \in \operatorname{FV}(M)$，由@exr:ulc-substitution-alpha得$\operatorname{FV}(M[x := N]) = (\operatorname{FV}(M) \setminus \{ x \}) \cup \operatorname{FV}(N) = \operatorname{FV}((\lambda x.M) N)$。在$M[x := N]$中的每个$\lambda z.P$来自$M$或$N$中的一个，或者来自第5条中的重命名；由同一公式，它的体保持自由变量$z$。在$\lambda z.P$中的一步保持$P$的自由变量，所以它的体保持$z$自由。
3. 由于$x \in \operatorname{FV}(M)$，@def:ulc-substitution的第1条在$M[x := N]$中放入$N$的一个副本；第5条中的重命名只改变$M$的约束变量，并且$N$的任何自由变量都不会被捕获。由闭包规则，$N$的无限归约就在这个副本内部进行。
4. 在$(\lambda x.y)\,\Omega$中，根节点的步骤删除了$\Omega$，它具有无限归约；这需要$\lambda x$与$x$在体中不自由。在$K I \Omega$中，第二步$(\lambda y.I)\,\Omega \to_\beta I$删除了$\Omega$，而$\lambda y$来自$K$。根据第3部分，λI项的任意一步都不会删除这样的子项。丘奇和罗瑟证明了更多内容：在λI演算中，具有归约式的项是强归约化的[@churchrosser1936]。巴尔德雷格特将此视为λI的守恒定理[@barendregt1984，第11.3节]。
:::

::: solution exr:ulc-takahashi
并行归约$\Rightarrow$是具有以下四条规则的最小关系。第一，对每个变量以及$\mathsf{K}$和$\mathsf{S}$，有$a \Rightarrow a$。第二，若$P \Rightarrow P'$且$Q \Rightarrow Q'$，则$P Q \Rightarrow P' Q'$。第三，若$P \Rightarrow P'$，则对每个$Q$，有$\mathsf{K} P Q \Rightarrow P'$。第四，若$P \Rightarrow P'$、$Q \Rightarrow Q'$且$R \Rightarrow R'$，则$\mathsf{S} P Q R \Rightarrow P' R'(Q' R')$。如@lem:ulc-parallel中那样，对每个项有$P \Rightarrow P$；一步是并行步，而并行步是一步接一步的序列。完全展开对每个原子是$a^* = a$，是$(\mathsf{K} P Q)^* = P^*$、$(\mathsf{S} P Q R)^* = P^* R^*(Q^* R^*)$，对其他每个应用是$(P Q)^* = P^* Q^*$。

三角性质：若$M \Rightarrow N$，则$N \Rightarrow M^*$。对$M$的大小进行归纳。原子项满足$N = M = M^*$。若$M = \mathsf{K} P Q$，分两种情况。要么$N = P'$，且$P \Rightarrow P'$，由归纳假设得$P' \Rightarrow P^* = M^*$。要么最后一条规则是应用规则。由于$\mathsf{K} P$不是单步规约的形式，所以$N = \mathsf{K} P' Q'$，再由$\mathsf{K}$的规则和$P' \Rightarrow P^*$得$N \Rightarrow P^*$。若$M = \mathsf{S} P Q R$，要么$N = P' R'(Q' R')$，把应用规则用三次并结合归纳假设得$N \Rightarrow P^* R^*(Q^* R^*)$；要么$N = \mathsf{S} P' Q' R'$，由$\mathsf{S}$的规则得到同样结果。对其他任何应用$M = P Q$，只有应用规则适用，因此$N = P' Q'$，$N \Rightarrow P^* Q^* = M^*$。与λ演算不同，这里不需要代入引理，因为每一步只移动子项。

所以$\Rightarrow$具有菱形性质，而@lem:ulc-tiling连同其后的说明表明这些步骤是合流的。
:::
