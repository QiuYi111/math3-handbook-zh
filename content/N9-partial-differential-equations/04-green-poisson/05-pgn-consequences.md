---
title: 公式给出的结果
---

## 哈纳克不等式及其最优常数

@thm:plp-harnack比较正调和函数的值。泊松公式给出了球内的最佳常数。

::: proposition prop:pgn-harnack (球内的哈纳克不等式) {lean="none: needs the Poisson formula for a ball in R^n, which Mathlib does not have"}
设$u \ge 0$在位于$\mathbb{R}^n$中的$B(a, R)$上是调和的，且设$|x - a| = \rho < R$。则
$$ \frac{R^{n-2} (R - \rho)}{(R + \rho)^{n-1}} \, u(a) \le u(x) \le \frac{R^{n-2} (R + \rho)}{(R - \rho)^{n-1}} \, u(a) . $$ {#eq:pgn-harnack}
对每个$\rho$，都存在正调和函数，使左边和右边分别可取等号。
:::

::: proof
设$a = 0$和$\rho < r < R$。函数$u$在$\bar B(0, r)$附近的开集上是调和的，因此它是其在$\partial B(0, r)$上的泊松积分。对于$|y| = r$，有$r - \rho \le |x - y| \le r + \rho$，因而
$$ \frac{(r - \rho)(r + \rho)}{n\omega_n r (r + \rho)^n} \le K(x, y) \le \frac{(r - \rho)(r + \rho)}{n\omega_n r (r - \rho)^n} . $$
乘以$u(y) \ge 0$并积分。由平均值性质，$u$在球面上的积分为$n\omega_n r^{n-1} u(0)$。这就得到@eq:pgn-harnack，其中$r$替换了$R$。令$r \to R$。

取等号时，取$u(x) = K(x, y)$，其中$|y| = R$固定。由@thm:pgn-poisson-ball的证明第1步可知，它在$B(0, R)$上是调和且正的。在$x = \frac{\rho}{R} y$处，距离为$|x - y| = R - \rho$，右边取到等号。在$x = -\frac{\rho}{R} y$处，左边取到等号。
:::

对于$n = 2$，两个常数为$\frac{R - \rho}{R + \rho}$和$\frac{R + \rho}{R - \rho}$，如N5（@thm:harm-harnack）中那样。在$\mathbb{R}^3$中，到边界一半处$\rho = \frac{R}{2}$时，它们为$\frac29$和$6$。在高维情况下，这两个界较弱。对于$n = 10$和$\rho = \frac{R}{2}$，上界的常数为$\frac32 \cdot 2^9 = 768$。

## 反射

::: proposition prop:pgn-reflection ($\mathbb{R}^n$中的反射原理) {lean="none: needs the converse of the mean value property in R^n, which Mathlib does not have"}
设$W$是$\mathbb{R}^n$中的开集，关于$x \mapsto x^*$（平面$x_n = 0$上的反射）对称。设$W^+$是它位于$x_n > 0$的部分，$I$是它位于$x_n = 0$的部分。设$v$在$W^+ \cup I$上连续，在$W^+$上调和，且在$I$上为$0$。则函数
$$ V(x) = v(x) \ \text{ on } W^+ \cup I , \qquad V(x) = -v(x^*) \ \text{ for } x \in W , \ x_n < 0 , $$ {#eq:pgn-reflection}
在$W$上是调和的。
:::

::: proof
函数$V$是连续的，因为在$I$上$v = 0$。对于$x_n < 0$，由@prop:plp-rotation可知它是调和的。设$a \in I$和$\bar B(a, r) \subset W$。由@thm:pgn-dirichlet-ball，存在函数$h$，它在$\bar B(a, r)$上连续、在内部调和，且在球面上满足$h = V$。函数$-h(x^*)$也是调和的，且在球面上等于$-V(x^*) = V(x)$。由唯一性，$-h(x^*) = h(x)$。特别地，在$x_n = 0$处有$h = 0$。

在上半球的边界上，$h$与$V$一致：在圆形部分由$h$的选择决定，而在平直部分则因为两者都是$0$。两者在内部都是调和的，且在半球上唯一性给出$h = V$。下半球情况相同。因此，$V = h$在$a$附近是调和的。
:::

特别地，$v$在边界平坦部分$I$处是光滑的。

## 凯尔文变换

映射$x \mapsto \frac{x}{|x|^2}$是单位球的反演。它将球内区域（不含$0$）与球外区域互换。在平面上，该映射在反射下是共形的，因此$u\big( \frac{x}{|x|^2} \big)$是调和的当且仅当$u$是。对于$n \ge 3$，需要一个因子。

::: definition def:pgn-kelvin (凯尔文变换)
设$u$是在开集$U \subseteq \mathbb{R}^n \setminus \{0\}$上的一个函数，设$U^\circ$为所有满足$\frac{x}{|x|^2} \in U$的$x \ne 0$的集合。函数$u$的**凯尔文变换**是函数
$$ \mathcal{K}u(x) = |x|^{2 - n} \, u\Big( \frac{x}{|x|^2} \Big) , \qquad x \in U^\circ . $$ {#eq:pgn-kelvin}
:::

::: lean def:pgn-kelvin
:::

::: proposition prop:pgn-kelvin (凯尔文变换的拉普拉斯算子) {lean="none: this library has only that the transform is its own inverse, not the formula for the Laplacian"}
若$u$在$U$上属于类$C^2$，则在$U^\circ$上
$$ \Delta(\mathcal{K}u)(x) = |x|^{-n-2} \, (\Delta u)\Big( \frac{x}{|x|^2} \Big) . $$ {#eq:pgn-kelvin-laplacian}
所以$\mathcal{K}u$是调和的，当且仅当$u$是调和的。此外$\mathcal{K}(\mathcal{K}u) = u$。
:::

@exr:pgn-kelvin要求证明。例如，常数$1$的凯尔文变换是$|x|^{2-n}$。$x_1$的变换是$\frac{x_1}{|x|^n}$，它至多相差一个因子，是$\Phi$的导数。每个次数为$k$的齐次调和多项式由此产生一个衰减如$|x|^{2-n-k}$的调和函数。

## 球外

设$n \ge 3$，且$g$在球面$|y| = r$上连续。我们寻求在$|x| > r$上的调和函数，其边界值为$g$。若不加无穷远处的条件，则解不唯一，因为$1 - \big( \frac{r}{|x|} \big)^{n-2}$是调和的且在球面上满足$0$。该条件是
$$ u(x) \to 0 \qquad \text{as } |x| \to \infty . $$ {#eq:pgn-decay}
凯尔文变换将外部区域映射到球体内部而无$0$，计算表明解为
$$ u(x) = \frac{|x|^2 - r^2}{n\omega_n r} \int_{|y| = r} \frac{g(y)}{|x - y|^n} \, dS(y) , \qquad |x| > r . $$ {#eq:pgn-exterior}
只有$r^2 - |x|^2$的符号改变了。@exr:pgn-exterior-ball证明了$n = 3$的情况。当$|x|$很大时，解约为$\frac{r}{|x|}$乘以$g$在$n = 3$上的平均值。

在平面上，衰减条件是错误的。对于$g = 1$，没有解趋向于$0$：在$|x| > r$上的有界调和函数在无穷远处有极限，且每条圆周上的平均值保持不变。对于$n = 2$，要求$u$是有界的。此时恰好存在一个解（@exr:plp-exterior），由相同的公式给出，其在无穷远处的极限是$g$的平均值。区别在于$\Phi$：对于$n \ge 3$，它在无穷远处有界，而对于$n = 2$则无界。

::: example ex:pgn-conducting-sphere (一个点电荷和一个导体球)
半径为$r$的导体球位于$\mathbb{R}^3$处，其电势为$0$。一个电荷$q$位于点$a$，在球体外部，且具有$|a| = d > r$。与球体情况相同的计算可得像电荷：电荷$-\frac{qr}{d}$位于$\tilde a = \frac{r^2}{d^2} a$，在球体内部。在球体外部的电势为
$$ u(x) = \frac{q}{4\pi} \Big( \frac{1}{|x - a|} - \frac{r}{d} \, \frac{1}{|x - \tilde a|} \Big) . $$ {#eq:pgn-conducting-sphere}
由@eq:pgn-ratio，它在球面上为$0$，在无穷远处趋于$0$。$-\nabla u$穿出球面的通量表明，球体带有总电荷$-\frac{qr}{d}$。

现在让球体绝缘，总电荷为$Q$。此时其电势是一个未知常数。我们在球心加入电荷$Q + \frac{qr}{d}$，这使球面上的电势保持不变，并使总电荷变为$Q$。作用在$q$上的力是$q$乘以球内两个电荷产生的电场。对于$r = 1$、$d = 2$和$q = 1$，两电荷分别为$Q + \frac12$（距离$2$处）和$-\frac12$（距离$\frac32$处）。因此，推开球体的力为
$$ \frac{1}{4\pi} \Big( \frac{Q + \frac12}{4} - \frac{\frac12}{(3/2)^2} \Big) = \frac{1}{4\pi} \Big( \frac{Q}{4} - \frac{7}{72} \Big) . $$
它对$Q < \frac{7}{18}$为负。因此，带有少量正电荷的球体会吸引附近的一个正点电荷。
:::

::: check chk:pgn-consequences
1. 在$B(0, 2) \subset \mathbb{R}^3$上的正调和函数在$0$处取值为$1$。它在球面$|x| = 1$上的取值介于哪两个数之间？
2. 设$v$在$x_n > 0$上为调和函数，并在$x_n \ge 0$上连续，且在平面上满足$v = 0$与$|v(x)| \le 1 + |x|$。$v$是什么？
3. 在$\mathbb{R}^3$中求$|x| > 1$上的调和函数，使其在单位球面上为$y_3$，并在无穷远处趋于$0$。
:::
