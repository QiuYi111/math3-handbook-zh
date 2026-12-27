---
title: 三变量的所有函数
---

一个$n$变量的*布尔函数*是一个函数$f \colon \{0, 1\}^n \to \{0, 1\}$。这样的函数共有$2^{2^n}$个（@prop:plf-truth-function-count）。当$n = 3$时，这个数是$2^8 = 256$，因此可以逐一考察所有函数。

一个门读入两个比特，输出一个比特。二比特的$2^4 = 16$个函数都可用作门，每个门代价为$1$。变量以及常数$0$和$1$都是免费的。已有的比特可以多次使用。例如，设
$$ d = a \oplus b , \qquad e = b \oplus c , \qquad \operatorname{maj}(a, b, c) = (d \wedge e) \oplus b . $$ {#eq:ckts-majority}
若$d = e = 1$，则$a = c \neq b$，多数为$a = b \oplus 1$。其他情形下$b$等于$a$或$c$，多数为$b$。因此四个门就够了。

是否存在一个包含三个门的电路？一个程序可以尝试所有可能的电路。该程序会保存到目前为止各个门所计算的函数列表。在每一步中，它添加一个门，并跳过那些不产生新函数的门。

```go file=examples/D14/circuits/least.go region=least
// Least returns the least number of gates for each function of three variables. A function that
// needs more than limit gates gets the value -1.
func Least(limit int) [256]int {
    var size [256]int
    for f := range size {
        size[f] = -1
    }
    known := []Table{0, 0xff, X1, X2, X3}
    for _, f := range known {
        size[f] = 0
    }
    var extend func(s int)
    extend = func(s int) { // known contains the results of s-1 gates
        if s > limit {
            return
        }
        var tried [256]bool
        for _, f := range known {
            tried[f] = true
        }
        for i, f := range known {
            for _, g := range known[:i] {
                for o := range Op(16) {
                    if h := combine(o, f, g); !tried[h] {
                        tried[h] = true
                        if size[h] < 0 || size[h] > s {
                            size[h] = s
                        }
                        known = append(known, h)
                        extend(s + 1)
                        known = known[:len(known)-1]
                    }
                }
            }
        }
    }
    extend(1)
    return size
}
```

无门时有$5$个函数：$0$、$1$、$a$、$b$和$c$。一个门又增加$33$个：$3$个变量的取反，以及$3$个变量对各自依赖于两个变量的$10$个函数。程序给出的数依次为：

| 最少门数 | $0$ | $1$ | $2$ | $3$ | $4$ |
| --- | --- | --- | --- | --- | --- |
| 三变量函数个数 | $5$ | $33$ | $114$ | $80$ | $24$ |

所以每个三变量函数至多需要四个门（@fig:ckts-three-variables）。多数函数属于需要整整四个门的$24$个函数。对输入或输出取反，得到$8$个同类函数。其余$16$个以同样的方式来自“$a$、$b$、$c$中恰好有一个为$1$”。奇偶函数$a \oplus b \oplus c$也依赖于全部三个变量，但只需两个门。

::: figure fig:ckts-three-variables {fig=d14-ckts-three-variables width=0.8}
三个变量的$256$个函数，按所需门数从少到多排列。
:::

对于$n = 6$也有$2^{64}$个函数，对程序来说太多了。我们提出两个问题。

1. 一个含$n$个变量的函数需要多少门？@sec:ckts-counting中统计了电路数：对大多数函数，门数在$2^n/(2n)$到约$2^n/n$之间。
2. 电路对机器说了什么？对于一个集合$A \subseteq \{0, 1\}^*$，为每种长度$n$取一个电路。如果$A \in \mathrm{P}$，那么这些电路只需要多项式数量的门（@sec:ckts-classes）。因此，一个在$\mathrm{NP}$中但需要更多门的集合将表明$\mathrm{P} \neq \mathrm{NP}$。

::: check chk:ckts-opening
1. 用四个门写出“$a$、$b$、$c$中恰好有一个为$1$”。提示：从$a \oplus b \oplus c$开始。
2. 有多少个二元函数需要$0$个门，多少个需要$1$个门？
3. 数$5, 33, 114, 80, 24$之和为$256$。有多少个三变量函数依赖于全部三个变量？提示：数一数只依赖至多两个变量的函数。
:::
