---
title: 后来发生的事，以及计算
---

由@cor:fmr-finite可知，$r_3(N)/N$趋于$0$。本节研究它的速度。首先构造不含三项等差数列的大集合。

::: example ex:fmr-base-three (三进制中的两个数字)
设$S$是在$3$进制下只含数字$0$和$1$的非负整数$x \ge 0$的集合。小于$3^n$的这类整数共有$2^n$个。其中任取三个都不构成等差数列（@exr:fmr-base-three）。再考虑$1 + S$，可得$r_3(3^n) \ge 2^n$，即当$N = 3^n$时，$r_3(N) \ge N^{\log 2 / \log 3} = N^{0.6309\ldots}$。

集合$S$也是按如下方式得到的：依次考察$0, 1, 2, \dots$，每次取下一个与此前已取的数都不构成等差数列的数。事实上，设$x$的某一位是数字$2$。把$x$中每个数字$2$换成$0$得到$a$，把该位换成$1$得到$b$。于是$a, b \in S$，$a < b < x$，$a + x = 2b$。
:::

## Behrend 集

指数$0.63$远非最优。一个球面上不存在三个不同的共线点。Behrend 在1946年利用这一点找到了大得多的集合 [@behrend1946]。我们用$\log$表示自然对数。

::: proposition prop:fmr-behrend (贝伦德)
对所有 $N \ge 1$
$$ r_3(N) \ge N e^{-4 \sqrt{\log N}} . $$ {#eq:fmr-behrend}
:::

::: proof
*由球面得到的集合。* 设$d, n \ge 1$和$b = 2d - 1$。对$v \in \{0, \dots, d-1\}^n$，设$\varphi(v) = v_1 + v_2 b + \dots + v_n b^{n-1}$。这里$v_i$是$\varphi(v)$在$b$进制下的各位数字（当$d = 1$时，只有$v = 0$）。（所以）$\varphi$与$[0, b^n)$中的值一一对应。假设$\varphi(u) + \varphi(w) = 2\varphi(v)$。和$u_i + w_i$与$2v_i$都不超过$2d - 2 < b$，所以没有进位，从而$u + w = 2v$。

设$u$、$v$和$w$也都在以$0$为中心的一个球面上，且半径的平方为$R$。则
$$ \lvert u - w \rvert^2 = 2\lvert u \rvert^2 + 2\lvert w \rvert^2 - \lvert u + w \rvert^2 = 4R - 4R = 0 , $$ {#eq:fmr-parallelogram}
所以$u = w = v$。因此，同一个球面上的各点$v$所对应的整数$\varphi(v)$不含三项等差数列。

*最好的球面。* 数$\lvert v \rvert^2$是$0$到$n(d-1)^2$之间的整数。这样的值至多有$n d^2$个，而点$v$共有$d^n$个。因此某个球面至少有$\frac{d^{n-2}}{n}$个点。把$1$加到整数$\varphi(v)$上，得到
$$ r_3(N) \ge \frac{d^{n-2}}{n} \qquad \text{if } (2d-1)^n \le N . $$ {#eq:fmr-sphere-bound}

*选择*。对于$N \le 2$我们有$r_3(N) = N$。设$N \ge 3$和$s = \sqrt{\log N}$，所以$s > 1$。设$n = \lceil s \rceil \ge 2$、$x = N^{1/n}$和$d = \lfloor \frac{x+1}{2} \rfloor$。则$2d - 1 \le x$，所以$(2d-1)^n \le N$。我们有$d \ge \frac x3$：对于$x < 3$这成立因为$d \ge 1$，而对于$x \ge 3$因为$d > \frac{x-1}{2} \ge \frac x3$。所以
$$ \frac{d^{n-2}}{n} \ge \frac{x^{n-2}}{3^{n-2} \, n} = \frac{N \cdot N^{-2/n}}{3^{n-2} \, n} . $$
这里 $N^{2/n} = e^{2s^2/n} \le e^{2s}$，因为 $n \ge s$。由于 $n < s + 1$ 和 $3 < e^{1.1}$，我们有 $3^{n-2} \le 3^{s-1} \le \frac13 e^{1.1 s}$。另外 $n \le s + 1 \le 3(1 + 0.9s) \le 3 e^{0.9s}$。所以 $3^{n-2} \, n \le e^{2s}$。综合起来得到 $r_3(N) \ge N e^{-4s}$。
:::

对于每一个$\varepsilon > 0$，式子@eq:fmr-behrend的右边大于$N^{1-\varepsilon}$，对所有充分大的$N$成立。因此，不存在形式为$r_3(N) \le N^{1 - \varepsilon}$的界。@fig:fmr-behrend展示了一个小例子。

::: figure fig:fmr-behrend {fig=n16-fmr-behrend width=0.95 panels=2}
兰兰和本在底数为$11$的情况下，对$d = 6$和$n = 2$构造集合。左边：具有最佳圆圈的数字对，为$\lvert v \rvert^2 = 25$。右边：四个整数$1 + v_1 + 11 v_2$，按每行十一数从$1$排列到$121$。它们分别是$6$、$38$、$48$和$56$。
:::

::: algorithm alg:fmr-behrend (贝伦德集)
*输入：*$d, n \ge 1$。*输出：*$\{1, \dots, (2d-1)^n\}$中一个不含三项等差数列的集合。

1. 对于$j = 1, \dots, n$，按$\lvert v \rvert^2$的每个取值，统计$\{0, \dots, d-1\}^j$的点数，从$j - 1$的统计结果开始。
2. 选择在$j = n$中出现次数最多的值$R$。
3. 按位列出所有满足$\lvert v \rvert^2 = R$的$v$。一旦各位平方和大于$R$，就不再继续这一分支。返回这些数$1 + v_1 + v_2(2d-1) + \dots + v_n(2d-1)^{n-1}$。
:::

这个程序在`examples/N16/progressions`文件夹里。

我们在所有满足$(2d-1)^n \le N$的$d \ge 2$和$n$中选最佳球，并与由@ex:fmr-base-three得到的集合$1 + S$比较。

| $N$ | $10^2$ | $10^3$ | $10^4$ | $10^5$ | $10^6$ |
| --- | --- | --- | --- | --- | --- |
| 最佳球体 | $6$ | $20$ | $70$ | $252$ | $924$ |
| 三进制中的两位数字 | $24$ | $105$ | $512$ | $2048$ | $8192$ |

五种情形中，最佳球都是$d = 2$。用$2n$位数字时，数量为$\binom{2n}{n}$。所以这里球不如集合。命题针对大的$N$。对$N = 10^{17}$，满足$d = 18$和$n = 11$的最佳球有$86\,795\,786\,209$个点，而$1 + S$在不超过$N$时只有$2^{36} = 68\,719\,476\,736$个元素。

## 精确值

对于小的 $N$，我们通过搜索得到 $r_3(N)$。若从 $\{1, \dots, N\}$ 中的一个集合中去掉 $N$，会得到 $\{1, \dots, N-1\}$ 中的一个集合。所以 $r_3(N)$ 是 $r_3(N-1)$ 或 $r_3(N-1) + 1$，在第二种情况下，每个最大的集合都包含 $N$。

::: algorithm alg:fmr-r3 (没有等差数列的最大集合)
*输入：*$M$。*输出：*$r_3(N)$，以及每个$N \le M$的一个最大集合。

1. 填入$r_3(0) = 0$。对$N = 1, \dots, M$执行第2步。
2. 按第3步，在$\{1, \dots, N\}$中寻找一个包含$r_3(N-1) + 1$个元素且含$N$的集合。若有，则$r_3(N) = r_3(N-1) + 1$。若没有，则$r_3(N) = r_3(N-1)$，且$N - 1$的集合是最大集合。
3. 从大到小添加元素。加入$x$时，对每个元素$y > x$，把$2x - y$设为禁用。若还缺$q$个元素，但只剩不超过$m$的数可用，则在$r_3(m) < q$时停止这一分支。
:::

```go file=examples/N16/progressions/progressions.go region=r3
// R3 returns, for each N from 0 to max, the largest size r[N] of a subset
// of {1, ..., N} with no progression of three terms, and one such set as a
// mask with the bit x for the number x. It needs max <= 62.
func R3(max int) (r []int, set []uint64) {
    r, set = make([]int, max+1), make([]uint64, max+1)
    for n := 1; n <= max; n++ {
        r[n], set[n] = r[n-1], set[n-1]
        if s, ok := extend(r, 1<<n, 0, n, n-1, r[n-1]); ok {
            r[n], set[n] = r[n-1]+1, s
        }
    }
    return r, set
}

// extend looks for need more numbers from {1, ..., m} for the set s. The
// numbers of the mask bad would complete a progression, and low is the
// least number of s, for which bad is not yet updated.
func extend(r []int, s, bad uint64, low, m, need int) (uint64, bool) {
    for t := s; t != 0; t &= t - 1 {
        if x := 2*low - bits.TrailingZeros64(t); x > 0 {
            bad |= 1 << x
        }
    }
    if need == 0 {
        return s, true
    }
    for ; m > 0 && r[m] >= need; m-- {
        if bad>>m&1 == 1 {
            continue
        }
        if t, ok := extend(r, s|1<<m, bad, m, m-1, need-1); ok {
            return t, true
        }
    }
    return 0, false
}
```

第3步的界是正确的，因为缺少的元素在$\{1, \dots, m\}$中构成一个不含等差数列的集合。所以搜索证明了该值就是最大值。它给出@fig:fmr-opening的值。例如$r_3(9) = 5$、$r_3(14) = 8$、$r_3(20) = 9$和$r_3(27) = 11$。

## 四个后续定理

我们不给出这些定理的证明。本卷中没有任何证明使用它们。

塞迈雷迪自己的证明使用组合方法。高尔斯用傅里叶分析给出了一个显式界的证明。

::: theorem thm:fmr-gowers (高尔斯的定理)
设$0 < \delta \le \frac12$和$k \ge 1$，设$c = 2^{2^{k+9}}$，并设$\log_2 \log_2 N \ge \delta^{-c}$。则$\{1, \dots, N\}$的每个至少含$\delta N$个元素的子集都含有一个$k$项等差数列[@gowers2001，定理18.2]。
:::

对于三项，凯利和梅卡的界与贝伦德的界形式相同。

::: theorem thm:fmr-kelley-meka (凯利和梅卡所述)
存在数 $\beta > 0$ 和 $c > 0$，对所有大的 $N$ 成立 $r_3(N) \le N \cdot 2^{-c (\log N)^{\beta}}$ [@kelleymeka2023, 定理 1.1]。
:::

由@prop:fmr-behrend可知，（达到）$\beta > \frac12$是不可能的。霍斯特和克拉对每种长度找到了正确的因子，用来代替克罗内克因子。这个因子由$G/\Gamma$上带幂零群$G$作用下的旋转构成。他们证明了这些平均存在极限，而弗斯滕伯格定理只说明下极限存在。

::: theorem thm:fmr-host-kra (霍斯特和克拉的定理)
设$T$是保持概率测度$\mu$的可逆映射，且$f_1, \dots, f_k$为有界可测函数。则平均值$\frac1N \sum_{n<N} \prod_{j \le k} f_j \circ T^{jn}$在$L^2(\mu)$中收敛@hostkra2005。
:::

素数的密度为$0$，因此@thm:fmr-szemeredi对它们没有说明。格林与陶证明，对于某些稀疏集合，只要具有正的相对密度就足够了。随后他们找到了一个这样的集合，其中包含素数且具有正的相对密度。

::: theorem thm:fmr-green-tao (格林与陶的定理)
质数集合包含任意长度的等差数列@greentao2008。
:::

::: check chk:fmr-after
1. 列出$1 + S$中不超过$30$的元素。把其中不超过$27$的元素个数与$r_3(27) = 11$比较。
2. 手动求$d = 3$和$n = 2$的贝伦德集。哪些球最好？
3. 假设对于某个$r_3(N) \le N (\log N)^{-c}$，以及所有足够大的$N$，有$c > 1$。当$N$足够大时，不超过$N$的素数至少有$\frac{N}{2 \log N}$个。找出一个由三个素数组成的等差数列。
:::
