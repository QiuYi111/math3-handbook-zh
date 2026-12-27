---
title: 高次形式
---

对于$1$-形式，曲率项是$\operatorname{Ric}$。对于$k$-形式，什么取代了它？相同的证明给出了答案，第4.4节中的曲率算子使其变得易读。

## 曲率项

每个$\Xi \in \Lambda^2 T_pM$在$T_pM$上是反对称映射，并且对微分形式满足乘积法则：
$$ (x \wedge y) w = \langle y, w \rangle x - \langle x, w \rangle y , \qquad (\Xi\omega)(Y_1, \dots, Y_k) = -\sum_j \omega(Y_1, \dots, \Xi Y_j, \dots, Y_k) . $$ {#eq:boch-action}
于是$\langle \Xi w, z \rangle = \langle \Xi, z \wedge w \rangle$。因此@eq:rcur-operator说明：作为$T_pM$和形式的映射，$R(x, y) = \hat{R}(x \wedge y)$。在形式上，$\Xi$也是反对称的，且
$$ (e_a \wedge e_b) \omega = e^a \wedge i_{e_b}\omega - e^b \wedge i_{e_a}\omega , $$ {#eq:boch-basis-action}
因为两边都满足乘积法则，并且在$1$形式上一致。

::: proposition prop:boch-forms (韦它森博克公式对于$k$形式)
对每个$k$形式$\omega$
$$ \Delta_H\omega = \nabla^*\nabla\omega + \mathcal{R}(\omega) , \qquad \mathcal{R}(\omega) = \sum_{i,j} e^i \wedge i_{e_j} \big( R(e_j, e_i)\omega \big) . $$ {#eq:boch-forms}
设$\Xi_\alpha$是$\Lambda^2 T_pM$的一组正交归一基，满足$\hat{R} \, \Xi_\alpha = \lambda_\alpha \Xi_\alpha$。则在$p$处
$$ \langle \mathcal{R}(\omega), \omega \rangle = \sum_\alpha \lambda_\alpha \, |\Xi_\alpha\omega|^2 . $$ {#eq:boch-operator-term}
:::

::: proof
取在$p$处平行的标架。由@lem:boch-d和@eq:boch-codifferential
$$ d\delta\omega = -\sum_{i,j} e^i \wedge i_{e_j} \nabla^2_{ij}\omega , \qquad \delta d\omega = -\sum_{i,j} i_{e_j} \big( e^i \wedge \nabla^2_{ji}\omega \big) . $$
由$i_{e_j}(e^i \wedge \beta) = \delta_{ij}\beta - e^i \wedge i_{e_j}\beta$，第二个和等于$\nabla^*\nabla\omega + \sum e^i \wedge i_{e_j} \nabla^2_{ji}\omega$。利用@eq:boch-commute，两和之和等于@eq:boch-forms。

在$\mathcal{R}(\omega)$中交换$i$和$j$，并取平均值。由@eq:boch-basis-action
$$ \mathcal{R}(\omega) = \tfrac12 \sum_{i,j} (e_i \wedge e_j) \hat{R}(e_j \wedge e_i) \omega = -\sum_{i<j} (e_i \wedge e_j) \hat{R}(e_i \wedge e_j) \omega = -\sum_\alpha \Xi_\alpha \hat{R}(\Xi_\alpha) \omega . $$ {#eq:boch-casimir}
最后一步成立，因为关于$\Lambda^2 T_pM$的正交归一基求和与基的选择无关。因此$\langle \mathcal{R}(\omega), \omega \rangle = -\sum \lambda_\alpha \langle \Xi_\alpha\Xi_\alpha\omega, \omega \rangle$，且$\Xi_\alpha$是反对称的。
:::

对于$k = 1$@eq:boch-forms是@eq:boch-weitzenbock，由@eq:boch-ricci-term。在单位球上$\hat{R} = 1$。则@eq:boch-casimir有一个简单值。对$e^1 \wedge \dots \wedge e^k$应用$e_a \wedge e_b$两次。若$a, b$中恰好有一个属于$1, \dots, k$，结果是$-e^1 \wedge \dots \wedge e^k$。否则，结果是$0$。第一类的有$k(n-k)$对，所以
$$ -\sum_\alpha \Xi_\alpha\Xi_\alpha\omega = k(n-k) \, \omega , \qquad \sum_\alpha |\Xi_\alpha\omega|^2 = k(n-k) \, |\omega|^2 $$ {#eq:boch-sphere-term}
对每一个$k$-形式。所以$\mathcal{R}(\omega) = k(n-k)\omega$在$S^n$上成立。对于$k = 1$，这即是$\operatorname{Ric} = n - 1$。

## 正曲率算子

::: theorem thm:boch-meyer (梅耶；加洛特和梅耶)
设$M$为一个维度为$n$的紧致连通黎曼流形，其曲率算子在任意一点均无负特征值。

1. 每一个调和形式都是平行的。所以 $\dim \mathcal{H}^k(M) \le \binom{n}{k}$ 和 $b_k(M) \le \binom{n}{k}$。
2. 若在某一点所有特征值均为正，则$\mathcal{H}^k(M) = 0$和$b_k(M) = 0$成立于$0 < k < n$。
:::

如同之前一样，关于$b_k$的陈述使用了@thm:boch-hodge中所述的部分。

::: proof
设 $\Delta_H\omega = 0$。将 @eq:boch-forms 与 $\omega$ 取内积并积分。由 @prop:boch-rough 和 @eq:boch-operator-term
$$ \int_M |\nabla\omega|^2 \, dV_g + \int_M \sum_\alpha \lambda_\alpha |\Xi_\alpha\omega|^2 \, dV_g = 0 . $$ {#eq:boch-meyer}
两个被积函数都是 $\ge 0$，所以 $\omega$ 平行，而另一个是 $0$ 处处成立。已知平行形式只需其在一点的值。在第2部分的该点处所有 $\lambda_\alpha > 0$，因此所有 $\Xi_\alpha\omega = 0$ 成立。由 @eq:boch-sphere-term 得到 $k(n-k)|\omega|^2 = 0$ 存在于此点，因而也处处成立。所以 $\omega = 0$ 在此点成立，且处处成立。
:::

这个条件比一个符号$K$更强。对于正交归一$x, y$，我们有$K(x, y) = \langle \hat{R}(x \wedge y), x \wedge y \rangle$。因此$\hat{R} > 0$蕴含$K > 0$。逆命题不成立，复射影空间表明$K > 0$不足以保证第二部分。

::: example ex:boch-cpn (复射影空间)
设$J$为$i$在$\mathbb{C}P^n$、$n \ge 2$的切空间上的乘法运算，具有$1 \le K \le 4$。对于一组正交归一基$e_1, Je_1, \dots, e_n, Je_n$，令$\Omega = \sum e_j \wedge Je_j$和$J(x \wedge y) = Jx \wedge Jy$。曲率算子是
$$ \hat{R}(\xi) = \xi + J\xi + 2 \langle \xi, \Omega \rangle \Omega . $$ {#eq:boch-cpn}
确实 $\langle x \wedge y, \Omega \rangle = \langle Jx, y \rangle$，因此右边得到 $K = 1 + \langle Jx, y \rangle^2 + 2\langle Jx, y \rangle^2$，如 @cor:rcur-cpn所示。由 $a_{xy} = \langle Jx, y \rangle$可知，后两项给出 $a_{xz}a_{yw} - a_{xw}a_{yz} + 2a_{xy}a_{zw}$，其关于 $x, y, w$的循环和为 $0$。所以第一类巴依奇恒等式成立，且 @prop:rcur-sectional-determines给出相等关系。

在$\Lambda^2$上，有$J^2 = 1$。因此$\hat{R}$是$0$，其中$J\xi = -\xi$。例如，取$\xi = e_1 \wedge e_2 - Je_1 \wedge Je_2$时就是这种情况。它有$2$，其中$J\xi = \xi$且$\xi \perp \Omega$，而$2n + 2$在$\Omega$上。对$\mathbb{C}P^2$，特征值为$0, 0, 2, 2, 2, 6$。所以$\hat{R}$只是非负的，尽管$K \ge 1$。

存在一个平行$2$-形式，$\omega(X, Y) = \langle JX, Y \rangle$。映射$[z_0 : z'] \mapsto [z_0 : -z']$是保距变换，且有一个不动点$p$，它保持$\omega$，并在$T_p$上作用为$-1$。因此$(\nabla\omega)_p$，一个在三个向量上的形式，等于$-(\nabla\omega)_p$，且它是$0$。保距群是传递的，所以$\nabla\omega = 0$。幂次$\omega, \omega \wedge \omega, \dots, \omega^n$是平行的，因此是调和的，且$\omega^n \ne 0$。故对$0 \le j \le n$有$b_{2j}(\mathbb{C}P^n) \ge 1$，由@prop:boch-shortest得出。在@thm:boch-meyer下，$\mathbb{C}P^n$上没有度量，$n \ge 2$具有处处非负的曲率算子，并在一点处为正。
:::

第2部分的假设不能弱化为$K > 0$。但可以以另一种方式弱化。Petersen 和 Wink 证明了$b_k = 0$对$1 \le k \le \frac{n}{2}$成立，如果最低$n - k$个特征值之和为正（@exr:boch-lowest）。

::: check chk:boch-forms
1. $\mathcal{R}(\omega)$是什么？用于$k = n$。使用@eq:boch-operator-term。
2. 求 $S^2 \times S^2$ 的调和 $2$-形式。与 @thm:boch-meyer 的上界比较。
3. $S^1 \times S^3$能有@thm:boch-meyer第2部分中那样的度量吗？
:::
