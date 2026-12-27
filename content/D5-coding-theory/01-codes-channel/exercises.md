---
title: 练习
---

::: exercise exr:chan-distances-five {level=1}
设$C = \{10110, 01101, 11000, 00011\}$。计算六个距离、权重、$d(C)$、速率和相对距离。$C$能纠正多少个错误？证明@ex:chan-no-six的计数并不能排除$(5, 5, 3)$码，尽管`MaxCode`的搜索找不到这样的码。
:::

::: exercise exr:chan-ball-small {level=1}
列出$\{0, 1\}^7$中$B(0000000, 1)$的8个词，以及$\{0, 1, 2\}^4$中$B(0000, 1)$的9个词。检查$V_2(7, 1) = 8$、$V_3(4, 1) = 9$和$V_2(10, 2) = 56$与@eq:chan-ball-volume是否一致。展示$2^4 \cdot V_2(7, 1) = 2^7$和$3^2 \cdot V_3(4, 1) = 3^4$。
:::

::: exercise exr:chan-six {level=1}
一个码的最小距离为6。它能检测多少个错误？最近码字解码能纠正多少个错误？如果存在距$y$不超过2的码字，解码器就返回它；否则报告错误。证明它最多能纠正2个错误，并且对每个3错误的模式都报告错误。
:::

::: exercise exr:chan-entropy-values {level=1}
计算$h(0.01)$、$h(0.1)$和$h(0.25)$，精确到三位数字；计算$1 - h(p)$在$p = 0.01$和$0.1$时的值。证明$h(x) = h(1 - x)$。求满足$1 - h(p) = 1/2$的$p < 1/2$，精确到两位数字。
:::

::: exercise exr:chan-metric-equality {level=2}
设$x, y, z \in A^n$，其中$A$是任意字母表。证明：$d(x, z) = d(x, y) + d(y, z)$当且仅当对每个$i$都有$y_i \in \{x_i, z_i\}$。由此推出：使等号成立的$y$恰好有$2^{d(x, z)}$个。当$A = \{0, 1\}$时，用立方体$Q_n$中的最短路径解释这个计数。
:::

::: exercise exr:chan-ml-qary {level=2}
$q$元对称信道以概率$p$出错：它以概率$1 - p$保留每个符号，并以概率$p/(q - 1)$独立地把它替换为另外$q - 1$个符号中的每一个。用$d(x, y)$表示$\mathbb{P}(y \mid x)$。证明：当$0 < p < 1 - 1/q$时，最大似然解码就是最近码字解码。当$p = 1 - 1/q$时，信道会怎样？
:::

::: exercise exr:chan-correct-sharp {level=2}
设$C$是$d$最小距离的码，设$c, c' \in C$是满足$d(c, c') = d$的码字。证明$C$不能检测$d$个错误。当$2t \ge d$时，找出满足$d(y, c) \le t$的$y$，使得$c$不是距$y$最近的唯一码字。所以@thm:chan-correct-detect是紧的。
:::

::: exercise exr:chan-hamming-fail {level=2}
计算汉明码在$p = 0.01$和$p = 0.001$时的失效概率$1 - (1 - p)^7 - 7p(1 - p)^6$。证明当$p \to 0$时它等于$21 p^2 + O(p^3)$，解释数字21，并与不用码的4位情形下的$1 - (1 - p)^4$比较。
:::

::: exercise exr:chan-weight-parity {level=2}
对$x, y \in \mathbb{F}_2^n$，设$x \wedge y$在$x$和$y$都为1的位置上取1，其他位置取0。证明$\operatorname{wt}(x + y) = \operatorname{wt}(x) + \operatorname{wt}(y) - 2 \operatorname{wt}(x \wedge y)$。由此推出：所有码字权重都为偶数的二进制码，所有距离都为偶数。在汉明码的每个码字后加一位，使其权重为偶数，证明结果是一个$(8, 16, 4)$码。
:::

::: exercise exr:chan-repetition-bound {level=2}
当$p = 0.1$时，计算长度为5的重复码的失效概率$P_5$，并与@prop:chan-repetition中的界比较。用计算机找出使$P_n < 10^{-6}$成立的最小奇数$n$。这个码的速率是多少？
:::

::: exercise exr:chan-compute-bsc {level=2 compute=true}
用`examples/D5/channel`中的`Simulate`，把$10^5$个4比特的随机数据字（种子1）经二进制对称信道发送，分别使用重复码和汉明码，信道取$p = 0.05$。以标准差为单位，把失效次数与@sec:chan-channel中的公式比较。对$p = 0.01$和$p = 0.2$重复实验。是否存在$p < 1/2$，使汉明方案失效得更少？
:::

::: exercise exr:chan-lean-triangle {level=2 lean=true}
在 Lean 4 中用 Mathlib，证明`Fin n → ZMod 2`上的汉明距离是对称的并满足三角不等式，使用`hammingDist_comm`和`hammingDist_triangle`。证明它等于差的权重（`hammingDist_eq_hammingNorm`），并用`decide`计算两个长度为5的词之间的距离。
:::

::: exercise exr:chan-ball-entropy-limit {level=3}
设 $q \ge 2$ 和 $0 \le x \le 1 - 1/q$。证明
$$ \lim_{n \to \infty} \frac{1}{n} \log_q V_q(n, \lfloor xn \rfloor) = h_q(x) . $$
也证明对于$1 - 1/q < x \le 1$，极限为1。
:::

::: exercise exr:chan-shannon-bec {level=3}
设$0 \le p < 1$和$0 < R < 1 - p$。证明二元擦除信道（擦除概率为$p$）的@thm:chan-shannon-bsc形式成立。对所有足够大的$n$，求一个长度为$n$、有$2^{\lceil Rn \rceil}$个码字的码，使每个码字的失效概率都低于$\varepsilon$。使用的解码器返回唯一一个与$y$在所有到达的比特上一致的码字。
:::

::: exercise exr:chan-bec-linear {level=3}
设$H$是一个$r \times n$的矩阵，元素在$\mathbb{F}_2$中，设$C$是它的零空间，如同A1的汉明码。一个码字$c$经二元擦除信道发送，位置集合$E$被擦除。证明：在$E$之外与$y$一致的码字满足关于未知数$c_i$（$i \in E$）的线性方程组；当且仅当$H$在$E$中的各列线性无关时，该方程组恰有一个解。对汉明码，证明任意2个擦除都能纠正；找出一组不能纠正的3个擦除，以及一组能纠正的3个擦除。
:::

::: exercise exr:chan-shannon-words {level=4 source=shannon1948}
香农[@shannon1948]指出：一个每秒产生$H$比特的信源，可以在每秒容量为$C \ge H$比特的信道上传输，误码频率可以任意小。他的例子每秒发送1000比特，每100比特错1比特。

1. 香农发现信道每秒丢失81比特，传输919比特。用$h$得出这些数。
2. 他的错误频率是消息的平均值。证明：一个具有$2^{k+1}$个码字且平均失败概率低于$\varepsilon/2$的码，包含$2^k$个码字，每个码字的失败概率低于$\varepsilon$。因此，平均形式与@thm:chan-shannon-bsc给出相同的速率。
3. 说明如何用@thm:chan-shannon-bsc把每秒900比特的信源通过这个信道发送，并使误码率低于$10^{-9}$，前提是允许长时间延迟。
:::
