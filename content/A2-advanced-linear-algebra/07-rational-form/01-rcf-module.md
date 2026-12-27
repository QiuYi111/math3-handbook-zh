---
title: 算子的模
---

设$T$是定义在$F$上$n$维向量空间$V$上的线性变换。对于$F[x]$中的多项式$p$和向量$v$，可以定义向量$p(T)v$。第 5 章说明了$p \mapsto p(T)$保持加法和乘法（@prop:minp-evaluation）。因此，多项式作用在$V$上，就像标量作用在它上面一样。

::: definition def:rcf-module-of-operator (算子的模)
**算子$T$的模**是空间$V$，其中把向量与多项式的乘积作为一个运算
$$ p \cdot v = p(T) v \qquad (p \in F[x], \; v \in V). $$
我们把它记作$V_T$。对于一个$n \times n$矩阵$A$，我们用$V_A$表示$A$在$F^n$上的模。
:::

::: lean def:rcf-module-of-operator
:::

这个乘法满足向量空间的法则，只是标量由多项式代替：
$$ p \cdot (u + v) = p \cdot u + p \cdot v, \quad (p + q) \cdot v = p \cdot v + q \cdot v, \quad (pq) \cdot v = p \cdot (q \cdot v), \quad 1 \cdot v = v. $$
第三条规则是$(pq)(T) = p(T) q(T)$。一个集合带有加法以及用环中元素作乘法的运算，并满足这些规则，就叫做该环上的[模]{.idx}。A6 一般地研究模。这里我们只需要模$V_T$，用这个词来称呼这个结构。常数多项式$c$的作用等同于标量$c$，而$x$的作用等同于$T$。所以$V_T$把向量空间$V$和算子$T$放在同一个对象里。

它与向量空间有一个很大的不同。在向量空间中，$c \cdot v = 0$与$c \neq 0$推出$v = 0$。在$V_T$中，多项式$m_T$不是$0$，并且对每个$v$都有$m_T \cdot v = 0$。

::: example ex:rcf-module-diagonal (对角矩阵的模)
设$A = \operatorname{diag}(2, 3)$作用在$\mathbb{Q}^2$上。那么$p \cdot (a, b) = (p(2) a, p(3) b)$。多项式$x - 2$消去第一个轴，$x - 3$消去第二个轴。它们的乘积$(x - 2)(x - 3) = m_A$消去$\mathbb{Q}^2$。向量$v = (1, 1)$只被$m_A$的倍数消去，而当$p$遍历$\mathbb{Q}[x]$时，$p \cdot v = (p(2), p(3))$遍历整个$\mathbb{Q}^2$。
:::

## 对照表

关于一个算子的每个概念，在模的语言里都有名称。$V_T$的一个[子模]{.idx}是子空间$W$，并且对每个$p$和$W$中的每个$w$，都有$p \cdot w$属于$W$。一个[模映射]{.idx}$S: V_T \to V'_{T'}$是线性映射，且满足$S(p \cdot v) = p \cdot S(v)$。模同构是指既单又满的模映射。

::: proposition prop:rcf-dictionary (对照表)
设$T$作用在$V$上，$T'$作用在$V'$上，二者都定义在$F$上。

1. $V$的子空间$W$是$V_T$的子模，当且仅当它在$T$下不变。
2. 线性映射$S: V \to V'$是模映射$V_T \to V'_{T'}$，当且仅当$S T = T' S$。
3. $V_T$与$V'_{T'}$同构，当且仅当存在可逆线性映射$S: V \to V'$满足$T' = S T S^{-1}$。对于两个$n \times n$矩阵，$V_A \cong V_B$，当且仅当$A$与$B$相似。
4. 多项式$p$对每个$v$在$V$中都满足$p \cdot v = 0$，这些多项式恰好是$m_T$的倍数。
5. 包含$v$的最小子模是$\{ p(T)v : p \in F[x] \}$，即$v, Tv, T^2 v, \dots$的张成。
:::

::: proof
1. 如果$W$是子模，那么$x \cdot w = Tw$属于$W$。如果$W$是不变的，那么对每个$k$，$T^k w$都属于$W$，每个组合$p(T)w$也是如此。
2. 如果$S$是模映射，取$p = x$：得$S(Tv) = T'S(v)$。如果$ST = T'S$，则由归纳法得$S T^k = T'^k S$，从而对每个$p$都有$S p(T) = p(T') S$。
3. 这是可逆$S$时的第 2 部分。对于矩阵，可逆的$S: F^n \to F^n$就是可逆矩阵，而$B = SAS^{-1}$正是相似的定义。
4. 这是$m_T$（@thm:minp-minimal-polynomial）的定义。
5. 包含$v$的每个子模都包含每个$p(T)v$。这些向量的集合是一个子模，因为$q \cdot p(T)v = (qp)(T)v$。
:::

::: lean prop:rcf-dictionary
:::

@fig:rcf-dictionary把两种语言对照列出。本章其余部分同时使用两种语言。陈述讲的是矩阵与相似。证明用模来写往往更清楚。

::: figure fig:rcf-dictionary {fig=a2-rcf-dictionary width=0.85}
一个算子与它的模之间的对照表。每一行把$T$在$V$上的概念（左）与$V_T$在$F[x]$上的概念（右）配对。
:::

第 5 部分的模就是下一节的循环子空间。第 4 章的直和也可以对应过来。如果$V = W_1 \oplus W_2$且两个$W_i$都不变，那么$V_T$是子模$W_1$与$W_2$的直和。在以$W_1$和$W_2$的基组成的基底下，$T$的矩阵是块对角的（@thm:inv-block-triangular）。所以，$V_T$分解成子模，就是矩阵分解成块。本章的目标是把$V_T$分解成尽可能简单的部分。

::: pitfall pit:rcf-not-vector-space (F[x] 上的模不是 F[x] 上的向量空间)
环$F[x]$不是域：$x$没有逆元。因此，关于基的结论不再适用。例如，除非$V = 0$，否则$V_T$在$F[x]$上没有基，因为对每个$v$都有$m_T \cdot v = 0$，所以没有任何单个向量在$F[x]$上线性无关。有限维的$V_T$在$F$上有基，但它在$F[x]$上的结构是循环块的直和，本章将说明这一点。
:::

::: check chk:rcf-module
设$A = \begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}$作用在$\mathbb{Q}^2$上。计算$(x^2 + 3x + 5) \cdot (a, b)$在$V_A$中的值。哪些多项式把每个向量都变成零？求$V_A$的所有子模。
:::
