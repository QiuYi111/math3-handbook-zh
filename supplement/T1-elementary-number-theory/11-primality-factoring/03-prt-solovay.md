---
title: Solovay-Strassen 检验
---

Euler 判别法（@thm:qres-euler-criterion）给出的检验比费马定理更精细。对于奇素数$n$和$\gcd(a, n) = 1$，
$$
a^{(n-1)/2} \equiv \left(\frac{a}{n}\right) \pmod n .
$$
对于奇合数$n$，右侧仍可作为雅可比符号（@def:rcp-jacobi）理解，而@alg:rcp-jacobi无须分解$n$就能用二次互反律计算它。若同余式成立，则称单位$a$是$n$的一个欧拉说谎者。1977 年的**索洛韦–施特拉森检验**随机选取底数$a$，一旦$\gcd(a, n) > 1$或该同余式不成立，就回答“合数”[@solovay1977]。

```go file=examples/T1/primality/primality.go region=solovay
// Euler reports whether the odd n >= 3 passes the Solovay-Strassen test to
// the base a, that is, whether a^((n-1)/2) ≡ (a/n) (mod n) with the Jacobi
// symbol (a/n), and (a/n) is not 0.
func Euler(n, a uint64) bool {
    j := qres.Jacobi(a, n)
    x := modarith.PowMod(a, (n-1)/2, n)
    return (j == 1 && x == 1) || (j == -1 && x == n-1)
}
```

把该同余式两边平方，就得到$a^{n-1} \equiv 1$，所以每个欧拉骗子也是费马骗子。好处在于，没有任何合数能骗过所有底数。

::: proposition prop:prt-solovay (欧拉骗子至多占一半)
设$n$为奇合数。则模$\varphi(n)/2$的单位中，欧拉骗子至多有$n$个。
:::

::: proof
先设存在某个单位$b$不是欧拉说谎者。若$a$是说谎者，则由$(ab)^{(n-1)/2} \equiv \left(\frac{a}{n}\right) b^{(n-1)/2}$和$\left(\frac{ab}{n}\right) = \left(\frac{a}{n}\right)\left(\frac{b}{n}\right)$可得@prop:rcp-jacobi-rules。由于$\left(\frac{a}{n}\right) = \pm 1$，乘积$ab$不是说谎者。于是$a \mapsto ab$把说谎者一一映入其他单位，故说谎者至多占单位的一半。

剩下的是找出$b$。先设$p^e$恰好整除$n$，其中$e \geq 2$。由@thm:ord-which-n，模$g$存在一个原根$p^e$，其阶为$p^{e-1}(p - 1)$。由@thm:zn-crt-map，存在$b$满足$b \equiv g \pmod{p^e}$和$b \equiv 1 \pmod{n/p^e}$。若$b$是说谎者，则$b^{n-1} \equiv 1 \pmod n$，从而$p^{e-1}(p - 1) \mid n - 1$和$p \mid n - 1$，矛盾。

否则$n$无平方因子，且$n = pm$，其中$p$为素数，$m \geq 3$与$p$互素。设$c$是模$p$的二次非剩余，并选取$b \equiv c \pmod p$和$b \equiv 1 \pmod m$。则$\left(\frac{b}{n}\right) = \left(\frac{c}{p}\right)\left(\frac{1}{m}\right) = -1$。若$b$是说谎者，则$b^{(n-1)/2} \equiv -1 \pmod m$。但$b \equiv 1 \pmod m$给出$b^{(n-1)/2} \equiv 1 \pmod m$，且由$m \geq 3$得$1 \not\equiv -1$。
:::

因此，对合数$n$，每轮回答“很可能是素数”的概率至多为$1/2$；进行$t$轮独立检验后，概率至多为$2^{-t}$。对 561，有 320 个费马说谎者单位，但只有 80 个欧拉说谎者。底数 2 是其中之一，因为$2^{280} \equiv 1$，且由$561 \equiv 1 \pmod 8$得$\left(\frac{2}{561}\right) = 1$。下一节的检验不用雅可比符号，说谎的次数也更少。

::: check chk:prt-solovay
1. 已知$5^{280} \equiv 67 \pmod{561}$，证明 5 不是 561 的欧拉说谎者。
2. 证明对每个奇数$n \equiv 1 \pmod 4$，$1$和$n - 1$都是欧拉说谎者。
3. 为什么当$\left(\frac{a}{n}\right) = 0$时，检验必须拒绝这个底数，即使$a^{(n-1)/2} \equiv 0 \pmod n$？试试$n = 9$和$a = 3$。
:::
