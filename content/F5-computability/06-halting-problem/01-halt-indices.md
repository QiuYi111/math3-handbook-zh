---
title: 程序作为数字
---

第一章为每个寄存器程序赋予一个编号，并让每个编号对应一个程序：$\#\mathrm{halt} = 0$、$\#\mathrm{inc}(r) = 2r + 1$、$\#\mathrm{dec}(r, k) = 2\pi(r, k) + 2$，而程序$I_1, \dots, I_n$得到的编号是$\operatorname{code}(\# I_1, \dots, \# I_n)$（@prop:rgm-numbering）。本节给出该编号方案中各部分的名称，供本卷后续内容使用。

::: definition def:halt-index (索引，定义域)
设$f \colon \mathbb{N}^k \rightharpoonup \mathbb{N}$可计算。满足$\varphi^{(k)}_e = f$的数$e$是$f$的一个**索引**。$\varphi_e$的定义域是
$$ W_e = \{ x \in \mathbb{N} : \varphi_e(x) \downarrow \}, $$
使$P_e$停机的所有输入的集合。
:::

::: lean def:halt-index
:::

@fig:halt-numbering列出了前二十个程序。其中大多数一运行就停机。$P_2$是$\mathrm{inc}(0)$，计算常数$1$，因此$W_2 = \mathbb{N}$。再往后，$P_{22} = \mathrm{dec}(0, 1)$对每个输入都循环，因此$W_{22} = \emptyset$。当且仅当$x = 0$时$P_{56} = \mathrm{dec}(1, 1)$循环，因此$W_{56} = \{ x : x \ge 1 \}$；而$P_{3566} = \mathrm{dec}(1, 0), \mathrm{dec}(0, 2)$只在$0$时停机，因此$W_{3566} = \{ 0 \}$。程序的编号随程序长度增长得很快：第一章的 Add 程序有七条指令，其编号有$99$位。

::: figure fig:halt-numbering {fig=f5-halt-numbering width=1.0}
$P_0, \dots, P_{19}$按编号顺序列出，并给出每个程序所计算的一元函数。程序到达$\mathrm{halt}$或程序中没有的指令编号时就会停机，因此$\mathrm{dec}(0, 0)$立即停机，结果为$R_0 = 0$。
:::

关于编号的两个事实贯穿本章。映射$e \mapsto P_e$和映射$P \mapsto$的编号由算法计算，所用的是第一章中的函数`ProgramOf`和`ProgramCode`。而且每个可计算函数都在这个列表中出现无穷多次。

::: proposition prop:halt-padding (填充引理)
存在一个原始递归函数 $\operatorname{pad}$，对每一个 $\varphi^{(k)}_{\operatorname{pad}(e)} = \varphi^{(k)}_e$ 和 $\operatorname{pad}(e) > e$，对于每一个 $e$ 和 $k$都成立。因此，每个可计算函数都有无穷多个索引：$e < \operatorname{pad}(e) < \operatorname{pad}(\operatorname{pad}(e)) < \cdots$。
:::

::: proof
设$\operatorname{pad}(e)$为紧跟在$P_e$之后的一个$\mathrm{halt}$。若$P_e$有$n$条指令，则新程序中第$n + 1$条指令为$\mathrm{halt}$。一段$P_e$在遇到$\mathrm{halt}$或超出$1, \dots, n$的指令编号时停止，而新程序也在这些情况下停止，因为第$n + 1$条指令是$\mathrm{halt}$。因此，两段运行的步骤完全一致。

在编码中，$\operatorname{pad}$用$\operatorname{code}(0) = 1$替换$e = 1 + \pi(a_1, 1 + \pi(a_2, \dots 1 + \pi(a_n, 0)))$中最内层的$0$。由于$\pi(m, n)$随$n$增加，每层嵌套都会增加，因此$\operatorname{pad}(e) > e$。该函数是原始递归的，依据@prop:prec-coding：它解码$e$，附加$0$，再进行编码，循环长度由$e$的长度所限制。
:::

::: lean prop:halt-padding
:::

第一章要求在@exr:rgm-padding中存在无穷多个索引；**填充引理**补充说明原始递归函数会生成这些索引，并且该函数是递增的。第八章在递归定理中使用了这种形式。

::: check chk:halt-indices
1. 哪些 @fig:halt-numbering 程序计算常数 $0$，哪些计算常数 $1$？
2. $W_{11}$是什么？计算$\operatorname{pad}(2)$。
3. 为何在程序开头添加$\mathrm{halt}$不会产生填充？
:::
