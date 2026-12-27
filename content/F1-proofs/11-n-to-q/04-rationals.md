---
title: 用数对的商集构造有理数
---

在$\mathbb{Z}$中，方程$2x = 1$无解。补救办法沿用@sec:integer-pairs的思路。整数对$(a, b)$若满足$b \neq 0$，就表示分数$a/b$。许多数对表示同一个分数：$(1, 2)$、$(2, 4)$和$(-3, -6)$都表示$\frac12$。条件$a/b = c/d$用到了除法，而我们还没有定义除法，所以把它写成$ad = bc$。

## 商集

::: definition def:rat-pair (有理数作为数对的类)
设$\mathbb{Z}^{*}$是除0以外的整数组成的集合。在$\mathbb{Z} \times \mathbb{Z}^{*}$上，$(a, b) \sim (c, d)$表示$ad = bc$。有理数就是商集$\mathbb{Q} = (\mathbb{Z} \times \mathbb{Z}^{*})/{\sim}$的元素。我们记$\frac{a}{b}$，或$a/b$，表示$(a, b)$所在的等价类。
:::

这个关系是自反的，因为$ab = ba$，且是对称的，因为$ad = bc$推出$cb = da$。对于传递性，设$ad = bc$和$cf = de$。将第一个方程乘以$f$，并利用第二个方程：
$$ adf = bcf = bde . $$
所以 $d(af - be) = 0$。由于 $d \neq 0$，@prop:nq-int-rules的第3部分给出 $af - be = 0$，即 $(a, b) \sim (e, f)$。

这个证明需要$d \neq 0$，这正是“不能除以0”这条规则的由来。如果允许数对$(0, 0)$，那么因为$0 \cdot d = 0 \cdot c$，它会与每个数对都相关。这样，由传递性，所有数对都会归入同一类，所有分数都会相等。

@fig:rational-lines给出了这些类的直观图形。把数对$(a, b)$画成坐标为$(b, a)$的点。当两个数对对应的点在同一条过原点的直线上时，它们等价，因为$ad = bc$说明斜率$a/b$和$c/d$相等。因此，一个有理数就是一条过原点、经过格点、但不是竖直的直线。这个等价类就是该直线上除原点外的所有格点组成的集合。

::: figure fig:rational-lines {fig=f1-rational-lines width=0.55}
数对$(a, b)$满足$b \neq 0$，画成点$(b, a)$。每个等价类就是一条过原点的直线上所有格点组成的集合。彩色的点$(2, 1)$、$(4, 2)$、$(-2, -1)$和$(-4, -2)$属于类$\frac12$。虚线是类$1$和$-\frac23$。
:::

## 域的运算

我们把中学里学过的分数运算法则搬过来：
$$ \frac{a}{b} + \frac{c}{d} = \frac{ad + bc}{bd}, \qquad \frac{a}{b} \cdot \frac{c}{d} = \frac{ac}{bd} . $$ {#eq:nq-rat-ops}
由@prop:nq-int-rules的第3部分，新分母$bd$不为0，所以右边是$\mathbb{Z} \times \mathbb{Z}^{*}$中数对的等价类。

::: proposition prop:rat-pair-field-ops (ℚ 的域运算)
1. @eq:nq-rat-ops中的加法和乘法都是良定义的。
2. 设$0 = \frac01$和$1 = \frac11$，则@prop:nq-int-rules中的规则1、2和3在$\mathbb{Q}$中成立。
3. 每个$x \in \mathbb{Q}$满足$x \neq 0$时，都有逆元$x^{-1}$，满足$x \cdot x^{-1} = 1$：若$x = \frac{a}{b}$，则$a \neq 0$且$x^{-1} = \frac{b}{a}$。
4. 映射$\mathbb{Z} \to \mathbb{Q}$，$a \mapsto \frac{a}{1}$，是单射，并且保持加法和乘法。
:::

::: proof
1. 我们改变第一对，第二对也按相同方式处理。设 $(a, b) \sim (a', b')$，则 $ab' = a'b$。对于和，我们必须证明 $(ad + bc, bd) \sim (a'd + b'c, b'd)$：
$$ (ad + bc) \, b'd = (ab') \, d^2 + bb'cd = (a'b) \, d^2 + bb'cd = (a'd + b'c) \, bd . $$
对乘积，我们要证明$(ac, bd) \sim (a'c, b'd)$：$ac \cdot b'd = (ab') cd = (a'b) cd = a'c \cdot bd$。

2. 把每条规则都写成代表元满足的$\mathbb{Z}$中的运算规则。例如，$\frac{a}{b} + \frac{0}{1} = \frac{a \cdot 1 + b \cdot 0}{b \cdot 1} = \frac{a}{b}$；$\frac{a}{b} + \frac{-a}{b} = \frac{ab - ba}{b^2} = \frac{0}{b^2} = \frac01$，因为$0 \cdot 1 = b^2 \cdot 0$。而$0 \neq 1$，因为若$(0, 1) \sim (1, 1)$，就需要$0 \cdot 1 = 1 \cdot 1$。

3. 若$a = 0$，则$(a, b) \sim (0, 1)$，因为$0 \cdot 1 = b \cdot 0$。所以$x \neq 0$给出$a \neq 0$，且$(b, a)$是$\mathbb{Z} \times \mathbb{Z}^{*}$中的一个数对。然后$\frac{a}{b} \cdot \frac{b}{a} = \frac{ab}{ba} = \frac11$，因为$ab \cdot 1 = ba \cdot 1$。

4. 若$\frac{a}{1} = \frac{a'}{1}$，则$a \cdot 1 = 1 \cdot a'$。且$\frac{a}{1} + \frac{a'}{1} = \frac{a + a'}{1}$与$\frac{a}{1} \cdot \frac{a'}{1} = \frac{aa'}{1}$。
:::

::: lean prop:rat-pair-field-ops
:::

一个集合若带有加法和乘法，且满足第2部分和第3部分的规则，就称为域。有理数是本书中的第一个域。和前面一样，我们把整数$a$与$\frac{a}{1}$等同。于是$\frac{a}{b} = a \cdot b^{-1}$，因此分数$\frac{a}{b}$就是商$a \div b$，这种记法与学校教材一致。此时，每个带条件$b \neq 0$的方程$bx = a$都有解$x = \frac{a}{b}$。

## 顺序与最简形式

每个有理数都有一个第二项为正的数对，因为$(a, b) \sim (-a, -b)$。对于满足$b > 0$和$d > 0$的数对，令
$$ \frac{a}{b} \leq \frac{c}{d} \quad \text{mean} \quad ad \leq bc . $$
验证这个定义不依赖所选的数对，方法与$\mathbb{Z}$相同；验证时用到了正因子保持不等式。按这个顺序，$\mathbb{Q}$是一个有序域：@prop:nq-int-rules第4部分的规则成立。任意两个有理数$x < y$之间都有第三个有理数，即它们的平均数$\frac{x + y}{2}$。所以没有最小的正有理数，也没有$x$之后的下一个有理数。在这一点上，$\mathbb{Q}$的顺序与$\mathbb{N}$的顺序不同（见@prop:nq-nat-order第1部分）。

::: proposition prop:nq-lowest-terms (最简形式)
每一个有理数都有且仅有一对$(a, b)$，其中包含$b > 0$和$\gcd(a, b) = 1$。
:::

::: proof
设 $x = \frac{a}{b}$，其中 $b > 0$，再设 $g = \gcd(a, b)$。则 $a = ga'$ 且 $b = gb'$，其中 $b' > 0$ 且 $\gcd(a', b') = 1$，并且 $(a, b) \sim (a', b')$，因为 $ab' = ga'b' = a'b$。下面证唯一性。设 $\frac{a}{b} = \frac{c}{d}$，两者的第二项都为正，且最大公约数都是 1。则 $ad = bc$。因为 $\gcd(a, b) = 1$，第八章的贝祖等式给出整数 $u, v$，使 $ua + vb = 1$。于是 $d = uad + vbd = ubc + vbd = b(uc + vd)$，所以 $b$整除 $d$。同理，$d$整除 $b$。两者都为正，因此 $b = d$，进而 $a = c$。
:::

## 小数展开式

长除法把分数写成小数。对于$\frac17$，用 10 除以 7：商是 1，余数是 3。用 30 除以 7：商是 4，余数是 2。继续算下去，余数依次是$1, 3, 2, 6, 4, 5$，然后又是 1。从这里开始，除法重复，所以
$$ \frac17 = 0.142857142857\ldots = 0.\overline{142857} , $$
横线标出重复的数字块。@fig:decimal-expansion用循环图表示余数。

::: figure fig:decimal-expansion {fig=f1-decimal-expansion width=0.42}
七分之一的长除法。每个圆代表一个余数$r$。从$r$出发的箭头携带数字$10r \operatorname{div} 7$，指向下一个余数$10r \bmod 7$。经过六步后，余数1再次出现，因此数字142857无限重复。
:::

每一步中，余数$r$给出数字$10r \operatorname{div} q$和下一个余数$10r \bmod q$。所以余数决定了它后面的所有数字。例子中的 Go 函数做长除法，当余数再次出现时就停止：

```go file=examples/F1/decimals/decimals.go region=expand
// Expand gives the digits of p/q after the point, for 0 <= p < q, split into
// the part before the repeating block and the repeating block itself. A
// terminating decimal has the repeating block "0".
func Expand(p, q int) (head, block string) {
    digits := []byte{}
    seen := map[int]int{} // the remainder -> the place where it first came
    r := p
    for {
        if at, ok := seen[r]; ok { // r came before, at place at
            return string(digits[:at]), string(digits[at:])
        }
        seen[r] = len(digits)
        digits = append(digits, byte('0'+10*r/q)) // the next digit
        r = 10 * r % q                            // the next remainder
    }
}
```

它的测试例如检查$\frac{1}{12} = 0.08\overline{3}$、$\frac{5}{22} = 0.2\overline{27}$和$\frac{1}{17}$中是否出现一个 16 位的数字块。

::: proposition prop:nq-decimal-repeats (分数的十进制形式会循环。)
设 $p, q$ 为整数，且 $0 \leq p < q$。$\frac{p}{q}$ 用长除法得到的小数会循环：最多经过 $q$ 位数字后，一个至多 $q - 1$ 位的数字块会无限重复。如果除法除尽，这个数字块就是 $0$。
:::

::: proof
除法的余数 $r_0 = p, r_1, r_2, \dots$ 都属于 $\{0, 1, \dots, q - 1\}$，这个集合有 $q$ 个元素。由鸽巢原理（@cor:card-pigeonhole），$q + 1$ 个余数 $r_0, \dots, r_q$ 中有两个相等，设为 $r_i = r_j$，其中 $i < j \leq q$。每个余数都决定它后面的所有数字和余数，所以从第 $i$ 位起，数字以第 $i$ 位到第 $j - 1$ 位为一个块重复。如果某个余数是 0，那么后面的数字全是 0，除法就除尽了。如果没有余数是 0，那么这些余数都在 $\{1, \dots, q - 1\}$ 中，把同样的论证用于 $q - 1$ 个“笼子”，就得到至多 $q - 1$ 位的重复块。
:::

反过来也成立：循环小数可以写成分数。例如，若 $x = 0.\overline{27}$，则 $100x - x = 27$，所以 $x = \frac{27}{99} = \frac{3}{11}$。@exr:nq-decimals-rational 要求给出一般情形的证明。无限小数作为一个数是什么意思，这是关于极限的问题，N1 会回答。这里我们把小数展开看作长除法写出的数字序列。

::: check chk:nq-rat
1. 证明 $(2, -4) \sim (-1, 2)$，并给出这个有理数的最简形式。
2. 计算 $\frac12 + \frac13$ 和 $\frac23 \cdot \frac94$，按 @eq:nq-rat-ops 运算，并把结果化成最简形式。
3. 用@fig:decimal-expansion直接写出$\frac27$的小数展开，不必重新做除法。
:::
