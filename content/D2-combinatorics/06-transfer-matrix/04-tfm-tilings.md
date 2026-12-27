---
title: 多米诺铺砖
---

本章开头提出了用多米诺骨牌铺满条带的问题。本节通过手工方法解答了高度为2和3的条带问题，并对任意高度$m$采用大小为$2^m$的转移矩阵进行求解。本节最后给出Kasteleyn、Temperley和Fisher关于任意尺寸棋盘的公式，此处不作证明。

## 铺砖与切割状态

::: definition def:tfm-domino-tiling (多米诺铺砖)
多米诺是一块由$1 \times 2$或$2 \times 1$个单位正方形组成的矩形。一个$m$行$n$列单位正方形棋盘的**多米诺铺砖**，是一组覆盖棋盘上每个方格恰好一次的多米诺。每块多米诺正好压住棋盘上两个相邻的方格（共一条边）。
:::

::: lean def:tfm-domino-tiling
:::

铺砖是指网格图中顶点为方格的完美匹配，如同D1章节中关于匹配的练习所示。一块有$mn$个奇数的棋盘无法铺砖，因为每块多米诺牌覆盖两个方格。

给行标号$0, 1, \dots, m - 1$，给列标号$1, \dots, n$。沿着列$j$与列$j + 1$之间的线把棋盘剪开。横放的多米诺可以跨过这条剪口，剪口的状态就是跨过剪口的那些行的集合。我们把状态写成一个 $m$ 位的二进制字，或者把它看作以这些二进制位为各位的数，其中第$r$行对应第$2^r$位。第一列之前的剪口和最后一列之后的剪口的状​​态都是 0，因为没有多米诺伸出棋盘。

列$j + 1$的铺法只取决于它前面剪口的状态$s$。行$s$中的格子由从左伸来的多米诺覆盖。这一列其余的每个格子，要么由一块竖放的多米诺覆盖（它和正下方的格子一起占据），要么由一块横放的多米诺覆盖（它伸入下一列）。在状态上构造一个图：对于每一种从状态$s$出发、把一列填满并使其伸出的横放多米诺恰好落在行$t$中的方法，就添加一条边$s \to t$。于是棋盘的铺法就是从状态 0 出发、长度为$n$、最后回到状态 0 的路径。

::: proposition prop:tfm-domino-2n (2 × n 长方条的铺砌) {lean="none: this library has only the powers of the transfer matrix, not the number of the tilings"}
一块$2 \times n$条带的多米诺铺砖数是斐波那契数$F_{n+1}$。
:::

::: proof
从状态 0 出发，这一列可以是一块竖放的多米诺，回到状态 0；也可以是两块横放的多米诺，到达状态 3。从状态 3 出发，这一列已经填满，下一个状态是 0。状态 1 和 2 从状态 0 出发无法到达。因此，在状态 0 和 3 上的转移矩阵就是斐波那契矩阵@sec:tfm-walks，它的$n$次幂的第$(0, 0)$个元素是$F_{n+1}$，这是利用我们之前求出的公式得到的。
:::

这就是@exr:rec-domino-strip的计数$d_n$，现在用路径来看。

## 高为3的条带

对于$m = 3$，共有八个状态。从状态 0 出发，一列有三种填法。三块横放的多米诺到达状态 7。在第 0、1 行放一块竖放的多米诺，在第 2 行放一块横放的多米诺，到达状态 4。在第 0 行放一块横放的多米诺，它下面放一块竖放的多米诺，到达状态 1。从状态 7 出发，这一列已经填满，下一个状态是 0。从状态 1 出发，第 1、2 行是空的，可以放一块竖放的多米诺到达 0，也可以放两块横放的多米诺到达 6。从状态 6 出发，只有第 0 行是空的，放一块横放的多米诺到达 1。状态 4 和 3 分别是状态 1 和 6 的镜像。@fig:tfm-domino-states画出了这个图。

::: figure fig:tfm-domino-states {fig=d2-tfm-domino-states width=0.95}
$3 \times n$条带从状态 0 出发能到达的六个剪口状态，以及它们之间的十条边。每个状态画成一列，其中从左伸入覆盖的部分涂上颜色。$3 \times n$条带的一个铺砖，就是状态 0 处长度为$n$的一条闭合路径。
:::

状态 2 和 5 从未出现，因为从状态 2 出发，自由行 0 和 2 不相邻，两者都需要平放的多米诺骨牌，从而到达状态 5；而从状态 5 出发，下一个状态是 2。

::: proposition prop:tfm-domino-3n (3 × n 长方条的铺砌) {lean="none: needs a transfer matrix for the `3 × n` strip, long"}
设$t_n$为$3 \times n$条带的多米诺铺砖数。则
$$ \sum_{n \ge 0} t_n x^n = \frac{1 - x^2}{1 - 4x^2 + x^4} , $$ {#eq:tfm-domino-3n}
所以当$n$为奇数时$t_n = 0$，当$n \ge 4$为偶数时$t_n = 4 t_{n-2} - t_{n-4}$，其中$t_0 = 1$，$t_2 = 3$。
:::

::: proof
设$T(x)$为从 0 到 0 的路径的生成函数，$U(x)$为从 1 到 0 的路径的生成函数。由对称性，$U(x)$也计数从 4 到 0 的路径。长度至少为 1 的从 0 到 0 的路径，或者以$0 \to 7 \to 0$开头，或者先走到 1，或者先走到 4。从 1 到 0 的路径，或者以这一步$1 \to 0$开头，或者以$1 \to 6 \to 1$开头。所以
$$ T = 1 + x^2 T + 2x U , \qquad U = x T + x^2 U . $$
由第二个方程得$U = xT/(1 - x^2)$。代入第一个方程，再乘以$1 - x^2$：
$$ T \bigl( (1 - x^2)^2 - 2x^2 \bigr) = 1 - x^2 , $$
并得$(1 - x^2)^2 - 2x^2 = 1 - 4x^2 + x^4$。递推关系就是把分母按@thm:gf-rational的方式读出。
:::

八个状态的完整矩阵给出$\det(I - xA) = (1 - 4x^2 + x^4)(1 - x^2)^2$，而多余的因子会像奇数段单词那样消去。$y^2 - 4y + 1$的根是$2 \pm \sqrt 3$，所以$t_{2k}$的增长速度与$(2 + \sqrt 3)^k$相当，精确公式见@exr:tfm-domino-three-formula。

## 任意高度的板

对于高度为$m$的棋盘，转移矩阵$T_m$的大小为$2^m$。状态$s$对应的那一行，是从这一列的顶部开始填来确定的。在遇到空行$r$时，我们或者放一块横放的多米诺，这会使下一个状态加上$r$；或者在第$r$行和第$r + 1$行放一块竖放的多米诺，前提是第$r + 1$行也是空的。

::: algorithm alg:tfm-domino (多米诺铺砖的转移矩阵)
1. 输入：高度 $m$；输出：$2^m \times 2^m$矩阵 $T_m$
2. 对每个状态$s = 0, 1, \dots, 2^m - 1$：调用$\mathrm{fill}(s, 0, 0)$
3. $\mathrm{fill}(s, r, t)$:
4. | 如果$r = m$：将条目$(s, t)$加 1 并返回
5. | 如果第$r$行属于$s$：执行$\mathrm{fill}(s, r + 1, t)$并返回
6. | $\mathrm{fill}(s, r + 1, t \cup \{r\})$
7. | 如果$r + 1 < m$且第$r + 1$行不属于$s$：执行$\mathrm{fill}(s, r + 2, t)$
:::

函数`DominoMatrix`位于`examples/D2/transfer`中，它按这些步骤执行，并把状态看作位掩码：

```go file=examples/D2/transfer/transfer.go region=domino
var fill func(r, next int)
fill = func(r, next int) {
    switch {
    case r == m:
        T[s][next]++
    case s&(1<<r) != 0: // covered from the left
        fill(r+1, next)
    default:
        // a horizontal domino reaches into the next column
        fill(r+1, next|1<<r)
        // a vertical domino covers the rows r and r + 1
        if r+1 < m && s&(1<<(r+1)) == 0 {
            fill(r+2, next)
        }
    }
}
fill(0, 0)
```

函数`Domino(m, n)`把状态 0 的向量乘以$T_m$，重复$n$次，然后读取状态 0 对应的分量，大约需要$4^m n$次运算。对于棋盘，它给出$\texttt{Domino}(8, 8) = 12\,988\,816$。测试验证了$T_3$给出的数就是@prop:tfm-domino-3n的数，并且`DetIMinusXA`关于$T_3$是上面的多项式。

对于固定的高度$m$，$m \times n$棋盘的铺砖生成函数是有理的（由@thm:tfm-transfer可知），其分母的次数至多为$2^m$。这一次数随$m$增长得很快，而对于正方形$n \times n$棋盘，转移矩阵给不出闭式解。Kasteleyn，以及 Temperley 和 Fisher，在 1961 年用另一种方法找到了闭式解，这种方法把计数写成一个带符号的网格图矩阵的行列式。

::: theorem thm:tfm-kasteleyn (Kasteleyn、Temperley 和 Fisher) {lean="none: Kasteleyn matrices and their eigenvalues, long"}
一个$m$行和$n$列的棋盘的多米诺骨牌铺法数量是
$$ \prod_{j=1}^{\lceil m/2 \rceil} \prod_{k=1}^{\lceil n/2 \rceil} \Bigl( 4 \cos^2 \frac{j \pi}{m + 1} + 4 \cos^2 \frac{k \pi}{n + 1} \Bigr) . $$ {#eq:tfm-kasteleyn}
:::

我们不证明这个定理。当$m$和$n$均为奇数时，包含$j = (m + 1)/2$和$k = (n + 1)/2$的因子为0，这正是应有的结果。对于$m = n = 2$，乘积是单一因子$4 \cdot \tfrac14 + 4 \cdot \tfrac14 = 2$。对于$m = n = 8$，乘积是$12\,988\,816$，即转移矩阵的个数，而@fig:tfm-kasteleyn则选取其中一种铺法。对`examples/D2/transfer`的检验，是将@eq:tfm-kasteleyn与`Domino`在所有$m, n \le 8$上进行比较。

::: figure fig:tfm-kasteleyn {fig=d2-tfm-kasteleyn width=0.55}
$8 \times 8$棋盘 12,988,816 种多米诺铺砖中的一种。横放的多米诺涂一种颜色，竖放的多米诺涂另一种颜色。
:::

::: check chk:tfm-tilings
1. 画出$3 \times 2$条带的三种铺砖方式，并为每种方式给出状态路径。
2. 使用@prop:tfm-domino-3n求$t_8$和$t_{10}$。
3. 将@eq:tfm-kasteleyn代入$m = 2$和$n = 3$，并与@prop:tfm-domino-2n比较。
:::
