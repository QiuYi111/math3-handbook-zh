---
title: 可表函数
---

@sec:inc-beta 显示，由递归定义的函数，其图像可以由 $\mathfrak{N}$ 中的公式所定义。对于不完全性定理，我们需要更多内容：一个理论的公理，而不仅仅是结构 $\mathfrak{N}$，必须能证明该函数的值。我们使用弱理论 $\mathsf{Q}$，以便结果对每个包含它的理论都成立。

::: definition def:inc-representable (可表函数与集合)
1. 一个公式$\varphi(x_1, \dots, x_k, y)$**表示**函数$f : \mathbb{N}^k \to \mathbb{N}$，是指在$\mathsf{Q}$中，对所有$n_1, \dots, n_k \in \mathbb{N}$而言
$$ \mathsf{Q} \vdash \forall y \, \bigl( \varphi(\bar{n}_1, \dots, \bar{n}_k, y) \leftrightarrow y = \overline{f(n_1, \dots, n_k)} \bigr) . $$
一个**可表示函数**是某个公式在$\mathsf{Q}$中表示的函数。
2. 一个公式$\varphi(x_1, \dots, x_k)$表示集合$R \subseteq \mathbb{N}^k$，是指在$\mathsf{Q}$中，对所有$n_1, \dots, n_k$：若$(n_1, \dots, n_k) \in R$，则$\mathsf{Q} \vdash \varphi(\bar{n}_1, \dots, \bar{n}_k)$，否则$\mathsf{Q} \vdash \neg \varphi(\bar{n}_1, \dots, \bar{n}_k)$。
:::

表示$f$的公式也在$\mathfrak{N}$中定义了$f$的图像，因为$\mathfrak{N} \models \mathsf{Q}$。反过来一般不成立：公式可能在$\mathfrak{N}$中定义图像，而$\mathsf{Q}$对它什么也证明不了。表示要求有证明，每个输入各一个。

::: example ex:inc-representable (可表函数与集合)
1. 公式$x_1 + x_2 = y$表示加法。根据@prop:pa-numerals的第一部分和$\mathsf{Q} \vdash \bar{n} + \bar{m} = \overline{n + m}$，再由等式的规则可得$\mathsf{Q} \vdash \forall y \, (\bar{n} + \bar{m} = y \leftrightarrow y = \overline{n + m})$。乘法也以同样的方式表示。
2. 根据@prop:pa-delta-zero-absolute，$\mathfrak{N}$中每一个有界公式所定义的集合都由该公式表示。因此，偶数集、素数集以及$\beta$的图像都是可表示的集合。
3. 公式$y = x_1$表示恒等函数，公式$y = \bar{7}$表示取值为$7$的常数函数。
:::

在第二个例子中，公式是有界的，因此可以靠有限搜索判定每一个实例，$\mathsf{Q}$中的证明正是按照这种搜索进行的。计算函数的程序也会进行搜索，但它的循环不一定有事先已知的界限。不过，它在给定输入上的计算仍是一个有限对象，即一条步骤序列。$\beta$函数为这条序列编码，其存在性是一个真的$\Sigma_1$句子，$\mathsf{Q}$证明了它。这就是下一个定理的思路。该定理的证明需要对程序作精确定义，F5 可计算性对程序作了精确定义，也给出了可计算函数的精确定义。

::: proposition prop:inc-representability (可表性定理，陈述如下)
1. 程序计算的每个函数$f : \mathbb{N}^k \to \mathbb{N}$都在$\mathsf{Q}$中可表示。
2. 每个集合$R \subseteq \mathbb{N}^k$，只要有一个程序能判定某个数是否属于它，就在$\mathsf{Q}$中可表示。（此处$R$指 R）
:::

这里“一个程序计算$f$”是指：该程序对每一个输入$(n_1, \dots, n_k)$都会停止，并输出$f(n_1, \dots, n_k)$。任何支持任意大小数字的编程语言都可以，例如 Go。F5 表明，通常的精确定义会得到相同的函数类，即*可计算函数*。一个集合是*可判定的*，当存在一个程序可以决定其成员关系；是*可枚举的*，当存在一个程序能恰好打印出它的所有元素。

## 编码函数是可计算的

下面需要两个函数@sec:inc-numbering。它们是可计算的，因此@prop:inc-representability适用于它们。

1. *数字符号函数*$\mathrm{num}(n) = \ulcorner \bar{n} \urcorner$。数字符号$\bar{n}$是官方字符串$S S \cdots S \, 0$，其中含$n$个$S$，所以$\mathrm{num}(n) = \langle 13, \dots, 13, 12 \rangle$中有$n$个条目，每个都是$13$。
2. *对角函数*$\mathrm{diag}$。设$\chi(x)$的哥德尔数为$m$，且满足$x = v_0$，令$\mathrm{diag}(m) = \ulcorner \chi(\bar{m}) \urcorner$为以下公式的编号：把$m$的数字符号代入$x$的所有自由出现位置后所得的公式。对其他$m$，令$\mathrm{diag}(m) = 0$。

一个程序计算$\mathrm{diag}$：用@alg:inc-decode解码$m$，把$v_0$的自由出现替换为数字符号$\bar{m}$，再用@alg:inc-encode对结果编码。$\bar{m}$中的变量不会被捕获，因为$\bar{m}$是封闭公式。根据@prop:inc-representability的第1部分，公式$\mathrm{Diag}(x, y)$在$\mathsf{Q}$中表示$\mathrm{diag}$。

对每个公理集可判定的理论$T$，@prop:inc-derivation-check的关系也是可判定的。根据@prop:inc-representability的第2部分，有一个公式表示它。@sec:inc-statements用到了这个公式。

::: check chk:inc-representable
1. 证明公式$x_1 \cdot x_1 = y$在$\mathsf{Q}$中表示函数$n \mapsto n^2$。
2. 计算 $\mathrm{num}(2)$，并求出公式 $\neg (x = 0)$的哥德尔数。哪个公式具有编号 $\mathrm{diag}(\ulcorner \neg (x = 0) \urcorner)$？
3. 公式 $\varphi(x)$ 在 $\mathfrak{N}$ 中定义了集合 $R$，并对每个 $n \in R$ 定义了 $\mathsf{Q} \vdash \varphi(\bar{n})$。$\varphi$ 在 $\mathsf{Q}$ 中表示 $R$ 吗？
:::
