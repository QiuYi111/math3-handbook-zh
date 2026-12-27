---
title: 答案与解法
---

## 自我检测

::: answer chk:sprs-opening
1. $\lVert x \rVert_0 = 2$，以及$\sigma_1(x) = 3$：我们保留条目$-4$。
2. 误差仅取决于元素的大小，而排列不会改变它们。
3. $\frac{6}{2 \sqrt k} \le \frac12$对$\sqrt k \ge 6$成立，所以$36$项足够。
:::

::: answer chk:sprs-approximation
1. 设$f = 1$在$[0, \frac12)$上，且$0$在$[\frac12, 1)$上。常数项的系数是$\frac12$，$\psi_{0,0}$的系数是$\frac12$。其余项的系数都是$0$，因为$f$在它们各自的区间上都是常数。
2. @eq:sprs-fourier-jump的右边是$0$。所以$K \lVert f - f_K \rVert^2 \to 0$，误差比$K^{-1/2}$衰减得更快。
3. 两端之间的跳跃：从$t = 1$处的$3$到$t = 0$处的$0$，高度为$3$。
:::

::: answer chk:sprs-denoising
1. 具有$y$的平均值的常数向量。
2. 由$\lambda$知，趋近于$0$。
3. $\sigma$的估计值变为原来的十倍，因此$\lambda = 18.5$。结果也乘以了$10$。
4. 跳跃在最细层次上产生几个较大的系数。它们的平方进入标准差计算，可能使其变得过大。中位数仅统计有多少个系数较大。
:::

::: answer chk:sprs-dictionary
1. $\mu = 1$，因为$|\langle a, -a \rangle| = 1$，所以 spark 等于$2$。
2. spark 只能保证：非零分量少于$\frac{m+1}{2}$个时，表示唯一。若平面内有三个向量且两两不平行，则 spark 为$3$。若向量$y$与这三个向量都不平行，那么它有三种表示，每种都含有$2$个非零分量。
3. $\frac12(1 + 10) = 5.5$，所以至多$k = 5$。
4. 不对。韦尔奇界是$\sqrt{\frac{90}{10 \cdot 99}} = 0.302$。
:::

::: answer chk:sprs-uncertainty
1. 然后 $\mu = 1$，定理说明 $pq \ge 1$，这对每一个 $y \ne 0$都成立。共享的向量具有 $p = q = 1$。
2. 至少$25$，因为$\mu = \frac1{10}$和$4p \ge 100$。
3. 等式$\sum_j |\beta_j|^2 = \lVert y \rVert^2$出现在@eq:sprs-uncertainty-step的末尾。
:::

::: answer chk:sprs-hardness
1. 有$\frac{N(N-1)}{2}$组两列，因此它们的数量大约增长了$4$倍。
2. $x = (\frac12, \frac12, \frac12, \frac12)$，因为每个元素属于两个三元组。
3. 将$3q$个方程相加。每列中有三个1，因此得到$3 \sum_j x_j = 3q$和$\sum_j x_j = q$。
:::

::: answer chk:sprs-greedy
1. 最大项的数值。残差在每一步中减少一个系数，因此经过$n$步后，我们得到一个包含$n$项的最佳近似。
2. 它是$0$，因为其在$\mathbb{K}^m$上的投影是$y$本身。
3. $\frac12(1 + 20) = 10.5$，所以至多$10$。
:::

::: answer chk:sprs-basis-pursuit
1. 唯一的表示是，$x = A^* y$。
2. 对于所有支持集为$S$且符号与$x$相同的向量，各分量的大小无关紧要。
3. 假设 $A_S h = 0$与 $h \ne 0$，并将 $h$以零扩展。对于小的 $|t|$，项 $x_j + t h_j$与 $j \in S$的符号与 $x_j$相同。因此 $\lVert x + th \rVert_1 = \lVert x \rVert_1 + t \sum_{j \in S} \operatorname{sign}(x_j) h_j$。对于 $t > 0$或对于 $t < 0$，其值至多为 $\lVert x \rVert_1$，且 $A(x + th) = Ax$。所以 $x$并非唯一解。
:::

::: answer chk:sprs-learning
1. 若不满足这个条件，我们就可以将$D$乘以一个数，同时将$X$除以同一个数。此外，贪心选择比较的是$|\langle d_j, r \rangle|$这两个乘积，这仅在列长度相等时才有意义。
2. $D$的列是$\frac{y_i}{\lVert y_i \rVert}$，$X$是对角矩阵，对角线元素为$\lVert y_i \rVert$。误差是$0$。
3. 第一步：贪心法不必找到包含$k$个元素的最佳编码，因此新编码可能比旧编码更差。
:::

::: answer chk:sprs-link-d12
1. 矩阵的行是$(1,0,0)$、$(1,0,0)$、$(1,1,0)$、$(0,1,1)$、$(0,1,1)$、$(0,0,1)$。向量是$\mathbf{1} \in \mathbb{R}^6$，数值是$k = 2$。答案是肯定的，其中$x = (1, 0, 1)$。
2. 数值$k = q$随输入增大而增长。对于固定的$k$，程序可以测试至多$k$列的所有组合，这样的组合最多有$(N+1)^k$种。
3. 最大的乘积是$\frac13$，所以$\mu = \frac13$，且$\frac12(1 + 3) = 2$。这些定理仅适用于$k = 1$。
:::

## 解法

::: solution exr:sprs-two-entries
保留最大值的项：$(5, 0, 0, 3, 0)$。误差是$\sqrt{1 + 4} = \sqrt5 = 2.236$。1-范数是$11$，上界是$\frac{11}{2\sqrt2} = 3.889$。
:::

::: solution exr:sprs-soft
$S_1(c) = (2, 0, -1, 0.2)$。在$u = c$处的值为$\lVert c \rVert_1 = 6.7$。在结果处的值为$\frac12(1 + 0.25 + 1 + 1) + 3.2 = 4.825$。因此它下降了$1.875$。
:::

::: solution exr:sprs-three-vectors
每个乘积都是$\cos 120^\circ = -\frac12$，因此$\mu = \frac12$。这是对$m = 2$、$N = 3$的 Welch 界。没有两个向量是平行的，并且这三个向量相关（它们的和是$0$）。所以 spark 为$3$，并且$1 + \frac1\mu = 3$也取等号。
:::

::: solution exr:sprs-equality
误差是$\sqrt{k a^2} = a \sqrt k$，误差界是$\frac{2ka}{2\sqrt k} = a \sqrt k$。

现在设对某个$x \ne 0$取等号。在@thm:sprs-stechkin的证明中，我们于是有$\alpha = \beta > 0$，并且每个$c_j > 0$（满足$j > k$）都等于$c_1, \dots, c_k$的平均值$\frac\alpha k$。这样的$j$存在，因此$c_k \ge c_{k+1} = \frac\alpha k$，且$c_1, \dots, c_k$中没有一个能大于它们的平均值。所以所有非零元素的大小相同，都是$a$。最后，$\beta = \alpha = ka$在$k$个非零元素之后恰好给出$k$。因此等号仅对这样的$x$和$x = 0$成立。
:::

::: solution exr:sprs-vandermonde
具有互不相同的$t_i, t_j, t_l$的三列构成一个行列式为$(t_j - t_i)(t_l - t_i)(t_l - t_j) \ne 0$的范德蒙德矩阵（@prop:itp-vandermonde-det）。因此任意三列都线性无关，而$\mathbb{R}^3$中的四个向量线性相关。spark 为$4$。对于$(1, t_j, \dots, t_j^{m-1})$的列（$N > m$），同样的论证给出$m + 1$，这是可能的最大值。
:::

::: solution exr:sprs-sum
由$(p - q)^2 \ge 0$得$(p + q)^2 \ge 4pq \ge \frac{4}{\mu^2}$。两边开平方。当且仅当$p = q = \frac1\mu$时，两者同时取等号。若$p + q = \frac2\mu$，则该链式推导给出$p = q$和$pq = \frac1{\mu^2}$。梳状矩阵就是一个例子。
:::

::: solution exr:sprs-two-steps
$y$与各列的乘积为$2, 1, 4$和$\frac13(4 + 1 + 8) = \frac{13}{3}$。最大的是最后一个，因此$x^{(1)} = (0, 0, 0, \frac{13}3)$，并且
$$ r_1 = (2, 1, 4) - \tfrac{13}{9} (2, 1, 2) = \tfrac19 (-8, -4, 10) . $$
$r_1$的最大乘积属于$a_3$。以$a_3$和$a_4$为条件的最小二乘问题有精确解$y = 2 a_3 + 3 a_4$。因此$r_2 = 0$和$x^{(2)} = (0, 0, 2, 3)$。
:::

::: solution exr:sprs-lp
未知数是 $(u, v) \in \mathbb{R}^{2N}$，成本向量是 $(1, \dots, 1)$，矩阵是 $(A \ -A)$，右端项是 $y$。

对于可行解$(u, v)$，向量$x = u - v$满足$Ax = y$和$|x_j| \le u_j + v_j$，因此$\lVert x \rVert_1$不超过代价。反过来，对$Ax = y$令$u_j = \max(x_j, 0)$和$v_j = \max(-x_j, 0)$。这是可行的，代价为$\lVert x \rVert_1$。因此这两个问题的最小值相同。若$(u, v)$是一个解，则$\lVert u - v \rVert_1$不超过最小值，因此$u - v$是基追踪的解。若$x$是基追踪的解，则上面这一对是线性规划的解。

若一个标准形式的线性规划问题有解，则它有一个基本可行解。由@prop:lpsx-bfs-extreme可知，属于其正分量的$(A \ -A)$的列是线性无关的，因此这样的列至多有$m$个，而$x = u - v$中非零项至多有$m$个。
:::

::: solution exr:sprs-risk-limit
由@thm:sprs-oracle的证明，$R(\theta) = \mathbb{E}(w - b_\theta(w))^2$，其中$b_\theta(w)$是把$\theta + w$在$\pm\lambda$处截断得到的。对每个固定的$w$和所有$\theta \ge \lambda - w$，我们有$b_\theta(w) = \lambda$。还有$(w - b_\theta(w))^2 \le (|w| + \lambda)^2$，它有有限的均值。由控制收敛定理，$R(\theta) \to \mathbb{E}(w - \lambda)^2 = 1 + \lambda^2$。因此界@eq:sprs-risk-large不能改进。对$N = 1024$，在$\theta = 8$处的风险在四位小数上已经与极限$14.8629$一致。
:::

::: solution exr:sprs-symmetry
设$P$是一个置换列并改变其中一些列符号的矩阵。则$P P^{\mathsf T} = I$，因此$(DP)(P^{\mathsf T}X) = DX$。$DP$的列的范数为$1$，并且$P^{\mathsf T} X$的列与$X$的列有同样多的非零元素。因此$(DP, P^{\mathsf T} X)$是一个解。这样的矩阵$P$有$2^N N!$个。两个矩阵给出相同的$DP$，仅当$D$的两列相等或互为相反数。对$N = 8$，数目为$256 \cdot 40320 = 10\,321\,920$。
:::

::: solution exr:sprs-welch
设$G = A^* A$。它是埃尔米特矩阵，特征值非负，秩至多为$m$。设$\lambda_1, \dots, \lambda_m \ge 0$为它的特征值，去掉$N - m$个零。迹$G$是数值$\langle a_i, a_i \rangle = 1$之和，因此$\sum_l \lambda_l = N$。迹$G^2$是$\sum_l \lambda_l^2$，同时也是$\sum_{i,j} |\langle a_i, a_j \rangle|^2$。由柯西-施瓦茨不等式，
$$ N^2 = \Big( \sum_{l=1}^{m} \lambda_l \Big)^2 \le m \sum_{l=1}^{m} \lambda_l^2 = m \sum_{i,j} |\langle a_i, a_j \rangle|^2 \le m \big( N + N(N-1) \mu^2 \big) . $$
解出$\mu^2$得$\mu^2 \ge \frac{N^2/m - N}{N(N-1)} = \frac{N - m}{m(N-1)}$。

等号成立当且仅当两步都取等号。第二步取等号当且仅当与$i \ne j$的所有乘积的大小都是$\mu$。第一步取等号当且仅当所有$\lambda_l$相等，因此$\lambda_l = \frac Nm$。矩阵$AA^*$与$G$有相同的非零特征值，大小为$m \times m$。因此这意味着$AA^* = \frac Nm I$。
:::

::: solution exr:sprs-largest-noise
对于$s \ge t > 0$我们有$1 \le \frac st$，所以
$$ \mathbb{P}(w > t) = \frac{1}{\sqrt{2\pi}} \int_t^\infty e^{-s^2/2} \, ds \le \frac{1}{t\sqrt{2\pi}} \int_t^\infty s e^{-s^2/2} \, ds = \frac{1}{t \sqrt{2\pi}} e^{-t^2/2} . $$
取$t = \sqrt{2 \log N}$，我们有$e^{-t^2/2} = \frac1N$。对$2N$个事件$w_i > t$和$-w_i > t$应用并集界（@thm:union-bound），
$$ \mathbb{P}\big( \max_i |w_i| > t \big) \le 2N \cdot \frac{1}{\sqrt{2 \log N} \sqrt{2\pi}} \cdot \frac1N = \frac{1}{\sqrt{\pi \log N}} . $$
:::

::: solution exr:sprs-certificate
设 $Az = y$。由于 $|\langle a_j, \nu \rangle| \le 1$对所有 $j$成立，
$$ \langle \nu, y \rangle = \sum_j z_j \langle a_j, \nu \rangle \le \sum_j |z_j| |\langle a_j, \nu \rangle| \le \lVert z \rVert_1 . $$
对于$z = x$，只有下标$j \in S$有贡献，并且$x_j \langle a_j, \nu \rangle = x_j \operatorname{sign}(x_j) = |x_j|$。因此$\langle \nu, y \rangle = \lVert x \rVert_1$，而$x$是一个解。

设$z$为任一解。则上述所有步骤对$z$均为等式。若$z_j \ne 0$对某个$j \notin S$成立，则最后一步为严格不等式，因为$|\langle a_j, \nu \rangle| < 1$。所以$z$的支撑集在$S$中，且$A_S z_S = y = A_S x_S$。$A_S$的列向量线性无关，因此$z = x$。

例如，取列$a_1 = (1, 0)$、$a_2 = (0, 1)$、$a_3 = (0, -1)$和$x = (1, 1, 0)$。向量$\nu = (1, 1)$与它们的乘积为$1, 1, -1$。对于$y = (1, 1) = a_1 + a_2 = a_1 - a_3$，向量$(1, 1, 0)$和$(1, 0, -1)$都是解，1-范数为$2$。
:::

::: solution exr:sprs-greedy-fails
1. $y = (1, 1, 0)$与列的乘积是$1, 1, \frac43, -\frac13$，因此第一个选择是$a_3$。然后$r_1 = y - \frac49(2, 2, 1) = \frac19(1, 1, -4)$，其乘积为$\frac19, \frac19, 0, \frac{7}{27}$。第二个选择是$a_4$。余量$r_2$与$a_3$和$a_4$正交，因此它是$(-2, 5, -6)$的倍数，第三个选择是$a_2$。三列线性无关，且$y = \frac35 a_2 + \frac65 a_3 + \frac35 a_4$。因此该方法返回$(0, \frac35, \frac65, \frac35)$，包含三个非零项。它未找到$(1, 1, 0, 0)$。
2. 我们需要$\nu_1 = \nu_2 = 1$。然后$\langle a_3, \nu \rangle = \frac13(4 + \nu_3)$和$\langle a_4, \nu \rangle = \frac13(-1 - 2\nu_3)$。对$\nu_3 = -\frac32$，这些是$\frac56$和$\frac23$。因此$\nu = (1, 1, -\frac32)$是一个对偶证书，由@prop:sprs-dual-certificate，基追踪返回$(1, 1, 0, 0)$。1-范数是$2$，而贪心结果的1-范数是$\frac{12}5$。
:::

::: solution exr:sprs-exact-recovery
设 $\rho = \max_{j \notin S} \lVert A_S^+ a_j \rVert_1 < 1$。

1. 设$r \ne 0$是$A_S$张成空间中的一个残差。矩阵$A_S A_S^+$是该空间上的正交投影，因此$r = (A_S A_S^+)^* r = (A_S^+)^* A_S^* r$。由$j \notin S$可得$\langle a_j, r \rangle = \langle A_S^+ a_j, A_S^* r \rangle$，所以
$$ |\langle a_j, r \rangle| \le \lVert A_S^+ a_j \rVert_1 \max_{i \in S} |\langle a_i, r \rangle| \le \rho \max_{i \in S} |\langle a_i, r \rangle| . $$
最大值是正的，因为$r \ne 0$在张成空间中。因此该方法选择一个属于$S$的下标，下一个残差又在张成空间中。所选的下标互不相同。由于$A_S$的列线性无关，$y$在$S$上只有一个表示，并且$x_S$的$|S|$个元素都非零。因此，在$S$的所有下标都被选完之前，残差不会变为$0$；经过$|S|$步后，结果为$x$。
2. 设$Az = Ax$和$z \ne x$。则对某个$j \notin S$有$z_j \ne 0$，因为$A_S$的列线性无关。我们有$x_S = A_S^+ A z = \sum_j z_j A_S^+ a_j$。对$j \in S$，向量$A_S^+ a_j$是1-范数为$1$的单位向量；而对$j \notin S$，1-范数至多为$\rho < 1$。因此$\lVert x \rVert_1 \le \sum_j |z_j| \lVert A_S^+ a_j \rVert_1 < \lVert z \rVert_1$。
3. 设 $k = |S|$ 和 $A_S^* A_S = I + H$。$H$ 的对角线元素为 $0$，其余元素的大小至多为 $\mu$。因此 $\lVert Hc \rVert_1 \le (k-1)\mu \lVert c \rVert_1$，且 $\lVert (I + H) c \rVert_1 \ge (1 - (k-1)\mu) \lVert c \rVert_1$。其中 $(k-1)\mu < 1$，所以 $I + H$ 可逆，$A_S$ 的列向量线性无关。对于 $j \notin S$，$\lVert A_S^* a_j \rVert_1 \le k\mu$，所以
$$ \lVert A_S^+ a_j \rVert_1 = \lVert (I + H)^{-1} A_S^* a_j \rVert_1 \le \frac{k\mu}{1 - (k-1)\mu} . $$
它小于$1$当且仅当$(2k-1)\mu < 1$。
:::

::: solution exr:sprs-donoho-elad
1. 设$Az = Ax$，$h = z - x \ne 0$，并设$S$是一个含$\operatorname{supp} x$的、由$k$个下标组成的集合。由@lem:sprs-null-vector的证明，$|h_i| \le \sum_{j \ne i} |g_{ij}| |h_j|$。我们对$i \in S$求这个等式之和，并交换求和次序。下标$j \in S$得到因子$\sum_{i \in S, i \ne j} |g_{ij}| \le M(k-1)$，下标$j \notin S$得到因子$\sum_{i \in S} |g_{ij}| \le M(k)$。令$s = \sum_{j \in S} |h_j|$和$t = \sum_{j \notin S} |h_j|$。则
$$ s \le M(k-1) s + M(k) t , \quad \text{so} \quad (1 - M(k-1)) s \le M(k) t . $$
由假设$M(k) < 1 - M(k-1)$。若$t = 0$，则$s = 0$和$h = 0$，这是排除在外的。因此$t > 0$和$s < t$。由@eq:sprs-bp-step，$\lVert z \rVert_1 \ge \lVert x \rVert_1 + t - s > \lVert x \rVert_1$。
2. 每个数$|g_{ij}|$至多为$\mu$，因此$M(k) + M(k-1) \le (2k-1)\mu$。对$k < \frac12(1 + \frac1\mu)$，它小于$1$。对$k = \lVert x \rVert_0$用同样的论证，便得到该定理。
3. 这个条件是$M(k) < \frac12$。由于$M(k-1) \le M(k)$，和$M(k) + M(k-1)$小于$1$。
:::

::: solution exr:sprs-compute
测验`TestRecovery`在`examples/C6/sparse/sparse_test.go`中运行实验，并借助`SPARSE_ALL=1`打印所有份额。表格显示了每种方法找到的$50$向量的数量。

| $k$ | 贪心，尺寸$1$至$2$ | 基追踪，尺寸$1$至$2$ | 贪心，递减尺寸 | 基追踪，递减尺寸 |
| --- | --- | --- | --- | --- |
| $9$ | $50$ | $50$ | $50$ | $50$ |
| $12$ | $49$ | $50$ | $50$ | $50$ |
| $15$ | $46$ | $50$ | $50$ | $50$ |
| $17$ | $33$ | $50$ | $50$ | $50$ |
| $18$ | $34$ | $50$ | $50$ | $49$ |
| $19$ | $22$ | $50$ | $50$ | $49$ |
| $20$ | $23$ | $50$ | $50$ | $46$ |
| $21$ | $17$ | $47$ | $50$ | $43$ |
| $22$ | $8$ | $45$ | $50$ | $41$ |
| $23$ | $5$ | $43$ | $50$ | $38$ |
| $24$ | $5$ | $32$ | $50$ | $29$ |
| $25$ | $0$ | $26$ | $50$ | $31$ |
| $26$ | $1$ | $23$ | $50$ | $24$ |
| $28$ | $0$ | $10$ | $50$ | $13$ |
| $30$ | $0$ | $5$ | $50$ | $12$ |

在$1$到$2$之间的尺寸范围内，两种方法都能找到全部不超过$k = 9$的向量。贪心法的比例在$k = 19$处降到一半以下，基追踪法的比例在$k = 26$处降到一半以下。

在尺寸$1, \frac45, (\frac45)^2, \dots$的情况下，次序颠倒了。贪心法能找到全部不超过$k = 30$的向量，而基追踪在$k = 26$处降到一半以下。每一步中最大的分量都很突出，因此贪心选择很容易。基追踪只依赖于$x$的支撑集和符号，不依赖于大小（见@prop:sprs-dual-certificate）。
:::

::: solution exr:sprs-lean
Mathlib 中关于集合上有限和的不等式为 `sq_sum_le_card_mul_sum_sq`。

```lean
import Mathlib

example (n : ℕ) (x : Fin n → ℝ) :
    (∑ i, x i) ^ 2 ≤ n * ∑ i, x i ^ 2 := by
  simpa using sq_sum_le_card_mul_sum_sq (s := Finset.univ) (f := x)
```

该代码使用 Lean 4.36.0 和 Mathlib 进行了检查。

这是取全1向量的柯西-施瓦茨不等式。我们在@eq:sprs-uncertainty-step中用它处理$q$个数$|\beta_j|$，并在韦尔奇界的证明中用它处理$m$个特征值。
:::
