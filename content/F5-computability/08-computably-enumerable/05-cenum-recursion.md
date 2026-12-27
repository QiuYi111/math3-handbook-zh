---
title: 递归定理
---

编译器、优化器，以及在程序中插入计数器的程序，都是从程序到程序的全可计算映射$f$。它们都可能改变程序所计算的函数。**克莱尼递归定理**说，其中每个映射都会保持某个程序所计算的函数不变[@kleene1938]。

::: theorem thm:cenum-recursion (克莱尼递归定理)
对每个全可计算函数$f \colon \mathbb{N} \to \mathbb{N}$，都存在$e$，使得$\varphi_{f(e)} = \varphi_e$。
:::

::: lean thm:cenum-recursion
:::

这样的$e$是$f$的*不动点*。它是函数的不动点，不是数的不动点：$f(e) = e + 1$没有不动数，但它的每个不动点$e$都满足$P_e$和$P_{e + 1}$计算同一个函数。

::: proof
设$P_c$为双输入程序：在$(x, y)$上，它在$x$上运行$P_x$，若该运行停止并输出$z$，就在$y$上运行$P_z$。设$d(x) = s^1_1(c, x)$，它由@thm:halt-smn可知是全可计算的。则
$$ \varphi_{d(x)} = \varphi_{\varphi_x(x)} \quad \text{whenever } \varphi_x(x) \downarrow . $$ {#eq:cenum-d}
复合$f \circ d$是全可计算的。设$v$是它的一个索引。则$\varphi_v(v) = f(d(v))$有定义，且由@eq:cenum-d得$\varphi_{d(v)} = \varphi_{f(d(v))}$。所以$e = d(v)$是不动点。
:::

@fig:cenum-recursion画出了这三个程序。程序$P_{d(x)}$把$x$用了两次，一次作为代码，一次作为数据，就像第5章组合子$\mathsf{Y}$内的项$x \, x$（@thm:lcalc-fixed-point）。函数$f$起$F$的作用，$v$起$\lambda x.\, F (x x)$的作用。于是$e = d(v)$是$\mathsf{Y} F$的类似物。

::: figure fig:cenum-recursion {fig=f5-cenum-recursion width=1.0}
证明中的三个程序。$P_{d(x)}$在$y$上运行时，先在$x$上运行$P_x$，然后运行它输出的程序$P_z$。$P_v$在$x$上输出$f(d(x))$。不动点$e = d(v)$在$y$上运行$P_v$于$v$，它输出$f(e)$，然后运行$P_{f(e)}$于$y$。
:::

不动点不唯一。每个$\operatorname{pad}^k(v)$也是$f \circ d$的索引（@prop:halt-padding），所以每个$d(\operatorname{pad}^k(v))$都是不动点。函数$d$是单射（@exr:halt-smn-length），并且$v < \operatorname{pad}(v) < \cdots$，所以$f$有无穷多个不动点。

这个证明是一个算法，它从$f$的索引计算出不动点。

::: algorithm alg:cenum-fixed-point (变换的不动点)
1. 输入：全可计算函数$f$的索引$a$
2. 设$c$为这样一个程序：当输入$(x, y)$时，运行$P_x$在$x$上，当得到输出$z$时，再运行$P_z$在$y$上。
3. 设$v$为$x \mapsto f(s^1_1(c, x))$的索引，由$a$经@thm:halt-smn算出
4. 返回 $e = s^1_1(c, v)$
:::

Go 函数`FixedPoint`在一种模型中执行@alg:cenum-fixed-point，该模型中程序是 Go 值，s-m-n 定理构造闭包。

```go file=examples/F5/ce/fixed.go region=fixed
v := &Prog{Name: "v", Run: func(x Val, fuel *int) (Val, bool) {
    xp, isProg := x.(*Prog)
    if !isProg {
        return nil, false
    }
    return f(Diag(xp)), true
}}
return Diag(v)
```

这里`Diag`构造出$d(x)$。设$f$把程序$p$映射到这样一个程序：它把$0$映射到$1$，把$n > 0$映射到$n \cdot p(n - 1)$。于是不动点$e$计算阶乘，测试检查$e(5) = 120 = f(e)(5)$。模型里没有程序按名字调用自身，却出现了递归。对于把$p$映射到程序$x \mapsto p(x) + 1$的$f$，其不动点必须满足$\varphi_e = \varphi_e + 1$，所以它处处无定义，运行时会耗尽分到的全部燃料。

该定理给出了赖斯定理的第二个证明，正如第7章预告的那样。

::: proof (由递归定理证明@thm:rice-rice)
设$A$为一个索引集，满足$a \in A$和$b \notin A$，并假设$A$是可判定的。令$f(x) = b$对$x \in A$成立，$f(x) = a$对$x \notin A$成立。则$f$是全定义且可计算的，因此它有一个不动点$e$。若$e \in A$，则$\varphi_b = \varphi_e$且$b \notin A$，这对索引集来说是不可能的。若$e \notin A$，则$\varphi_a = \varphi_e$且$a \in A$，同样不可能。
:::

Mathlib 对其码的定理表述为 `Nat.Partrec.Code.fixed_point`：对每一个可计算的 `f`，都存在某个码 `c` 满足 `(f c).eval = c.eval`。

不动点也可以在参数中一致地选取。

::: proposition prop:cenum-parameters (带参数的递归定理)
对于每一个总可计算的$f \colon \mathbb{N}^2 \to \mathbb{N}$，都存在一个总可计算的$n$，使得$\varphi_{n(y)} = \varphi_{f(n(y), y)}$对每一个$y$成立。
:::

::: proof
设$P_b$在$(y, x)$上输出$f(d(x), y)$，且设$v(y) = s^1_1(b, y)$。则$v(y)$是$x \mapsto f(d(x), y)$的索引。设$n(y) = d(v(y))$。由@eq:cenum-d得$\varphi_{n(y)} = \varphi_{\varphi_{v(y)}(v(y))} = \varphi_{f(n(y), y)}$。
:::

::: lean prop:cenum-parameters
:::

Kleene 的论文给出了另一种形式：对每个部分可计算的$\psi(z, x)$，都存在一个$e$，满足$\varphi_e(x) \simeq \psi(e, x)$（@exr:cenum-kleene1938）。Mathlib 将其表述为`Nat.Partrec.Code.fixed_point₂`。它允许程序引用自身的索引。定义程序时，可以写成“在输入$x$上，令$e$为我自己的编号，然后……”，而该定理会提供$e$。

::: check chk:cenum-recursion
1. 不借助该定理，求$f = \operatorname{pad}$的一个不动点。
2. 如果对每个$x$，$\varphi_{f(x)}$都是常数$x$，那么$f$的不动点$e$做什么？
3. 为什么该定理不给出满足$f(e) = e$的$e$？
:::
