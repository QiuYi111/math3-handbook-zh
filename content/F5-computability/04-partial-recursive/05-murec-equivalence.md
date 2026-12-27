---
title: 模型的等价性
---

现在有三种可计算函数的定义摆在眼前：通过寄存器程序（@def:rgm-computable）、通过图灵机（@def:turm-computable）以及通过递归项（@def:murec-partial-recursive）。它们以不同的方式提出，具有不同的基本操作，但彼此一致。

::: theorem thm:murec-equivalence (模型等价性) {lean="none: the proof needs the normal form and the programs for the partial recursive functions, which this library has not stated yet"}
对于一个部分函数 $f \colon \mathbb{N}^k \rightharpoonup \mathbb{N}$ 与 $k \ge 1$，下列条件等价：

1. $f$可由寄存器程序计算；
2. $f$是图灵可计算的；
3. $f$是部分递归的。

此外，$f$是总递归的，当且仅当它是总递归且可计算的。
:::

::: proof
1 与 2 由@thm:turm-equivalence可知等价。3 推出 1 由@thm:murec-recursive-computable可知，1 推出 3 由@thm:murec-normal-form可知。最后一句成立，因为全递归函数就是全定义的部分递归函数。
:::

@fig:murec-opening的每个箭头都是一个编译器：它把一个模型中的描述转成另一个模型中的描述，且两者表示同一个函数。第 2 章和@sec:murec-to-machines中的编译器是可以运行的程序，程序包`tm`和`mu`就是这样做的。从寄存器程序到递归项的箭头也是编译器：项$U(\mu s \, [\, T_k(e, x, s) \,])$由$e$写出，其中$T_k$和$U$对所有程序都一样固定。

由于这三类函数一致，本卷用“可计算的”“部分递归的”和“图灵可计算的”指同样的部分函数，并选用使论证最简的模型。全可计算函数就是全递归函数。一个集合是可判定的，当且仅当它的指示函数是可计算的（@def:rgm-decidable），这与@def:murec-total-recursive意义下的“递归”相同。

## 字符串、整数和列表

模型在数上计算，第 1 章的编码把计算推广到其他有限对象。字符串、整数或列表上的函数是可计算的，当且仅当它在编码上诱导的函数是可计算的。对整数，我们用编码$\zeta(n) = 2n$（$n \ge 0$）和$\zeta(n) = -2n - 1$（$n < 0$），于是$0, 1, 2, 3, 4, \dots$对应$0, -1, 1, -2, 2, \dots$。自然数列表用@thm:rgm-sequence-coding的编码，$\{1, \dots, b\}$上的字符串用@prop:rgm-strings的编码$\operatorname{str}_b$。

::: proposition prop:murec-strings (在码上计算) {lean="none: the proof is long and is left to a later pass"}
下面这些关于编码的函数都是原始递归的。

1. 对于$\{1, \dots, b\}$上的字符串：最后一个字母、去掉最后一个字母后的部分、在末尾添加一个字母、长度以及连接操作。
2. 字符串的两种编码之间的转换：从$\operatorname{str}_b(w)$到$\operatorname{code}(w)$，即把$w$的字母序列编码，以及反向转换。
3. 对整数：符号、绝对值、加法、减法和乘法，都以$\zeta$为编码。
4. 对于列表：长度、第$i$项、在前面添加一项、连接与反转。
:::

::: proof
1. @prop:rgm-strings的第 2 部分给出$\operatorname{last}(z) = \operatorname{rem}(z \mathbin{\dot -} 1, b) + 1$、$\operatorname{rest}(z) = \operatorname{quot}(z \mathbin{\dot -} \operatorname{last}(z), b)$和映射$z \mapsto bz + c$；它们对$z > 0$都是原始递归的，在$z = 0$时用分情况定义取$0$。令$\operatorname{rest}^{(n)}$为$\operatorname{rest}$迭代$n$次，这是关于$n$的原始递归。由于$z > 0$时$\operatorname{rest}(z) < z$，长度为$|z| = \mu n \le z \, [\, \operatorname{rest}^{(n)}(z) = 0 \,]$。连接是$(u, v) \mapsto u \cdot b^{|v|} + v$。
2. 从$\operatorname{str}_b$到$\operatorname{code}$：令$S(z, 0) = 0$和$S(z, n + 1) = \operatorname{cons}(\operatorname{last}(\operatorname{rest}^{(n)}(z)), S(z, n))$。则$S(z, n)$是按顺序取最后$n$个字母的编码，这个变换是$S(z, |z|)$。反向：令$V(w, 0) = 0$和$V(w, n + 1) = b \, V(w, n) + \operatorname{entry}(w, n + 1)$；则$V(w, \operatorname{lh}(w))$是$w$的字母在$\operatorname{str}_b$下的编码。
3. 整数代码$z$的符号由$z$的奇偶性决定，其绝对值为$\operatorname{quot}(z + \operatorname{rem}(z, 2), 2)$。每个运算都根据两种符号进行分情况定义，绝对值部分涉及$+$、$\mathbin{\dot -}$和$\cdot$，最后通过$\zeta$进行编码。例如，两个符号相反的整数之和的绝对值为$|a - b|$，即$(a \mathbin{\dot -} b) + (b \mathbin{\dot -} a)$。
4. 长度、项以及$\operatorname{cons}$由@prop:prec-coding可知是原始递归的。列表$u$与$v$的连接是$C(u, v, \operatorname{lh}(u))$，其中$C(u, v, 0) = v$和$C(u, v, n + 1) = \operatorname{cons}(\operatorname{entry}(u, \operatorname{lh}(u) \mathbin{\dot -} n), C(u, v, n))$：它把$u$的项从后往前依次放到$v$前面。$u$的反转是$R(u, \operatorname{lh}(u))$，其中$R(u, 0) = 0$和$R(u, n + 1) = \operatorname{cons}(\operatorname{entry}(u, n + 1), R(u, n))$。
:::

第 2 部分说明了为什么编码的选择无关紧要。字符串上的函数对一种编码可计算，当且仅当它对该另一种编码也可计算，因为两种编码在两边的转换都是原始递归的。同样的论证适用于任何可以互相转换的两种编码。图灵机直接在字上计算，它在字符串上给出的函数与在编码上计算得到的函数相同。这由@thm:turm-equivalence以及能把字转换为其编码的一进制表示再转回来的图灵机得出。这类机器可用第 2 章的方法构造，本卷没有用到这一事实。

::: check chk:murec-equivalence
1. 计算 $\zeta(-3)$、$\zeta(3)$，以及编码为 $8$ 的整数。
2. 对于$z = \operatorname{str}_2(121) = 9$，计算$|z|$、$S(z, 1)$、$S(z, 2)$和$S(z, |z|)$作为字母序列的编码。
3. @fig:murec-opening中的哪条箭头表明阿克曼-佩特函数是图灵可计算的？
:::
