---
title: 「组合子」
---

兰兰于1924年证明，绑定变量可以去掉：两个固定项加应用就够了。

一个**组合子**是闭合的λ项。其中三个有名称：
$$ \mathsf{I} = \lambda x.\, x, \qquad \mathsf{K} = \lambda x y.\, x, \qquad \mathsf{S} = \lambda x y z.\, x z (y z). $$ {#eq:lcalc-ski}
$\mathsf{K}$构造常数函数；$\mathsf{S}$把两个函数应用于同一个自变量，再把第一个的结果应用于第二个。

*组合逻辑*是这样一个演算：它的项由$\mathsf{S}$、$\mathsf{K}$和变量经应用构成，不含$\lambda$，而唯一的步骤是
$$ \mathsf{K}\, a\, b \to a, \qquad \mathsf{S}\, a\, b\, c \to a c (b c), $$ {#eq:lcalc-weak}
应用于项中的任意位置。这是弱归约。它不需要代入，也不需要重命名。按@eq:lcalc-ski读作λ项，每个弱步相当于两到三个β步。

::: theorem thm:lcalc-bracket (括号抽象)
对组合逻辑的项$c$和变量$x$，定义$[x]\, c$如下：
$$ [x]\, x = \mathsf{S}\, \mathsf{K}\, \mathsf{K}, \qquad [x]\, c = \mathsf{K}\, c \ \text{ if } x \text{ does not occur in } c, \qquad [x]\, (c\, d) = \mathsf{S}\, ([x]\, c)\, ([x]\, d) \ \text{ otherwise}. $$
则$x$不出现在$[x]\, c$中，且对任意项$a$，$([x]\, c)\, a$经弱步归约到$c[a/x]$。
:::

::: proof
对$c$归纳：$\mathsf{S}\, \mathsf{K}\, \mathsf{K}\, a \to \mathsf{K}\, a\, (\mathsf{K}\, a) \to a$；当$x$不在$c$中时，有$\mathsf{K}\, c\, a \to c = c[a/x]$。对含$x$的$c\, d$：有$\mathsf{S}\, ([x]\, c)\, ([x]\, d)\, a \to ([x]\, c)\, a\, (([x]\, d)\, a)$，由归纳假设归约到$c[a/x]\, d[a/x] = (c\, d)[a/x]$。
:::

::: lean thm:lcalc-bracket
:::

所以$[x]$起到$\lambda x$的作用，而λ项由内向外用@alg:lcalc-ski翻译。把翻译读作λ项，它与原项β相等（@exr:lcalc-bracket-beta）。因此每个λ-可定义函数都可由只用$\mathsf{S}$和$\mathsf{K}$经应用构成的项来定义。

::: algorithm alg:lcalc-ski (翻译成组合子)
输入：λ项$M$。输出：一个自由变量相同的组合逻辑项。

1. 如果$M$是变量，返回它
2. 若$M = P N$，返回$P$的翻译作用于$N$的翻译。
3. 若$M = \lambda x.\, N$，将$N$翻译为$c$，并依照@thm:lcalc-bracket的三条规则依次尝试，返回$[x]\, c$。
:::

```go file=examples/F5/lambda/ski.go region=ski
// Bracket returns [x] c, a term with no x such that ([x] c) a reduces to
// c with a for x (thm:lcalc-bracket): [x] x = S K K, [x] c = K c when x
// does not occur in c, and [x] (c d) = S ([x] c) ([x] d).
func Bracket(x string, c *CL) *CL {
    switch {
    case c.Op == 'v' && c.Name == x:
        return CApp(CS, CK, CK)
    case !c.occurs(x):
        return CApp(CK, c)
    }
    return CApp(CS, Bracket(x, c.F), Bracket(x, c.A))
}
```

翻译写起来短，运行起来长。$\mathsf{K}$变成$\mathsf{S}\, (\mathsf{K}\, \mathsf{K})\, (\mathsf{S}\, \mathsf{K}\, \mathsf{K})$，有$6$个字母；$c_2$有$24$个；$\mathsf{S}$有$39$个；$\mathsf{succ}$有$45$个（@fig:lcalc-ski）。第四条规则：当$x$不在$c$中时取$[x]\, (c\, x) = c$，可缩短输出，但结果只在η规则$\lambda x.\, c x = c$的意义下等于$M$。

::: figure fig:lcalc-ski {fig=f5-lcalc-ski width=1.0}
左：$\mathsf{S}\, \mathsf{K}\, \mathsf{K}\, x$在$2$个弱步内到达$x$。右：$c_2 = \lambda f x.\, f (f x)$翻译成$\mathsf{S}$和$\mathsf{K}$的树，有$24$个叶子。把它应用于$f$和$x$后，在$21$个最左最外层弱步内到达$f (f x)$。
:::

弱归约并非β归约：$\mathsf{S}\, \mathsf{K}$处于弱归约形式，但作为λ项它归约为$\lambda y z.\, z$。一些函数式语言将程序编译为$\mathsf{S}$和$\mathsf{K}$，并归约它们的图。

::: check chk:lcalc-combinators
1. 计算$[x]\, (y\, x)$和$[x]\, (x\, y)$，并各以一个自变量$a$验证。
2. 通过弱步简化 $\mathsf{S}\, (\mathsf{K}\, a)\, (\mathsf{K}\, b)\, c$。
:::
