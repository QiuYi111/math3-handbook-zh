---
title: 一个根的 sl₂
---

在$\mathfrak{sl}_3$中，矩阵$E_{12}$、$E_{21}$和$E_{11} - E_{22}$张成一个$\mathfrak{sl}_2$的复本。它属于根系对$\pm(\varepsilon_1 - \varepsilon_2)$。本节为每一个根$L$找到这样的复本，并将$L$作为该复本的模进行研究。

## 一个根及其相反数

回顾 @cor:rtsp-form-on-h 中的元素 $t_\lambda \in H$，它对所有 $h \in H$ 都满足 $\kappa(t_\lambda, h) = \lambda(h)$。

::: lemma lem:rtsp-root-facts (根的基本事实)
设 $\Phi$ 为 $L$ 关于 $H$ 的根的集合。

1. $\Phi$张成$H^*$。
2. 如果 $\alpha \in \Phi$，那么 $-\alpha \in \Phi$。
3. 如果 $\alpha \in \Phi$，且 $x \in L_\alpha$、$y \in L_{-\alpha}$，那么 $[x, y] = \kappa(x, y)t_\alpha$。所以 $[L_\alpha, L_{-\alpha}] = \mathbb{C}t_\alpha$。
4. 如果 $\alpha \in \Phi$，那么 $\alpha(t_\alpha) = \kappa(t_\alpha, t_\alpha) \neq 0$。
:::

::: proof
1. 如果 $\Phi$ 不能张成 $H^*$，则存在 $H$ 中的 $h \neq 0$，使得对所有 $\alpha \in \Phi$ 都有 $\alpha(h) = 0$。那么 $h$ 与 $H$ 可交换，也与每个 $L_\alpha$ 可交换，因此 $h$ 位于 $L$ 的中心。半单代数的中心为 $0$（@prop:nsol-no-abelian），矛盾。

2. 由@prop:rtsp-orthogonality，$\dim L_{-\alpha} = \dim L_\alpha \neq 0$。

3. 由@prop:rtsp-decomposition，$[x, y] \in H$。设$h \in H$。该形式不变，所以
$$ \kappa(h, [x, y]) = \kappa([h, x], y) = \alpha(h)\kappa(x, y) = \kappa(h, t_\alpha)\kappa(x, y) = \kappa(h, \kappa(x, y)t_\alpha) . $$
$\kappa$ 在 $H$ 上的限制是非退化的，因此 $[x, y] = \kappa(x, y)t_\alpha$。这说明 $[L_\alpha, L_{-\alpha}] \subseteq \mathbb{C}t_\alpha$。对于 $L_\alpha$ 中的 $x \neq 0$，存在 $y \in L_{-\alpha}$ 使 $\kappa(x, y) \neq 0$（@prop:rtsp-orthogonality）。所以两个空间相等。

4. 这个等式是$t_\alpha$的定义，其中包含$h = t_\alpha$。假设$\alpha(t_\alpha) = 0$。选取$x \in L_\alpha$和$y \in L_{-\alpha}$，满足$\kappa(x, y) = 1$。则有$[x, y] = t_\alpha$、$[t_\alpha, x] = \alpha(t_\alpha)x = 0$和$[t_\alpha, y] = -\alpha(t_\alpha)y = 0$。因此$K = \mathbb{C}x + \mathbb{C}y + \mathbb{C}t_\alpha$是一个子代数，具有$[K, K] = \mathbb{C}t_\alpha$和$[K, [K, K]] = 0$。它可解，因而$\operatorname{ad}_L K$也可解。由@cor:nsol-triangular可知，$L$存在一组基，使得所有$\operatorname{ad} z$在$z \in K$条件下均为上三角矩阵。于是$\operatorname{ad} t_\alpha = [\operatorname{ad} x, \operatorname{ad} y]$是上三角矩阵，其对角线为$0$，故为幂零矩阵。但$t_\alpha \in H$，所以$\operatorname{ad} t_\alpha$也是可对角化的。因此$\operatorname{ad} t_\alpha = 0$，且$t_\alpha$位于中心，即为$0$。这与$\alpha \neq 0$矛盾。
:::

::: lean lem:rtsp-root-facts
:::

对于根 $\alpha$，我们可以除以 $\alpha(t_\alpha)$。

::: definition def:rtsp-coroot (共轭根)
设 $\alpha \in \Phi$。$\alpha$的**余根**是元素
$$ h_\alpha = \frac{2}{\kappa(t_\alpha, t_\alpha)}\,t_\alpha \in H . $$ {#eq:rtsp-coroot}
:::

::: lean def:rtsp-coroot
:::

这个因子使得 $\alpha(h_\alpha) = 2$，正如 $h$ 和 $e$ 在 $\mathfrak{sl}_2$ 中那样。由于 $t_{-\alpha} = -t_\alpha$，可得 $h_{-\alpha} = -h_\alpha$。余根是直线 $[L_\alpha, L_{-\alpha}]$ 上唯一使 $\alpha$ 取值为 $2$ 的元素。这提供了一种不用 Killing 形式就能计算它的方法。

::: theorem thm:rtsp-sl2-of-root (一个根的 $\mathfrak{sl}_2$ 副本)
设$\alpha \in \Phi$，且设$e_\alpha \in L_\alpha$非零。则存在$f_\alpha \in L_{-\alpha}$使得
$$ [h_\alpha, e_\alpha] = 2e_\alpha, \qquad [h_\alpha, f_\alpha] = -2f_\alpha, \qquad [e_\alpha, f_\alpha] = h_\alpha . $$ {#eq:rtsp-triple}
所以$S_\alpha = \mathbb{C}e_\alpha \oplus \mathbb{C}h_\alpha \oplus \mathbb{C}f_\alpha$是$L$的一个子代数，且与$\mathfrak{sl}_2(\mathbb{C})$同构。
:::

::: proof
由 @prop:rtsp-orthogonality 可知，存在 $y \in L_{-\alpha}$ 使 $\kappa(e_\alpha, y) \neq 0$。将 $y$ 乘以一个数，得到 $f_\alpha$，使 $\kappa(e_\alpha, f_\alpha) = 2/\kappa(t_\alpha, t_\alpha)$。由 @lem:rtsp-root-facts 的第3部分，$[e_\alpha, f_\alpha] = \kappa(e_\alpha, f_\alpha)t_\alpha = h_\alpha$。另两个等式成立，因为 $\alpha(h_\alpha) = 2$，且 $e_\alpha$ 和 $f_\alpha$ 分别是 $\alpha$ 和 $-\alpha$ 的根向量。这三个元素都不为 $0$，且分别属于 @eq:rtsp-decomposition 的三个不同直和项，所以线性无关。这些等式就是 $\mathfrak{sl}_2$ 中 $e, h, f$ 的等式。
:::

::: lean thm:rtsp-sl2-of-root
:::

所以每个根在 $L$ 中给出一个 $\mathfrak{sl}_2$ 三元组。在 $\mathfrak{sl}_n$ 中，根 $\alpha = \varepsilon_i - \varepsilon_j$ 的三元组是
$$ e_\alpha = E_{ij}, \qquad f_\alpha = E_{ji}, \qquad h_\alpha = E_{ii} - E_{jj} . $$ {#eq:rtsp-sln-triple}
@fig:rtsp-sl2-of-root展示了$\mathfrak{sl}_3$中的三个副本。

::: figure fig:rtsp-sl2-of-root {fig=a9-rtsp-sl2-of-root width=0.85}
$\mathfrak{sl}_3$ 中对应根对 $\pm(\varepsilon_1 - \varepsilon_2)$、$\pm(\varepsilon_2 - \varepsilon_3)$、$\pm(\varepsilon_1 - \varepsilon_3)$ 的三个 $\mathfrak{sl}_2$ 副本。每个面板都标出该副本所用的矩阵中的四个位置。
:::

::: example ex:rtsp-coroot-sl3 ($\mathfrak{sl}_3$中的余根)
对于 $\alpha = \varepsilon_1 - \varepsilon_2$，我们求得 @ex:rtsp-t-sl3 中的 $t_\alpha = \tfrac16(E_{11} - E_{22})$。所以 $\kappa(t_\alpha, t_\alpha) = \alpha(t_\alpha) = \tfrac13$，且 $h_\alpha = 6t_\alpha = E_{11} - E_{22}$。这与 @eq:rtsp-sln-triple 一致。这里 $\kappa(e_\alpha, f_\alpha) = 6\operatorname{tr}(E_{12}E_{21}) = 6 = 2/\tfrac13$，正如证明中那样。

$\varepsilon_1 - \varepsilon_2$、$\varepsilon_2 - \varepsilon_3$ 和 $\varepsilon_1 - \varepsilon_3$ 的余根分别是 $\operatorname{diag}(1, -1, 0)$、$\operatorname{diag}(0, 1, -1)$ 和 $\operatorname{diag}(1, 0, -1)$。其中第三个是前两个之和。在第6.9节中，我们会遇到一个根 $\alpha + \beta$，它满足 $h_{\alpha + \beta} \neq h_\alpha + h_\beta$。
:::

## 根空间是直线

现在 $L$ 是 $S_\alpha$ 的模，依据是 $\operatorname{ad}$。我们已知所有这样的模：它们是模 $V(m)$ 的直和。在 $V(m)$ 中，$h$ 的特征值是 $m, m - 2, \dots, -m$，每个特征值的重数为 $1$（@thm:sltw-classification）。我们把这用于 $L$ 中属于 $\alpha$ 所在直线的部分。

::: theorem thm:rtsp-dim-one (根空间是直线，其中唯一的倍数是 $\pm\alpha$)
设 $\alpha \in \Phi$。

1. $\dim L_\alpha = 1$.
2. 如果$c \in \mathbb{C}$和$c\alpha \in \Phi$，那么$c = 1$或$c = -1$。
:::

::: proof
设 $e_\alpha, h_\alpha, f_\alpha$ 和 $S_\alpha$ 如 @thm:rtsp-sl2-of-root 所述，其中 $e_\alpha$ 任取。设 $M$ 为所有满足 $c \in \mathbb{C}$ 的权重空间 $L_{c\alpha}$ 的直和。对于 $c = 0$，该空间是 $H$，且只有有限多个空间不为 $0$。由 @prop:rtsp-additive 可知，$\operatorname{ad} e_\alpha$ 把 $L_{c\alpha}$ 映入 $L_{(c + 1)\alpha}$，$\operatorname{ad} f_\alpha$ 把它映入 $L_{(c - 1)\alpha}$。所以 $M$ 是 $S_\alpha$ 模。在 $L_{c\alpha}$ 上，元素 $h_\alpha$ 按 $c\alpha(h_\alpha) = 2c$ 作用。$h_\alpha$ 在 $M$ 上的特征值都是整数，所以只要 $c\alpha$ 是根，就有 $2c \in \mathbb{Z}$。对应 $0$ 的特征空间是 $H$。

*两个我们已知的子模.* 让 $H' = \ker\alpha \subseteq H$，维数为 $\dim H - 1$。对于 $h \in H'$，我们有 $[h, e_\alpha] = \alpha(h)e_\alpha = 0$，$[h, f_\alpha] = 0$ 和 $[h, h_\alpha] = 0$。因此 $S_\alpha$ 在 $H'$ 上的作用为 $0$，且 $H'$ 是一个子模。第二个子模是 $S_\alpha$。由于 $\alpha(h_\alpha) = 2$，故有 $h_\alpha \notin H'$。所以和 $H' \oplus S_\alpha$ 是直和，且包含 $H = H' \oplus \mathbb{C}h_\alpha$。

其余部分仅有奇数权重。由完全可约性（@prop:sltw-complete-reducibility）可知，存在一个子模 $N$ 满足 $M = H' \oplus S_\alpha \oplus N$。$h_\alpha$ 在 $M$ 上关于 $0$ 的特征子空间是 $H$，且它包含于 $H' \oplus S_\alpha$。因此 $0$ 不是 $h_\alpha$ 在 $N$ 上的特征值。每一个具有 $m$ 为偶数的 $V(m)$ 都有特征值 $0$。所以 $N$ 是若干个具有 $m$ 为奇数的模 $V(m)$ 的和，且它仅有奇数特征值。

*结论。* 特征值 $2$ 在 $h_\alpha$ 上属于 $M$，属于 $L_\alpha$。它不出现在 $N$ 或 $H'$ 中，因此 $L_\alpha = \mathbb{C}e_\alpha$。这是第一部分。特征值 $4$ 属于 $L_{2\alpha}$，且它不出现在 $H'$、$S_\alpha$、$N$ 中。所以 $2\alpha$ 不是根。我们已证明对每一个根 $\alpha$：其二倍都不是根。因此 $\tfrac12\alpha$ 不是根，因为它的二倍是根 $\alpha$。这说明特征值 $1$，它属于 $L_{\alpha/2}$，不会出现在 $M$ 上。但每一个具有 $m$ 为奇数的 $V(m)$ 都有特征值 $1$。所以 $N = 0$ 和 $M = H' \oplus S_\alpha = H \oplus \mathbb{C}e_\alpha \oplus \mathbb{C}f_\alpha$。在倍数 $c\alpha$ 中，唯一的根是 $\alpha$ 和 $-\alpha$。
:::

::: lean thm:rtsp-dim-one
:::

该定理有两个直接推论。首先，$\dim L = \dim H + |\Phi|$，其中$|\Phi|$为偶数。其次，根的三元组在尺度上是唯一的：$e_\alpha$可以乘以一个数$c \neq 0$，然后$f_\alpha$除以$c$。因此，子代数$S_\alpha$仅依赖于$\alpha$和$S_{-\alpha} = S_\alpha$。

## 计算根与共根

::: algorithm alg:rtsp-root-spaces (根、三元组和余根)
来自@alg:rtsp-weights的权重空间，对应一个半单$L \subseteq \mathfrak{gl}_n$及其一个由对角矩阵构成的最大环面子代数$H$。对于每一个根$\alpha$，给出一个三元组$e, f, h_\alpha$。

1. 省略质量 $0$。每一个其他质量 $\alpha$ 是一个根。
2. 取$L_\alpha$和$f$的$L_{-\alpha}$的单个基向量$e$。若其中一个空间不是一条直线，则报告输入错误。
3. 计算 $c = [e, f] = ef - fe$ 和由 $[c, e] = \alpha(c)e$ 得到的数 $\alpha(c)$。
4. 返回 $e$、$f$ 和 $h_\alpha = \tfrac{2}{\alpha(c)}\,c$。
:::

第3步，将$c = \kappa(e, f)t_\alpha$与$\kappa(e, f) \neq 0$配对，因为这两条线是成对的。所以得到$\alpha(c) \neq 0$，而$h_\alpha$是具有$\alpha(h_\alpha) = 2$的直线上的元素。列表保持了$h_\alpha$的对角线。

```go file=examples/A9/roots/roots.go region=roots
for _, s := range spaces {
    if s.Weight.isZero() {
        continue
    }
    t := spaces[s.Weight.Neg().key()]
    if t == nil || len(s.Basis) != 1 || len(t.Basis) != 1 {
        return nil, fmt.Errorf("roots: the weight %v has no line, or its negative has none", s.Weight)
    }
    e, f := s.Basis[0], t.Basis[0]
    c := algebras.Bracket(e, f)
    two := new(big.Rat).Quo(big.NewRat(2, 1), value(c, e)) // value(c, e) is alpha(c)
    h := make([]*big.Rat, len(c))
    for i := range c {
        h[i] = new(big.Rat).Mul(two, c[i][i])
    }
    out = append(out, Root{Weight: s.Weight, E: e, F: f, Coroot: h})
}
```

::: example ex:rtsp-root-so3 ($\mathfrak{so}_3$的余根)
在@ex:rtsp-so3-weights中取$e = E_{13} - E_{32}$和$f = E_{23} - E_{31}$。然后取$ef = -E_{11} - E_{33}$和$fe = -E_{22} - E_{33}$，所以得到$c = [e, f] = E_{22} - E_{11}$。由$a = E_{11} - E_{22}$和$\alpha(a) = 1$可得$\alpha(c) = -1$和$h_\alpha = -2c = 2a = \operatorname{diag}(2, -2, 0)$。这个三元组是$e, -2f, h_\alpha$。$h_\alpha$在$\mathbb{C}^3$上的特征值是$2, 0, -2$，因此$\mathbb{C}^3$是该副本的模$V(2)$。
:::

::: check chk:rtsp-sl2
1. 设$\alpha \in \Phi$和$e_\alpha \in L_\alpha$，$e_\alpha \neq 0$。可以$f_\alpha$在@thm:rtsp-sl2-of-root中以两种方式选择吗？
2. 用$\kappa(t_\alpha, t_\alpha)$表示$\kappa(h_\alpha, h_\alpha)$，并验证结果对$\mathfrak{sl}_3$成立。
3. 一个半单$L$具有$\dim H = 1$。证明$\dim L = 3$。
:::
