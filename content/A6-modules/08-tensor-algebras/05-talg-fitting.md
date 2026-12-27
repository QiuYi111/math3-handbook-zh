---
title: 拟合理想
---

## 子式的理想

在主理想整环上，@prop:snf-minors可以由呈现矩阵的子式读出不变因子。在其他环上可能没有史密斯标准形，但菲廷证明了：子式的理想只与模有关@fitting1936。

设$B$是$R$上的矩阵，$I_r(B)$是由它的$r \times r$阶子式生成的理想，其中$I_0(B) = R$；如果$B$没有$r \times r$阶子矩阵，则令$I_r(B) = 0$。沿一列展开可得$I_r(B) \subseteq I_{r-1}(B)$。设$M$由$m_1, \dots, m_n$生成。关系$v \in R^n$，其中$\sum_i v_i m_i = 0$，构成一个子模$K$，并且$M \cong R^n / K$。

::: definition def:talg-fitting-ideal (拟合理想)
设$M$由$m_1, \dots, m_n$生成，关系模为$K$。对于$0 \leq j < n$，**拟合理想**$\operatorname{Fitt}_j(M)$是由所有$n \times p$矩阵的$(n - j) \times (n - j)$阶子式生成的理想；这些矩阵的列都在$K$中，这里取遍所有$p$。对于$j \geq n$，规定$\operatorname{Fitt}_j(M) = R$。所以
$$ \operatorname{Fitt}_0(M) \subseteq \operatorname{Fitt}_1(M) \subseteq \operatorname{Fitt}_2(M) \subseteq \dots \subseteq R . $$
:::

::: lean def:talg-fitting-ideal
:::

实际上我们使用一个呈现矩阵$A$（@def:modh-presentation），其列生成$K$。

::: lemma lem:talg-fitting-matrix (呈现矩阵的子式) {lean="none: Mathlib has no Fitting ideals, and a change of the presentation matrix needs a long argument on minors"}
设$n \times k$矩阵$A$的列生成$m_1, \dots, m_n$的关系$K$。则对于$0 \leq j < n$，有$\operatorname{Fitt}_j(M) = I_{n-j}(A)$。对于矩阵$B$和$C$，有$I_r(BC) \subseteq I_r(B)$；对每个可逆的$P$，有$I_r(PB) = I_r(B)$。
:::

::: proof
$BC$的每个$r \times r$阶子矩阵的每一列，都是$B$在相同几行上的列的线性组合。将行列式按每一列线性展开：每一项都是$B$的一个$r \times r$阶子式的倍数。所以$I_r(BC) \subseteq I_r(B)$。对行作同样的论证可得$I_r(PB) \subseteq I_r(B)$；把它用于$P^{-1}$，可得相反的包含关系。$A$的列在$K$中，所以$I_{n-j}(A) \subseteq \operatorname{Fitt}_j(M)$。如果$B$的列在$K$中，那么$B = AC$，所以$I_{n-j}(B) \subseteq I_{n-j}(A)$。
:::

## 这些理想与生成元的选择无关

::: theorem thm:talg-fitting-invariant (拟合理想是不变量) {lean="none: the proof rests on the lemma on the minors of a presentation matrix, which is not in Lean yet"}
设$M$是有限生成模。理想$\operatorname{Fitt}_j(M)$与生成元的选择无关。同构的模有相同的拟合理想。
:::

::: proof
先加入一个生成元$y = \sum_i c_i m_i$。向量$(v, s) \in R^{n+1}$恰好当$v + sc \in K$时是一个新的关系。所以新关系由$(v, 0)$（其中$v \in K$）和$(-c, 1)$张成，而每个新关系矩阵都是某个$C$对应的$B'C$。
$$ B' = \begin{bmatrix} B & -c \\ 0 & 1 \end{bmatrix} \qquad \text{with the columns of } B \text{ in } K . $$
对每个$i \leq n$，把最后一行乘以$c_i$加到第$i$行。这是$B' \mapsto PB'$，其中$P$可逆，它给出$B'' = \begin{bmatrix} B & 0 \\ 0 & 1 \end{bmatrix}$。$B''$的一个$(r + 1) \times (r + 1)$阶子式，要么是$B$的一个$r \times r$阶子式，要么是$0$，要么是$B$的一个$(r + 1) \times (r + 1)$阶子式。所以由@lem:talg-fitting-matrix得$I_{r+1}(B'C) \subseteq I_{r+1}(B') = I_{r+1}(B'') = I_r(B)$，而$B'$本身就是一个新关系矩阵。当$r = n - j$时，新的$\operatorname{Fitt}_j$就是原来的那个。

对于两组生成元，先把第二组逐个加入第一组，再把第一组逐个加入第二组。按这两种顺序都得到并集。由@lem:talg-fitting-matrix可知，置换矩阵$P$不改变理想，所以两边的理想相同。同构保持生成元和关系不变。
:::

如果$M$有$j$个生成元，则$\operatorname{Fitt}_j(M) = R$。因此$\operatorname{Fitt}_j(M) \neq R$意味着$M$需要超过$j$个生成元。设$\operatorname{Ann}(M) = \{r \in R : rM = 0\}$。

::: proposition prop:talg-fitting-annihilator (理想$\operatorname{Fitt}_0$使该模为零) {lean="none: the proof rests on the lemma on the minors of a presentation matrix, which is not in Lean yet"}
对每个有限生成模$M$，有$\operatorname{Fitt}_0(M) \subseteq \operatorname{Ann}(M)$。
:::

::: proof
设$B$是$n \times n$矩阵，其列都在$K$中，$m$是由生成元组成的列。则$B^{\mathsf{T}} m = 0$。乘以$\operatorname{adj}(B^{\mathsf{T}})$，由@eq:talg-adjugate得$(\det B)\, m_i = 0$。
:::

## 例子

在主理想整环上，若$M$的呈现矩阵为$\operatorname{diag}(d_1, \dots, d_n)$且满足$d_1 \mid d_2 \mid \dots \mid d_n$，则@prop:snf-minors给出
$$ \operatorname{Fitt}_j(M) = (d_1 d_2 \cdots d_{n-j}) \qquad (0 \leq j \leq n) . $$ {#eq:talg-fitting-pid}
所以拟合理想在同构意义下确定了$M$（@exr:talg-fitting1936）。

::: example ex:talg-fitting-zmzn (群$\mathbb{Z}/m \oplus \mathbb{Z}/n$)
呈现矩阵$\operatorname{diag}(m, n)$给出
$$ \operatorname{Fitt}_0 = (mn) , \qquad \operatorname{Fitt}_1 = (m, n) = (\gcd(m, n)) , \qquad \operatorname{Fitt}_2 = \mathbb{Z} . $$
所以$\mathbb{Z}/4 \oplus \mathbb{Z}/6$和$\mathbb{Z}/2 \oplus \mathbb{Z}/12$都给出$(24) \subseteq (2) \subseteq \mathbb{Z}$，因此它们同构。$\mathbb{Z}/24$有$\operatorname{Fitt}_1 = \mathbb{Z}$，所以它与它们不同。
:::

::: example ex:talg-fitting-xy ($k[x, y]$上的两个模)
设域$k$上的$R = k[x, y]$。$k = R/(x, y)$的呈现矩阵为$\begin{bmatrix} x & y \end{bmatrix}$，所以其零化子为$\operatorname{Fitt}_0(k) = (x, y)$，并且$\operatorname{Fitt}_1(k) = R$。

现在取$I = (x, y)$，生成元为$x$和$y$。如果$ax + by = 0$，那么素元$x$整除$by$，所以$b = xg$和$a = -yg$。因此呈现矩阵是列$(-y, x)$，它没有$2 \times 2$阶子式，于是
$$ \operatorname{Fitt}_0(I) = 0 , \qquad \operatorname{Fitt}_1(I) = (x, y) , \qquad \operatorname{Fitt}_2(I) = R . $$
因为$\operatorname{Fitt}_1(I) \neq R$，所以$I$不是主理想：这再次证明了@prop:pring-not-principal。
:::

## 在整数上的计算

::: algorithm alg:talg-fitting (整数上的拟合理想) {lean="none: the proof that the method is correct rests on the lemma on the minors of a presentation matrix, which is not in Lean yet"}
输入：$n \times k$整数矩阵$A$。输出：整数$g_0, \dots, g_n \geq 0$，满足$\operatorname{Fitt}_j(\mathbb{Z}^n / A\mathbb{Z}^k) = (g_j)$。

1. 对$j = 0, 1, \dots, n$：
2. $\quad r \gets n - j$；如果$r = 0$，则$g_j \gets 1$，再转到下一个$j$
3. $\quad g_j \gets 0$
4. $\quad$对每组$r$行和每组$r$列：$g_j \gets \gcd(g_j, \text{the minor})$
5. 返回$g_0, \dots, g_n$
:::

在$\mathbb{Z}$中，由若干整数生成的理想由它们的最大公因数生成，所以由@lem:talg-fitting-matrix可知该算法正确。它对每个$j$计算$\binom{n}{r}\binom{k}{r}$个子式（@fig:talg-fitting）。`examples/A6/algebras`中的函数`Fitting`按此过程实现：

```go file=examples/A6/algebras/algebras.go region=fitting
r := n - j
if r == 0 {
    g[j] = 1 // the empty minor is 1
    continue
}
for _, rows := range subsets(n, r) {
    for _, cols := range subsets(k, r) {
        m := make([][]int64, r)
        for p, i := range rows {
            for _, l := range cols {
                m[p] = append(m[p], a[i][l])
            }
        }
        g[j] = gcd(g[j], Det(m))
    }
}
```

::: figure fig:talg-fitting {fig=a6-talg-fitting width=0.95}
设群$M \cong \mathbb{Z}/2 \oplus \mathbb{Z}/2$的呈现矩阵为$A = \begin{bmatrix} 2 & 0 & 6 \\ 0 & 4 & 2 \end{bmatrix}$。$2 \times 2$阶子式$[ij]$（取列$i$和$j$）给出$\operatorname{Fitt}_0(M) = (4)$，其各元素给出$\operatorname{Fitt}_1(M) = (2)$。由@eq:talg-fitting-pid，得$d_1 = 2$和$d_1 d_2 = 4$。
:::

::: check chk:talg-fitting
1. 求$\mathbb{Z}/6 \oplus \mathbb{Z}/10$在$\mathbb{Z}$上的拟合理想，并把该群写成史密斯标准形。
2. 求$\mathbb{Z}$-模$\mathbb{Z}^2$和$\mathbb{Z} \oplus \mathbb{Z}/5$的拟合理想。
3. 设$R = k[x]$。求$R/(x^2)$和$R/(x) \oplus R/(x)$的拟合理想。
:::
