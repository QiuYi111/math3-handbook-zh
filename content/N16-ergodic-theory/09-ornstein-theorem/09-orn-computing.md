---
title: 计算编码与距离
---

一个程序只能看到文本的一小部分，而有些伙伴在它之外。

::: algorithm alg:orn-meshalkin (Meshalkin 关于有限文本的编码)
*输入：* 用符号 $(t_j, b_j)$ 表示 $j = 1, \dots, N$。 *输出：* $y_1, \dots, y_N$，其中第一位可能未知，且无配对伙伴的左括号个数。

1. 从一个空栈开始。对$j = 1, \dots, N$执行步骤2和步骤3。
2. 若$t_j = 1$，将$b_j$压入栈，并令$y_j = o$。
3. 若$t_j = -1$存在且栈非空，则取其栈顶位$b$，并令$y_j = (b, b_j)$。若栈为空，则$y_j$的第一位未知。
4. 返回$y$和栈的高度。
:::

```go file=examples/N16/codes/codes.go region=encode
// Encode applies Meshalkin's code to a finite text. If the partner of a close
// bracket is before the text, its first bit is Unknown. The number open counts
// the open brackets without a partner in the text.
func Encode(x []Bracket) (y []Pair, open int) {
    y = make([]Pair, len(x))
    var stack []int
    for j, s := range x {
        if s.Open {
            stack = append(stack, s.Bit)
            y[j] = Pair{Open: true}
            continue
        }
        y[j] = Pair{First: Unknown, Second: s.Bit}
        if n := len(stack); n > 0 {
            y[j].First = stack[n-1]
            stack = stack[:n-1]
        }
    }
    return y, len(stack)
}
```

时间增长如同 $N$。在 @lem:orn-open 时，末尾开放括号的平均数量为 $\frac12 (1 + u_1 + \dots + u_{N-1})$，约为 $\sqrt{2N/\pi}$。对于 $N = 10^6$，该平均值为 $797$。该包的测试文本，使用固定种子 $1$，以 $24$ 结束。

## 块之间的距离

对于$\bar d$，我们比较块。设$d_n(\mu, \nu)$是两个块$x_0 \dots x_{n-1}$与$y_0 \dots y_{n-1}$的分布的所有耦合中，位置$0, \dots, n - 1$满足$x_i \ne y_i$的平均份额的最小值。这是一个运输问题，程序对较小的$n$能精确求解。

::: proposition prop:orn-blocks (由块得到距离)
对每个$n$都有$d_n(\mu, \nu) \le \bar d(\mu, \nu)$，并且$d_n(\mu, \nu) \to \bar d(\mu, \nu)$。
:::

::: proof
取$\bar d$的一个最佳$\lambda$。在$\lambda$下，$x$与$y$的块被耦合起来；由平移不变性，平均份额为$\lambda \{ x_0 \ne y_0 \}$。这就是第一个结论。

现在设$\omega_n$是文本对上的测度，它在$0, \dots, n - 1$处的块取最佳耦合，其余符号固定。设$\lambda_n = \frac1n \sum_{k<n} (\sigma \times \sigma)^k_* \omega_n$。则$\lambda_n \{ x_0 \ne y_0 \} = d_n(\mu, \nu)$。$x$的一个柱集，除有限个平移外，在这些平移下都落在块内；这个平移个数与$n$无关。因此它在$\lambda_n$下的测度趋近于它在$\mu$下的值。$y$和$\nu$也一样。由紧性，每个子列都有一个子列弱收敛到某个测度$\lambda$。该测度不变，而且它的两个边缘分布分别是$\mu$和$\nu$。所以沿这个子列有$\lim d_n = \lambda \{ x_0 \ne y_0 \} \ge \bar d(\mu, \nu)$。结合第一个结论，二者相等。
:::

对于@fig:orn-dbar的硬币，程序给出$d_1 = d_2 = d_3 = 0.1$。

::: example ex:orn-sticky (一枚粘性硬币)
硬币保持上次朝向的概率为$\frac34$。两面出现频率相等，因此与公平硬币的距离$d_1$为$0$。对于$n = 2, \dots, 6$，程序给出$\frac18$、$\frac5{48}$、$\frac18$、$\frac{153}{1280}$、$\frac{389}{3072}$。所以$d_n$无需增加，且$\bar d \ge \frac{389}{3072} > 0.126$。粘性硬币有$0.811$比特，因此@prop:orn-dbar-entropy仅产生$\bar d \ge 0.0288$。
:::

::: check chk:orn-computing
1. 程序一读到$x_j$就能输出$y_j$。为什么回退时做不到？
2. 证明$d_1(\mu, \nu)$是单个符号分布律的总变差距离。
3. 若对所有$d_n(\mu, \nu) = 0$成立，则$n$如何？
:::
