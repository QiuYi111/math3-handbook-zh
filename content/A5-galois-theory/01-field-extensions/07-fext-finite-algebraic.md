---
title: 代数元在代数扩张上仍为代数元
---

$\sqrt 2 + \sqrt[3]{3}$是否是$\mathbb{Q}$上的代数元？@ex:fext-sqrt2-cbrt3求出了它的次数，所以是的。但一个次数为5和7的两个代数数之和，用手计算会更困难。本节说明：代数元素的和、积与商始终是代数的，且这一结论无需计算任何多项式即可得出。所用工具是线性代数：在一个有限维空间中，一个元素的幂不可能保持线性无关。

## 有限扩张是代数扩张

::: theorem thm:fext-finite-algebraic (有限扩张是代数的。)
设$L/K$是次数为$n$的有限扩张。则每个$\alpha \in L$都是$K$上的代数元，且它的次数整除$n$。
:::

::: proof
$L$的维数是$n$，空间中的$n + 1$个元素$1, \alpha, \dots, \alpha^n$在$K$上线性相关。存在一个线性关系$c_0 + c_1\alpha + \dots + c_n\alpha^n = 0$，其中某些$c_i \neq 0$不全为零，由此得到一个以$\alpha$为根的非零多项式。由@cor:fext-degree-divides可知，该多项式的次数整除$n$。
:::

::: lean thm:fext-finite-algebraic
:::

这个证明也给出一种方法。将$\alpha$的幂用$L$的一组基表示出来，并在第一个可由前面各项表示出来的幂处停止。这个线性关系的系数就是最小多项式，因为不存在次数更小的以$\alpha$为根的多项式。

::: algorithm alg:fext-minpoly (由第一个线性关系得到的最小多项式)
1. 设$v_0 = 1$，在$L$的$K$基下写出
2. 对于$k = 1, 2, \dots$
3. | 计算$v_k = \alpha v_{k-1}$，即$\alpha^k$的坐标
4. | 若对某些$c_i \in K$有$v_k = \sum_{i < k} c_iv_i$
5. | | 返回 $x^k - c_{k-1}x^{k-1} - \dots - c_0$
:::

::: example ex:fext-minpoly-sqrt23 (√2 + √3 的最小多项式)
设$\theta = \sqrt 2 + \sqrt 3$。在$\mathbb{Q}(\sqrt 2, \sqrt 3)$的基$1, \sqrt 2, \sqrt 3, \sqrt 6$下，$\theta$的幂为

| 幂 | $1$ | $\sqrt 2$ | $\sqrt 3$ | $\sqrt 6$ |
|---|---|---|---|---|
| $\theta^0$ | 1 | 0 | 0 | 0 |
| $\theta^1$ | 0 | 1 | 1 | 0 |
| $\theta^2$ | 5 | 0 | 0 | 2 |
| $\theta^3$ | 0 | 11 | 9 | 0 |
| $\theta^4$ | 49 | 0 | 0 | 20 |

前四行线性无关：第$\theta^1$行和第$\theta^3$行只用到$\sqrt 2$和$\sqrt 3$，其行列式为$1 \cdot 9 - 1 \cdot 11 = -2$；第$\theta^0$行和第$\theta^2$行只用到$1$和$\sqrt 6$。最后一行是$10\,\theta^2 - \theta^0$，因为$10 \cdot 5 - 1 = 49$而$10 \cdot 2 = 20$。所以$\theta^4 = 10\theta^2 - 1$，并且
$$ m_\theta = x^4 - 10x^2 + 1 . $$
:::

该包的函数`MinPoly`会以精确有理数运行此方法。它将每个约简向量与其生成所用的幂次组合一起保存，因此依赖关系在消去过程中无需额外开销即可得出。

```go file=examples/A5/numfield/numfield.go region=minpoly
v, comb := pw, poly.FromRats(xk)
for _, r := range rows {
    if c := v[r.pivot]; c.Sign() != 0 {
        f := new(big.Rat).Set(c)
        v = a.Sub(v, a.Scale(f, r.v))
        comb = poly.Sub(comb, poly.Scale(f, r.comb))
    }
}
p := 0
for p < len(v) && v[p].Sign() == 0 {
    p++
}
if p == len(v) {
    return poly.Monic(comb)
}
f := new(big.Rat).Inv(v[p])
rows = append(rows, row{a.Scale(f, v), poly.Scale(f, comb), p})
```

## 有限个代数生成元

::: proposition prop:fext-finite-generated (有限是指由代数元素有限生成)
扩张$L/K$是有限的，当且仅当$L = K(\alpha_1, \dots, \alpha_r)$，其中$\alpha_i$是有限多个在$K$上代数的元素。此时
$$ [L : K] \le \prod_{i=1}^r \deg m_{\alpha_i, K} . $$
:::

::: proof
若$L/K$有限，基$\alpha_1, \dots, \alpha_r$生成$L$，其元素由@thm:fext-finite-algebraic可知为代数数。反之，设$K_0 = K$与$K_i = K_{i-1}(\alpha_i)$，使得$K_r = L$由@prop:fext-adjoin-quotients得出。元素$\alpha_i$是$m_{\alpha_i, K}$的根，这是一个系数在$K \subseteq K_{i-1}$中的多项式。因此，它关于$K_{i-1}$的最小多项式整除$m_{\alpha_i, K}$，且$[K_i : K_{i-1}] \le \deg m_{\alpha_i, K}$由@thm:fext-degree-minpoly得出。塔律将这些上界相乘。
:::

::: lean prop:fext-finite-generated
:::

## 代数元素构成一个域

::: theorem thm:fext-algebraic-subfield (代数元素构成一个子域)
设$L/K$是扩张。$L$中在$K$上为代数的元素构成$L/K$的一个中间域。若$\alpha$和$\beta$是代数元，次数分别为$d$和$e$，则$\alpha + \beta$、$\alpha - \beta$、$\alpha\beta$，以及对$\beta \neq 0$的情形$\alpha/\beta$，都是代数元，次数至多为$de$。
:::

::: proof
由@prop:fext-finite-generated可知，域$K(\alpha, \beta)$在$K$上有限，次数至多为$de$。它包含这四个元素，而由@thm:fext-finite-algebraic可知，这些元素在$de$上的次数至多为代数元素。由于$K$中的元素都是代数元，该集合包含$K$，并且对域运算封闭。
:::

::: lean thm:fext-algebraic-subfield
:::

该定理并未说明$\alpha + \beta$对应的多项式具体是什么。它只说存在这样一个次数至多为$de$的多项式。要找到它，可在$K(\alpha, \beta)$中运行@alg:fext-minpoly，以乘积$\alpha^i\beta^j$为基；`numfield`找到$\sqrt 2 + \sqrt[3]{3}$的六次多项式（@exr:fext-sqrt2-cbrt3-minpoly）就是这样做的方法。界$de$可能取得严格小于：例如$\sqrt 2 + (-\sqrt 2) = 0$的次数为1。

::: example ex:fext-algebraic-numbers (代数数域)
取$L = \mathbb{C}$和$K = \mathbb{Q}$。由@thm:fext-algebraic-subfield可知，代数数构成$\mathbb{C}$的一个子域，记为$\overline{\mathbb{Q}}$。它包含$\sqrt 2$、$i$、$\omega$和$\sqrt[3]{2}$，因此也包含由这些数通过四则运算构造出的所有数，例如$(1 + \sqrt[3]{2})/(i - \sqrt 2)$。@fig:fext-algebraic-numbers展示了某些低次整系数多项式的根，是$\overline{\mathbb{Q}}$的一小部分。第11章证明了$\overline{\mathbb{Q}}$是代数闭域。
:::

::: figure fig:fext-algebraic-numbers {fig=a5-fext-algebraic-numbers width=0.9}
对各项系数为整数、满足$|a_i| \le 3$且$a_1, a_2, a_3$不全为零的多项式$a_3x^3 + a_2x^2 + a_1x + a_0$，按其在$\mathbb{Q}$上的次数为复根着色：次数 1 的根在实轴上，次数 2 和次数 3 的根各有其色。图形关于实轴对称，因为一个根是复根，它的共轭也是根。
:::

::: pitfall pit:fext-algebraic-not-finite (代数并不意味着有限)
$\overline{\mathbb{Q}}$的每个元素在$\mathbb{Q}$上都是代数元，但$[\overline{\mathbb{Q}} : \mathbb{Q}]$是无限的。对每个$n \ge 1$，由艾森斯坦判别法（素数2，见A4@thm:irrt-eisenstein）可知多项式$x^n - 2$不可约，因此$\sqrt[n]{2}$的次数为$n$，且由@cor:fext-degree-divides得$[\overline{\mathbb{Q}} : \mathbb{Q}] \ge n$。@thm:fext-finite-algebraic只在一个方向上成立。
:::

## 代数扩张的塔

::: theorem thm:fext-algebraic-tower (代数扩张上的代数扩张仍是代数扩张)
设$K \subseteq E \subseteq L$是域。假设$E$的每个元素在$K$上都是代数元，且$\alpha \in L$在$E$上是代数元。则$\alpha$在$K$上是代数元。
:::

::: proof
设$m_{\alpha, E} = x^n + c_{n-1}x^{n-1} + \dots + c_0$，其中$c_i$属于$E$。它们在$K$上都是代数元，所以由@prop:fext-finite-generated可知$E' = K(c_0, \dots, c_{n-1})$在$K$上有限。元素$\alpha$是系数在$E'$中的某个多项式的根，所以$E'(\alpha)$在$E'$上有限。由塔律，$E'(\alpha)$在$K$上有限，从而由@thm:fext-finite-algebraic可知$\alpha$在$K$上是代数元。
:::

::: lean thm:fext-algebraic-tower
:::

::: example ex:fext-nested-root (一个嵌套平方根)
设$\alpha = \sqrt{1 + \sqrt 2}$。它是$x^2 - (1 + \sqrt 2)$在$E = \mathbb{Q}(\sqrt 2)$上的根，而$E$在$\mathbb{Q}$上是代数元。所以$\alpha$在$\mathbb{Q}$上是代数元，且该证明给出的次数上界为$2 \cdot 2 = 4$。这里多项式容易找出：由$\alpha^2 - 1 = \sqrt 2$得$(\alpha^2 - 1)^2 = 2$，所以$\alpha$是$x^4 - 2x^2 - 1$的根。
:::

因此，凡能用整数、四则运算和任意次根号表示的数都是代数数。第9章说明反过来不成立：$x^5 - 4x + 2$的所有根都是代数数，但没有一个能写成这种形式。

::: check chk:fext-finite-algebraic
1. 不计算多项式，给出$\sqrt 3 + \sqrt[4]{5}$在$\mathbb{Q}$上的次数的一个上界。
2. $\sqrt[3]{2 + \sqrt 5}$关于$\mathbb{Q}$是代数元吗？给出一个以该数为根的非零多项式。
3. 实数中在$\mathbb{Q}$上代数的数构成的集合是域吗？它关于$\mathbb{Q}$是有限的吗？
:::
