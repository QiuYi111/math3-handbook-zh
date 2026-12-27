---
title: 综合征与余集
---

一个码字$c$被发送，$y = c + e$到达。接收端知道$y$，并希望得到$e$。校验矩阵消除了未知的码字，因为$H c^{\mathsf T} = 0$。

## syndrome 只看到错误

::: definition def:lcod-syndrome (综合征)
设$H$是$[n, k]_q$码$C$的奇偶校验矩阵。字词$y \in \mathbb{F}_q^n$的**综码**是$\mathbb{F}_q^{n-k}$中的第$s(y) = H y^{\mathsf T}$列。
:::

::: lean def:lcod-syndrome
:::

在正文中，我们将一个综合症写成一行，从上往下读。对于$y = c + e$与$c \in C$，
$$ s(y) = H c^{\mathsf T} + H e^{\mathsf T} = s(e) . $$ {#eq:lcod-syndrome-error}
解释$y$的错误是单词$e = y - c$与$c \in C$，这些是陪集$y + C$的元素，因为当$c$变化时，@def:quo-coset遍历$C$（$-c$）。它们都有相同的综合征，而没有任何其他单词具有该综合征：$s(y) = s(y')$表示$H (y - y')^{\mathsf T} = 0$，即$y - y' \in C$。因此，综合征命名了陪集。

陪集把$\mathbb{F}_q^n$划分成若干个集合，每个集合含$q^k$个词（@prop:cos-cosets-partition）。共有$q^n/q^k = q^{n-k}$个这样的集合。它们是商空间$\mathbb{F}_q^n/C$的元素，该商空间的维数为$n - k$（@thm:quo-dimension）。而$\mathbb{F}_q^{n-k}$的每一列恰好是一个陪集的伴随式。

你之前接触过的汉明码里就有这样的情形（@exr:quo-hamming）：它的8个陪集中，每个都恰好包含一个权不超过1的词。

## 陪集首和标准阵列

最近码字译码选取陪集中权最小的错误。

::: definition def:lcod-coset-leader (陪集代表元)
$C$的某个陪集的**陪集首**是该陪集中权最小的词。如果陪集中有多个权最小的词，就选定其中一个，并固定这个选择。$C$本身的陪集首是$0$。
:::

::: lean def:lcod-coset-leader
:::

$C$的**标准阵列**是一张每个陪集占一行的表。第一行列出所有码字，最前面是$0$。其他每一行以它所在陪集的陪集首$e$开头，在码字$c$所在的那一列填$e + c$。$\mathbb{F}_q^n$的每个词都恰好出现一次。译码$y$时，在表中找到它，再沿所在列向上找到顶端的码字：把$y = e + c$译成$c$。

::: example ex:lcod-array ([5,2]码的标准阵列)
设$C$由$10110$和$01011$生成。校验矩阵$H$的行是$10100$、$11010$和$01001$。码字为$00000$、$10110$、$01011$和$11101$，所以$d = 3$。共有$2^3 = 8$个陪集，每个陪集含4个词（@fig:lcod-cosets）。权为1的词以$H$的五列作为伴随式，这五列互不相同，所以它们对应五个不同的陪集。加上$C$后共有六个。最后两个陪集（伴随式分别为$101$和$111$）的陪集首的权为2。$11000$所在的陪集还含有$00101$，$01100$所在的陪集还含有$10001$。这里需要作出选择。
:::

::: figure fig:lcod-cosets {fig=d5-lcod-cosets width=1}
@ex:lcod-array中$[5, 2, 3]$码的标准阵列。接收到的词$11011$（粗线框）位于$10000$的陪集中。箭头向上指向距离为1的码字$01011$。
:::

## 校验子译码

阵列的第一列就够了。在伴随式译码中，我们做一张表，为每个伴随式$s$记下一个陪集首$e(s)$，并把$y$译成$D(y) = y - e(s(y))$。

::: theorem thm:lcod-syndrome-decoding (伴随式译码)
设$C$是一个$[n, k]_q$码，且$k < n$。设$e(s)$是伴随式为$s$的那个陪集所选的陪集首。

1. 对每个$y \in \mathbb{F}_q^n$，词$D(y)$都是离$y$最近的码字。
2. 如果发送的是$c \in C$，出现的错误是$e$，那么$D(c + e) = c$成立，当且仅当作为错误$e$的是所选的陪集首之一。
3. 如果$C \neq \{0\}$的最小距离为$d$，并且$2t + 1 \le d$，那么每个权不超过$t$的词都是其所在陪集唯一的陪集首。所以$D$能纠正$t$个错误。
:::

::: proof
第1部分中，令$e = e(s(y))$。$y$和$e$有相同的伴随式，所以$D(y) = y - e$属于$C$。对任意码字$c$，词$y - c$属于陪集$y + C$，所以$\operatorname{wt}(y - c) \ge \operatorname{wt}(e)$。因此$d(y, c) \ge \operatorname{wt}(e) = d(y, D(y))$。

第2部分中，由@eq:lcod-syndrome-error，$c + e$的伴随式是$s(e)$。所以$D(c + e) = c + e - e(s(e))$，而它等于$c$当且仅当$e = e(s(e))$，这也就是说$e$是其所在陪集所选的陪集首。

第3部分中，令$\operatorname{wt}(e) \le t$，并设$e' \neq e$属于$e$的陪集。那么$e - e'$是非零码字，所以$d \le \operatorname{wt}(e - e') \le \operatorname{wt}(e) + \operatorname{wt}(e')$。因此$\operatorname{wt}(e') \ge d - t \ge t + 1 > \operatorname{wt}(e)$，$e$是唯一权最小的词。结合第2部分，证明完成。
:::

::: lean thm:lcod-syndrome-decoding
:::

::: algorithm alg:lcod-syndrome-table (陪集首表)
输入：$[n, k]_q$码的校验矩阵$H$。输出：对每个伴随式$s$，给出一个陪集首$e(s)$。

1. 把所有$q^{n-k}$个伴随式都标记为“空”
2. 对$w = 0, 1, 2, \dots$依次做以下步骤，直到没有空的伴随式为止
3. | 对每个权为$w$的词$e$
4. | | 计算 $s = H e^{\mathsf T}$
5. | | 如果$s$为空，就令$e(s) \leftarrow e$，并把$s$标记为“已填”
6. 返回表格
:::

::: lean alg:lcod-syndrome-table
:::

这些词按权从小到大排列，所以第一个具有伴随式$s$的词在其余陪集中权最小。在`examples/D5/linear`中，这一步是`SyndromeTable`。

::: example ex:lcod-hamming-decode (汉明码的表格)
对于@eq:hamming-matrix，表中伴随式$000$对应的条目是$0$；其余七个伴随式，各对应一个只在相应列位置有一个1的词。对于$y = 0110111$，伴随式是$101$，即第五列，所以译码得到$D(y) = 0110011$（@fig:lcod-syndrome）。程序包的测试确认，所有$16 \cdot 7$种“码字加单个错误”的组合都被译回该码字。
:::

::: figure fig:lcod-syndrome {fig=d5-lcod-syndrome width=1}
兰兰在汉明码中对$y = 0110111$进行伴随式译码。表有8行，而该码有16个码字。
:::

## 成本

表中有$q^{n-k}$个条目；在码中逐个查找要比较$q^k$个码字。@ex:lcod-hamming-columns中的$[63, 57, 3]$码有$2^{57} \approx 1.4 \cdot 10^{17}$个码字，表中有$2^6 = 64$个陪集首。

当码率$1/2$时，两个数相等。对于$[100, 50]$码，两者都是$2^{50} \approx 10^{15}$，这两种方法都不可行。

::: pitfall pit:lcod-leader-error (陪集首只是一个猜测)
译码器找到的是最明符合接收结果的错误，而不一定是真正的错误。在@ex:lcod-array中，错误$11000$和$00101$有相同的伴随式。如果信道产生的错误不在表中，译码器会返回一个错误的码字，而且不会发出警告。
:::

::: check chk:lcod-syndrome
1. 用@fig:lcod-cosets中的数组译码$11110$和$00111$。
2. 二元$[23, 12, 7]$码存在（第三章）。它有多少个陪集？证明每个陪集首的权重至多为3。使用$V_2(23, 3) = 2048$。
3. $H$的各行被$BH$的各行替换，其中$B$可逆。伴随式如何变化？解码器会改变吗？
:::
