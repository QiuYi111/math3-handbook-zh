---
title: 逆迭代与雷利商迭代
---

幂法只能求出模最大的特征值，而当$\lambda_2$与它大小接近时，收敛很慢。平移和求逆可以分别解决这两个问题。若$A v = \lambda v$且$\sigma$不是特征值，则有$(A - \sigma I)^{-1} v = (\lambda - \sigma)^{-1} v$。$A$中离$\sigma$最近的特征值成为$(A - \sigma I)^{-1}$的主特征值；$\sigma$越接近它，这种主导性就越强。

## 逆迭代

**逆迭代**是应用于$(A - \sigma I)^{-1}$（@alg:inverse-iteration）的幂方法。我们按第7章的方法对$A - \sigma I = PLU$进行一次因式分解，每一步求解两个三角方程组：

```go file=examples/C1/eigen/eigen.go region=inverse
y := luSolve(b, p, x) // solve (A - sigma I) y = x_k
x = unit(y)           // x_{k+1} = y / ||y||
rq = append(rq, Rayleigh(A, x))
```

::: proposition prop:evc-inverse-rate (逆迭代的收敛速度) {lean="none: the proof needs the expansion of the iterates in a basis of eigenvectors and bounds of the angles, and it is long"}
设$A$可对角化，$\lambda_j$是离$\sigma$最近的特征值，$\lambda_k$是第二近的特征值，且$\lvert \lambda_j - \sigma \rvert < \lvert \lambda_k - \sigma \rvert$，又设$x_0$沿$v_j$方向的分量不为零。则逆迭代收敛到$v_j$所在的直线，并且
$$ \sin \angle(x_m, v_j) \le C \, \Bigl\lvert \frac{\lambda_j - \sigma}{\lambda_k - \sigma} \Bigr\rvert^{m} . $$ {#eq:evc-inverse-rate}
若$A$是实对称矩阵，则切线角的上界@eq:evc-power-tan对此比值成立，瑞利商的误差按这个比值的平方缩小。
:::

::: proof
矩阵$(A - \sigma I)^{-1}$的特征向量与$A$相同，特征值为$(\lambda_i - \sigma)^{-1}$。其中模最大的是$(\lambda_j - \sigma)^{-1}$，其次是$(\lambda_k - \sigma)^{-1}$，两者之比就是定理中的比值。应用@thm:evc-power-rate，对商有@thm:evc-rayleigh-symmetric。
:::

@fig:evc-inverse对特征值为 1、2、4 的矩阵，作出了该比值随$\sigma$变化的图。比值在每个特征值处为 0，在两个特征值的中点处为 1。平移量落在离特征值不到间距十分之一的范围内时，每步约缩小为原来的 0.1。

::: figure fig:evc-inverse {fig=c1-evc-inverse width=0.8}
逆迭代的收敛速度$\lvert \lambda_j - \sigma \rvert / \lvert \lambda_k - \sigma \rvert$随移位$\sigma$的变化，矩阵的特征值为 1、2、4（强调色圆点）。空心圆点是在$\sigma = 0.3, 1.8, 2.6, 4.5$处运行逆迭代实测得到的速度。
:::

## 近乎奇异的求解

合适的移位会使$A - \sigma I$近乎奇异，而第 7 章提醒过，这类方程组求解时误差很大。在这里，误差并无妨碍。$(A - \sigma I) y = x$的解$y$在$v_j$方向上的分量$c_j / (\lambda_j - \sigma)$很大，其余分量大小正常。求解器的向后稳定性（@thm:dls-wilkinson）表明，计算出的$\hat y$精确满足$(A + E - \sigma I) \hat y = x$，当增长因子不大时，其中$\lVert E \rVert$的量级为$u \lVert A \rVert$。所以$\hat y$是对$A + E$的一次精确逆迭代步。$\hat y$中的大误差沿着$v_j$的方向，它改变的是$\hat y$的长度，而不是方向 [@wilkinson1965]。由于只看方向，这一步和精确的一步一样好。一个已知到全精度的特征值，一两步就能求出它的特征向量（@exr:evc-inverse-exact）。

## 瑞利商迭代

固定移位的逆迭代是线性收敛的。最好的移位就是特征值本身，而手头对它的最好估计，正是当前向量的瑞利商。**瑞利商迭代**每一步都更换移位：

```go file=examples/C1/eigen/eigen.go region=rqi
s := Rayleigh(A, x) // the shift is the Rayleigh quotient of x_k
sigma = append(sigma, s)
b := shifted(A, s)
p := lu(b)
x = unit(luSolve(b, p, x)) // x_{k+1} solves (A - sigma_k I) y = x_k, scaled
```

每步都需要重新做一次分解，稠密矩阵要花$\frac{2}{3} n^{3}$次浮点运算，三对角矩阵只要$O(n)$次。对对称矩阵，收敛是三次的。

::: theorem thm:evc-rqi-cubic (瑞利商迭代的三次收敛) {lean="none: the proof is long: a bound of the Rayleigh quotient and an induction on the angles of the iterates"}
设$A$为实对称矩阵，$\lambda_j$是它的单特征值，对应单位特征向量$v_j$，间隔为$g = \min_{i \ne j} \lvert \lambda_i - \lambda_j \rvert$，并设$M = 2(\lambda_{\max} - \lambda_{\min})/g$。设$\theta_k = \angle(x_k, v_j)$为瑞利商迭代中的迭代向量，并假设$M \tan^{2} \theta_0 < 1$。则每个移位$\sigma_k$都在$\lambda_j$的$g/2$以内；只要没有$\sigma_k$等于$\lambda_j$，就有
$$ \tan \theta_{k + 1} \le M \tan^{3} \theta_k . $$ {#eq:evc-rqi-cubic}
:::

::: proof
用$x_k = \sum_i c_i v_i$写出$\lVert x_k \rVert = 1$，并假设$M \tan^{2} \theta_k < 1$。由@thm:evc-rayleigh-symmetric，
$$ \lvert \sigma_k - \lambda_j \rvert \le (\lambda_{\max} - \lambda_{\min}) \sin^{2} \theta_k \le \tfrac{g}{2} M \tan^{2} \theta_k < \tfrac{g}{2} , $$
所以对$i \ne j$有$\lvert \lambda_i - \sigma_k \rvert \ge g/2$。下一个向量是$\sum_i c_i (\lambda_i - \sigma_k)^{-1} v_i$的倍数，所以
$$ \tan \theta_{k + 1} = \frac{\bigl( \sum_{i \ne j} c_i^{2} (\lambda_i - \sigma_k)^{-2} \bigr)^{1/2}}{\lvert c_j \rvert \, \lvert \lambda_j - \sigma_k \rvert^{-1}} \le \frac{\lvert \lambda_j - \sigma_k \rvert}{g/2} \tan \theta_k \le \frac{2 (\lambda_{\max} - \lambda_{\min}) \sin^{2} \theta_k}{g} \tan \theta_k , $$
它至多为$M \tan^{3} \theta_k$。于是$M \tan^{2} \theta_{k + 1} \le (M \tan^{2} \theta_k)^{3} < 1$，再对$k$用归纳法，证明就完成了。
:::

奥斯特罗夫斯基在始于 1957 年的一系列论文中证明了这个三次收敛速度 [@ostrowski1957]。因此，向量的正确位数每步变为约三倍；特征值的正确位数本来是向量的两倍，也同样变为三倍。@fig:evc-rqi比较了两种方法在$5 \times 5$三对角矩阵上的表现。固定移位$2.6$的逆迭代，特征值每步精度提高 4 倍。瑞利商迭代需要两步找到正确的特征值，再用三步达到满精度。

::: figure fig:evc-rqi {fig=c1-evc-rqi width=0.8}
误差$\lvert R(x_k) - 3 \rvert$随迭代步的变化，矩阵为对角元$1, \dots, 5$、次对角元全为 1 的三对角矩阵，初值$x_0 = (1, 1, 0, 0, 0)$。黑色：移位$\sigma = 2.6$的逆迭代，收敛速度$(0.4/0.81)^{2} \approx 0.25$。强调色：瑞利商迭代；空心圆点表示误差在浮点运算中为 0。
:::

对非对称矩阵，瑞利商只能精确到一阶，迭代在单特征值附近二次收敛。这个定理是局部的。从较差的初始向量出发，迭代对几乎每个$x_0$都收敛，但收敛到哪个特征值很难预测 [@parlett1998]。

::: pitfall pit:evc-rqi-target
不要用瑞利商迭代从粗略的初值出发去找某个指定的特征值。它可能很快收敛到另一个特征值。应先用在目标附近固定移位的逆迭代做几步，或者用二分法（第 5 节）定位它。
:::

::: check chk:evc-inverse
1. 特征值为$1, 2, 4$，移位为$\sigma = 2.2$。逆迭代会找到哪个特征向量，收敛速度是多少？
2. 为什么逆迭代中$A - \sigma I$病态并无害处？
3. 在瑞利商迭代中，已知$\tan\theta_0 = 10^{-2}$，$M = 10$。估计$\tan\theta_2$的上界。
:::
