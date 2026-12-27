---
title: 多项式的判别式
---

大多数数域由一个多项式给出。设$f(x)$是次数为$n$的首一多项式，系数为整数，且在$\mathbb{Q}$上不可约。设$a$是$f(x)$的一个根，且$K = \mathbb{Q}(a)$。那么$1, a, \dots, a^{n-1}$是$K$的一组整基。它的判别式可以直接从$f(x)$读出，所以每次计算的第一步完全用不到具体的数域。

## 幂基

A5 把一个首一多项式的判别式定义为所有$(a_i - a_j)^2$的乘积，其中根为$a_1, \dots, a_n$，且$i < j$（A5，@def:cgal-discriminant）。我们记作$\operatorname{disc} f$。我们还记$\operatorname{disc}\mathbb{Z}[a]$为$\operatorname{disc}(1, a, \dots, a^{n-1})$，这是@prop:nrmd-change所允许的。

::: proposition prop:nrmd-power-basis (一个幂次基的判别式)
设$f(x)$为$a$的最小多项式，具有整数系数且次数为$n$。则
$$ \operatorname{disc}(1, a, \dots, a^{n-1}) = \prod_{i < j} (a_i - a_j)^2 = \operatorname{disc} f = (-1)^{n(n-1)/2} \operatorname{N}\bigl(f'(a)\bigr) . $$ {#eq:nrmd-power-basis}
:::

::: proof
嵌入由$\sigma_i(a) = a_i$（@prop:nfld-embeddings）给出。因此矩阵@prop:nrmd-square在第$i$行第$j$列的元素是$a_i^{\,j-1}$。这是一个范德蒙德矩阵，其行列式为$\prod_{i<j}(a_j - a_i)$，行列式的平方为$\operatorname{disc} f$。

最后一个等式中，$f(x) = \prod_j (x - a_j)$给出$f'(a_i) = \prod_{j \ne i}(a_i - a_j)$。由@eq:nrmd-absolute可知，$\operatorname{N}(f'(a)) = \prod_i f'(a_i)$是$a_i - a_j$在所有有序对$i \neq j$上的乘积。同一对元素的两种顺序给出$-(a_i - a_j)^2$，这样的对共有$n(n-1)/2$对。
:::

::: lean prop:nrmd-power-basis
:::

对于$n = 2$和$f(x) = x^2 + bx + c$，判别式是已知的$b^2 - 4c$。对于$n = 3$和$x^3 + ax^2 + bx + c$，A5，@prop:cgal-cubic-formula给出$a^2b^2 - 4b^3 - 4a^3c - 27c^2 + 18abc$。

::: example ex:nrmd-minus-23 (三个根的差)
设$f(x) = x^3 - x - 1$。它不可约，因为$1$和$-1$都不是根。在@fig:nrmd-roots中，根约为$1.3247$和$-0.6624 \pm 0.5623i$。两条长差的长度为$2.0651$，两个复根之差为$1.1246i$。这些平方的乘积为负，因为$1.1246i$的平方为负，而另外两个平方互为共轭复数。这些数值约为$-2.0651^4 \cdot 1.1246^2$，即$-23.0$。精确值由$x^3 + px + q$的公式得出：
$$ -4p^3 - 27q^2 = -4 \cdot (-1) - 27 = -23 . $$
范数给出同样的数。对于根$a$，$a f'(a) = 3a^3 - a = 3(a + 1) - a = 2a + 3$，且$\operatorname{N}(a) = 1$。所以$\operatorname{N}(f'(a)) = \operatorname{N}(2a + 3) = -8 f(-\tfrac32) = -8 \cdot (-\tfrac{23}{8}) = 23$，并且@eq:nrmd-power-basis中的符号是$(-1)^3$。
:::

::: figure fig:nrmd-roots {fig=t2-nrmd-roots width=0.62}
$x^3 - x - 1$的三个根在复平面上的位置，以及两两之差的长度。三个长度的乘积是$\sqrt{23}$，约为$4.796$。判别式为$-23$。
:::

最后一次计算利用了一个节省步骤的事实。对于有理数$u$和$v$，且$v \neq 0$，
$$ \operatorname{N}(u - va) = \prod_i (u - va_i) = v^n f(u/v) . $$ {#eq:nrmd-norm-linear}
因此，关于$a$的线性表达式的范数就是$f(x)$的函数值。同样的方法可求出这种形式的所有三项式的判别式。

::: proposition prop:nrmd-trinomial (三项式的判别式) {lean="none: Mathlib has no closed formula for the discriminant of a trinomial, and the proof through the norm of the derivative at a root is long"}
对于$n \ge 2$，
$$ \operatorname{disc}(x^n + ax + b) = (-1)^{n(n-1)/2}\bigl( n^n b^{n-1} + (-1)^{n-1}(n-1)^{n-1}a^n \bigr) . $$ {#eq:nrmd-trinomial}
:::

@exr:nrmd-trinomial要求给出证明。在这个公式中，$a$和$b$是系数。对于$n = 2$，该公式给出$a^2 - 4b$。

::: example ex:nrmd-2869 (五次域)
多项式$x^5 - x - 1$不可约，因为它模 5 不可约。确实，$x^5 - x - 1$在模 5 下没有根，因为对所有$c$都有$c^5 - c = 0$，并且 A5，@prop:kumm-artin-schreier适用。取$n = 5$和$a = b = -1$，符号为$(-1)^{10} = 1$，并且
$$ \operatorname{disc}(x^5 - x - 1) = 5^5 - 4^4 = 3125 - 256 = 2869 = 19 \cdot 151 . $$
用迹进行计算需要一个5阶的行列式。
:::

本节的两个判别式$-23$和$2869$都是无平方因子的。在下一节中，这使得两个环$\mathbb{Z}[a]$都等于$\mathcal{O}_K$。

## 程序求判别式

一个程序无需求根，也无需近似。乘积的迹是整数，且整数矩阵的行列式可通过一种消元过程计算，其中每一步除法都是精确的。

::: algorithm alg:nrmd-discriminant (从迹形式出发的判别式)
输入：次数为$n$的数域`K`，以及$K$的一组基`w`，其中的元素都是$K$中的整数。输出：整数$\operatorname{disc}(w_1, \dots, w_n)$。

```go file=examples/T2/disc/disc.go region=discriminant
m := make([][]*big.Int, len(w))
for i := range w {
    for j := range w {
        t := K.Trace(K.Mul(w[i], w[j])) // an integer
        m[i] = append(m[i], t.Num())
    }
}
return Det(m)
```
:::

::: lean alg:nrmd-discriminant
:::

一个元素$c_0 + c_1a + \dots + c_{n-1}a^{n-1}$的迹是$\sum_i c_i\operatorname{Tr}(a^i)$，因此该程序只需计算一次幂的$n$迹。测试结果给出$-23$、$2869$以及本章中的其他判别式。

::: check chk:nrmd-polynomial
1. 由@eq:nrmd-trinomial计算$\operatorname{disc}(x^3 - 10)$。
2. 设$a$是$f(x) = x^3 - x - 1$的一个根。求$\operatorname{N}(a - 2)$和$\operatorname{N}(a + 1)$。$a + 1$是单位吗？
3. 为什么$\mathbb{Z}[a]$和$\mathbb{Z}[a + 5]$有相同的判别式？
:::
