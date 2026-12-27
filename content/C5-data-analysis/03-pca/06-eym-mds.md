---
title: 经典多维尺度分析
---

有时数据不是点，而是距离：城市之间的旅行时间，或人们对不同颜色两两之间差异程度的报告。这时任务是把 $n$ 个点 $y_1, \dots, y_n$ 放到 $\mathbb{R}^k$ 中，使它们之间的距离与给定值相符。本卷第 1 章已指出，点的平方距离决定了中心化点的格拉姆矩阵。本节把这一看法发展成一种方法，并证明它是最优的。

设$D$为一个对称$n \times n$矩阵，其对角线元素为零，且元素为$d_{ij} \ge 0$，我们将其理解为平方差异。若存在点$y_1, \dots, y_n$位于某个$\mathbb{R}^k$中，使得对所有$i, j$都有$d_{ij} = \lVert y_i - y_j \rVert^2$，则$D$是一个欧几里得距离矩阵。设$J = I - \frac1n \mathbf{1} \mathbf{1}^{\mathsf T}$为中心化矩阵，因此$J \mathbf{1} = 0$成立，而$J y$是$y$减去其均值。

## 双重中心化

::: definition def:eym-double-centring (双重中心化)
对称的 $n \times n$ 矩阵 $D$ 的**双重中心化**，指的是下面的矩阵 $B = -\frac12 J D J$。
:::

::: lean def:eym-double-centring
:::

设$r_i = \frac1n \sum_l d_{il}$为$D$的行均值，$m = \frac{1}{n^2} \sum_{i, l} d_{il}$为其均值。展开$J D J$得
$$ b_{ij} = -\tfrac12 \bigl( d_{ij} - r_i - r_j + m \bigr) . $$ {#eq:eym-double-centre}
所以双重中心化消去了行均值与列均值，再加上总均值。由于 $B \mathbf{1} = -\frac12 J D J \mathbf{1} = 0$，$B$ 的每一行、每一列之和都为 0。于是 $B$ 总有特征值 0，对应的特征向量是 $\mathbf{1}$。

::: theorem thm:eym-torgerson (托尔格森与施罗恩伯格)
设$D$为一个对称$n \times n$矩阵，其对角线元素为零，且$B = -\frac12 J D J$。则$D$是欧几里得距离矩阵当且仅当$B$是半正定的。在此情况下，使得在$\mathbb{R}^k$中存在点的最小$k$为$\operatorname{rank} B$。这些点是$Y = Q_r \Lambda_r^{1/2}$的行，其中$B = Q \Lambda Q^{\mathsf T}$按特征值从大到小排列，且$r = \operatorname{rank} B$。
:::

::: proof
设$y_i^{\mathsf T}$是$n \times k$矩阵$Y$的各行，并令$d_{ij} = \lVert y_i - y_j \rVert^2$、$c_i = \lVert y_i \rVert^2$。则$d_{ij} = c_i + c_j - 2 y_i^{\mathsf T} y_j$，所以$D = c \mathbf{1}^{\mathsf T} + \mathbf{1} c^{\mathsf T} - 2 Y Y^{\mathsf T}$。因为$J \mathbf{1} = 0$，可得$J D J = -2 J Y Y^{\mathsf T} J$，且$B = (JY)(JY)^{\mathsf T}$是半正定的。它的秩不超过$k$，所以$k \ge \operatorname{rank} B$。

反之，设$B$为半正定，且$Y = Q_r \Lambda_r^{1/2}$。则$Y Y^{\mathsf T} = Q_r \Lambda_r Q_r^{\mathsf T} = B$，所以$y_i^{\mathsf T} y_j = b_{ij}$。由@eq:eym-double-centre结合$d_{ii} = d_{jj} = 0$，
$$ \lVert y_i - y_j \rVert^2 = b_{ii} + b_{jj} - 2 b_{ij} = -\tfrac12 \bigl( (-2 r_i + m) + (-2 r_j + m) - 2 (d_{ij} - r_i - r_j + m) \bigr) = d_{ij} . $$
$Y$的每一行是位于$\mathbb{R}^r$中的点，其平方距离为$D$。
:::

::: lean thm:eym-torgerson
:::

W. 托格森于1952年提出了该方法[@torgerson1952]。这一准则出现得更早：I. 舍恩伯格于1935年证明了它[@schoenberg1935]，而G. 杨和A. 豪斯霍尔德于1938年用$B$表述了它[@younghouseholder1938]。该定理给出的检验容易实施：计算$B$的特征值，检查是否有负特征值。

## 最佳嵌入

当$D$不是欧几里得距离矩阵时，或者当我们想要较少的维数时，我们保留最大的特征值。

::: definition def:eym-classical-mds (经典多维尺度分析)
设$D$为一个对称$n \times n$矩阵，其对角线元素为零，且满足$B = -\frac12 J D J = Q \Lambda Q^{\mathsf T}$，具有$\lambda_1 \ge \dots \ge \lambda_n$和$\lambda_k > 0$。**经典多维缩放**在$k$维中将对象$i$置于第$i$行的
$$ Y_k = Q_k \Lambda_k^{1/2} \in \mathbb{R}^{n \times k} . $$ {#eq:eym-mds}
:::

::: lean def:eym-classical-mds
:::

该方法也称为经典缩放或经典MDS。其最优性是矩阵$B$的@thm:eym-mirsky-approximation的一个特例。

::: theorem thm:eym-mds-optimal (经典缩放是最佳的) {lean="none: Mathlib has no Eckart-Young theorem for the best approximation of low rank in the Frobenius norm, on which classical scaling rests"}
在@def:eym-classical-mds的设定下，在所有秩不超过$k$的对称半正定$n \times n$矩阵$G$中，矩阵$G = Y_k Y_k^{\mathsf T}$使$\lVert B - G \rVert_F$最小，并且
$$ \min_G \lVert B - G \rVert_F^2 = \sum_{j > k} \lambda_j^2 . $$ {#eq:eym-mds-optimal}
若$D$成立，则数据矩阵$X$各行的平方距离满足$B = X_c X_c^{\mathsf T}$，且$Y_k$给出主坐标$U_k \Sigma_k = X_c V_k$。若$\sigma_1 > \dots > \sigma_k > \sigma_{k+1}$成立，则二者在列的符号上一致。
:::

::: proof
将$B = B_+ - B_-$分解为$B_+ = \sum_{\lambda_j > 0} \lambda_j q_j q_j^{\mathsf T}$与$B_- = \sum_{\lambda_j < 0} (-\lambda_j) q_j q_j^{\mathsf T}$之差。二者都是半正定的，且$\operatorname{tr}(B_+ B_-) = 0$。对于秩不超过$k$的半正定矩阵$G$，
$$ \lVert B - G \rVert_F^2 = \lVert B_+ - G \rVert_F^2 + \lVert B_- \rVert_F^2 + 2 \operatorname{tr}(G B_-) \ge \lVert B_+ - G \rVert_F^2 + \lVert B_- \rVert_F^2 , $$
由于 $\operatorname{tr}(G B_-) = \operatorname{tr}(B_-^{1/2} G B_-^{1/2}) \ge 0$。矩阵 $B_+$的奇异值是其正特征值。由 Frobenius 范数中的 @thm:eym-mirsky-approximation可知，$\lVert B_+ - G \rVert_F^2 \ge \sum_{j > k, \, \lambda_j > 0} \lambda_j^2$。由于 $\lambda_k > 0$，所有负的 $\lambda_j$都有 $j > k$，因此两个界限相加得到 $\sum_{j > k} \lambda_j^2$。对于 $G = Y_k Y_k^{\mathsf T} = Q_k \Lambda_k Q_k^{\mathsf T}$，有 $B - G = \sum_{j > k} \lambda_j q_j q_j^{\mathsf T}$，它达到了该界限。

如果$D$来自$X$的各行，那么@thm:eym-torgerson的证明的第一部分给出$B = (JX)(JX)^{\mathsf T} = X_c X_c^{\mathsf T} = U \Sigma^2 U^{\mathsf T}$。所以$\lambda_j = \sigma_j^2$。如果$\sigma_1 > \dots > \sigma_k > \sigma_{k+1}$，则每个满足$j \le k$的特征值$\lambda_j$都是单重的，因此$q_j = \pm u_j$。于是$Y_k = U_k \Sigma_k$在上述符号意义下成立，即等于$X_c V_k$，后者由@eq:eym-scores给出。
:::

因此，主成分分析与经典缩放是同一方法的两个侧面。主成分分析从$p \times p$矩阵$X_c^{\mathsf T} X_c$出发，经典缩放则从$n \times n$矩阵$X_c X_c^{\mathsf T}$出发，如@prop:eym-gram-trick所示。J. 高厄于1966年建立了这一联系，并把结果称为主坐标[@gower1966]。

## 算法

::: algorithm alg:eym-mds (经典缩放)
1. 对每个$i$计算$r_i \leftarrow \frac1n \sum_l d_{il}$，再计算$m \leftarrow \frac1n \sum_i r_i$
2. 对所有$i, j$计算$b_{ij} \leftarrow -\frac12 (d_{ij} - r_i - r_j + m)$
3. 用循环雅可比方法（@alg:jacobi-eigen）计算$B = Q \Lambda Q^{\mathsf T}$
4. 将特征值按从大到小的顺序排列，并同时排列对应的特征向量
5. 若$\lambda_k \le 0$，则停止并报错
6. 返回$\lambda_j$和$Y_k$，其第$j$列是$\sqrt{\lambda_j} \, q_j$
:::

第1行和第2行耗费$O(n^2)$次运算，雅可比方法的每一轮扫描耗费$O(n^3)$次运算。包`pca`中的函数`MDS`调用包`examples/C1/eigen`中的函数`JacobiEig`。

```go file=examples/C5/pca/pca.go region=eym-mds
B := DoubleCentre(D)
l, V, _ := eigen.JacobiEig(B, 1e-15)
idx := make([]int, len(l))
for i := range idx {
    idx[i] = i
}
sort.Slice(idx, func(a, b int) bool { return l[idx[a]] > l[idx[b]] })
lam = make([]float64, len(l))
for i, j := range idx {
    lam[i] = l[j]
}
if k > 0 && lam[k-1] <= 0 {
    return lam, nil, ErrNegative
}
Y = make([][]float64, len(B))
for i := range Y {
    Y[i] = make([]float64, k)
    for j := 0; j < k; j++ {
        Y[i][j] = math.Sqrt(lam[j]) * V[i][idx[j]]
    }
}
```

检验`TestMDSRecovers`由平方距离还原$\mathbb{R}^3$中的12个随机点。它求出$\lambda_4 = 0$到$10^{-10} \lambda_1$以内，并且新点与原点的距离误差在$10^{-10}$以内。

## 二十个城市

文件`cities.csv`列出了六大洲的20个大城市及其纬度和经度，数据取自 GeoNames [@geonames]。在半径为6371 km的球面上，我们计算大圆距离，即球面上最短路径的长度，再将其平方得到$D$。$D$是欧几里得距离矩阵吗？

不是。矩阵$B$有10个正特征值、9个负特征值，以及对应于$\mathbf{1}$的零特征值。由@thm:eym-torgerson可知，任何$\mathbb{R}^k$中的点都不可能有这些距离。两个最大的特征值占所有正特征值之和的75.07%，三个最大的占95.42%。测试`TestCities`检查特征值的符号和75.07%这一比例。

@fig:eym-cities绘制了构形$Y_2$。各大洲出现在各自的位置，但地图会变形。平面无法容纳球面，所以该方法会压缩某些点对，并拉伸另一些点对。伦敦与拉各斯在地球上相距5020 km，在地图上仅相距668 km。悉尼与奥克兰相距2156 km，在地图上却相距3575 km。在右图中，大多数点对位于恒等线附近，被压缩的点对则远低于这条线。

::: figure fig:eym-cities {fig=c5-eym-cities width=0.95}
由半径为6371 km的球面上的平方大圆距离对这20座城市作经典缩放。左图：平面中的构形$Y_2$，并标注城市名称。右图：平面中的190个距离对大圆距离作图，并画出恒等线。伦敦与拉各斯相距5020 km，在地图上相距668 km。悉尼与奥克兰相距2156 km，在地图上相距3575 km。
:::

弦距离，即穿过地球内部的直线距离，表现不同。它们是$\mathbb{R}^3$中点的距离。因此$B$的秩为3，在3维中作经典缩放可将距离还原到$10^{-9}$ km以内。

::: check chk:eym-mds
1. 求$D = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$的双中心化$B$，以及经典缩放在1维中给出的两个点。
2. 为什么$B$总是有特征值 0？
3. 设$D$包含$\mathbb{R}^5$中100个点的平方距离。$B$的秩最大可能是多少？
:::
