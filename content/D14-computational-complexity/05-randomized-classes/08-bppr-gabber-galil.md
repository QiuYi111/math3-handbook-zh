---
title: 显式族
---

算法需要一个能够计算邻点的图。G. A. Margulis 于1973年给出了第一个显式族@margulis1973。O. Gabber 和 Z. Galil 给出了这类具有显式常数的图@gabbergalil1981。

::: definition def:bppr-gabber-galil (Gabber-Galil 图) {lean="none: Mathlib has no explicit family of expanders"}
设$n \geq 1$。**Gabber-Galil 图**$G_n$的顶点是模$n$的$n^2$个整数对$(x, y)$。$(x, y)$处的八条边指向
$$ (x \pm 2y, \, y), \quad (x \pm (2y + 1), \, y), \quad (x, \, y \pm 2x), \quad (x, \, y \pm (2x + 1)) , $$
都模$n$。它的邻接矩阵在位置$(z, w)$处是：八個映射中把$z$送到$w$的映射个数。
:::

这八张图构成四对互逆的映射：对于固定的$y$，有$x \mapsto x + 2y$与$x \mapsto x - 2y$成对，依此类推。因此矩阵是对称的，并且$G_n$在@sec:bppr-walks的意义下是$8$-正则的。邻点可能重合，一张图也可能有不动点，不动点会形成自环。例如，所有带有$2y$和$2x$的四张图都固定顶点$(0, 0)$。要找邻点，机器会把小于$n$的数相加后再乘以二（@fig:bppr-gabber-galil）。

::: figure fig:bppr-gabber-galil {fig=d14-bppr-gabber-galil width=0.6}
图$G_{13}$中顶点$(4, 2)$的八个邻点。正方形的对边粘合在一起。其中四个邻点与该顶点在同一行，另外四个在同一列。
:::

::: theorem thm:bppr-gabber-galil (加伯–加尔（Gabber-Galil），神保–丸冈（Jimbo-Maruoka）) {lean="none: Mathlib has no explicit family of expanders"}
对每个$n \geq 1$，$\lambda(G_n) \leq 5 \sqrt 2 = 7.071\ldots < 8$。
:::

所以，图族$G_n$是一个扩张图族，其谱扩张至多为$\frac{5 \sqrt 2}{8} < 0.884$。结合@cor:bppr-expander-every-size与$d = 8$可知，对每个顶点数$N$，都存在一个$32$-正则图，且满足$\lambda \leq 24 + 5 \sqrt 2 < 31.08$。

证明分为两步，沿用 S. Jimbo 和 A. Maruoka [@jimboamaruoka1987] 的思路。第一步，通过一个变换把边化为频率对上的简单映射。第二步，用一个带权重的不等式说明：这些映射不能把函数的质量留在原处。

## 变换

设$g$是顶点上的实值函数，且$\sum_z g(z) = 0$。令$\omega = e^{2 \pi i / n}$，并
$$ \hat g(a, b) = \sum_{x, y} g(x, y) \, \omega^{ax + by} \qquad (a, b \text{ modulo } n) . $$
对趋于无穷的$(a, b)$求和，若$(x, y) = (x', y')$，$\omega^{a(x - x') + b(y - y')}$之和为$n^2$，否则为$0$。因此，对两个函数$g$和$h$
$$ \sum_{x, y} g(x, y) \, h(x, y) = \frac{1}{n^2} \sum_{a, b} \hat g(a, b) \, \overline{\hat h(a, b)} , \qquad \sum_{x, y} g(x, y)^2 = \frac{1}{n^2} \sum_{a, b} |\hat g(a, b)|^2 . $$ {#eq:bppr-parseval}

::: lemma lem:bppr-transform (变换后的边) {lean="none: part of a proof that is not in Mathlib"}
设 $F = |\hat g|$，并设 $A$为 $G_n$的邻接矩阵。则 $F(0, 0) = 0$和
$$ |\langle A g, g \rangle| \leq \frac{2}{n^2} \sum_{a, b} F(a, b) \Bigl( 2 \Bigl| \cos \frac{\pi a}{n} \Bigr| \, F(a, b - 2a) + 2 \Bigl| \cos \frac{\pi b}{n} \Bigr| \, F(a - 2b, b) \Bigr) . $$
:::

::: proof
$\hat g(0, 0)$是$g$之和，即$0$。一个映射与其逆映射给出相同的和$\sum_z g(z) g(\varphi(z))$。所以
$$ \langle A g, g \rangle = 2 \sum_{x, y} g(x, y) \, h(x, y) , $$
其中$h(x, y) = g(x + 2y, y) + g(x + 2y + 1, y) + g(x, y + 2x) + g(x, y + 2x + 1)$。

在第一项的变换中令$x' = x + 2y$。则$ax + by = ax' + (b - 2a) y$，其变换为$\hat g(a, b - 2a)$。令$x' = x + 2y + 1$，第二项的变换为$\omega^{-a} \hat g(a, b - 2a)$。两者合起来得到$(1 + \omega^{-a}) \, \hat g(a, b - 2a)$，且$|1 + \omega^{-a}| = 2 \bigl| \cos \frac{\pi a}{n} \bigr|$。同样地，最后两项给出$(1 + \omega^{-b}) \, \hat g(a - 2b, b)$。现在对$g$和$h$使用@eq:bppr-parseval，并取绝对值。
:::

因此，一条边现在连接$(a, b)$与$(a, b - 2a)$或$(a - 2b, b)$。点$(0, 0)$在这些映射下不变，但那里$F$等于$0$。映射$z \mapsto (a, b \pm 2a)$和$z \mapsto (a \pm 2b, b)$都是双射，所以它们把其他点映到其他点。

## 权重

对模$n$的剩余$a$，设$|a|$为$a$到最近的$n$的倍数的距离，因此$0 \leq |a| \leq \frac n2$。对$z = (a, b)$和$z' = (a', b')$，若$|a'| \leq |a|$且$|b'| \leq |b|$，并且两者不全是等式，就说$z'$比$z$小，$z$比$z'$大。在上述映射中，只有一个坐标改变。所以$z'$比$z$小，或比它大，或两个坐标的距离相同；在最后一种情况下，两点等高。

点$(a, b)$若满足$|a| + |b| < \frac n2$称为在内部，否则称为在外部。若$z$在内部且$z'$更小，则$z'$也在内部。

我们给每一对点赋权$\gamma(z, z')$，条件是一点比另一点小，或两点等高。设$z'$比$z$小。

| | $\gamma(z, z')$ | $\gamma(z', z)$ |
|---|---|---|
| 两者都在内部 | $\sqrt 2$ | $\frac{1}{\sqrt 2}$ |
| $z'$内部，$z$外部 | $\frac54$ | $\frac45$ |
| 两者都在外部 | $1$ | $1$ |

对应等高的点，权重为$1$。在所有情形下都有$\gamma(z, z') \, \gamma(z', z) = 1$。对实数$F, F' \geq 0$和$\gamma > 0$，有$2 F F' \leq \gamma F^2 + \frac1\gamma F'^2$。所以
$$ 2 F(z) F(z') \leq \gamma(z, z') F(z)^2 + \gamma(z', z) F(z')^2 . $$ {#eq:bppr-weights}

::: lemma lem:bppr-bracket (带权重的不等式) {lean="none: part of a proof that is not in Mathlib"}
对于$z = (a, b) \neq (0, 0)$设$z_1^\pm = (a, b \pm 2a)$和$z_2^\pm = (a \pm 2b, b)$。则
$$ K(z) = \Bigl| \cos \frac{\pi a}{n} \Bigr| \bigl( \gamma(z, z_1^+) + \gamma(z, z_1^-) \bigr) + \Bigl| \cos \frac{\pi b}{n} \Bigr| \bigl( \gamma(z, z_2^+) + \gamma(z, z_2^-) \bigr) \leq \frac{5}{\sqrt 2} . $$
:::

首先我们来看该定理是如何推出的。

::: proof (由@thm:bppr-gabber-galil可得)
在@lem:bppr-transform中对$z = (a, b)$和$z' = z_1^-$或$z_2^-$使用@eq:bppr-weights。在含$F(z')^2$的项中，把$z'$当作新变量。若$z' = z_1^-$，则对$z' = (a, b')$有$z = (a, b' + 2a)$，且因子$\cos \frac{\pi a}{n}$不变。所以这些项给出权重$\gamma(z, z_1^+)$，同样地给出$\gamma(z, z_2^+)$。由于$F(0, 0) = 0$，
$$ |\langle A g, g \rangle| \leq \frac{2}{n^2} \sum_{z \neq 0} K(z) F(z)^2 \leq \frac{2}{n^2} \cdot \frac{5}{\sqrt 2} \sum_z F(z)^2 = 5 \sqrt 2 \sum_{x, y} g(x, y)^2 . $$
最后一步用@eq:bppr-parseval。若$g$是对应于除第一个以外某个特征值$\mu$的特征向量，且与常函数正交，则左边为$|\mu| \sum g^2$。因此$|\mu| \leq 5 \sqrt 2$。当$n = 1$时，没有其他特征值。
:::

还需证明这个引理。思路是：离$0$较远时余弦很小；靠近$0$时，四个邻点中至多有一个比该点小。

::: proof (由@lem:bppr-bracket可得)
令$\alpha = \frac{\pi |a|}{n}$，$\beta = \frac{\pi |b|}{n}$。二者都在$[0, \frac \pi 2]$中，$K(z)$中的两个因式是$\cos \alpha$和$\cos \beta$。

*外部点。* 此时$\alpha + \beta \geq \frac \pi 2$。较大或等高的邻点权重为$1$。较小的邻点权重为$\frac54$或$1$。所以
$$ K(z) \leq \tfrac52 (\cos \alpha + \cos \beta) = 5 \cos \tfrac{\alpha + \beta}{2} \cos \tfrac{\alpha - \beta}{2} \leq 5 \cos \tfrac \pi 4 = \tfrac{5}{\sqrt 2} . $$

*内部点。* 此时$|a| + |b| < \frac n2$。定义对两个坐标对称，所以不妨设$|a| \leq |b|$。则$b \neq 0$。较小的邻点权重为$\sqrt 2$，等高的为$1$，较大的若在内部为$\frac{1}{\sqrt 2}$，若在外部为$\frac45$。

*哪些邻点更小？* $z_1^\pm$中新的第二坐标，不计符号，是$|b| + 2|a|$和$|b| - 2|a|$。设$a \neq 0$。

- 若$|b| + 2|a| \leq \frac n2$，这就是它的距离，且大于$|b|$。若它大于$\frac n2$，则距离为$n - |b| - 2|a| > |b|$，因为$2|a| + 2|b| < n$。所以这个邻点较大。
- $|b| - 2|a|$的距离是$\bigl| |b| - 2|a| \bigr|$。如果$|a| < |b|$，则小于$|b|$；如果$|a| = |b|$，则等于$|b|$。因此这个邻居更小或相等。

$z_2^\pm$中的新第一坐标，符号方面，是$2|b| + |a|$和$2|b| - |a|$。

- 第一个给出较大的邻点，和前面的论证一样，只是$a$和$b$互换角色；这里只需要$b \neq 0$。
- 若$2|b| - |a| \leq \frac n2$，这就是第二个的距离。$|a| < |b|$时它大于$|a|$，$|a| = |b|$时等于$|a|$。若$2|b| - |a| > \frac n2$，距离为$n - 2|b| + |a| > |a|$。所以$|a| < |b|$时该邻点较大。对$|a| = |b|$，它等高，因为此时$2|b| - |a| = |b| < \frac n2$。

*较大的邻点何时在外部？* 若$(a, |b| + 2|a|)$在外部，则$3|a| + |b| \geq \frac n2$。这在模$n$约化之前就成立，在$|b| + 2|a| > \frac n2$时也成立。同样，对其余邻点有：若$2|b| + |a|$给出外部点，则$|a| + 3|b| \geq \frac n2$；若$2|b| - |a|$给出外部点，则$3|b| - |a| \geq \frac n2$。用角度表示，即把$\frac \pi 2$看作$90^\circ$：
$$ 3\alpha + \beta \geq 90^\circ , \qquad \alpha + 3\beta \geq 90^\circ , \qquad 3\beta - \alpha \geq 90^\circ . $$ {#eq:bppr-outside}

*情形$a = 0$。* 邻点$z_1^\pm$就是$z$本身，权重为$1$。点$z_2^\pm = (\pm 2b, b)$的距离相同。若它们在内部，则$K(z) \leq 2 + \sqrt 2 \cos \beta < 3.42$。若它们在外部，则$\beta \geq 30^\circ$和$K(z) \leq 2 + \frac85 \cos 30^\circ < 3.39$。

*情形$0 < |a| = |b|$。* 两个邻点等高，另两个较大，且距离不计次序相同。若它们在内部，则$K(z) \leq (2 + \sqrt 2) \cos \alpha < 3.42$。若它们在外部，则$4 \alpha \geq 90^\circ$和$K(z) \leq \frac{18}{5} \cos 22.5^\circ < 3.33$。

*情形$0 < |a| < |b|$。* 一个邻点较小。设$w_1$是$z_1^\pm$中另一个的权重，设$w_2, w_3$是$2|b| - |a|$和$2|b| + |a|$的权重。则
$$ K(z) = \cos \alpha \, (\sqrt 2 + w_1) + \cos \beta \, (w_2 + w_3) , \qquad w_1, w_2, w_3 \in \bigl\{ \tfrac{1}{\sqrt 2}, \tfrac45 \bigr\} . $$

1. 若三者都为$\frac{1}{\sqrt 2}$，则$K(z) \leq \frac{3}{\sqrt 2} + \frac{2}{\sqrt 2} = \frac{5}{\sqrt 2}$。
2. 设$w_1 = \frac{1}{\sqrt 2}$，$w_2 = \frac45$。由@eq:bppr-outside得$3 \beta \geq 90^\circ + \alpha$，所以$\beta \geq 30^\circ$，且$K(z) \leq \frac{3}{\sqrt 2} + \frac85 \cos 30^\circ < 3.508$。
3. 设$w_1 = w_2 = \frac{1}{\sqrt 2}$，$w_3 = \frac45$。则$\alpha + 3 \beta \geq 90^\circ$。因$\alpha < \beta$，所以$\beta > 22.5^\circ$，且$K(z) \leq \frac{3}{\sqrt 2} + \bigl( \frac45 + \frac{1}{\sqrt 2} \bigr) \cos 22.5^\circ < 3.515$。
4. 设 $w_1 = \frac45$。则 $3 \alpha + \beta \geq 90^\circ$，且 $K(z) \leq \bigl( \sqrt 2 + \frac45 \bigr) \cos \alpha + \frac85 \cos \beta$。若 $\alpha \geq 22.5^\circ$，则也 $\beta \geq 22.5^\circ$，且 $K(z) \leq \bigl( \sqrt 2 + \frac{12}{5} \bigr) \cos 22.5^\circ < 3.525$。若 $\alpha < 22.5^\circ$，则 $\beta \geq 90^\circ - 3\alpha$，且
$$ K(z) \leq \bigl( \sqrt 2 + \tfrac45 \bigr) \cos \alpha + \tfrac85 \sin 3\alpha . $$
右边的导数为$- \bigl( \sqrt 2 + \frac45 \bigr) \sin \alpha + \frac{24}{5} \cos 3 \alpha$。它在$[0^\circ, 22.5^\circ]$上递减，在$22.5^\circ$处仍大于$0.9$。所以右边在$22.5^\circ$处取得最大值，且该值小于$3.525$。

所有这些数都小于$\frac{5}{\sqrt 2} = 3.5355\ldots$。
:::

## 实际值

对较小的$n$，这个界并不紧。程序把和为$0$的随机向量反复与矩阵相乘。具有最大$|\mu|$的特征向量分量会胜出。表格和@fig:bppr-eigenvalues给出了结果。

```go file=examples/D14/random/random.go region=eigenvalue
// OtherEigenvalue is the largest absolute value of an eigenvalue of the Gabber-Galil
// graph other than the first. It multiplies a vector with the sum 0 by the matrix.
func OtherEigenvalue(n, steps int, rng *rand.Rand) float64 {
    f, length := make([]float64, n*n), 0.0
    for i := range f {
        f[i] = rng.Float64()
    }
    for range steps {
        mean := 0.0
        for _, x := range f {
            mean += x / float64(n*n)
        }
        norm := 0.0
        for i := range f {
            f[i] -= mean
            norm += f[i] * f[i]
        }
        g := make([]float64, n*n)
        for i := range g {
            for _, w := range Neighbours(i/n, i%n, n) {
                g[i] += f[w[0]*n+w[1]] / math.Sqrt(norm)
            }
        }
        length = 0
        for _, x := range g {
            length += x * x
        }
        f = g
    }
    return math.Sqrt(length)
}
```

| $n$ | $2$ | $3$ | $5$ | $10$ | $20$ | $40$ |
|---|---|---|---|---|---|---|
| $\lambda(G_n)$ | $4$ | $4.606$ | $5.325$ | $5.894$ | $6.145$ | $6.356$ |

::: figure fig:bppr-eigenvalues {fig=d14-bppr-eigenvalues width=0.9}
$\lambda(G_n)$的数值为$n = 2, \dots, 40$。上方的线是度数$8$，虚线是定理的界限$5 \sqrt 2$，点线是$2 \sqrt 7$，是大$8$-正则图的下界。
:::

数值随$n$缓慢增长。对于固定的度数，它们无法接近$0$：当顶点数增加时，$\lambda(G) \geq 2 \sqrt{d - 1} \, (1 - o(1))$（@exr:bppr-lower-bound），这是$d = 8$。对于不超过$5.29$的每个特征值$\mu$（除$\pm d$外），满足$|\mu| \leq 2 \sqrt{d - 1}$的图称为拉马努金图。A. Lubotzky、R. Phillips 和 P. Sarnak 为某些度数构建了这样的图族 [@lubotzky1988]。

::: check chk:bppr-gabber-galil
1. $(1, 1)$在$G_3$中的八个邻点是哪些？
2. 证明中在哪里使用了$g$的和等于$0$？
3. 设$0 < |a| < |b|$和$|a| + |b| < \frac n2$。对于这些点中的哪一个，$K(z)$接近$\frac{5}{\sqrt 2}$？
:::
