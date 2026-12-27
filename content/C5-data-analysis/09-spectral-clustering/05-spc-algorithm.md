---
title: 算法
---

@sec:spc-cuts把归一化割松弛为$L_{\mathrm{sym}}$的$k$个特征向量，并留下一个舍入步骤。Ng、Jordan和Weiss先把每一行缩放到长度为1，再对特征向量的行做k-means来舍入[@ngjordanweiss2002]。本节介绍他们的方法，证明当没有边连接各分组时它能找到这些分组，并在环和数字上运行它。

## 行作为新点

::: definition def:spc-embedding (谱嵌入)
设$W$是度都为正的相似性图，且$L_{\mathrm{sym}}$时$\lambda_k < \lambda_{k + 1}$。设$U$是列正交归一的$n \times k$矩阵，其列是$L_{\mathrm{sym}}$对应于$\lambda_1, \dots, \lambda_k$的特征向量，并设$u_i^{\mathsf T}$是$U$的第$i$行。**谱嵌入**把顶点$i$映射到$t_i = u_i / \lVert u_i \rVert$；当$u_i = 0$时，映射到$t_i = 0$。
:::

::: lean def:spc-embedding
:::

矩阵$U$不唯一。它的列张成$\lambda_1, \dots, \lambda_k$对应特征空间的和，这个和是唯一的，因为$\lambda_k < \lambda_{k + 1}$。其他任何选择都是$U Q$，其中$Q$正交，它把顶点$i$映射到$Q^{\mathsf T} t_i$。正交变换保持所有距离，所以k-means对两者给出相同的聚类。该方法不依赖于求解器碰巧返回哪组特征向量。

**谱聚类**通过对谱嵌入做k-means来对相似性图的顶点聚类。@alg:spc-njw按Ng、Jordan和Weiss的形式给出它。

::: algorithm alg:spc-njw (Ng、Jordan和Weiss的谱聚类)
1. 在数据上构建相似性图$W$（@alg:spc-graph）
2. 将$L_{\mathrm{sym}}$的$U \leftarrow$$k$个最小特征值对应的正交归一特征向量，作为$n \times k$矩阵的列
3. 对$i = 1, \dots, n$：$t_i \leftarrow u_i / \lVert u_i \rVert$
4. 用k-means对$t_1, \dots, t_n$聚类，使用k-means++初始化，并运行多次（@alg:kmc-plusplus，@alg:kmc-lloyd）
5. 返回各点的标签
:::

包`spectral`中的函数`NJW`完成第2到第5行。它从调用者那里接收特征向量；图较小时，则从稠密求解器获取。

```go file=examples/C5/spectral/njw.go region=spc-njw
if U == nil {
    _, U = Smallest(SymLaplacian(g)) // eigenvectors of L_sym, smallest eigenvalue first
}
T := Embed(U, k)                                 // the first k entries of each row, scaled to length 1
lab, _, _ := cluster.KMeans(r, T, k, runs, true) // k-means++ seeding, best of the runs
```

其他版本使用其他的特征向量。施和马利克使用$L_{\mathrm{rw}}$的特征向量，其各行是$D^{-1/2} u_i$，且不将其缩放到长度1 [@shimalik2000]。未归一化的版本使用$L$的特征向量，并放宽比值割。冯·卢克斯堡更倾向归一化版本，因为只有这样，割才按体积平衡，且其松弛在样本增加时收敛 [@vonluxburg2007]。

## 理想情况

::: theorem thm:spc-ideal (理想情况下的谱聚类)
设相似性图有连通分量$A_1, \dots, A_k$，且所有度均为正。设$U$是一个$n \times k$矩阵，其列是标准正交的，并张成$L_{\mathrm{sym}}$的零空间。设$Z$的列是$z_j = D^{1/2} \mathbf{1}_{A_j} / \sqrt{\operatorname{vol} A_j}$。

1. 一个有$k \times k$列的正交矩阵$Q$满足$U = Z Q$。
2. 设$q_j^{\mathsf T}$为$Q$的第$j$行。对于$i \in A_j$，有$u_i = \sqrt{d_i / \operatorname{vol} A_j} \, q_j$和$t_i = q_j$。因此，嵌入将每个连通分量映到一个点，且这$k$个点是标准正交的。
3. 每次在$t_1, \dots, t_n$上用k-means++选初值运行k-means，都会把各个连通分量作为聚类返回。
:::

::: proof
由@thm:spc-laplacians第4部分可知，$L_{\mathrm{sym}}$的零空间维数为$k$，由$D^{1/2} \mathbf{1}_{A_j}$张成。这些向量支撑集互不相交，且$\lVert D^{1/2} \mathbf{1}_{A_j} \rVert^2 = \sum_{i \in A_j} d_i = \operatorname{vol} A_j$，所以$z_j$构成零空间的一组标准正交基。$U$的列是另一组这样的基。因此$U = Z Q$，其中$Q = Z^{\mathsf T} U$；并且$Q^{\mathsf T} Q = U^{\mathsf T} Z Z^{\mathsf T} U = U^{\mathsf T} U = I_k$，因为$Z Z^{\mathsf T}$是到$U$列空间的正交投影。这证明了第1部分。

$Z$的第$i$行只有一个非零元$\sqrt{d_i / \operatorname{vol} A_j}$，位于第$j$列，其中$i \in A_j$。因此$U = Z Q$的第$i$行等于这个数乘以$Q$的第$j$行。正交矩阵的各行标准正交，所以$\lVert u_i \rVert = \sqrt{d_i / \operatorname{vol} A_j} > 0$且$t_i = q_j$。这证明了第2部分。

对于第3部分，嵌入数据含$k$个不同的点$q_1, \dots, q_k$，它们彼此相距$\sqrt 2$。k-means++首先从数据中选一个中心。之后每个中心的选取概率，与它到已选最近中心的距离平方成正比（@alg:kmc-plusplus）。与某个中心重合的点被选中的概率为0，所以每次选到的是新的$q_j$，最终$k$个中心就是$q_1, \dots, q_k$。第一步分配把每个$t_i = q_j$分到距离为0的中心，所以各簇就是各连通分量。均值仍是这些中心，下一步不改变任何标签。目标值为0，是最小值，所以多次运行中最好的一次仍给出各连通分量。
:::

::: lean thm:spc-ideal
:::

缩放到长度1很重要。若不做，同一分量中各点的行都在过$q_j$的射线上，到原点的距离为$\sqrt{d_i / \operatorname{vol} A_j}$。这时小度顶点靠近原点，也就靠近所有分量的射线。当少数边连接各分量时，这样的顶点容易被分错。

@fig:spc-rings回到第7章的环。取$k = 2$时，k-means（运行20次，种子为2）把平面切成两半，调整兰德指数为$-0.0012$（@def:kmc-ari）。@sec:spc-graphs的10近邻图以两个环为连通分量，所以@thm:spc-ideal适用：谱聚类找到两个环。

::: figure fig:spc-rings {fig=c5-spc-rings width=0.95}
第7章的两个模拟环，每环150个点，半径分别为1和3（种子为20261223）。左图：取$k = 2$的k-means把平面切成两半，调整兰德指数为$-0.0012$，分错143个点。右图：在10近邻图上用@alg:spc-njw找到两个环，调整兰德指数为1。
:::

环的高斯图是连通的，因此不是理想情形。取$\sigma = 0.5$时，其特征值为$0$、$0.0013$，然后是$0.0131$，嵌入接近理想情形（@fig:spc-embedding）。@sec:spc-perturbation解释了原因。

::: figure fig:spc-embedding {fig=c5-spc-embedding width=0.95}
高斯图中两个环的$U$各行（左）与嵌入点$t_i$（右），其中$\sigma = 0.5$，颜色表示所属的环。每个环的各行靠近一条射线，到原点的距离随度变化。缩放后，每个环的150个点落在$0.61$度的弧内，两条弧至少相距$89.17$度。谱聚类找到这两个环，调整兰德指数为1。
:::

@sec:spc-graphs的月亮形数据展示了图的作用。每个月牙上取100个模拟点，噪声同为0.08（种子为20261901）。取$k = 2$的k-means，调整兰德指数为0.2564，分错49个点。在取$\sigma = 0.1$的高斯图上做谱聚类，找到两个月牙，指数为1。取$\sigma = 0.15$时分错3个点；在5近邻图上分错21个点，指数为0.6223。能看出什么，取决于所用的图。

## 计算特征向量

C3的稠密特征求解器需要$O(n^3)$次运算。谱聚类的图是稀疏的，而且我们只需少数几个特征向量。兰佐斯方法（@alg:arn-lanczos）只需计算乘积$v \mapsto L_{\mathrm{sym}} v = v - D^{-1/2} W D^{-1/2} v$。对$k$近邻图，这个乘积需要$O(nk)$次运算。$L_{\mathrm{sym}}$的最小特征值在谱的一端，所以瑞利-里茨值先收敛到它们（@thm:arn-kaniel-paige）。

在浮点运算中，随着瑞利-里茨值收敛，兰佐斯向量会失去正交性，并出现已收敛特征值的重复（@thm:arn-paige）。程序包`spectral`中的函数`Lanczos`会把每个新向量与之前所有向量做两次正交化。对$m$步，这需要$O(nm^2)$次运算；当$m$为几百时，这开销很小。每个瑞利-里茨对的残差$\lVert L_{\mathrm{sym}} y - \theta y \rVert$由三对角矩阵算出（@eq:arn-residual）。

在空手道俱乐部图上，从种子为1的标准初始向量出发，$\lambda_2(L_{\mathrm{sym}})$的误差经15步后为$1.1 \cdot 10^{-8}$，经18步后为$1.8 \cdot 10^{-12}$。25步后Krylov子空间不再变化，方法停止。原因是该俱乐部的$L_{\mathrm{sym}}$有25个不同的特征值，其中特征值1的重数为10。

## 数字

@sec:spc-graphs的数字图有1797个顶点。做200步兰佐斯迭代，得到$L_{\mathrm{sym}}$最小的十个特征值，残差低于$10^{-12}$。它们是0、$0.0028$、$0.0061$、$0.0080$、$0.0092$、$0.0121$、$0.0127$、$0.0184$、$0.0208$和$0.0337$，第十一个为$0.0373$（@fig:spc-digits，左）。第十个之后的跳变为$0.0035$，小于它之前的跳变$0.0130$。所以特征值间隙规则不提示分成10组，我们由十个数字取$k = 10$。

::: figure fig:spc-digits {fig=c5-spc-digits width=0.95}
左：1797个数字的10近邻图对应$L_{\mathrm{sym}}$最小的十二个特征值 [@alpaydin1998]，第十个之后没有明显的跳变。其中最大的跳变在第十一个之后，到$0.0548$。右：@alg:spc-njw所得十个聚类（行）中每个数字（列）的计数。调整兰德指数为0.8192，分错202张图像。数字1分成三簇，分别为98、57和27个，并分别与8、9、3混在一起。
:::

谱聚类（k-means运行20次，种子为1）分错1797张图像中的202张，调整兰德指数为0.8192。直接在原始灰度值上用k-means，相同种子和运行次数下分错367张，指数为0.6717。七个聚类几乎是纯数字。数字1最难：其图像在倾斜和粗细上变化大，而且图把其中许多与8、9、3连在一起。

::: check chk:spc-algorithm
1. 为什么同一特征子空间的不同标准正交基给出相同的聚类？
2. 在@thm:spc-ideal中，$U$进行缩放前的行是什么？为何度数较小的顶点靠近原点？
3. 为什么兰佐斯方法比稠密求解器更适合$k$近邻图？
:::
