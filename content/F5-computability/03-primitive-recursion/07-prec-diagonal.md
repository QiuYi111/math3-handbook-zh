---
title: 对角线法
---

阿克曼-彼得函数以增长速度越出了原始递归函数。还有第二条出路，它完全不需要任何不等式：给各项编号，改变对角线。这个论证很短，而且在本卷之后的每一章中都会再次出现。

## 给项编号

项是一棵有限树，所以可以用一个数来编码，用的是@prop:prec-coding中序列的编码。令$[t]$为项$t$的编码：

- $[\operatorname{zero}] = \operatorname{code}(0)$ 和 $[\operatorname{succ}] = \operatorname{code}(1)$；
- $[\operatorname{proj}^k_i] = \operatorname{code}(2, k, i)$;
- $[g \circ (f_1, \dots, f_l)] = \operatorname{code}(3, [g], [f_1], \dots, [f_l])$;
- $[\operatorname{Rec}(f, g)] = \operatorname{code}(4, [f], [g])$ 和 $[\operatorname{Rec}(a, g)] = \operatorname{code}(5, a, [g])$。

不同的项有不同的编码，因为编码决定了它的各个条目。并非每个数都是项的编码：$0$编码的是空序列，$\operatorname{code}(2, 1, 3)$会是一个不存在的投影$\operatorname{proj}^1_3$，而$\operatorname{code}(4, [\operatorname{zero}], [\operatorname{zero}])$中的一步元数不对。一个数$e$是否编码某个项，以及该项的元数，可以通过解码$e$并检查它的各部分来判断，正如Go函数`Decode`所做的那样。编码的每个条目都小于编码本身，所以这种检查只对更小的数进行递归调用，因而会结束。元数为$1$的项的前几个编码是
$$ [\operatorname{zero}] = 1, \quad [\operatorname{succ}] = 2, \quad [\operatorname{proj}^1_1] = 76, \quad [\operatorname{zero} \circ \operatorname{zero}] = 88, $$
接着是$150$、$297$和$462$，分别对应$\operatorname{succ} \circ \operatorname{zero}$、$\operatorname{zero} \circ \operatorname{succ}$和$\operatorname{succ} \circ \operatorname{succ}$。第八个是$\operatorname{proj}^1_1 \circ \operatorname{zero}$，编码为$4\,769\,413$。编码随项的深度增长得很快：@prop:prec-arithmetic的项$\operatorname{add}$的编码有$196$位数字。

设$f_0, f_1, f_2, \dots$是按编码顺序排列的所有元数为$1$的项，并把$f_e$也写作该项所表示的函数。每个一元原始递归函数对某个$e$都等于$f_e$，事实上对无穷多个$e$都成立。由@def:prec-primitive-recursive可知，它有元数为$1$的项$t$，而$\operatorname{proj}^1_1 \circ t$、$\operatorname{proj}^1_1 \circ (\operatorname{proj}^1_1 \circ t)$、$\dots$是该函数的其他项。

::: theorem thm:prec-diagonal (对角函数) {lean="none: the statement uses a numbering of the primitive recursive definitions, which Mathlib does not have"}
函数$d(e) = f_e(e) + 1$是总函数且可计算的，但它不是原始递归的。
:::

::: proof
*不是原始递归的。* 如果$d$是原始递归的，那么$d = f_e$对某个$e$成立。在参数$e$处，这给出$f_e(e) + 1 = d(e) = f_e(e)$，这是错误的。

*是全函数且可计算的。* 要计算$d(e)$，先找出$f_e$的编码：依次解码$c = 0, 1, 2, \dots$，统计其中编码为元数$1$的项的个数，直到计数达到$e + 1$。搜索会结束，因为元数为$1$的项$\operatorname{succ}, \operatorname{succ} \circ \operatorname{succ}, \dots$有无穷多个。然后按@alg:prec-eval计算该项在$e$处的值，再加上$1$。每一步都是可计算的：解码用的是@prop:prec-coding中的函数，而对编码的项在编码的参数表上求值，是对子项的递归。如同@prop:prec-ackermann-computable的证明中那样，宏程序可以把待办任务的栈保存在一个寄存器里，以编码的形式运行这个递归。每个任务是带参数的子项的编码；求值会结束，因为每个项都是有限树，且每次递归都把$y$计数到某个固定界限为止。所以$d$是可计算的，而且对每个$e$都有定义。
:::

@fig:prec-diagonal展示了前七行。每一行的值都是列表中某个函数的值，而$d$在第$e$行第$e$列处与这一行不一致。

::: figure fig:prec-diagonal {fig=f5-prec-diagonal width=1.0}
$f_e(x)$给出了按编码顺序排列的元数为$1$的前七个项的表，其中$x = 0, \dots, 6$。对角线上的单元格被着色，其值为$0, 2, 2, 0, 1, 0, 8$。最后一行是$d(x) = f_x(x) + 1$，即$1, 3, 3, 1, 2, 1, 9$，它在第$e$列与每一行$e$都不同。完整的表对每个一元原始递归函数都有一行，而$d$不在其中任何一行中。
:::

Go 包的测试`TestDiagonal`按顺序解码数字，检查$d(e) \ne f_e(e)$，并记录$x \le 3$的值；图程序计算列$x = 4, 5, 6$。

## 该论证表明

该证明使用了列表$f_0, f_1, \dots$的两个性质：每个$f_e$是全函数，且函数$(e, x) \mapsto f_e(x)$是可计算的。具有这两个性质的任何列表都可以以相同的方式进行对角化。因此：

1. *没有一个可计算的全函数列表能包含所有全可计算函数。* 如果$(e, x) \mapsto g_e(x)$是全函数且可计算的，那么$x \mapsto g_x(x) + 1$也是全函数且可计算的，并且与每个$g_e$都不同。
2. *求值函数不是原始递归的。* 函数$E(e, x) = f_e(x)$是全函数且可计算的。如果它是原始递归的，那么$d(x) = \operatorname{succ}(E(x, x))$也会是原始递归的。

第2点是"原始递归函数并非所有的全可计算函数"的第二个证明。由@thm:prec-ackermann-not-pr给出的证明更清楚地说明了差距在哪里：差距在于增长速度，而一个嵌套递归就为$A$填上了这个差距。第1点说明，无论怎样填补差距，都填不完。把$A$加进初始函数，对角线论证对更大的函数类仍然适用。加入任何可计算的全函数列表，它又适用了。

出路在于放弃全域性。寄存器程序可以按编码列出，一个通用程序能运行第$e$个程序在其输入$x$上。对这个列表，对角线论证不会产生矛盾。有一个程序，输入$x$时运行第$x$个程序在$x$上并把结果加$1$，它本身也在列表中，设为编号$e$。输入$e$时它运行自身在$e$上，唯一的出路是它永远运行下去：这时等式两边都没有定义，无从比较。第4章在规则中加入无界搜索$\mu$，它给出的函数是部分函数。第6章表明，无法判定一个程序是否停机，这就是列表完满的代价。

::: check chk:prec-diagonal
1. 验证 $[\operatorname{proj}^1_1] = \operatorname{code}(2, 1, 1) = 76$，结合 $\operatorname{cons}(a, z) = 1 + \pi(a, z)$ 和 @eq:rgm-pairing。
2. 计算 $d(7)$，使用 $f_7 = \operatorname{proj}^1_1 \circ \operatorname{zero}$。
3. 函数$A(n, n)$是全函数且可计算的。为什么@thm:prec-diagonal的论证不能用来说明它与每个全可计算函数都不同？
:::
