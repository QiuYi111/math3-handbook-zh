---
title: 噪声与一般集合
---

精确恢复需要一个宽度很小的锥。现在，我们只知道$x$位于有界集合$T$中，而且测量可能有误差。我们首先问：随机子空间截$T$得到的截面有多大。

对于一个$m \times n$矩阵$A$，如果$T$中的两个点位于$\ker A$的同一个平移中，它们的测量值就相同。这个数
$$ \Delta_A(T) = \max \{ \lvert p - q \rvert : p, q \in T, \ A(p - q) = 0 \} $$ {#eq:aps-section-diameter}
是当$y$取遍所有值时，截面$T \cap (y + \ker A)$的最大直径。

::: theorem thm:aps-section (随机截面的直径) {lean="none: rests on thm:gcp-escape"}
设$T \subset \mathbb{R}^n$为紧致非空集，设$A$为一个$m \times n$矩阵，其$N(0, 1)$个元素相互独立，$m \ge 1$。则
$$ \mathbb{E} \Delta_A(T) \le \frac{C w(T)}{\sqrt m} , $$ {#eq:aps-section}
而$C = 9$就足够了。
:::

::: proof
*最大值是一个随机变量。* 设$A_k \to A$，并设$p_k, q_k \in T$满足$A_k(p_k - q_k) = 0$和$\lvert p_k - q_k \rvert \ge \rho$。某个子列收敛到点$p, q \in T$，且$A(p - q) = 0$、$\lvert p - q \rvert \ge \rho$成立。因此最大值存在，而且对每个$\rho > 0$，满足$\Delta_A(T) \ge \rho$的矩阵集合是闭集。

*长差的方向。* 设$w = w(T)$。若$w = 0$，则由@prop:gcp-width的第4部分，$T$是一个点，且两边都是$0$。设$w > 0$、$\rho = 4w/a_m$，并且
$$ V = \Big\{ \frac{h}{\lvert h \rvert} : h \in T - T, \ \lvert h \rvert \ge \rho \Big\} . $$ {#eq:aps-long-directions}
这是单位球面的一个闭子集。若$h$如$V$中所述，则$h/\lvert h \rvert$等于$\frac{\rho}{\lvert h \rvert} \cdot \frac h\rho$乘以$(0, 1]$中的某个因子。由于$0 \in T - T$，它是$\frac1\rho (T - T)$的凸包中的一个点。所以由@prop:gcp-width，若$V$非空，则
$$ w(V) \le \frac{w(T - T)}\rho = \frac{2w}\rho = \frac{a_m}2 . $$

*逃离。* 由@thm:gcp-escape，$\ker A \cap V = \emptyset$以至少$1 - e^{-a_m^2/8}$的概率成立。这样，不存在满足$\lvert h \rvert \ge \rho$的$h \in T - T$能使$Ah = 0$成立，所以$\Delta_A(T) \le \rho$。否则，我们用$T$的直径$\Delta(T)$。由@prop:gcp-width的第4部分，$\Delta_A(T) \le \Delta(T) \le \sqrt{2\pi} \, w$。所以
$$ \mathbb{E} \Delta_A(T) \le \frac{4w}{a_m} + \sqrt{2\pi} \, w \, e^{-a_m^2/8} \le \frac{7.05 \, w}{a_m} , $$
因为对$u > 0$有$e^{-u} \le (2eu)^{-1/2}$。最后，$a_m \ge \sqrt{2m/\pi}$，因为$\lvert g \rvert \ge \frac1{\sqrt m} \sum_{i \le m} \lvert g_i \rvert$。
:::

对于$m \le n$，核几乎必然是一个维数为$n - m$的随机子空间，而且所有方向的可能性相同。集合$T$不必是凸的或对称的。这个界是关于均值的。单个子空间可能在$T$中截出最长的线段，如@fig:aps-section所示，但当$w(T)$远小于$\Delta(T) \sqrt m$时，这很少发生。

::: figure fig:aps-section {fig=p8-aps-section width=0.85 panels=2}
(a) 一个细长的凸集及其在两个方向上的最长弦。(b) 当$\theta$从$0$到$\pi$时，方向$(\cos\theta, \sin\theta)$上的最长弦长度随$\theta$变化的情况。虚线是均匀方向的平均值，为$1.47$；最大值是直径$3.35$。
:::

::: example ex:aps-l1-ball ($\ell^1$球的截面)
球$\lVert x \rVert_1 \le 1$的直径为$2$，且由@prop:gcp-width-table，其宽度至多为$\sqrt{2 \log(2n)}$。因此，一个余维为$m$的随机子空间截出的最大截面，其平均直径至多为$9 \sqrt{2 \log(2n)/m}$。当$m = n/2$时，这是$\sqrt{\log(n)/n}$的量级。该球包含一个半径为$1/\sqrt n$的欧氏球，所以一半的维数就已去掉所有长方向，只剩一个对数因子。
:::

因此，由$b = Ax$可以确定点$x \in T$，其误差的平均值至多为$C w(T)/\sqrt m$。任何满足$Az = b$的点$z \in T$都是一个估计。若$b$有误差，会多出一项。

::: corollary cor:aps-noise (带噪声的恢复) {lean="none: rests on thm:gcp-escape"}
设$T$和$A$如@thm:aps-section和$\eta \ge 0$所述。矩阵$A$以至少$1 - e^{-m/13}$的概率具有如下性质：对所有满足$\lvert Ax - b \rvert \le \eta \sqrt m$和$\lvert Az - b \rvert \le \eta \sqrt m$的$x, z \in T$和$b \in \mathbb{R}^m$，
$$ \lvert x - z \rvert \le C \Big( \frac{w(T)}{\sqrt m} + \eta \Big) , $$ {#eq:aps-noise}
而$C = 6$就足够了。
:::

证明是@exr:aps-noise。这里，$x$是真实向量，$b - Ax$是噪声；关于噪声，我们只知道每次测量的误差大小$\eta$。噪声可能依赖于$A$。估计$z$是$T$中与数据在噪声范围内一致的任意一点；例如，若$T$是凸的，它可以是某个凸规划的解。

::: example ex:aps-nearly-sparse (几乎稀疏的向量)
设$T$为满足$\lvert x \rvert \le 1$和$\lVert x \rVert_1 \le \sqrt s$的$x$组成的集合。它包含长度至多为$1$的$s$-稀疏向量，也包含没有零坐标的向量。其宽度至多为$\sqrt{2 s \log(2n)}$。所以，数量级为$s \log(2n)/\eta^2$的$m$次测量，在噪声水平为$\eta$时，得到的误差量级为$\eta$。我们可以取满足$\lvert z \rvert \le 1$和$\lvert Az - b \rvert \le \eta\sqrt m$且$\lVert z \rVert_1$最小的点作为$z$。由于$x$也满足这些条件，所以$\lVert z \rVert_1 \le \lVert x \rVert_1$，并且$z \in T$。这个规划中不出现$s$。
:::

::: check chk:aps-noise
1. 当$m > n$时，@thm:aps-section说了什么？什么结论成立？
2. 设$T$为$\mathbb{R}^n$的单位球。比较@eq:aps-section和$m \le n/2$时的真实情况。
3. 为什么@cor:aps-noise无法对$\eta = 0$进行精确恢复？
:::
