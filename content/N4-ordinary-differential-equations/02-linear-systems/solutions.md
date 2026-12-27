---
title: 答案与解法
---

## 自我检测

::: answer chk:lsys-systems
1. 令$x_1 = y$，$x_2 = y'$：则$x_1' = x_2$，$x_2' = x_1 - tx_2 + \sin t$。该系统是线性的，矩阵为$\begin{bmatrix} 0 & 1 \\ 1 & -t \end{bmatrix}$，强迫项为$(0, \sin t)$。矩阵依赖$t$，因此系数不是常数。
2. 这个方程是 $y''' = 2y'' - y$，所以 $a_2 = -2$，$a_1 = 0$，$a_0 = 1$ 和 $C = \begin{bmatrix} 0 & 1 & 0 \\ 0 & 0 & 1 \\ -1 & 0 & 2 \end{bmatrix}$。
3. 如果对所有$t$都有$u = x_1 + x_2 = 0$，两个质量就彼此反向运动，也就是$x_2(0) = -x_1(0)$且$x_2'(0) = -x_1'(0)$。
:::

::: answer chk:lsys-exponential
1. 这里 $A^2 = 0$，所以 $e^{tA} = I + tA = \begin{bmatrix} 1 & t \\ 0 & 1 \end{bmatrix}$。它的导数是 $\begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix} = A$，且 $Ae^{tA} = A + tA^2 = A$。
2. 由@eq:lsys-group和@eq:lsys-exp-bound可得$\lVert \mathbf{x}_0 \rVert = \lVert e^{-tA}e^{tA}\mathbf{x}_0 \rVert \le e^{|t|\lVert A \rVert}\lVert e^{tA}\mathbf{x}_0 \rVert$。因此，满足$\mathbf{x}_0 \ne \mathbf{0}$的解永远不会等于$\mathbf{0}$。这也可以由唯一性推出，因为$\mathbf{0}$是一个解。
3. $\det e^{tA} = e^{t \operatorname{tr} A} = 1$.
:::

::: answer chk:lsys-computing
1. 这里 $\tau = 0$ 和 $q = -1$，所以 $w = 1$，$c = \cos t$，$s = \sin t$，和 $e^{tA} = (\cos t)I + (\sin t)A = \begin{bmatrix} \cos t & \sin t \\ -\sin t & \cos t \end{bmatrix}$。
2. $P_1 = A - \lambda_1 I = 0$当且仅当$A = \lambda_1 I$。此时，所有满足$k \ge 1$的$P_k$都是$0$，并且该公式给出$e^{tA} = r_1(t)I = e^{\lambda_1 t}I$。
3. 若尔当标准形是一个大小为$3$的块，其中$\lambda = -1$，因此由@eq:lsys-jordan-exp，矩阵的各元素是$e^{-t}$、$te^{-t}$和$t^2e^{-t}$的组合。
:::

::: answer chk:lsys-planar
1. 第一个矩阵有$T = 5$和$D = -2 < 0$：它是一个鞍点。第二个矩阵有$T = -2$和$D = 5 > T^2/4 = 1$：它是一个稳定焦点，特征值为$-1 \pm 2i$；因为$a_{21} = -2 < 0$，它顺时针旋转。
2. 矩阵$\begin{bmatrix} 0 & 1 \\ -1 & -c \end{bmatrix}$的$T = -c$和$D = 1$。当$c = 0$时它是中心，当$0 < c < 2$时是稳定焦点，当$c = 2$时是退化节点，当$c > 2$时是稳定节点。
3. 沿特征值$2$的特征线，也就是不稳定方向。
:::

::: answer chk:lsys-forced
1. 由$A = -1$、$b = 1$、$t_0 = 0$和$x_0 = 0$可得：$x(t) = \int_0^t e^{-(t - s)} \, ds = 1 - e^{-t}$。这是第一章线性方程公式给出的解。
2. 平衡点为$-A^{-1}\mathbf{b}$，由@eq:lsys-step。
3. 如果$i\omega$是特征值，则$i\omega I - A$不可逆，对某些$\mathbf{c}$，关于$\mathbf{p}$的方程无解。例如：$y'' + y = \cos t$，这是一个由$A = \begin{bmatrix} 0 & 1 \\ -1 & 0 \end{bmatrix}$和$\omega = 1$描述的系统。由@ex:lsys-undetermined，它的解是$\frac12 t\sin t$加上周期函数，但其中没有一个是周期函数。
:::

::: answer chk:lsys-order-n
1. $\lambda^3 = 1$的根是$1$和$-\frac12 \pm \frac{\sqrt 3}{2}i$，所以一组基是$e^t$、$e^{-t/2}\cos\frac{\sqrt 3}{2}t$和$e^{-t/2}\sin\frac{\sqrt 3}{2}t$。
2. 数$1$是$(x - 1)^2$的二重根，因此$y = t^2(a + bt)e^t$。接着$D^2(at^2 + bt^3) = 2a + 6bt = t$得$y = \frac16 t^3 e^t$。
3. 这里$\omega_0 = 2$，由@prop:lsys-resonance，当且仅当$0 < c < 2\sqrt 2$时出现峰值。
:::

::: answer chk:lsys-laplace
1. 根据平移法则，$\dfrac{s + 1}{(s + 1)^2 + 4}$。
2. $sY + Y = 1/s$，所以 $Y = \dfrac{1}{s(s + 1)} = \dfrac1s - \dfrac{1}{s + 1}$ 和 $y = 1 - e^{-t}$。
3. $H(s) = \dfrac{1}{s^2 + 4}$，而$h(t) = \frac12 \sin 2t$。
:::

## 练习题

::: solution exr:lsys-third-order
由$\mathbf{x} = (y, y', y'')$、$C = \begin{bmatrix} 0 & 1 & 0 \\ 0 & 0 & 1 \\ -1 & 0 & 0 \end{bmatrix}$，特征多项式为$\lambda^3 + 1$。特征值为$-1$和$\frac12 \pm \frac{\sqrt 3}{2}i$。由@thm:lsys-order-n-basis可得一个实基底，为$e^{-t}$、$e^{t/2}\cos\frac{\sqrt 3}{2}t$和$e^{t/2}\sin\frac{\sqrt 3}{2}t$。
:::

::: solution exr:lsys-exp-simple
对于对角矩阵，$e^{tA} = \operatorname{diag}(e^{2t}, e^{-t}, 1)$和$\mathbf{x}(t) = (e^{2t}, e^{-t}, 1)$。

对于第二个矩阵$N$，$N^2$在角落$(1, 3)$处有一个$1$，并且$N^3 = 0$。所以
$$ e^{tN} = I + tN + \frac{t^2}{2}N^2 = \begin{bmatrix} 1 & t & t^2/2 \\ 0 & 1 & t \\ 0 & 0 & 1 \end{bmatrix}, \qquad \mathbf{x}(t) = \Big(1 + t + \frac{t^2}{2}, \ 1 + t, \ 1\Big) . $$
:::

::: solution exr:lsys-classify-five
1. $T = 4$，$D = 3 < T^2/4 = 4$：一个不稳定节点，其特征值为$1$和$3$。它不稳定。
2. $T = 0$，$D = 9$：一个中心，特征值$\pm 3i$，逆时针方向，因为$a_{21} = 3 > 0$。它稳定，但解并不趋近于$\mathbf{0}$：它们在椭圆上运行。
3. $T = -2$，$D = 2 > 1$：一个稳定的焦点，特征值$-1 \pm i$，逆时针方向，因为$a_{21} = 1$。所有解趋近于$\mathbf{0}$。
4. $T = 2$，$D = -3$：一个鞍点，特征值为$3$和$-1$。它不稳定。
5. $T = -4$，$D = 4 = T^2/4$：双重特征值$-2$，以及$A \ne -2I$，因此是一个稳定的退化节点。所有解趋近于$\mathbf{0}$。
:::

::: solution exr:lsys-order-n-solve
$\lambda^2 - 3\lambda + 2$的根是$1$和$2$，所以$y = c_1 e^t + c_2 e^{2t}$。条件$c_1 + c_2 = 1$和$c_1 + 2c_2 = 0$给出$y = 2e^t - e^{2t}$。

$\lambda^2 + 4$的根是$\pm 2i$，所以$y = c_1 \cos 2t + c_2 \sin 2t$。然后$c_1 = 0$和$2c_2 = 2$，并$y = \sin 2t$。
:::

::: solution exr:lsys-putzer-compute
这里 $P_0 = I$、$P_1 = A - I = \begin{bmatrix} 0 & 1 & 0 \\ 0 & 0 & 0 \\ 0 & 0 & 1 \end{bmatrix}$ 和 $P_2 = (A - I)P_1 = \begin{bmatrix} 0 & 0 & 0 \\ 0 & 0 & 0 \\ 0 & 0 & 1 \end{bmatrix}$。函数是 $r_1 = e^t$；$r_2' = r_2 + e^t$与 $r_2(0) = 0$，所以 $r_2 = te^t$；以及 $r_3' = 2r_3 + te^t$与 $r_3(0) = 0$。尝试 $r_3 = (a + bt)e^t + ce^{2t}$：$te^t$和 $e^t$的系数给出 $b = 2b + 1$和 $a + b = 2a$，所以 $a = b = -1$，而 $r_3(0) = 0$给出 $c = 1$。因此 $r_3 = e^{2t} - (1 + t)e^t$，并
$$ e^{tA} = e^t I + te^t P_1 + \big(e^{2t} - (1 + t)e^t\big)P_2 = \begin{bmatrix} e^t & te^t & 0 \\ 0 & e^t & 0 \\ 0 & 0 & e^{2t} \end{bmatrix} . $$
矩阵是块对角矩阵，包含乔丹块$\begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$和块$[2]$，其指数分别为$e^t\begin{bmatrix} 1 & t \\ 0 & 1 \end{bmatrix}$和$e^{2t}$，结果一致。
:::

::: solution exr:lsys-real-form
$T = 2$ 和 $D = -3 + 8 = 5$，所以 $\lambda = 1 \pm \sqrt{1 - 5} = 1 \pm 2i$。对于 $\lambda = 1 + 2i$，矩阵 $A - \lambda I$的第一行是 $(2 - 2i, -2)$，因此 $\mathbf{v} = (1, 1 - i)$，其中包含 $\mathbf{u} = (1, 1)$ 和 $\mathbf{w} = (0, -1)$。验证：$A\mathbf{u} = (1, 3) = \mathbf{u} - 2\mathbf{w}$ 和 $A\mathbf{w} = (2, 1) = 2\mathbf{u} + \mathbf{w}$，正如 @prop:lsys-real-pair 所说，结合 $a = 1$，$b = 2$。利用 $P = \begin{bmatrix} 1 & 0 \\ 1 & -1 \end{bmatrix} = P^{-1}$，$c = \cos 2t$ 和 $s = \sin 2t$，
$$ e^{tA} = Pe^{tM}P^{-1} = e^t\begin{bmatrix} c + s & -s \\ 2s & c - s \end{bmatrix} . $$
@alg:lsys-expm2给出$\tau = 1$、$q = -4$、$w = 2$和$e^{tA} = e^t\big(cI + \frac{s}{2}(A - I)\big)$，并伴有$A - I = \begin{bmatrix} 2 & -2 \\ 4 & -2 \end{bmatrix}$：相同的矩阵。
:::

::: solution exr:lsys-steady
由@ex:lsys-forced-spring，取$\omega_0 = 1$和$c = 1$，稳态为$a(\omega)\cos(\omega t - \varphi(\omega))$，其中
$$ a(\omega) = \frac{1}{\sqrt{(1 - \omega^2)^2 + \omega^2}}, \qquad \varphi(\omega) = \arg(1 - \omega^2 + i\omega) \in (0, \pi) . $$
由@prop:lsys-resonance，由于$c^2 = 1 < 2$，振幅在$\omega_r = 1/\sqrt 2 \approx 0.707$处最大，此时$a = 1/\sqrt{3/4} = 2/\sqrt 3 \approx 1.155$。在$\omega = 1$时，$1 - \omega^2 + i\omega = i$，因此$\varphi = \pi/2$，$a = 1$，稳态为$\cos(t - \pi/2) = \sin t$：它比外力滞后一个四分之一周期。
:::

::: solution exr:lsys-laplace-tsin
设 $|f(t)| \le Me^{\alpha t}$ 和 $s > \alpha$。对于 $|h| < (s - \alpha)/2$，
$$ \frac{F(s + h) - F(s)}{h} + \int_0^\infty te^{-st}f(t) \, dt = \int_0^\infty e^{-st}f(t)\Big(\frac{e^{-ht} - 1}{h} + t\Big) dt . $$
由泰勒公式，$|e^{-ht} - 1 + ht| \le \frac12 h^2t^2e^{|h|t}$，因此右边至多为$\frac{|h|}{2}\int_0^\infty Mt^2e^{-(s - \alpha - |h|)t} \, dt = \frac{|h|M}{(s - \alpha - |h|)^3}$，它趋近于$0$。所以$F'(s) = -\mathcal{L}\{tf\}(s)$。然后
$$ \mathcal{L}\{t\sin t\} = -\frac{d}{ds}\frac{1}{s^2 + 1} = \frac{2s}{(s^2 + 1)^2}, \qquad \mathcal{L}\{t\cos t\} = -\frac{d}{ds}\frac{s}{s^2 + 1} = \frac{s^2 - 1}{(s^2 + 1)^2} . $$
:::

::: solution exr:lsys-undetermined-solve
对于$y'' + 2y' + y = e^{-t}$，数$-1$是$(x + 1)^2$的二重根。尝试$y = at^2e^{-t}$：$p(x - 1) = x^2$，和$D^2(at^2) = 2a = 1$。通解为$y = \big(\frac12 t^2 + c_1 + c_2 t\big)e^{-t}$。

对于$y'' + y = t^2$，数$0$不是根。试$y = at^2 + bt + c$：$2a + at^2 + bt + c = t^2$得$a = 1$，$b = 0$，$c = -2$。通解是$y = t^2 - 2 + c_1 \cos t + c_2 \sin t$。
:::

::: solution exr:lsys-laplace-resonance
变换得到$(s^2 + 1)Y = \frac{1}{s^2 + 1}$，因此$Y = \frac{1}{(s^2 + 1)^2}$。由@exr:lsys-laplace-tsin及表格可知，
$$ \mathcal{L}\{\sin t\} - \mathcal{L}\{t\cos t\} = \frac{s^2 + 1}{(s^2 + 1)^2} - \frac{s^2 - 1}{(s^2 + 1)^2} = \frac{2}{(s^2 + 1)^2} . $$
所以 $y = \frac12(\sin t - t\cos t)$。验证：$y' = \frac12 t\sin t$、$y'' = \frac12(\sin t + t\cos t)$和$y'' + y = \sin t$，其中包含 $y(0) = y'(0) = 0$。项 $-\frac12 t\cos t$增长：力作用于自然频率。
:::

::: solution exr:lsys-picard-series
由 $k$ 归纳：若 $\mathbf{x}_k(t) = \sum_{j=0}^{k}\frac{t^jA^j}{j!}\mathbf{x}_0$，则
$$ \mathbf{x}_{k+1}(t) = \mathbf{x}_0 + \int_0^t \sum_{j=0}^{k}\frac{s^jA^{j+1}}{j!}\mathbf{x}_0 \, ds = \mathbf{x}_0 + \sum_{j=0}^{k}\frac{t^{j+1}A^{j+1}}{(j+1)!}\mathbf{x}_0 , $$
（下一）部分和就是它。对于$|t| \le T$，各项有界于$\frac{(T\lVert A \rVert)^j}{j!}\lVert \mathbf{x}_0 \rVert$，而该级数收敛，因此由魏尔斯特拉斯判别法，部分和在$[-T, T]$上一致收敛到$e^{tA}\mathbf{x}_0$。一致极限可以移入积分号内，所以极限$\mathbf{x}$满足$\mathbf{x}(t) = \mathbf{x}_0 + \int_0^t A\mathbf{x}(s) \, ds$。被积函数连续，因此由微积分基本定理，$\mathbf{x}' = A\mathbf{x}$成立，其中$\mathbf{x}(0) = \mathbf{x}_0$。这证明了存在性，而不需要@prop:lsys-exp-derivative。
:::

::: solution exr:lsys-node-proof
在坐标 $\mathbf{x} = y_1\mathbf{v}_1 + y_2\mathbf{v}_2$中，解为 $c_1e^{\lambda_1 t}\mathbf{v}_1 + c_2e^{\lambda_2 t}\mathbf{v}_2$。若 $c_2 = 0$，轨道是一条 $\mathbf{v}_1$ 的半直线或点 $\mathbf{0}$。令 $c_2 \ne 0$。因 $t \to \infty$，$e^{-\lambda_2 t}\mathbf{x}(t) = c_1e^{(\lambda_1 - \lambda_2)t}\mathbf{v}_1 + c_2\mathbf{v}_2 \to c_2\mathbf{v}_2$，由于 $\lambda_1 - \lambda_2 < 0$。所以 $\mathbf{x}(t) \to \mathbf{0}$，单位向量 $\mathbf{x}(t)/\lVert \mathbf{x}(t) \rVert$ 趋于 $c_2\mathbf{v}_2/\lVert c_2\mathbf{v}_2 \rVert$：轨道沿 $\mathbf{v}_2$ 的直线相切进入。当 $t \to -\infty$ 且 $c_1 \ne 0$ 时，$e^{-\lambda_1 t}\mathbf{x}(t) = c_1\mathbf{v}_1 + c_2e^{(\lambda_2 - \lambda_1)t}\mathbf{v}_2 \to c_1\mathbf{v}_1$，因为此时 $(\lambda_2 - \lambda_1)t \to -\infty$。所以 $\lVert \mathbf{x}(t) \rVert \to \infty$，方向趋于 $c_1\mathbf{v}_1$ 的方向。若 $c_1 = 0$，轨道是 $\mathbf{v}_2$ 的半直线，始终与 $\mathbf{v}_2$ 平行。对 $\mathbf{x}'(t) = c_1\lambda_1e^{\lambda_1 t}\mathbf{v}_1 + c_2\lambda_2e^{\lambda_2 t}\mathbf{v}_2$ 的相同计算表明，轨道的切线方向也趋于 $\mathbf{v}_2$ 的方向当 $t \to \infty$，趋于 $\mathbf{v}_1$ 的方向当 $t \to -\infty$。
:::

::: solution exr:lsys-companion
由$n$进行数学归纳。对于$n = 1$、$C = [-a_0]$和$\det(x + a_0) = x + a_0$。对于$n > 1$，沿第一列展开$\det(xI - C)$，该列顶部为$x$，底部为$a_0$，中间为零。$x$的余子式是$xI - C'$，对应于$C'$的伴随矩阵$x^{n-1} + a_{n-1}x^{n-2} + \dots + a_1$，因此贡献为$x(x^{n-1} + \dots + a_1)$。$a_0$的余子式是下三角矩阵，对角线元素为$-1$，其行列式为$(-1)^{n-1}$，在展开中的符号为$(-1)^{n+1}$，因此贡献为$a_0$，总和为$p(x)$。

若$C\mathbf{v} = \lambda\mathbf{v}$，前$n - 1$行表示$v_{k+1} = \lambda v_k$，因此$\mathbf{v} = v_1(1, \lambda, \dots, \lambda^{n-1})$。每个特征空间的维数为$1$。一个矩阵可对角化当且仅当其特征空间的维数之和为$n$，此处即表示$n$个不同的特征值，也就是$n$个$p$的不同根。
:::

::: solution exr:lsys-bounded
设$A = PJP^{-1}$的复约当标准型为$J$。在$[0, \infty)$上，实解有界当且仅当$e^{tA}$有界，因为其列是解，且每个解都是$e^{tA}\mathbf{x}_0$。矩阵$P$和$P^{-1}$是固定的，因此这成立当且仅当$e^{tJ}$有界，即每个块的指数函数有界。对于大小为$m$、特征值为$\lambda$的块，@eq:lsys-jordan-exp的元素在$0 \le k < m$处为$e^{\lambda t}t^k/k!$，其绝对值为$e^{t\operatorname{Re}\lambda}t^k/k!$。若$\operatorname{Re}\lambda < 0$，则趋于$0$；若$\operatorname{Re}\lambda > 0$，则无界；若$\operatorname{Re}\lambda = 0$，则为$t^k/k!$，有界当且仅当$m = 1$。
:::

::: solution exr:lsys-putzer-general
设$g_k$为右边的和。则$g_1 = e^{\lambda_1 t}$。对于$k \ge 2$，$g_k(0) = \sum_j 1/\prod_{i \ne j}(\lambda_j - \lambda_i) = 0$：这个和是插值常数$1$在$\lambda_1, \dots, \lambda_k$处、次数小于$k$的多项式在拉格朗日形式下的首项系数，而该多项式就是常数$1$。接下来，
$$ g_k' - \lambda_k g_k = \sum_{j=1}^{k}\frac{(\lambda_j - \lambda_k)e^{\lambda_j t}}{\prod_{i \le k, i \ne j}(\lambda_j - \lambda_i)} = \sum_{j=1}^{k-1}\frac{e^{\lambda_j t}}{\prod_{i \le k-1, i \ne j}(\lambda_j - \lambda_i)} = g_{k-1} , $$
由于项$j = k$为零，且因子$\lambda_j - \lambda_k$被约去。因此$g_k$满足与$r_k$相同的⼀阶线性方程，具有相同的初值，且由唯一性可知$g_k = r_k$。当点重合时，差商变为连络差商，导数代替差分：例如$r_2 = te^{\lambda_1 t} = \frac{\partial}{\partial\lambda}e^{\lambda t}$在$\lambda = \lambda_1 = \lambda_2$处。函数$r_k$关于$\lambda_j$是连续依赖的，正如@eq:lsys-putzer-system的显式解所示，因此连络情形是不同点情形的极限。
:::

::: solution exr:lsys-dubious
$T = -18$和$D = -1519 + 1536 = 17$，所以特征值是$-1$和$-17$，对应的特征向量是$(1, 2)$和$(3, 4)$。随着$P = \begin{bmatrix} 1 & 3 \\ 2 & 4 \end{bmatrix}$和$P^{-1} = \begin{bmatrix} -2 & 3/2 \\ 1 & -1/2 \end{bmatrix}$，
$$ e^A = \begin{bmatrix} -2e^{-1} + 3e^{-17} & \frac32(e^{-1} - e^{-17}) \\ -4e^{-1} + 4e^{-17} & 3e^{-1} - 2e^{-17} \end{bmatrix} \approx \begin{bmatrix} -0.7358 & 0.5518 \\ -1.4715 & 1.1036 \end{bmatrix} . $$
各项为$A^k/k! = P\operatorname{diag}((-1)^k, (-17)^k)P^{-1}/k!$，其中含$17^k/k!$的部分在$k = 16$附近最大，此时$17^{16}/16! \approx 2.3 \cdot 10^6$；再乘以$(3, 4)^T(1, -\frac12)$的各元素，得到大小约为$9 \cdot 10^6$的项。各项符号正负交替，彼此抵消，最后剩下的项大小约为$1$。每一项都带有约$10^{-16}$倍于自身大小的舍入误差，所以总和的误差约为$10^{-9}$，$16$位数字中只有约$9$位是正确的。程序确认相对误差为$2.7 \cdot 10^{-9}$。缩放与平方把$A$除以$2^8$，使范数降到$\frac12$以下。此后级数各项从一开始就递减，不再发生抵消，八次平方只损失少数几位数字：同一个程序给出的相对误差是$1.8 \cdot 10^{-13}$。
:::

::: solution exr:lsys-atlas
程序画出这四个元素，计算$T$和$D$，并以一个很小的容差（如$10^{-12}$）调用`Classify`。在大量矩阵的多次运行中，约一半是鞍点，约$32$%是焦点，约$18$%是节点。鞍点占一半源于对称性：交换矩阵的两行保持分布不变，但会使$D$变号。中心、星型节点、退化节点以及$D = 0$的矩阵从不会出现，因为它们落在坐标轴$T = 0$、抛物线$D = T^2/4$或直线$D = 0$上。这些集合的概率为零，随机矩阵不会碰到它们。这正是@thm:lsys-classification之后注记所说的计数方面：边界类型在微小扰动下非常脆弱。
:::

::: solution exr:lsys-lean
`NormedSpace.exp_zero`指出，$0$的指数是$1$，而`Matrix.exp_diagonal`说明对角矩阵的指数等于指数后的对角线。对于最后这一说法，`Pi.exp_def`逐项计算向量的指数，`Real.exp_eq_exp_ℝ`将`Real.exp`与`NormedSpace.exp`等同，`fin_cases`验证了两个分量。

```lean
open NormedSpace

example : NormedSpace.exp (0 : Matrix (Fin 2) (Fin 2) ℝ) = 1 :=
  NormedSpace.exp_zero

example (v : Fin 2 → ℝ) :
    NormedSpace.exp (Matrix.diagonal v) = Matrix.diagonal (NormedSpace.exp v) :=
  Matrix.exp_diagonal v

example (a b : ℝ) :
    NormedSpace.exp (Matrix.diagonal ![a, b]) =
      Matrix.diagonal ![Real.exp a, Real.exp b] := by
  rw [Matrix.exp_diagonal, Pi.exp_def, Real.exp_eq_exp_ℝ]
  congr 1
  funext i
  fin_cases i <;> rfl
```
:::
