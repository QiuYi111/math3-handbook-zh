---
title: 解答
---

> 本节为节选，部分内容未收录。

## 自我检验

::: answer chk:eccr-dlp
1. 斜率为 $(3 \cdot 0 + 1)/(2 \cdot 1) = 1/2 \equiv 51$，因为 $2 \cdot 51 = 102 \equiv 1$。于是 $x = 51^2 = 2601 \equiv 76$ 和 $y = 51(0 - 76) - 1 = -3877 \equiv 62$。所以 $2(0, 1) = (76, 62)$，也就是 $5G = 2 \cdot 55G$。
2. Eve 看到$E$、$G$、$A$和$B$。她看不到$a$、$b$或$K$。
3. 她会计算$K = bA = 11(11, 38)$。这个点就是 Alice 通过$6B$得到的同一个点$66G = (32, 28)$。
:::

::: answer chk:eccr-scalar
1. $13 = 1101_2$，所以这些倍点是 1、2、3、6、12、13。这需要 3 次倍点和 2 次加法，与@prop:eccr-double-add-cost中的说法一致：$L = 4$，$s = 3$。
2. 仿射点是$(53/2^2, 62/2^3)$。这里模 101 有$4^{-1} = 76$和$8^{-1} = 38$，因为$304 = 3 \cdot 101 + 1$。所以$x = 53 \cdot 76 = 4028 \equiv 89$和$y = 62 \cdot 38 = 2356 \equiv 33$。
3. $6 = 110_2$。配对依次是$(0, 1)$，然后数字 1 对应$(1, 2)$；数字 1 对应$(3, 4)$，数字 0 对应$(6, 7)$。
:::













::: answer chk:eccr-ecpp
1. $10631^{1/4} \approx 10.15$，所以$(10631^{1/4} + 1)^2 \approx 124.4$。因为定理有这样的要求，素数 197 更大。
2. 证明用到$P' \bmod p$的阶恰好是$q$，这由$P' \bmod p \neq O$和$q(P' \bmod p) = O$得出。对合数$q$，其阶可能只是$q$的一个较小真除数。
3. 该定理通过模$N$的计算来验证条件，任何人都可以复核。如何找到$m$，在证明中不起作用。
:::

::: answer chk:eccr-ecdsa
1. $h + rd = 50 + 793 = 843 \equiv 42 \pmod{89}$。然后$49 \cdot 42 = 2058 = 23 \cdot 89 + 11$，所以$s = 11$。
2. $w = s^{-1}$将不存在。另外，$s = 0$意味着$h + rd \equiv 0$，这会泄露$d = -h/r$，所以签名者绝不发送它。

:::

::: answer chk:eccr-link-d12
1. 令$u = \ln x$。然后$\ln L_x[1/2, c] = c\sqrt{u \ln u}$。当固定的$k$和$\epsilon > 0$给定后，有$c\sqrt{u \ln u}/(k \ln u) \to \infty$和$c\sqrt{u \ln u}/(\epsilon u) \to 0$，其中$u \to \infty$。

:::

## 习题

::: solution exr:eccr-f5-five
对于$2P$，斜率为$(3 \cdot 0 + 1)/2 = 3$，因为$2 \cdot 3 = 6 \equiv 1$。然后 $x = 9 \equiv 4$ 和 $y = 3(0 - 4) - 1 = -13 \equiv 2$，所以 $2P = (4, 2)$。对于$4P$，斜率为$(3 \cdot 16 + 1)/4 = 49/4 \equiv 4/4 = 1$。然后 $x = 1 - 8 \equiv 3$ 和 $y = 1 \cdot (4 - 3) - 2 \equiv 4$，所以 $4P = (3, 4)$。对于$5P = 4P + P$，斜率为$(1 - 4)/(0 - 3) = 1$。然后 $x = 1 - 3 - 0 \equiv 3$ 和 $y = 1 \cdot (3 - 3) - 4 \equiv 1$，所以 $5P = (3, 1)$。检验：$27 + 3 + 1 = 31 \equiv 1 = 1^2$。
:::

::: solution exr:eccr-binary-100
$100 = 1100100_2$。在首位数字之后，$R = P$。这些数字$1, 0, 0, 1, 0, 0$依次给出$2P, 3P$，然后$6P$，然后$12P$，然后$24P, 25P$，然后$50P$，然后$100P$。即 6 次倍点和 2 次加法。这里$L = 7$和$s = 3$，所以@prop:eccr-double-add-cost给出$L - 1 = 6$和$s - 1 = 2$。
:::

::: solution exr:eccr-toy-exchange
由@exr:eccr-f5-five得$A = 2G = (4, 2)$和$B = 4G = (3, 4)$。Alice 计算$2B$：斜率为$(3 \cdot 9 + 1)/8 = 28/8 \equiv 3/3 = 1$，所以$x = 1 - 6 \equiv 0$和$y = 1 \cdot (3 - 0) - 4 \equiv 4$。共享点是$(0, 4)$。Bob 得到$4A = 8G$，并且$8G = -G = (0, 4)$，因为$G$的阶为 9。
:::

::: solution exr:eccr-jacobian
取$X = 91$、$Y = 1$、$Z = 1$：得$S = 4 \cdot 91 = 364 \equiv 61$和$M = 3 \cdot 91^2 + 1 = 24844 \equiv 99$。然后得到$X' = 99^2 - 122 = 9679 \equiv 84$、$Y' = 99(61 - 84) - 8 = -2285 \equiv 38$和$Z' = 2$。现在得到$2^{-1} = 51$、$51^2 \equiv 76$和$51^3 \equiv 38$。所以$x = 84 \cdot 76 = 6384 \equiv 21$和$y = 38 \cdot 38 = 1444 \equiv 30$。这就是$4G = (21, 30)$。
:::

::: solution exr:eccr-lean-gcd
策略`norm_num`有一个扩展，可对具体数字求`Nat.gcd`的值。

```lean
import Mathlib.Tactic.NormNum.GCD

/-- The factor 599 of 455839 = 599 * 761, as a gcd. -/
example : Nat.gcd 455839 1198 = 599 := by norm_num
```

这里$1198 = 2 \cdot 599$和$455839 = 599 \cdot 761$，所以最大公因数是 599，这是一个真因数。在图@fig:eccr-ecm中，分母 315074 起着 1198 的作用：它是$2 \cdot 263 \cdot 599$，且它与$n$的最大公因数是 599。
:::













::: solution exr:eccr-ladder-cost
无论$n$是多少，阶梯法对 256 个数字都做一次加法和一次倍点，所以共 512 次运算。在第一遍中$R_0 = O$，数字是首位的 1，所以加法$R_0 + R_1 = P$是平凡的，但倍点$2R_1 = 2P$并不是。$s - 1$次加法。在最好情况下$s = 1$，它做 255 次运算。平均情况下$s - 1 \approx 127.5$，所以约 383 次。最坏情况下$s = 256$，它做 510 次运算。倍点-加法法只在数字为 1 时做加法，所以运行时间会泄露数字 1 的个数，每一步的时间则会泄露各个数字。阶梯法对每个数字做同样的工作。
:::



















::: solution exr:eccr-ladder-proof
在第一遍之前，$(R_0, R_1) = (O, P) = (m_LP, (m_L + 1)P)$。假设在针对$d_i$的那一遍之前，有$R_0 = m_{i+1}P$和$R_1 = (m_{i+1} + 1)P$，并记起$m_i = 2m_{i+1} + d_i$。如果$d_i = 0$，该遍给出$2R_0 = 2m_{i+1}P = m_iP$和$R_0 + R_1 = (2m_{i+1} + 1)P = (m_i + 1)P$。如果$d_i = 1$，它给出$R_0 + R_1 = (2m_{i+1} + 1)P = m_iP$和$2R_1 = (2m_{i+1} + 2)P = (m_i + 1)P$。由归纳法，该断言在每一遍之后都成立。在最后一遍之后，$R_0 = m_0P = nP$。$L$遍中的每一遍都做一次加法和一次倍点。
:::











::: solution exr:eccr-ecdsa-proof
因为$N$是素数，且$1 \leq s < N$，所以$s$模$N$可逆。由$s \equiv k^{-1}(h + rd)$，得到$k \equiv s^{-1}(h + rd) = wh + wrd \equiv u_1 + u_2d \pmod N$。因为$G$的阶为$N$，
$$ X = u_1G + u_2Q = u_1G + u_2dG = (u_1 + u_2d)G = kG . $$
因为$1 \leq k < N$，且$N$是$G$的阶，所以$X = kG \neq O$和$x(X) \bmod N = x(kG) \bmod N = r$成立。另外，由签名步骤得$1 \leq r, s < N$。所以签名通过验证。
:::
















