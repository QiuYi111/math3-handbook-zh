---
title: 算法
---

该定理表明，有限个符号就能决定这个问题。本节中我们把它变成两个程序。第一个程序判断一个形式有没有有理零点。第二个程序求一条二次曲线上的零点。

## 判定

::: algorithm alg:lhmk-decide (有没有有理零点？)
输入：整数$a_1, \dots, a_n$，都不等于$0$。输出：如果$Q = \langle a_1, \dots, a_n \rangle$在$\mathbb{Q}$上有零点，输出“是”；否则输出一个位$v$，使$Q$在它那里没有零点。

1. 若$n = 1$，回答“否”，任取一个位都行。
2. 如果所有$a_i$同号，回答“否”，位取$\infty$。
3. 若$n \geq 5$，回答“是”。
4. 对$p = 2$，以及每个整除某个$a_i$的奇素数$p$：在$\mathbb{Q}_p$上计算$d(Q)$和$\varepsilon_p(Q)$，并使用@thm:lqfm-isotropy。如果$Q$在$\mathbb{Q}_p$中没有零点，回答“否”，位取$p$。
5. 回答“是”。
:::

不是对角形的形式，先用@thm:form-orthogonal-basis化成对角形。再乘平方数，使它变成整数。

为什么答案是对的？回答“否”总是对的，因为有有理零点就说明在每个位都有零点。设回答“是”。若$n \geq 5$，这是@cor:lhmk-meyer。若$n = 3$和$n = 4$，对第4步没有检查的每个素数，这个形式都是单位形式，所以由@prop:lqfm-unimodular它在那里有零点。然后用@thm:lhmk-hasse-minkowski。若$n = 2$，第4步以外的素数不能自动保证。但由第2步知$-a_1a_2$为正，由第4步知它在每个素数$p$处的赋值为偶数。所以它是平方数。

@fig:lhmk-decision给出了各秩的计算过程。

::: figure fig:lhmk-decision {fig=t5-lhmk-decision width=0.95}
按秩$n$的判定。秩增大时，条件的个数减少。从秩$5$起，只剩下实位。
:::

当$n = 3$时，由@cor:lhmk-one-place可以跳过一位。好的选择是最大的素数。当$n \geq 5$时，不必分解任何数。

程序使用了第11章的程序包`hilbert`中的函数`Isotropic`。

```go file=examples/T5/hasse/hasse.go region=decide
// Decide says if the form with the entries a has a zero over Q. If not, then
// it also returns a place where the form has no zero.
func Decide(a []int64) (ok bool, place int64) {
    n, positive := len(a), 0
    for _, c := range a {
        if c > 0 {
            positive++
        }
    }
    if positive == 0 || positive == n {
        return false, hilbert.Inf
    }
    if n >= 5 {
        return true, 0
    }
    for _, p := range badPrimes(a) {
        if !hilbert.Isotropic(a, p) {
            return false, p
        }
    }
    return true, 0
}
```

## 二次曲线的零点

现在设$n = 3$。我们对方程配方，写成
$$ z^2 = ax^2 + by^2 $$ {#eq:lhmk-normal-form}
其中平方自由整数$a$和$b$，如@eq:lqfm-ternary所示。对$5x^2 + 7y^2 = 13z^2$，我们乘以$13$，得到$(13z)^2 = 65x^2 + 91y^2$。下一个算法的思想源自勒让德。如果$b$不小，就把它换成一个更小的数$b_1$。$(a, b_1)$的零点会给出$(a, b)$的零点。

::: algorithm alg:lhmk-conic (二次曲线上的下降法)
输入：平方自由整数$a$和$b$，都不等于$0$。输出：@eq:lhmk-normal-form的一个零点$(x, y, z)$，或者“无”。

1. 如果$\lvert a \rvert > \lvert b \rvert$，交换$a$和$b$，最后再交换$x$和$y$。
2. 若$a = 1$，返回$(1, 0, 1)$。若$b = 1$，返回$(0, 1, 1)$。若$a = b = -1$，返回“无”。
3. 寻找整数$t$，使$t^2 \equiv a \pmod b$且$\lvert t \rvert \leq \frac{\lvert b \rvert}2$。如果不存在这样的$t$，返回“无”。
4. 写出$t^2 - a = b\,b_1m^2$，使用平方自由整数$b_1$和$m \geq 1$。
5. 用这个算法求$z^2 = ax^2 + b_1y^2$的一个零点$(x_1, y_1, z_1)$。如果不存在，返回“无”。
6. 返回：$x = z_1 + tx_1$，$y = b_1my_1$，$z = tz_1 + ax_1$。
:::

::: proposition prop:lhmk-conic (下降法是正确的) {lean="none: this library has no descent on conics yet"}
@alg:lhmk-conic在有限步后停止。如果它返回一个三元组，那么这个三元组是$z^2 = ax^2 + by^2$的一个零点。如果它返回“无”，那么就存在位$v$，使$(a, b)_v = -1$。
:::

::: proof
*它会停止。* 第2步后我们有$\lvert a \rvert \leq \lvert b \rvert$和$\lvert b \rvert \geq 2$。第4步中，数$t^2 - a$不是$0$，因为$a$是平方自由的，且不等于$1$。所以
$$ 1 \leq \lvert b_1 \rvert \leq \frac{t^2 + \lvert a \rvert}{\lvert b \rvert} \leq \frac{\lvert b \rvert}4 + 1 < \lvert b \rvert . $$
和$\lvert a \rvert + \lvert b \rvert$每步都变小。

*三元组是一个零点。* 第2步中这很明显。第6步中的恒等式
$$ (tz_1 + ax_1)^2 - a(z_1 + tx_1)^2 = (t^2 - a)(z_1^2 - ax_1^2) $$ {#eq:lhmk-descent}
给出$z^2 - ax^2 = b\,b_1m^2 \cdot b_1y_1^2 = by^2$。若$x = y = z = 0$，则$y_1 = 0$。从$(x_1, z_1)$到$(x, z)$的线性映射的行列式为$\pm(t^2 - a) \neq 0$，所以$x_1 = z_1 = 0$也成立，矛盾。

*“无”这个答案是对的。* 我们对$\lvert a \rvert + \lvert b \rvert$做归纳。当$a = b = -1$时，取$v = \infty$。设第3步中不存在$t$。由中国剩余定理，存在素数$p \mid b$，使$a$模$p$不是平方。于是$p$是奇数，且不整除$a$。所以$(a, b)_p = \left(\frac ap\right) = -1$，因为$v_p(b) = 1$。如果“无”来自第5步，那么存在位$v$，使$(a, b_1)_v = -1$。现在$t^2 = a \cdot 1^2 + (b\,b_1)m^2$证明$(a, b\,b_1)_v = 1$。所以$(a, b)_v = (a, b_1)_v = -1$。
:::

这个命题是@thm:padl-ternary的第二种证明。如果$\langle a, b, -1 \rangle$在每个位都有零点，那么所有符号$(a, b)_v$都等于$1$，算法就会返回一个零点。

::: example ex:lhmk-descent (回到第一个方程)
设$a = 65 = 5 \cdot 13$，$b = 91 = 7 \cdot 13$。我们需要$t^2 \equiv 65 \pmod{91}$。模$13$时，这表示$t \equiv 0$；模$7$时，它表示$t^2 \equiv 2$，所以$t \equiv \pm 3$。取$t = 39$。那么
$$ 39^2 - 65 = 1456 = 91 \cdot 1 \cdot 4^2 , $$
所以$b_1 = 1$，$m = 4$。方程$z^2 = 65x^2 + y^2$有零点$(x_1, y_1, z_1) = (0, 1, 1)$。第6步给出$x = 1$，$y = 4$，$z = 39$。事实上$65 + 91 \cdot 16 = 1521 = 39^2$。由$z = 13 \cdot 3$得到$5x^2 + 7y^2 = 13z^2$的解$(1, 4, 3)$。
:::

这里一步就够了。一般来说，$b$的大小每步大约缩小到原来的1/$4$，所以步数最多约为$\log_4 \lvert ab \rvert$。困难的部分是分解$b$。第3步求平方根时需要它。下面是程序。函数`sqrtMod`尝试所有$t$，对小数来说这已经足够。

```go file=examples/T5/hasse/hasse.go region=conic
// Conic returns a zero of z^2 = a x^2 + b y^2 for squarefree a and b.
func Conic(a, b int64) (x, y, z int64, ok bool) {
    if abs(a) > abs(b) {
        y, x, z, ok = Conic(b, a)
        return x, y, z, ok
    }
    switch {
    case a == 1:
        return 1, 0, 1, true
    case b == 1:
        return 0, 1, 1, true
    case b == -1: // then a = -1 too
        return 0, 0, 0, false
    }
    t, ok := sqrtMod(a, abs(b))
    if !ok {
        return 0, 0, 0, false
    }
    b1, m := squarefree((t*t - a) / b)
    x1, y1, z1, ok := Conic(a, b1)
    if !ok {
        return 0, 0, 0, false
    }
    return reduce(z1+t*x1, b1*m*y1, t*z1+a*x1)
}
```

::: pitfall pit:lhmk-squarefree (是否平方自由)
该算法需要无平方因子数。设$a = 3$和$b = 9$。方程$z^2 = 3x^2 + 9y^2$有零点$(0, 1, 3)$。第3步用$b = 9$时，需要$t^2 \equiv 3 \pmod 9$，而它无解。因此先去掉平方因子：从$b = 9$得到$b = 1$，$b = 1$的零点$(x, y, z)$变为$b = 9$的零点$(3x, y, 3z)$。
:::

## 其他全局域

哈塞-闵可夫斯基定理对更多域成立。数域是$\mathbb{Q}$的有限扩张。属于数域的位（绝对值的等价类）见@def:labs-place，每个位都有一个完备化。

::: theorem thm:lhmk-global-fields (哈塞) {lean="none: the book states this result without a proof"}
设$K$为数域，或$\mathbb{F}_q(t)$的有限扩张，其中$q$为奇数。则$K$上的二次型在$K$上有零点，当且仅当$K$的每个位$v$对应的完备化$K_v$都有零点。
:::

此定理在本章不证明。哈塞1924年对一类域（数域）证明了它[@hasse1924]。证明步骤相同，但多一个困难：秩$3$时，仅靠对数值大小做下降还不够；需要知道$K$中元素若为$K$二次扩张在每个位上的范数，则也为该二次扩张的范数。乘积公式也需重新证明，还需知道$K$上的狄利克雷定理。T6 提供全部证明。

对$\mathbb{F}_q(t)$（其中$q$为奇数）的情形，可沿用本章证明。互反律为@thm:lpos-reciprocity。还需要$\mathbb{F}_q[t]$中多项式的狄利克雷定理，本书不证。秩$5$的形式总有零点，因为没有实位。

::: check chk:lhmk-computing
1. 用此算法判断$\langle 1, 1, -3, -3 \rangle$和$\langle 1, 1, 1, -28 \rangle$是否有有理零点。
2. 对$z^2 = 2x^2 + 7y^2$使用下降法。
3. 对于$n \geq 5$，为什么@alg:lhmk-decide的第4步不需要？
:::
