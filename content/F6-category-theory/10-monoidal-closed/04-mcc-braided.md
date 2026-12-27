---
title: 辫与对称
---

本节为幺半范畴加入一个自然同构$A \otimes B \to B \otimes A$。该同构必须满足两个六边形。分次向量空间有第二种辫结构，辫群给出的辫结构的平方不是恒等。

## 定义

::: definition def:mcc-braided (辫幺半范畴与对称幺半范畴)
一个**辫幺半范畴**是带有自然同构$\sigma_{A, B} \colon A \otimes B \to B \otimes A$（称为**辫**）的幺半范畴$\mathcal{C}$，使得对所有对象$A$、$B$和$C$，两个六边形都可交换：
$$ \alpha_{B, C, A} \circ \sigma_{A, B \otimes C} \circ \alpha_{A, B, C} = (1_B \otimes \sigma_{A, C}) \circ \alpha_{B, A, C} \circ (\sigma_{A, B} \otimes 1_C) , $$ {#eq:mcc-hexagon}
$$ \alpha^{-1}_{C, A, B} \circ \sigma_{A \otimes B, C} \circ \alpha^{-1}_{A, B, C} = (\sigma_{A, C} \otimes 1_B) \circ \alpha^{-1}_{A, C, B} \circ (1_A \otimes \sigma_{B, C}) . $$
当 moreover 对所有$A$、$B$满足$\sigma_{B, A} \circ \sigma_{A, B} = 1_{A \otimes B}$时，它是一个**对称单子范畴**。
:::

::: lean def:mcc-braided
:::

第一个六边形比较了把$A$向右移动的两种方式：一步越过$B \otimes C$，或先越过$B$、再越过$C$（@fig:mcc-hexagon）。第二个六边形对$C$向左移动做同样的比较。在对称单子范畴中，第二个六边形可由第一个推出，因为$\sigma_{A, B}$是$\sigma_{B, A}$的逆。如果像相干定理允许的那样省略结合子，两个六边形就变为
$$ \sigma_{A, B \otimes C} = (1_B \otimes \sigma_{A, C}) \circ (\sigma_{A, B} \otimes 1_C) , \qquad \sigma_{A \otimes B, C} = (\sigma_{A, C} \otimes 1_B) \circ (1_A \otimes \sigma_{B, C}) . $$

下面举四个例子。

1. *积。* 在具有有限积的范畴中，交换映射$\sigma = \langle \pi_2, \pi_1 \rangle \colon A \times B \to B \times A$是一个对称。等式@eq:mcc-hexagon的两边都是态射$(A \times B) \times C \to B \times (C \times A)$，它们的分量是到$B$、$C$和$A$的投影，因此两边相等；而$\sigma \circ \sigma$的分量是恒等映射。所以$\mathsf{Set}$、$\mathsf{Top}$和$\mathsf{Cat}$都是对称单子范畴。
2. *向量空间。* 在$(\mathsf{Vect}_K, \otimes, K)$中，交换映射$v \otimes w \mapsto w \otimes v$是一个对称；这可以通过检查纯张量来验证。
3. *交换幺半群。* 在幺半群$M$的离散单子范畴中，一个编织是一个恒等映射$1_{m n} \colon m n \to n m$。所以它存在当且仅当$M$是交换的，此时它是一个对称。
4. *分次向量空间。* 下面@prop:mcc-graded-symmetric中的符号规则给出一个对称，但它不是交换映射。

$\mathsf{Set}$的自函子没有编织，因为$F \circ G$和$G \circ F$不一定同构（@sec:mcc-opening）。

::: figure fig:mcc-hexagon {fig=f6-mcc-hexagon width=0.95}
编织的第一个六边形，以及分次向量空间上符号规则的符号。左图：从$(A \otimes B) \otimes C$到$B \otimes (C \otimes A)$的两条路径相等，其中把$A \otimes B$简记为$A B$。上面的路径一步把$A$越过$B \otimes C$，下面的路径先把$A$越过$B$、再越过$C$。右图：对于次数分别为$|a|$、$|b|$和$|c|$的齐次向量$a$、$b$和$c$，上面的路径给$a \otimes b \otimes c$乘上$(-1)^{|a| (|b| + |c|)}$，下面的路径给它乘上$(-1)^{|a| |b|} (-1)^{|a| |c|}$。表格列出了次数八种选择下的两个符号。程序在所有维数不超过$2$的分次空间三元组上，用带符号置换矩阵检验两个六边形以及$\sigma \circ \sigma = 1$。
:::

## 分次向量空间

分次向量空间是一个带有分解$V = V_0 \oplus V_1$的向量空间$V$。$V_0$中的向量称为偶向量，$V_1$中的向量称为奇向量。位于$V_0$或$V_1$中的向量是齐次的，它的次数$|v|$是$0$或$1$。分次空间之间的态射是线性映射$f$，满足$f(V_0) \subseteq W_0$和$f(V_1) \subseteq W_1$。张量积$V \otimes W$的分次由下式给出：
$$ (V \otimes W)_0 = (V_0 \otimes W_0) \oplus (V_1 \otimes W_1) , \qquad (V \otimes W)_1 = (V_0 \otimes W_1) \oplus (V_1 \otimes W_0) , $$
使得$|v \otimes w| = |v| + |w|$模$2$。域$K$的分次为$K_1 = 0$。$\mathsf{Vect}_K$的结合子与单位同构保持次数，所以分次向量空间构成一个单子范畴。

::: proposition prop:mcc-graded-symmetric (符号法则) {lean="none: this library has not stated the hexagon identities yet"}
设$K$为一个域。在$K$上的分次向量空间中，满足
$$ \sigma_{V, W}(v \otimes w) = (-1)^{|v| |w|} \, w \otimes v $$
下式的线性映射，其中$v$和$w$是齐次向量，构成一个对称。如果$K$的特征不是$2$，这个对称不是交换映射。
:::

::: proof
在$V_i \otimes W_j$上，映射$\sigma$是交换映射的$(-1)^{i j}$倍，所以它是线性的、保持次数，并且是同构。对于态射$f$和$g$，有$\sigma((f \otimes g)(v \otimes w)) = (-1)^{|f(v)| |g(w)|} g(w) \otimes f(v)$；当这些向量不是$0$时，还有$|f(v)| = |v|$和$|g(w)| = |w|$。所以$\sigma$是自然的。在@eq:mcc-hexagon中，结合子把纯张量映射到因子相同的纯张量。在$(a \otimes b) \otimes c$上（因子是齐次的），左边给出符号$(-1)^{|a| (|b| + |c|)}$，因为$|b \otimes c| = |b| + |c|$。右边给出$(-1)^{|a| |b|} (-1)^{|a| |c|}$，符号相同。第二个六边形以同样的方式在两边都给出$(-1)^{(|a| + |b|) |c|}$。最后，$\sigma \circ \sigma$把$v \otimes w$乘以$(-1)^{2 |v| |w|} = 1$。对于奇向量$v \ne 0$，有$\sigma(v \otimes v) = -v \otimes v$；当$2 \ne 0$在$K$中时，这个结果不是$v \otimes v$。
:::

从分次向量空间到$\mathsf{Vect}_K$的遗忘函子是强单子的，其结构等距为$\varphi$和$\varphi_0$。它不把符号规则映射到交换映射。交换映射也是分次向量空间的一个对称，所以同一个单子范畴有两个不同的对称。

## 把编织看作矩阵

程序包`monoidal`用基向量次数列表来存储一个分次空间。函数`Braid`构造$\sigma_{U, V}$的矩阵：它把位置$i n + k$处的$e_i \otimes f_k$映射到位置$k m + i$处的$\pm f_k \otimes e_i$，当两个向量都是奇向量时带上符号$-1$。

```go file=examples/F6/monoidal/monoidal.go region=swap
m, n := u.Dim(), v.Dim()
perm := make([]int, m*n)
sign := make([]int64, m*n)
for i := 0; i < m; i++ {
    for k := 0; k < n; k++ {
        perm[i*n+k] = k*m + i // e_i ⊗ f_k goes to f_k ⊗ e_i
        sign[i*n+k] = 1
        if u[i] == 1 && v[k] == 1 { // two odd vectors pass each other
            sign[i*n+k] = -1
        }
    }
}
```

由于结合子是单位矩阵，函数`Hexagons`在所有维数不超过$2$的分次空间三元组上，用@alg:mcc-kronecker检验上述六边形的两种简写形式。

## 辫

一个编织不一定是对称。在$n$股上，辫群$B_n$有生成元$s_1, \dots, s_{n - 1}$，其中$s_i$让第$i$股从第$i + 1$股上方越过；它对$|i - j| \ge 2$满足关系$s_i s_{i + 1} s_i = s_{i + 1} s_i s_{i + 1}$和$s_i s_j = s_j s_i$。辫构成一个严格的编织单子范畴：对象是自然数，态射$n \to n$是群$B_n$，不同自然数之间没有态射。乘法把两个辫并排放置，并且$\sigma_{1, 1} = s_1$。这里$s_1 \circ s_1$不是恒等映射，因为$B_2$是无限循环群。在任意编织单子范畴中，$B_n$作用在具有$n$个因子的$A \otimes \cdots \otimes A$上；在对称单子范畴中，这个作用经由对称群$S_n$分解。

::: check chk:mcc-braided
1. 检查$(\mathsf{Set}, \times, 1)$中第一个六边形在元素$((a, b), c)$上的情况。
2. 在分次向量空间中，设$u$为偶向量，$v$和$w$为奇向量。计算$\sigma(u \otimes v)$、$\sigma(v \otimes w)$和$\sigma(v \otimes (u \otimes w))$。
3. 在$(\mathsf{Set}, \times, 1)$中，证明$\sigma_{1, A} = \rho_A^{-1} \circ \lambda_A$。
:::
