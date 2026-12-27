---
title: 猫映射
---

存在一个具有无穷多个周期点的映射，这些周期点都是双曲的且稠密，该映射仍可能是稳定的。第一个例子是定义在环面上的线性映射，它在每个点处沿一个方向拉伸、沿另一个方向压缩。

## 环面上的线性映射

环面$T^2 = \mathbb{R}^2/\mathbb{Z}^2$就是把单位正方形的对边粘合得到的（@fig:spq-torus）。整数矩阵$A$把$\mathbb{Z}^2$映入自身，所以对$m \in \mathbb{Z}^2$有$Am \in \mathbb{Z}^2$，即$A(x + m) = Ax + Am$。因此$A$诱导了环面上的一个映射。

::: definition def:sst-cat-map (双曲环面自同构)
设$A$是一个$2 \times 2$整数矩阵，满足$\det A = \pm 1$，且其特征值的模都不等于$1$。映射$f_A \colon T^2 \to T^2$，$f_A(x + \mathbb{Z}^2) = Ax + \mathbb{Z}^2$，称为**双曲环面自同构**。**猫映射**就是$f_A$，其中
$$ A = \begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix} , \qquad A^{-1} = \begin{pmatrix} 1 & -1 \\ -1 & 2 \end{pmatrix} . $$ {#eq:sst-cat-matrix}
:::

由于$\det A = \pm 1$，其逆矩阵$A^{-1}$也是整数矩阵，所以$f_A$是环面上的微分同胚，其逆为$f_{A^{-1}}$。它的提升是线性映射$A$，且在每一点的导数都是$A$。对猫映射，迹为$3$，行列式为$1$，所以特征值为
$$ \lambda = \frac{3 + \sqrt5}{2} = 2.618 , \qquad \lambda^{-1} = \frac{3 - \sqrt5}{2} = 0.382 , $$
对应的特征向量为$e_u = (1, s)$和$e_s = (1, -1/s)$，其中$s = (\sqrt5 - 1)/2 = 0.618$。因此每一点都是双曲的：导数把$e_u$扩大为$\lambda$倍，把$e_s$缩小为$\lambda^{-1}$倍。@fig:sst-cat-map展示了$A$如何作用于正方形。

::: figure fig:sst-cat-map {fig=n10-sst-cat-map panels=2 width=1.0}
猫映射。（a）单位正方形（灰色）及其在$A$下的像，即顶点为$(0, 0)$、$(2, 1)$、$(3, 2)$和$(1, 1)$的平行四边形。（b）直线$x = 1$、$x = 2$和$y = 1$把平行四边形分成四块；平移到整数向量后，它们重新铺满正方形。这就是$f_A$在$T^2$上的作用。
:::

## 周期点

$f_A$的周期点就是$A^k x \equiv x$模$\mathbb{Z}^2$的解。

::: lemma lem:sst-lattice-count (按行列式计数)
设$B$为一个$2 \times 2$整数矩阵，满足$\det B \ne 0$。满足$Bx \in \mathbb{Z}^2$的点$x \in T^2$的个数为$|\det B|$。
:::

::: proof
映射$x \mapsto Bx$是从$x \in \mathbb{R}^2$的解集到$\mathbb{Z}^2$的双射，并且把$\mathbb{Z}^2$映到$B\mathbb{Z}^2$。所以$T^2$中的解对应于$B\mathbb{Z}^2$在$\mathbb{Z}^2$中的陪集。把$B$换成$BU$，其中$U$是行列式为$\pm 1$的整数矩阵，既不会改变$B\mathbb{Z}^2 = BU\mathbb{Z}^2$，也不会改变$|\det B|$。列变换“交换两列”“改变一列的符号”和“把一列的整数倍加到另一列上”都属于这种形式。对第一行使用欧几里得算法，可以把$B$化为如下形式
$$ \begin{pmatrix} a & 0 \\ c & d \end{pmatrix} , \qquad a, d > 0 . $$
现在每个$(i, j) \in \mathbb{Z}^2$与唯一一个满足$0 \le i' < a$和$0 \le j' < d$的点$(i', j')$恰好相差$B\mathbb{Z}^2$中的一个元素$k(a, c) + l(0, d)$。先由$0 \le i - ka < a$确定$k$，再由$0 \le j - kc - ld < d$确定$l$。因此共有$ad = |\det B|$个陪集。
:::

::: proposition prop:sst-cat-periodic (猫映射的周期点)
猫映射的周期点是坐标为有理数的$T^2$上的点，因此它们是稠密的。$f_A^k$的不动点个数是
$$ |\det(A^k - I)| = \lambda^k + \lambda^{-k} - 2 , $$ {#eq:sst-cat-count}
这依次是$1, 5, 16, 45, 121$，对应$k = 1, \ldots, 5$。每个周期点都是双曲的。
:::

::: proof
设$x = (a/N, b/N)$，其中$a, b$和$N \ge 1$都是整数。由点$(i/N, j/N)$组成的有限集$G_N$包含于$T^2$；在$f_A$和$f_A^{-1}$的作用下，这个集合映到自身，因此$f_A$是它的一个置换。在双射置换下的有限集，其中每个点都是周期点。反之，若$f_A^k(x) = x$，则存在$m \in \mathbb{Z}^2$，使$(A^k - I)x = m$成立。矩阵$A^k$的特征值$\lambda^k$与$\lambda^{-k}$都不等于$1$，所以$A^k - I$是可逆的整数矩阵；由克拉默法则，$x = (A^k - I)^{-1} m$的坐标为有理数。

利用@lem:sst-lattice-count和$B = A^k - I$，$f_A^k$的不动点个数为$|\det(A^k - I)| = |(\lambda^k - 1)(\lambda^{-k} - 1)| = \lambda^k + \lambda^{-k} - 2$。$A^k$的迹$t_k = \lambda^k + \lambda^{-k}$满足$t_0 = 2$、$t_1 = 3$和$t_{k+1} = 3t_k - t_{k-1}$，因为$\lambda$与$\lambda^{-1}$是$z^2 = 3z - 1$的根。由此得$t_k = 3, 7, 18, 47, 123$。$f_A^k$的导数是$A^k$，它是双曲的。
:::

当$k = 1$时，唯一的不动点是$0$；当$k = 2$时，周期为$2$的四个点构成两个轨道（@exr:sst-cat-period-two）。

由$N \times N$个像素组成的数字图像，经$f_A$作用后被打乱；经过$f_A$所在的环面$G_N$上的周期之后，图像恢复原样：这个周期正是使$A^k \equiv I$模$N$成立的最小$k$。矩阵$A$是$M = \left(\begin{smallmatrix} 1 & 1 \\ 1 & 0 \end{smallmatrix}\right)$的平方，它的幂是
$$ M^k = \begin{pmatrix} F_{k+1} & F_k \\ F_k & F_{k-1} \end{pmatrix} $$
其中斐波那契数满足$F_0 = 0$、$F_1 = 1$、$F_{k+1} = F_k + F_{k-1}$。因此$M^k \equiv I$模$N$恰好当且仅当$F_k \equiv 0$且$F_{k+1} \equiv 1$；$M$模$N$的阶等于斐波那契数列模$N$的周期$\pi(N)$，即皮萨诺周期。当$\pi(N)$为偶数时，$A = M^2$的阶为$\pi(N)/2$，否则为$\pi(N)$。@alg:sst-cat-period跟踪网格上的轨道，@fig:sst-cat-periods画出结果。

::: algorithm alg:sst-cat-period (猫映射在网格上的周期)
1. 输入：$N \ge 1$
2. 对$\{0, \ldots, N - 1\}^2$中每个尚未见过的点$(i, j)$：沿$(i, j) \mapsto (2i + j, \, i + j) \bmod N$迭代直到回到出发点，把它经过的点都标记为已见过，并记下轨道长度$k$
3. 返回所有记录长度的最小公倍数，以及每种长度的轨道个数
:::

```go file=examples/N10/torus/torus.go region=period
seen := make([]bool, n*n)
lengths := map[int]int{}
period := 1
for s := 0; s < n*n; s++ {
    if seen[s] {
        continue
    }
    i, j, k := s/n, s%n, 0
    for {
        seen[i*n+j] = true
        i, j = Cat(i, j, n)
        k++
        if i*n+j == s {
            break
        }
    }
    lengths[k]++
    period = period / gcd(period, k) * k
}
```

程序包`torus`还能计算$A$模$N$的阶和皮萨诺周期，它的测试验证了这三个值在$3 \le N \le 120$时一致。在对$5 \times 5$个点的网格上，不动点$0$单独构成一个轨道，其余$24$个点构成两个长度为$2$的轨道和两个长度为$10$的轨道，所以周期是$10$。一幅$101 \times 101$像素的图像经过$25$步后恢复原样；而一幅$100 \times 100$像素的图像要经过$150$步才恢复原样。

::: figure fig:sst-cat-periods {fig=n10-sst-cat-periods width=0.7}
猫映射在$N \times N$个网格点上的周期，由@alg:sst-cat-period计算得出，对于$N = 2, \ldots, 120$，以虚线$3N$表示。该周期永远不会超过$3N$，仅在$N = 10$和$N = 50$处等于$3N$。它也可以小得多：在$25$处为$N = 101$，在$N = 144$处为$12$。
:::

## 密集的稳定线与不稳定线

经过$0$且方向为$e_u$的直线，在$A$的作用下映射到自身，且$A$将其拉伸了$\lambda$倍。它在环面上的像由那些在$f_A$作用下的逆轨道趋于$0$的点组成，因此位于固定点$0$的不稳定集内。同样，方向为$e_s$的直线的像位于稳定集中。这些直线具有无理斜率，它们在环面上缠绕而不会闭合（@fig:sst-cat-lines）。

::: proposition prop:sst-cat-dense-lines (这些线很密集)
$T^2$中的直线$\{ t e_u : t \ge 0 \}$和$\{ t e_s : t \ge 0 \}$的像在$T^2$中是稠密的。
:::

::: proof
取斜率为$s = (\sqrt5 - 1)/2$的不稳定直线，该斜率是无理数。设$(a, b) \in [0, 1)^2$以及$\varepsilon > 0$。对每个整数$n \ge 0$，这条直线都经过点$(a + n)e_u = (a + n, \, (a + n)s)$，它在$T^2$中表示为$(a, \, as + ns)$。数$ns$模$1$构成$0$在旋转$R_s$下的轨道，而这条轨道在圆周上是稠密的（@thm:orb-irrational-rotation）。因此存在一个$n$，使得$as + ns$模$1$与$b$的距离不超过$\varepsilon$；这时该直线与$(a, b)$的距离也不超过$\varepsilon$。稳定直线的斜率为$-1/s = -(1 + s)$，也是无理数，同样的证明对它也适用。
:::

::: figure fig:sst-cat-lines {fig=n10-sst-cat-lines panels=2 width=1.0}
猫映射的不稳定直线$t e_u$(用突出显示)和稳定直线$t e_s$(用虚线)，都经过$0$，并缠绕在环面上。(a) 取较小的$0 \le t \le 3$时，只有几段；正方形中有些点距离不稳定线超过$0.2$。(b) 取较大的$0 \le t \le 30$时，正方形中每个$20 \times 20$网格点与不稳定线的距离都不超过$0.03$。在(a)中稳定线取$0 \le t \le 1.2$，在(b)中取$0 \le t \le 6$。
:::

$0$的稳定集与不稳定集交于一个稠密的点集（@exr:sst-homoclinic-dense）。除$0$外的每个交点都是$0$的同宿点（第三章意义下的），并且这些交点都是横截的，因为$e_u$和$e_s$彼此不平行。

## 结构稳定性

第二章哈特曼-格罗布曼定理的证明，把一个双曲线性映射$A$（作用在$\mathbb{R}^n$上）与一个扰动$A + F$作比较，其中$F$有界且利普希茨常数很小。$f_A$附近的一个环面映射有一个这样的提升，并且$F$是周期的；同样的压缩方法可以构造出周期的共轭。

::: theorem thm:sst-cat-map (猫映射在结构上是稳定的)
每个双曲环面自同构$f_A$都是结构稳定的。更准确地说，存在一个$\varepsilon > 0$，使得$T^2$上每个满足$d_1(f_A, g) < \varepsilon$的$C^1$微分同胚$g$都与$f_A$共轭；所用的共轭是$T^2$上的同胚$h$，满足$h \circ g = f_A \circ h$。这个共轭$h$有一个形如$I + u$的提升，其中$u$有界且是周期的。
:::

::: proof
用$A$的适配范数来讨论@thm:hgr-adapted-norm，并令$\delta_0$为@lem:hgr-unique的常数。由于$\mathbb{R}^2$上所有范数都等价，存在$\varepsilon > 0$，使得每个满足欧几里得范数下$\sup \lVert D\Phi \rVert < \varepsilon$的映射$\Phi$，其适配范数下的利普希茨常数至多为$\delta_0$。设$g$是一个满足$d_1(f_A, g) < \varepsilon$的微分同胚。它有提升$G = A + \Phi$，其中$\Phi$是周期的，即对一切$m \in \mathbb{Z}^2$都有$\Phi(x + m) = \Phi(x)$。因此$\Phi$有界，并且它的利普希茨常数至多为$\delta_0$。

设$P \subseteq C_b$是$C_b$中所有周期映射组成的闭子空间。对$f = G$和$g = A$应用@lem:hgr-unique，其中扰动$\Phi$和$0$。其算子$T$（记为@eq:hgr-operator）把$P$映入$P$。确实，若$u \in P$，则$\Phi(x) - 0$是周期的；由$G(x + m) = G(x) + Am$可得$G^{-1}(y + m) = G^{-1}(y) + A^{-1}m$，其中$A^{-1}m \in \mathbb{Z}^2$成立。所以$u \circ G$、$u \circ G^{-1}$和$\Phi \circ G^{-1}$都是周期的。收缩$T$的不动点是迭代$T^k(0) \in P$的极限，因此它在$P$中。所以满足$H = I + u$且$u$为周期的解满足$H \circ G = A \circ H$。由于$H(x + m) = H(x) + m$，它诱导出从$T^2$到$h \circ g = f_A \circ h$的连续映射$h$。

同样地，把@lem:hgr-unique与$f = A$和$g = G$复合，得到$K = I + v$，其中$v$是周期的，且满足$K \circ A = G \circ K$。复合$H \circ K = I + v + u \circ K$等于$I$加上一个有界映射，并且$H \circ K \circ A = H \circ G \circ K = A \circ H \circ K$。恒等映射也满足这个方程，所以根据@lem:hgr-unique中的唯一性，当两个扰动都是$0$时，有$H \circ K = I$。同样，$K \circ H \circ G = K \circ A \circ H = G \circ K \circ H$成立；再利用唯一性取两个扰动$\Phi$，得到$K \circ H = I$。因此$h$是$T^2$上的同胚，其逆映射由$K$诱导。
:::

这个共轭接近恒等映射：$\lVert u \rVert_\infty \le \lVert T(0) \rVert_\infty / (1 - \kappa)$，其中$\kappa < 1$是收缩常数，而$T(0)$只由$\Phi$构造，所以当$g \to f_A$时$u \to 0$。

恒等映射附近的共轭是唯一的，因为猫映射会把环面上不同的点随时间向前或向后拉开。

::: definition def:sst-expansive (扩张映射)
紧度量空间$X$上的同胚$f$称为**扩张映射**，如果存在一个$c > 0$，使得对$X$中任意两个点$x \ne y$，都存在$n \in \mathbb{Z}$，满足$d(f^n(x), f^n(y)) > c$。这个数$c$称为$f$的扩张常数。
:::

::: proposition prop:sst-expansive (猫映射是扩张的)
在$T^2$上用距离$d(x, y) = \min_{m \in \mathbb{Z}^2} |\tilde x - \tilde y - m|$，其中$\tilde x$和$\tilde y$是任意提升，$|\cdot|$是欧几里得范数；那么猫映射是扩张的，扩张常数为$c = \frac14$。
:::

::: proof
假设 $d(f_A^n(x), f_A^n(y)) \le \frac14$ 对所有 $n \in \mathbb{Z}$ 成立。对每个 $n$，存在一个向量 $v_n \in \mathbb{R}^2$，满足 $|v_n| \le \frac14$，它表示 $f_A^n(x) - f_A^n(y)$。由于 $Av_n$ 表示 $f_A^{n+1}(x) - f_A^{n+1}(y)$，向量 $Av_n - v_{n+1}$ 属于 $\mathbb{Z}^2$。矩阵 $A$ 是对称的，因此其欧几里得范数为 $\lambda$，且 $|Av_n - v_{n+1}| \le \frac{\lambda}{4} + \frac14 = 0.905 < 1$。范数小于 $1$ 的整数向量只有 $0$，所以 $v_{n+1} = Av_n$ 对所有 $n$ 成立，且 $v_n = A^n v_0$。令 $v_0 = a e_u + b e_s$。则 $A^n v_0 = a \lambda^n e_u + b \lambda^{-n} e_s$ 仅在 $a = 0$ 时对 $n \to \infty$ 有界，并且仅在 $b = 0$ 时对 $n \to -\infty$ 有界。因此 $v_0 = 0$ 且 $x = y$。
:::

现在设 $h_1$ 和 $h_2$ 都满足 $h_i \circ g = f_A \circ h_i$，且对所有 $z$ 有 $d(h_1(z), h_2(z)) \le \frac14$。对每个 $z$ 和每个 $n \in \mathbb{Z}$，有 $f_A^n(h_i(z)) = h_i(g^n(z))$。因此 $h_1(z)$ 和 $h_2(z)$ 的轨道彼此始终相距不超过 $\frac14$，且由 @prop:sst-expansive 可得 $h_1(z) = h_2(z)$。

::: check chk:sst-cat-map
1. 计算猫映射的$f_A(0.3, 0.9)$和$f_A^{-1}(0.3, 0.9)$。
2. 由 $A^3$ 求出 $\det(A^3 - I)$，并对 $k = 3$ 检验 @eq:sst-cat-count。
3. 由 $\left(\begin{smallmatrix} 1 & 1 \\ 0 & 1 \end{smallmatrix}\right)$ 给出的环面映射是否是双曲环面自同构？它的哪些点是周期点？
:::
