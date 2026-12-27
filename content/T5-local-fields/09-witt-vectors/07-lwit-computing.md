---
title: 使用威特向量进行计算
---

在$W_n(\mathbb{F}_q)$中相加有两种方法。一种用多项式$S_i$，另一种通过 Teichmüller 数字。前者对每个环$A$都适用，后者更快。

## 多项式

::: algorithm alg:lwit-polynomials (用于一种运算的多项式)
1. 给定一个素数$p$，一个长度$N$和一个多项式$\Phi \in \mathbb{Z}[X, Y]$
2. 对于$n = 0, \dots, N - 1$：计算$r = \Phi(w_n(X_0, \dots, X_n), w_n(Y_0, \dots, Y_n)) - \sum_{i < n} p^i\Phi_i^{p^{n - i}}$
3. 将$r$的每个系数除以$p^n$，把结果记为$\Phi_n$；若有余数，就与@thm:lwit-integral矛盾。
4. 输出 $\Phi_0, \dots, \Phi_{N - 1}$
:::

```go file=examples/T5/witt/witt.go region=polynomials
// Structure returns f_0, ..., f_(size-1) with w_n(f) = phi(w_n(X), w_n(Y)).
func Structure(p, size int, phi func(x, y Poly) Poly) ([]Poly, error) {
    var x, y, f []Poly
    for n := 0; n < size; n++ {
        x, y = append(x, X(n)), append(y, Y(n))
        r := phi(Ghost(p, n, x), Ghost(p, n, y))
        r.AddTo(Ghost(p, n, f), big.NewInt(-1)) // f has only n entries here
        q := big.NewInt(int64(pow(p, n)))
        for m, a := range r {
            b, rest := new(big.Int).QuoRem(a, q, new(big.Int))
            if rest.Sign() != 0 {
                return nil, fmt.Errorf("witt: %v is not divisible by %v", a, q)
            }
            r[m] = b
        }
        f = append(f, r)
    }
    return f, nil
}
```

这里`Ghost(p, n, f)`是$w_n(f_0, \dots, f_n)$，一个缺失的$f_n$算作$0$。结果有多大？给变量$X_i$和$Y_i$赋予权重$p^i$。一个单项式的权重是其各个因式的权重之和。

::: proposition prop:lwit-weight ($S_n$的权重与次数) {lean="none: the proof is long and is left to a later pass"}
所有形如$S_n$的单项式具有权重$p^n$。对于$n \geq 1$，$S_n$中$X_0^{p^n - 1}Y_0$的系数是$-1$。因此$S_n$的次数为$p^n$。
:::

::: proof
我们对$n$用归纳法，且$S_0 = X_0 + Y_0$。多项式$w_n(X_0, \dots, X_n)$和$w_n(Y_0, \dots, Y_n)$只有权为$p^n$的单项式。$S_i^{p^{n - i}}$对$i < n$也一样，因为$S_i$的权是$p^i$。所以对$p^nS_n$也成立。

对于系数，令$X_i = Y_i = 0$，其中$i \geq 1$，并在模$Y_0^2$下计算。由第一部分，对$i \geq 1$，$S_i$在模$Y_0^2$下变为$c_iX_0^{p^i - 1}Y_0$。没有含$X_0^{p^i}$的项，因为$S_i(X; 0) = X_i$。对$1 \leq i < n$，幂$S_i^{p^{n - i}}$在模$Y_0^2$下为$0$。@eq:lwit-integral剩下的是
$$ X_0^{p^n} + p^nX_0^{p^n - 1}Y_0 + p^nc_nX_0^{p^n - 1}Y_0 \equiv X_0^{p^n} \pmod{Y_0^2} . $$
因此 $c_n = -1$。这些变量的权重至少为 $1$，所以权重为 $p^n$的单项式次数不超过 $p^n$。
:::

每步中次数乘以$p$。项数增长快得多，如@fig:lwit-growth所示。当$p = 5$时，多项式$S_0, S_1, S_2$分别有$2$项、$6$项和$134$项。系数也增大：在$S_3$中，当$p = 3$时，最大系数的绝对值是$735103$。

::: figure fig:lwit-growth {fig=t5-lwit-growth width=0.8}
$S_n$的项数（系数在$\mathbb{Z}$中），以对数刻度表示。当$p = 2$且$n = 0, \dots, 5$时，项数为$2, 3, 8, 40, 454, 12576$。当$p = 3$且$n = 0, \dots, 3$时，项数为$2, 4, 24, 640$。在这种刻度下，固定的增长倍数对应一条直线上的点。这里点向上弯。
:::

## Teichmüller 数字

设$q = p^f$，$\mathbb{F}_q = \mathbb{F}_p[z]/(\bar g)$，其中$\bar g$是首一不可约多项式，并设$g \in \mathbb{Z}[z]$是首一提升。则$\mathcal{O} = \mathbb{Z}_p[z]/(g)$是未分歧扩张$K_f$的整数环，而$\mathcal{O}/p^n\mathcal{O}$是系数在$\mathbb{Z}/p^n$中的多项式环。由@cor:lwit-unramified，它等于$W_n(\mathbb{F}_q)$。同构由@eq:lwit-teichmuller-series给出。

::: algorithm alg:lwit-add (按位相加$W_n(\mathbb{F}_q)$)
1. 给定 $x, y \in W_n(\mathbb{F}_q)$
2. 计算$\mathcal{O}/p^n\mathcal{O}$中的$s = \sum_{i < n} [x_i^{1/p^i}]\,p^i + \sum_{i < n} [y_i^{1/p^i}]\,p^i$
3. 对$i = 0, \dots, n - 1$：令$a_i$为$s$模$p$的类，并把$s$替换为$(s - [a_i])/p$
4. 输出$(a_0, a_1^p, \dots, a_{n - 1}^{p^{n - 1}})$
:::

在第3步中，除法前，元素$s$已知到模$p^{n - i}$；除法后，已知到模$p^{n - i - 1}$。这足以确定剩下的数字。代表元$[a]$的求法如@thm:lcdv-teichmuller所示：任取一个提升，再取它的$n - 1$次幂的$q$次方。根$x_i^{1/p^i}$是$x_i$的幂，因为弗罗贝尼乌斯映射的$f$次幂在$\mathbb{F}_q$上是恒等映射。

```go file=examples/T5/witt/witt.go region=add
// Value is the element of O with the components x: the sum of the terms
// p^i * [x_i^(1/p^i)].
func (r *Ring) Value(x Vec) []int {
    s := make([]int, r.F)
    for i := r.N - 1; i >= 0; i-- {
        for j, c := range r.Teichmuller(r.frob(x[i], -i)) {
            s[j] = r.mod(r.P*s[j]+c, r.M)
        }
    }
    return s
}

// Components is the inverse of Value: it splits off one digit at a time.
func (r *Ring) Components(s []int) Vec {
    x := make(Vec, r.N)
    s = append([]int(nil), s...)
    for i := range x {
        a := make([]int, r.F)
        for j := range a {
            a[j] = s[j] % r.P
        }
        x[i] = r.frob(a, i)
        for j, c := range r.Teichmuller(a) {
            s[j] = r.mod(s[j]-c, r.M) / r.P
        }
    }
    return x
}
```

和是两值的和的`Components`，积是它们积的`Components`。一个和需要$3n$个代表元。每个代表元需要做$n - 1$次指数为$q$的幂运算，即在$\mathcal{O}/p^n\mathcal{O}$中约做$n f\log_2 p$次平方。所以计算量只随$n$的幂增长，而$S_n$的次数已经是$p^n$。

::: example ex:lwit-both-ways (一种和的两种方法)
设$p = 2$，$\mathbb{F}_4 = \{0, 1, \omega, \omega^2\}$。我们计算$W_3(\mathbb{F}_4)$中的$(1, 0, 0) + (\omega, 0, 0)$。

*用多项式。* 我们有$S_0 = 1 + \omega = \omega^2$和$S_1 = -1 \cdot \omega = \omega$。如果除$X_0$和$Y_0$外的变量都取$0$，那么
$$ S_2 = - X_0^3Y_0 - 2X_0^2Y_0^2 - X_0Y_0^3 , $$ {#eq:lwit-s-two-short}
如@exr:lwit-s-two中所见。其值为$\omega + \omega^3 = \omega + 1 = \omega^2$。所以和是$(\omega^2, \omega, \omega^2)$。

*用数字。* 在$\mathcal{O} = \mathbb{Z}_2[\omega]$中，两数之和为$1 + \omega = -\omega^2$。模$8$，它为$7\omega^2 = \omega^2 + 2\omega^2 + 4\omega^2$，而$\omega^2$是 Teichmüller 代表元。数字是$a_0 = a_1 = a_2 = \omega^2$。分量是$\omega^2$、$(\omega^2)^2 = \omega$和$(\omega^2)^4 = \omega^2$。
:::

::: check chk:lwit-computing
1. 在$P_n$的一个单项式中，只取$X_i$这些因子。它们合起来的权是多少？
2. 对$W_2(\mathbb{F}_3)$中的$(2, 0) + (2, 0)$执行@alg:lwit-add的第2至第4步。
3. 为何@alg:lwit-add的输出不依赖于提升$g$的选择？
:::
