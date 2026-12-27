---
title: 答案与解法
---

## 自我检测

::: answer chk:pca-data-matrix
1. 平均数是 $(4, 2)$，$X_c$ 的行分别是 $(-2, -2)$、$(0, -1)$、$(2, 3)$。列的和为 $-2 + 0 + 2 = 0$ 和 $-2 - 1 + 3 = 0$。
2. $s_1^2 = (4 + 0 + 4)/2 = 4$ 和 $s_2^2 = (4 + 1 + 9)/2 = 7$。
3. 以毫米为单位的长度是以厘米为单位的长度的10倍，因此方差为$100 \cdot 4 = 400\ \text{mm}^2$。
:::

::: answer chk:pca-covariance
1. $X_c^{\mathsf T}X_c = \begin{bmatrix} 8 & 10 \\ 10 & 14 \end{bmatrix}$，所以$S = \begin{bmatrix} 4 & 5 \\ 5 & 7 \end{bmatrix}$。相关系数是$5/(2\sqrt7) \approx 0.945$。
2. 不对。根据@thm:covariance-psd可知需要$N \ge d + 1 = 4$。
3. 相关性存在于$-1$与$1$之间，因此$|s_{12}| \le s_1s_2 = 2 \cdot 3 = 6$。协方差存在于$-6$与$6$之间，且当点位于一条直线上时，两端情况均会出现。
:::

::: answer chk:pca-principal
1. $\mathbf{w}_1 = (0, 1)$的方差为7，$\mathbf{w}_2 = (1, 0)$的方差为3。前者解释了$7/10 = 70\%$。
2. 沿$(1, 0)$，方差为$s_1^2 = 5$。沿$(3, 4)/5$，方差为$(5 \cdot 9 + 8 \cdot 12 + 5 \cdot 16)/25 = 221/25 = 8.84$。两者都小于9，正如@thm:pca-variance所述。
3. $(5 + 3)/10 = 80\%$.
:::

::: answer chk:pca-svd
1. $N - 1 = 10$，所以方差分别为 $100/10 = 10$、$25/10 = 2.5$ 和 $0$。总方差是 $12.5$。
2. 至多 $\min(N - 1, d) = 2$。
3. $6\,\mathbf{u}_1\mathbf{w}_1^{\mathsf T}$的第4行是$6 \cdot \frac{2}{3\sqrt2} \cdot \frac{1}{\sqrt2}(1, 1) = (2, 2)$，$2\,\mathbf{u}_2\mathbf{w}_2^{\mathsf T}$的第4行是$2 \cdot \frac{1}{\sqrt2} \cdot \frac{1}{\sqrt2}(-1, 1) = (-1, 1)$。和是$(1, 3)$。
:::

::: answer chk:pca-best-subspace
1. 这里$N - 1 = 20$。最佳直线对应之和为$20(2 + 0.5) = 50$，最佳平面为$20 \cdot 0.5 = 10$。
2. $\mathbf{w}_3$上的得分方差为0，均值为0，所以全为0。每个中心化后的点都是$z_{i1}\mathbf{w}_1 + z_{i2}\mathbf{w}_2$，即平面上的一个点，投影不会移动它。
3. 到那条直线的距离是$|y_i - 5|$，所以总和是$9 + 1 + 0 + 9 + 1 = 20$。这是$(N - 1)\,\mathbf{e}_2^{\mathsf T}S\mathbf{e}_2 = 4 \cdot 5$，是最小总和4的五倍。
:::

::: answer chk:pca-iris
1. $1.7\% + 0.5\% = 2.2\%$，或$(0.0782 + 0.0238)/4.573 \approx 2.2\%$。
2. 特征值之和等于迹。每个标准化后的特征变量的方差为1，因此$R$的迹是$1 + 1 + 1 + 1 = 4$。
3. 十二个点的平均值是$\mathbf{0}$，因为完整一圈中$\cos 30k°$和$\sin 30k°$的和都是0。$\sum\cos^2 30k°$与$\sum\sin^2 30k°$的和相等，总和为12，所以各为6。$\sum\cos 30k°\sin 30k° = \frac12\sum\sin 60k°$的和为0。所以$X_c^{\mathsf T}X_c = 6I$和$S = \frac{6}{11}I$。
:::

## 练习题

::: solution exr:pca-covariance-small
1. $\mathbf{m} = (2, 2)$。$X_c$的各行是$(-1, -1)$、$(0, 1)$、$(1, 0)$，所以$X_c^{\mathsf T}X_c = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$和$S = \begin{bmatrix} 1 & 0.5 \\ 0.5 & 1 \end{bmatrix}$。
2. $\mathbf{w}_1 = (1, 1)/\sqrt2$，方差为$1.5$；$\mathbf{w}_2 = (-1, 1)/\sqrt2$，方差为$0.5$。前者解释了$1.5/2 = 75\%$。
3. $\mathbf{z}_1 = X_c\mathbf{w}_1 = (-2, 1, 1)/\sqrt2$和$\mathbf{z}_2 = (0, 1, -1)/\sqrt2$。它们的点积是$(0 + 1 - 1)/2 = 0$。
:::

::: solution exr:pca-centring
1. $\mathbf{m} = (5, 13)$，且$X_c$的行是$(-3, -3)$、$(-1, 1)$、$(1, -1)$、$(3, 3)$。两列的和均为0。
2. 中心化矩阵的对角线元素是$\frac34$，其余位置是$-\frac14$。它与$X$相乘时，第1行是$\frac34(2, 10) - \frac14(4 + 6 + 8, 14 + 12 + 16) = (1.5 - 4.5, 7.5 - 10.5) = (-3, -3)$，其他行同理。作用于$X_c$时，它取列均值；这些列均值都是0，所以结果不变。
3. $X_c$的两列平方长度都是20，所以两个方差都是$20/3$。协方差是$(9 - 1 - 1 + 9)/3 = 16/3$，且$S = \frac13\begin{bmatrix} 20 & 16 \\ 16 & 20 \end{bmatrix}$。
:::

::: solution exr:pca-two-by-two
1. $\mathbf{w}_1 = (0, 1)$的方差为9，$\mathbf{w}_2 = (1, 0)$的方差为4。占比是$9/13 \approx 69\%$。较大的方差排在前，即使它是第二个特征。
2. 特征多项式是 $\lambda^2 - 7\lambda + 6$，根为 6 和 1。则 $\mathbf{w}_1 = (2, 1)/\sqrt5$ 和 $\mathbf{w}_2 = (-1, 2)/\sqrt5$，份额为 $6/7 \approx 86\%$。
3. 每一个单位向量都是特征值为 2 的特征向量。任意一组正交归一向量对都适用，其中第一个向量的份额为 50%。
:::

::: solution exr:pca-correlation
1. $r_{12} = 4/\sqrt{5 \cdot 5} = 0.8$，所以这个矩阵是 $\begin{bmatrix} 1 & 0.8 \\ 0.8 & 1 \end{bmatrix}$。
2. 第一组的中心列是$(-1, 0, 1)$和$(-2, 0, 2)$，以及$r = 4/\sqrt{2 \cdot 8} = 1$。第二组的是$(-1, 0, 1)$和$(1, 0, -1)$，以及$r = -1$。两组都位于一条直线上。
3. 协方差$s_{12}$和标准差$s_1$都变为原来的10倍，因子在$s_{12}/(s_1s_2)$中相互抵消。
:::

::: solution exr:pca-units
1. 新的中心化数据是 $X_cD$，因此新的协方差矩阵是 $DX_c^{\mathsf T}X_cD/(N - 1) = DSD$。其元素 $(j, k)$ 为 $c_jc_ks_{jk}$：特征 $j$ 的方差乘以 $c_j^2$，特征 $j$ 与 $k$ 的协方差乘以 $c_jc_k$。
2. $DSD = \begin{bmatrix} 500 & 40 \\ 40 & 5 \end{bmatrix}$，特征值为$(505 \pm \sqrt{251425})/2$，约为$503.2$和$1.79$。第一个方向约为$(0.997, 0.080)$，与第一轴成$4.6°$角，可解释$99.6\%$的方差。该单位将第一个方向从$45°$几乎转向第一轴。
:::

::: solution exr:pca-read-shares
1. 总数是 $10$，份额分别为 60%、30%、6% 和 4%。
2. 两个方向达到90%，三个方向达到96%，因此需要三个方向才能达到95%。
3. 特征值为 0，对应的特征向量是$\mathbf{w}_4$，表示在$\mathbf{w}_4$上的得分全为 0：每个点都满足$\mathbf{w}_4 \cdot (\mathbf{x}_i - \mathbf{m}) = 0$。数据位于一个$\mathbb{R}^4$中的超平面内，且特征的一种组合是常数。
:::

::: solution exr:pca-plane-cloud
1. $\mathbf{m} = (1, 2, 3)$，且$X_c$的行是$(4, 5, 2)$、$(0, 3, 6)$、$(0, -3, -6)$、$(-4, -5, -2)$。例如，$X_c^{\mathsf T}X_c$的$(1, 2)$项是$20 + 0 + 0 + 20 = 40$。
2. $X_c(2, -2, 1) = (8 - 10 + 2, 0 - 6 + 6, 0 + 6 - 6, -8 + 10 - 2) = \mathbf{0}$。所以$2x - 2y + z$在四个点上的值都相同，均为均值处的值$2 - 4 + 3 = 1$。该平面为$2x - 2y + z = 1$。
3. $X_c^{\mathsf T}X_c(1, 2, 2) = (144, 288, 288)$和$X_c^{\mathsf T}X_c(2, 1, -2) = (72, 36, -72)$，所以特征值是144和36，第三个是0。根据$N - 1 = 3$：$\mathbf{w}_1 = (1, 2, 2)/3$的方差是48，$\mathbf{w}_2 = (2, 1, -2)/3$的方差是12，$\mathbf{w}_3 = (2, -2, 1)/3$的方差是0。得分分别是$\mathbf{z}_1 = (6, 6, -6, -6)$、$\mathbf{z}_2 = (3, -3, 3, -3)$和$\mathbf{z}_3 = \mathbf{0}$。
4. 该软件包的测试`TestPlaneCloud`会执行此操作。程序返回方差为48、12，以及一个与舍入误差数量级相当的第三个数值，且方向在舍入范围内保持一致。
:::

::: solution exr:pca-standardized
1. $r = 6/(10 \cdot 1) = 0.6$，标准化数据的协方差矩阵是$\begin{bmatrix} 1 & 0.6 \\ 0.6 & 1 \end{bmatrix}$。
2. 特征值是$(101 \pm \sqrt{9945})/2$，约为$100.36$和$0.64$。第一个方向约为$(0.998, 0.060)$，几乎仅包含第一个特征，占比为$99.4\%$。标准化后：特征值是$1.6$和$0.4$，第一个方向是$(1, 1)/\sqrt2$，其占比为80%。
3. 对于质量和长度，单位不可比较，原始结果只说明克是比较小的单位；应报告标准化后的结果。对于两个以厘米为单位的长度，原始结果是合理的：第一个特征的变化量是第二个的 10 倍，PCA 也是这样反映的。
:::

::: solution exr:pca-scores-svd
1. $Z = U\Sigma$，所以 $\mathbf{z}_k = \sigma_k\mathbf{u}_k$。$\mathbf{u}_k$ 是正交归一的，因此$\mathbf{z}_k$ 两两正交，且 $\lVert \mathbf{z}_k \rVert = \sigma_k$。各项之和为 $\mathbf{1}^{\mathsf T}X_c\mathbf{w}_k = 0$，因为 $\mathbf{1}^{\mathsf T}X_c = \mathbf{0}^{\mathsf T}$。
2. $\sigma_k^2 = 2\lambda_k$，所以 $\sigma_1 = \sqrt3$ 和 $\sigma_2 = 1$。然后 $\mathbf{u}_1 = \mathbf{z}_1/\sqrt3 = (-2, 1, 1)/\sqrt6$ 和 $\mathbf{u}_2 = \mathbf{z}_2 = (0, 1, -1)/\sqrt2$。
:::

::: solution exr:pca-two-points
1. $\mathbf{m} = (\mathbf{p} + \mathbf{q})/2$，所以$X_c$的行是$\mathbf{a}^{\mathsf T}$和$-\mathbf{a}^{\mathsf T}$，满足$\mathbf{a} = (\mathbf{p} - \mathbf{q})/2$。于是$X_c^{\mathsf T}X_c = 2\mathbf{a}\mathbf{a}^{\mathsf T}$；又因为$N - 1 = 1$，得到$S = 2\mathbf{a}\mathbf{a}^{\mathsf T} = \frac12(\mathbf{p} - \mathbf{q})(\mathbf{p} - \mathbf{q})^{\mathsf T}$。
2. $S$的秩为 1。其正特征值对应的特征向量是$\mathbf{w}_1 = (\mathbf{p} - \mathbf{q})/\lVert \mathbf{p} - \mathbf{q} \rVert$，且$S\mathbf{w}_1 = \frac12\lVert \mathbf{p} - \mathbf{q} \rVert^2\mathbf{w}_1$。方差是$\frac12\lVert \mathbf{p} - \mathbf{q} \rVert^2$。
3. 直线$\mathbf{m} + t\mathbf{w}_1$，即经过$\mathbf{p}$和$\mathbf{q}$的直线。其平方距离之和为0。
:::

::: solution exr:pca-best-line-small
1. $\mathbf{m} = (1.5, 1.5)$，且$X_c$的行是$(-1.5, -1.5)$、$(-0.5, 0.5)$、$(0.5, -0.5)$、$(1.5, 1.5)$。因此$X_c^{\mathsf T}X_c = \begin{bmatrix} 5 & 4 \\ 4 & 5 \end{bmatrix}$，其特征值为9和1，以及$\mathbf{w}_1 = (1, 1)/\sqrt2$。方差分别为3和$\frac13$。最佳直线是$y = x$，根据@eq:pca-best-sum，平方距离之和为$(N - 1)\lambda_2 = 3 \cdot \frac13 = 1$。
2. 斜率是 $4/5 = 0.8$，因此回归线是 $y = 1.5 + 0.8(x - 1.5) = 0.3 + 0.8x$。偏差为 $-0.3$、$0.9$、$-0.9$、$0.3$，平方和为 $1.8$。
3. 到$y = x$的垂直距离为$0, 1, -1, 0$，平方和为2，大于1.8。到回归线的垂距平方和为$1.8/1.64 \approx 1.10$，大于1。
:::

::: solution exr:pca-reconstruct
1. 乘积$z_{i1}\mathbf{w}_1$为$(-3, -3)$、$(-1, -1)$、$(0, 0)$、$(2, 2)$、$(2, 2)$。加入平均数后，新的数据点为$(1, 2)$、$(3, 4)$、$(4, 5)$、$(6, 7)$、$(6, 7)$。
2. 第四点从$(5, 8)$移动到$(6, 7)$，第五点从$(7, 6)$移动到$(6, 7)$，每次移动的距离平方为2。总和是4，即$(N - 1)\lambda_2 = 4 \cdot 1$。
3. 前三个点不动。它们的第二得分是0：它们位于最佳直线$y = x + 1$上。
:::

::: solution exr:pca-covariance-psd
1. 见@thm:covariance-psd：$S^{\mathsf T} = S$，和$\mathbf{w}^{\mathsf T}S\mathbf{w} = \lVert X_c\mathbf{w} \rVert^2/(N - 1) \ge 0$。
2. 半正定矩阵可逆当且仅当它是正定的，因为两者都意味着 0 不是特征值。由定理，这成立当且仅当$X_c$的零空间是$\{\mathbf{0}\}$，也就是$\operatorname{rank} X_c = d$。秩至多为$N - 1$，因为各列都位于分量之和为 0 的子空间中。若$N \le d$，则$\operatorname{rank} X_c \le N - 1 < d$，矩阵$S$是奇异的。
3. 若$S\mathbf{w} = \mathbf{0}$，则$\lVert X_c\mathbf{w} \rVert^2 = (N - 1)\mathbf{w}^{\mathsf T}S\mathbf{w} = 0$，所以$X_c\mathbf{w} = \mathbf{0}$。其元素为$(\mathbf{x}_i - \mathbf{m}) \cdot \mathbf{w}$，因此每个点都在超平面内。反之，若所有这些元素均为0，则$X_c\mathbf{w} = \mathbf{0}$且$S\mathbf{w} = X_c^{\mathsf T}X_c\mathbf{w}/(N - 1) = \mathbf{0}$。
:::

::: solution exr:pca-trace
1. $X_c^{\mathsf T}X_c$的对角元素$j$是$X_c$的第$j$列的平方长度。对$j$求和，得到所有元素的平方和，即$\lVert X_c \rVert_F^2$。由第8章，迹也等于特征值之和。
2. 各行 $Q^{\mathsf T}\mathbf{x}_i$ 的平均值是 $Q^{\mathsf T}\mathbf{m}$，所以中心化数据是 $X_cQ$。它的协方差矩阵是 $Q^{\mathsf T}X_c^{\mathsf T}X_cQ/(N - 1) = Q^{\mathsf T}SQ$。由$\operatorname{tr}(AB) = \operatorname{tr}(BA)$，可得$\operatorname{tr}(Q^{\mathsf T}SQ) = \operatorname{tr}(SQQ^{\mathsf T}) = \operatorname{tr} S$。
:::

::: solution exr:pca-regression-slopes
1. 方向$(1, \mu)$是特征向量：$a + b\mu = \lambda$和$b + c\mu = \lambda\mu$。将第一个方程乘以$\mu$，再减去第二个方程：$a\mu + b\mu^2 - b - c\mu = 0$。第一个方向有$\lambda = \lambda_1 > a$，因为$\lambda_1 \ge \mathbf{e}_1^{\mathsf T}S\mathbf{e}_1 = a$仅当$b = 0$时取等号。所以$\mu = (\lambda_1 - a)/b > 0$，取正值。
2. 设 $f(\mu) = b\mu^2 + (a - c)\mu - b$。则 $f(b/a) = b(b^2 - ac)/a^2 \le 0$ 和 $f(c/b) = (ac - b^2)/b \ge 0$，因为 $b^2 \le ac$ 由柯西-施瓦茨不等式得出。函数 $f$ 的图像是一条开口向上的抛物线，其顶点为 $f(0) = -b < 0$，因此其正根位于 $b/a$ 和 $c/b$ 之间。
3. 兰兰、本和小金的结果三者相等当且仅当$b^2 = ac$，即相关系数为 1，且点位于一条直线上。
:::

::: solution exr:pca-uncorrelated
1. 新特征的协方差矩阵是 $Q^{\mathsf T}SQ$。如果它们不相关，则为对角矩阵 $D$。然后 $SQ = QD$，第 $j$ 列说明 $S\mathbf{q}_j = d_j\mathbf{q}_j$。
2. 若特征值互不相同，则每个特征子空间都是一条直线，因此每个单位特征向量都是 $\pm\mathbf{w}_k$，其中 $k$ 为某个值。$\mathbf{q}_j$ 是 $d$ 个不同的单位特征向量，因此它们就是按某种顺序排列的$\pm\mathbf{w}_k$。
3. @fig:pca-fails的圆上有十二个点，它们的$S = \frac{6}{11}I$。任意一对正交单位坐标轴都会给出不相关的特征，例如$30°$与$120°$处的坐标轴；而程序可能返回$\mathbf{e}_1$与$\mathbf{e}_2$。
:::

::: solution exr:pca-eigenfaces
1. $X_c^{\mathsf T}X_c\mathbf{w} = X_c^{\mathsf T}(X_cX_c^{\mathsf T}\mathbf{u})/\sqrt{\mu} = \mu X_c^{\mathsf T}\mathbf{u}/\sqrt{\mu} = \mu\mathbf{w}$，且$\lVert \mathbf{w} \rVert^2 = \mathbf{u}^{\mathsf T}X_cX_c^{\mathsf T}\mathbf{u}/\mu = 1$。$N \times N$矩阵的$N^2$个元素取代了$d^2$，$N$个特征向量取代了$d$。这就是SVD中的关系$\mathbf{w}_k = X_c^{\mathsf T}\mathbf{u}_k/\sigma_k$。
2. 中心图像接近中心$F$和$G$的组合，因此有两个方差突出，其余的处于噪声水平。前两个方向以图像形式绘制，是圆盘和条形的组合，其张成空间接近这两个图形的张成空间。
3. 将一张人脸图像居中，再用它在$k$个方向上的得分来代替它，得到一个短向量。新图像会被识别为库存得分最接近的那个人；如果该图像远离这些方向张成的空间，那么它不是人脸[@turk1991]。
:::

::: solution exr:pca-history
1. 该椭球是@sec:covariance的协方差椭球$\mathbf{x}^{\mathsf T}S^{-1}\mathbf{x} = 1$，或它的一个倍数，中心在均值处；它的轴分别沿$\mathbf{w}_1$、$\mathbf{w}_2$、$\mathbf{w}_3$。由@thm:best-subspace和$k = 2$，经过均值的最佳平面由$\mathbf{w}_1$和$\mathbf{w}_2$张成，因此它垂直于最短的轴$\mathbf{w}_3$。
2. 由@eq:pca-distance可知，对单位向量$\mathbf{w}$，到由$\mathbf{w}$确定的直线的距离平方之和为$\lVert X_c \rVert_F^2 - \lVert X_c\mathbf{w} \rVert^2$。第一项与$\mathbf{w}$无关，所以最小的距离平方和与最大的方差$\lVert X_c\mathbf{w} \rVert^2/(N - 1)$在相同的$\mathbf{w}$处取得。
3. 相关系数是标准化数据的协方差。当各特征的单位不同，或方差大小不同时，两种做法会给出不同的结果，如虹膜数据的原始结果与标准化结果所示。
:::

## 提示

::: hint exr:pca-covariance-psd
对于第3部分，$\mathbf{w}^{\mathsf T}S\mathbf{w} = 0$推出$X_c\mathbf{w} = \mathbf{0}$，而$X_c\mathbf{w}$的元素就是数$\mathbf{w} \cdot (\mathbf{x}_i - \mathbf{m})$。
:::

::: hint exr:pca-trace
对于第2部分，先中心化：新行的均值为$Q^{\mathsf T}\mathbf{m}$。然后利用$\operatorname{tr}(AB) = \operatorname{tr}(BA)$。
:::

::: hint exr:pca-regression-slopes
将特征向量方程$S(1, \mu) = \lambda(1, \mu)$写成两个方程，并消去$\lambda$。对于第2部分，分别在$b/a$和$c/b$处计算该二次式。
:::

::: hint exr:pca-uncorrelated
特征互不相关，意味着$Q^{\mathsf T}SQ$是对角矩阵。在左边乘以$Q$。
:::

::: hint exr:pca-eigenfaces
在$X_cX_c^{\mathsf T}\mathbf{u} = \mu\mathbf{u}$的左边乘以$X_c^{\mathsf T}$。
:::

::: hint exr:pca-history
通过@eq:pca-distance，把所有点上的量求和，比较“找最近的直线”与“找使方差最大的直线”这两个问题。
:::
