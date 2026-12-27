---
title: 埃尔米特矩阵
---

对于埃尔米特矩阵，这些界是紧的。按A2中的方式排列特征值：$\lambda_1(A) \ge \lambda_2(A) \ge \dots \ge \lambda_n(A)$。

## 韦伊定理

韦伊定理（@cor:man-weyl）是柯朗-费舍尔定理（@thm:man-courant-fischer）的推论；它指出，对于埃尔米特矩阵$A$和$E$，
$$ \lvert \lambda_k(A + E) - \lambda_k(A) \rvert \le \lVert E \rVert \quad \text{for every } k . $$ {#eq:ept-weyl}
这就是取$\kappa(V) = 1$时的鲍尔-菲克界；它还指出，特征值是按排序后的顺序配对的（@fig:ept-weyl）。

::: figure fig:ept-weyl {fig=c3-ept-weyl width=0.9}
一个对称矩阵$A$的特征值1、2.2、3、4.5、6和7（上图），以及对称矩阵$A + E$的特征值；后者是用$\lVert E \rVert = 0.3$的随机对称扰动矩阵$E$得到的（下图）；各特征值位于韦伊区间$\lambda_k(A) \pm 0.3$内（灰色条）。最大的移动是$0.21$。各移动量的平方和的平方根为$0.27$，低于$\lVert E \rVert_F = 0.49$。
:::

## 霍夫曼-维兰特定理

这些移动不可能都达到$\lVert E \rVert$的程度，除非$E$在弗罗贝尼乌斯范数下较大。

::: theorem thm:ept-hoffman-wielandt (霍夫曼与维兰特)
设$A$和$A + E$为埃尔米特矩阵。则
$$ \sum_{k = 1}^{n} \bigl( \lambda_k(A + E) - \lambda_k(A) \bigr)^{2} \le \lVert E \rVert_F^{2} . $$ {#eq:ept-hw}
:::

一个实矩阵若其元素非负，且每行和每列的和均为1，则称为双随机矩阵。该证明使用了伯克霍夫定理：每一个双随机矩阵都是置换矩阵的凸组合 [@birkhoff1946]。

::: proof
写出$\lambda_i = \lambda_i(A)$和$\mu_j = \lambda_j(A + E)$，并用酉矩阵$U$、$V$分别把$A = U \Lambda U^{*}$和$A + E = V M V^{*}$对角化。令$W = U^{*} V$，它也是酉矩阵。由于弗罗贝尼乌斯范数在酉变换下不变，
$$ \lVert E \rVert_F^{2} = \lVert U^{*} (V M V^{*} - U \Lambda U^{*}) V \rVert_F^{2} = \lVert W M - \Lambda W \rVert_F^{2} = \sum_{i, j} \lvert w_{ij} \rvert^{2} (\mu_j - \lambda_i)^{2} . $$
矩阵$S = (\lvert w_{ij} \rvert^{2})$是双随机矩阵，右边是一个线性函数$f(S)$。由伯克霍夫定理，$f(S) \ge \min f(P)$。取$(i, \pi(i))$处为1的置换矩阵$P$，得到$f = \sum_i (\mu_{\pi(i)} - \lambda_i)^{2}$。因此
$$ \lVert E \rVert_F^{2} \ge \min_\pi \sum_i (\mu_{\pi(i)} - \lambda_i)^{2} = \sum_i \mu_i^{2} + \sum_i \lambda_i^{2} - 2 \max_\pi \sum_i \lambda_i \mu_{\pi(i)} . $$
还需验证该恒等排列使$\sum_i \lambda_i \mu_{\pi(i)}$达到最大。若$i < j$但$\pi(i) > \pi(j)$，交换这两个值会使和改变$(\lambda_i - \lambda_j)(\mu_{\pi(j)} - \mu_{\pi(i)}) \ge 0$。反复进行这样的交换可达到恒等排列，且和不会减小。
:::

相同的证明（把$\lvert \mu_j - \lambda_i \rvert^{2}$换成相应的式子，并取最优排列）可推出正规矩阵$A$和$A + E$的原始定理[@hoffman1953]。对于非正规矩阵，该证明不成立（@exr:ept-nonnormal）。

它还给出了米斯基定理的弗罗贝尼乌斯情形（@thm:svdc-mirsky）。矩阵$J(A)$即@prop:svdc-jordan-wielandt，其特征值是$\pm \sigma_i(A)$和零，并且$\lVert J(E) \rVert_F^{2} = 2 \lVert E \rVert_F^{2}$。

## 残差界限

实际上，已知一个近似特征对$(\theta, x)$，满足$\lVert x \rVert = 1$，其残差为$r = A x - \theta x$。给定$x$，最好的$\theta$是雷利商$\theta = x^{*} A x$，它能使$r$与$x$正交。

::: proposition prop:ept-residual (残差界)
设$A$为正规矩阵，$\lVert x \rVert = 1$、$\theta \in \mathbb{C}$和$r = A x - \theta x$。则$A$有一个特征值$\lambda$，满足$\lvert \lambda - \theta \rvert \le \lVert r \rVert$。
:::

::: proof
$E = -r x^{*}$的范数为$\lVert r \rVert$，且$(A + E) x = \theta x$。应用鲍尔-菲克定理，取$\kappa(V) = 1$。
:::

对于非正规矩阵，邻近矩阵仍然存在，但其特征值可能远离$A$的特征值（@exr:ept-nonnormal）。对于埃尔米特矩阵，若有谱隙，该界可改进为$\lVert r \rVert^{2}$。

::: proposition prop:ept-kato-temple (加藤与坦普尔)
设$A$为埃尔米特矩阵，$\lVert x \rVert = 1$、$\theta = x^{*} A x$和$r = A x - \theta x$。设$\alpha < \theta < \beta$，且设$\lambda$是$A$在区间$(\alpha, \beta)$内唯一的特征值。则
$$ \theta - \frac{\lVert r \rVert^{2}}{\beta - \theta} \le \lambda \le \theta + \frac{\lVert r \rVert^{2}}{\theta - \alpha} . $$ {#eq:ept-kato-temple}
:::

::: proof
$A$的每个特征值$\lambda_i$都满足：它等于$\lambda$，或至多为$\alpha$，或至少为$\beta$，因此$(\lambda_i - \lambda)(\lambda_i - \beta) \ge 0$。于是$x^{*} (A - \lambda I)(A - \beta I) x \ge 0$。右边是$(A - \lambda I) x = r + (\theta - \lambda) x$与$(A - \beta I) x = r + (\theta - \beta) x$的内积。由于$r^{*} x = 0$，它等于$\lVert r \rVert^{2} + (\theta - \lambda)(\theta - \beta)$。所以$(\theta - \lambda)(\beta - \theta) \le \lVert r \rVert^{2}$，这就是左边的不等式。右边的不等式同理，由$(A - \lambda I)(A - \alpha I)$推出。
:::

这个界是紧的：对于$A = \operatorname{diag}(1, 3)$和$x = (\cos \varphi, \sin \varphi)$，当$\beta = 3$时，式@eq:ept-kato-temple的左边恰好等于1（@exr:ept-kato-temple-2x2）。当$\varphi = 0.1$时，误差$\theta - 1 = 0.0199$相对于$\lVert r \rVert = 0.199$很小，加藤-坦普尔界能反映这一点。第10章把残差界用于其里茨值（@prop:arn-residual）。

::: check chk:ept-hermitian
1. 设$A = \operatorname{diag}(1, 2)$和$E$的四个元素都是$0.1$。检验@eq:ept-weyl和@eq:ept-hw。
2. 当$W$是酉矩阵时，为什么矩阵$(\lvert w_{ij} \rvert^{2})$是双随机矩阵？
3. 单位向量$x$满足$\theta = 2$和$\lVert r \rVert = 0.01$，且$A$在$(1, 3)$中没有其他特征值。@prop:ept-kato-temple给出什么？
:::
