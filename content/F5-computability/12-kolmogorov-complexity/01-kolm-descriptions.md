---
title: 简短描述
---

一个能打印字符串的程序就是该字符串的一种描述。本节确定字符串、机器和最短描述的长度，并证明：机器的选取只相差一个常数。

## 字符串与机器

字符串是$\{ 0, 1 \}$上的有限词，$|x|$是它的长度。我们按长度列出字符串，同一长度内按二进制数的大小排列：$\varepsilon, 0, 1, 00, 01, \dots$。编号为$n$的字符串是$\mathrm{str}(n)$，即$n + 1$的二进制表示去掉开头的$1$。因此$\mathrm{str}(4) = 01$，因为$5$的二进制表示是$101$。反过来，$\mathrm{num}(x)$是$1x$所表示的二进制数减$1$。长度为$k$的字符串共有$2^k$个，并且$|\mathrm{str}(n)| = \lfloor \log_2(n + 1) \rfloor$。

从磁带读取的程序需要知道各段在哪里结束。对字符串$s$，令$\hat{s} = 1^{|s|} \, 0 \, s$，其长度为$2|s| + 1$。读取时先数出第一个$0$之前$1$的个数，然后读取这么多个比特。因此，两个$\hat{s}$$\hat{t}$之间不存在真前缀关系，$\hat{s} \, p$也只有一种方式分解为$s$和$p$。对自然数$e$，记$\hat{e}$为$\mathrm{str}(e)$的编码。

::: definition def:kolm-complexity (机器与复杂度)
*机器*是从字符串到字符串的部分可计算函数$M$，即对某个可计算函数$f \colon \mathbb{N} \rightharpoonup \mathbb{N}$有$M(p) = \mathrm{str}(f(\mathrm{num}(p)))$。当$M(p) = x$时，称字符串$p$是$x$的一个*$M$-描述*。$x$关于$M$的复杂度是
$$ C_M(x) = \min \{ |p| : M(p) = x \}, $$
当$\infty$没有$x$的$M$-描述时，成立。设$M_e(p) = \mathrm{str}(\varphi_e(\mathrm{num}(p)))$，并设$U(\hat{e} \, p) = M_e(p)$，其中$U$在非此形式的字符串上未定义。$x$的**柯尔莫哥洛夫复杂度**为$C(x) = C_U(x)$。
:::

::: lean def:kolm-complexity
:::

每个机器都是某个$e$的$M_e$，所以$U$能模拟每台机器。$U$是一台机器，因为通用函数是可计算的（@thm:halt-universal）：在输入$q$时，从$q$的开头读出$\hat{e}$，再在剩余部分上运行程序$e$。每个字符串都有一个$U$-描述，所以$C(x)$是一个数。

## 一种小型描述语言

机器$D$有两类程序：程序$1u$输出$u$；程序$0 \, \hat{s} \, u$输出重复$\mathrm{num}(s)$次的$u$。其他程序没有输出。在 Go 中，`RunD`表示这台机器，`DescribeD`找出最短的$D$-描述：对每个满足$x = u^k$的块$u$，取字面量$1x$或重复的$u$。

::: algorithm alg:kolm-upper ($C$的上界)
输入：长度为$n$的字符串$x$。

1. 设 $p = 1x$。
2. 对于$n$的每个除数$d$，满足$x = u^{n/d}$且对应$x$的前$d$个比特$u$：若$q = 0 \, \widehat{n/d} \, u$比$p$短，则令$p \leftarrow q$。
3. 返回$p$，即$x$的最短$D$-描述。第二个上界是$8$乘以`compress/flate`对$x$压缩后的字节数（@sec:kolm-uses）。
:::

对于模式$(01)^{32}$，@fig:kolm-opening中的计数为$k = 32$、$\mathrm{str}(32) = 00001$和$\widehat{32} = 11111000001$，所以程序$0 \, \widehat{32} \, 01$长$1 + 11 + 2 = 14$比特。$\pi$的数字及其翻转都不具有$u^k$的形式（其中$k \ge 2$），所以它们的最短$D$-描述是字面量，长$65$比特。$C_D$可由@alg:kolm-upper计算，但它只识别一种模式。

## 不变性定理

更好的机器能发现更多模式。机器$U$与任何机器一样好，最多相差一个常数。

::: theorem thm:kolm-invariance (不变性定理)
对每台机器$M$，都存在常数$c_M$，使得对每个字符串$x$有$C(x) \le C_M(x) + c_M$。若$e$是$M$的指标，则可取$c_M = |\hat{e}| = 2 \lfloor \log_2(e + 1) \rfloor + 1$。
:::

::: proof
令$M = M_e$。若$M(p) = x$，则$U(\hat{e} \, p) = M_e(p) = x$，且$|\hat{e} \, p| = |\hat{e}| + |p|$。取长度为$C_M(x)$的$p$。
:::

::: lean thm:kolm-invariance
:::

这就是**不变性定理**。常数依赖于$M$和$U$，与$x$无关。同样方式从另一个编号构造的机器$U'$也满足它，所以对某常数$c$和所有$x$有$|C_U(x) - C_{U'}(x)| \le c$。关于$C$“相差一个加性常数”的结论与这种选择无关。@fig:kolm-invariance给出了证明。

::: figure fig:kolm-invariance {fig=f5-kolm-invariance width=0.9}
不变性定理的证明。机器$M_e$对$x$的描述$p$变成机器$U$对$x$的描述$\hat{e} \, p$。代价是$|\hat{e}|$比特，对每个$x$都相同。
:::

::: proposition prop:kolm-upper (上界)
1. 存在一个常数$c$，对每一个$x$都有$C(x) \le |x| + c$。
2. 对于每一个从字符串到字符串的可计算函数$f$，都存在一个常数$c_f$，使得对任意的$x$都有$C(f(x)) \le C(x) + c_f$。
:::

::: proof
1. 将@thm:kolm-invariance应用于机器$M(p) = p$，其满足$C_M(x) = |x|$。
2. 令$M(p) = f(U(p))$。则$M$是一台机器，$x$的$U$-描述$p$就是$f(x)$的$M$-描述。因此$C_M(f(x)) \le C(x)$，再由@thm:kolm-invariance即得结论。
:::

::: lean prop:kolm-upper
:::

由第1部分及@thm:kolm-invariance对于$D$，得$C(x) \le \min(|x|, C_D(x)) + c$。对于$x = (01)^k$，这得到$C(x) \le 2 \log_2(k + 1) + c'$，远低于$|x| = 2k$。

::: check chk:kolm-descriptions
1. 计算$\mathrm{str}(10)$、$\mathrm{num}(110)$以及$s = 110$的编码$\hat{s}$。
2. $D$在$0 \, 100 \, 1$和$0 \, 10$上分别输出什么？
3. 不变性定理为何不给出$C(x) \le C_M(x)$，且没有常数项？
:::
