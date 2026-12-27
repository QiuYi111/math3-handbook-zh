---
title: 随机奇异值分解与最近邻
---

随机投影出现在 C3 的随机奇异值分解中，也出现在最近邻的快速搜索中。本节的最后有一个关于鞅的链接小节。

## 作为随机投影的范围查找器

在本节中，与 C3 一样，$A$是一个$m \times n$矩阵，$k$是目标秩，$p$是过采样参数。@alg:svdc-randomized的第 1 行和第 2 行抽取一个$n \times \ell$矩阵$\Omega$，其元素是相互独立的标准正态随机数，其中$\ell = k + p$，并取$A \Omega$的列的一个标准正交基$Q$。$A\Omega$的第$i$行是$a_i^{\mathsf T} \Omega = (\Omega^{\mathsf T} a_i)^{\mathsf T}$，其中$a_i^{\mathsf T}$是$A$的第$i$行。所以$A \Omega$的各行，就是把$A$的各行做高斯随机投影到$\mathbb{R}^\ell$后的结果，只是少了因子$1/\sqrt{\ell}$。

为什么投影后的数据保留了$A$的主要部分？设$A = U \Sigma V^{\mathsf T}$是奇异值分解，并用$V_1$存放前$k$个右奇异向量，用$V_2$存放其余的右奇异向量。那么
$$ A \Omega = U_1 \Sigma_1 \Omega_1 + U_2 \Sigma_2 \Omega_2 , \qquad \Omega_1 = V_1^{\mathsf T} \Omega , \quad \Omega_2 = V_2^{\mathsf T} \Omega . $$
$k \times \ell$矩阵$\Omega_1$是高斯矩阵，正如@sec:jll-subspace中的$GU$那样。第一项张成前$k$个左奇异向量，而当$\Omega_1$的最小奇异值不小的时候，第二项对它的扰动很小。根据 Gordon 定理，它的期望至少为$\sqrt{\ell} - \sqrt{k}$，当$p > 0$时为正。N. Halko、P. Martinsson 和 J. Tropp 把它转化为@prop:svdc-randomized中的界@eq:svdc-hmt[@halko2011]。

@fig:jll-randomized用$k = 10$在中心化位图（一个$1797 \times 1024$矩阵）上检验这个界。秩为 10 时的最小误差为$343.4$，由@thm:eym-mirsky-approximation给出。

::: figure fig:jll-randomized {fig=c5-jll-randomized width=1}
兰兰对中心化位图运行 C3 中的随机范围查找器，取$k = 10$，$p$从 0 到 20，用 20 个高斯矩阵$\Omega$（种子为 15）。每个点是误差$\lVert A - QQ^{\mathsf T} A \rVert_F$除以最小误差 343.4 的比值，实线是 20 个比值的均值。虚线是@prop:svdc-randomized中的界$(1 + k/(p - 1))^{1/2}$。
:::

在$p = 10$处，平均比值为 1.109，上限为 1.453。20 次抽取的点都接近它们的均值。

## 最近邻

第五章中的最近邻分类法把一个点与所有存储的点进行比较。随机投影使每次比较的代价从$d$降到$k$，而且找到的邻居接近最近的邻居。设$x_j$是离$x_i$最近的点，设$x_{j'}$是投影空间中离$f(x_i)$最近的点。那么
$$ (1 - \varepsilon) \lVert x_i - x_{j'} \rVert^2 \le \lVert f(x_i) - f(x_{j'}) \rVert^2 \le \lVert f(x_i) - f(x_j) \rVert^2 \le (1 + \varepsilon) \lVert x_i - x_j \rVert^2 . $$
所以$\lVert x_i - x_{j'} \rVert^2 \le \frac{1 + \varepsilon}{1 - \varepsilon} \lVert x_i - x_j \rVert^2$。这又是@thm:jll-sketch的那条推导链。P. Indyk 和 R. Motwani 正是基于这个思想建立了他们的近似最近邻搜索 [@indyk1998]。

这个界针对的是距离，而不是排名。@alg:jll-knn-recall衡量的是：投影后在 10 个最近邻中，有多少个属于真正的 10 个最近邻；距离并列时按真实平方距离排序。

::: algorithm alg:jll-knn-recall (最近邻的召回率)
1. 对于$i = 1, \dots, n$：令$\tau_i \leftarrow$为在$j \ne i$取遍所有值时$\lVert x_i - x_j \rVert^2$的第 10 小的值
2. 把各点投影到$z_1, \dots, z_n$
3. $h \leftarrow 0$
4. 对于$i = 1, \dots, n$：
5. | $N_i \leftarrow$使$\lVert z_i - z_j \rVert^2$最小的 10 个下标$j \ne i$
6. | $h \leftarrow h +$满足$\lVert x_i - x_j \rVert^2 \le \tau_i$的$j \in N_i$的个数
7. 返回召回率$h / (10 n)$
:::

函数`Recall`位于`examples/C5/sketch/pairs.go`中，它按以下步骤执行。@fig:jll-neighbours给出了位图上的召回率。

::: figure fig:jll-neighbours {fig=c5-jll-neighbours width=1}
位图的 10 个最近邻的召回率随$k$的变化。实线用的是前$k$个主方向上的得分，虚线用的是@fig:jll-distortion的高斯矩阵的前$k$行对应的得分。
:::

高斯映射恢复了$k = 40$、160 和 400 处邻居的比例，分别为 0.504、0.732 和 0.827；主成分得分则恢复了 0.859、0.941 和 0.988。即使在$k = 400$处，失真也只有 0.347，而这往往大于 10 个最近邻的距离之间的相对差距。

## 链接：步长有界的鞅 {#sec:jll-link-p3 link=P3}

本章的每一个尾部界都依赖于独立性。P3 概率论证明了一个项之间不需要独立的界。本卷后面的各节不依赖本节内容。

设$M_0, M_1, \dots, M_n$是鞅：在给定$M_0, \dots, M_{i-1}$时，每一步$D_i = M_i - M_{i-1}$的条件期望为 0。设$\lvert D_i \rvert \le c_i$。Azuma 和 Hoeffding 不等式指出
$$ P(\lvert M_n - M_0 \rvert \ge s) \le 2 \exp\Big( -\frac{s^2}{2 \sum_i c_i^2} \Big) . $$
证明就是对@thm:jll-subgaussian-sum的证明，一次推进一步。给定过去的信息，Hoeffding 引理用$e^{c_i^2 t^2/2}$来界定$D_i$的条件矩母函数，而条件期望取代了乘积法则。

::: check chk:jll-randomized
1. 为什么$A\Omega$的各行是$A$各行的随机投影？
2. 在最近邻的界中，哪一步用到了$x_{j'}$是投影空间中的最近点？
3. 为什么@alg:jll-knn-recall按真实的平方距离而不是按下标来统计邻居？
:::
