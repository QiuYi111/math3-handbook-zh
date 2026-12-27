---
title: 练习
---

::: exercise exr:mk-steady-two {level=1}
求这些随机矩阵的特征值和稳态。从每个起点出发，哪些链会收敛到稳态？

1. $\begin{bmatrix} 0.8 & 0.3 \\ 0.2 & 0.7 \end{bmatrix}$
2. $\begin{bmatrix} 0.5 & 0.25 \\ 0.5 & 0.75 \end{bmatrix}$
3. $\begin{bmatrix} 1 & 0.4 \\ 0 & 0.6 \end{bmatrix}$
:::

::: exercise exr:mk-weather-days {level=1}
在天气链@ex:mk-weather中，今天是雨天。先直接用$P$，再用公式$P^k\mathbf{x} = \mathbf{q} + 0.4^k(\mathbf{x} - \mathbf{q})$，求明天和后天晴、多云、雨的概率。
:::

::: exercise exr:dyn-solve-two {level=1}
用矩阵的特征向量求解每个方程组，并在$t = 0$和方程中验证答案。

1. $\mathbf{x}' = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}\mathbf{x}$, $\mathbf{x}(0) = (2, 0)$
2. $\mathbf{x}' = \begin{bmatrix} -4 & 2 \\ 1 & -3 \end{bmatrix}\mathbf{x}$, $\mathbf{x}(0) = (0, 3)$
:::

::: exercise exr:lap-star {level=1}
星图里，顶点 1 分别连接顶点 2、3、4，没有别的边。让每条边都从顶点 1 指向外。写出关联矩阵$B$和拉普拉斯矩阵$L$，验证$L = B^{\mathsf T}B$，并求$N(L)$。证明$(0, 1, -1, 0)$和$(3, -1, -1, -1)$是$L$的特征向量，并求出全部四个特征值。
:::

::: exercise exr:dyn-exp-compute {level=1}
计算每个矩阵的$e^{tA}$。

1. $\begin{bmatrix} 2 & 0 \\ 0 & -1 \end{bmatrix}$
2. $\begin{bmatrix} 0 & 2 \\ 0 & 0 \end{bmatrix}$
3. $\begin{bmatrix} 0 & -3 \\ 3 & 0 \end{bmatrix}$
4. $\begin{bmatrix} 3 & 1 \\ 0 & 3 \end{bmatrix}$
:::

::: exercise exr:mk-population {level=2}
三家电话公司分享一个市场。每年，1 号或 2 号公司留住 80% 的客户，3 号公司留住 50%。1 号公司流失的客户中，各有 10% 转向另外两家。2 号公司流失的客户中，各有 10% 转向另外两家。3 号公司流失的客户中，10% 转向 1 号公司，40% 转向 2 号公司。写出随机矩阵，求三家公司的长期份额，并解释为什么这些份额与今天的份额无关。
:::

::: exercise exr:lap-path-cycle {level=2}
1. 写出路径$1 - 2 - 3 - 4$的拉普拉斯矩阵。证明$(1, -1, -1, 1)$是特征值 2 的特征向量。已知$2 - \sqrt2$也是一个特征值，求出全部四个特征值。
2. 写出循环图$1 - 2 - 3 - 4 - 1$的拉普拉斯矩阵，求其特征值和一组特征向量构成的基。
3. 哪一个图的代数连通性更大？用文字解释答案。
:::

::: exercise exr:dyn-classify {level=2}
根据迹和行列式，判断相图$\mathbf{x}' = A\mathbf{x}$是什么类型，以及它是否稳定。

1. $\begin{bmatrix} 1 & 2 \\ 3 & 0 \end{bmatrix}$
2. $\begin{bmatrix} -1 & 3 \\ -3 & -1 \end{bmatrix}$
3. $\begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$
4. $\begin{bmatrix} 0 & -2 \\ 1 & 0 \end{bmatrix}$
5. $\begin{bmatrix} -3 & 1 \\ -1 & -1 \end{bmatrix}$
:::

::: exercise exr:mk-pagerank-three {level=2}
一个网络有三页。第 1 页链接到第 2 页，第 2 页链接到第 1 页和第 3 页，第 3 页链接到第 1 页。

1. 写出链接矩阵$M$，并求其稳态。
2. 取阻尼因子$\alpha = \tfrac12$，PageRank 满足$\mathbf{r} = \alpha M\mathbf{r} + \frac{1 - \alpha}{3}\mathbf{1}$。精确求解这个方程组。
3. 哪一页因阻尼而受益，原因是什么？
:::

::: exercise exr:dyn-second-order {level=2}
把$y'' - y' - 2y = 0$写成系统$\mathbf{x}' = A\mathbf{x}$，其中$\mathbf{x} = (y, y')$。求$A$的特征值，以及满足$y(0) = 1$和$y'(0) = 0$的解。这个系统的相图是什么类型？
:::

::: exercise exr:dyn-euler-step {level=2}
该系统$\mathbf{x}' = A\mathbf{x}$有$A = \begin{bmatrix} -1 & 0 \\ 0 & -100 \end{bmatrix}$。

1. 证明该系统是稳定的。
2. 对于哪些步长$h > 0$，欧拉法是稳定的？
3. 取$h = 0.03$，从$\mathbf{x}_0 = (1, 1)$出发会怎样？与精确样本$e^{khA}\mathbf{x}_0$作比较。
:::

::: exercise exr:mk-stochastic-proof {level=3 lean=true}
利用转置，给出@thm:stochastic-eigenvalue的第二种证明。证明$P^{\mathsf T}\mathbf{1} = \mathbf{1}$。然后令$P^{\mathsf T}\mathbf{w} = \lambda\mathbf{w}$，其中$\mathbf{w} \ne \mathbf{0}$，取$i$中使$|w_i|$最大的一个，比较第$i$项两边的大小。为什么$P$和$P^{\mathsf T}$有相同的特征值？
:::

::: exercise exr:lap-cycle-fourier {level=3}
设$L$是环的拉普拉斯矩阵，顶点为$0, 1, \dots, n - 1$，边为$\{j, j + 1\}$，下标按模$n$计算，其中$n \ge 3$。对$k = 0, 1, \dots, n - 1$，令$\theta = 2\pi k/n$，并令$\mathbf{c}_k$和$\mathbf{s}_k$的元素分别为$\cos j\theta$和$\sin j\theta$。

1. 证明 $L\mathbf{c}_k = (2 - 2\cos\theta)\mathbf{c}_k$ 和 $L\mathbf{s}_k = (2 - 2\cos\theta)\mathbf{s}_k$。
2. 列出$n = 5$和$n = 6$时$L$的特征值及其重数。
3. 证明代数连通性$2 - 2\cos(2\pi/n)$随$n$增大而趋于 0。这说明长环有什么特点？

元素为$\omega^{jk}$的复向量（$\omega = \cos(2\pi/n) + i\sin(2\pi/n)$）是离散傅里叶向量，其中$\mathbf{c}_k$和$\mathbf{s}_k$分别是它的实部和虚部。
:::

::: exercise exr:dyn-exp-sum {level=3 lean=true}
设 $A = \begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}$ 和 $B = \begin{bmatrix} 0 & 0 \\ 1 & 0 \end{bmatrix}$。

1. 计算 $e^A$、$e^B$ 和 $e^Ae^B$。
2. 证明$(A + B)^2 = I$，并利用$\cosh 1 = (e + e^{-1})/2$和$\sinh 1 = (e - e^{-1})/2$的级数计算$e^{A+B}$。
3. 由此得出$e^{A+B} \ne e^Ae^B$。然后证明：当$AB = BA$时，对一切$t$，都有$e^{t(A+B)} = e^{tA}e^{tB}$。
:::

::: exercise exr:mk-mixing {level=3 compute=true}
用函数`Iterate`，来自`examples/A1/markov/markov.go`，容差取$10^{-10}$。

1. 数一数@ex:mk-city中的链从$(1, 0)$出发走了多少步，以及天气链从$(0, 0, 1)$出发走了多少步。
2. 用第二个特征值预测步数：相邻两步的差按$|\lambda_2|^k$衰减。
3. 从$(1, 0)$出发运行正规链$\begin{bmatrix} 0.5 & 1 \\ 0.5 & 0 \end{bmatrix}$，并根据其特征值解释步数。
:::

::: exercise exr:lap-matrix-tree {level=4 source=kirchhoff1847}
连通图的[生成树]{.idx}是它的一组边，共$n - 1$条，能连接全部$n$个顶点。基尔霍夫的[矩阵树定理]{.idx}说，生成树的棵数等于矩阵$L_0$的行列式，这个矩阵是从$L$中删去第$i$行和第$i$列得到的，其中$i$可任选。

1. 检验定理对三角形、4 个顶点的环和图@ex:lap-square中的带对角线的正方形成立：列出它们的生成树。
2. 证明它。从$B$中删除第$i$列，得到$B_0$，因此$L_0 = B_0^{\mathsf T}B_0$成立。使用Cauchy-Binet公式$\det(B_0^{\mathsf T}B_0) = \sum_S (\det B_S)^2$，其中$S$遍历$B_0$的$n - 1$行的集合，证明当$S$的边构成生成树时，$\det B_S = \pm 1$等于1，否则为0。
3. 证明：有$n$个顶点的完全图有$n^{n-2}$棵生成树，这就是凯莱公式。
:::

::: exercise exr:mk-random-surfer {level=4 source=brin1998 compute=true}
在由@fig:pagerank-web给出的网页上，模拟@sec:pagerank中的随机浏览者。每步以概率$\alpha = 0.85$沿当前页面的随机链接前进，否则随机跳到另一页。

1. 统计$10^6$步内每个页面被访问的次数，并把各页所占比例与用@alg:pagerank算出的 PageRank 比较。误差如何随步数变化？
2. 取$\alpha = 0.99$重做一次，并结合@fig:pagerank-convergence解释你看到的现象。
3. Brin 和 Page 把 PageRank 描述为随机浏览者访问某页面的概率 [@brin1998, 2.1.2 节]。解释为什么在很长的行走中，访问次数的比例会趋近于$G$的稳态。
:::

## 讨论

- 不用公式，向朋友解释为什么@ex:mk-weather中长期的天气与今天的天气无关。再从你自己的生活里找一个可以用马尔可夫链建模的过程，说出它的状态和步骤。
- PageRank 根据链接到某页面的页面来给页面排名。与同伴讨论：有人怎样用假页面来提高一个页面的排名？阻尼因子怎样限制这种影响？
- 图几乎被切成两半时，拉普拉斯矩阵的第二个最小特征值很小。讨论日常生活中哪些图，比如道路、朋友关系或输电线，会有很小的$\lambda_2$，以及这为什么重要。
- 小项目：把两个竞争物种在平衡点附近的行为写成模型$\mathbf{x}' = A\mathbf{x}$。为$A$选取数值，用本章的程序画出它的相图，并判断平衡点是否稳定。
