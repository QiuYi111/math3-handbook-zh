---
title: 右正合性
---

## 映射的张量积

设$f : M \to M'$和$g : N \to N'$是右和左$R$-模的同态。映射$(m, n) \mapsto f(m) \otimes g(n)$在每个变量中是可加的且平衡的：
$$ f(mr) \otimes g(n) = f(m)r \otimes g(n) = f(m) \otimes r\,g(n) = f(m) \otimes g(rn) . $$
因此，由@thm:tnsm-universal可得同态$f \otimes g : M \otimes_R N \to M' \otimes_R N'$，满足
$$ (f \otimes g)(m \otimes n) = f(m) \otimes g(n) . $$
在纯张量上验证，可得$(f'f) \otimes (g'g) = (f' \otimes g')(f \otimes g)$和$\mathrm{id}_M \otimes \mathrm{id}_N = \mathrm{id}$。对向量空间来说，这就是@prop:tp-map-product所述的映射。我们记$f \otimes 1$为$f \otimes \mathrm{id}_N$。

## 一个变成零的单射

序列
$$ 0 \to \mathbb{Z} \xrightarrow{\ 2\ } \mathbb{Z} \xrightarrow{\ \pi\ } \mathbb{Z}/2 \to 0 $$
是精确的（@ex:exsq-two）。把它与$\mathbb{Z}/2$作张量积。由@prop:tnsm-unit和@prop:tnsm-cyclic-groups，每一项都变成$\mathbb{Z}/2$，而第一个映射变成
$$ (2 \otimes \mathrm{id})(k \otimes b) = 2k \otimes b = k \otimes 2b = k \otimes 0 = 0 , $$
且$\pi \otimes \mathrm{id}$是同构。新的序列
$$ \mathbb{Z}/2 \xrightarrow{\ 0\ } \mathbb{Z}/2 \xrightarrow{\ \cong\ } \mathbb{Z}/2 \to 0 $$
是精确的，但前面不能加上$0 \to$（@fig:tnsm-not-left-exact）。在同构$2\mathbb{Z} \cong \mathbb{Z}$下，这就是@ex:tnsm-2z。

::: figure fig:tnsm-not-left-exact {fig=a6-tnsm-not-left-exact width=0.9}
作张量积可能破坏单射。(a) 在$\mathbb{Z}$上乘以$2$是单射；空心奇数不在其像中。(b) 它与$\mathbb{Z}/2$的张量积是$\mathbb{Z} \otimes \mathbb{Z}/2 \cong \mathbb{Z}/2$上的映射$2 \otimes \mathrm{id}$。它把$1 \otimes 1$映到$2 \otimes 1 = 1 \otimes 2 = 0$，所以是零映射。
:::

所以张量积不是左正合的，但它是右正合的。

## 右正合性

::: theorem thm:tnsm-right-exact (张量积是右正合的)
设$N$是左$R$-模，且
$$ M' \xrightarrow{\ f\ } M \xrightarrow{\ g\ } M'' \to 0 $$
是右$R$-模的精确序列。则
$$ M' \otimes_R N \xrightarrow{\ f \otimes 1\ } M \otimes_R N \xrightarrow{\ g \otimes 1\ } M'' \otimes_R N \to 0 $$
是精确的。同样，左$R$-模的精确序列$N' \to N \to N'' \to 0$，对每个右$R$-模$M$，都给出精确序列$M \otimes_R N' \to M \otimes_R N \to M \otimes_R N'' \to 0$。
:::

::: proof
我们证明第一部分。设$L = \operatorname{im}(f \otimes 1)$。

$g \otimes 1$是满射，因为$M'' \otimes_R N$的每个纯张量$g(m) \otimes n$都是$(g \otimes 1)(m \otimes n)$。

$L \subseteq \ker(g \otimes 1)$，因为 $(g \otimes 1)(f \otimes 1) = (gf) \otimes 1 = 0$。

$\ker(g \otimes 1) \subseteq L$。$g \otimes 1$诱导出$\bar g : (M \otimes_R N)/L \to M'' \otimes_R N$，满足$\bar g(m \otimes n + L) = g(m) \otimes n$。我们构造$\bar g$的左逆$h$。对$m'' \in M''$，选取$m$使$g(m) = m''$，并令
$$ \beta(m'', n) = m \otimes n + L . $$
它与$m$的选取无关：若$g(m_1) = m''$，则存在$m'$使$m - m_1 = f(m')$，所以$(m - m_1) \otimes n \in L$。映射$\beta$是平衡的，因为$g(m + m_1) = g(m) + g(m_1)$、$g(mr) = g(m)r$和$mr \otimes n = m \otimes rn$。因此由@thm:tnsm-universal得到$h$，满足$h(g(m) \otimes n) = m \otimes n + L$。于是$h\bar g$固定了$m \otimes n + L$这些类，而它们生成$(M \otimes_R N)/L$，所以$h\bar g = \mathrm{id}$。因此$\bar g$是单射，且$\ker(g \otimes 1) = L$。
:::

::: lean thm:tnsm-right-exact
:::

所以$M'' \otimes_R N$是$M \otimes_R N$模去$M' \otimes_R N$的像所得的商。第7章称模$N$是平坦的，如果$- \otimes_R N$把每个单射都保持为单射，从而把所有精确序列都保持为精确序列。由上面的例子可知，$\mathbb{Z}/2$在$\mathbb{Z}$上不平坦。

## 直和

::: proposition prop:tnsm-direct-sums (张量积与直和)
设$(M_i)_{i \in I}$为一组右$R$-模，$N$为左$R$-模。则
$$ \Bigl(\bigoplus_{i \in I} M_i\Bigr) \otimes_R N \cong \bigoplus_{i \in I} (M_i \otimes_R N), \qquad (m_i)_i \otimes n \mapsto (m_i \otimes n)_i . $$
同样地，对于右$R$-模$M$和一族左$R$-模$N_j$，有$M \otimes_R \bigoplus_j N_j \cong \bigoplus_j (M \otimes_R N_j)$。
:::

::: proof
对$m = (m_i)_i$，只有有限多个$m_i$非零，所以$(m, n) \mapsto (m_i \otimes n)_i$是到$\bigoplus_i (M_i \otimes_R N)$的平衡映射。因此由@thm:tnsm-universal得到$\Phi$，满足$\Phi(m \otimes n) = (m_i \otimes n)_i$。设包含映射为$\iota_i$（@def:modh-direct-sum），令$\Psi(x) = \sum_i (\iota_i \otimes 1)(x_i)$。则$\Psi\Phi(m \otimes n) = m \otimes n$；当$x$只有一个非零坐标$x_k = m_k \otimes n$时，有$\Phi\Psi(x) = x$。这类元素生成直和，所以$\Phi$和$\Psi$互为逆映射。
:::

::: lean prop:tnsm-direct-sums
:::

例如，$(\mathbb{Z} \oplus \mathbb{Z}/4) \otimes \mathbb{Z}/10 \cong \mathbb{Z}/10 \oplus \mathbb{Z}/2$。

## 自由模

自由模是若干个$R$的直和（@def:modh-free）。

::: theorem thm:tnsm-free (自由模的张量积)
设$R$是环。

1. 对每个左$R$-模$M$，作为左$R$-模有$R^n \otimes_R M \cong M^n$，其同构由$(r_1, \dots, r_n) \otimes m \mapsto (r_1 m, \dots, r_n m)$给出。
2. 设$R$是交换环，并设$E$和$F$是基分别为$(e_i)_{i \in I}$和$(f_j)_{j \in J}$的自由$R$-模。则张量$e_i \otimes f_j$是$E \otimes_R F$的一组基。因此$R^m \otimes_R R^n \cong R^{mn}$。
:::

::: proof
1. 由@prop:tnsm-direct-sums和@prop:tnsm-unit可知，
$$ R^n \otimes_R M \cong \bigoplus_{i = 1}^n (R \otimes_R M) \cong M^n, \qquad (r_i)_i \otimes m \mapsto (r_i \otimes m)_i \mapsto (r_i m)_i . $$
对@prop:tnsm-bimodule的作用来说，这两个映射都是$R$-线性的。
2. 记$E = \bigoplus_i R e_i$。如第1项所示，由@prop:tnsm-direct-sums和@prop:tnsm-unit得到$E \otimes_R F \cong \bigoplus_{i \in I} F$，且$e_i \otimes f_j$在位置$i$处映到$f_j$。这些元素是$\bigoplus_i F$的一组基。
:::

::: lean thm:tnsm-free
:::

对$x = \sum_i x_i e_i$和$y = \sum_j y_j f_j$，有$x \otimes y = \sum_{i, j} x_i y_j\, e_i \otimes f_j$，其系数矩阵为$x y^{\mathsf T}$。例如在$\mathbb{Z}^2 \otimes \mathbb{Z}^3$中，$(1, 2) \otimes (3, -1, 4)$的系数矩阵为$\begin{pmatrix} 3 & -1 & 4 \\ 6 & -2 & 8 \end{pmatrix}$。纯张量的系数矩阵的秩至多为$1$，所以$e_1 \otimes f_1 + e_2 \otimes f_2$不是纯张量。

## 由表示得到张量积

右正合性把$M$的一个表示变成$M \otimes_R N$的一个表示。设$R$是交换环，并设对$l \times k$矩阵$A$有$M = R^l / AR^k$（@def:modh-presentation），于是$R^k \xrightarrow{A} R^l \to M \to 0$是精确的。由@thm:tnsm-right-exact和@thm:tnsm-free的第1项，
$$ N^k \xrightarrow{\ A\ } N^l \to M \otimes_R N \to 0 $$
是精确的，其中$A$作用于$N$中元素组成的列：$e_j \otimes n$映到$Ae_j \otimes n = \sum_i a_{ij}\, e_i \otimes n$，即列$(a_{1j} n, \dots, a_{lj} n)$。所以$M \otimes_R N \cong N^l / AN^k$。当$N = R/I$时，这就是由$A$（其元素模$I$理解）所给出的模。

取$M = \mathbb{Z}^2/A\mathbb{Z}^2$，其中$A = \begin{pmatrix} 4 & 6 \\ 6 & 4 \end{pmatrix}$。模$2$时，$A$是$0$，所以$M \otimes \mathbb{Z}/2 \cong (\mathbb{Z}/2)^2$。模$5$时，$A$是$\begin{pmatrix} 4 & 1 \\ 1 & 4 \end{pmatrix}$，在$\mathbb{Z}/5$上的秩为$1$，所以$M \otimes \mathbb{Z}/5 \cong \mathbb{Z}/5$。$A$的 Smith 标准形$\operatorname{diag}(2, 10)$给出$M \cong \mathbb{Z}/2 \oplus \mathbb{Z}/10$，与@eq:tnsm-groups一致。这种方法不需要 Smith 标准形。

::: check chk:tnsm-right-exact
1. 把$0 \to \mathbb{Z} \xrightarrow{3} \mathbb{Z} \to \mathbb{Z}/3 \to 0$与$\mathbb{Z}/3$作张量积。哪些映射变成零？正合性在哪里失效？
2. 把同一个序列与$\mathbb{Z}/2$作张量积。所得结果若在$0 \to$后面，是否精确？
3. 在基$e_i \otimes f_j$下，把$(1, 2) \otimes (3, 1)$写在$\mathbb{Z}^2 \otimes \mathbb{Z}^2$中。
4. 求$(\mathbb{Z} \oplus \mathbb{Z}/3) \otimes \mathbb{Z}/6$，依据@prop:tnsm-direct-sums。
:::
