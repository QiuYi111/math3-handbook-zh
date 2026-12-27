---
title: 幂法
---

找特征向量最简单的方法，就是反复乘以$A$。A1 介绍过这个**幂法**（@alg:power-method），并证明当有一个特征值的模严格大于其余特征值时，它收敛（@prop:power-method）。本节用角度来衡量收敛速度，并说明对对称矩阵，Rayleigh 商的收敛速度是向量的两倍。

## 方法及其收敛速度

将特征值排序，使$\lvert \lambda_1 \rvert \ge \lvert \lambda_2 \rvert \ge \dots \ge \lvert \lambda_n \rvert$，若$\lvert \lambda_1 \rvert > \lvert \lambda_2 \rvert$则称$\lambda_1$为主导特征值。每一步乘以$A$，再缩放为长度 1。A1 中的 Rayleigh 商$R(x) = x^{*} A x / x^{*} x$（@def:eig-rayleigh）给出$\lambda_1$的估计：

```go file=examples/C1/eigen/eigen.go region=power
mulVec(A, x, y)            // y = A x_k
rq = append(rq, dot(x, y)) // the Rayleigh quotient of the unit vector x_k
s := norm(y)
for i := range x {
    x[i] = y[i] / s // x_{k+1} = A x_k / ||A x_k||
}
```

每步只需用$A$做一次矩阵向量乘法，所以这种方法适合大规模稀疏矩阵。两条直线间的夹角记作$\angle(x, v) \in [0, \pi/2]$，其中$\cos \angle(x, v) = \lvert x^{*} v \rvert / (\lVert x \rVert \lVert v \rVert)$。

::: theorem thm:evc-power-rate (幂方法的收敛速度) {lean="none: the proof needs the expansion of the iterates in a basis of eigenvectors and bounds of the angles, and it is long"}
设$A$可对角化，主导特征值为$\lambda_1$，特征向量为$v_1$，且$x_0$在特征向量基下沿$v_1$的分量$c_1$非零。则幂法的迭代$x_k$满足$\sin \angle(x_k, v_1) \le C \lvert \lambda_2 / \lambda_1 \rvert^{k}$，其中常数$C$依赖于$A$和$x_0$。若$A$实对称，则
$$ \tan \angle(x_k, v_1) \le \Bigl\lvert \frac{\lambda_2}{\lambda_1} \Bigr\rvert^{k} \tan \angle(x_0, v_1) . $$ {#eq:evc-power-tan}
:::

::: proof
向量$x_k$是$A^{k} x_0$的倍数。由@prop:power-method知，$A^{k} x_0 = c_1 \lambda_1^{k} (v_1 + e_k)$，其中$\lVert e_k \rVert \le K \lvert \lambda_2 / \lambda_1 \rvert^{k}$。向量$v_1 + e_k$与$v_1$之间夹角的正弦值，等于$v_1 + e_k$到$v_1$所在直线的距离除以$\lVert v_1 + e_k \rVert$。当$\lVert e_k \rVert \le \lVert v_1 \rVert / 2$时，该值至多为$2 \lVert e_k \rVert / \lVert v_1 \rVert$。对于前面有限个$k$，其正弦值不超过1；取较大的$C$即可覆盖这些情形。若$A$是对称的，则取一组标准正交特征向量基，记作$x_0 = \sum_i c_i v_i$。于是$A^{k} x_0 = \sum_i c_i \lambda_i^{k} v_i$，并且
$$ \tan \angle(A^{k} x_0, v_1) = \frac{\bigl( \sum_{i \ge 2} \lvert c_i \rvert^{2} \lvert \lambda_i \rvert^{2k} \bigr)^{1/2}}{\lvert c_1 \rvert \, \lvert \lambda_1 \rvert^{k}} \le \Bigl\lvert \frac{\lambda_2}{\lambda_1} \Bigr\rvert^{k} \frac{\bigl( \sum_{i \ge 2} \lvert c_i \rvert^{2} \bigr)^{1/2}}{\lvert c_1 \rvert} , $$
并且最后一个分式等于$\tan \angle(x_0, v_1)$。
:::

@fig:evc-power-vectors展示了平面内的对称情形，其中$\frac{1}{2}$。每一步都把角的正切值缩小为原来的$v_1$。

::: figure fig:evc-power-vectors {fig=c1-evc-power-vectors width=0.45}
对对称的$2 \times 2$矩阵应用幂法，特征值为 2 和 1，特征向量分别沿$30^\circ$和$120^\circ$。从$x_0 = (0, 1)$出发，单位迭代向量$x_1, \dots, x_6$转向$v_1$。
:::

## 对称矩阵的瑞利商

对对称矩阵，Rayleigh 商比向量更精确。A1 已在$v_1$附近的向量上展示了这一点；这里是全局形式。

::: theorem thm:evc-rayleigh-symmetric (瑞利商的二次精度)
设$A$为实对称矩阵，特征值为$\lambda_1, \dots, \lambda_n$，对应的特征向量为正交归一的$v_1, \dots, v_n$，且对某个$j$，有$\theta = \angle(x, v_j)$。则
$$ \lvert R(x) - \lambda_j \rvert \le (\lambda_{\max} - \lambda_{\min}) \sin^{2} \theta . $$ {#eq:evc-rayleigh-error}
所以，在幂方法中 $\lvert R(x_k) - \lambda_1 \rvert \le (\lambda_{\max} - \lambda_{\min}) \tan^{2} \angle(x_0, v_1) \, \lvert \lambda_2 / \lambda_1 \rvert^{2k}$。
:::

::: proof
用$x = \sum_i c_i v_i$写出$\lVert x \rVert = 1$，所以得到$\lvert c_j \rvert = \cos\theta$和$\sum_{i \ne j} c_i^{2} = \sin^{2}\theta$。然后
$$ R(x) - \lambda_j = \sum_i c_i^{2} \lambda_i - \lambda_j \sum_i c_i^{2} = \sum_{i \ne j} c_i^{2} (\lambda_i - \lambda_j) , $$
且每个$\lvert \lambda_i - \lambda_j \rvert \le \lambda_{\max} - \lambda_{\min}$都满足该不等式。幂法要用到$\sin \le \tan$和@eq:evc-power-tan。
:::

::: lean thm:evc-rayleigh-symmetric
:::

@fig:evc-power在对称的$6 \times 6$矩阵上运行该方法，该矩阵的特征值为$10, 8, 5, 3, 2, 1$。每步角度按$0.8$缩小，商误差按$0.64$缩小，与两个定理的预测一致。十步后向量约得一位数字，特征值约得两位数字。

::: figure fig:evc-power {fig=c1-evc-power width=0.8}
幂法求解$A = Q \operatorname{diag}(10, 8, 5, 3, 2, 1) Q^{\mathsf T}$，初值为$x_0 = (1, \dots, 1)$。黑色：向量$x_k$与$v_1$之间的夹角。强调色：瑞利商的误差。虚线的每步斜率分别为$0.8$和$0.64$。
:::

对非对称矩阵，展开到一阶的$\sin\theta$误差项不会抵消，瑞利商只能以向量的收敛速率$\lvert \lambda_2/\lambda_1 \rvert$收敛。

## 当该方法失效时

假设$\lvert \lambda_1 \rvert > \lvert \lambda_2 \rvert$必不可少。A1中给出了两个失效的例子（@ex:eig-power-fail）。若$\lambda_2 = -\lambda_1$，偶数次和奇数次迭代分别收敛到两个不同的向量，且它们一般都不是特征向量（@exr:evc-power-opposite）。若实矩阵有一对复特征值$r e^{\pm i\phi}$占主导，实向量迭代会在两个特征向量所张成的平面内旋转，始终不稳定。这两种情况都需要能同时处理两个向量的方法，这就引出第4节。

若$c_1 = 0$精确成立，则在精确算术中，迭代向量始终落在$v_2, \dots, v_n$张成的空间里。在浮点运算中，舍入误差会带入沿$v_1$方向的分量，随后该分量不断增大。随机初始向量使$c_1 = 0$成为概率为零的事件。

::: pitfall pit:evc-power-stop
连续两个瑞利商相等时不要停。若$\lvert \lambda_2/\lambda_1 \rvert = 0.999$，它们在向量还没算对之前，就已经六位数字一致了。应以残差$\lVert A x_k - R(x_k) x_k \rVert$作为停止准则，并记住@pit:evc-small-residual告诉我们这个残差能保证什么、不能保证什么。
:::

::: check chk:evc-power
1. 特征值是$4, 3.9, 1$。用幂法时，大约每多少步能让向量多一位数字？
2. 已知$\tan\angle(x_0, v_1) = 1$和$\lvert \lambda_2/\lambda_1 \rvert = \frac{1}{2}$，估计对称矩阵迭代 10 步后的角度上界。
3. 为什么把平面旋转$90^\circ$时，幂法会失效？
:::
