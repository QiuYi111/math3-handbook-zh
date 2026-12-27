---
title: 增长与佩龙-弗罗贝尼乌斯定理
---

由$N$个符号构成的全移位有$N^n$个长度为$n$的词。有限型子移位的词要少一些，@sec:symb-sft中的计数说明了少多少：黄金均值移位有$F_{n+2}$个词，它们按$\varphi^n$增长。本节求出每个不可约矩阵的增长速率，即佩龙根（A2，@thm:man-perron-frobenius），并从矩阵判断该移位是否混合它的点。

## 增长率

::: theorem thm:symb-growth (词的个数增长)
设$A$为由$0$和$1$构成的不可约矩阵，其佩龙根为$\lambda$，即@thm:man-perron-frobenius的特征值$r$。存在常数$0 < c \le C$，使得
$$ c\, \lambda^n \le W_n \le C\, \lambda^n $$ {#eq:symb-growth}
对所有$n \ge 1$成立，其中$W_n$是$\Sigma_A$中长度为$n$的允许词的个数。特别地，$\frac1n \log W_n \to \log \lambda$。如果$A$是本原的，还有$\operatorname{tr} A^n / \lambda^n \to 1$。
:::

::: proof
由@thm:man-perron-frobenius可知，存在向量$x > 0$满足$Ax = \lambda x$。设$m$和$M$为该向量的最小和最大分量，设$\mathbf 1$为各分量都是$1$的向量。那么$m \mathbf 1 \le x \le M \mathbf 1$逐项成立。矩阵$A^{n-1}$的元素非负，因此保持这些不等式，且$A^{n-1} x = \lambda^{n-1} x$成立。将所有分量相加，
$$ m\, W_n \le \mathbf 1^{\mathsf T} A^{n-1} x = \lambda^{n-1}\, \mathbf 1^{\mathsf T} x \le M\, W_n , $$
因为$W_n = \mathbf 1^{\mathsf T} A^{n-1} \mathbf 1$。所以@eq:symb-growth以$c = \mathbf 1^{\mathsf T} x / (M \lambda)$和$C = \mathbf 1^{\mathsf T} x / (m \lambda)$成立。取对数并除以$n$，即得极限。

如果$A$是本原的，由@thm:man-perron-frobenius可知，特征值$\lambda$是单重的，其余特征值$\lambda_2, \ldots, \lambda_N$满足$|\lambda_k| < \lambda$。迹是各特征值之和（计重数），所以$\operatorname{tr} A^n = \lambda^n + \sum_{k \ge 2} \lambda_k^n$；将它除以$\lambda^n$后，结果趋于$0$。
:::

数$\log \lambda$衡量选择的增长速度：经过$n$个符号后，大约有$\lambda^n$种可能的延续。第10章称它为$\Sigma_A$的移位的拓扑熵。对于黄金均值移位，$\lambda = \varphi$，且$W_n = F_{n+2}$，接近$\varphi^{n+2}/\sqrt5$。对于@eq:symb-matrix-b中矩阵$B$的移位，$\lambda = 1.4656$，它是$t^3 - t^2 - 1$的实根。@fig:symb-growth比较了这三个速率。

::: figure fig:symb-growth {fig=n10-symb-growth panels=1 width=0.8}
允许单词数量$W_n$，长度为$n$，对于$n = 1, \ldots, 16$，以对数尺度表示。图中展示了二符号全移（$W_n = 2^n$）、黄金均值移位（$W_n = F_{n+2}$，具有$W_{16} = 2584$）以及矩阵$B$的移位（$W_{16} = 872$）。虚线的斜率为$\log \lambda$，对应于$\lambda = 2$、$\varphi = 1.6180$和$1.4656$，即佩龙根。这些计数来自@alg:symb-count，并与对长度为$n \le 10$的所有单词进行搜索的结果一致。
:::

增长速率在共轭变换下保持不变。若$h$是将$\Sigma_A$的移位映射到$\Sigma_{A'}$的移位的共轭，则$h$将具有$\sigma^n(s) = s$的点一一映射到具有$\Sigma_{A'}$的点上。因此$\operatorname{tr} A^n = \operatorname{tr} A'^n$对所有$n$成立，且对于原始矩阵，佩龙根相同。因此，两个符号的完整移位、黄金比例移位以及$B$的移位构成三个不同的系统。

## 传递与混合移位

移位把$\Sigma_A$中的点混合得有多好？以下两个性质可以衡量这一点，它们针对度量空间$X$上的连续映射$f$。

::: definition def:symb-transitive (传递与混合映射)
如果对$X$中任意两个非空开集$U$和$V$，都存在$n \ge 1$使$f^n(U) \cap V \ne \emptyset$成立，则称映射$f$**拓扑传递**。如果对任意两个非空开集$U$和$V$，都存在$n_0$使$f^n(U) \cap V \ne \emptyset$对所有$n \ge n_0$成立，则称它**拓扑混合**。
:::

混合映射是传递的。在没有孤立点的空间上，有稠密轨道的映射是传递的。稠密轨道会无穷多次访问其中的每个开集$V$，因为$V$去掉轨道的前$k$个点后仍然是开集且非空。因此，如果$x$的轨道在时刻$k$与$U$相交，它就会在更晚的某个时刻$m > k$与$V$相交，于是$f^{m-k}(U) \cap V$包含$f^m(x)$。所以由@prop:symb-dense-orbit，全移位是传递的。它也是混合的：如果$U \supseteq [u]$且$V \supseteq [v]$，那么对每个词$w$，序列$u\, w\, v\, 000\ldots$属于$U$，且被$\sigma^{|u| + |w|}$映入$V$，所以每个$n \ge |u|$都满足要求。

::: theorem thm:symb-transitive (传递与混合子移位)
设$A$是一个由$0$和$1$构成的矩阵，每行每列均含有一个$1$。

1. $\Sigma_A$的移位是拓扑传递的，当且仅当$A$不可约。
2. $\Sigma_A$的移位是拓扑混合的，当且仅当$A$是本原的。
:::

::: proof
我们证明矩阵条件是充分的；其逆命题为@exr:symb-transitive-proof。设$U$和$V$是$\Sigma_A$中的非空开集。由@prop:symb-cylinders可知，它们分别包含非空集合$[u] \cap \Sigma_A$和$[v] \cap \Sigma_A$，其允许词分别为$u = u_0 \ldots u_{k-1}$和$v$。取一点$t \in [v] \cap \Sigma_A$。

设$A$不可约。存在一条从$u_{k-1}$到$v_0$、长度为$\ell \ge 1$的路径，记为$u_{k-1}, p_1, \ldots, p_{\ell - 1}, v_0$。序列$s = u_0 \ldots u_{k-1} p_1 \ldots p_{\ell - 1} t$是允许的，它位于$U$中，且满足$\sigma^{k - 1 + \ell}(s) = t \in V$。因此，移位是传递的。

设$A$为原始的，且$A^m > 0$。则对所有$n \ge m$有$A^n > 0$：第$(A^{n+1})_{ij} = \sum_q A_{iq} (A^n)_{qj}$个元素为正，因为$A$的第$i$行包含一个$1$。所以从$u_{k-1}$到$v_0$存在各种长度$\ell \ge m$的路径，且该构造对每个$n \ge k - 1 + m$给出$\sigma^n(U) \cap V \ne \emptyset$。因此该移位是混合的。
:::

@fig:symb-graphs中的两个例子都是混合的。矩阵$\begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$不可约但不原始：$\Sigma_A$由两个点$\overline{01}$和$\overline{10}$组成，移位交换这两个点，所以它是传递的但不是混合的。一般地，设$p$为不可约图中某顶点$i$处闭路长度的最大公约数。这个值对所有顶点都相同。设存在从$i$到$j$、长度为$a$的路径，以及从$j$到$i$、长度为$b$的路径。在$j$处长度为$c$的闭路给出在$i$处长度为$a + b$和$a + b + c$的闭路，因此$p$整除$c$。不可约但不原始的矩阵有$p \ge 2$，其移位只在$p$的倍数时才回到柱集$[i]$。

::: check chk:symb-perron
1. 求$\begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix}$的佩龙根，以及其移位中长度为$n$的词的个数。
2. $\Sigma_A$与$A = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$的移位是传递的吗？描述$\Sigma_A$。
3. 黄金均值移位有$W_{20} = F_{22} = 17711$个长度为$20$的词。由@thm:symb-growth估计$W_{21}$。
:::
