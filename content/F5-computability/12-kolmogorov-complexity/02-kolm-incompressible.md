---
title: 不可压缩的字符串
---

短程序很少。长度为$k$的程序共有$2^k$个，所以长度小于$n$的程序共有
$$ 1 + 2 + 4 + \dots + 2^{n - 1} = 2^n - 1 , $$
比长度为$n$的字符串少一个。每个程序至多打印一个字符串。所以存在一个长度为$n$的字符串，它没有比自身更短的描述。

::: definition def:kolm-incompressible (不可压缩字符串)
设$c \ge 0$。若$C(x) \ge |x| - c$，就称字符串$x$是*$c$-不可压缩的*。若$C(x) \ge |x|$，它就是**不可压缩字符串**。
:::

::: lean def:kolm-incompressible
:::

::: theorem thm:kolm-incompressible (存在不可压缩的字符串) {lean="none: the proof is long and is left to a later pass"}
设$0 \le c \le n$。长度为$n$的字符串中，至少有$2^n - 2^{n - c} + 1$个是$c$-不可压缩的。特别地，对每个$n$，都有长度为$n$的不可压缩字符串。
:::

::: proof
一条长度为$x$的字符串带有$C(x) < n - c$，其具有长度小于$n - c$的$U$-描述。长度小于$n - c$的字符串共有$2^{n - c} - 1$个，每个字符串最多对应一个其他字符串的描述。因此，至多有$2^{n - c} - 1$个长度为$n$的字符串不是$c$-不可压缩的。对于$c = 0$，该界限为$2^n - 2^n + 1 = 1$。
:::

该证明从未使用$U$的具体含义：它对每台机器都成立。因此，可以在$D$上进行验证，方法是列出所有程序并运行它们。

::: algorithm alg:kolm-count (列举计数法)
输入：长度$n$和亏量$c$，满足$0 \le c \le n$。

1. 按顺序对长度小于$n - c$的每个字符串$p$处理：若$D(p)$有定义且长度为$n$，就把$D(p)$放入集合$S$。
2. 返回$|S|$，即长度$n$且满足$C_D(x) < n - c$的字符串个数，以及上界$2^{n - c} - 1$。
:::

```go file=examples/F5/kolm/count.go region=count
seen := map[string]bool{}
for _, p := range Programs(n - c) {
    if x, ok := RunD(p); ok && len(x) == n {
        seen[x] = true
    }
}
return CountRow{N: n, C: c, Short: len(seen), Bound: 1<<(n-c) - 1}
```

`Count`对每个$n \le 16$和$c \le n$运行该算法，测试会把每个计数与上界及`DescribeD`比较。对于$n = 16$和$c = 0$，它找到$256$个字符串，即满足$|u| = 8$的字符串$uu$，而上界是$65535$。所以长度$16$的$65536$个字符串中有$65280$个满足$C_D(x) \ge 16$。对于$c = 4$，它找到$16$个字符串，即满足$|u| = 4$的字符串$u^4$，而上界是$4095$。@fig:kolm-counting给出了这两面的情况。

::: figure fig:kolm-counting {fig=f5-kolm-counting width=1.0}
左：长度小于$3$的$7$个字符串，以及长度为$3$的$8$个字符串。即使每个短程序都输出不同的长度为$3$的字符串，字符串$111$仍会剩下。右：横轴为$n = 1, \dots, 16$，纵轴为从`Count`起不为零的、长度$n$且满足$C_D(x) < n$的字符串数与上界$2^n - 1$，纵轴按$2$的幂刻度绘制。
:::

因此，抛$n$次公平硬币得到的字符串，以大于$1 - 2^{-c}$的概率是$c$-不可压缩的。柯尔莫哥洛夫提议把不可压缩字符串称为随机的[@kolmogorov1965]。若程序能发现某种模式，比如$0$远多于$1$，就能给出短描述。

「这个字符串是随机的吗？」这个问题能得到回答，但@sec:kolm-uncomputable表明没有任何程序能找出它。对于无限序列，马丁-洛夫给出了一个通过有效检验来定义的随机性[@martinlof1966]，而@sec:kolm-prefix说明了它与复杂性的关系。

::: check chk:kolm-incompressible
1. 长度为$20$且满足$C(x) < 15$的字符串至多有多少个？
2. 用@thm:kolm-incompressible证明$C$无界。
3. 为什么对$n \le 9$，计数得不到满足$C_D(x) < n$的长度为$n$的字符串？
:::
