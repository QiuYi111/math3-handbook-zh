---
title: 包 gf
---

第6至13章的程序使用`examples/D5/gf`中的 Go 包`gf`。其域至多有$2^{16}$个元素。

## 元素与多项式

$\mathbb{F}_{p^m}$中的元素是$0$到$p^m - 1$之间的整数。它在$p$进制下的各位数字是一个次数小于$m$的多项式的系数，常数项是最后一位数字。

- `New(p, mod)`构造不可约多项式在$\mathbb{F}_p$上的域，`Of(q)`选取本原多项式。
- `Add`、`Sub`、`Mul`、`Inv`、`Div`、`Pow`、`Trace`、`Exp`、`Log`和`Zech`用于元素运算，`Root(n)`的阶为$n$。
- `Poly`按常数项在前的方式列出系数。`PolyMul`、`PolyDivMod`、`PolyGCD`、`Euclid`、`Eval`、`Interpolate`、`Chien`和`Roots`可用于多项式运算。
- `Primitive`、`MinPoly`、`Cosets`和`Fourier`是本章的其他算法。

## 测验考查的内容

这些测试把该包与 A5 的表格$\mathbb{F}_{16}$和$\mathbb{F}_9$比较。它们还检查本章中的数值，以及在随机输入上的变换和@prop:ffc-euclid-degrees。对$q = 2, 3, 4, 5$以及每个与$q$互素、分裂域至多有$2^{16}$个元素的$n \le 63$，相应极小多项式的乘积为$x^n - 1$。

## 本章未涉及的内容

正规基由一个元素的所有共轭组成，因此映射$a \mapsto a^q$只是轮换坐标。Lidl 和 Niederreiter [@lidl1997]讨论了正规基。对于大到无法用表格表示的域，需要其他快速乘法方法。

::: check chk:ffc-package
1. 在$\mathbb{F}_9 = \mathbb{F}_3[x]/(x^2 + x + 2)$中，哪个整数表示$2x + 1$？
2. 为什么`Of(256)`不返回 AES 的域？
:::
