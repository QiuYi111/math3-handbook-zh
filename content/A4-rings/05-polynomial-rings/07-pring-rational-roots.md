---
title: 有理根
---

S17 的有理根定理说，整系数多项式的有理根$p/q$若写成最简形式，则$p \mid a_0$且$q \mid a_n$（@thm:rrt-rational-root）。S17 通过消去分母并使用欧几里得引理来证明。这里同样的结论可由高斯引理推出，而且对每个唯一分解整环都成立。

## 一般唯一分解整环上的定理

和前面一样，设$R$是唯一分解整环，且$K = \operatorname{Frac} R$。$K$中每个元素都能写成$a/b$，其中$a, b \in R$且$\gcd(a, b) \sim 1$：任取一个分数，约去分子和分母的最大公因数即可。

::: corollary cor:pring-rational-roots (分式域中的根)
设$f = a_0 + a_1 x + \dots + a_n x^n$在$R[x]$中，其中$n \geq 1$且$a_n \neq 0$。设$a/b \in K$是$f$的根，其中$a, b \in R$且$\gcd(a, b) \sim 1$。则$a \mid a_0$且$b \mid a_n$。特别地，当$f$是首一多项式时，$f$在$K$中的每个根都在$R$中。
:::

::: proof
由域$K$上的因式定理@prop:pring-factor-theorem，$x - a/b$整除$f$于$K[x]$，所以$bx - a$也整除。多项式$bx - a$是本原的，因为其系数的最大公因数为$1$。由@lem:pring-divides-primitive，$f = (bx - a) g$在$R[x]$中以$g = c_0 + \dots + c_{n-1} x^{n-1}$表示。比较首项系数和常数项：$a_n = b c_{n-1}$与$a_0 = -a c_0$。因此$b \mid a_n$且$a \mid a_0$。若$f$是首一多项式，则$b \mid 1$，所以$b$是单位，$a/b \in R$成立。
:::

::: lean cor:pring-rational-roots
:::

对于$R = \mathbb{Z}$，这就是@thm:rrt-rational-root，而首一情形是@cor:rrt-monic。这里的证明不用不等式，也不用欧几里得引理，只用高斯引理，所以对$F[t]$也成立。

::: example ex:pring-rational-roots (不存在的根)
1. $x^2 - 2$的有理根如果是整数，这是因为该多项式是首一的；而这样的根必须整除$2$。$\pm 1$和$\pm 2$都不是根，所以$\sqrt 2$是无理数。同样的论证说明，对每个不是平方数的正整数$m$，$\sqrt m$都是无理数。
2. 设$R = \mathbb{Q}[t]$，且$f = x^2 - t$在$R[x]$中。若$f$在$K = \mathbb{Q}(t)$中有根，那它就是一个多项式$r(t)$，满足$r^2 = t$。那么$2 \deg r = 1$，这是不可能的。所以$t$在$\mathbb{Q}(t)$中没有平方根。
:::

## 求出所有有理根

在$\mathbb{Z}$上，该定理给出有限的候选列表。若$a_0 = 0$，则$0$是根，我们就把$f$除以能整除它的$x$的最高次幂。此后$a_0 \neq 0$，每个有理根都是$\pm p/q$，其中$p$是$a_0$的正因数，$q$是$a_n$的正因数。

::: algorithm alg:pring-rational-roots (求整系数多项式的全部有理根)
1. 如果$a_0 = 0$
2. | 记录根$0$
3. | $f \gets f / x^k$，其中$x^k$是整除$f$的$x$的最高次幂
4. 对$a_0$的每个正因数$p$
5. | 对$a_n$的每个正因数$q$，满足$\gcd(p, q) = 1$
6. | | 对$\{1, -1\}$中的每个符号$s$
7. | | | 若$f(sp/q) = 0$，记录根$sp/q$
8. 按递增顺序返回记录的根。
:::

每个根只记录一次，因为每个最简分数在第4步到第6步中只出现一次。需要测试的值的个数最多是$a_0$的因数个数与$a_n$的因数个数之积的两倍。程序通过试除到平方根来找出因数，系数较小时很快。系数较大时，困难的一步是分解$a_0$和$a_n$。

```go file=examples/A4/zpoly/zpoly.go region=roots
// RationalRoots returns the distinct rational roots of f in increasing
// order. By the rational root theorem, a root p/q in lowest terms of a
// polynomial with a_0 != 0 has p | a_0 and q | a_n. A factor x^k of f gives
// the root 0 and is removed first. It panics when f is the zero polynomial.
func RationalRoots(f Poly) []*big.Rat {
    if f.IsZero() {
        panic("zpoly: every number is a root of the zero polynomial")
    }
    var roots []*big.Rat
    k := 0
    for f.c[k].Sign() == 0 {
        k++
    }
    if k > 0 {
        roots = append(roots, new(big.Rat))
        f = Poly{f.c[k:]} // f / x^k
    }
    a0, an := f.c[0], f.Lead()
    g := new(big.Int)
    for _, p := range divisors(a0) {
        for _, q := range divisors(an) {
            if g.GCD(nil, nil, p, q).Cmp(big.NewInt(1)) != 0 {
                continue // p/q is not in lowest terms
            }
            for _, s := range []int64{1, -1} {
                r := new(big.Rat).SetFrac(new(big.Int).Mul(p, big.NewInt(s)), q)
                if f.EvalRat(r).Sign() == 0 {
                    roots = append(roots, r)
                }
            }
        }
    }
    sort.Slice(roots, func(i, j int) bool { return roots[i].Cmp(roots[j]) < 0 })
    return roots
}
```

::: example ex:pring-rational-roots-run (搜索的一次运行)
设$f = 6x^3 - 5x^2 - 2x + 1$。这里$a_0 = 1$且$a_3 = 6$，所以$p = 1$且$q \in \{1, 2, 3, 6\}$，共有八个候选值$\pm 1, \pm \tfrac12, \pm \tfrac13, \pm \tfrac16$（@fig:pring-rational-roots）。它们的值为
$$ f(1) = 0, \quad f(\tfrac13) = 0, \quad f(-\tfrac12) = 0 , $$
其余五个值都不为零。三次多项式最多有三个根（@thm:pring-roots），所以这些就是全部根。由因式定理和高斯引理，因式$x - 1$、$3x - 1$和$2x + 1$在$\mathbb{Z}[x]$中都整除$f$，并且
$$ 6x^3 - 5x^2 - 2x + 1 = (x - 1)(3x - 1)(2x + 1) . $$
测试程序构造已知一次因式$qx - p$的乘积，再乘以$x^2 + 1$，并检查搜索是否恰好找到根$p/q$。
:::

::: figure fig:pring-rational-roots {fig=a4-pring-rational-roots width=0.9}
$6x^3 - 5x^2 - 2x + 1$的有理根的八个候选值$\pm 1, \pm \tfrac12, \pm \tfrac13, \pm \tfrac16$，标在数轴上，下方是该多项式的图象。其中三个候选值$-\tfrac12$、$\tfrac13$和$1$是根，画成实心点；其余五个画成空心点。
:::

::: check chk:pring-rational-roots
1. 列出$2x^3 + x^2 - 2x - 1$的有理根的候选值，并求出根。
2. 证明$x^3 + x + 1$没有有理根。
3. 证明 $\sqrt[3]{5}$ 是无理数。
:::
