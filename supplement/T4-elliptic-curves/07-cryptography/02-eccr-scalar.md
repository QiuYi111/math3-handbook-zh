---
title: 快速计算倍点
---

本章的每个协议都要用约 256 位的$n$计算倍点$nP$。将$P$自身相加$n - 1$次是不可行的。T1 的反复平方（@alg:zn-power-mod）可沿用到曲线上，用倍点代替平方。

## 倍点–相加

把$n = (d_{L-1} d_{L-2} \dots d_0)_2$写成二进制，用$d_{L-1} = 1$表示，所以$L$是$n$的二进制位数。

::: algorithm alg:eccr-double-add (倍点–相加)
输入：椭圆曲线上的点$P$和整数$n \geq 1$，其二进制数字为$d_{L-1} \dots d_0$。

1. 置$R \leftarrow P$。
2. 对于$i = L - 2, L - 3, \dots, 0$：置$R \leftarrow 2R$，然后，如果$d_i = 1$，置$R \leftarrow R + P$。
3. 返回$R$。
:::

::: proposition prop:eccr-double-add-cost (倍点–相加的代价)
设$n \geq 1$有$L$个二进制数字，其中$s$个为 1。那么@alg:eccr-double-add经过$L - 1$次倍点和$s - 1$次加法返回$nP$。总共使用至多$2(L - 1) \leq 2 \log_2 n$次群运算。
:::

::: proof
设$m_i = (d_{L-1} \dots d_i)_2$为由开头各位数字直到$d_i$所构成的数。于是$m_{L-1} = 1$和$m_i = 2m_{i+1} + d_i$。经过第 1 步后，$R = m_{L-1}P$。如果在遍历$i$之前$R = m_{i+1}P$，那么此后$R = (2m_{i+1} + d_i)P = m_iP$。所以结果是$m_0P = nP$。这$L - 1$轮遍历中，每轮翻倍一次，并且开头一位之后的每个数字 1 都加一次。最后$s - 1 \leq L - 1$和$2^{L-1} \leq n$。
:::

其证明是@prop:zn-power-cost的证明，只需改用求和代替求积。@fig:eccr-double-add追踪$n = 89$。

::: figure fig:eccr-double-add {fig=t4-eccr-double-add width=0.95}
$89 = 1011001_2$的倍加算法。在开头一位之后，六个数字中的每一位都给出一次翻倍（D），并且每个数字 1 还给出一次对$P$的加法（A）。保存在$R$中的$P$的倍数依次经过 1、2、4、5、10、11、22、44、88、89：六次翻倍和三次加法。
:::

对于一个随机的 256 位$n$，大约一半的数字是 1。因此$nP$大约需要 255 次翻倍和 128 次加法。下面是 Go 语言中的算法。函数`Add`是@sec:eccr-ecm的加法，在域上它就是群运算。

```go file=examples/T4/ecc/scalar.go region=double-add
// DoubleAdd is nP for n >= 0, by doubling and adding along the binary
// digits of n from the left. It also returns the number of doublings and
// the number of additions it made.
func DoubleAdd(E *Curve, n *big.Int, P Point) (Point, int, int, error) {
    if n.Sign() == 0 {
        return E.O(), 0, 0, nil
    }
    R, dbl, add := P, 0, 0 // the leading digit 1 gives R = P
    for i := n.BitLen() - 2; i >= 0; i-- {
        var err error
        if R, err = Add(E, R, R); err != nil {
            return R, dbl, add, err
        }
        dbl++
        if n.Bit(i) == 1 {
            if R, err = Add(E, R, P); err != nil {
                return R, dbl, add, err
            }
            add++
        }
    }
    return R, dbl, add, nil
}
```

## 带符号数字

在曲线上，减法的代价与加法相同，因为$-(x, y) = (x, y')$且$y' = -y$。因此数字可以是$-1$、$0$和$1$。带符号二进制展开式$n = \sum_i d_i 2^i$，其中$d_i \in \{-1, 0, 1\}$，驱动同一个循环，而在$d_i = -1$时为$R \leftarrow R - P$。

有用的展开式中没有两个相邻的非零数字。它就是非相邻形式，并且数字从右端开始产生。如果$n$是偶数，该数字为 0。如果$n$是奇数，该数字为$d = 2 - (n \bmod 4)$，即 1 或$-1$。在这两种情形下，都用$(n - d)/2$替换$n$，然后继续：
$$ d = \begin{cases} 0 , & n \text{ even} , \\ 2 - (n \bmod 4) , & n \text{ odd} , \end{cases} \qquad n \leftarrow \frac{n - d}{2} . $$ {#eq:eccr-naf}
对于奇数$n$，对$d$的选择使$n - d$能被 4 整除。因此下一位为 0，并且没有两个非零数字相邻。

对于$n = 255 = 11111111_2$，普通的倍加算法需要 7 次翻倍和 7 次加法。带符号形式是$255 = 2^8 - 1$，因此需要 8 次翻倍和一次减法。对于$n = 1000$，二进制形式有六个数字 1，而带符号形式$2^{10} - 2^5 + 2^3$有三个非零数字。

每个非零数字之后都跟着一个强制的 0。在其余位置，随机的$n$以概率$1/2$给出非零数字。因此一个非零数字之后平均跟着一个强制的 0，并且在下一个非零数字之前还有一个 0。每三个数字中有一个非零数字，而普通二进制为每两个数字中有一个。对于 256 位的$n$，这意味着大约 85 次加法代替 128 次。

## 不用除法的坐标

@prop:glaw-formulas的仿射公式中的每次加法都需要在$\mathbb{F}_p$中进行一次求逆。用扩展欧几里得算法求逆比乘法慢许多倍。射影坐标可去掉求逆，如第 1 章所述：一个点是一个三元组$(X : Y : Z)$，并且$Z = 0$是点$O$。

常见的选择给坐标赋予不同的权重。在雅可比坐标中，满足$Z \neq 0$的三元组$(X : Y : Z)$代表仿射点$(X/Z^2, Y/Z^3)$。满足$u \neq 0$的三元组$(u^2X : u^3Y : uZ)$代表同一个点，并且$y^2 = x^3 + ax + b$变为$Y^2 = X^3 + aXZ^4 + bZ^6$。对于满足$Y \neq 0$的点，令
$$ S = 4XY^2 , \quad M = 3X^2 + aZ^4 , \quad X' = M^2 - 2S , \quad Y' = M(S - X') - 8Y^4 , \quad Z' = 2YZ . $$ {#eq:eccr-jacobian-double}
于是$2(X : Y : Z) = (X' : Y' : Z')$。为验证这一点，令$x = X/Z^2$和$y = Y/Z^3$。切线斜率为$(3x^2 + a)/(2y) = M/Z'$，且$2x = 8XY^2/Z'^2$。所以$x(2P) = (M^2 - 2S)/Z'^2$，而$y(2P)$的公式以同样的方式得到。

在$\mathbb{F}_{101}$上的曲线$y^2 = x^3 + x + 1$上，对点$G = (8 : 4 : 1)$做运算，@eq:eccr-jacobian-double给出$S = 512 \equiv 7$、$M = 193 \equiv 92$、$X' \equiv 67$、$Y' \equiv 7$和$Z' = 8$。回到仿射坐标，得到$x = 67/64 \equiv 67 \cdot 30 \equiv 91$和$y = 7/512 \equiv 7/7 = 1$。这就是$2G = (91, 1)$，最后只需求一次逆，而不用每一步都求一次逆。

在$\mathbb{F}_p$中，按@eq:eccr-jacobian-double翻倍需要少量乘法和平方，一次加法则需要再多几次。在$nP$的整个计算中，最后的一次求逆代替了数百次求逆。

## 蒙哥马利阶梯

倍加算法只对数字 1 执行加法。窥探者测量每一步的耗时或功耗，就能读出秘密$n$的数字。蒙哥马利阶梯对每个数字做同样的工作 [@montgomery1987]。

::: algorithm alg:eccr-ladder (蒙哥马利阶梯)
输入：一个点$P$和一个整数$n \geq 1$，其二进制数字为$d_{L-1} \dots d_0$。

1. 令$R_0 \leftarrow O$和$R_1 \leftarrow P$。
2. 对于$i = L - 1, L - 2, \dots, 0$：如果$d_i = 0$，令$(R_0, R_1) \leftarrow (2R_0, R_0 + R_1)$；如果$d_i = 1$，令$(R_0, R_1) \leftarrow (R_0 + R_1, 2R_1)$。
3. 返回$R_0$。
:::

**蒙哥马利阶梯**维护两个寄存器，它们的差始终为$P$。

::: proposition prop:eccr-ladder-correct (阶梯是正确的)
令$m_i = (d_{L-1} \dots d_i)_2$，并令$m_L = 0$。按数字$d_i$执行完第 2 步后，$R_0 = m_iP$且$R_1 = (m_i + 1)P$。因此@alg:eccr-ladder返回$nP$，恰好经过$L$次加法和$L$次翻倍。
:::

其证明是@exr:eccr-ladder-proof。证明依赖$m_i = 2m_{i+1} + d_i$，它说明两种情形下如何保持这对相邻倍数。@fig:eccr-ladder追踪$n = 11$。

::: figure fig:eccr-ladder {fig=t4-eccr-ladder width=0.85}
$11 = 1011_2$的阶梯。两个寄存器保存$P$的相邻倍数$(m, m + 1)$：开始时为$(0, 1)$，然后为$(1, 2)$、$(2, 3)$、$(5, 6)$和$(11, 12)$。数字 0 对$R_0$翻倍，数字 1 对$R_1$翻倍；另一个寄存器接收它们的和。
:::

```go file=examples/T4/ecc/scalar.go region=ladder
// Ladder is nP for n >= 0 by the Montgomery ladder. Every digit of n costs
// one addition and one doubling, whatever its value, and R1 - R0 = P
// before and after each step.
func Ladder(E *Curve, n *big.Int, P Point) (Point, error) {
    R0, R1 := E.O(), P
    for i := n.BitLen() - 1; i >= 0; i-- {
        var err error
        if n.Bit(i) == 0 {
            if R1, err = Add(E, R0, R1); err == nil {
                R0, err = Add(E, R0, R0)
            }
        } else {
            if R0, err = Add(E, R0, R1); err == nil {
                R1, err = Add(E, R1, R1)
            }
        }
        if err != nil {
            return R0, err
        }
    }
    return R0, nil
}
```

该清单展示的是各步骤的顺序，而不是受保护的实现：按数字分支以及域运算也必须以固定时间运行。固定的差$R_1 - R_0 = P$还有第二种用途。在曲线$By^2 = x^3 + Ax^2 + x$上，$R_0 + R_1$的$x$坐标可由$R_0$、$R_1$和$P$的$x$坐标得到。因此阶梯可以只运行在$x$坐标上@montgomery1987。@sec:eccr-ecdsa中的 Curve25519 正是为此而构造的。

::: check chk:eccr-scalar
1. 列出倍加算法针对$n = 13$所经过的$P$的倍数，并数出翻倍和加法的次数。
2. 证明$\mathbb{F}_{101}$上的曲线$y^2 = x^3 + x + 1$上的雅可比点$(53 : 62 : 2)$是$3G = (89, 33)$。
3. 运行$n = 6$的阶梯，并列出各对$(m, m + 1)$。
:::
