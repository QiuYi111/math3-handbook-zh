---
title: 用奇异值分解求主成分
---

设$X \in \mathbb{R}^{n \times p}$的均值为$\bar x$，中心化数据$X_c = X - \mathbf{1} \bar x^{\mathsf T}$的秩为$r$。将薄奇异值分解写作$X_c = U \Sigma V^{\mathsf T}$，其中$U \in \mathbb{R}^{n \times r}$和$V \in \mathbb{R}^{p \times r}$具有正交列向量，且$\Sigma = \operatorname{diag}(\sigma_1, \dots, \sigma_r)$、$\sigma_1 \ge \dots \ge \sigma_r > 0$。然后
$$ S = \frac{1}{n - 1} X_c^{\mathsf T} X_c = V \, \frac{\Sigma^2}{n - 1} \, V^{\mathsf T} , \qquad \lambda_j = \frac{\sigma_j^2}{n - 1} , $$ {#eq:eym-s-from-svd}
特征值$\lambda_{r+1}, \dots, \lambda_p$为0。这是@thm:pca-svd。我们记$U_k$和$V_k$为$U$和$V$的前$k$列，以及$\Sigma_k = \operatorname{diag}(\sigma_1, \dots, \sigma_k)$。

## 分数、载荷和重构

::: definition def:eym-scores (载荷与得分)
设$X_c = U \Sigma V^{\mathsf T}$为中心化数据的薄奇异值分解。$V$的第$v_j$列是成分$j$的**载荷**向量，其第$v_{lj}$项是变量$l$在成分$j$上的载荷。第$i$行在成分$j$上的得分是$z_{ij} = (x_i - \bar x)^{\mathsf T} v_j$。前$k$个成分上的得分构成$n \times k$矩阵。
$$ X_c V_k = U_k \Sigma_k . $$ {#eq:eym-scores}
由$k$个成分重构行$i$是$\hat x_i = \bar x + V_k V_k^{\mathsf T} (x_i - \bar x)$。
:::

::: lean def:eym-scores
:::

加载向量是A1的主方向。单词“加载”表明$v_{lj}$说明变量$l$在成分$j$中的权重。有些书籍将加载值乘以$\sqrt{\lambda_j}$，而@sec:eym-beyond在双图中体现了这种缩放。每个$v_j$仅在$\sigma_j$互不相同时其符号固定。程序会固定符号，例如通过使模最大的元素为正，然后将$u_j$随之调整。

@fig:eym-mean-loadings将数字的载荷以图像形式呈现。第一个载荷在左下方较暗，顶部和底部中央列以及右上方较亮。具有高第一得分的图像，在四或六的笔画处有墨迹。四的平均第一得分为22.3，六为16.2，而一为5.4。第二个载荷在中间两列呈现明显的垂直暗条，右下角较亮。具有高第二得分的数字属于七（平均15.8）和一（12.7），其笔画沿中线延伸。后续载荷显示更精细的模式，且解释的方差较小。

::: figure fig:eym-mean-loadings {fig=c5-eym-mean-loadings width=0.95}
平均数字$\bar x$（左）以及数字的前六个主成分$v_1, \dots, v_6$，每个均以 8 行 8 列像素图像形式展示。平均值从白色（0）到黑色（16）变化，主成分从白色（$-0.4$）经灰色（0）到黑色（$0.4$）变化。六个主成分的方差分别为 179.01、163.72、141.79、101.10、69.51 和 59.11。
:::

::: proposition prop:eym-reconstruction-error (重建的误差)
设 $1 \le k < r$，设 $A_k$为矩阵 $A = X_c$（@eq:svdc-ak）的秩为 $k$的截断奇异值分解。则 $X_c V_k V_k^{\mathsf T} = A_k$，且
$$ \sum_{i=1}^{n} \lVert x_i - \hat x_i \rVert^2 = \lVert X_c - A_k \rVert_F^2 = \sum_{j > k} \sigma_j^2 = (n - 1) \sum_{j > k} \lambda_j . $$ {#eq:eym-reconstruction-error}
:::

::: proof
由于$V^{\mathsf T} V_k$是顶部为单位矩阵、下方为零的$r \times k$矩阵，因此$X_c V_k = U \Sigma V^{\mathsf T} V_k = U_k \Sigma_k$。所以$X_c V_k V_k^{\mathsf T} = U_k \Sigma_k V_k^{\mathsf T} = A_k$。$X_c - X_c V_k V_k^{\mathsf T}$的第$i$行是$\bigl( (x_i - \bar x) - V_k V_k^{\mathsf T} (x_i - \bar x) \bigr)^{\mathsf T} = (x_i - \hat x_i)^{\mathsf T}$。因此左边的和为$\lVert X_c - A_k \rVert_F^2$。现在$X_c - A_k = \sum_{j > k} \sigma_j u_j v_j^{\mathsf T}$是一个SVD，其奇异值为$\sigma_{k+1}, \dots, \sigma_r$，而@thm:norm-sigma给出$\sum_{j > k} \sigma_j^2$。最后的形式是@eq:eym-s-from-svd。
:::

::: lean prop:eym-reconstruction-error
:::

这又是@thm:best-subspace，其中用重建代替了投影。全部数据的相对误差是$\lVert X_c - A_k \rVert_F / \lVert X_c \rVert_F$。其平方是前$k$个成分未能解释的方差份额。

@fig:eym-reconstruction重建一个零。它的第一个得分是$-1.26$，相对于第二个得分$-21.27$而言较小。因此一个分量几乎恢复了平均数字，而两个分量已形成闭环。当有20个分量时，误差仅为平均值距离的四分之一。

::: figure fig:eym-reconstruction {fig=c5-eym-reconstruction width=0.95}
数字的首张图像为零（左），及其从$k = 1, 2, 5, 10$和20个分量重建的结果$\hat x$。相对误差$\lVert x - \hat x \rVert / \lVert x - \bar x \rVert$分别为1.00、0.74、0.48、0.38和0.26。该图像的前两个得分是$-1.26$和$-21.27$。
:::

## 为何该程序使用奇异值分解（SVD）

$S$的特征值与$X_c$的奇异值分解在精确算术下具有相同的分量。在浮点运算中它们会有所不同。一个具有后向稳定性的奇异值分解能够以绝对误差约$u \sigma_1$找到每个$\sigma_j$，其中$u$是单位舍入误差（@thm:svdc-perturbation）。因此，$\lambda_j$的相对误差为$u \sigma_1 / \sigma_j$。在形成$S$时，我们对它的各个元素进行舍入，引入约$u \lVert S \rVert_2 = u \lambda_1$的误差。即使是一个完美的特征值程序，也只能以相对误差$u \lambda_1 / \lambda_j = u (\sigma_1 / \sigma_j)^2$得到$\lambda_j$。

形成$S$的平方比。利用$\sigma_1 / \sigma_j = 10^6$和$u \approx 10^{-16}$，奇异值分解（SVD）可得到约10位数字的$\lambda_j$，而通过$S$的路径则约为4位。薄SVD需要$O(np \min(n, p))$次运算，与在$n \ge p$条件下形成$S$的运算量同阶。因此该程序从未形成$S$。

::: algorithm alg:eym-pca (主成分通过薄的奇异值分解获得)
1. $\bar x \leftarrow$列均值为 $X$
2. $X_c \leftarrow X - \mathbf{1} \bar x^{\mathsf T}$
3. 用双对角化及戈卢布-雷恩施算法计算薄的奇异值分解 $X_c = U \Sigma V^{\mathsf T}$（@alg:svdc-bidiagonalize，@alg:svdc-golub-reinsch）
4. 对于$j = 1, \dots, r$：
5. | 若$v_j$中模最大的项为负：$v_j \leftarrow -v_j$和$u_j \leftarrow -u_j$
6. $\lambda_j \leftarrow \sigma_j^2 / (n - 1)$ 对应每个 $j$
7. 返回 $\bar x$、$V$、兰兰的 $\lambda_j$ 以及分数 $U_k \Sigma_k$
:::

`pca` 包中的函数 `PCA` 实现了第 1 到第 6 行。它调用 `examples/C3/svd` 包中的 `svd.SVD` 函数，即 C3 第 5 章的程序。

```go file=examples/C5/pca/pca.go region=eym-pca
Xc, m := Centre(X)
U, sigma, V, _, err := svd.SVD(Xc)
if err != nil {
    return nil, err
}
for j := range sigma {
    big := 0
    for i := 1; i < V.Rows; i++ {
        if math.Abs(V.At(i, j)) > math.Abs(V.At(big, j)) {
            big = i
        }
    }
    if V.At(big, j) < 0 {
        for i := 0; i < V.Rows; i++ {
            V.Set(i, j, -V.At(i, j))
        }
        for i := 0; i < U.Rows; i++ {
            U.Set(i, j, -U.At(i, j))
        }
    }
}
lam := make([]float64, len(sigma))
for j, s := range sigma {
    lam[j] = s * s / float64(X.Rows-1)
}
```

测试`TestIrisEigenvalues`在`bezdekIris.data`[@fisher1936; @anderson1935; @bezdek1999]的150朵鸢尾花上运行。它得到特征值4.2282、0.2427、0.0782和0.0238。第一个主成分解释了92.46%的方差，@exr:eym-iris-share让你验证这一点。

## 变量数量多于行数

一项基因表达研究可能有 $n = 100$ 个样本和 $p = 20000$ 个基因。那么 $S$ 的阶为 20000，而数据的秩最多为 99。各行给出一个更小的矩阵，它包含同样的信息，即本卷第一章中中心化各行的格拉姆矩阵。

::: proposition prop:eym-gram-trick (中心化行的格拉姆矩阵)
设 $G = X_c X_c^{\mathsf T} \in \mathbb{R}^{n \times n}$。则 $G = U \Sigma^2 U^{\mathsf T}$，所以 $G$的非零特征值为 $\sigma_1^2, \dots, \sigma_r^2$，对应的特征向量为 $u_1, \dots, u_r$。对于 $j \le r$，载荷和得分是
$$ v_j = \frac{1}{\sigma_j} X_c^{\mathsf T} u_j , \qquad X_c v_j = \sigma_j u_j . $$ {#eq:eym-gram-trick}
形成$G$及其特征值需要$O(n^2 p + n^3)$次运算，而$S$仅需$O(n p^2 + p^3)$次运算。
:::

::: lean prop:eym-gram-trick
:::

证明将薄的奇异值分解（@exr:eym-gram-trick）展开。对于基因而言，特征值问题的阶数为100，而非20000。该命题的重要性远超过其计算成本所暗示的。得分仅通过中心化行之间的内积来依赖数据。@sec:eym-mds利用这一点，在只知道点之间距离的情况下进行定位。

## 变分形式

A1 逐个求出了主方向。A2 和 C3 的两个结果可一次求出全部这 $k$ 个主方向。瑞利商 $R_S(v) = v^{\mathsf T} S v / v^{\mathsf T} v$ 是沿 $v \ne 0$ 方向的直线上的方差。柯朗–费舍尔定理（@thm:man-courant-fischer）说
$$ \lambda_k = \max_{\dim \mathcal{V} = k} \; \min_{v \in \mathcal{V}, \, v \ne 0} R_S(v) . $$ {#eq:eym-courant-fischer}
所以$\lambda_k$是任意一个维度为$k$的子空间中每条直线的方差至少能达到的最大值。达到这一值的子空间是由$V_k$张成的。

方差之和也有最大值形式。Ky Fan 证明了 [@fan1951]：对于对称的 $S$ 和 $1 \le k \le p$，
$$ \max \bigl\{ \operatorname{tr}(W^{\mathsf T} S W) : W \in \mathbb{R}^{p \times k}, \; W^{\mathsf T} W = I_k \bigr\} = \lambda_1 + \dots + \lambda_k , $$ {#eq:eym-trace-max}
在$W = V_k$处取得最大值。迹$\operatorname{tr}(W^{\mathsf T} S W) = \lVert X_c W \rVert_F^2 / (n - 1)$是投影到$W$张成空间上的方差。由勾股定理，$\lVert X_c \rVert_F^2$等于该投影部分加上到该子空间的距离平方。因此，@eq:eym-trace-max是@thm:best-subspace的另一种形式。

::: check chk:eym-svd
1. 一个中心化数据矩阵有$n = 10$行，其奇异值为6、3和0。求$S$的特征值以及第一主成分的贡献比例。
2. 一个程序会改变$v_j$的符号。为什么它也必须改变$u_j$的符号？
3. 数据有 $n = 50$ 行和 $p = 10000$ 列。哪个阶的矩阵能对 @prop:eym-gram-trick 进行对角化？
:::
