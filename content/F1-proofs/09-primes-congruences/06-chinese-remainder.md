---
title: 中国剩余定理
---

一位妇女有一篮鸡蛋。每次 3 个 3 个地拿出来，剩下 2 个。每次 5 个 5 个地拿出来，剩下 3 个。篮里可能有多少个鸡蛋？试试除以 5 余 3 的数：3、8、13、18，等等。它们除以 3 的余数依次是 0、2、1、0，等等。所以 8 个鸡蛋可以，$8 + 15 = 23$、$38$以及每个满足$\equiv 8 \pmod{15}$的数也都可以。这两个条件合起来，恰好说明在模 15 下只有一个答案。

## 两个同余式同时成立

::: theorem thm:chinese-remainder (中国剩余定理)
设$m, n \geq 1$，且$\gcd(m, n) = 1$。设$a$和$b$为整数。那么存在整数$x$，使得
$$ x \equiv a \pmod{m} \quad \text{and} \quad x \equiv b \pmod{n} . $$
如果$x'$是另一个这样的整数，那么$x' \equiv x \pmod{mn}$。所以满足$0 \leq x < mn$的解$x$恰好只有一个。
:::

::: proof
由贝祖等式（@thm:bezout），存在整数$u$和$v$，使得$um + vn = 1$。那么$vn = 1 - um \equiv 1 \pmod{m}$且$vn \equiv 0 \pmod{n}$。同样地，$um \equiv 0 \pmod{m}$且$um \equiv 1 \pmod{n}$。令
$$ x = a \cdot vn + b \cdot um . $$
模$m$时，这个数是$a \cdot 1 + b \cdot 0 = a$；模$n$时，它是$a \cdot 0 + b \cdot 1 = b$。

为证明唯一性，设$x'$是另一个解。那么$m \mid x' - x$，并且$n \mid x' - x$。由于$\gcd(m, n) = 1$，可得$mn \mid x' - x$（@cor:div-coprime-product）。
:::

::: lean thm:chinese-remainder
:::

这是**中国剩余定理**。它的名称来自目前已知最早的一类问题，见于中国著作《孙子算经》。该书成书于3世纪到5世纪之间。对于鸡蛋问题，$m = 3$，$n = 5$，且$2 \cdot 3 + (-1) \cdot 5 = 1$，因此$u = 2$，$v = -1$。证明如下
$$ x = 2 \cdot (-1) \cdot 5 + 3 \cdot 2 \cdot 3 = -10 + 18 = 8 . $$
@fig:crt-grid展示了$m = 3$和$n = 5$的完整图景。把0到14的每个数，放进用它除以3的余数所对应的行、用它除以5的余数所对应的列。每个格子恰好放一个数。这正是定理所说的内容。

::: figure fig:crt-grid {fig=f1-crt-grid width=0.55}
0到14的数字排成网格，按模3的余数分行，按模5的余数分列。从$x$走到$x + 1$，就是向下一行、向右一列，到边缘后绕回另一边。这条路经过全部15个格子，每个格子只经过一次。有颜色的格子里是8，也就是鸡蛋问题的答案。
:::

证明也是一个算法：运行扩展欧几里得算法求出$u$和$v$，然后计算$x$。在 Go 中：

```go file=examples/F1/crt/crt.go region=crt
// Solve returns the x with 0 <= x < m*n, x = a mod m and x = b mod n. The
// moduli must be coprime, with m, n >= 1; ok is false when gcd(m, n) != 1.
// With u*m + v*n = 1 from the extended algorithm, the number v*n is 1 mod m
// and 0 mod n, and u*m is 0 mod m and 1 mod n. So a*v*n + b*u*m works.
func Solve(a, m, b, n int64) (x int64, ok bool) {
    g, u, v := extendedGCD(m, n)
    if g != 1 {
        return 0, false
    }
    x = mod(a*v, m)*n + mod(b*u, n)*m
    return x % (m * n), true
}
```

对同余式的个数作归纳，该定理可以推广到多于两个同余式的情形。

::: corollary cor:pc-crt-many (几个同余式)
设$n_1, \dots, n_k \geq 1$两两互素，也就是说，对$i \neq j$，有$\gcd(n_i, n_j) = 1$。那么对任意整数$a_1, \dots, a_k$，同余式$x \equiv a_i \pmod{n_i}$有公共解，且这个解在模$n_1 n_2 \cdots n_k$下唯一。
:::

::: proof
对$k$作归纳。$k = 1$时显然成立。当$k \geq 2$时，由归纳假设，前$k - 1$个同余式有一个解$y$，它在模$N = n_1 \cdots n_{k-1}$下唯一。因此，$x$满足全部$k$个同余式，当且仅当$x \equiv y \pmod{N}$且$x \equiv a_k \pmod{n_k}$。对于$N$的每个素因子，都有某个$n_i$被它整除，其中$i < k$，所以这个素因子不整除$n_k$。因此$\gcd(N, n_k) = 1$，而@thm:chinese-remainder给出一个解，该解在模$N n_k$下唯一。
:::

::: example ex:pc-sunzi (孙子问题)
孙子问：一个数除以3余2，除以5余3，除以7余2。前两个条件给出$x \equiv 8 \pmod{15}$，和鸡蛋问题一样。现在试$8, 23, 38, \dots$模7：$8 \equiv 1$，并且$23 \equiv 2$。所以$x \equiv 23 \pmod{105}$。23就是孙子给出的答案。
:::

## 再看欧拉函数

有了这个定理，$\varphi$就容易计算了。在@fig:crt-grid中，数$x$与15互素，当且仅当它与3、5都互素。也就是说，当且仅当它所在的行不是第0行，且所在的列不是第0列。这样的格子有$2 \cdot 4 = 8$个，所以$\varphi(15) = 8 = \varphi(3) \varphi(5)$。

::: proposition prop:pc-phi-multiplicative (一个乘积的欧拉函数)
如果 $\gcd(m, n) = 1$，那么 $\varphi(mn) = \varphi(m) \varphi(n)$。
:::

::: proof
把每个满足$0 \leq x < mn$的$x$对应到数对$(x \bmod m, x \bmod n)$。由@thm:chinese-remainder，这是到所有满足$0 \leq r < m$和$0 \leq s < n$的数对$(r, s)$的一一对应。数$x$与$mn$互素，当且仅当它与$m$、$n$都互素，因为一个素数整除$mn$，当且仅当它整除$m$或$n$（@thm:euclid-lemma）。另外，$\gcd(x, m) = \gcd(x \bmod m, m)$（@lem:gcd-step）。所以，这个一一对应正好把与$mn$互素的$x$对应到这样的数对：$r$与$m$互素，且$s$与$n$互素。这样的数对有$\varphi(m) \varphi(n)$个。
:::

对于素数幂$p^k$，1到$p^k$中与$p^k$不互素的数是$p$的倍数，共有$p^{k-1}$个。所以$\varphi(p^k) = p^k - p^{k-1}$。利用这个命题，可以由$n$的因式分解算出$\varphi(n)$。例如$\varphi(100) = \varphi(4) \varphi(25) = 2 \cdot 20 = 40$。对于两个不同的素数$p$和$q$，
$$ \varphi(pq) = (p - 1)(q - 1) . $$
这一情形是下一节的基础。

::: pitfall pit:pc-crt-coprime
该定理要求模数互素。同余式$x \equiv 1 \pmod{4}$和$x \equiv 2 \pmod{6}$没有公共解：第一个使$x$为奇数，第二个使$x$为偶数。当模数不互素时，即使解存在，也只在模最小公倍数下唯一，而不是在模乘积下唯一。另外，去掉条件后，$\varphi(mn) = \varphi(m) \varphi(n)$不再成立：$\varphi(4) = 2$，但$\varphi(2) \varphi(2) = 1$。
:::

::: check chk:pc-crt
1. 解$x \equiv 1 \pmod{4}$和$x \equiv 2 \pmod{5}$。
2. 求最小的正整数$x$，使得它除以2、3、4、5和6的余数都是1，且是7的倍数。
3. 用另一种方法计算$\varphi(100)$，即数出从1到100中不能被2或5整除的数的个数。
:::
