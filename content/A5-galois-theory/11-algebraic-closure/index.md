---
title: 代数闭包与超越基
---

$\mathbb{C}$上的每个多项式在$\mathbb{C}$中都有根。本章对任意域$K$构造一个域$\overline{K}$，它在$K$上是代数的，且其中每个多项式都有根，并证明它在$K$上同构意义下唯一。当$\mathbb{Q}$时，它就是代数数域$\overline{\mathbb{Q}}$；当$\mathbb{F}_p$时，它是有限域$\mathbb{F}_{p^{n!}}$的并。

域$\overline{\mathbb{Q}}$是可数的，而$\mathbb{R}$不是。因此大多数实数不是代数数。@fig:aclo-opening展示了187个实代数数。数$\sum_k 10^{-k!} = 0.110001000\dots$比任何代数数都更接近分母较小的分数，刘维尔在1844年利用这一点，首次给出了被证明是超越数的例子。

::: figure fig:aclo-opening {fig=a5-aclo-opening width=0.95}
三次及以下整系数多项式的实根共有187个，其中每个系数都在$\{-2, \dots, 2\}$中。它们都位于$-3$与$3$之间。每个标记的高度是该根在$\mathbb{Q}$上的次数。图中标出了刘维尔数$\sum_k 10^{-k!}$、$e$和$\pi$；这三个数都是超越数。
:::

本章后半部分衡量一个扩张在多大程度上不是代数的。若元素$t_1, \dots, t_n$不满足任何多项式方程，则称它们是代数无关的。一个极大的这样的元素集合称为超越基。所有超越基的大小相同，这个大小称为超越次数。证明沿用了A1中的线性代数方法，只是把“在……张成中”换成了“在……上代数”。本章以吕罗特定理结束：任何严格位于$K$与$K(t)$之间的域，仍具有$K(u)$的形式。

## 目标

学完本章后，你可以：

- 判断一个域是否代数闭，并证明$\overline{\mathbb{Q}}$是代数闭域；
- 用阿廷构造构建任意域的代数闭包，并用策尔的引理将嵌入扩展到该闭包；
- 把$\mathbb{F}_p$的代数闭包描述为有限域的并集；
- 证明代数数是可数的，并由此得出超越数存在；
- 证明利乌维尔定理，并说明$\sum_k 10^{-k!}$是超越数；
- 检验元素是否代数无关，并求出域（如$\mathbb{Q}(x, y, \sqrt{x^2 + y^2})$）的超越基和超越次数；
- 由雅可比矩阵的秩计算超越次数；
- 找出$K(t)$的一个子域的生成元，并用有理函数参数化圆。

## 预备知识

从第1章，你需要代数元和超越元（@def:fext-algebraic）、有理函数域$K(t)$（@prop:fext-transcendental）、代数数（@ex:fext-algebraic-numbers），以及关于代数元的两个定理（@thm:fext-algebraic-subfield，@thm:fext-algebraic-tower）。从第2章，你需要分裂域，以及同构到$K(\alpha)$的扩张（@thm:splf-extension）。从第5章，你需要有限域的子域（@thm:ffld-subfields）。从第6章，你需要代数基本定理（@thm:ftgt-fta）。从A4，你需要极大理想（@prop:rquo-maximal-exists）、多元多项式环和高斯引理（@thm:pring-gauss-lemma）。从A2，你需要佐恩引理（@thm:fld-zorn）；从A1，你需要线性无关和交换引理（@thm:exchange）。从F1，你需要可数集和不可数集（@prop:card-countable-union，@thm:cantor-diagonal）。
