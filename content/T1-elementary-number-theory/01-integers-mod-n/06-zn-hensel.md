---
title: 提升到素数幂
---

由@prop:zn-root-count可知，$f$模$n$的根来自模素数幂$p^k$在$n$中的根。本节通过逐个考察$p$的一个素数幂，找出这些根中来自模$p$的根。

## 再高一步

取 $x^2 \equiv 2 \pmod 7$。它的根是 3 和 4，因为 $9 = 7 + 2$和$16 = 14 + 2$。模 49 的一个根必须是模 7 的根，因此它具有形式 $3 + 7t$或$4 + 7t$。尝试 $3 + 7t$：
$$ (3 + 7t)^2 - 2 = 7 + 42t + 49t^2 \equiv 7(1 + 6t) \pmod{49} . $$
这在模 49 下等于 0 当且仅当 $1 + 6t \equiv 0 \pmod 7$，即 $t \equiv 1$。因此 10 是模 49 的一个根，而且确实 $100 - 2 = 98 = 2 \cdot 49$。对 $t$ 的条件是线性的，其系数 6 是在 $x = 3$ 处的导数 $2x$。这种情况一般都成立。

对于一个整数系数的多项式$f(x) = \sum c_k x^k$，其导数是$f'(x) = \sum k c_k x^{k-1}$，同样具有整数系数。二项式定理给出，对于整数$a$和$h$，
$$ f(a + h) = f(a) + h f'(a) + h^2 g(a, h) , $$
其中$g$是关于$a$和$h$的整系数多项式。无需除法，因此该公式对每一个$n$都成立。

::: theorem thm:zn-hensel (亨泽尔提升)
设$p$为素数，$f$是整系数多项式，$j \geq 1$，且$f(a) \equiv 0 \pmod{p^j}$，其中$p \nmid f'(a)$。那么，在满足$0 \leq t < p$的$p$个类$a + t p^j$中，恰有一个是$f$模$p^{j+1}$的根。它为
$$ t \equiv -\frac{f(a)}{p^j} \cdot f'(a)^{-1} \pmod p . $$
因此，对于每个$k \geq 1$，每个满足$p \nmid f'(a)$的模$p$的根$a$，都与模$p^k$的某个根同余，且该根唯一。
:::

::: proof
写$f(a) = c p^j$，放$h = t p^j$。由于$2j \geq j + 1$，$p^{j+1}$整除$h^2$，且上面的公式给出
$$ f(a + t p^j) \equiv p^j (c + t f'(a)) \pmod{p^{j+1}} . $$
这等于0当且仅当 $c + t f'(a) \equiv 0 \pmod p$。由于 $f'(a)$在模 $p$下是单位，因此 @thm:zn-linear-congruence在模 $p$下恰好给出一个 $t$，即题中所述的根。新根 $a + t p^j$满足 $f'(a + t p^j) \equiv f'(a) \not\equiv 0 \pmod p$，所以可以从 $j = 1$重复此步骤直到 $j = k - 1$。一个模 $p^k$下同余于 $a$模 $p$的根，可约化为每个模 $p^j$下的根，且满足 $j < k$，因此正是这些步骤所生成的根。
:::

这一步称为**Hensel提升**。一个满足$a$且$p \nmid f'(a)$的根是模$p$的单根。定理说明，一个单根可以恰好提升为模每个$p$的幂的唯一一个根。其在$p$-进数中的形式称为Hensel引理。

::: algorithm alg:zn-hensel (提升一个基本根)
1. 给定$f$，一个素数$p$，一个模$p$的$a$的$f$的根，且$p \nmid f'(a)$，以及$k \geq 1$
2. 设$u$为$f'(a)$对$p$的逆元，且设$q = p$
3. 重复 $k - 1$ 次
4. | 计算$c = f(a)/q$，对$p$取模
5. | 将$a$替换为$a + q \cdot (-c u \bmod p)$，并将$q$替换为$qp$
6. 返回 $a$，模 $p^k$下等于给定 $a$ 模 $p$ 的 $f$ 的根
:::

算法保持$u$不变，因为新根的$f'$模$p$同余于$f'(a)$。在 Go 包中，逆元由@sec:zn-computing的`Inverse`给出，`Eval`计算$f(a)$模$pq$的值。

```go file=examples/T1/modarith/modarith.go region=hensel
    q := p // a is a root of f modulo q = p^j
    for j := 1; j < k; j++ {
        c := Eval(f, a, q*p) / q // f(a) ≡ c·q (mod pq)
        t := MulMod(p-c, u, p)   // t ≡ -c / f'(a) (mod p)
        a += t * q               // a root modulo pq
        q *= p
    }
    return a, true
```

::: example ex:zn-hensel-two (2 模 $7^4$的平方根)
对$f(x) = x^2 - 2$和$a = 3$，$f'(3) = 6 \equiv -1$，所以$u = -1$，$t \equiv c$。第一步：$c = 7/7 = 1$，所以$a = 3 + 7 = 10$。第二步：$f(10) = 98 = 2 \cdot 49$，所以$a = 10 + 2 \cdot 49 = 108$。第三步：$f(108) = 11662 = 34 \cdot 343$，且$34 \equiv 6$，所以$a = 108 + 6 \cdot 343 = 2166$。确实，$2166^2 - 2 = 1954 \cdot 2401$。在七进制中，这些根依次为$(3)_7$、$(13)_7$、$(213)_7$和$(6213)_7$：每一步都在左边添一位数字，如@fig:zn-hensel-tree所示。
:::

::: figure fig:zn-hensel-tree {fig=t1-zn-hensel-tree width=0.9}
$x^2 \equiv 2$模$7$、$7^2$、$7^3$和$7^4$的根，在七进制中。每个模$7^j$的根恰好有一个模$7^{j+1}$的后代，通过添加一位新数字得到。根3发展为10、108和2166，根4发展为39、235和235，其新增数字为0。两个模$7^k$的根相加得$7^k$。
:::

## 导数等于 0 时

若$p \mid f'(a)$，证明显示$f(a + t p^j) \equiv f(a) \pmod{p^{j+1}}$对每一个$t$成立。因此，要么所有$p$类$a + t p^j$都是模$p^{j+1}$的根，当$p^{j+1} \mid f(a)$时，要么一个都不是。根可能相乘或消失。

::: example ex:zn-hensel-singular (模 16 下 1 的平方根)
对于$f(x) = x^2 - 1$和$p = 2$，$f'(x) = 2x$总是偶数。模 8 的根是 1、3、5 和 7。由于$f(1) = 0$和$f(7) = 48$是 16 的倍数，根 1 和 7 分别给出模 16 下的$1, 9$和$7, 15$。由于$f(3) = 8$和$f(5) = 24$不是 16 的倍数，根 3 和 5 什么也给不出。所以$x^2 \equiv 1 \pmod{16}$又有四个根：1、7、9 和 15。
:::

现在我们可以数一数$x^2 \equiv 1$的根。对于奇素数$p$，根$\pm 1$都是单根，因为$f'(\pm 1) = \pm 2$。所以模每个$p^k$有两个根。模$2^k$时，当$k = 1$、$k = 2$和$k \geq 3$时，分别有 1 个、2 个和 4 个根（@exr:zn-square-roots-of-one）。由@prop:zn-root-count可知，$N(n)$是 2 的幂，而@fig:zn-root-counts给出了$n \leq 100$时的取值。

::: figure fig:zn-root-counts {fig=t1-zn-root-counts width=0.95}
$N(n)$是$x^2 \equiv 1 \pmod n$在$2 \leq n \leq 100$中根的个数。在$n$中，每个奇素数幂使这个数加倍；$n$中 2 的幂使它乘以 1、2 或 4。最大值 8 出现在 24、40、48、56、60、72、80、84、88 和 96 处。
:::

::: check chk:zn-hensel
1. 把$x^2 + 1 \equiv 0 \pmod 5$的根 2 提升为模 25 的根。
2. 求$x^2 \equiv 1 \pmod{36}$的根。
3. 为什么 Hensel 提升不能从$x^2 \equiv 0 \pmod p$的根 0 开始？
:::
