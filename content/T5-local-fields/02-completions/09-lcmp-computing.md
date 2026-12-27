---
title: 计算到一定的精确度
---

## 一种类型对应两个环

计算机把一个元素$x \in \mathcal{O}_K$存成它的前$N$位数字，也就是存成模$\pi^N$的一个类。由@prop:lcmp-limit，类的和与积都有定义。对于$\mathbb{Z}_p$和$\mathbb{F}_p[[t]]$，同一个程序处理两者。它计算和$\sum_{i + j = n} x_iy_j$，再把它们转换成数字。唯一的区别是进位，如@fig:lcmp-opening所示。

```go file=examples/T5/completion/completion.go region=ring
// Ring is Z_p if Carry is true and F_p[[t]] if it is false.
type Ring struct {
    P     int
    Carry bool
}

// Elem holds the first digits of an element. Its length is the precision.
type Elem []int

// digits turns a list of sums, one for each power of the uniformizer, into digits.
func (r Ring) digits(sums []int) Elem {
    x, carry := make(Elem, len(sums)), 0
    for n, s := range sums {
        s += carry
        x[n] = ((s % r.P) + r.P) % r.P
        if r.Carry {
            carry = (s - x[n]) / r.P
        }
    }
    return x
}

// Mul returns the product to the smaller of the two precisions.
func (r Ring) Mul(x, y Elem) Elem {
    sums := make([]int, min(len(x), len(y)))
    for i := range sums {
        for j := range len(sums) - i {
            sums[i+j] += x[i] * y[j]
        }
    }
    return r.digits(sums)
}
```

对于$\mathbb{F}_q[[t]]$且$q = p^d$，只有单个数字的运算不同：数字是$\mathbb{F}_q$的元素，而不是模$p$的数。

逆元呢？由@eq:lcmp-inverse-distance，若单位满足$\lvert x - y \rvert \leq \lvert \pi \rvert^N$，则$\lvert x^{-1} - y^{-1} \rvert = \lvert x - y \rvert \leq \lvert \pi \rvert^N$。所以一个单位的前$N$位数字决定了其逆元的前$N$位数字，没有数字丢失。

## 通过加倍求逆

我们可以像@sec:lcmp-opening中那样逐个求$u^{-1}$的各位数字。每一步把位数加倍会更快。

::: algorithm alg:lcmp-inverse (单位的逆)
1. 已知一个单位的前$N$位数字$u \in \mathcal{O}_K$
2. 求$w \in S$，使$uw \equiv 1 \pmod \pi$，然后令$n = 1$
3. 当$n < N$时：把$n$换成$\min(2n, N)$，然后模$\pi^n$把$w$换成$w(2 - uw)$
4. 输出 $w$，$u^{-1}$的前$N$位数字。
:::

::: proposition prop:lcmp-inverse (数字的位数翻倍)
若$uw \equiv 1 \pmod{\pi^n}$，则$w' = w(2 - uw)$满足$uw' \equiv 1 \pmod{\pi^{2n}}$。所以算法是正确的，并且第3步运行$\lceil \log_2 N \rceil$次。
:::

::: proof
设$uw = 1 + h$，其中$\lvert h \rvert \leq \lvert \pi \rvert^n$。则$uw' = (1 + h)(1 - h) = 1 - h^2$，且$\lvert h^2 \rvert \leq \lvert \pi \rvert^{2n}$。步骤3中模$\pi^n$的约化只使$uw$改变$\pi^n$的倍数。经过$r$轮后，$n = \min(2^r, N)$。
:::

::: lean prop:lcmp-inverse
:::

```go file=examples/T5/completion/completion.go region=inverse
// Inverse returns 1/u to the precision of u. Each round doubles the number of correct digits.
func (r Ring) Inverse(u Elem) (Elem, error) {
    if len(u) == 0 || u[0] == 0 {
        return nil, errors.New("not a unit")
    }
    w := Elem{invMod(u[0], r.P)}
    for len(w) < len(u) {
        n := min(2*len(w), len(u))
        w = append(w, make(Elem, n-len(w))...)
        uw := r.Mul(u[:n], w)
        w = r.Mul(w, r.Add(r.Int(2, n), r.Neg(uw)))
    }
    return w, nil
}
```

::: example ex:lcmp-inverse (每个环中都有一个逆元)
设$u = 3$是$\mathbb{Z}_5$中的元素。我们从$w = 2$开始，因为$3 \cdot 2 = 6 = 1 + 5$。下一个值是$2(2 - 6) = -8 \equiv 17 \pmod{25}$，且$3 \cdot 17 = 51 = 1 + 2 \cdot 25$。再下一个是$17(2 - 51) = -833 \equiv 417 \pmod{625}$，且$3 \cdot 417 = 1251 = 1 + 2 \cdot 625$。417的各位数字是$2, 3, 1, 3$，如@ex:lcmp-digit-sets所示。

令 $u = 1 + t + t^2$ 属于 $\mathbb{F}_2[[t]]$。在特征为 2 的情况下，该步骤为 $w \mapsto -uw^2 = uw^2$。它产生 $1$，然后是 $1 + t$ 模 $t^2$，再是 $(1 + t + t^2)(1 + t^2) \equiv 1 + t + t^3$ 模 $t^4$。这些是 $1, 1, 0, 1$ 的 @ex:lcmp-fibonacci 的数字。
:::

@fig:lcmp-inverse将该算法与每次逐步求出一位数字的方法进行比较。

::: figure fig:lcmp-inverse {fig=t5-lcmp-inverse width=0.8}
每步之后，$\mathbb{Z}_5$中$\frac13$的正确数字位数以对数尺度表示。两种方法均从$w = 2$开始。直线上的点属于@alg:lcmp-inverse，下方曲线上的点属于每次仅找到一位数字的方法。
:::

对于1000位数字，加倍需要10步。最后一步包含两个1000位数字元素的乘法，而此前所有步骤的总开销都小于最后一步。对于$x = \pi^mu$，我们存储$m$和$u$的各位数字。然后$x^{-1} = \pi^{-m}u^{-1}$的已知数字位数等于$x$。

::: pitfall pit:lcmp-cancel (减法会导致数字丢失。)
设$x$和$y$是模$\pi^N$已知的单位，且具有相同的前$m$位数字。则$x - y = \pi^mz$成立，且$z$仅模$\pi^{N - m}$已知。在$\mathbb{Q}_5$中，设$x = 1 + 5^3$和$y = 1$模$5^4$已知。其差为$5^3z$，我们已知$z$的一位数字。因此$\frac{1}{x - y}$有一位已知数字，尽管$x$和$y$各有四位。
:::

::: check chk:lcmp-computing
1. 用该算法在模$3^4$下求$\mathbb{Z}_3$中的$\frac17$。
2. 步骤3对50位数字需要多少轮？
3. 如果$u$不是单位元，该算法会如何运作？
:::
