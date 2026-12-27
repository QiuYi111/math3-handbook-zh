---
title: 练习
---

::: exercise exr:rmc-dim-24 {level=1}
求$\operatorname{RM}(2, 4)$的参数及其对偶码的参数。它们各自能纠正多少个错误？
:::

::: exercise exr:rmc-extended-743 {level=1}
写出$\operatorname{RM}(1, 3)$的生成矩阵。证明此$[8, 4, 4]$码等价于@ex:lcod-extended的扩展码。
:::

::: exercise exr:rmc-transform-and {level=1}
计算$F(x) = (-1)^{x_1 x_2}$在$\mathbb{F}_2^2$上的变换，使用@alg:rmc-fht。找出$\operatorname{RM}(1, 2)$到$x_1 x_2$的全部最邻近词。
:::

::: exercise exr:rmc-hadamard-12 {level=1}
取一个阶数为12的哈达玛矩阵，其第一列为全1。它的各行及其负值构成24个长度为12的二进制字。哪些距离会出现？使用该矩阵的12行，并删除第一个字母。证明这两个码分别具有其长度和距离下的最大可能码字数量。
:::

::: exercise exr:rmc-dim-q {level=2}
证明：在 $m$ 变量上、每个变量次数不超过 $q - 1$ 的两个不同的 $\mathbb{F}_q$ 多项式，在 $\mathbb{F}_q^m$ 上定义出不同的函数。由此推导出阶为 $r$ 的广义 Reed-Muller 代码的维数，并计算当 $q = 3$、$m = 2$ 和 $r = 2, 3$ 时的具体值。
:::

::: exercise exr:rmc-uuv-dual {level=2}
设$C_1$和$C_2$是长度为$n$、定义在$\mathbb{F}_q$上的线性码。证明码@eq:rmc-uuv的对偶码是$\{(a - b, b) : a \in C_1^{\perp}, \ b \in C_2^{\perp}\}$。利用此结果及@prop:rmc-recursion，通过关于$m$的归纳法给出@thm:rmc-dual的第二个证明。
:::

::: exercise exr:rmc-flats {level=2}
设$V$是$\mathbb{F}_2^m$的一个维数为$m - r$的子空间，且设$b \in \mathbb{F}_2^m$。证明在$\operatorname{RM}(r, m)$中，字母1恰好位于$b + V$的位置的词是权值最小的词。当$\operatorname{RM}(2, 4)$和$\operatorname{RM}(2, 5)$时，计算这些词的数量。证明当$r = 1$和$r = m - 1$时，不存在其他权值最小的词，且满足$m \ge 2$。
:::

::: exercise exr:rmc-grid {level=2}
设$A_1, \dots, A_m$是域中的有限非空子集，对每个$i$，设$f \ne 0$是关于$x_i$次数不超过$d_i < |A_i|$的多项式。证明$f$在$A_1 \times \dots \times A_m$中至少有$\prod_i (|A_i| - d_i)$个点处非零。将其与@prop:rmc-zeros-q在$x_1^2 x_2^2$上关于$\mathbb{F}_5$的情形比较。
:::

::: exercise exr:rmc-bent {level=2}
证明长度为$2^m$的二进制字词到$\operatorname{RM}(1, m)$的距离最多为$2^{m-1} - 2^{m/2 - 1}$。证明$x_1 x_2 + x_3 x_4$在$m = 4$时取等。
:::

::: exercise exr:rmc-lean {level=2 lean=true}
在 Lean 4 中使用 Mathlib，设$F$为有限域，设$f \ne 0$为变量`Fin m`的多项式。证明$f$乘以$|F|$的零点个数至多为`f.totalDegree`乘以$|F|^m$。使用`MvPolynomial.schwartz_zippel_totalDegree`。为何这种形式对$m = 0$也很好？
:::

::: exercise exr:rmc-cyclic {level=3}
1. 设$M$是定义在$\mathbb{F}_2$上的可逆$m \times m$矩阵，且$b \in \mathbb{F}_2^m$。证明$c \in \operatorname{RM}(r, m)$蕴含字$x \mapsto c(Mx + b)$属于$\operatorname{RM}(r, m)$。
2. 设 $m \ge 2$，且让 $\alpha$生成 $\mathbb{F}_{2^m}^\times$。通过基将 $\mathbb{F}_{2^m}$与 $\mathbb{F}_2^m$关联。证明形如 $(c(1), c(\alpha), \dots, c(\alpha^{2^m - 2}))$且长度为 $c \in \operatorname{RM}(r, m)$的字构成一个循环码。
3. 求此代码对应的$r = m - 2$的零点。
:::

::: exercise exr:rmc-vote-erasures {level=3}
设$0 \le r < m$。一个词$\operatorname{RM}(r, m)$带有$e$个错误字母和$s$个被擦去的字母，其中$2e + s < 2^{m-r}$。需要擦去一个字母的投票不予投出。证明：被投出的多数投票能得出所有系数。
:::

::: exercise exr:rmc-beyond {level=3}
设 $0 \le r < m$。证明不存在解码器能够纠正所有 $2^{m-r-1}$ 错误模式的 $\operatorname{RM}(r, m)$。然后找出一个词 $y$，以及两个与它距离为 $2^{m-r-1}$ 的码字，并说明当 $r = 0$ 时，@alg:rmc-majority 对它的返回结果。
:::

::: exercise exr:rmc-local-r {level=3}
设$c \in \operatorname{RM}(r, m)$与$r \ge 1$，且设$y$与$c$最多在$\delta 2^m$个位置上不同。给出一个随机过程，该过程读取$2^r$个$y$的字母，并对给定的$S$与$|S| = r$返回系数$a_S$，成功概率至少为$1 - 2^r \delta$。对于哪些$\delta$而言，该方法优于抛硬币？与@thm:rmc-majority中的错误数相比如何？
:::

::: exercise exr:rmc-compute {level=2 compute=true}
编写一个用于$\operatorname{RM}(1, 5)$的解码器，结合@alg:rmc-fht。取种子为1的10,000个随机码字，将每个码字的7个随机位置进行修改。检查解码器能否还原出每一个原始码字。为什么这是对程序的测试，而不是对定理的验证？接着将修改位置改为8、9和10个，并统计错误结果和并列情况。
:::

::: exercise exr:rmc-paper {level=4 source=reed1954}
兰兰在1954年为穆勒发现的码类给出了他的解码器。

1. 设$r < m$，设$y$为任意一个词，设$g$为@alg:rmc-majority返回的词。证明：若$d(y, g) \le 2^{m-r-1} - 1$，则$g$是唯一的最近码字。否则，发生了超过$2^{m-r-1} - 1$个错误。
2. 统计所有对 $\operatorname{RM}(2, 5)$ 中二次项和一次项系数的投票所进行的加法运算次数。
3. 在论文中，找出位置是如何描述的，哪些和用于系数，以及解码器如何处理平局。
:::
