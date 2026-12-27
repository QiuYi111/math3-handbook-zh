---
title: 用机器判断子方案相等
---

## 本原坐标

一个有理点对应多个向量，程序应选择其中一个。当两个点的向量相等时，这两个点才相等。

::: algorithm alg:prj-clear (原始整数坐标)
有理数 $a_0, \dots, a_n$，并非全部 $0$。输出 $(a_0 : \dots : a_n)$ 的原始整数向量，其第一个非零项为正。

1. 设$d$为分母的最小公倍数，设$z_i = da_i$。
2. 设$g$为$z_i$的最大公约数，取第一个非零$z_i$的符号。
3. 输出$(z_0/g, \dots, z_n/g)$。
:::

*为什么正确。*$z_i/g$是互素的整数，且表示同一个点。同一个点的两个本原向量相差一个因子$r \in \mathbb{Q}^\times$。对每个素数$p$，两个向量都有一个与$p$互素的分量，所以$v_p(r) = 0$。因此$r = \pm 1$，而符号规则只留下一个向量。

```go file=examples/G13/proj/proj.go region=clear
// Clear returns the primitive integer vector of the point (a[0] : ... : a[n]) over Q whose first nonzero entry is
// positive. Not all a[i] are 0.
func Clear(a []*big.Rat) []*big.Int {
    d := big.NewInt(1)
    for _, x := range a {
        g := new(big.Int).GCD(nil, nil, d, x.Denom())
        d.Mul(d, new(big.Int).Quo(x.Denom(), g)) // the least common multiple
    }
    z, g := make([]*big.Int, len(a)), new(big.Int)
    for i, x := range a {
        z[i] = new(big.Int).Mul(x.Num(), new(big.Int).Quo(d, x.Denom()))
        if g.Sign() == 0 {
            g.Set(z[i]) // the first nonzero entry gives the sign
        } else if s := g.Sign(); z[i].Sign() != 0 {
            g.GCD(nil, nil, new(big.Int).Abs(g), new(big.Int).Abs(z[i]))
            g.Mul(g, big.NewInt(int64(s)))
        }
    }
    for i := range z {
        z[i].Quo(z[i], g)
    }
    return z
}
```

对于$(2/3 : 5/7)$该程序给出$(14 : 15)$，对于$(-3/5 : 9/10)$它给出$(2 : -3)$。

## 用商作饱和

设$k$为域，设$I$为$k[x_0, \dots, x_n]$的齐次理想，由有限个齐次多项式生成。由@thm:prj-saturation，两个这样的理想定义$\mathbb{P}^n_k$的同一闭子概形，当且仅当它们的饱和理想相等。由@eq:prj-saturation-charts，该饱和理想是一个交集。
$$ I^{\mathrm{sat}} = \bigcap_{i = 0}^n (I : x_i^\infty) , \qquad (I : x_i^\infty) = \{ F : x_i^NF \in I \text{ for some } N \} . $$ {#eq:prj-quotients}
这两个步骤（取商和取交）都是消去一个新变量$t$（@thm:grob-elimination）。

::: algorithm alg:prj-saturate (饱和与相同的闭子概形)
*输入：*生成$I$的齐次多项式。*输出：*$I^{\mathrm{sat}}$关于字典序的约化 Gröbner 基。

1. 对$i = 0, \dots, n$，从$(I, 1 - tx_i)$中消去$t$，得到$Q_i = (I : x_i^\infty)$。
2. 设$J = Q_0$。对$i = 1, \dots, n$，从$tJ + (1 - t)Q_i$中消去$t$，令所得结果为$J$。
3. 输出$J$的约化 Gröbner 基。

若要检验$I$与$I'$是否定义$\mathbb{P}^n_k$的同一闭子概形，比较两次的输出。
:::

*正确性说明。*设$F \in k[x_0, \dots, x_n]$在$(I, 1 - tx_i)$中。把$t = 1/x_i$代入$F$的表达式并消去分母，得到$x_i^NF \in I$。反之，若$x_i^NF \in I$，则
$$ F = t^N \cdot x_i^NF + (1 - t^Nx_i^N)F , $$ {#eq:prj-quotient-trick}
且$1 - tx_i$整除$1 - t^Nx_i^N$。故步骤1正确。步骤2利用@prop:grob-intersection计算交集$J \cap Q_i$。一个理想在固定序下的约化 Gröbner 基唯一（@thm:grob-reduced），所以比较两者即可判定相等。

该程序在$\mathbb{Q}$上运行，并使用了 A7 的 Gröbner 基宏包。

```go file=examples/G13/proj/proj.go region=saturate
// Quotient returns the reduced lex Gröbner basis of the ideal of all F such that x_i^N F is in the ideal of the
// polynomials fs in n variables for some N.
func Quotient(n int, fs []groebner.Poly, i int) []groebner.Poly {
    one := groebner.Poly{{C: big.NewRat(1, 1), E: make([]int, n)}}
    x := groebner.Poly{{C: big.NewRat(1, 1), E: make([]int, n)}}
    x[0].E[i] = 1
    gs := []groebner.Poly{append(times(-1, 1, x), times(1, 0, one)...)} // 1 - t x_i
    for _, f := range fs {
        gs = append(gs, times(1, 0, f))
    }
    return eliminate(gs)
}

// Intersect returns the reduced lex Gröbner basis of the intersection of the ideals of fs and gs.
func Intersect(fs, gs []groebner.Poly) []groebner.Poly {
    var hs []groebner.Poly
    for _, f := range fs {
        hs = append(hs, times(1, 1, f)) // t f
    }
    for _, g := range gs {
        hs = append(hs, append(times(-1, 1, g), times(1, 0, g)...)) // (1 - t) g
    }
    return eliminate(hs)
}

// Saturate returns the reduced lex Gröbner basis of the saturation of the ideal of the forms fs in n variables.
func Saturate(n int, fs []groebner.Poly) []groebner.Poly {
    sat := Quotient(n, fs, 0)
    for i := 1; i < n; i++ {
        sat = Intersect(sat, Quotient(n, fs, i))
    }
    return sat
}

// SameSubscheme reports whether the forms fs and gs in n variables define the same closed subscheme of P^(n-1) over Q.
func SameSubscheme(n int, fs, gs []groebner.Poly) bool {
    return slices.EqualFunc(Saturate(n, fs), Saturate(n, gs), equal)
}
```

::: example ex:prj-saturate (三个理想)
在$k[x, y, z]$中令$I_1 = (x)$、$I_2 = (x^2, xy, xz)$和$I_3 = (x^2, xy)$。手工计算：$I_2 = S_+I_1$，所以$I_2$的饱和理想是$(x)$。理想$I_3$是饱和的。程序给出相同的结果。因此$I_1$和$I_2$定义直线$x = 0$，而$I_3$定义不同的闭子概形，即点$(0 : 0 : 1)$处带幂零函数的直线。商空间的维数也说明同样的事：

| 次数 | $0$ | $1$ | $2$ | $3$ | $4$ | $5$ |
|---|---|---|---|---|---|---|
| $k[x, y, z]/I_1$ | $1$ | $2$ | $3$ | $4$ | $5$ | $6$ |
| $k[x, y, z]/I_2$ | $1$ | $3$ | $3$ | $4$ | $5$ | $6$ |
| $k[x, y, z]/I_3$ | $1$ | $3$ | $4$ | $5$ | $6$ | $7$ |

前两行从次数$2$起一致，正如@thm:prj-saturation的第3部分所述。三个希尔伯特多项式分别为$d + 1$、$d + 1$和$d + 2$。
:::

$\mathbb{P}^3$中的两个二次曲面表明，方程可以定义比预期更多的对象。对于理想$(xz - y^2, xw - yz)$，程序添加$y^2w - yz^2 = y(yw - z^2)$。因此，在这两个二次曲面的公共零点上，有$y = 0$或$yw = z^2$。第二种情形是三次扭曲线；第一种情形还给出直线$x = y = 0$。

希尔伯特多项式相等不足以保证闭子概形相等：理想$(x)$和$(y)$就有相同的希尔伯特多项式。若$I \subseteq I'$，则已足够。此时所有足够大次数下的商维数相同，所以$I$和$I'$在这些次数上一致，于是可以用@thm:prj-saturation。

::: check chk:prj-computing
1. 对$(0 : -6/5 : 4)$按@alg:prj-clear操作。
2. 在$k[x, y]$中计算$I = (x^2, xy)$的$(I : x^\infty)$和$(I : y^\infty)$，然后求饱和。
3. 在$k[x, y]$中对$(x^3, y^5)$运行@alg:prj-saturate，会得到什么？为什么？
4. 对于$k[x, y, z]$中的理想$I = (x, y)$、$(x^2, y)$和$(x)$，若把$I$换成$S_+I$，哪一个的饱和会改变？
:::
