---
title: 提升指数
---

当$n$为奇数时，$2^n + 1$含有多少个因数 3？写成$2^n + 1 = 2^n - (-1)^n$。这里$3 = 2 - (-1)$，结果恰好是$1 + v_3(n)$，其中$v_p(m)$是$p$在$m$中的指数（@def:cheb-valuation）。@fig:oly-lte对$n \leq 40$检验了这一结论。一般的规律称为**提升指数引理**。

::: theorem thm:oly-lte (升幂引理)
设$p$为奇素数，$a$和$b$为整数，满足$p \mid a - b$且$p \nmid ab$。则对每个$n \geq 1$，
$$
v_p(a^n - b^n) = v_p(a - b) + v_p(n) .
$$
:::

::: proof
记$a^n - b^n = (a - b) S_n$，其中$S_n = a^{n-1} + a^{n-2} b + \cdots + b^{n-1}$。分两种情形求$v_p(S_n)$。

若$p \nmid n$：由于$a \equiv b \pmod p$，$S_n$的$n$项每一项都$\equiv b^{n-1}$，所以$S_n \equiv n b^{n-1} \not\equiv 0 \pmod p$，从而$v_p(S_n) = 0$。

若$n = p$：令$a = b + t$，其中$p \mid t$。由二项式定理，$a^j \equiv b^j + j t b^{j-1} \pmod{p^2}$，因为其余各项都含$t^2$。对$S_p$的各个项$a^j b^{p-1-j}$求和，得
$$
S_p \equiv p b^{p-1} + t b^{p-2} (0 + 1 + \cdots + (p - 1)) = p b^{p-1} + t b^{p-2} \cdot p \cdot \tfrac{p - 1}{2} \pmod{p^2} .
$$
因为$p$是奇数，$\frac{p-1}{2}$是整数，所以最后一项既是$pt$的倍数，也是$p^2$的倍数。因此$S_p \equiv p b^{p-1} \pmod{p^2}$，且$v_p(S_p) = 1$。

所以，当$p \nmid n$时$v_p(a^n - b^n) = v_p(a - b)$，且$v_p(a^p - b^p) = v_p(a - b) + 1$。一般地，记$n = p^k m$，其中$p \nmid m$。数对$a^{p^j}, b^{p^j}$仍满足假设，于是对$j = 0, \dots, k - 1$先用情形$n = p$，再用情形$p \nmid m$，使$v_p(a - b)$增加$k = v_p(n)$。
:::

::: figure fig:oly-lte {fig=t1-oly-lte width=0.85}
柱状图是$v_3(2^n - (-1)^n)$（$n = 1, \dots, 40$），由整数直接算得。点是$1 + v_3(n)$，与引理的预测一致，其中$a = 2$、$b = -1$，且$v_3(a - b) = 1$。在$n = 27$处的柱子达到 4。
:::

步骤$n = p$是@prop:ord-lift-step的另一种写法。对$p = 2$它不成立，因为$3^2 - 1 = 8$含有三个因数 2，而不是$v_2(3 - 1) + v_2(2) = 2$。偶数情形多出一项。

::: theorem thm:oly-lte-two ($p = 2$的引理)
设$a$和$b$为奇数。若$n$为奇数，则$v_2(a^n - b^n) = v_2(a - b)$。若$n$为偶数，则
$$
v_2(a^n - b^n) = v_2(a - b) + v_2(a + b) + v_2(n) - 1 .
$$
:::

奇数情形与上面的证明相同，因为这时$S_n$是$n$个奇数项之和。@exr:oly-lte-two利用因式分解$a^{2m} - b^{2m} = (a^m - b^m)(a^m + b^m)$证明偶数情形。例如，对奇数$n$有$v_2(3^n - 1) = 1$，对偶数$n$有$v_2(3^n - 1) = v_2(n) + 2$。

## 应用引理

这个引理把整除性问题转化为指数的比较。由$n$个数字 1 组成的数$R_n = 11\ldots1$，等于$(10^n - 1)/9$。取$a = 10$、$b = 1$、$v_3(10 - 1) = 2$，引理给出$v_3(10^n - 1) = 2 + v_3(n)$，因此$v_3(R_n) = v_3(n)$。于是$3^k \mid R_n$当且仅当$3^k \mid n$。例如$R_9 = 111111111 = 3^2 \cdot 37 \cdot 333667$。

该引理还给出模素数幂的阶。设$p$为奇数，$p \nmid a$，设$d$为$a$模$p$的阶，且$s = v_p(a^d - 1)$。要使幂$a^n$满足$p^k \mid a^n - 1$，需要$d \mid n$，此时$v_p(a^n - 1) = s + v_p(n/d)$。所以当$k \geq s$时，$a$模$p^k$的阶是$d p^{k-s}$。取$a = 2$和$p = 3$，有$d = 2$和$s = v_3(3) = 1$，所以 2 的阶是$2 \cdot 3^{k-1} = \varphi(3^k)$，且 2 是 3 的每个幂次模的原根。

下面的 Go 函数会在所有小规模情形下比较引理的两边，如@alg:oly-lte-check所示。测试在$p \leq 11$、$|a|, |b| \leq 20$、$n \leq 30$的范围内运行，共 26280 种情形，并针对@thm:oly-lte-two形式的$p = 2$进行测试。

::: algorithm alg:oly-lte-check (验证引理)
1. 给定$a$、$b$、$n$的范围以及奇素数$p$
2. 对每一个$a$、$b$，满足$p \mid a - b$和$p \nmid ab$，以及每一个$n$
3. | 只要可能，就除以$p$，计算$v_p(a^n - b^n)$
4. | 若与$v_p(a - b) + v_p(n)$不同，则报告$(a, b, n, p)$
:::

```go file=examples/T1/olympiad/olympiad.go region=lte-check
// LTE compares the two sides of the lifting the exponent lemma for an odd
// prime p with p | a - b and p ∤ ab: it returns v_p(a^n - b^n) and
// v_p(a - b) + v_p(n). The lemma says that they are equal.
func LTE(a, b int64, n int, p int64) (left, right int) {
    left = V(diff(a, b, n), p)
    right = V(big.NewInt(a-b), p) + V(big.NewInt(int64(n)), p)
    return left, right
}

// LTETwo does the same for p = 2, with a and b odd and n even: the right
// side is v_2(a - b) + v_2(a + b) + v_2(n) - 1.
func LTETwo(a, b int64, n int) (left, right int) {
    left = V(diff(a, b, n), 2)
    right = V(big.NewInt(a-b), 2) + V(big.NewInt(a+b), 2) + V(big.NewInt(int64(n)), 2) - 1
    return left, right
}
```

::: check chk:oly-lte
1. 求$v_7(8^{49} - 1)$和$v_5(6^{100} - 1)$。
2. 利用@thm:oly-lte-two求$v_2(5^{12} - 1)$，并通过因式分解$5^{12} - 1 = 244140624$进行验证。
3. 为什么@thm:oly-lte需要$p \nmid ab$？试试$p = 3$、$a = 6$、$b = 3$、$n = 3$。
:::
