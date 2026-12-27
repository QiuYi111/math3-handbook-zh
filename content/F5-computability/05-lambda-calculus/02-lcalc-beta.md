---
title: β-归约
---

一个项是通过把抽象作用于其参数来计算的，一次只做一个应用。

::: definition def:lcalc-beta (β-归约)
一个**重辙**是形如$(\lambda x.\, M) N$的项，其收缩体是$M[N/x]$。当$Q$是$P$，且其中有一个重辙被替换为其收缩体时，称项$P$一步归约为$Q$，记作$P \to_\beta Q$。**β-归约**$P \twoheadrightarrow_\beta Q$是$\to_\beta$的自反传递闭包：$Q$可由$P$经过零步或多步到达。β-转换$P =_\beta Q$是包含$\to_\beta$的最小等价关系。
:::

::: lean def:lcalc-beta
:::

重辙可以位于$P$中的任何位置，甚至可以在$\lambda$之下。所以$(\lambda x.\, x x) a \to_\beta a a$，且$(\lambda x y.\, x) a b \to_\beta (\lambda y.\, a) b \to_\beta a$经过$2$步。

含有多个重辙的项有多个归约结果。@fig:lcalc-reduction-graph画出了$(\lambda x.\, x x)((\lambda y.\, y) z)$能归约到的所有项。先收缩外层的重辙会复制内层的重辙，后者随后必须被收缩两次。

::: figure fig:lcalc-reduction-graph {fig=f5-lcalc-reduction-graph width=1.0}
左：$(\lambda x.\, x x)((\lambda y.\, y) z)$的归约图，含$6$个项和$7$步。正常序（左路径）经过$3$步到达$z z$；应用序需要$2$步。右：$\Omega = (\lambda x.\, x x)(\lambda x.\, x x)$只能归约到自身；$(\lambda x.\, y)\, \Omega$在正常序下一步到达$y$，而应用序则无限归约$\Omega$。
:::

## 范式

::: definition def:lcalc-normal-form (β-范式)
一个项不含重辙时，它处于 **β-范式**。若$M \twoheadrightarrow_\beta N$，且$N$处于β-范式，则称项$M$有范式$N$。
:::

::: lean def:lcalc-normal-form
:::

范式中的项是最终结果，例如$\lambda f x.\, f (f x)$或$x (\lambda y.\, y)$。并非每个项都有范式。项
$$ \Omega = (\lambda x.\, x x)(\lambda x.\, x x) $$ {#eq:lcalc-omega}
它自身是唯一的收缩结果，因此它的归约会永远进行下去，像无限循环一样。有范式的项仍可能有无休止的归约：$(\lambda x.\, y)\, \Omega$一步变为$y$，或者一次又一次地变回自身。

## 策略

策略选择要收缩的重辙。有两种标准策略。

- *正常序*收缩最左最外层的重辙，即起始位置最靠左的那个：先函数，后参数。
- *应用序*收缩不含其他重辙的重辙中最左边的一个：先参数，后函数。

@fig:lcalc-reduction-graph比较了这两种策略。正常序在某些项上较慢，但只要范式存在，它就能找到范式（@thm:lcalc-standardization）。

::: algorithm alg:lcalc-reduce (归约一步)
输入：一个项$t$和一种策略（正常序或应用序）。输出：一步之后的项；若$t$处于β-范式，则输出“normal”。

1. 若$t = \lambda x.\, M$且$M$走一步到$M'$，则返回$\lambda x.\, M'$
2. 若$t = P Q$，策略为正常序，且$P = \lambda x.\, M$，则返回$M[Q/x]$
3. 若$t = P Q$，先在$P$中尝试一步，再在$Q$中尝试一步，返回先成功的结果
4. 若$t = P Q$且$P = \lambda x.\, M$，则返回$M[Q/x]$
5. 返回“normal”：$t$是变量，或没有适用的情形
:::

```go file=examples/F5/lambda/reduce.go region=reduce
// Step contracts one redex of t, chosen by s, and reports false when t is
// in β-normal form. A redex is a term (λx. M) N, and its contractum is M
// with N for x.
func Step(t *Term, s Strategy) (*Term, bool) {
    switch t.Kind {
    case KLam:
        if b, ok := Step(t.F, s); ok {
            return Lam(t.Name, b), true
        }
    case KApp:
        if s == Normal && t.F.Kind == KLam {
            return inst(t.F.F, 0, t.A), true
        }
        if f, ok := Step(t.F, s); ok {
            return App(f, t.A), true
        }
        if a, ok := Step(t.A, s); ok {
            return App(t.F, a), true
        }
        if t.F.Kind == KLam {
            return inst(t.F.F, 0, t.A), true
        }
    }
    return t, false
}
```

`Normalize`重复该步骤，直到达到一个上限。上限是必要的，因为没有程序能判定一个项是否有范式（@exr:lcalc-undecidable）。

::: check chk:lcalc-beta
1. 将$(\lambda x y.\, y x) a (\lambda z.\, z)$归约到范式，并数出步数。
2. $\lambda x.\, x x$、$x (\lambda y.\, y)\, z$和$\lambda x.\, (\lambda y.\, y) x$中哪些处于β-范式？
:::
