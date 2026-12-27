---
title: 计算
---

本章的滤子都是无限的。但本章有两个工具是程序能计算的自然数上的函数：记录任务编号的函数，以及几乎不相交族。程序见`examples/F9/martin`。

## 在数对上的任务记录函数

任务$(\beta, \gamma)$出现在第$\beta$步，在那里编号为$\gamma$。当$\kappa = \omega$时，我们可以沿着不断扩大的正方形的边走遍各个任务。数$m$对应的路径经过所有满足$\max(\beta, \gamma) = m$的任务。它从$(0, m)$出发，走到$(m, m)$，再走到$(m, 0)$。在它前面是较小正方形里的$m^2$个任务。

::: algorithm alg:itma-bookkeeping (ω × ω 上的任务记录)
输入：轮次 $t \in \omega$。输出：任务$\pi(t) = (\beta, \gamma)$。

1. 设$m$是满足$m^2 \le t$的最大数，并设$j = t - m^2$。于是$0 \le j \le 2m$。
2. 若$j \le m$，则输出$(j, m)$。
3. 若$j > m$，则输出$(m, 2m - j)$。
:::

*为什么这是正确的。* 固定$m$时，取$j = 0, \dots, m$得到$(0, m), \dots, (m, m)$，取$j = m + 1, \dots, 2m$得到$(m, m - 1), \dots, (m, 0)$。所以满足$\max(\beta, \gamma) = m$的每个任务恰好出现一次，并且$\pi$是从$\omega$到$\omega \times \omega$的双射。$(\beta, \gamma)$的轮次是
$$ t = \begin{cases} \gamma^2 + \beta & \text{if } \beta \le \gamma, \\ \beta^2 + 2 \beta - \gamma & \text{if } \beta > \gamma . \end{cases} $$ {#eq:itma-turn}
两种情况下都有$\beta \le \beta^2 \le t$或$\beta \le \gamma^2 + \beta = t$。所以没有任务在出现之前就被处理，而且$\pi$具有@lem:itma-bookkeeping中的两条性质。

```go file=examples/F9/martin/martin.go region=task
// Task returns the task (beta, gamma) that is treated at turn t. The number t is at least 0.
func Task(t int) (beta, gamma int) {
    m := root(t)
    j := t - m*m
    if j <= m {
        return j, m
    }
    return m, 2*m - j
}

// Turn returns the turn at which the task (beta, gamma) is treated.
func Turn(beta, gamma int) int {
    if m := gamma; beta <= m {
        return m*m + beta
    }
    m := beta
    return m*m + 2*m - gamma
}
```

::: example ex:itma-turns (前 25 个轮次)
最初的轮次依次处理$(0, 0)$，然后$(0, 1), (1, 1), (1, 0)$，然后$(0, 2), (1, 2), (2, 2), (2, 1), (2, 0)$。表格给出了每个满足$\beta, \gamma \le 4$的任务的轮次。

| | $\gamma = 0$ | $1$ | $2$ | $3$ | $4$ |
|---|---:|---:|---:|---:|---:|
| $\beta = 0$ | 0 | 1 | 4 | 9 | 16 |
| $\beta = 1$ | 3 | 2 | 5 | 10 | 17 |
| $\beta = 2$ | 8 | 7 | 6 | 11 | 18 |
| $\beta = 3$ | 15 | 14 | 13 | 12 | 19 |
| $\beta = 4$ | 24 | 23 | 22 | 21 | 20 |

任务$(4, 0)$出现在第$4$步，在第$24$轮被处理。它等了$20$步。这个正方形中没有别的任务等得更久。
:::

## 把分支看作数的集合

在@lem:itma-branches中，几乎不相交集合是可数集$2^{<\omega}$的子集。我们按层给节点编号：根是$0$，节点$a$的后继是$2a + 1$（对应条目$0$）和$2a + 2$（对应条目$1$）。于是分支就是一个自然数集合：
$$ \begin{aligned} 00000\dots &: \ 0, 1, 3, 7, 15, 31, \dots \\ 11111\dots &: \ 0, 2, 6, 14, 30, 62, \dots \\ 01010\dots &: \ 0, 1, 4, 9, 20, 41, \dots \end{aligned} $$ {#eq:itma-branch-numbers}
集合$X$就是@ex:itma-ones中的数里去掉$0$后剩下的偶数。

长度为$4$的序列有$16$个，所以有限分支对共有$120$对。如果第一个不同出现在第$k$位，那么两条分支有$k + 1$个共同节点。共同的开头有$2^k$种，剩下的部分在两边各有$3 - k$个自由位置。所以共有
$$ 2^k \cdot 2^{3 - k} \cdot 2^{3 - k} = 2^{6 - k} $$
这么多对：$64$、$32$、$16$和$8$，分别对应$k = 0, 1, 2, 3$。程序数出的也是这些数。所以大多数对很早就分开，也有一些对想多晚分开都可以。这个集合族没有统一的交的上界，尽管每个交都是有限的。

::: check chk:itma-computing
1. 第$30$轮处理的是哪个任务？任务$(5, 2)$在第几轮被处理？
2. 一位朋友沿着对角线$\beta + \gamma = 0, 1, 2, \dots$走，从$(0, d)$走到$(d, 0)$。每个任务都在出现之后才被处理吗？
3. 编号为$11$的节点在哪条分支上？在一直用 0 延续的那条分支上，它的下一个节点是什么？
:::
