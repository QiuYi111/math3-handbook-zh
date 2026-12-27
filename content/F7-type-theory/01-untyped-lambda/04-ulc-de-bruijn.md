---
title: 德布鲁因索引
---

绑定变量的名字带来了前两节的全部工作：α-等价、重命名，以及把二者都隐藏起来的约定。De Bruijn 去掉了这些名字。绑定变量写成一个数字，表示它由哪个$\lambda$绑定。这样，α-等价的项就是相同的，代换也不需要重命名。

## 索引

在项的树中，从一个绑定出现到其$\lambda$的路径要经过若干个其他的$\lambda$节点。这些节点的个数决定绑定器：离该出现最近的$\lambda$记为$0$，再往上的那个记为$1$，依此类推。

::: definition def:ulc-de-bruijn (德布鲁因索引)
带索引的项由以下规则定义：每个自然数$i$是一个项，每个变量$x$是一个项；若$M$和$N$是项，则$\lambda.M$和$M N$也是项。命名项$M$在名字表$\Gamma = x_{n-1}, \dots, x_1, x_0$（其中$x_0$排在最后）下的翻译$\ulcorner M \urcorner_\Gamma$，通过对$M$作递归定义如下：

1. 若$x = x_i$且对所有$k < i$都有$x \neq x_k$，则$\ulcorner x \urcorner_\Gamma = i$；若$x$不在$\Gamma$中，则$\ulcorner x \urcorner_\Gamma = x$；
2. $\ulcorner M N \urcorner_\Gamma = \ulcorner M \urcorner_\Gamma\, \ulcorner N \urcorner_\Gamma$;
3. $\ulcorner \lambda x.M \urcorner_\Gamma = \lambda.\ulcorner M \urcorner_{\Gamma, x}$.

$M$的翻译是$\ulcorner M \urcorner = \ulcorner M \urcorner_{\varnothing}$，其中使用空表。用来替换绑定出现的数就是它的**德布鲁因索引**：即该出现与其绑定器之间严格夹着的$\lambda$节点的个数。
:::

::: lean def:ulc-de-bruijn
:::

表$\Gamma$记录当前位置上方各$\lambda$节点的名字，最近的一个排在最后。自由变量保留自己的名字。索引从$0$开始，与 Lean 的索引一致。De Bruijn 本人从$1$开始 [@debruijn1972]。例如，
$$ \ulcorner \lambda x.x(\lambda y.y x)z \urcorner = \lambda.0\,(\lambda.0\,1)\,z. $$
第一个$x$只在一个$\lambda$之下，就是它自己的绑定器，因此得到$0$；第二个$x$先后在$\lambda y$和$\lambda x$之下，因此得到$1$。@fig:ulc-de-bruijn展示了这个项和一个 α-等价的项，二者的翻译相同。更多例子如下，与包中打印的一致：

```text
S = λx.λy.λz.xz(yz)   λ.λ.λ.2 0 (1 0)
K = λx.λy.x           λ.λ.1
Ω = (λx.xx)(λx.xx)    (λ.0 0) (λ.0 0)
λf.λx.f(fx)           λ.λ.1 (1 0)
λx.x(λy.xy)y          λ.0 (λ.1 0) y
```

::: figure fig:ulc-de-bruijn {fig=f7-ulc-de-bruijn width=1.0}
左右两图分别是$\lambda x.x(\lambda y.y x)z$和$\lambda u.u(\lambda v.v u)z$的树及其绑定关系。中间是两者的德布鲁因索引树：每个绑定出现处记下它与自己的绑定器之间隔着几个$\lambda$节点，而自由的$z$保留名字。两个项都翻译为$\lambda.0\,(\lambda.0\,1)\,z$。
:::

## 索引的平移与代换

索引数的是$\lambda$节点的个数，所以当项移动到另一个$\lambda$之下时，索引会改变。如果把$N$再放到一个$\lambda$之下，那么$N$中凡是「指向$N$之外」的索引都必须加$1$，而指向$N$内部某个$\lambda$的索引保持不变。平移操作正是这样做的。

::: definition def:ulc-shift (索引的平移与代换)
对整数$d$和$c \ge 0$，平移$\mathrm{shift}^d_c(M)$会给$M$中每个不小于截止值$c$的索引加上$d$：
$$ \mathrm{shift}^d_c(i) = \begin{cases} i + d & \text{if } i \ge c, \\ i & \text{if } i < c, \end{cases} \qquad \mathrm{shift}^d_c(x) = x, $$
$$ \mathrm{shift}^d_c(\lambda.M) = \lambda.\mathrm{shift}^d_{c+1}(M), \qquad \mathrm{shift}^d_c(M N) = \mathrm{shift}^d_c(M)\, \mathrm{shift}^d_c(N). $$
把$N$代入索引$j$的代换$M[j := N]$是
$$ i[j := N] = \begin{cases} N & \text{if } i = j, \\ i & \text{if } i \neq j, \end{cases} \qquad x[j := N] = x, $$
$$ (\lambda.M)[j := N] = \lambda.(M[j + 1 := \mathrm{shift}^1_0(N)]), \qquad (M P)[j := N] = M[j := N]\; P[j := N]. $$
β 在索引上的步骤是
$$ (\lambda.M)\, N \;\to\; \mathrm{shift}^{-1}_0\big(M[0 := \mathrm{shift}^1_0(N)]\big). $$ {#eq:ulc-beta-indices}
:::

::: lean def:ulc-shift
:::

在$\lambda$之下，截止值升高$1$，因为它下面的索引现在指向项内的绑定器。在代换中，被替换变量的索引在每个$\lambda$之下升高$1$，而$N$平移$1$，使其自由索引仍指向外部。在@eq:ulc-beta-indices中$\lambda$消失，所以原本指向它之外的函数体索引都减$1$；参数先向上平移，这样减去之后它保持原样。下面的算法就是这三个定义；@alg:ulc-parse给出了翻译。

::: algorithm alg:ulc-subst (索引上的平移与代换)
1. 输入：带索引的项$M$，以及用于平移的$d, c$，或用于代换的$j, N$
2. 平移：沿着$M$的树走；遇到满足$i \ge c$的索引，写成$i + d$；进入$\lambda$之下时，用$c + 1$继续
3. 代换：沿着$M$的树走；遇到索引$j$，写成$N$；进入$\lambda$之下时，用$j + 1$和$\mathrm{shift}^1_0(N)$继续
4. β：对$(\lambda.M) N$，返回$\mathrm{shift}^{-1}_0(M[0 := \mathrm{shift}^1_0(N)])$
:::

::: lean alg:ulc-subst
:::

```go file=examples/F7/ulc/subst.go region=shift
// Shift adds d to each index of m that is at least the cutoff c. Indices
// below c are bound inside m and stay as they are.
func Shift(d, c int, m *Term) *Term {
    switch m.Kind {
    case Var:
        if m.Index >= c {
            return &Term{Kind: Var, Index: m.Index + d, Name: m.Name}
        }
        return m
    case Lam:
        return &Term{Kind: Lam, Name: m.Name, Body: Shift(d, c+1, m.Body)}
    case App:
        return A(Shift(d, c, m.Fun), Shift(d, c, m.Arg))
    }
    return m
}

```

```go file=examples/F7/ulc/subst.go region=subst
// Subst replaces the index j in m by n. Under a λ the index of the same
// variable is j+1, and the free indices of n go up by 1.
func Subst(j int, n, m *Term) *Term {
    switch m.Kind {
    case Var:
        if m.Index == j {
            return n
        }
        return m
    case Lam:
        return &Term{Kind: Lam, Name: m.Name, Body: Subst(j+1, Shift(1, 0, n), m.Body)}
    case App:
        return A(Subst(j, n, m.Fun), Subst(j, n, m.Arg))
    }
    return m
}

// Beta gives the result of applying λ.m to n: it puts n for the index 0 in
// the body m, and lowers the other free indices of the body by 1, since the λ
// is gone.
func Beta(m, n *Term) *Term {
    return Shift(-1, 0, Subst(0, Shift(1, 0, n), m))
}

```

该包的测试打印三个例子。步骤$(\lambda.\lambda.1\,0)\,y \to \lambda.y\,0$对应@fig:ulc-capture、$(\lambda x.\lambda y.x y)\,y \to \lambda y'.y y'$的步骤，且不需要重命名：自由变量$y$不会被捕获，因为绑定变量没有名字可与之冲突。而对于$M = 0\,(\lambda.0\,1)\,z$，它的索引$0$指向自身之外，
$$ \mathrm{shift}^1_0(M) = 1\,(\lambda.0\,2)\,z, \qquad M[0 := w] = w\,(\lambda.0\,w)\,z. $$

::: proposition prop:ulc-shift (平移可以复合)
对每个带索引的项$M$和每个$c \ge 0$：

1. $\mathrm{shift}^0_c(M) = M$;
2. $\mathrm{shift}^d_c(\mathrm{shift}^e_c(M)) = \mathrm{shift}^{d+e}_c(M)$，其中$d, e \ge 0$；
3. $\mathrm{shift}^{-1}_c(\mathrm{shift}^1_c(M)) = M$.
:::

::: proof
对$M$作归纳，同时对$c$成立，因为截止值在$\lambda$之下会改变。对于索引$i$：在情形1中，$i + 0 = i$。在情形2中，若$i \ge c$则$i + e \ge c$，所以两边都是$i + e + d$；若$i < c$，两边都是$i$。在情形3中，若$i \ge c$则$i + 1 \ge c$，结果是$i + 1 - 1 = i$；若$i < c$，两次平移都不改变$i$。变量在任何平移下都不变。对于$\lambda.M$和$M N$，用归纳假设（在$\lambda$之下截止值为$c + 1$）即得结论。
:::

::: lean prop:ulc-shift
:::

## 回到名字

要打印一个带下标的项，每个$\lambda$都需要重新起一个名字。该包会保留每个$\lambda$原有的名字，作为提示。来回翻译由同一个算法完成。

::: algorithm alg:ulc-parse (解析、翻译并打印) {lean="none: the algorithm reads and prints strings, and no parser or printer for terms is written in Lean yet"}
1. 输入：一个带名字的项$M$，以字符串形式给出
2. 将$M$解析为其树结构，遵循@sec:ulc-terms中的括号约定。
3. 按@def:ulc-de-bruijn把树翻译成下标，并维护一个列表$\Gamma$，记录当前位置上方各$\lambda$节点的名字
4. 要打印一个带下标的项，就遍历它的树，并维护一个列表，记录上方各个$\lambda$节点被赋予的名字
5. 在$\lambda$处取它的提示；只要这个提示是某个变量名，而该变量在函数体中出现、且被绑定在这个$\lambda$之外或是自由的，就在提示后加一个撇号
6. 在索引$i$处，打印列表中从末尾数第$i$个名字
:::

```go file=examples/F7/ulc/term.go region=toindex
// ToIndex translates a named term to indices. A variable bound by the k-th
// enclosing λ, counted from 0 at the nearest, gets the index k; a free
// variable keeps its name.
func ToIndex(m *Named) *Term { return toIndex(m, nil) }

func toIndex(m *Named, env []string) *Term {
    switch m.Kind {
    case Var:
        for k := len(env) - 1; k >= 0; k-- {
            if env[k] == m.Name {
                return &Term{Kind: Var, Index: len(env) - 1 - k, Name: m.Name}
            }
        }
        return F(m.Name)
    case Lam:
        return LN(m.Name, toIndex(m.Body, append(env[:len(env):len(env)], m.Name)))
    }
    return A(toIndex(m.Fun, env), toIndex(m.Arg, env))
}

```

```go file=examples/F7/ulc/term.go region=tonamed
// ToNamed translates a term with indices back to names. Each λ takes its hint
// (or x when it has none), with primes added until the name differs from
// every name that the body uses for another variable, free or bound
// outside. So no variable is captured, and ToIndex(ToNamed(m)) equals m.
func ToNamed(m *Term) *Named { return toNamed(m, nil) }

func toNamed(m *Term, env []string) *Named {
    switch m.Kind {
    case Var:
        if m.Index >= len(env) {
            panic(fmt.Sprintf("loose index %d", m.Index))
        }
        return NVar(env[len(env)-1-m.Index])
    case Free:
        return NVar(m.Name)
    case Lam:
        x := m.Name
        if x == "" {
            x = "x"
        }
        used := outside(m.Body, 0, env)
        for used[x] {
            x += "'"
        }
        return NLam(x, toNamed(m.Body, append(env[:len(env):len(env)], x)))
    }
    return NApp(toNamed(m.Fun, env), toNamed(m.Arg, env))
}

// outside gives the names that the body of a λ at depth d prints for the
// variables it does not bind itself.
func outside(m *Term, d int, env []string) map[string]bool {
    out := map[string]bool{}
    var walk func(m *Term, d int)
    walk = func(m *Term, d int) {
        switch m.Kind {
        case Var:
            if k := m.Index - d - 1; k >= 0 && k < len(env) {
                out[env[len(env)-1-k]] = true
            }
        case Free:
            out[m.Name] = true
        case Lam:
            walk(m.Body, d+1)
        case App:
            walk(m.Fun, d)
            walk(m.Arg, d)
        }
    }
    walk(m, d)
    return out
}

```

测试`TestRoundTrip`在@sec:ulc-strategies的二十个项上检查：打印出的项读回后仍是原来那个项，且翻译成名字再翻译回来，得到同一个带下标的项。

::: theorem thm:ulc-de-bruijn (名字与下标) {lean="none: only part 1 is in reach; part 2, that substitution commutes with the de Bruijn translation, needs a long proof over the two syntaxes"}
1. 对于带名字的项$M$和$N$，$M =_\alpha N$当且仅当$\ulcorner M \urcorner = \ulcorner N \urcorner$。
2. 代入与翻译可交换：对带名字的项$M$、$N$和变量$x$，
$$ \ulcorner M[x := N] \urcorner = \mathrm{shift}^{-1}_0\big(\ulcorner M \urcorner_{x}[0 := \mathrm{shift}^1_0(\ulcorner N \urcorner)]\big). $$
:::

第二部分说明，对名字执行的步骤$(\lambda x.M) N \to M[x := N]$与对下标执行的步骤@eq:ulc-beta-indices得到同一个项。因此，接下来几节的理论可以任选一种形式来做。

::: proof
我们证明第一部分，第二部分留作@exr:ulc-de-bruijn-proof。我们对$M$的大小做归纳，同时对所有列表$\Gamma$证明$M =_\alpha N$当且仅当$\ulcorner M \urcorner_\Gamma = \ulcorner N \urcorner_\Gamma$。变量和应用的情形由@def:ulc-alpha和@def:ulc-de-bruijn的第1、2条得到。对于$\lambda x.P$和$\lambda y.Q$，设$z$是一个既不出现在这两个项中、也不出现在$\Gamma$中的变量。把绑定变量及其出现处改名为一个哪里都不出现的变量，不会改变下标，所以
$$ \ulcorner \lambda x.P \urcorner_\Gamma = \lambda.\ulcorner P \urcorner_{\Gamma, x} = \lambda.\ulcorner P\{z/x\} \urcorner_{\Gamma, z}, $$
$\lambda y.Q$同理。所以，这两个翻译相等当且仅当$\ulcorner P\{z/x\} \urcorner_{\Gamma, z} = \ulcorner Q\{z/y\} \urcorner_{\Gamma, z}$；由归纳假设，这当且仅当$P\{z/x\} =_\alpha Q\{z/y\}$，而由@def:ulc-alpha的第3条，这又当且仅当$\lambda x.P =_\alpha \lambda y.Q$。
:::

测试`TestSubstNamedAgrees`检查@thm:ulc-de-bruijn的第2部分：对所有大小不超过$5$的项$M$进行检验，要求其自由变量取自$x$和$y$，并考察$N$的四种选择。德布鲁因为 Automath 设计了这些下标，Automath 是最早的证明检查器之一@debruijn1972；这位德布鲁因也是 F4 中德布鲁因准则的德布鲁因。Lean 的内核（@def:tac-proof-kernel）把绑定变量存为`bvar i`，其中下标$i$就是本节的下标；自由变量则存为`fvar`，并附上一个唯一的名字。这种绑定变量用下标、自由变量用名字的做法，称为局部无名表示。

```lean
import Lean
open Lean Elab Term Meta in
#eval show TermElabM Unit from do
  let e ← instantiateMVars (← elabTerm (← `(fun (f : Nat → Nat) (x : Nat) => f x)) none)
  IO.println (repr e.bindingBody!.bindingBody!)
```

```text
Lean.Expr.app (Lean.Expr.bvar 1) (Lean.Expr.bvar 0)
```

名字`f`和`x`只作为打印提示被保留，这一点和该包一样；主体的`f x`是`app (bvar 1) (bvar 0)`。

::: check chk:ulc-de-bruijn
1. 将$\lambda x.\lambda y.y x$和$\lambda f.\lambda x.f(f x)$翻译成下标。
2. 将$\lambda.\lambda.0\,(1\,0)$还原为名字。
3. 计算$\mathrm{shift}^2_1(\lambda.0\,1\,2)$。
:::
