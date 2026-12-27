---
title: 代入
---

规则 β 把函数的参数放进它的约束变量。本节对所有项定义这个操作，即代入。

## 捕捉

取函数$\lambda x.\lambda y.x y$，它把第一个参数应用到第二个参数上，再把它应用到变量$y$上。结果应该是把$y$应用到其参数上的函数。在体$\lambda y.x y$中直接用$x$替换$y$，得到$\lambda y.y y$，它把参数应用到它自己上。参数中原本自由的$y$现在被$\lambda y$约束了：它被捕获了。体中的约束$y$是一个局部名字，我们可以先重命名它：$\lambda y.x y = \lambda y'.x y'$，再把这，代入这个项，就得到正确答案$\lambda y'.y y'$。@fig:ulc-capture画出了这三棵树。F2 对公式$\exists y\,(x < y)$也遇到过同样的问题（@fig:fol-capture），它的规则只有在$t$在$\varphi$中对$x$可代换时（@def:fol-substitutable）才使用$\varphi[t/x]$。函数的演算不能拒绝一步 β，所以它改为重命名。

::: figure fig:ulc-capture {fig=f7-ulc-capture width=0.9}
步骤$(\lambda x.\lambda y.x y)\,y \to {?}$中的捕获。左：体$\lambda y.x y$，其中要把$y$放进$x$。中：直接复制得到$\lambda y.y y$，新的$y$被$\lambda y$约束。右：先把$\lambda y$重命名为$\lambda y'$，得到$\lambda y'.y y'$，其中$y$保持自由。
:::

## 定义

::: definition def:ulc-substitution (避免捕获的代换)
设$x$为变量，$N$为项。对每一项$M$，项$M[x := N]$按$M$的大小递归定义如下：

1. $x[x := N] = N$，以及对每个变量$y \neq x$的$y[x := N] = y$；
2. $(P Q)[x := N] = P[x := N]\; Q[x := N]$;
3. $(\lambda y.P)[x := N] = \lambda y.P$在$y = x$或$x \notin \operatorname{FV}(P)$时；
4. $(\lambda y.P)[x := N] = \lambda y.(P[x := N])$在$y \neq x$、$x \in \operatorname{FV}(P)$且$y \notin \operatorname{FV}(N)$时；
5. $(\lambda y.P)[x := N] = \lambda z.(P[y := z][x := N])$在$y \neq x$、$x \in \operatorname{FV}(P)$且$y \in \operatorname{FV}(N)$时，其中$z$是$y', y'', y''', \dots$中第一个既不等于$x$、又不在$\operatorname{FV}(P) \cup \operatorname{FV}(N)$中的元素。

这个操作称为**避免捕获的代换**。
:::

::: lean def:ulc-substitution
:::

该定义取自 Curry 和 Feys [@curry1958]。第3条在遇到绑定$x$的$\lambda$时停止，因此只替换$x$的自由出现，正如@def:fol-term-substitution的第3条那样。第5条是重命名。在第5条中，项$P[y := z]$与$P$的大小相同，因为这里用一个变量替换另一个变量，所以递归是在更小的项上进行，并会终止。新名字$z$在$N$中不自由，因此$N$的任何自由变量都不会被捕获；它在$P$中也不自由，因此$P$的任何自由变量也不会被捕获。选择不同的$z$会得到 α-等价的结果；按照@sec:ulc-terms的约定，可以选取$M$的绑定变量，使其落在$\operatorname{FV}(N) \cup \{ x \}$之外，这样只需要第1至第4条。

该包中的函数`SubstNamed`逐条按此定义执行，并记录第5条中的每一次重命名。

```go file=examples/F7/ulc/subst.go region=named
// SubstNamed is the substitution M[x := N] on named terms, after Curry. When
// M is λy.P and the λy would capture a free y of N, it first renames y to z,
// the first name of y with one, two, three, ... primes that is not x and is
// free in neither P nor N. The renamings are written to the log, when the log
// is not nil.
func SubstNamed(m *Named, x string, n *Named, log *[]string) *Named {
    switch m.Kind {
    case Var:
        if m.Name == x {
            return n
        }
        return m
    case App:
        return NApp(SubstNamed(m.Fun, x, n, log), SubstNamed(m.Arg, x, n, log))
    }
    y := m.Name
    if y == x || !contains(FreeNames(m), x) {
        return m // x is not free in m, so nothing changes
    }
    if !contains(FreeNames(n), y) {
        return NLam(y, SubstNamed(m.Body, x, n, log))
    }
    z := y + "'"
    for contains(FreeNames(m.Body), z) || contains(FreeNames(n), z) || z == x {
        z += "'"
    }
    if log != nil {
        *log = append(*log, fmt.Sprintf("rename λ%s to λ%s", y, z))
    }
    body := SubstNamed(m.Body, y, NVar(z), log)
    return NLam(z, SubstNamed(body, x, n, log))
}

```

`ExampleSubstNamed`打印五次代换，每次代换都附有其重命名列表；未用到第5条时，该列表为空。在@fig:ulc-capture这一步，它重命名一次；而在一个含两个绑定器的项上（两个绑定器都会捕获它），它重命名两次：

```text
(λy.xy)[x := y] = λy'.yy' [rename λy to λy']
(λy.λy'.xyy')[x := yy'] = λy''.λy'''.yy'y''y''' [rename λy to λy'' rename λy' to λy''']
(λy.yx)[x := z] = λy.yz []
(λx.yx)[x := z] = λx.yx []
(λz.xz)[x := y] = λz.yz []
```

在第二行中，第一个新名字$y'$在$N = y y'$中是自由的，因此第5条用$y''$替换$\lambda y$。对于内部的$\lambda y'$，候选者是$y''$、$y'''$等；此时$y''$在函数体中是自由的，因此第5条取$y'''$。最后三行不需要重命名。在第三行和第五行中，绑定变量在$N$中不自由；在第四行中，$x$是被绑定的，因此第3条使该项保持不变。

## 代换引理

两次先后进行的代换可以互换，只要把第二次代换推入第一次代换中。下文的合流性证明依赖于这个引理。

::: theorem thm:ulc-substitution-lemma (代换引理)
设$x \neq y$是满足$x \notin \operatorname{FV}(L)$的变量。那么对所有项$M$和$N$，
$$ M[x := N][y := L] = M[y := L][x := N[y := L]]. $$ {#eq:ulc-substitution-lemma}
:::

::: proof
先给出两个事实，它们都由对$M$的大小作归纳得到。若$x \notin \operatorname{FV}(M)$，则$M[x := N] = M$。若$M =_\alpha M'$，则$M[x := N] =_\alpha M'[x := N]$；因此在相差 α-等价的项上，代换是良定义的（@exr:ulc-substitution-alpha）。

由第二个事实，当$M$被换成 α-等价的项时，两边只会有 α 意义下的变化。因此按照@sec:ulc-terms的约定，我们可以取$M$的绑定变量，使其不同于$x$和$y$，并且不在$N$或$L$中自由出现。对于这样的绑定变量$z$，对于等于$x$或$y$的$u$，以及对于$z$不自由出现的每个项$Q$，
$$ (\lambda z.P)[u := Q] = \lambda z.(P[u := Q]), $$ {#eq:ulc-under-lambda}
在$u \in \operatorname{FV}(P)$时由@def:ulc-substitution的第4条成立，在$u \notin \operatorname{FV}(P)$时由第3条和第一个事实成立。因此，在$M$的$\lambda$处不需要第5条。

现在对$M$的大小作归纳。

若$M = x$，则两边都是$N[y := L]$。若$M = y$，左边是$y[y := L] = L$，因为$y \neq x$；右边是$L[x := N[y := L]] = L$，因为$x \notin \operatorname{FV}(L)$，由第一个事实可知。若$M$是另一个变量$z$，则两边都是$z$。若$M = P Q$，两边由第2条拆分，再对$P$和$Q$用归纳假设即得结论。若$M = \lambda z.P$，则$z$在$N$、$L$和$N[y := L]$中都不自由，因此在两边，@eq:ulc-under-lambda都把两次代换放到$\lambda$内部进行：
$$ (\lambda z.P)[x := N][y := L] = \lambda z.P[x := N][y := L] = \lambda z.P[y := L][x := N[y := L]], $$
这由$P$的归纳假设和@def:ulc-alpha的第3条得到，而右边是$(\lambda z.P)[y := L][x := N[y := L]]$。
:::

::: lean thm:ulc-substitution-lemma
:::

条件$x \notin \operatorname{FV}(L)$不能去掉（@exr:ulc-substitution-lemma-fails）。该包中的测试`TestSubstitutionLemma`对所有大小不超过$5$、自由变量取自$x$、$y$、$z$的项$M$检验@eq:ulc-substitution-lemma，其中$N$有三种取法，$L$有两种取法。

::: check chk:ulc-substitution
1. 计算 $(\lambda z.x z)[x := z w]$。
2. 计算 $(x(\lambda x.x))[x := y]$。
3. @def:ulc-substitution中的哪一条适用于$(\lambda y.y)[x := y]$？结果是什么？
:::
