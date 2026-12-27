---
title: 二次整数环
---

第一章中的高斯整数$\mathbb{Z}[i]$把$-1$的平方根加入整数中。同样地，我们也可以加入任意非平方整数的平方根。这些环是因式分解的首批测试对象，第四章经常使用它们。

## 环 Z[√d]

::: definition def:idom-quadratic-ring (二次整数环)
设$d$为一个非平方整数，因此$d \neq 0, 1$。当$d < 0$时，定义$\sqrt d = i\sqrt{\lvert d \rvert}$。**二次整数环**$\mathbb{Z}[\sqrt d]$是复数$a + b\sqrt d$的集合，其中$a$和$b$均为整数。
:::

::: lean def:idom-quadratic-ring
:::

集合$\mathbb{Z}[\sqrt d]$包含$1$，且对差封闭。它对乘积封闭，因为$(\sqrt d)^2 = d$给出
$$ (a + b\sqrt d)(c + e\sqrt d) = (ac + dbe) + (ae + bc)\sqrt d . $$ {#eq:idom-product}
所以由@prop:rng-subring-test可知，它是$\mathbb{C}$的子环；又因为它是域的子环，所以它是整环。当$d = -1$时，它是$\mathbb{Z}[i]$。当$d > 0$时，它包含在$\mathbb{R}$中。

每个元素只有一种形式$a + b\sqrt d$。确实，设$a + b\sqrt d = a' + b'\sqrt d$且$b \neq b'$。那么$\sqrt d = (a - a')/(b' - b)$是有理数。这是不可能的：当$d < 0$时，$\sqrt d$不是实数；当$d > 0$时，由@exr:pc-sqrt-irrational可知$\sqrt d$是无理数。所以$b = b'$，进而$a = a'$。

::: definition def:idom-norm (范数)
$x = a + b\sqrt d$在$\mathbb{Z}[\sqrt d]$中的共轭是$\bar x = a - b\sqrt d$。$x$的**范数**是整数
$$ N(x) = x \bar x = a^2 - db^2 . $$
:::

::: lean def:idom-norm
:::

当$d < 0$时，共轭就是复共轭，而$N(x) = \lvert x \rvert^2 = a^2 + \lvert d \rvert b^2$是$x$到$0$的平方距离。这是@fig:idom-opening中圆的半径的平方。当$d > 0$时，共轭不是复共轭，范数可以是负数：$N(1 + \sqrt 2) = 1 - 2 = -1$。在两种情况下，$N(x) = 0$只在$x = 0$时成立，因为若$a^2 = db^2$且$b \neq 0$，就会使$d = (a/b)^2$成为平方数。

::: proposition prop:idom-norm-multiplicative (范数是乘性的)
对$\mathbb{Z}[\sqrt d]$中的所有$x$和$y$，都有$\overline{xy} = \bar x \bar y$和$N(xy) = N(x)N(y)$。
:::

::: proof
设 $x = a + b\sqrt d$ 和 $y = c + e\sqrt d$。由 @eq:idom-product，将 $-b$ 和 $-e$ 代入 $b$ 和 $e$ 的位置，得 $\bar x \bar y = (ac + dbe) - (ae + bc)\sqrt d$，且这即是 $\overline{xy}$。所以 $N(xy) = xy \, \overline{xy} = x \bar x \, y \bar y = N(x)N(y)$，因为环是可交换的。
:::

::: lean prop:idom-norm-multiplicative
:::

写出来，这个命题就是恒等式
$$ (a^2 - db^2)(c^2 - de^2) = (ac + dbe)^2 - d(ae + bc)^2 , $$
婆罗摩笈多在七世纪时已知晓这一点。@exr:idom-norm-mult将其用于将数表示为两个平方数的和。

## 单位元

范数将关于$\mathbb{Z}[\sqrt d]$的问题转化为关于整数的问题。第一个问题是哪些元素是单位。

::: proposition prop:idom-units-norm (单位的范是 ±1)
$x$是$\mathbb{Z}[\sqrt d]$的一个单位，当且仅当$N(x) = \pm 1$。那么$x^{-1} = N(x)\bar x$。
:::

::: proof
设 $xy = 1$。则 $N(x)N(y) = N(1) = 1$由 @prop:idom-norm-multiplicative得。两个因式均为整数，故 $N(x) = \pm 1$。反之，设 $N(x) = \pm 1$。则 $x \cdot N(x)\bar x = N(x)^2 = 1$，且 $N(x)\bar x$属于 $\mathbb{Z}[\sqrt d]$。
:::

::: lean prop:idom-units-norm
:::

::: example ex:idom-units-imaginary (当 d 小于 0 时的单位)
设 $d < 0$。一个单位 $a + b\sqrt d$ 有 $a^2 + \lvert d \rvert b^2 = 1$。对于 $d = -1$，这给出了四个单位 $\pm 1$ 和 $\pm i$，如 @exr:rng-gaussian-units 所示。对于 $d \leq -2$，它迫使 $b = 0$ 和 $a = \pm 1$。因此 $\mathbb{Z}[\sqrt{-5}]^{\times} = \{1, -1\}$。
:::

当$d < 0$时，范数相同的元素都在一个圆上，所以只有有限多个。@fig:idom-norms把高斯整数的范数画进一个方框。范数$2$的$1 + i$乘以范数$5$的$2 + i$，等于它们乘积$(1 + i)(2 + i) = 1 + 3i$的范数$10$。数$3$、$7$、$11$和$12$永远不会作为范数出现。它们不是两个平方数的和。

::: figure fig:idom-norms {fig=a4-idom-norms width=0.6}
每个满足$\lvert a \rvert, \lvert b \rvert \leq 4$的高斯整数$a + bi$的范数都是$a^2 + b^2$，范数越大颜色越深。带圈的格子是$1 + i$、$2 + i$和它们的乘积$1 + 3i$，对应的范数分别是$2$、$5$和$10 = 2 \cdot 5$。
:::

对于$d > 0$情形，图像发生变化。范数为$\pm 1$的元素位于两条双曲线$a^2 - db^2 = \pm 1$上，且可能存在无穷多个单位。

::: example ex:idom-sqrt2-powers (1+√2 的幂)
设$\varepsilon = 1 + \sqrt 2$属于$\mathbb{Z}[\sqrt 2]$。那么$N(\varepsilon) = -1$，所以$\varepsilon$是一个单位，且$\varepsilon^{-1} = -\bar\varepsilon = -1 + \sqrt 2$。它的幂为
$$ \varepsilon^2 = 3 + 2\sqrt 2, \qquad \varepsilon^3 = 7 + 5\sqrt 2, \qquad \varepsilon^4 = 17 + 12\sqrt 2 , $$
具有范数 $1, -1, 1$。由于 $\varepsilon > 1$，幂次 $\varepsilon^n$ 均不相同，因此 $\mathbb{Z}[\sqrt 2]$ 有无穷多个单位。
:::

乘以$\varepsilon$将$a + b\sqrt 2$映射到$(a + 2b) + (a + b)\sqrt 2$。因此，它使两个双曲线@fig:idom-units-sqrt2上的单位点，每一步从一条双曲线移动到另一条双曲线上。

::: figure fig:idom-units-sqrt2 {fig=a4-idom-units-sqrt2 width=0.85}
$a + b\sqrt 2$的单位作为$\mathbb{Z}[\sqrt 2]$的点$(a, b)$。实线双曲线是$a^2 - 2b^2 = 1$，虚线是$a^2 - 2b^2 = -1$。箭头遵循$1$、$\varepsilon$、$\varepsilon^2$和$\varepsilon^3$，用于$\varepsilon = 1 + \sqrt 2$。它们在每一步改变双曲线，并沿渐近线$b = \pm a/\sqrt 2$向外移动。
:::

::: proposition prop:idom-sqrt2-units (Z[√2] 的单位)
$\mathbb{Z}[\sqrt 2]$的单位是形如$\pm(1 + \sqrt 2)^n$的数，其中$n \in \mathbb{Z}$。
:::

::: proof
记$\varepsilon = 1 + \sqrt 2$。先设$v = a + b\sqrt 2$是满足$v > 1$的单位。我们要证明$v \geq \varepsilon$。因为$v\bar v = \pm 1$，所以$\lvert \bar v \rvert = 1/v < 1$。于是$2a = v + \bar v > 1 - 1 = 0$且$2b\sqrt 2 = v - \bar v > 1 - 1 = 0$。所以$a$和$b$都是正整数，进而$v = a + b\sqrt 2 \geq 1 + \sqrt 2 = \varepsilon$。

现在设$u$为任意单位。若需要，将$u$替换为$-u$，使得$u > 0$成立。由于$\varepsilon > 1$，存在整数$n$，满足$\varepsilon^n \leq u < \varepsilon^{n+1}$。单位$v = u\varepsilon^{-n}$满足$1 \leq v < \varepsilon$。由第一部分可知，$v$不超过$1$，因此$v = 1$且$u = \varepsilon^n$。
:::

::: lean prop:idom-sqrt2-units
:::

同样的论证对每一个$d > 1$都成立，只要已知一个不同于$\pm 1$的单位。它由此得到一个最小单位$\varepsilon > 1$，所有单位都是$\pm \varepsilon^n$。@exr:idom-sqrt3-units对$d = 3$这样做，@exr:idom-pell对每一个$d$也这样做。

## 用范数进行因式分解

整环中既不是$0$也不是单位的元素，有时可以写成两个非单位的乘积。在$d < 0$的$\mathbb{Z}[\sqrt d]$中，范数可以找出所有这样的乘积。若$x = yz$，其中$y$和$z$是非单位，则$N(y)N(z) = N(x)$，且$N(y) > 1$、$N(z) > 1$。所以$N(y)$是$N(x)$的除子$m$，且$1 < m < N(x)$。范数为$m$的元素只有有限多个，我们逐个检验。

为了检验$y$是否整除$x$，在$\mathbb{C}$中计算：$x/y = x\bar y/N(y)$。因此，$y$在$\mathbb{Z}[\sqrt d]$中整除$x$当且仅当整数$N(y)$同时整除$x\bar y$的两个系数。每个因式分解出现两次，即作为$yz$和作为$zy$，并且对每个单位$u$还出现一次，即作为$(uy)(u^{-1}z)$。我们只列出一次。

::: algorithm alg:idom-factor-norm (用范数分解 x（当 d < 0 时）)
1. $n \gets N(x)$
2. 对每个满足$m^2 \leq n$和$m \mid n$的$m = 2, 3, \dots$
3. | 对每个满足$a^2 + \lvert d \rvert b^2 = m$的$y = a + b\sqrt d$
4. | | 若$m$整除$x\bar y$的两个系数
5. | | | $z \gets x\bar y/m$
6. | | | 记录数对 $\{y, z\}$，除非它已按顺序和单位记录过
7. 返回记录下来的配对
:::

第2步中的界$m^2 \leq n$已足够，因为两个因子中有一个的范数较小。范数$m$至少为$2$和$n/m \geq m \geq 2$，因此两个因子都不是单位元。在第3步中，$\lvert b \rvert \leq \sqrt{m/\lvert d \rvert}$和$a = \pm\sqrt{m - \lvert d \rvert b^2}$，所以循环较短。

包`quadint`将元素$a + b\sqrt d$表示为一对`int64`值。范数和单位测试各占一行：

```go file=examples/A4/quadint/quadint.go region=norm
// Conj returns the conjugate a - b√d of x = a + b√d.
func (r Ring) Conj(x Elem) Elem { return Elem{x.A, -x.B} }

// Norm returns N(x) = x * Conj(x) = a² - db².
func (r Ring) Norm(x Elem) int64 { return x.A*x.A - r.D*x.B*x.B }

// IsUnit reports whether x is a unit: N(x) = ±1, with inverse ±Conj(x).
func (r Ring) IsUnit(x Elem) bool {
    n := r.Norm(x)
    return n == 1 || n == -1
}
```

循环遵循算法的步骤。方法`OfNorm`列出范数为$m$的元素，`Div`执行第4步的检验，`Canon`从每个集合$\{uy : u \text{ a unit}\}$中选取一个元素：

```go file=examples/A4/quadint/quadint.go region=factor
for m := int64(2); m*m <= n; m++ { // N(y) <= N(z), so N(y)^2 <= N(x)
    if n%m != 0 {
        continue
    }
    for _, y := range r.OfNorm(m) {
        z, ok := r.Div(x, y)
        if !ok {
            continue // N(y) | N(x), but y does not divide x
        }
        cy, cz := r.Canon(y), r.Canon(z)
        key := [2]Elem{cy, cz}
        if less(cz, cy) {
            key = [2]Elem{cz, cy}
        }
        if seen[key] {
            continue
        }
        seen[key] = true
        q, _ := r.Div(x, cy)
        out = append(out, [2]Elem{cy, q})
    }
}
```

::: example ex:idom-six (6 的两种因式分解)
令$d = -5$和$x = 6$，于是$n = 36$。满足$m^2 \leq 36$的除子$m$是$2, 3, 4, 6$。没有元素的范数是$2$或$3$，因为$a^2 + 5b^2$取不到这两个值。范数为$4$的元素是$\pm 2$和$6 = 2 \cdot 3$。范数为$6$的元素是$\pm 1 \pm \sqrt{-5}$。对于$y = 1 + \sqrt{-5}$，$x\bar y = 6 - 6\sqrt{-5}$，$6$整除两个系数，所以$z = 1 - \sqrt{-5}$。其余三个在交换顺序和改变符号后给出同一对。所以算法返回两对：
$$ 6 = 2 \cdot 3 = (1 + \sqrt{-5})(1 - \sqrt{-5}) . $$
该程序找出同样的两对。对于$x = 9$，它找到$9 = 3 \cdot 3 = (2 + \sqrt{-5})(2 - \sqrt{-5})$。对于$x = 2$、$3$和$1 \pm \sqrt{-5}$，它找不到配对，因为它们的范数$4$、$9$和$6$需要范数为$2$或$3$的因子。
:::

所以$2$、$3$和$1 \pm \sqrt{-5}$不能再分解，而$6$能以两种方式表示成这种元素的乘积。这两种分解不只相差单位元，因为$2$和$3$的范数$4$和$9$不同于$1 \pm \sqrt{-5}$的范数$6$。第四章将精确说明这一点：$\mathbb{Z}[\sqrt{-5}]$是一个没有唯一分解的整环。

::: remark rem:idom-other-rings (其他二次环)
环$\mathbb{Z}[\sqrt d]$并不总是同类中最好的环。对于$d = -3$，数$\omega = (-1 + \sqrt{-3})/2$是$x^2 + x + 1$的根，正如$i$是$x^2 + 1$的根；但$\omega$不在$\mathbb{Z}[\sqrt{-3}]$中。由数$a + b\omega$构成的环更大，性质也更好。对每个满足$d \equiv 1 \pmod 4$的$d$，情况也是如此。
:::

::: check chk:idom-quadratic
1. 计算 $(2 + \sqrt 3)(5 - 2\sqrt 3)$，并求出两个因数以及乘积的范数。
2. 求$\mathbb{Z}[\sqrt{-5}]$中范数为$9$的所有元素。
3. 求 $3 + 2\sqrt 2$ 在 $\mathbb{Z}[\sqrt 2]$ 中的逆元，并将其表示为 $1 + \sqrt 2$ 的幂。
4. 在$\mathbb{Z}[\sqrt{-5}]$中，$1 + \sqrt{-5}$能整除$3$吗？用范数来判断。
:::

## 佩尔方程 {#sec:idom-pell-link link=T1}

数论卷以另一个名称研究了$d > 1$时$\mathbb{Z}[\sqrt d]$的单位。佩尔方程$x^2 - dy^2 = 1$（@def:pell-equation）要求找到范数为$1$的元素$x + y\sqrt d$；由@prop:idom-units-norm可知，这些元素是单位。该卷用连分数求出大于$1$的最小解，并依据@prop:idom-sqrt2-units的论证证明所有解都是$\pm \varepsilon^n$（@thm:pell-all-solutions）。它的基本解（@def:pell-fundamental）的范数为$1$。所以当$d = 2$时，它就是$\varepsilon^2 = 3 + 2\sqrt 2$，即范数为$-1$的最小单位$1 + \sqrt 2$的平方。
