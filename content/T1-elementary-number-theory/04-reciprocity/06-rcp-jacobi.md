---
title: 雅可比符号
---

@sec:rcp-statement中的方法每一步都要分解上面的数。对于有上百位数字的数，这是做不到的。雅可比把这个符号加以推广，免去了分解：当上面和下面的数是奇数但不是素数时，该定律仍然成立，所以不作分解也能翻转。

::: definition def:rcp-jacobi
设$n$为奇正整数，其素因子为$n = p_1 p_2 \cdots p_r$（按它在$n$中出现的次数重复）。对于整数$a$，**雅可比符号**定义为
$$
\left(\frac{a}{n}\right) = \left(\frac{a}{p_1}\right) \left(\frac{a}{p_2}\right) \cdots \left(\frac{a}{p_r}\right),
$$
这是勒让德符号的乘积，其中$\left(\frac{a}{1}\right) = 1$。
:::

对于素数 $n$，它是勒让德符号。例如，$\left(\frac{2}{15}\right) = \left(\frac{2}{3}\right)\left(\frac{2}{5}\right) = (-1)(-1) = 1$。

::: pitfall pit:rcp-jacobi-not-square (雅可比符号为 1 并不说明它是平方数)
若$\left(\frac{a}{n}\right) = -1$，则$a$对某个$p_i$是非二次剩余，所以它不是模$n$的平方。但$\left(\frac{a}{n}\right) = 1$并不能使$a$成为平方。模15的单位中平方只剩1和4，所以2不是模15的平方，尽管$\left(\frac{2}{15}\right) = 1$。两个负号抵消了。
:::

## 规则

关于奇数$u$和$v$的两个事实，把规则从素数推广到所有奇数：
$$
\frac{uv - 1}{2} \equiv \frac{u - 1}{2} + \frac{v - 1}{2}, \qquad \frac{u^2 v^2 - 1}{8} \equiv \frac{u^2 - 1}{8} + \frac{v^2 - 1}{8} \pmod 2.
$$
第一个事实：$(uv - 1) - (u - 1) - (v - 1) = (u - 1)(v - 1)$能被4整除。第二个事实：$(u^2 - 1)(v^2 - 1)$能被$8 \cdot 8$整除。由归纳法，模2有$\frac{n - 1}{2} \equiv \sum_i \frac{p_i - 1}{2}$和$\frac{n^2 - 1}{8} \equiv \sum_i \frac{p_i^2 - 1}{8}$。

::: proposition prop:rcp-jacobi-rules (雅可比符号的运算法则)
设$m$和$n$为奇正整数，$a$、$b$为整数。则

1. $\left(\frac{a}{n}\right)$只依赖于$a$模$n$的余数。当$\gcd(a, n) > 1$时它是0，否则是$\pm 1$。
2. $\left(\frac{ab}{n}\right) = \left(\frac{a}{n}\right)\left(\frac{b}{n}\right)$ 和 $\left(\frac{a}{mn}\right) = \left(\frac{a}{m}\right)\left(\frac{a}{n}\right)$。
3. $\left(\frac{-1}{n}\right) = (-1)^{(n-1)/2}$ 和 $\left(\frac{2}{n}\right) = (-1)^{(n^2-1)/8}$。
:::

::: proof
第1部分和第2部分由每个勒让德符号的相同规则及定义得出。对于第3部分，由@thm:qres-supplements和第一个事实得$\left(\frac{-1}{n}\right) = \prod_i (-1)^{(p_i-1)/2} = (-1)^{\sum_i (p_i - 1)/2} = (-1)^{(n-1)/2}$。第二个事实以同样的方式给出2的公式。
:::

::: theorem thm:rcp-jacobi-reciprocity (雅可比符号的互反律)
设$m$和$n$为满足$\gcd(m, n) = 1$的奇正整数。则
$$
\left(\frac{m}{n}\right) \left(\frac{n}{m}\right) = (-1)^{\frac{m-1}{2} \cdot \frac{n-1}{2}}.
$$
:::

::: proof
把$m = p_1 \cdots p_r$和$n = q_1 \cdots q_s$写成素数之积，所有$p_i \neq q_j$。由@prop:rcp-jacobi-rules的第2部分和@thm:rcp-reciprocity，
$$
\left(\frac{m}{n}\right) \left(\frac{n}{m}\right) = \prod_{i,j} \left(\frac{p_i}{q_j}\right)\left(\frac{q_j}{p_i}\right) = (-1)^{E}, \qquad E = \sum_{i,j} \frac{p_i - 1}{2} \cdot \frac{q_j - 1}{2} = \Bigl(\sum_i \frac{p_i - 1}{2}\Bigr) \Bigl(\sum_j \frac{q_j - 1}{2}\Bigr).
$$
根据第一个事实，$E \equiv \frac{m-1}{2} \cdot \frac{n-1}{2} \pmod 2$。
:::

## 算法

依照这些规则，雅可比符号的计算就像计算最大公约数：化简，提取因子2，并翻转。

::: algorithm alg:rcp-jacobi (用二次互反律求雅可比符号的值)
1. 给定一个奇数 $n > 0$ 和一个整数 $a$
2. 设$a = a \bmod n$和$t = 1$
3. 当 $a \neq 0$
4. | 当$a$为偶数时，将$a$替换为$a/2$，若$n \equiv 3$或$5 \pmod 8$成立，则改变$t$的符号
5. | 交换 $a$ 和 $n$；如果两者都是 $\equiv 3 \pmod 4$，则改变 $t$ 的符号
6. | 将$a$替换为$a \bmod n$
7. 若$n = 1$，则返回$t$，否则返回0。
:::

第4步使用了$\left(\frac{2}{n}\right)$，第5步使用了@thm:rcp-jacobi-reciprocity，第6步使用了@prop:rcp-jacobi-rules的第一部分。当循环结束时，$n$是输入的$\gcd(a, n)$，因此答案恰好为0当且仅当这个值不是1。底部数值至少每两轮减半。设$n$为一轮开始时的底部数值，$a'$为顶部的奇数部分。经过此轮后，底部变为$a'$，顶部变为$n \bmod a'$。经过下一轮后，底部至多为$n \bmod a'$，小于$a'$，且至多为$n - a'$，因此小于$n/2$。所以该算法需要大约$2 \log_2 n$轮，类似于欧几里得算法。包`qres`实现了该算法。

```go file=examples/T1/qres/jacobi.go region=jacobi
    a %= n
    t := 1
    for a != 0 {
        for a%2 == 0 {
            a /= 2
            if r := n % 8; r == 3 || r == 5 {
                t = -t // (2/n) = -1
            }
        }
        a, n = n, a // reciprocity
        if a%4 == 3 && n%4 == 3 {
            t = -t
        }
        a %= n
    }
    if n == 1 {
        return t
    }
    return 0 // gcd(a, n) > 1
```

::: example ex:rcp-jacobi-1001
计算 $\left(\frac{1001}{9907}\right)$，其中 9907 是质数且 $1001 = 7 \cdot 11 \cdot 13$。我们从不用这个因式分解。由于 $1001 \equiv 1 \pmod 4$，翻转：$\left(\frac{9907}{1001}\right) = \left(\frac{898}{1001}\right)$。然后得到 $898 = 2 \cdot 449$ 和 $1001 \equiv 1 \pmod 8$，因此结果是 $\left(\frac{449}{1001}\right)$。接下来的翻转交换 $449$ 和 $1001$，再交换 $103$ 和 $449$，然后交换 $37$ 和 $103$，最后交换 $29$ 和 $37$。在每一对中，至少有一个数是 $\equiv 1 \pmod 4$，因此没有符号变化：
$$
\left(\frac{449}{1001}\right) = \left(\frac{103}{449}\right) = \left(\frac{37}{103}\right) = \left(\frac{29}{37}\right) = \left(\frac{8}{29}\right) = \left(\frac{2}{29}\right)^3 = -1,
$$
由于 $29 \equiv 5 \pmod 8$。所以 1001 不是模 9907 的平方数。@fig:rcp-jacobi-steps将步骤与欧几里得算法对同一数对的计算进行比较。
:::

::: figure fig:rcp-jacobi-steps {fig=t1-rcp-jacobi-steps width=0.9}
左图：$\left(\frac{1001}{9907}\right)$每一步用到的@alg:rcp-jacobi对，以及每一步后的符号$t$。右图：求$\gcd(9907, 1001)$的欧几里得算法。两者都只需要几步同一类型的运算。
:::

雅可比符号是第11章的工具：对于素数$n$，欧拉准则给出$a^{(n-1)/2} \equiv \left(\frac{a}{n}\right) \pmod n$，而对于大多数合数$n$，这在许多$a$上不成立。这就是Solovay-Strassen测试。

::: check chk:rcp-jacobi
1. 依照规则计算$\left(\frac{21}{55}\right)$，并使用来自$55 = 5 \cdot 11$的定义。
2. 计算 $\left(\frac{2}{21}\right)$。2 对模 21 是否是平方数？
3. 为什么雅可比符号的下方数必须是正的奇数？
:::
