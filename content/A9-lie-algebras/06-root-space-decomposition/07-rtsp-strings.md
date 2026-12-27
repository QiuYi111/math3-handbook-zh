---
title: 根弦
---

上一个证明使用了某一个根的倍数 $\alpha$。现在我们取另一个根 $\beta$，并以 $\alpha$ 为步长逐步前进。

## 穿过根的弦

::: definition def:rtsp-string (根弦)
设 $\alpha, \beta \in \Phi$ 与 $\beta \neq \pm\alpha$。$\beta$ 沿 $\alpha$ 的**根弦**是形式为 $\beta + i\alpha$ 且满足 $i \in \mathbb{Z}$ 的根的集合。
:::

::: lean def:rtsp-string
:::

由 @thm:rtsp-dim-one 可知，没有 $\beta + i\alpha$ 是 $0$，因为 $\beta$ 不是 $\alpha$ 的倍数。

::: proposition prop:rtsp-string (字符串没有间隙)
设 $\alpha, \beta \in \Phi$ 与 $\beta \neq \pm\alpha$。

1. 存在整数$r, q \geq 0$，使得$\beta + i\alpha$恰好是$-r \leq i \leq q$的根。
2. $\beta(h_\alpha) = r - q$。特别地，$\beta(h_\alpha)$是整数。
3. 当 $\alpha + \beta$ 是根时，$[L_\alpha, L_\beta] = L_{\alpha + \beta}$。
:::

::: proof
设$K$为空间$L_{\beta + i\alpha}$与$i \in \mathbb{Z}$的和。由@prop:rtsp-additive知，它是$S_\alpha$在$\operatorname{ad}$下的模。在$L_{\beta + i\alpha}$上，元素$h_\alpha$的作用为$(\beta + i\alpha)(h_\alpha) = \beta(h_\alpha) + 2i$。函数$\beta + i\alpha$均不是$0$。因此每个非零的直和项都是根空间，其维数为$1$（@thm:rtsp-dim-one）。因此，$h_\alpha$在$K$上的特征值的重数为$1$。这些特征值具有相同的奇偶性。所以$0$和$1$中至多有一个是特征值。由@cor:sltw-count可知，$0$与$1$的重数之和等于$K$的不可约直和项的个数，因此该个数至多为$1$。由于$K \neq 0$，$K$是不可约的，且$K \cong V(m)$对某个$m \geq 0$成立。

1. $h_\alpha$在$V(m)$上的特征值都是$m, m - 2, \dots, -m$。因此，使得$\beta + i\alpha$为根的$i$构成一个没有间隙的区间$-r \leq i \leq q$。它包含$i = 0$，所以$r, q \geq 0$。

2. 最大的特征值是 $\beta(h_\alpha) + 2q = m$，最小的是 $\beta(h_\alpha) - 2r = -m$。两个方程的和是 $2\beta(h_\alpha) + 2q - 2r = 0$。

3. 取 $h$ 在 $V(m)$ 上除 $m$ 外的一个特征值。由 @eq:sltw-action 知，元素 $e$ 将其特征空间映射到下一个较大特征值的特征空间，因为该处的因子不是 $0$。若 $\alpha + \beta$ 是一个根，则 $L_\beta$ 的特征值不是最大的。因此，$\operatorname{ad} e_\alpha$ 将 $L_\beta$ 映射到 $L_{\alpha + \beta}$。
:::

::: lean prop:rtsp-string
:::

字符串中的根的数量是 $r + q + 1 = m + 1$。对于 $\mathfrak{sl}_3$，带有 $\alpha = \varepsilon_1 - \varepsilon_2$ 和 $\beta = \varepsilon_2 - \varepsilon_3$，字符串是 $\beta, \alpha + \beta$。因此 $r = 0$、$q = 1$ 和 $\beta(h_\alpha) = -1$，这是 $h_2 - h_3$ 在 $\operatorname{diag}(1, -1, 0)$ 处的值。

@fig:rtsp-string展示了一条较长的弦。它出现在一个维数为$14$的李代数中，称为$G_2$。在其根图中，存在两个根$\alpha_1$和$\alpha_2$，使得沿$\alpha_1$方向的$\alpha_2$弦包含四个根。

::: figure fig:rtsp-string {fig=a9-rtsp-string width=0.85}
$\alpha_2$沿$\alpha_1$在$G_2$中的弦，作为模块$V(3)$。每个根下方标有其在$h_{\alpha_1}$处的值。上方箭头是$\operatorname{ad} e_{\alpha_1}$，下方箭头是$\operatorname{ad} f_{\alpha_1}$。
:::

::: corollary cor:rtsp-reflection-closed (整数与对称根)
设 $\alpha, \beta \in \Phi$。则 $\beta(h_\alpha) \in \mathbb{Z}$，且 $\beta - \beta(h_\alpha)\alpha \in \Phi$。
:::

::: proof
对于$\beta = \pm\alpha$，该数是$\pm2$，且$\beta - \beta(h_\alpha)\alpha = -\beta$是根。对于$\beta \neq \pm\alpha$，该数是$r - q$，且$\beta - (r - q)\alpha$在字符串中，因为$-r \leq q - r \leq q$。
:::

::: lean cor:rtsp-reflection-closed
:::

在字符串中，根$\beta + i\alpha$变为$\beta + (q - r - i)\alpha$。因此，映射$\gamma \mapsto \gamma - \gamma(h_\alpha)\alpha$将每个字符串反转。在$V(m)$中，这表现为特征值$k$与$-k$之间的对称性。

## 根在$G_2$中的字符串

$G_2$的根是$12$函数$\pm\alpha_1$、$\pm\alpha_2$、$\pm(\alpha_1 + \alpha_2)$、$\pm(2\alpha_1 + \alpha_2)$、$\pm(3\alpha_1 + \alpha_2)$、$\pm(3\alpha_1 + 2\alpha_2)$。第九章构建了代数。在这里，我们将该列表作为计算的数据，本节的程序会生成这些字符串。沿着$\alpha_1$的字符串是@fig:rtsp-g2-strings的行。它们的长度是$1, 4, 4, 1$，加上两个根$\pm\alpha_1$，总共得到$10 + 2 = 12$。

::: figure fig:rtsp-g2-strings {fig=a9-rtsp-g2-strings width=0.7}
$12$个$G_2$在平行于$\alpha_1$的行中。有四行沿$\alpha_1$排列，每行有$1, 4, 4, 1$个根。中间一行包含$-\alpha_1, 0, \alpha_1$个根。它不是根弦，因为$0$不是根。
:::

中间这一行说明了定义中条件$\beta \neq \pm\alpha$的原因。它的模是$H \oplus L_\alpha \oplus L_{-\alpha}$，其中权重$0$的重数为$\dim H$。这个模是上一节的研究对象。

::: algorithm alg:rtsp-strings (根弦)
输入：一个有限的根集合 $\Phi$，以及包含 $\beta \neq \pm\alpha$ 的 $\alpha, \beta \in \Phi$。输出：$r$ 和 $q$。

1. 放入 $r = 0$。当 $\beta - (r + 1)\alpha \in \Phi$时，将 $r$增加 $1$。
2. 放入 $q = 0$。当 $\beta + (q + 1)\alpha \in \Phi$时，将 $q$增加 $1$。
3. 退还 $r$ 和 $q$。
:::

循环因为$\Phi$是有限的而终止，并且由于字符串没有断点，因此找到了整个字符串。输出直接给出$\beta(h_\alpha) = r - q$，无需矩阵。在清单中，`phi`是根的集合，而`plus(alpha, s)`加上了$s\alpha$。

```go file=examples/A9/roots/roots.go region=string
for phi[beta.plus(alpha, -(r+1)).key()] {
    r++
}
for phi[beta.plus(alpha, q+1).key()] {
    q++
}
return r, q
```

::: example ex:rtsp-string-matrix (由字符串得到整数)
在$\mathfrak{sl}_4$中令$\alpha = \varepsilon_2 - \varepsilon_3$。对于$\beta = \varepsilon_1 - \varepsilon_2$，函数$\beta + \alpha = \varepsilon_1 - \varepsilon_3$是一个根，而$\beta + 2\alpha$和$\beta - \alpha$不是。因此$r = 0$、$q = 1$和$\beta(h_\alpha) = -1$。对于$\beta = \varepsilon_1 - \varepsilon_4$，$\beta + \alpha$和$\beta - \alpha$都不是根，所以$\beta(h_\alpha) = 0$。两者都与$h_\alpha = \operatorname{diag}(0, 1, -1, 0)$一致。
:::

::: check chk:rtsp-strings
1. 一根“弦”上的数是$r = 2$和$q = 1$。它是哪个模$V(m)$？它的根在$h_\alpha$处的值是多少？
2. 设 $\alpha, \beta \in \Phi$，并代入 $\beta \neq \pm\alpha$ 和 $\beta(h_\alpha) < 0$。证明 $\alpha + \beta$ 是一个根。
3. 在$G_2$中，从根的列表中找出沿$\alpha_2$的$\alpha_1$的字符串，以及整数$\alpha_1(h_{\alpha_2})$。
:::
