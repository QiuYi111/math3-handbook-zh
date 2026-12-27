---
title: 组合类
---

计数对象都带有一个大小：树的节点数、词的长度、划分的和。本节为这类对象族确定所用的语言，然后介绍前两种构造——和与积，以及把这两种构造转化为生成函数的和与积的规则。

## 类及其生成函数

::: definition def:smb-class (组合类)
一个**组合类**是集合$\mathcal{A}$，带有一个从$\mathcal{A}$到整数集$n \ge 0$的大小函数$\alpha \mapsto \lvert \alpha \rvert$，使得每个集合$\mathcal{A}_n = \{ \alpha \in \mathcal{A} : \lvert \alpha \rvert = n \}$都是有限的。它的计数序列是$a_n = \lvert \mathcal{A}_n \rvert$，其生成函数是
$$ A(x) = \sum_{\alpha \in \mathcal{A}} x^{\lvert \alpha \rvert} = \sum_{n \ge 0} a_n x^n . $$ {#eq:smb-class-gf}
:::

::: lean def:smb-class
:::

@eq:smb-class-gf中的两个和相等，因为大小为$n$的对象给出$a_n$个项$x^n$。第一个和是本章的视角：生成函数是各项对对象求和，而对对象的操作就变成对这些和的运算。如果两个类之间存在保持大小的双射，就称它们同构，记作$\mathcal{A} \cong \mathcal{B}$。同构的类有相同的计数序列，所以计数时可以把一个类换成与它同构的类。

两个小类是基本的构造单元。中性类$\mathcal{E}$只有一个大小为0的对象，因此$E(x) = 1$。原子类$\mathcal{Z}$只有一个大小为1的对象，即一个原子，因此$Z(x) = x$。原子可以是树的一个节点、词的一个字母，或整数的一个单位。我们把原子画成点或方框。

## 和与积

::: definition def:smb-sum-product (类的和与积)
设$\mathcal{A}$和$\mathcal{B}$为类。

1. 和$\mathcal{A} + \mathcal{B}$是$\mathcal{A}$的一个副本与$\mathcal{B}$的一个副本的不交并，每个对象保持原来的大小。可以取这两个副本为$\{1\} \times \mathcal{A}$和$\{2\} \times \mathcal{B}$。
2. 乘积$\mathcal{A} \times \mathcal{B}$是满足$\alpha \in \mathcal{A}$和$\beta \in \mathcal{B}$的数对$(\alpha, \beta)$的集合，其大小为$\lvert (\alpha, \beta) \rvert = \lvert \alpha \rvert + \lvert \beta \rvert$。
:::

::: lean def:smb-sum-product
:::

当两个类有共同的对象时，和中使用副本这一点很重要。例如，$\mathcal{Z} + \mathcal{Z}$有两个大小为1的对象，可以把它看作字母表$\{0, 1\}$。@fig:smb-sum-product画出了一个乘积。

::: figure fig:smb-sum-product {fig=d2-smb-sum-product width=0.9}
两个类的乘积。类$\mathcal{A}$有一个大小为1的对象和两个大小为2的对象，用同一种颜色表示；类$\mathcal{B}$有一个大小为1的对象和一个大小为3的对象，用另一种颜色表示。网格列出所有配对，每个配对都标出它的大小$\lvert \alpha \rvert + \lvert \beta \rvert$，大小为4的配对被框出。
:::

::: theorem thm:smb-sum-product (和与积) {lean="none: this library has the statement only for classes with finitely many objects, not for all classes"}
设$\mathcal{A}$和$\mathcal{B}$为具有生成函数$A(x)$和$B(x)$的类。则$\mathcal{A} + \mathcal{B}$和$\mathcal{A} \times \mathcal{B}$为类，它们的生成函数分别为$A(x) + B(x)$和$A(x) B(x)$。
:::

::: proof
和中大小为$n$的对象，是两个副本中某个大小为$n$的对象，所以这类对象共有$a_n + b_n$个，是有限个。乘积中大小为$n$的配对，就是大小为$k$和$n - k$的两个对象组成的配对，其中$0 \le k \le n$取某个值，所以这类配对共有$\sum_{k=0}^{n} a_k b_{n-k}$个。由乘积法则@eq:gf-convolution可知，这就是$A(x) B(x)$中$x^n$的系数。用@eq:smb-class-gf的语言来说，
$$ \sum_{(\alpha, \beta)} x^{\lvert \alpha \rvert + \lvert \beta \rvert} = \sum_{\alpha} x^{\lvert \alpha \rvert} \sum_{\beta} x^{\lvert \beta \rvert} = A(x) B(x) . $$
:::

在@fig:smb-sum-product的网格中，$A(x) = x + 2x^2$且$B(x) = x + x^3$，所以$A(x) B(x) = x^2 + 2x^3 + x^4 + 2x^5$，并且网格中恰好有一个大小为4的配对。

一个构造由已知的类构建新类。如果新类的计数序列只取决于已知类的计数序列，就称它为**容许构造**。由@thm:smb-sum-product可知，和与积都是容许构造，它们对应生成函数上的和与积。容许构造是[符号方法]{.idx}的基础。要计数一个类，可以先用$\mathcal{E}$和$\mathcal{Z}$通过容许构造把它描述出来，再把每种构造对应的运算作用于生成函数。接下来的各节会逐个加入@fig:smb-opening中的构造。

## 固定长度的词

在由$m$个字母组成的字母表上取长度$k$的字词，它们组成乘积$(\mathcal{Z} + \dots + \mathcal{Z})^k$，和中有$m$项，所以其生成函数为$(mx)^k$。这是D1中的乘积法则。同样，二叉树的配对对象与由$\{0, 1\}$中字母组成的长度为2的字词，其生成函数为$4x^2 C(x)$，其中$C(x)$是卡塔兰数级数。乘积适合对象的分量个数固定的情形。下一节允许分量的个数任意。

::: check chk:smb-classes
1. 类$\mathcal{A}$中大小为$n$的对象，是$[n]$的子集，对每个$n \ge 0$都如此。那么$A(x)$是什么？
2. 求第一部分中$\mathcal{A} \times \mathcal{A}$里大小为5的对象个数。
3. 所有以$\{0, 1\}$为字母表的有限词的集合，每个词的大小为1，是否构成一个组合类？
:::
