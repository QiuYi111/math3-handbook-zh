---
title: 闵可夫斯基界
---

## 每个理想中的小元素

对于次数为$n$、签名为$(r_1, r_2)$的数域$K$，设
$$ M_K = \Bigl( \frac4\pi \Bigr)^{r_2}\frac{n!}{n^n}\sqrt{\lvert d_K \rvert} . $$ {#eq:geon-mk}
这个数是$K$的**闵可夫斯基界**。它仅依赖于$n$、$r_2$和$d_K$。

::: theorem thm:geon-small-element (每个理想中的小元素)
$\mathcal{O}_K$的每个非零理想$\mathfrak{a}$都含有元素$\alpha \neq 0$，并且
$$ \lvert\operatorname{N}(\alpha)\rvert \leq M_K \operatorname{N}\mathfrak{a} . $$
:::

::: proof
选择$t > 0$，使@eq:geon-body的区域$B_{r_1,r_2}(t)$的体积恰为$2^n\operatorname{covol}(j_K(\mathfrak{a}))$。由@lem:geon-volume和@thm:geon-covolume，这意味着
$$ 2^{r_1}\Bigl( \frac\pi2 \Bigr)^{r_2}\frac{t^n}{n!} = 2^{n-r_2}\sqrt{\lvert d_K \rvert} \cdot \operatorname{N}\mathfrak{a} . $$
由于$n - r_1 = 2r_2$，$2$的幂合并为$4^{r_2}$，且
$$ t^n = n!\,\Bigl( \frac4\pi \Bigr)^{r_2}\sqrt{\lvert d_K \rvert} \cdot \operatorname{N}\mathfrak{a} . $$
该区域是紧的、凸的且对称的。由@cor:geon-compact，它包含$j_K(\alpha)$，其中$\alpha \neq 0$在$\mathfrak{a}$中。由@eq:geon-norm及@lem:geon-volume的第2部分，得$\lvert\operatorname{N}(\alpha)\rvert \leq (t/n)^n = t^n/n^n$，而这就是$M_K\operatorname{N}\mathfrak{a}$。
:::

::: lean thm:geon-small-element
:::

商$\lvert\operatorname{N}(\alpha)\rvert/\operatorname{N}\mathfrak{a}$是正整数。因此定理说明，对$K$的所有理想，这个整数可以统一地做到至多$\lfloor M_K \rfloor$。这正是第六章为类群所需的内容。

::: algorithm alg:geon-bound (闵可夫斯基界)
输入：次数$n$、数$r_2$和判别式$d_K$。输出：浮点数$M_K$。

```go file=examples/T2/lattice/lattice.go region=bound
// Bound returns the constant M_K of a number field of degree n with r2 pairs
// of complex embeddings and the discriminant d.
func Bound(n, r2 int, d int64) float64 {
    m := math.Sqrt(math.Abs(float64(d)))
    for i := 1; i <= n; i++ {
        m *= float64(i) / float64(n) // together n!/n^n
    }
    for range r2 {
        m *= 4 / math.Pi
    }
    return m
}
```
:::

::: lean alg:geon-bound
:::

| $K$ | $n$ | $r_2$ | $d_K$ | $M_K$ |
| --- | --- | --- | --- | --- |
| $\mathbb{Q}(\sqrt{-5})$ | $2$ | $1$ | $-20$ | $2.847$ |
| $\mathbb{Q}(\sqrt{-23})$ | $2$ | $1$ | $-23$ | $3.053$ |
| $\mathbb{Q}(\sqrt{10})$ | $2$ | $0$ | $40$ | $3.162$ |
| $\mathbb{Q}(\sqrt[3]2)$ | $3$ | $1$ | $-108$ | $2.940$ |

对$\mathbb{Q}(\sqrt{-5})$，这就是由圆盘得到的界@eq:geon-opening-bound。对二次域，$M_K$是$\frac2\pi\sqrt{\lvert d_K \rvert}$或$\frac12\sqrt{d_K}$（@fig:geon-bound）。实域的常数更好。

::: figure fig:geon-bound {fig=t2-geon-bound width=0.85}
满足$\lvert d_K \rvert \leq 200$的二次域的闵可夫斯基界，每个域一个点。上曲线是虚域的$\frac2\pi\sqrt{\lvert d \rvert}$，下曲线是实域的$\frac12\sqrt d$。在直线$M_K = 2$以下，每个非零理想都含有一个满足$\lvert\operatorname{N}(\alpha)\rvert = \operatorname{N}\mathfrak{a}$的元素，所以每个理想都是主理想。
:::

::: example ex:geon-two-ideals (两个理想)
1. 设$K = \mathbb{Q}(\sqrt{-23})$，$\omega = \frac12(1 + \sqrt{-23})$，于是$\operatorname{N}(x + y\omega) = x^2 + xy + 6y^2$。由定理，每个理想含有$\alpha$，满足$\operatorname{N}(\alpha) = k\operatorname{N}\mathfrak{a}$和$1 \leq k \leq 3$。理想$(2, \omega)$的范数为$2$。没有元素的范数为$2$，因为$y \neq 0$给出至少为$\frac{23}{4}$的范数。所以$k = 1$不可能，而范数为$4$的元素$2$给出$k = 2$。
2. 设$K = \mathbb{Q}(\sqrt{10})$。理想$\mathfrak{a} = (3, 1 + \sqrt{10})$的范数为$3$，又对某个$\alpha$有$\lvert\operatorname{N}(\alpha)\rvert = k\operatorname{N}\mathfrak{a}$，且$k \leq 3$。方程$a^2 - 10b^2 = \pm3$无解，因为$\pm3$不是模$10$的平方。元素$4 + \sqrt{10} = 3 + (1 + \sqrt{10})$属于$\mathfrak{a}$，其范数为$6$，所以$k = 2$是可能的，且是最小的。这个元素是$7.16\ldots$，其共轭是$0.83\ldots$。所以它在平面中不靠近$0$，但其范数很小。
:::

## 在虚二次情形下的最短元素

定理说明$\alpha$存在。在虚二次域中，一种几乎就是欧几里得算法的方法能找到最好的一个。范数是$\lvert\alpha\rvert^2$，所以我们寻找平面格的最短向量。对平面中的向量$v, w$，$\operatorname{Re}(v\bar w)$是它们的内积。

::: lemma lem:geon-reduced (平面格的一个约化基)
设$v, w$是$\mathbb{C} = \mathbb{R}^2$中格$\Lambda$的一个基，满足$\lvert v \rvert \leq \lvert w \rvert$和$2\lvert\operatorname{Re}(v\bar w)\rvert \leq \lvert v \rvert^2$。则$\Lambda$的任一非零向量都不比$v$短。
:::

::: proof
设$a, b$为整数，不同时为$0$。则
$$ \lvert av + bw \rvert^2 = a^2\lvert v \rvert^2 + 2ab\operatorname{Re}(v\bar w) + b^2\lvert w \rvert^2 \geq (a^2 - \lvert ab \rvert + b^2)\lvert v \rvert^2 , $$
且$a^2 - \lvert ab \rvert + b^2$是正整数，因为它至少为$\frac12(a^2 + b^2) > 0$。
:::

::: lean lem:geon-reduced
:::

::: algorithm alg:geon-short (理想的一个最短元素) {lean="none: the input is the Hermite normal form of an ideal, which Mathlib does not have"}
输入：虚二次域整数环的一个非零理想$\mathfrak{a}$，用赫尔米特标准形表示。输出：$\mathfrak{a}$的一个约化基$v, w$，使$v$是范数最小的元素。

```go file=examples/T2/lattice/lattice.go region=short
// Short returns a reduced basis v, w of the ideal a in the ring Z[w] of an
// imaginary quadratic field. The first vector v is a shortest nonzero element
// of a, so N(v) is the smallest norm.
func Short(r ideals.Ring, a ideals.Ideal) (v, w ideals.Elem) {
    v = ideals.Elem{a[0][0], a[0][1]}
    w = ideals.Elem{a[1][0], a[1][1]}
    for {
        if Pairing(r, w, w) < Pairing(r, v, v) {
            v, w = w, v
        }
        q := nearest(Pairing(r, v, w), Pairing(r, v, v))
        if q == 0 {
            return v, w
        }
        w = ideals.Elem{w[0] - q*v[0], w[1] - q*v[1]}
    }
}
```
:::

每一步都用 $w - qv$ 替代 $w$。其中 $q$ 是最接近 $\operatorname{Re}(v\bar w)/\lvert v \rvert^2$ 的整数。因此 $v, w$ 始终是基。当 $q = 0$ 时，引理的两个条件都成立。程序会结束，因为 $\operatorname{N}(v) + \operatorname{N}(w)$ 是正整数，而且每一步都会变小，只有一个例外。如果商恰好是 $\frac12$，那么 $\operatorname{N}(w)$ 不变，下一个商是 $-\frac12$，程序就在那里停止。

::: example ex:geon-short (范数为$103$的理想。)
设 $\omega = \sqrt{-5}$ 和 $\mathfrak{a} = (103, 43 + \omega)$，其中 $43^2 + 5 = 18 \cdot 103$。两个基元素中较长的是 $103$。减去两倍的 $43 + \omega$，得到范数为 $309$ 的 $17 - 2\omega$。再从 $43 + \omega$ 中减去两倍的它，得到范数为 $206$ 的 $9 + 5\omega$。于是 $v = 9 + 5\omega$ 和 $17 - 2\omega$ 的内积是 $153 - 50 = 103 = \frac12\operatorname{N}(v)$，所以该基是约化的。$\mathfrak{a}$ 中的最小范数是 $206 = 2 \cdot 103$，且 $\mathfrak{a}$ 不是主理想。
:::

该软件包的测试将程序与穷举搜索进行比较。测试检查@thm:geon-small-element，范围包括域$\mathbb{Q}(\sqrt d)$中范数不超过$200$的所有理想，其中 $d = -1, -5, -23, -26, -163$。

## 每个其他域都有一个分歧素数。

关于 $\mathfrak{a} = \mathcal{O}_K$ 的定理有一个关于判别式的推论。

::: theorem thm:geon-ramified-prime (判别式不是 $\pm1$)
设 $K$ 是次数为 $n$ 的数域。则
$$ \lvert d_K \rvert \geq \Bigl( \frac\pi4 \Bigr)^{2r_2}\Bigl( \frac{n^n}{n!} \Bigr)^2 \geq \frac{\pi^n}{4} . $$ {#eq:geon-lower}
若 $K \neq \mathbb{Q}$，则 $\lvert d_K \rvert > 1$，且至少有一个素数在 $K$ 中分歧。
:::

::: proof
理想 $\mathcal{O}_K$ 包含非零的 $\alpha \neq 0$，满足 $1 \leq \lvert\operatorname{N}(\alpha)\rvert \leq M_K$。因此 $M_K \geq 1$，这是第一个不等式。由于 $2r_2 \leq n$ 且 $\frac\pi4 < 1$，中间项至少为
$$ a_n = \Bigl( \frac\pi4 \Bigr)^n\Bigl( \frac{n^n}{n!} \Bigr)^2 . $$
这里 $a_1 = \frac\pi4$，且
$$ \frac{a_{n+1}}{a_n} = \frac\pi4\Bigl( 1 + \frac1n \Bigr)^{2n} \geq \frac\pi4 \cdot 2^2 = \pi , $$
因为 $(1 + \frac1n)^n \geq 1 + n \cdot \frac1n = 2$。所以 $a_n \geq \frac\pi4\pi^{n-1} = \frac{\pi^n}{4}$。

当 $n \geq 2$ 时，这至少是 $\frac{\pi^2}{4} = 2.46\ldots > 1$。因此 $d_K \neq \pm1$，且某个素数 $p$ 整除 $d_K$。由 @thm:ramk-discriminant 知它在 $K$ 中分歧。
:::

::: lean thm:geon-ramified-prime
:::

所以 $\mathbb{Q}$ 没有除自身以外的无分歧扩张。原因在于几何。如果 $\lvert d_K \rvert$ 对某个 $n \geq 2$ 为 $1$，那么格 $j_K(\mathcal{O}_K)$ 的余体积会小到使 $K$ 中某个不等于 $0$ 的整数的范数介于 $-1$ 与 $1$ 之间。

::: check chk:geon-bound
1. 对 $K = \mathbb{Q}(i)$、$\mathbb{Q}(\sqrt2)$ 和 $\mathbb{Q}(\sqrt{-7})$ 计算 $M_K$。这些域的理想有什么结果？
2. 理想 $(2, 1 + \sqrt{-5})$ 的范数是 $2$。手动对它应用 @alg:geon-short。
3. 证明三次域满足 $\lvert d_K \rvert \geq 13$，而有三个实嵌入的三次域满足 $d_K \geq 21$。
:::
