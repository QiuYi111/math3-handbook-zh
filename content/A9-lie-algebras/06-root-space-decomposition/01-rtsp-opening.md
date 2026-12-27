---
title: sl₃ 的对角子代数
---

我们从整个章节所依据的代数开始。

## 所有对角矩阵的六个特征向量

设$H$为满足$h_1 + h_2 + h_3 = 0$的对角矩阵$h = \operatorname{diag}(h_1, h_2, h_3)$所组成的空间。其维数为$2$。由@eq:lalg-matrix-units，
$$ [h, E_{ij}] = (h_i - h_j)E_{ij}, \qquad [h, h'] = 0 \quad \text{for } h, h' \in H . $$ {#eq:rtsp-diagonal}
所以$E_{ij}$是$\operatorname{ad} h$的特征向量，对每个$h \in H$同时成立。特征值随$h$变化，而且是线性变化。它是函数$\varepsilon_i - \varepsilon_j \in H^*$在$h$处的取值。当$i \neq j$时，这六个函数互不相同，且没有一个是$0$。因此
$$ \mathfrak{sl}_3 = H \oplus \mathbb{C}E_{12} \oplus \mathbb{C}E_{13} \oplus \mathbb{C}E_{23} \oplus \mathbb{C}E_{21} \oplus \mathbb{C}E_{31} \oplus \mathbb{C}E_{32}, $$ {#eq:rtsp-sl3}
其中$8 = 2 + 6$。空间$H$是$H$全都作用为$0$的部分。@fig:rtsp-matrix-positions表明哪个函数对应矩阵的哪个位置。

::: figure fig:rtsp-matrix-positions {fig=a9-rtsp-matrix-positions width=0.7}
$3 \times 3$矩阵的九个位置。对角线外的位置$(i, j)$对应函数$\varepsilon_i - \varepsilon_j$。对角线上方的三处阴影与下方对应相反的函数。对角线位置属于$H$。
:::

并非$H$中的每个元素都足以完成这种分解。对于$h = \operatorname{diag}(1, 0, -1)$，$E_{12}$和$E_{23}$的特征值都是$1$，所以$\operatorname{ad} h$关于特征值$1$的特征子空间是一个平面。元素$\operatorname{diag}(1, -1, 0)$把这两个分开，其特征值分别为$2$和$-1$。整个$H$上的函数能把六个都分开。

## 函数知道关于括号的信息

这六个函数已经包含了$\mathfrak{sl}_3$乘法的大部分内容。例如，$[E_{12}, E_{23}] = E_{13}$，以及$(\varepsilon_1 - \varepsilon_2) + (\varepsilon_2 - \varepsilon_3) = \varepsilon_1 - \varepsilon_3$。还有，$[E_{12}, E_{13}] = 0$，而和$2\varepsilon_1 - \varepsilon_2 - \varepsilon_3$不是这六个函数之一。括号$[E_{12}, E_{21}] = \operatorname{diag}(1, -1, 0)$属于$H$，两个函数相加得$0$。在每种情形中，括号都落在和所指的位置，或者为$0$。

::: example ex:rtsp-values (一个矩阵的六个值)
设 $h = \operatorname{diag}(2, 1, -3)$。六个函数在 $h$ 处的值为 $h_1 - h_2 = 1$、$h_2 - h_3 = 4$ 和 $h_1 - h_3 = 5$，以及它们的相反数。因此，$\operatorname{ad} h$ 在 $\mathfrak{sl}_3$ 上的特征多项式为 $t^2(t^2 - 1)(t^2 - 16)(t^2 - 25)$。因子 $t^2$ 来自 $H$。其他因子成对出现，因为如果出现 $\varepsilon_i - \varepsilon_j$，其相反数也会出现。关系式 $1 + 4 = 5$ 就是上面的求和。
:::

## 问题

$\mathbb{C}$ 上的每个半单李代数是否都有一个子代数 $H$，并且有像 @eq:rtsp-sl3 那样的分解？如果有，这组函数可能是什么？六边形具有三个性质，我们可以在一般情况下检验它们。

- 每个函数也出现其相反数，且没有其他倍数。
- 每个函数属于$L$中的一条直线。
- 六边形在垂直于每个六边形向量的直线反射下保持不变。

第6.2至6.4节构建$H$，第6.5至6.8节对所有$L$证明这三个性质。

::: check chk:rtsp-opening
1. 六个函数中，哪些在$h = \operatorname{diag}(2, -1, -1)$处的值为$3$？
2. 求$[E_{13}, E_{32}]$和$[E_{13}, E_{21}]$，并将它们与函数的和进行比较。
3. 对于$\mathfrak{sl}_n$，有多少个函数 $\varepsilon_i - \varepsilon_j$ 满足 $i \neq j$？请检查它们的个数与 $H$ 的维数之和是否等于 $n^2 - 1$。
:::
