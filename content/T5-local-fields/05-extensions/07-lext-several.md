---
title: 一个具有多个扩张的域
---

现在设$K$是任意带有非平凡绝对值$\lvert x \rvert_v$（阿基米德或非阿基米德）的域，$K_v$是它的完备化。域$K$不一定完备。设$L$是$K$的有限可分扩张，次数为$n$。若$L$的一个处$w$含有延拓$\lvert x \rvert_v$的绝对值，就称它是$v$上的处。这种绝对值在$w$中只有一个，记作$\lvert x \rvert_w$。$L_w$是$L$的完备化，它包含$K_v$，即$K$在$L_w$中的闭包。

由本原元素定理（@thm:sepn-primitive-element），$L = K(a)$。设$h(x)$是$a$在$K$上的最小多项式。在更大的域$K_v$中它可能可约，
$$ h(x) = h_1(x) \cdots h_g(x) , $$ {#eq:lext-local-factors}
分解为首一不可约的$h_j \in K_v[x]$。它们互不相同，因为$h(x)$是可分离的。

::: theorem thm:lext-tensor ($v$上的处) {lean="none: Mathlib has the places of a number field and their completions, but not the decomposition of the tensor product"}
设$K$、$v$和$L = K(a)$如上所述。

1. 对每个$j$，恰有一个$L$在$v$上的处$w_j$，并有一个$K_v$上的同构$K_v[x]/(h_j) \cong L_{w_j}$，把$x$映到$a$。各处$w_1, \dots, w_g$互不相同，它们就是$L$在$v$上的所有处。
2. 映射$y \otimes c \mapsto (cy)_w$是$K_v$-代数的同构
$$ L \otimes_K K_v \cong \prod_{w \mid v} L_w . $$ {#eq:lext-tensor}
特别是，$\sum_{w \mid v} [L_w : K_v] = [L : K]$。
:::

::: proof
**从因子到处。** 域$E_j = K_v[x]/(h_j)$是$K_v$的有限扩张，所以$E_j$只有一个绝对值能延拓$K_v$的绝对值。它就是@thm:lext-extension，也是$K_v$为阿基米德绝对值时@sec:lext-extension的起点。映射$a \mapsto x$把$L$嵌入$E_j$（在$K$上），再把绝对值限制到$L$。这样就得到$v$上的处$w_j$。$x$的幂是$E_j$在$K_v$上的一组基，且$K$在$K_v$中稠密。所以由@thm:lext-norms，$L$的像在$E_j$中稠密。因此$E_j$是完备化$L_{w_j}$（@cor:lcmp-recognize）。

**不同的处。** 在域$L_{w_j}$中，元素$a$在$K_v$上的最小多项式是$h_j(x)$。所以处决定了因子；在第1部分中，每个$j$只有一个处。

**所有处。** 设$w$是$v$上的处。$L_w$的子域$K_v(a)$是$K_v$的有限扩张，所以在$L_w$中闭（@cor:lext-unique）。它包含稠密子域$L$。因此$L_w = K_v(a)$。$a$在$K_v$上的最小多项式是$h(x)$的不可约因子，记为$h_j(x)$。所以$L_w \cong E_j$，其中$a \mapsto x$。这个同构保持绝对值，因为$E_j$只有一个（绝对值）。所以$w = w_j$。

**乘积。** 由@thm:tnsm-fields，代数$L \otimes_K K_v$同构于$K_v[x]/(h)$，且同构于域$E_j$的乘积。元素$a \otimes 1$在每个因子中映到$x$，所以结合$E_j \cong L_{w_j}$，这就是第2部分中的映射。关于$K_v$的次数给出了最后的结论。
:::

对于$K = \mathbb{Q}$和$v = p$，这就是@thm:padl-factors。这里它对所有带绝对值的域都成立。对于$K = \mathbb{Q}$和$v = \infty$，因子$h_j(x)$的次数为$1$或$2$，由此得到数域的实处和复处。

::: corollary cor:lext-local-norm (局部次数、范数和迹) {lean="none: the proof needs the decomposition of the tensor product into completions, which Mathlib does not have"}
设 $y \in L$。

1. 范数和迹是 $N_{L/K}(y) = \prod_{w \mid v} N_{L_w/K_v}(y)$ 和 $\operatorname{Tr}_{L/K}(y) = \sum_{w \mid v} \operatorname{Tr}_{L_w/K_v}(y)$。
2. 我们有$\prod_{w \mid v} \lvert y \rvert_w^{[L_w : K_v]} = \lvert N_{L/K}(y) \rvert_v$。
3. 如果赋值$v$是离散的，则$\sum_{w \mid v} e_wf_w = [L : K]$，其中$e_w$和$f_w$分别是$w$对$v$的分岐指数和剩余域次数。
:::

::: proof
1. $L$ 关于 $K$ 的一组基，也是 $L \otimes_K K_v$ 关于 $K_v$ 的一组基。乘以 $y$ 的矩阵在这两组基下是相同的。由 @eq:lext-tensor 可知，该矩阵在另一组基下是一个分块对角矩阵，每个 $w$ 对应一个分块，该分块是乘以 $y$ 在 $L_w$ 上的矩阵。
2. 这由第1部分及$\lvert y \rvert_w^{[L_w : K_v]} = \lvert N_{L_w/K_v}(y) \rvert_v$得出。
3. 一个完备化具有相同的赋值域和剩余域（@prop:lcmp-invariants）。因此，$e_w$和$f_w$属于$L_w/K_v$，而$[L_w : K_v] = e_wf_w$由@thm:lext-ef得出。
:::

现在我们明白了开头（@pit:lext-formula）中的陷阱。在$\mathbb{Q}_7$上，多项式$x^2 - 2$分解成两个因子，所以$\mathbb{Q}(\sqrt2)$在$7$上有两个处。带范数的公式给出$(\lvert y \rvert_{w_1}\lvert y \rvert_{w_2})^{1/2}$。

::: pitfall pit:lext-inseparable (扩张必须是可分离的)
在@ex:lext-defect中，$L = K(u)$，而$x^p - u^p$是$u$的最小多项式。$K$的完备化是$\mathbb{F}_p((t))$，它包含$u$。所以在$K_v$上，该多项式为$(x - u)^p$。在$v$上只有一个处，且$L_w = K_v$，局部次数为$1$，而不是$p$。代数$L \otimes_K K_v$含有幂零元素，所以它不是域的乘积。
:::

::: example ex:lext-cube-root-ten ($\mathbb{Q}(\sqrt[3]{10})$的各个处)
我们把$h(x) = x^3 - 10$在$\mathbb{Q}_p$上因式分解。结果如@fig:lext-several所示。

- $p = 2$和$p = 5$。牛顿多边形只有一条边，斜率为$-\frac13$。所以$h(x)$不可约，其中$e = 3$，$f = 1$。
- $p = 3$。作代换$x = z + 1$，得$z^3 + 3z^2 + 3z - 9$，其顶点为$(0, 2)$、$(1, 1)$、$(3, 0)$。所以$\mathbb{Q}_3$中有一个根，以及一个二次因子，其$e = 2$。若$c$是这个根，则另外两个根是$c\zeta$和$c\zeta^2$，其中$\zeta$的阶为$3$。所以两个完备化是$\mathbb{Q}_3$和$\mathbb{Q}_3(\zeta)$。
- $p = 7$。模$7$的立方剩余为$0, 1, 6$，且$10 \equiv 3$。所以$h(x)$模$7$不可约，且有一个位，其$f = 3$。
- $p = 11$。每个模$11$的剩余类恰好以一种方式成为立方，因为$3$不整除$10$。所以有两个处，分别满足$f = 1$和$f = 2$。
- $p = 37$。这里 $3^3 = 27 \equiv -10$，所以 $-3$是 $10$的立方根。另外 $3 \mid 36$，因此有三个根，也有三处满足 $e = f = 1$。
- $v = \infty$。有一个实根和一对复根，所以有一个实位置和一个复位置。
:::

::: figure fig:lext-several {fig=t5-lext-several width=0.95}
$\mathbb{Q}(\sqrt[3]{10})$在 $p = 2, 3, 5, 7, 11$ 上的各位置。每个方框是 $x^3 - 10$ 在 $\mathbb{Q}_p$ 上的一个不可约因式，其宽度是次数 $ef$。每行中，方框的宽度之和为 $3$。颜色较深的方框满足 $e > 1$。
:::

::: example ex:lext-all-places (在所有位置上都是一个元素)
设 $y = \sqrt[3]{10} - 2$ 在 $L = \mathbb{Q}(\sqrt[3]{10})$ 中。它是 $(z + 2)^3 - 10 = z^3 + 6z^2 + 12z - 2$ 的根，所以 $N_{L/\mathbb{Q}}(y) = 2$。

- 当 $p \neq 2$ 时，系数在 $\mathbb{Z}_p$ 中，且最后一个系数是单位。所以所有根的大小都是 $1$，并且对 $p$ 上方的每个 $w$，都有 $\lvert y \rvert_w = 1$。
- 在 $2$ 上有一个位置，局部次数为 $3$。所以 $\lvert y \rvert_w = \lvert 2 \rvert_2^{1/3} = 2^{-1/3}$，并且 $\lvert y \rvert_w^3 = \frac12$。
- 在实位置处，$\lvert y \rvert = 0.1544\dots$；在复位置处，大小的平方是 $12.95\dots$。由推论第 2 部分，取 $v = \infty$，这两个数的乘积恰好是 $2$。

所以所有数 $\lvert y \rvert_w^{[L_w : \mathbb{Q}_v]}$ 的乘积为 $\frac12 \cdot 2 = 1$。本节末尾的练习要求证明：对任一数域中的每个 $y \neq 0$，这一结论都成立。
:::

@prop:lext-residual使这个例子成为一般方法。我们对 $g(x)$ 模 $p$ 进行因式分解，并对每个重根在平移后考察牛顿多边形。

::: algorithm alg:lext-places (由牛顿多边形得到的位置)
输入：一个无重根的首一多项式 $g \in \mathbb{Z}[x]$ 和一个素数 $p$。输出：$g(x)$ 在 $\mathbb{Q}_p$ 上的不可约因式所对应的配对 $(e, f)$，或回答“未确定”。如果 $g(x)$ 在 $\mathbb{Q}$ 上不可约，那么这些就是 $\mathbb{Q}[x]/(g)$ 在 $p$ 上各位置 $w$ 对应的配对 $(e_w, f_w)$。

1. 对 $\bar g(x)$ 模 $p$ 进行因式分解。一个次数为 $d$ 的单因式给出一个位置，满足 $e = 1$ 和 $f = d$。如果某个重因式的次数大于 $1$，就停止，不作判断。
2. 对于多重因式 $x - \bar c$，用步骤 3（取 $n = 0$）找出满足 $v(\alpha - c) > 0$ 的根 $\alpha$ 所对应的位置。
3. 为处理根与$v(\alpha - c) > n$，首先考察$g(c)$。若$g(c) = 0$，则$c$给出一个具有$e = f = 1$的点，我们将$g(x)$除以$x - c$。然后计算斜率为$-m$和$m > n$的$g(x + c)$边形的各边。对每一侧将余式多项式因式分解。一个简单的次数为$d$的因式给出一个具有$e$的点，由$m = \frac he$和$f = d$得到。若多重因式为$y - \bar u$且$e = 1$，则再次执行步骤3，以$c + up^m$和$m$代替$c$和$n$。其他多重因式会使算法停止而无结论。

```go file=examples/T5/newton/newton.go region=places
// Places returns the places over p of Q[x]/(g) for a monic g without multiple
// roots. The second result is false if the method does not decide.
func Places(g []*big.Int, p int64) ([]Place, bool) {
    r := make([]int64, len(g))
    for i, a := range g {
        r[i] = new(big.Int).Mod(a, big.NewInt(p)).Int64()
    }
    var out []Place
    for _, u := range FactorMod(r, p) {
        if u.M == 1 { // Hensel's lemma: an unramified extension
            out = append(out, Place{1, len(u.R) - 1})
        } else if len(u.R) > 2 { // a multiple factor of degree 2 or more
            return nil, false
        } else if t, ok := near(g, p, big.NewInt((p-u.R[0])%p), 0); ok {
            out = append(out, t...)
        } else {
            return nil, false
        }
    }
    return out, true
}

// near returns the places that belong to the roots a with v(a - c) > n.
func near(g []*big.Int, p int64, c *big.Int, n int) (out []Place, ok bool) {
    g = Shift(g, c)
    if g[0].Sign() == 0 { // c is a root
        out, g = append(out, Place{1, 1}), g[1:]
    }
    for _, s := range Polygon(g, p) {
        if s.H <= n*s.E {
            break // the other roots are farther from c
        }
        for _, u := range FactorMod(Residual(g, p, s), p) {
            if u.M == 1 {
                out = append(out, Place{s.E, len(u.R) - 1})
            } else if s.E > 1 || len(u.R) > 2 {
                return nil, false
            } else { // a multiple root u of the residual polynomial
                w := new(big.Int).Exp(big.NewInt(p), big.NewInt(int64(s.H)), nil)
                w.Mul(w, big.NewInt(p-u.R[0]))
                t, ok := near(g, p, w, s.H)
                if !ok {
                    return nil, false
                }
                out = append(out, t...)
            }
        }
    }
    return out, true
}
```
:::

算法结束。如果 $c$ 到根 $\alpha$ 的距离小于根与根之间的距离，那么就只剩下 $\alpha$，它的边长为 $1$。算法给出答案时，由亨泽尔引理和 @prop:lext-residual 可知答案正确。对 $x^3 - 10$，它能判定所有素数。瓜迪亚、蒙特斯和纳特的方法也处理了剩下的情形。它使用更高阶的多边形，其中的多项式次数更高，用来代替 $x - c$[@guardia2012]。

::: check chk:lext-several
1. 求 $\mathbb{Q}(\sqrt[3]{10})$ 在 $13$ 上的各位置，并给出它们的 $e$ 和 $f$。
2. 设 $L = \mathbb{Q}(\sqrt m)$，其中 $m$ 无平方因子。描述 $2$ 上的各位置，并用 $m$ 模 $8$ 的类来表示。
3. 乘积公式对 $\mathbb{Q}$ 成立。用 @cor:lext-local-norm 证明：如果使用绝对值 $\lvert y \rvert_w^{[L_w : \mathbb{Q}_v]}$，那么它对每个数域 $L$ 都成立。
:::
