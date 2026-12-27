---
title: 单子范畴
---

本节定义单子范畴，给出七个例子，并用坐标计算向量空间的结合子。

## 定义

从积范畴（@def:cat-product-category）出发的函子$\otimes \colon \mathcal{C} \times \mathcal{C} \to \mathcal{C}$是二元函子（@thm:fnt-bifunctor）。它把对象$A$和$B$送到对象$A \otimes B$，把态射$f \colon A \to A'$和$g \colon B \to B'$送到态射$f \otimes g \colon A \otimes B \to A' \otimes B'$，并满足
$$ (f' \circ f) \otimes (g' \circ g) = (f' \otimes g') \circ (f \otimes g) , \qquad 1_A \otimes 1_B = 1_{A \otimes B} . $$

::: definition def:mcc-monoidal (单子范畴)
**单子范畴**$(\mathcal{C}, \otimes, I, \alpha, \lambda, \rho)$是一个范畴$\mathcal{C}$，带有一个函子$\otimes \colon \mathcal{C} \times \mathcal{C} \to \mathcal{C}$、一个对象$I$和自然同构
$$ \alpha_{A, B, C} \colon (A \otimes B) \otimes C \to A \otimes (B \otimes C) , \qquad \lambda_A \colon I \otimes A \to A , \qquad \rho_A \colon A \otimes I \to A , $$
使得对所有对象$A$、$B$、$C$和$D$，五边形和三角形都交换：
$$ (1_A \otimes \alpha_{B, C, D}) \circ \alpha_{A, B \otimes C, D} \circ (\alpha_{A, B, C} \otimes 1_D) = \alpha_{A, B, C \otimes D} \circ \alpha_{A \otimes B, C, D} , $$ {#eq:mcc-pentagon}
$$ (1_A \otimes \lambda_B) \circ \alpha_{A, I, B} = \rho_A \otimes 1_B . $$ {#eq:mcc-triangle}
函子$\otimes$是单子积，$I$是**单位对象**，$\alpha$是结合子，$\lambda$和$\rho$分别是左单位子和右单位子。当$\alpha$、$\lambda$和$\rho$都是恒等态射时，单子范畴是严格的。
:::

::: lean def:mcc-monoidal
:::

结合子对它的三个变量同时是自然的，如@sec:mcc-opening所示。五边形比较把$((A \otimes B) \otimes C) \otimes D$的括号往右移的两种方式，如@fig:mcc-pentagon所示。三角形把结合子与单位子联系起来。

::: figure fig:mcc-pentagon {fig=f6-mcc-pentagon width=0.95}
单子范畴的五边形，以及$\mathsf{Vect}_\mathbb{Q}$中维度为$1$、$2$、$2$和$3$的五边形。左：给$A \otimes B \otimes C \otimes D$加括号的五个方式，用$A B$表示$A \otimes B$，由结合子相连。从$((A \otimes B) \otimes C) \otimes D$到$A \otimes (B \otimes (C \otimes D))$的两条路径相等。右：对于维度为$1$、$2$、$2$和$3$的$U$、$V$、$W$和$X$，下标为$(i, k, l, m)$的基向量在每种加括号方式的克罗内克顺序中位置相同。因此每个结合子都是$12$阶单位矩阵。程序把$12$个基向量当作嵌套对，沿两条路径追踪，并检查两条路径一致、五种顺序也一致。
:::

## 例子

下面给出七个例子。

1. *积。* 设$\mathcal{C}$是一个范畴，带有终对象$1$，且对每一对对象（@def:lim-terminal，@def:lim-product）选定了一个积$A \times B$。结合子$(A \times B) \times C \to A \times (B \times C)$是分量为指向$A$、$B$和$C$的三个投影的态射。单位子$1 \times A \to A$是投影。@eq:mcc-pentagon两边都以四个投影为分量，所以二者相等。三角形的结论同理可得。这就是笛卡尔单子结构。它给出$(\mathsf{Set}, \times, 1)$、$(\mathsf{Top}, \times, 1)$、$(\mathsf{Cat}, \times, 1)$和$(\mathsf{Vect}_K, \oplus, 0)$。
2. *余积。* 对偶地，带有初始对象$0$和余积$A + B$的范畴是单子范畴，其中$\alpha$由余积入射给出。在$\mathsf{Set}$中，这就是不交并$A + B$，以空集为单位对象（@exr:mcc-set-sum）。
3. *向量空间。* $(\mathsf{Vect}_K, \otimes, K)$是单子的，具有@sec:mcc-opening和$\rho(v \otimes c) = c v$的同构关系。@eq:mcc-pentagon两边都将$((a \otimes b) \otimes c) \otimes d$映射到$a \otimes (b \otimes (c \otimes d))$。在@eq:mcc-triangle中，两边都将$(a \otimes c) \otimes b$映射到$c (a \otimes b)$，对$c \in K$成立。纯张量张成这些空间，因此两个等式都成立。
4. *阿贝尔群与模。* $(\mathsf{Ab}, \otimes, \mathbb{Z})$以阿贝尔群的张量积为单子积，是单子范畴，公式相同。对交换环$R$，以$\otimes_R$为单子积、以$R$为单位对象的$R$-模同样构成单子范畴。A6 构造了模的张量积。
5. *自函子。* 对范畴$\mathcal{C}$，对$[\mathcal{C}, \mathcal{C}]$的对象令$F \otimes G = F \circ G$。对自然变换$\theta \colon F \Rightarrow F'$和$\psi \colon G \Rightarrow G'$，令$\theta \otimes \psi = \theta \ast \psi \colon F \circ G \Rightarrow F' \circ G'$为水平复合（@def:fnt-horizontal）。交换律（@thm:fnt-interchange）说明$\otimes$是函子。取$I = 1_{\mathcal{C}}$，这便构成严格单子范畴。
6. *幺半群。* 设$(M, \cdot, e)$是一个幺半群。集合$M$上的离散范畴（@def:cat-discrete）只有恒等态射。取$m \otimes n = m \cdot n$、$1_m \otimes 1_n = 1_{m \cdot n}$和$I = e$，它是严格单子范畴（@exr:mcc-discrete）。
7. *矩阵。* 在矩阵范畴$\mathrm{Mat}_K$（@def:cat-matrices）中，令$m \otimes n = m n$，并令$A \otimes B$为克罗内克积。@prop:tp-kronecker-rules的规则$(A \otimes B)(C \otimes D) = A C \otimes B D$说明$\otimes$是函子。取$I = 1$时这是严格单子范畴，因为$(A \otimes B) \otimes C = A \otimes (B \otimes C)$且$(1) \otimes A = A = A \otimes (1)$。

在前四个例子中，结合子不是恒等态射。单子积是范畴积的单子范畴称为笛卡尔单子范畴，而$(\mathsf{Vect}_K, \otimes, K)$不是笛卡尔单子范畴（@sec:mcc-opening）。

## 坐标中的五边形

最后一个例子用坐标说明向量空间的结合子。设$U$、$V$和$W$分别以$e_i$、$f_k$和$g_l$为基，其中$0 \le i < m$、$0 \le k < n$和$0 \le l < p$。按克罗内克积的顺序排列$U \otimes V$的基，使$e_i \otimes f_k$位于位置$i n + k$。那么$(e_i \otimes f_k) \otimes g_l$位于$(U \otimes V) \otimes W$的位置$(i n + k) p + l$，$e_i \otimes (f_k \otimes g_l)$位于$U \otimes (V \otimes W)$的位置$i (n p) + (k p + l)$。这两个数相等。所以$\alpha_{U, V, W}$的矩阵是$m n p$阶单位矩阵。把$n$送到$K^n$的函子$\mathrm{Mat}_K \to \mathsf{Vect}_K$是到有限维空间的等价（@thm:eqv-mat-vect），它把$\mathrm{Mat}_K$的严格结构变成$\mathsf{Vect}_K$的结构。@fig:mcc-pentagon对四个空间验证了这一点。

程序包`monoidal`用以下算法计算两个矩阵的张量积。

::: algorithm alg:mcc-kronecker (两个矩阵的张量积)
1. 设$A$为$n \times m$，$B$为$p \times q$，并设$C$为$n p \times m q$零矩阵
2. 对于$0 \le i < n$、$0 \le j < m$、$0 \le k < p$和$0 \le l < q$
3. | 置 $c_{i p + k, j q + l} = a_{ij} b_{kl}$
4. 返回 $C$
:::

::: lean alg:mcc-kronecker
:::

该算法用了$n m p q$次乘法。设$e_i$和$f_k$是$A$和$B$的目标的基，$e'_j$和$f'_l$是它们源的基。$C$的第$i p + k$行属于$e_i \otimes f_k$，第$j q + l$列属于$e'_j \otimes f'_l$，因此$C$是$A \otimes B$在克罗内克顺序下的矩阵。

```go file=examples/F6/monoidal/monoidal.go region=kronecker
n, m, p, q := a.Rows(), a.Cols(), b.Rows(), b.Cols()
c := Zero(n*p, m*q)
for i := 0; i < n; i++ {
    for j := 0; j < m; j++ {
        for k := 0; k < p; k++ {
            for l := 0; l < q; l++ { // (e_i ⊗ f_k)-th row, (e'_j ⊗ f'_l)-th column
                c[i*p+k][j*q+l].Mul(a[i][j], b[k][l])
            }
        }
    }
}
```

函数`Assoc`由基向量的位置构建$\alpha_{U, V, W}$的矩阵。测试验证该矩阵是单位矩阵，并检验@prop:tp-kronecker-rules在随机有理矩阵上的规则。

::: check chk:mcc-monoidal
1. 在$(\mathsf{Set}, \times, 1)$中，在元素上写出$\alpha$、$\lambda$和$\rho$，并检查元素$((a, \ast), b)$上的三角形是否交换。
2. 按@alg:mcc-kronecker对$A = \begin{pmatrix} 1 & 2 \end{pmatrix}$和$B = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$计算$A \otimes B$。$\mathrm{Mat}_K$中哪些对象是它的源对象和目标对象？
3. 在由幺半群$M$得到的幺半范畴中，$\alpha_{a, b, c}$、$\lambda_a$和$\rho_a$分别是什么？
:::
