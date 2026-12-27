---
title: 泊松括号
---

设$(N, \omega)$是辛流形，例如$T^*Q$。$N$上的每个光滑函数$g$都对应一个向量场$X_g$。我们考察另一个函数$f$沿$X_g$的流如何变化。

## 定义与规则

::: definition def:cano-poisson-bracket (泊松括号)
$N$上的两个光滑函数$f$和$g$的**泊松括号**是这样一个光滑函数
$$ \{f, g\} = \omega(X_f, X_g) . $$ {#eq:cano-bracket}
:::

由于 $i_{X_f}\omega = df$，我们有 $\omega(X_f, X_g) = df(X_g)$。所以
$$ \{f, g\} = df(X_g) = X_gf , $$ {#eq:cano-bracket-derivative}
$f$沿$g$方向的变化率。在标准坐标下，@eq:dfm-hamilton-equations给出
$$ \{f, g\} = \sum_{i = 1}^n \Bigl( \frac{\partial f}{\partial q^i}\frac{\partial g}{\partial p_i} - \frac{\partial f}{\partial p_i}\frac{\partial g}{\partial q^i} \Bigr) = (\nabla f)^{\mathsf T}J\,\nabla g . $$ {#eq:cano-bracket-coordinates}
特别地，坐标自身的括号为
$$ \{q^i, q^j\} = 0 , \qquad \{p_i, p_j\} = 0 , \qquad \{q^i, p_j\} = \delta^i_j . $$ {#eq:cano-canonical-brackets}
有些书籍，例如[@landau1976, §42]，采用相反的符号。

::: proposition prop:cano-bracket-rules (括号的规则)
对于在$N$上的光滑函数$f, g, h$：

1. 括号在$\mathbb{R}$和$\{g, f\} = -\{f, g\}$上是双线性的；
2. $\{fg, h\} = f\{g, h\} + \{f, h\}g$，且对常数$c$有$\{f, c\} = 0$；
3. 若$F$在包含$(f_1, \dots, f_k)$所有值的$\mathbb{R}^k$的一个开集上光滑，则
$$ \{F(f_1, \dots, f_k), h\} = \sum_{j = 1}^k \frac{\partial F}{\partial x_j}(f_1, \dots, f_k)\,\{f_j, h\} . $$ {#eq:cano-bracket-chain}
:::

你将在@exr:cano-bracket-rules中证明这一点。利用规则2，我们可以无需求导来计算多项式的括号运算。例如
$$ \{q^2, p^2\} = 2q\{q, p^2\} = 4qp . $$ {#eq:cano-square-bracket}

## 计算括号的程序

对于由程序给出的函数，我们使用中心差分。

::: algorithm alg:cano-bracket (某点处的泊松括号)
1. 输入：关于$z = (q, p) \in \mathbb{R}^{2n}$的函数$f$和$g$，点$z$，步长$d > 0$
2. 对于一个函数$f$和一个索引$i$，定义$\delta_if = \bigl( f(z + de_i) - f(z - de_i) \bigr)/(2d)$
3. 令$s = 0$
4. 对于$i = 1, \dots, n$：将$\delta_if \cdot \delta_{n + i}g - \delta_{n + i}f \cdot \delta_ig$加到$s$上。
5. 返回 $s$
:::

```go file=examples/C8/symplectic/symplectic.go region=bracket
n := len(z) / 2
diff := func(f Function, i int) float64 {
    a := append([]float64(nil), z...)
    b := append([]float64(nil), z...)
    a[i] += d
    b[i] -= d
    return (f(a) - f(b)) / (2 * d)
}
sum := 0.0
for i := 0; i < n; i++ {
    sum += diff(f, i)*diff(g, n+i) - diff(f, n+i)*diff(g, i)
}
return sum
```

对于光滑函数，在精确算术下误差为$O(d^2)$；舍入会带来大小为$\varepsilon/d$的误差，其中$\varepsilon$是机器精度。若$f$和$g$是不超过$2$次的多项式，则中心差分是精确的，只剩下舍入误差。

## 场的括号

::: proposition prop:cano-bracket-fields (哈密顿场的括号)
对于在$N$上光滑的函数$f$和$g$，
$$ [X_f, X_g] = -X_{\{f, g\}} . $$ {#eq:cano-bracket-fields}
:::

::: proof
设$Y$是光滑向量场。由@thm:dfm-hamiltonian-flow知，$\mathcal{L}_{X_f}\omega = 0$。所以@prop:tlie-product-rule的第3部分给出
$$ X_f\bigl( \omega(X_g, Y) \bigr) = \omega([X_f, X_g], Y) + \omega(X_g, [X_f, Y]) . $$
这里$\omega(X_g, \cdot) = dg$。所以第一项是$X_f(Yg)$，最后一项是$[X_f, Y]g = X_f(Yg) - Y(X_fg)$。于是$\omega([X_f, X_g], Y) = Y(X_fg)$。由@eq:cano-bracket-derivative得$X_fg = \{g, f\} = -\{f, g\}$。所以$i_{[X_f, X_g]}\omega = -d\{f, g\}$，这就是所证。
:::

这个负号来自我们的两个约定：$i_{X_H}\omega = dH$和$[X, Y]f = X(Yf) - Y(Xf)$。用$f = \frac12q^2$和$g = p$来检验。此时$X_f = -q\,\partial_p$、$X_g = \partial_q$，所以$[X_f, X_g] = -[\partial_q, -q\,\partial_p] = \partial_p$。另一方面，$\{f, g\} = q$，$X_q = -\partial_p$。

由@prop:vff-bracket-gap可知，两个向量场的括号由四个流之间的间隙给出。从$z$出发，沿$X_f$走时间$s$，再沿$X_g$走时间$s$，然后沿$X_f$走时间$-s$，最后沿$X_g$走时间$-s$。在坐标图中，终点是
$$ z + s^2[X_f, X_g](z) + O(s^3) = z - s^2X_{\{f, g\}}(z) + O(s^3) . $$ {#eq:cano-gap}

@fig:cano-commutator以单摆为例展示了这一点，其中包含漂移和脉冲。取$f = \frac12p^2$和$g = -\cos q$，得到$\{f, g\} = -p\sin q$，以及向量场$-X_{\{f, g\}} = (\sin q, -p\cos q)$。

::: figure fig:cano-commutator {fig=c8-cano-commutator width=1.0}
$f = \frac12p^2$ 和 $g = -\cos q$ 在点 $(1, 0.8)$ 处的四流间隙。（a）$s = 0.5$ 的腿，顺序为 $X_f$、$X_g$、$X_{-f}$、$X_{-g}$。它们不闭合。（b）间隙被 $s^2$ 分割后，对应五个 $s$ 值的情况。它趋近于向量 $-X_{\{f, g\}}(1, 0.8) = (0.841, -0.432)$（箭头）。
:::

## 雅可比恒等式

::: theorem thm:cano-jacobi-identity (雅可比恒等式)
对于光滑函数 $f, g, h$ 在 $N$ 上，
$$ \{f, \{g, h\}\} + \{g, \{h, f\}\} + \{h, \{f, g\}\} = 0 . $$ {#eq:cano-jacobi}
:::

你将在@exr:cano-jacobi中证明这一点。该恒等式说明$\{\cdot, h\}$也是括号的导数。结合反交换性，它变为
$$ \{\{f, g\}, h\} = \{\{f, h\}, g\} + \{f, \{g, h\}\} . $$ {#eq:cano-jacobi-derivation}

在$N$上的光滑函数配备泊松括号构成一个实李代数（@def:lgp-lie-algebra）。映射$f \mapsto X_f$通过@eq:cano-bracket-fields反转括号，映射$f \mapsto -X_f$保持括号。若$N$连通，则具有$X_f = 0$的函数是常数[@arnold1989, §40]。

::: check chk:cano-poisson
1. 对$H = \frac1{2m}p^2 + U(q)$计算$\{q, H\}$和$\{p, H\}$。你发现了什么？
2. 计算 $\{qp, q^ap^b\}$，其中 $a, b \ge 0$ 为整数。
3. 设$f$和$g$是仅关于$q$的函数。求$\{f, g\}$和$\{f, p_ig\}$。
:::
