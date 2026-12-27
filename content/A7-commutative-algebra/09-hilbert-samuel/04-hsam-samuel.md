---
title: 希尔伯特-塞缪尔函数
---

从这里到本章末尾，$(A, \mathfrak{m}, k)$是一个诺特局部环。它没有分次结构，但商环$A/\mathfrak{m}^n$的长度能逐层数出它。允许使用不同于$\mathfrak{m}$的理想会有帮助。

::: definition def:hsam-ideal-of-definition (定义理想)
**定义理想** 指的是$(A, \mathfrak{m}, k)$的一个理想$\mathfrak{q}$，满足：对某个$N \ge 1$，有$\mathfrak{m}^N \subseteq \mathfrak{q} \subseteq \mathfrak{m}$。
:::

::: lean def:hsam-ideal-of-definition
:::

对于一个理想 $\mathfrak{q} \subseteq \mathfrak{m}$，下列条件等价。

1. $\mathfrak{q}$是定义理想。
2. $\operatorname{rad}(\mathfrak{q}) = \mathfrak{m}$，等价地，$\mathfrak{m}$是唯一包含$\mathfrak{q}$的素理想。
3. 环$A/\mathfrak{q}$是阿廷环，或等价地，$\ell(A/\mathfrak{q})$是有限的。

若$\mathfrak{m}^N \subseteq \mathfrak{q}$，则$\mathfrak{q}$上的素理想包含$\mathfrak{m}^N$，因此也包含$\mathfrak{m}$。根是$\mathfrak{q}$上所有素理想的交集（@cor:prsp-radical-primes），所以1推出2。在2中，$\mathfrak{m}$的幂包含于$\mathfrak{q}$中，依据@prop:nart-radical-power。此外，2说明Noether环$A/\mathfrak{q} \ne 0$的维数为$0$，该维数为3，依据@thm:nart-akizuki。

例如，$\mathfrak{q} = (x^2, y^2)$是$A = k[x, y]_{(x, y)}$的定义理想，因为$\mathfrak{m}^3 \subseteq \mathfrak{q}$。它的长度为$\ell(A/\mathfrak{q}^n) = 2n(n + 1)$（@exr:hsam-independent）。

## 长度是多项式

::: theorem thm:hsam-samuel (萨缪尔定理)
设$(A, \mathfrak{m}, k)$是诺特局部环，$\mathfrak{q}$是由$r$个元素生成的定义理想，$M$是有限生成的$A$-模。那么对每个$n \ge 0$，$\ell(M/\mathfrak{q}^nM)$都是有限的。存在唯一的多项式$\chi_{\mathfrak{q}, M} \in \mathbb{Q}[n]$，使得
$$ \chi_{\mathfrak{q}, M}(n) = \ell(M/\mathfrak{q}^nM) \qquad \text{for all large } n , $$
其次数至多为$r$。
:::

::: proof
由@lem:hsam-associated-graded可知，环$\operatorname{gr}_{\mathfrak{q}}(A)$由$r$个次数为$1$的元素在$A/\mathfrak{q}$上生成，且该环是阿廷环，而$\operatorname{gr}_{\mathfrak{q}}(M)$在该环上是有限生成的。因此@thm:hsam-hilbert适用。函数$H(n) = \ell(\mathfrak{q}^nM/\mathfrak{q}^{n + 1}M)$取有限值，且当$n$足够大时，它是次数不超过$r - 1$的多项式。在$A/\mathfrak{q}$和$A$上的长度相同，因为子模相同。链$M \supseteq \mathfrak{q}M \supseteq \dots \supseteq \mathfrak{q}^nM$与可加性给出
$$ \ell(M/\mathfrak{q}^nM) = \sum_{i = 0}^{n - 1} \ell(\mathfrak{q}^iM/\mathfrak{q}^{i + 1}M) = \sum_{i = 0}^{n - 1} H(i) . $$ {#eq:hsam-sum}
所以这个长度是有限的，它与$n$到$n + 1$的差是$H(n)$。由@lem:hsam-difference可知，当$n$较大时，它是次数不超过$r$的多项式。
:::

::: lean thm:hsam-samuel
:::

::: definition def:hsam-samuel-function (希尔伯特-塞缪尔函数)
在@thm:hsam-samuel的情况下，函数$n \mapsto \ell(M/\mathfrak{q}^nM)$称为$M$关于$\mathfrak{q}$的**希尔伯特-塞缪尔函数**，而$\chi_{\mathfrak{q}, M}$称为**希尔伯特-塞缪尔多项式**。当$M = A$且$\mathfrak{q} = \mathfrak{m}$时，我们称之为$A$的函数与多项式。
:::

::: lean def:hsam-samuel-function
:::

现在有两个函数在起作用。$\operatorname{gr}_{\mathfrak{m}}(A)$的希尔伯特函数给出每一层的大小。希尔伯特-塞缪尔函数把各层相加，所以当各层对大的$n$不消失时，它的次数高一次。对大的$n$成立的多项式恒等式，不一定在$n = 0$处成立，因为那里的长度总是$0$。

::: proposition prop:hsam-independent (次数与理想的选取无关)
设$M$是有限生成的$A$-模。$\chi_{\mathfrak{q}, M}$的次数对$A$的所有定义理想$\mathfrak{q}$都相同。若$M \ne 0$，则其至少为$0$。
:::

::: proof
设$\mathfrak{m}^N \subseteq \mathfrak{q} \subseteq \mathfrak{m}$。那么对所有$n$都有$\mathfrak{m}^{Nn}M \subseteq \mathfrak{q}^nM \subseteq \mathfrak{m}^nM$，所以当$n$足够大时
$$ \chi_{\mathfrak{m}, M}(n) \le \chi_{\mathfrak{q}, M}(n) \le \chi_{\mathfrak{m}, M}(Nn) . $$
外层多项式次数相同，且三个多项式在$n$足够大时都不取负值。因此中间那个多项式也具有该次数。若$M \ne 0$，则由中山引理（A6，@thm:jrad-nakayama），有$M \ne \mathfrak{q}M$。所以对$n \ge 1$，长度至少为$1$，该多项式不为零。
:::

::: lean prop:hsam-independent
:::

我们用$d(M)$表示这个次数。于是当$M \ne 0$时$d(M) \ge 0$，且$d(0) = -\infty$。

## 一点处的超曲面

::: proposition prop:hsam-hypersurface-lengths (超曲面的长度)
设$k$为一个域，$r \ge 1$。

1. 对于$R = k[x_1, \dots, x_r]_{(x_1, \dots, x_r)}$，$R/\mathfrak{M}^n$的长度是$\binom{n + r - 1}{r}$，对所有$n \ge 0$成立。
2. 设$A = R/(f)$，其中$f$是非零多项式，阶为$s \ge 1$。那么$\ell(A/\mathfrak{m}^n) = \binom{n + r - 1}{r} - \binom{n - s + r - 1}{r}$对$n \ge s$成立，$\ell(A/\mathfrak{m}^n) = \binom{n + r - 1}{r}$对$n \le s$成立。
:::

::: proof
1. 由@eq:hsam-gr-regular可知，层$\mathfrak{M}^i/\mathfrak{M}^{i + 1}$的维数为$\binom{i + r - 1}{r - 1}$。对$i < n$的求和为$\binom{n + r - 1}{r}$，由帕斯卡法则及归纳法可得。
2. 由@lem:hsam-lowest-form可知，层$\mathfrak{m}^i/\mathfrak{m}^{i + 1}$是$k[x_1, \dots, x_r]/(f_s)$的次数$i$部分。其维数是次数$i$的形式的个数减去次数$i - s$的形式的个数。对$i < n$求和，如第1部分所述。
:::

::: lean prop:hsam-hypersurface-lengths
:::

对平面曲线，$r = 2$且$\binom{n + 1}{2} - \binom{n - s + 1}{2} = sn - \binom{s}{2}$。所以
$$ \ell(A/\mathfrak{m}^n) = sn - \binom{s}{2} \qquad \text{for } n \ge s . $$ {#eq:hsam-curve-length}
结点和尖点都有$s = 2$。它们的各层是$1, 2, 2, 2, \dots$，对所有$n \ge 1$长度都是$2n - 1$（@fig:hsam-samuel）。当$n = 0$时，长度是$0$，不是$-1$。对锥面，$r = 3$且$s = 2$，各层$1, 3, 5, \dots$的总和为$\ell(A/\mathfrak{m}^n) = n^2$。次数$1$和$2$分别是曲线和曲面的维数。

::: figure fig:hsam-samuel {fig=a7-hsam-samuel width=0.65}
节点的$A/\mathfrak{m}^n$长度。第一步的高度为$1$，此后每一步的高度均为$2$，因此从$n = 1$开始的值为$2n - 1$。
:::

::: algorithm alg:hsam-samuel (平面曲线的希尔伯特-塞缪尔函数)
输入：一个非零多项式$f \in k[x, y]$，满足$f(0, 0) = 0$，以系数表表示；以及一个整数$n \ge 0$。输出：曲线$f = 0$在原点处的局部环$A$的$A/\mathfrak{m}^n$的长度。第$i$层长度为$\min(i + 1, s)$，其中$s$是$f$的阶。

```go file=examples/A7/hilbert/hilbert.go region=samuel
// Curve holds the nonzero coefficients of f, with the key {i, j} for x^i y^j.
type Curve map[[2]int]int

// Order returns the least degree of a term of f, for f not zero.
func Order(f Curve) int {
    s := -1
    for m, c := range f {
        if d := m[0] + m[1]; c != 0 && (s < 0 || d < s) {
            s = d
        }
    }
    return s
}

// Samuel returns the length of A/m^n for the local ring A of the curve
// f = 0 at the origin, for f not zero with f(0, 0) = 0.
func Samuel(f Curve, n int) int {
    s, total := Order(f), 0
    for i := 0; i < n; i++ {
        total += min(i+1, s)
    }
    return total
}
```
:::

::: check chk:hsam-samuel
1. 对尖点，取$\mathfrak{q} = (x)$，求$\ell(A/\mathfrak{q}^n)$，并验证@prop:hsam-independent。
2. 计算$\mathbb{Z}_{(p)}$与$k[x]/(x^3)$的希尔伯特-塞缪尔函数。
3. 曲线$x^3 + y^3 = x^5$在原点处的$\ell(A/\mathfrak{m}^n)$是什么？
:::
