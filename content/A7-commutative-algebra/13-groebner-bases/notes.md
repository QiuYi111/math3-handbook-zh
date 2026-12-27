---
title: 补充阅读
---

## 历史

1964年春，沃尔夫冈·格罗布纳在因斯布鲁克的一堂课上为零维理想给出了一种方法。它通过依次比较单项式的乘积来寻找$k[x_1, \dots, x_n]/I$的一个基，但当时并不清楚何时可以停止。他的学生布鲁诺·布赫贝格的论文研究了这个问题[@buchberger1965]。论文表明只需考虑生成元的对，并给出了跳过某些对的规则。他1970年的论文处理了所有理想，并命名了S-多项式。论文证明了该算法会终止，并用这一结果判定方程组是否有解[@buchberger1970]。这些基被称为格罗布纳基。

有两个思想更早出现，或独立提出。麦克莱在关于模系的工作中，比较了理想与其首单项式所成理想的希尔伯特函数[@macaulay1927]。Hironaka 提出了“标准基”这一术语[@hironaka1964]。他指的是这样的元素：它们的初形式生成所有初形式构成的理想，如第8章所述。那里比较的是最低次数，而不是最高次数。计算成本的下界归功于 Mayr 和 Meyer [@mayrmeyer1982]，Hermann 在1926年给出了上界[@hermann1926]。

## 后续内容

本章兑现三个承诺。A4 中@prop:noeth-leading-terms的证明现在成了一个算法。第6章的证书和根的计算不再需要搜索的界限。第4章的交和商可以对非单项式理想进行计算。更快的算法形式见[@coxlittleoshea2015, 第10章]。G7 研究簇之间映射的像，消去法可以计算它们的闭包，如@sec:grob-elimination末尾所述。

在 Mathlib [@mathlib2026] 中，单项式顺序是 `MonomialOrder` 的一个项。它由指数上的线性序给出，具有最小元素 $0$。`MonomialOrder.lex` 和 `MonomialOrder.degLex` 分别表示 lex 和 grlex。该结构的数据部分包含 @prop:grob-well-ordered 的良序，存储在字段 `MonomialOrder.wellFoundedLT_syn` 中。$\mathrm{LM}(f)$ 的指数是 `MonomialOrder.degree`，`MonomialOrder.leadingCoeff` 和 `MonomialOrder.leadingTerm` 给出 $\mathrm{LC}(f)$ 和 $\mathrm{LT}(f)$。两个非零多项式乘积的指数通过 `MonomialOrder.degree_mul` 相加。除法的一步是 `MonomialOrder.reduce`，首项单项式通过 `MonomialOrder.degree_reduce_lt` 减少。文件 `Mathlib/RingTheory/MvPolynomial/Groebner.lean` 包含除法算法，尽管其名称可能引起误解。在该文件中，@thm:grob-division 是 `MonomialOrder.div`，且 `MonomialOrder.div_set` 通过一个集合进行除法。多项式 `MonomialOrder.sPolynomial` 在我们的记法中是 $\mathrm{LC}(f)\,\mathrm{LC}(g)\,S(f, g)$。@lem:grob-cancellation 的第一部分具有形式 `MonomialOrder.sPolynomial_decomposition`。在我们搜索的版本中，未找到 grevlex、Gröbner 基以及 @thm:grob-criterion 的形式。

## 其他参考书

@coxlittleoshea2015是标准的入门教材，其中第2章讲述Gröbner基，第3章讲述消元，第10章讲述更快的算法。@eisenbud1995的第15章是专从几何角度编写的Gröbner基章节。@dummitfoote2004的第9.6节用一节介绍了Gröbner基。
