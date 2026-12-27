---
title: 勒让德符号与欧拉准则
---

兰兰将问题“$a$模$p$是否为平方？”的答案写成一个数。

::: definition def:qres-legendre (勒让德符号)
设 $p$ 为奇素数，$a$ 为整数。$a$ 模 $p$ 的**勒让德符号**是
$$
\left(\frac{a}{p}\right) = \begin{cases} 1 & \text{if } a \text{ is a quadratic residue modulo } p, \\ -1 & \text{if } a \text{ is a quadratic nonresidue modulo } p, \\ 0 & \text{if } p \mid a. \end{cases}
$$
:::

这个符号不是分数，读作“$a$的$p$”。它只取决于$a \bmod p$。借助它，同余式$x^2 \equiv a \pmod p$模$p$恰有$1 + \left(\frac{a}{p}\right)$个解，由@prop:qres-half可知：是二次剩余时有两个解，是非剩余时没有解，而当$p \mid a$时有一个解$x \equiv 0$。

要根据定义计算一个符号，我们必须寻找平方根。欧拉发现了一个仅涉及一次幂的判别法，现在称为**欧拉准则**。

::: theorem thm:qres-euler-criterion (欧拉准则)
设$p$为奇素数，$a$为整数。则
$$
\left(\frac{a}{p}\right) \equiv a^{(p-1)/2} \pmod p.
$$
:::

::: proof
若$p \mid a$，则两边都是$\equiv 0$。设$p \nmid a$，并令$b = a^{(p-1)/2}$。由费马小定理，$b^2 = a^{p-1} \equiv 1$，所以由@prop:qres-half，有$b \equiv 1$或$b \equiv -1$。若$a \equiv x^2$是二次剩余，则$b \equiv x^{p-1} \equiv 1$。因此，这$(p - 1)/2$个二次剩余都是$x^{(p-1)/2} - 1$的根。由@thm:zn-lagrange可知，这个多项式模$p$至多有$(p - 1)/2$个根，所以二次非剩余不是它的根。对于二次非剩余$a$，就有$b \not\equiv 1$，从而$b \equiv -1$。
:::

这个证明没有用到原根。利用原根$g$，准则也可以看得很清楚：$g^{(p-1)/2} \equiv -1$，因为它的平方是 1 且它不是 1，所以$(g^k)^{(p-1)/2} \equiv (-1)^k$。按@prop:qres-even-index所说，当$k$为偶数时它是$1$，当$k$为奇数时它是$-1$。@fig:qres-euler展示了模 11 下的这一准则。

::: figure fig:qres-euler {fig=t1-qres-euler width=0.7}
模 11 的欧拉准则。对每个$a$，杆的高度表示$a^5 \bmod 11$，它是$1$或$10 \equiv -1$。杆在 1、3、4、5 和 9 处升高，这些是模 11 的平方数。
:::

::: example ex:qres-euler-19 (5 是模 19 的平方数吗？)
我们用反复平方的方法计算$5^9 \bmod 19$：$5^2 = 25 \equiv 6$，$5^4 \equiv 36 \equiv 17$和$5^8 \equiv 289 \equiv 4$。所以$5^9 = 5^8 \cdot 5 \equiv 20 \equiv 1$，且$\left(\frac{5}{19}\right) = 1$。确实$9^2 = 81 = 4 \cdot 19 + 5$。欧拉准则说明根存在，但没有给出这个根；@sec:qres-roots找到了它。
:::

@prop:qres-even-index的规则合并为一个公式。

::: proposition prop:qres-multiplicative (勒让德符号是乘法的。)
设$p$为奇素数，$a$、$b$为整数。则
$$
\left(\frac{ab}{p}\right) = \left(\frac{a}{p}\right) \left(\frac{b}{p}\right),
$$
并且当$a \equiv b \pmod p$时，$\left(\frac{a}{p}\right) = \left(\frac{b}{p}\right)$。另外$\sum_{a=0}^{p-1} \left(\frac{a}{p}\right) = 0$。
:::

::: proof
由欧拉准则，公式两边都模$p$同余于$\equiv (ab)^{(p-1)/2} = a^{(p-1)/2} b^{(p-1)/2}$。两边都属于$0, 1, -1$，而模$p \geq 3$同余的两个这样的数相等。第二个结论成立，因为符号只取决于$a$所在的类。由@prop:qres-half，和式中有$(p - 1)/2$项等于 1，有$(p - 1)/2$项等于$-1$。
:::

所以，乘积的符号等于各符号的乘积，因此只需知道$\left(\frac{q}{p}\right)$对$q = -1$和素数$q$的取值。例如，$\left(\frac{12}{13}\right) = \left(\frac{4}{13}\right) \left(\frac{3}{13}\right) = \left(\frac{3}{13}\right)$，因为对$p \nmid b$，有$\left(\frac{b^2}{p}\right) = 1$。而$\left(\frac{3}{13}\right) = 1$，因为$3^6 = 729 = 56 \cdot 13 + 1$。第四章用二次互反律计算素数$q$的$\left(\frac{q}{p}\right)$。用单位来表述，这个命题说的是：$a \mapsto \left(\frac{a}{p}\right)$把模$p$的单位映射到$\{1, -1\}$，并且保持乘积。

## 一个算法

欧拉准则提供了一种无需查表也无需搜索的算法。

::: algorithm alg:qres-legendre (勒让德符号由欧拉准则给出)
1. 给定一个奇素数 $p$ 和一个整数 $a$
2. 用反复平方的方法计算 $r = a^{(p-1)/2} \bmod p$
3. 若$r = 0$，返回 0；若$r = 1$，返回 1；否则$r = p - 1$，并返回$-1$
:::

耗费一个幂次，约需$2 \log_2 p$次模$p$的乘法（@prop:zn-power-cost）。包`qres`使用了包`modarith`的`PowMod`来实现它。

```go file=examples/T1/qres/qres.go region=legendre
    r := modarith.PowMod(a%p, (p-1)/2, p) // Euler's criterion
    switch r {
    case 0:
        return 0
    case 1:
        return 1
    }
    return -1 // r = p - 1
```

这些测试对 Go 库中的 `Legendre` 与 `big.Jacobi` 进行对比，适用于所有 $a$ 和所有素数 $p < 2000$，并验证一半的单位是剩余类。第四章提供了一种更快的方法，无需取幂，其运作方式类似于欧几里得算法。

::: check chk:qres-euler
1. 使用欧拉准则计算 $\left(\frac{2}{7}\right)$、$\left(\frac{3}{7}\right)$ 和 $\left(\frac{6}{7}\right)$，并验证乘积法则。
2. 由$\left(\frac{2}{13}\right) = -1$和$\left(\frac{5}{13}\right) = -1$计算$\left(\frac{10}{13}\right)$。
3. 计算$\left(\frac{50}{13}\right)$和$\left(\frac{-36}{17}\right)$，尽可能少算。
:::
