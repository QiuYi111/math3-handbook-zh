---
title: 一组例子
---

五个各向同性的分布会在后面的章节中再次出现。它们的投影的尾部各不相同，下一节将度量这些尾部。

第一个分布是球面上的均匀分布。设$\sigma$是 N6 在$S^{n-1}$（@def:cvar-surface-measure）上的表面测度。记$\sigma_{n-1} = \sigma / \sigma(S^{n-1})$为球面上的均匀概率测度，记$\theta$为服从该分布的随机点。由@thm:cvar-polar可知，$\sigma_{n-1}$在旋转下不变：对每个正交矩阵$Q$，$Q\theta$与$\theta$同分布。下面的引理用高斯向量给出这一分布。

::: lemma lem:rvd-direction (高斯向量的长度与方向) {lean="none: the surface measure is there, the independence is not"}
标准高斯向量在$\mathbb{R}^n$中的方向$g / \lvert g \rvert$在$S^{n-1}$上均匀分布，且与长度$\lvert g \rvert$无关。
:::

::: proof
设$f : S^{n-1} \to [0, \infty)$和$h : (0, \infty) \to [0, \infty)$为 Borel 函数。事件$g = 0$的概率为$0$。$g$的密度只依赖于$\lvert x \rvert$，因此在极坐标（@thm:cvar-polar）下，积分是一个乘积：
$$ \mathbb{E} \Big[ f\Big( \frac{g}{\lvert g \rvert} \Big) h(\lvert g \rvert) \Big] = \int_{S^{n-1}} f \, d\sigma \cdot \int_0^\infty h(r) \, \frac{r^{n-1} e^{-r^2/2}}{(2\pi)^{n/2}} \, dr = \int_{S^{n-1}} f \, d\sigma_{n-1} \cdot \int_0^\infty h(r) \, p_n(r) \, dr , $$
其中$p_n$是@eq:rvd-length-density的密度。取$h = 1$，就得到$g / \lvert g \rvert$的分布；乘积的形式给出独立性。
:::

::: proposition prop:rvd-gallery (各向同性的分布) {lean="none: a list of examples"}
$\mathbb{R}^n$中下列随机向量是各向同性的：

1. $\sqrt n \, \theta$，其中$\theta$在$S^{n-1}$上均匀分布；
2. 立方体$\{-1, 1\}^n$中的一个随机点，各坐标是相互独立的随机符号；
3. 标准高斯向量 $g$；
4. $\sqrt n \, e_J$，其中$e_1, \ldots, e_n$是正交归一基，且$J$在$\{1, \ldots, n\}$上均匀分布；
5. $\sqrt{N/A} \, u_J$，其中$u_1, \ldots, u_N \in \mathbb{R}^n$满足$\sum_{i=1}^N u_i u_i^{\mathsf T} = A I_n$，且在$A > 0$下，$J$在$\{1, \ldots, N\}$上是均匀的。
:::

::: proof
(1) 改变一个坐标的符号与交换两个坐标都是正交映射，所以它们保持$\theta$的分布。前者给出：对$i \ne j$，$\mathbb{E}[\theta_i \theta_j] = -\mathbb{E}[\theta_i \theta_j] = 0$。后者给出$\mathbb{E}[\theta_i^2] = \mathbb{E}[\theta_j^2]$，而这$n$个数的和是$\mathbb{E} \lvert \theta \rvert^2 = 1$。所以每个都等于$\frac1n$。

(2)、(3) 坐标相互独立，均值为$0$，方差为$1$。

(5) $\mathbb{E}[u_J u_J^{\mathsf T}] = \frac1N \sum u_i u_i^{\mathsf T} = \frac AN I_n$.

(4) 这就是 (5) 中取$N = n$和$A = 1$的情形，因为$\sum e_i e_i^{\mathsf T} = I_n$。
:::

@fig:rvd-gallery展示了平面上的这五个分布。在$n$维时，立方体有$2^n$个点，而基只有$n$个。

::: figure fig:rvd-gallery {fig=p8-rvd-gallery width=1.0 panels=5}
平面上的五个各向同性定律。每个虚线圆的半径为$\sqrt2$。（a）半径为$\sqrt2$的圆。（b）符号立方体。（c）一个高斯样本，包含密度的两条等值线。（d）基底乘以$\sqrt2$。（e）三个夹角为$120$度的向量。
:::

若（5）中的$N > n$且无$u_i$为$0$，则$u_i$不相互正交。但将恒等式$\sum u_i u_i^{\mathsf T} = A I_n$应用于$x$，得
$$ \sum_{i=1}^N \langle x, u_i \rangle \, u_i = A x , \qquad \sum_{i=1}^N \langle x, u_i \rangle^2 = A \lvert x \rvert^2 , $$ {#eq:rvd-frame}
所以与各$u_i$的乘积决定了$x$，就像基中的坐标一样。在信号处理中，这样的族称为紧框架。存在$N > n$时，有些误差会相互抵消，而且常常能恢复丢失的一个乘积（@exr:rvd-frame）。

::: example ex:rvd-triangle (一个等边三角形)
设$u_k = (\cos \frac{2\pi k}{3}, \sin \frac{2\pi k}{3})$，其中$k = 0, 1, 2$，它们是@fig:rvd-frame中的单位向量。则
$$ \sum_{k=0}^{2} u_k u_k^{\mathsf T} = \begin{pmatrix} 1 + \frac14 + \frac14 & 0 \\ 0 & 0 + \frac34 + \frac34 \end{pmatrix} = \frac32 \, I_2 . $$
这里 $N = 3$ 和 $A = \frac32$，所以 $\sqrt2 \, u_J$ 是各向同性的。一般情况下，迹给出 $n A = \sum \lvert u_i \rvert^2$。
:::

::: figure fig:rvd-frame {fig=p8-rvd-frame width=0.9 panels=2}
(a) 三个夹角相等的单位向量。(b) 由三个乘积得到的向量$x = (1.2, 0.9)$：箭头$\frac23 \langle x, u_k \rangle u_k$首尾相接，终点落在$x$。
:::

::: check chk:rvd-gallery
1. 五个分布中，哪一个在每个维数下都有相互独立的坐标？
2. 平面中的四个向量$\pm e_1, \pm e_2$是否满足 (5) 中的恒等式？取哪个$A$？
3. 当$n = 1$时，$\theta$的分布是什么？
:::
