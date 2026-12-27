---
title: 正确性：不变量与让量
---

将一行十二面旗帜按颜色排序：先红，再白，最后蓝。你可以一次查看一面旗帜，并交换两面旗帜，并且只能遍历一次这一行。继续阅读前，先试着对序列 R B W W R B W R B W R W 进行排序。在操作过程中，关于这一行的哪些事实始终不变？为什么最终一定能完成排序？

这两个问题合起来构成一个循环证明。不变量回答第一个问题，并给出正确答案。变体回答第二个问题，并证明循环会停止。

## 不变量

若一个断言（@def:loop-invariant）在第一次迭代前成立，并且每次迭代都保持为真，则称它为循环不变式。用不变式证明包含三个部分：

1. 初始化：在第一次循环之前，不变式成立；
2. 维护：如果循环开始前不变式和循环条件成立，那么循环执行后不变式仍然成立；
3. 终止：当循环停止时，不变式与条件的否定给出结果。

由迭代次数的归纳可知，每次迭代后不变式都成立。但第三部分没有说明循环是否停止。循环`while true: do nothing`保持所有不变式，却不产生结果。

## 变体

::: definition def:amz-variant (循环变体)
循环的**循环变体**是算法变量的一个函数 $V$，其值在 $\mathbb{N}$ 中，且每次迭代都使 $V$ 的值变小。
:::

::: lean def:amz-variant
:::

如果$V$在第一次迭代前的值为$V_0$，那么经过$k$次迭代后，它最多为$V_0 - k$。由于$V \geq 0$，循环最多迭代$V_0$次。自然数不可能无限减小，这就是全部论证。变体常常还能给出成本的界限。如果$V$每次迭代至少减半，那么循环最多迭代$\lfloor \log_2 V_0 \rfloor + 1$次，并且$V \geq 1$。

欧几里得算法（@alg:euclid）在$b \neq 0$时把$(a, b)$替换为$(b, a \bmod b)$。它的不变量是：对输入$(a_0, b_0)$而言，$\gcd(a, b) = \gcd(a_0, b_0)$；这一点由 F1 在@thm:euclid-algorithm中证明。它的变体是$b$。

::: proposition prop:amz-euclid-variant (欧几里得算法的一个变体)
设 $a, b \in \mathbb{N}$。在 @alg:euclid 中，第二个数 $b$ 是循环变体，因此循环最多迭代$b$次后停止。若$b \geq 1$，则最多迭代$2 \lfloor \log_2 b \rfloor + 2$次后停止。
:::

::: proof
一次迭代把$b$替换为$a \bmod b$，并且当$b \geq 1$时，替换为$a \bmod b < b$。所以$b$是一个变体。现在看两次迭代：从$(a, b)$到$(b, r)$再到$(r, b \bmod r)$，其中$r = a \bmod b \geq 1$。由于$b \geq r \geq 1$，由@prop:div-euclid-halving可得$b \bmod r < b/2$。因此，如果循环没有停止，那么经过$2k$次迭代后，第二个数小于$b/2^k$。取$k = \lfloor \log_2 b \rfloor + 1$。于是$b < 2^k$，所以第二个数小于1，因而等于0。循环最多迭代$2k$次后停止。
:::

::: lean prop:amz-euclid-variant
:::

对于$(89, 55)$，循环迭代了9次，而界限是$2 \cdot 5 + 2 = 12$。@sec:amz-lean在 Lean 中统计了这些迭代次数。

二分搜索（@alg:binary-search）的不变量是：“如果$x$在列表中，那么它位于$a_{\mathit{lo}}, \dots, a_{\mathit{hi}-1}$之中”。它的变体是$\mathit{hi} - \mathit{lo}$，即剩余区间的长度。每次迭代要么返回，要么将其缩小到至多一半。而@prop:asy-binary-search由此推出了界限$\lfloor \log_2 n \rfloor + 1$。

::: pitfall pit:amz-no-progress (一次没有进展的迭代)
把二分搜索改为设置$\mathit{lo} = \mathit{mid}$，而不是$\mathit{mid} + 1$。不变量仍然成立，但$\mathit{hi} - \mathit{lo}$不再是变体。对于$\mathit{lo} = 0$、$\mathit{hi} = 1$和$a_0 < x$，得到$\mathit{mid} = 0$，循环会再次反复设置$\mathit{lo} = 0$，永不停止。检查每条分支是否都使变体变小，包括在最小值时的情况。
:::

## 荷兰国旗

第一段的问题就是荷兰国旗问题。该算法把这一行分成四个区域：红旗、白旗、尚未查看的旗、蓝旗。@fig:amz-dutch-flag展示了这些区域以及它们之间的三个位置$\mathit{lo}$、$\mathit{mid}$和$\mathit{hi}$。

::: algorithm alg:amz-dutch-flag (三路分区)
输入：一个由红、白、蓝三种颜色组成的数组 $a[1..n]$。

1. 设置$\mathit{lo} = 1$、$\mathit{mid} = 1$和$\mathit{hi} = n$
2. 当$\mathit{mid} \le \mathit{hi}$时：
3. $\quad$若$a[\mathit{mid}]$为红色：交换$a[\mathit{lo}]$和$a[\mathit{mid}]$，并把$\mathit{lo}$和$\mathit{mid}$各加 1
4. $\quad$否则若$a[\mathit{mid}]$为白色：把$\mathit{mid}$加 1
5. $\quad$否则：交换$a[\mathit{mid}]$和$a[\mathit{hi}]$，并把$\mathit{hi}$减 1
:::

::: figure fig:amz-dutch-flag {fig=d12-amz-dutch-flag width=0.9}
在行 R B W W R B W R B W R W 的第5次迭代后（共12次），@alg:amz-dutch-flag的不变量：$\mathit{lo}$之前的格子为红色，从$\mathit{lo}$到$\mathit{mid} - 1$的格子为白色，从$\mathit{mid}$到$\mathit{hi}$的格子为未知（灰色），$\mathit{hi}$之后的格子为蓝色。
:::

::: example ex:amz-flag (国旗算法是正确的)
不变量是：$a[1..\mathit{lo}-1]$为红色，$a[\mathit{lo}..\mathit{mid}-1]$为白色，$a[\mathit{hi}+1..n]$为蓝色，并且数组保存着输入中的旗帜。开始时三个区域都是空的，所以不变量成立。假设不变量成立，并且$\mathit{mid} \le \mathit{hi}$。若$a[\mathit{mid}]$为红色，则$a[\mathit{lo}]$是第一面白旗；如果$\mathit{lo} = \mathit{mid}$，则它就是同一面旗。交换后，红旗位于$\mathit{lo}$，白旗位于$\mathit{mid}$，因此这两个区域都向右移动一格。若$a[\mathit{mid}]$为白色，则白色区域增大一格。若它为蓝色，交换后它位于$\mathit{hi}$，蓝色区域增大一格。交换不会改变旗帜的集合。

变体是$\mathit{hi} - \mathit{mid} + 1$，即未知区域的大小。每次迭代把$\mathit{mid}$加 1，或把$\mathit{hi}$减 1，所以变体恰好减少 1。因此，循环恰好迭代$n$次。循环停止时，$\mathit{mid} = \mathit{hi} + 1$，未知区域为空，且由不变量可知这一行已经排好序。
:::

包`amortized`中的 Go 函数`Flag`也做同样的事，但索引从 0 开始。它的`hi`指向未知区域之后的位置，所以变体是`hi - mid`：

```go file=examples/D12/amortized/flag.go region=flag
// Invariant: a[:lo] is red, a[lo:mid] is white, a[mid:hi] is unknown, a[hi:] is blue.
lo, mid, hi := 0, 0, len(a)
for mid < hi { // variant: hi - mid, the size of the unknown region
    steps++
    switch a[mid] {
    case 0:
        a[lo], a[mid] = a[mid], a[lo]
        lo++
        mid++
    case 1:
        mid++
    default:
        hi--
        a[mid], a[hi] = a[hi], a[mid]
    }
}
```

## 递归算法

递归算法在更小的输入上调用自身。它的证明是对输入大小进行强归纳（@thm:strong-induction）。假设对更小输入的调用是正确的，再证明对大小为$n$的输入调用是正确的。输入大小起着变体的作用。它必须在每次调用时变小，使调用链最终到达算法直接给出答案的情况。

::: example ex:amz-power (用折半法计算幂)
计算$x^n$时，若$n = 0$，则返回 1。否则通过递归调用计算$y = x^{\lfloor n/2 \rfloor}$；当$n$为偶数时返回$y^2$，当$n$为奇数时返回$y^2 x$。正确性：$n = 0$的情况正确。对于$n \geq 1$，$\lfloor n/2 \rfloor < n$成立，所以由强归纳假设，该调用返回$x^{\lfloor n/2 \rfloor}$。于是$y^2 = x^{2 \lfloor n/2 \rfloor}$，它等于$x^n$（当$n$为偶数时），也等于$x^{n-1}$（当$n$为奇数时）。代价：各次调用的指数依次为$n$、$\lfloor n/2 \rfloor$、$\lfloor n/4 \rfloor$等，所以当$n \geq 1$时共有$\lfloor \log_2 n \rfloor + 2$次调用，每次需要$O(1)$次乘法。
:::

::: check chk:amz-invariants
1. 在 R B W W R B W R B W R W 上运行 @alg:amz-dutch-flag直到结束。它进行了多少次交换？
2. 一个循环从$i = 0$和$j = n$开始，当$i < j$时，把$i$加 2 或把$j$减 1。给出一个变体。
3. 为什么@ex:amz-power中需要$\lfloor n/2 \rfloor < n$？它在哪些$n$的取值下失效？
:::
