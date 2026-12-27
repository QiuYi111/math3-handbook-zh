---
title: 答案与解法
---

## 自我检测

::: answer chk:rtsp-opening
1. $h_1 - h_2 = 3$，$h_1 - h_3 = 3$。其他的取值为$0, 0, -3, -3$。所以这两个函数是$\varepsilon_1 - \varepsilon_2$和$\varepsilon_1 - \varepsilon_3$。
2. $[E_{13}, E_{32}] = E_{12}$，和$(\varepsilon_1 - \varepsilon_3) + (\varepsilon_3 - \varepsilon_2) = \varepsilon_1 - \varepsilon_2$。$[E_{13}, E_{21}] = -E_{23}$，和$(\varepsilon_1 - \varepsilon_3) + (\varepsilon_2 - \varepsilon_1) = \varepsilon_2 - \varepsilon_3$。
3. 共有$n(n - 1)$个。加上$\dim H = n - 1$，总和为$(n - 1)(n + 1) = n^2 - 1$。
:::

::: answer chk:rtsp-toral
1. 是的。这个矩阵有三个不同的特征值$1, -1, 0$，所以可以对角化。如果$g$把它变成对角矩阵，那么它的$\operatorname{ad}$在共轭后的矩阵单位中是对角的。所以它的所有倍数都是半单元素。
2. 是的，这个矩阵是上三角矩阵，其对角线元素为$-1, 0, 1$。它有三个不同的特征值，且问题1的论证适用。
3. 是的。对于$x_i \in T_i$，算子$\operatorname{ad}(x_1 + x_2)$在$L_1$上是$\operatorname{ad} x_1$，在$L_2$上是$\operatorname{ad} x_2$。两者均可对角化，因此$x_1 + x_2$是半单的。
:::

::: answer chk:rtsp-weights
1. 乘积$e_ie_j$（$i \leq j$）是权重为$\varepsilon_i + \varepsilon_j$的特征向量。所以当$i < j$时，权重是$2\varepsilon_i$和$\varepsilon_i + \varepsilon_j$，重数都是$1$。
2. $H^* = 0$，所以唯一的权重是 $0$，包含 $V_0 = V$ 和 $L_0 = L$。
3. 在$2 \times 2$分块的各位置上，特征值$z_i - z_j$为$0$；在$E_{13}, E_{23}$上为$3$，在$E_{31}, E_{32}$上为$-3$。权重$0$的重数是$2 + 2 = 4$，来自$E_{12}, E_{21}$加上对角矩阵的两个维度。在$z$处取值为$\pm3$的权重，每一个的重数都是$2$，并且$4 + 2 + 2 = 8$。
:::

::: answer chk:rtsp-cartan
1. 第2步不成立：$C$的维数是$4$，并且包含$\operatorname{diag}(1, -1, 0)$，它是半单的，不在$H$中。第1步和第3步对每个环面的$H$都成立。第4步依赖第2步，而这里$C$含有一个$\mathfrak{sl}_2$的副本，不是幂零的。第5步和第6步依赖第4步。
2. $\mathbb{C}x$是阿贝尔的。对于$u = ax + by$，$[u, x] = -by$属于$\mathbb{C}x$当且仅当$b = 0$成立。因此$N_L(\mathbb{C}x) = \mathbb{C}x$，并且它是卡坦子代数。$\mathbb{C}y$是理想，所以它的正规化子是$L$，它不是卡坦子代数。
3. $t_\alpha = \tfrac16\operatorname{diag}(0, 1, -1)$，因为$6\operatorname{tr}(t_\alpha h) = h_2 - h_3$。所以$\alpha(t_\alpha) = \tfrac16 + \tfrac16 = \tfrac13$。
:::

::: answer chk:rtsp-decomposition
1. $\kappa(x, x) = 0$，因为$\alpha + \alpha = 2\alpha \neq 0$。$\kappa$在整个和上不是$0$，因为对于$L_\alpha$中的$x \neq 0$，存在$y \in L_{-\alpha}$使得$\kappa(x, y) \neq 0$。
2. 部分为$\operatorname{diag}(1, 1, -2) \in H$、$E_{12} \in L_{\varepsilon_1 - \varepsilon_2}$和$2E_{21} \in L_{\varepsilon_2 - \varepsilon_1}$。仅相反的部分成对：$\kappa(x, x) = 6(1 + 1 + 4) + 2 \cdot 6 \cdot 2\operatorname{tr}(E_{12}E_{21}) = 36 + 24 = 60$。
3. 和为$12$。由于$\alpha$，$-\alpha$也是伴随模的一个权，因为$\dim L_{-\alpha} = \dim L_\alpha$，且$-\alpha \neq \alpha$。所以根成对出现。
:::

::: answer chk:rtsp-sl2
1. 不。由于$\dim L_{-\alpha} = 1$，$f_\alpha$是某个向量的倍数，而$[e_\alpha, f_\alpha] = h_\alpha$确定了该倍数。
2. $\kappa(h_\alpha, h_\alpha) = 4\kappa(t_\alpha, t_\alpha)/\kappa(t_\alpha, t_\alpha)^2 = 4/\kappa(t_\alpha, t_\alpha)$。在$\mathfrak{sl}_3$中，这是$4/\tfrac13 = 12$，且$6\operatorname{tr}\operatorname{diag}(1, 1, 0) = 12$。
3. $H^*$的维数为$1$，所以所有根都是某个根$\alpha$的倍数。由@thm:rtsp-dim-one可知$\Phi = \{\alpha, -\alpha\}$，且两个根空间的维数均为$1$。由于$\Phi$张成$H^*$，所以存在根。因此$\dim L = 1 + 2 = 3$。
:::

::: answer chk:rtsp-strings
1. $m = r + q = 3$，所以它是$V(3)$。这些值是$-3, -1, 1, 3$，以及$\beta(h_\alpha) = r - q = 1$。
2. $r - q < 0$，所以$q > r \geq 0$且$q \geq 1$。因此$\beta + \alpha$在此串中。
3. $\alpha_1 - \alpha_2$不在列表中，$\alpha_1 + \alpha_2$在，$\alpha_1 + 2\alpha_2$不在。所以该串为$\alpha_1, \alpha_1 + \alpha_2$，其中$r = 0$，$q = 1$，且$\alpha_1(h_{\alpha_2}) = -1$。
:::

::: answer chk:rtsp-euclidean
1. $h_\beta = \operatorname{diag}(1, 0, -1)$，所以$\langle\alpha, \beta\rangle = \alpha(h_\beta) = 1$。$h_\alpha = \operatorname{diag}(1, -1, 0)$，所以$\langle\beta, \alpha\rangle = 1$。由$(\alpha, \alpha) = (\beta, \beta) = \tfrac13$得$(\alpha, \beta) = \tfrac16$和$\cos\theta = \tfrac12$，所以这个角是$60$度。
2. $\Phi = \{\alpha, -\alpha\}$，且平方和为$4 + 4 = 8$。所以$1/(\alpha, \alpha) = 2$和$(\alpha, \alpha) = \tfrac12$。
3. 两个数都是 $(\alpha, \beta)$ 乘以一个不是 $0$ 的数，因此每个数恰好是 $0$ 当且仅当 $(\alpha, \beta) = 0$。
:::

::: answer chk:rtsp-classical
1. 对于$\mathfrak{so}_6$、$n = 3$和$2n(n - 1) = 12$。对于$\mathfrak{sl}_4$有$4 \cdot 3 = 12$。在两种情况下都满足$\dim H = 3$。两个代数的维数都是$15$。
2. 设$\beta = \varepsilon_1 - \varepsilon_2$和$\alpha = 2\varepsilon_2$。则$\beta + \alpha = \varepsilon_1 + \varepsilon_2$是根，而$\beta + 2\alpha$和$\beta - \alpha = \varepsilon_1 - 3\varepsilon_2$不是。所以$r = 0$、$q = 1$和$r - q = -1$。余根是$a_2$，且$\beta(a_2) = -1$。
3. 利用$1' = 3$和$2' = 4$，它们是$x = E_{14} - E_{23}$和$y = E_{12} - E_{43}$。在$xy$中，乘积是$E_{14}E_{43} = E_{13}$，符号为$-1$，其余的是$0$，因此$xy = -E_{13}$。在$yx$中，唯一的非零乘积是$E_{12}E_{23}$，符号为$-1$，因此$yx = -E_{13}$。所以$[x, y] = 0$。
:::

## 练习题

::: solution exr:rtsp-sl3-roots
我们有 $\varepsilon_1 - \varepsilon_3 = \alpha_1 + \alpha_2$。数值由 $h_1 - h_2 = 4$ 和 $h_2 - h_3 = 1$ 得出。

| 根 | 组合 | 根向量 | 值 |
| --- | --- | --- | --- |
| $\varepsilon_1 - \varepsilon_2$ | $\alpha_1$ | $E_{12}$ | $4$ |
| $\varepsilon_2 - \varepsilon_3$ | $\alpha_2$ | $E_{23}$ | $1$ |
| $\varepsilon_1 - \varepsilon_3$ | $\alpha_1 + \alpha_2$ | $E_{13}$ | $5$ |
| $\varepsilon_2 - \varepsilon_1$ | $-\alpha_1$ | $E_{21}$ | $-4$ |
| $\varepsilon_3 - \varepsilon_2$ | $-\alpha_2$ | $E_{32}$ | $-1$ |
| $\varepsilon_3 - \varepsilon_1$ | $-\alpha_1 - \alpha_2$ | $E_{31}$ | $-5$ |
:::

::: solution exr:rtsp-toral-sl2
1. 子代数$0$是可对角化的（toral）。如果$x \neq 0$是半单的，则它的所有倍数都是半单的且彼此可交换，因此$\mathbb{C}x$是可对角化的（toral）。现在设$T$是可对角化的（toral）。它是阿贝尔的，所以对于$T$中的$x \neq 0$，它位于与$x$可交换的元素空间中。由@ex:rtsp-toral-sl2可知，该空间是$\mathbb{C}x$。因此$T = \mathbb{C}x$，且$x$是半单的。
2. 由@ex:ssla-sl2-types可知，一个不是$0$的元素是半单的，当且仅当它的行列式不是$0$。对于$e + h = \begin{bmatrix} 1 & 1 \\ 0 & -1 \end{bmatrix}$，它是$-1$；对于$e - f = \begin{bmatrix} 0 & 1 \\ -1 & 0 \end{bmatrix}$，它是$1$。所以这两条线是toral的。对于$h + e - f = \begin{bmatrix} 1 & 1 \\ -1 & -1 \end{bmatrix}$，它是$-1 + 1 = 0$，所以这条线不是toral的。
:::

::: solution exr:rtsp-a2-strings
四个根是 $\pm\alpha_1$ 和 $\pm(\alpha_1 + \alpha_2)$。

- $\alpha = \alpha_1$：$\alpha_2 + \alpha_1$是根，$\alpha_2 + 2\alpha_1$和$\alpha_2 - \alpha_1$不是。该串是$\alpha_2, \alpha_2 + \alpha_1$，其中$r = 0$，$q = 1$。由$h_\alpha = \operatorname{diag}(1, -1, 0)$，得$\alpha_2(h_\alpha) = -1$。
- $\alpha = -\alpha_1$：相同的两个根，其中$r = 1$、$q = 0$和$\alpha_2(h_\alpha) = 1$。
- $\alpha = \alpha_1 + \alpha_2$：$\alpha_2 - \alpha = -\alpha_1$是根，$\alpha_2 - 2\alpha$和$\alpha_2 + \alpha$不是。该串是$-\alpha_1, \alpha_2$，其中$r = 1$，$q = 0$。由$h_\alpha = \operatorname{diag}(1, 0, -1)$，得$\alpha_2(h_\alpha) = 0 + 1 = 1$。
- $\alpha = -\alpha_1 - \alpha_2$：相同的两个根，其中$r = 0$、$q = 1$和$\alpha_2(h_\alpha) = -1$。

在所有四种情况下 $r - q = \alpha_2(h_\alpha)$。
:::

::: solution exr:rtsp-tensor-dual
设$e_1^*, e_2^*, e_3^*$为对偶基。在对偶模上$(he_j^*)(v) = -e_j^*(hv)$，所以$e_j^*$的权为$-\varepsilon_j$。因此$e_i \otimes e_j^*$的权为$\varepsilon_i - \varepsilon_j$。这些权是六个函数$\varepsilon_i - \varepsilon_j$，其中$i \neq j$，重数为$1$；以及$0$，重数为$3$，来自$e_1 \otimes e_1^*$、$e_2 \otimes e_2^*$、$e_3 \otimes e_3^*$。它们的和为$6 + 3 = 9$。

伴随模有相同的六个权，重数为$1$，以及$0$，重数为$\dim H = 2$。差别是一个权$0$。它来自标量矩阵：$\mathbb{C}^3 \otimes (\mathbb{C}^3)^* \cong \mathfrak{gl}_3 = \mathfrak{sl}_3 \oplus \mathbb{C}I$。
:::

::: solution exr:rtsp-toral-abelian
设$T$是可对角化的（toral）。如同第一种证明，对于$x \in T$，$\operatorname{ad} x$在$T$上可对角化。如果它在该处不是$0$，则存在$T$中的$y \neq 0$和$a \neq 0$，使得$[x, y] = ay$。

空间$K = \mathbb{C}\operatorname{ad} x + \mathbb{C}\operatorname{ad} y$是$\mathfrak{gl}(L)$的子代数，因为$[\operatorname{ad} x, \operatorname{ad} y] = a\operatorname{ad} y$。它的导出代数是$\mathbb{C}\operatorname{ad} y$，它是阿贝尔的。所以$K$是可解的。由@cor:nsol-triangular可知，存在$L$的一组基，使得$\operatorname{ad} x$和$\operatorname{ad} y$为上三角矩阵。那么$a\operatorname{ad} y$，作为两个上三角矩阵的交换子，其对角线元素为$0$。所以$\operatorname{ad} y$是幂零的。它也是可对角化的，因为$y \in T$。所以$\operatorname{ad} y = 0$和$ay = [x, y] = -(\operatorname{ad} y)(x) = 0$。这与$a \neq 0$和$y \neq 0$矛盾。
:::

::: solution exr:rtsp-additive
设$\varphi : L \otimes V \to V$为具有$\varphi(x \otimes v) = xv$的线性映射。对于$y \in L$，
$$ \varphi(y(x \otimes v)) = \varphi([y, x] \otimes v + x \otimes yv) = [y, x]v + x(yv) = y(xv) = y\varphi(x \otimes v) . $$
所以$\varphi$是模的同态。设$x \in L_\alpha$、$v \in V_\mu$和$h \in H$。则$h(x \otimes v) = \alpha(h)x \otimes v + x \otimes \mu(h)v = (\alpha + \mu)(h)\,x \otimes v$。模的同态将$\alpha + \mu$的权重空间映射到$\alpha + \mu$的权重空间，因为$h\varphi(u) = \varphi(hu)$。所以$xv = \varphi(x \otimes v) \in V_{\mu + \alpha}$。
:::

::: solution exr:rtsp-orthogonality
设$x \in L_\alpha$和$y \in L_\beta$满足$\alpha + \beta \neq 0$。由@prop:rtsp-additive知，$\operatorname{ad} y$将$L_\gamma$映射到$L_{\gamma + \beta}$，且$\operatorname{ad} x \operatorname{ad} y$将$L_\gamma$映射到$L_{\gamma + \alpha + \beta}$，对每一个权重$\gamma$均成立。从其各权重空间的基中选取$L$的一个基。$L_\gamma$的基向量的像位于另一个权重空间，或为$0$，因此其在像中的系数为$0$。所以，$\operatorname{ad} x \operatorname{ad} y$矩阵的所有对角线元素均为$0$，且$\kappa(x, y) = 0$。
:::

::: solution exr:rtsp-sp4
由@ex:lalg-block-shapes可知，$\mathfrak{sp}_4$的元素与$\begin{bmatrix} A & B \\ C & -A^T \end{bmatrix}$关于$B$和$C$对称。所以
$$ x = \begin{bmatrix} a & c & p & q \\ d & b & q & r \\ u & v & -a & -d \\ v & w & -c & -b \end{bmatrix} . $$
有十个参数。$H$由$a$和$b$给出，即$h = \operatorname{diag}(a, b, -a, -b)$，其中包含$\varepsilon_1(h) = a$和$\varepsilon_2(h) = b$。位置$(i, j)$乘以矩阵$h$中元素$i$与$j$的差。

| 参数 | 矩阵 | 根 |
| --- | --- | --- |
| $c$ | $E_{12} - E_{43}$ | $\varepsilon_1 - \varepsilon_2$ |
| $d$ | $E_{21} - E_{34}$ | $\varepsilon_2 - \varepsilon_1$ |
| $p$ | $E_{13}$ | $2\varepsilon_1$ |
| $q$ | $E_{14} + E_{23}$ | $\varepsilon_1 + \varepsilon_2$ |
| $r$ | $E_{24}$ | $2\varepsilon_2$ |
| $u$ | $E_{31}$ | $-2\varepsilon_1$ |
| $v$ | $E_{32} + E_{41}$ | $-\varepsilon_1 - \varepsilon_2$ |
| $w$ | $E_{42}$ | $-2\varepsilon_2$ |

每行中两个位置上的差值都相同。对于$q$，在$(1, 4)$处为$a - (-b)$，在$(2, 3)$处为$b - (-a)$。每个$\operatorname{ad} h$在表的基和$H$的一组基下都是对角的，所以$H$是toral的。这八个函数互不相同且不为$0$，所以与$H$可交换的元素只有$a$和$b$。因此$H$是极大的toral，每个根空间都是其所在行中矩阵所张成的直线。
:::

::: solution exr:rtsp-sln-length
设$\alpha = \varepsilon_i - \varepsilon_j$，有$h_\alpha = E_{ii} - E_{jj}$。对于$\gamma = \varepsilon_k - \varepsilon_l$，数$\gamma(h_\alpha)$是$h_\alpha$中第$k$项减去第$l$项的值。

- 它仅当$\gamma = \alpha$时等于$2$，仅当$\gamma = -\alpha$时等于$-2$。
- 当$k = i$和$l \neq i, j$时，以及当$l = j$和$k \neq i, j$时，它等于$1$。这些是$2(n - 2)$个根。同样地，对于$2(n - 2)$个根，它等于$-1$。
- 当$0$成立时，$k$和$l$均不同于$i$和$j$。这些是$(n - 2)(n - 3)$根。

总数是$2 + 4(n - 2) + (n - 2)(n - 3) = n^2 - n$，这是必然的。平方和是$2 \cdot 4 + 4(n - 2) = 4n$。所以$1/(\alpha, \alpha) = \tfrac14 \cdot 4n = n$。
:::

::: solution exr:rtsp-direct-sum
对于$x_i \in L_i$，算子$\operatorname{ad}(x_1 + x_2)$作用在$L_1$上等于$\operatorname{ad} x_1$，作用在$L_2$上等于$\operatorname{ad} x_2$。因此对于$h_i \in H_i$，元素$h_1 + h_2$是半单的，$H$是环面元。若$x_1 + x_2$与$H$交换，则$x_i$与$H_i$交换，所以由@thm:rtsp-centralizer得$x_i \in C_{L_i}(H_i) = H_i$。因此$C_L(H) = H$。更大的环面子代数会是阿贝尔的，并且包含于$C_L(H)$中，所以$H$是极大的。

对于$\alpha \in \Phi_1$，令$\tilde\alpha \in H^*$为函数$h_1 + h_2 \mapsto \alpha(h_1)$，并以相同方式对$\beta \in \Phi_2$定义$\tilde\beta$。对于$x \in (L_1)_\alpha$，有$[h_1 + h_2, x] = \alpha(h_1)x$。因此这些根空间属于权重$\tilde\alpha$，且$L$是$H$与所有$\tilde\alpha$和$\tilde\beta$对应空间之和。因此$L$的根是函数$\tilde\alpha$和$\tilde\beta$。

$L$ 的 Killing 形式在 $L_1$ 和 $L_2$ 之间是 $0$，因为 $\operatorname{ad} x_1 \operatorname{ad} x_2 = 0$ 在 $L$ 上。在 $L_1$ 上，它是 $L_1$（@prop:kill-ideal-restriction）的 Killing 形式。因此，对于 $\alpha \in \Phi_1$，元素 $t_{\tilde\alpha}$ 是 $t_\alpha \in H_1$：它在 $H_1$ 上取正确的值，并在 $H_2$ 上给出 $0$。所以是 $(\tilde\beta, \tilde\alpha) = \tilde\beta(t_{\tilde\alpha}) = 0$。
:::

::: solution exr:rtsp-compute
包的测试`TestPrint`在`SP(2)`和`SO(5)`上调用`Roots`，并打印每个根在$a_1$和$a_2$上的值，以及其余根的对角线。在`examples`文件夹中用`go test ./A9/roots -run TestPrint -v`运行它。每一对根中一个根的输出如下。负根的余根与之相反。

| 代数 | 在$a_1, a_2$上的值 | 根 | 余根的对角线 | 在$a_1, a_2$中 |
| --- | --- | --- | --- | --- |
| $\mathfrak{sp}_4$ | $2, 0$ | $2\varepsilon_1$ | $1, 0, -1, 0$ | $a_1$ |
| $\mathfrak{sp}_4$ | $0, 2$ | $2\varepsilon_2$ | $0, 1, 0, -1$ | $a_2$ |
| $\mathfrak{sp}_4$ | $1, 1$ | $\varepsilon_1 + \varepsilon_2$ | $1, 1, -1, -1$ | $a_1 + a_2$ |
| $\mathfrak{sp}_4$ | $1, -1$ | $\varepsilon_1 - \varepsilon_2$ | $1, -1, -1, 1$ | $a_1 - a_2$ |
| $\mathfrak{so}_5$ | $1, 0$ | $\varepsilon_1$ | $2, 0, -2, 0, 0$ | $2a_1$ |
| $\mathfrak{so}_5$ | $0, 1$ | $\varepsilon_2$ | $0, 2, 0, -2, 0$ | $2a_2$ |
| $\mathfrak{so}_5$ | $1, 1$ | $\varepsilon_1 + \varepsilon_2$ | $1, 1, -1, -1, 0$ | $a_1 + a_2$ |
| $\mathfrak{so}_5$ | $1, -1$ | $\varepsilon_1 - \varepsilon_2$ | $1, -1, -1, 1, 0$ | $a_1 - a_2$ |

最后一列与@eq:rtsp-classical-coroots一致。对于每个根$\alpha$，值$\alpha(h_\alpha)$为$2$：例如，$2\varepsilon_1$在$a_1$处的值为$2 \cdot 1$，而$\varepsilon_1$在$2a_1$处的值为$2$。
:::

::: solution exr:rtsp-lean
```lean
import Mathlib

open LieAlgebra LieModule

example (K L : Type*) [Field K] [CharZero K] [LieRing L] [LieAlgebra K L]
    [FiniteDimensional K L] [LieAlgebra.IsKilling K L]
    (H : LieSubalgebra K L) [H.IsCartanSubalgebra] [IsTriangularizable K H L]
    (α : Weight K H L) (hα : α.IsNonZero) :
    Module.finrank K (rootSpace H α) = 1 :=
  LieAlgebra.IsKilling.finrank_rootSpace_eq_one α hα
```

`IsKilling`指出 Killing 型非退化。`IsTriangularizable`指出$H$中的元素作用在$L$上时，所有特征值都在$K$中；在$\mathbb{C}$上这是自动成立的。在Mathlib中，`Weight`是有非零权空间的函数，因此`hα`使它成为根。
:::

::: solution exr:rtsp-dim-one
设$e, h, f$为$\alpha$的三元组，且$h = h_\alpha$，并设
$$ P = \mathbb{C}f \oplus H \oplus \bigoplus_{k \geq 1} L_{k\alpha} . $$
*$P$在$\operatorname{ad} e$、$\operatorname{ad} f$和$\operatorname{ad} h$下稳定。* 对于$\operatorname{ad} h$，每个直和项都满足这一点。$\operatorname{ad} e$把$f$映到$h \in H$，把$H$映入$L_\alpha$，把$L_{k\alpha}$映入$L_{(k + 1)\alpha}$。$\operatorname{ad} f$把$f$映到$0$，把$H$映入$\mathbb{C}f$，把$L_\alpha$映入$H$，并对$k \geq 2$把$L_{k\alpha}$映入$L_{(k - 1)\alpha}$。

*迹.* 在$P$上有$\operatorname{ad} h = [\operatorname{ad} e, \operatorname{ad} f]$，所以它的迹是$0$。在直和项$h$上，它分别以数$-2$、$0$和$2k$作用。所以
$$ 0 = -2 + 2\dim L_\alpha + 4\dim L_{2\alpha} + 6\dim L_{3\alpha} + \dots . $$
由于$\dim L_\alpha \geq 1$，我们得到$\dim L_\alpha = 1$，且对$k \geq 2$有$L_{k\alpha} = 0$。这对每个根都成立。因此对整数$k \geq 2$有$k\alpha \notin \Phi$，由@lem:rtsp-root-facts还对$k \leq -2$成立。

*所有复数倍数。* 设$c\alpha \in \Phi$，其中$c \in \mathbb{C}$。则$c \neq 0$。$h_\alpha$在模$L$上的特征值是整数（@cor:ssla-integer-eigenvalues），所以$2c = (c\alpha)(h_\alpha) \in \mathbb{Z}$。对于根$\gamma = c\alpha$，有$\alpha = \tfrac1c\gamma$，因此也有$\tfrac2c \in \mathbb{Z}$。整数$2c$和$2/c$的乘积为$4$，所以$2c \in \{\pm1, \pm2, \pm4\}$。情形$c = \pm2$已被排除。若$c = \pm\tfrac12$，则$\alpha = \pm2\gamma$，而对根$\gamma$这是已排除的情形。所以$c = \pm1$。
:::

::: solution exr:rtsp-string
设$e, h, f$为$\alpha$的三元组。设$a \leq i \leq b$是题中所述的一条轨道，$R$为其根空间之和。由于$L_{\beta + (a - 1)\alpha} = 0$和$L_{\beta + (b + 1)\alpha} = 0$，$R$在$\operatorname{ad} e$和$\operatorname{ad} f$下稳定。因此，$\operatorname{ad} h = [\operatorname{ad} e, \operatorname{ad} f]$在$R$上的迹为$0$。根空间的维数为$1$，所以
$$ 0 = \sum_{i=a}^b (\beta(h) + 2i) = (b - a + 1)(\beta(h) + a + b), \qquad \beta(h) = -(a + b) . $$

*第1部分和第2部分。* 假设有两个不同的串，$a \leq i \leq b$和$a' \leq i \leq b'$，满足$b < a'$。则$a < a'$和$b < b'$，但$a + b = -\beta(h) = a' + b'$。这是矛盾。所以只有一个串。它包含$0$，所以$a = -r$且$b = q$，其中$r, q \geq 0$，并且$\beta(h) = r - q$。

*第3部分。* 设$\alpha + \beta \in \Phi$，所以$q \geq 1$。假设$[e, L_\beta] = 0$。那么对$-r \leq i \leq 0$中所有$L_{\beta + i\alpha}$求和，所得空间在$\operatorname{ad} e$和$\operatorname{ad} f$下稳定。同样的迹论证给出$\beta(h) = r$。但$\beta(h) = r - q$，所以$q = 0$，矛盾。因此$[e, L_\beta]$是直线$L_{\alpha + \beta}$的非零子空间，所以它就等于该直线。
:::

::: solution exr:rtsp-so-odd
设 $L = \mathfrak{so}_{2n+1}$，$V$ 的运算符 $x$ 与 $B(xu, u') + B(u, xu') = 0$。

*像包含于$L$中。* 设$y = \varphi(v \wedge w)$。映射$(v, w) \mapsto y$是双线性的且是交替的，所以$\varphi$在$\Lambda^2V$上有定义。现在$B(yu, u') = B(w, u)B(v, u') - B(v, u)B(w, u')$。交换$u$和$u'$会改变符号，所以$B(yu, u') + B(u, yu') = 0$。

$\varphi$是一个同态。对于$x \in L$，使用$B(w, xu) = -B(xw, u)$：
$$ \begin{aligned} [x, y]u &= x(yu) - y(xu) \\ &= B(w, u)xv - B(v, u)xw + B(xw, u)v - B(xv, u)w \\ &= \varphi(xv \wedge w)u + \varphi(v \wedge xw)u . \end{aligned} $$
所以 $[x, \varphi(v \wedge w)] = \varphi(x(v \wedge w))$。

*$\varphi$是双射。* 对于基向量$e_a$，设$e_{\bar a}$是满足$B(e_a, e_{\bar a}) = 1$的那个，所以$\bar i = i'$，$\overline{i'} = i$，$\bar o = o$。则$\varphi(e_a \wedge e_b) = E_{a\bar b} - E_{b\bar a}$。对于不同的下标对$a \neq b$，这些矩阵线性无关，因为它们占用不同的位置。所以$\varphi$是单射。两个空间的维数都是$n(2n + 1)$，因此$\varphi$是同构。

*根。* $V$的权重是$\varepsilon_i, -\varepsilon_i, 0$，每个权重的重数都是$1$。若$v$和$w$的权重分别是$\mu$和$\nu$，则$v \wedge w$的权重是$\mu + \nu$。所以$\Lambda^2V$的权重是任意两个不同基向量的权重之和。下标对$\varepsilon_i, -\varepsilon_i$给出权重$0$，重数为$n = \dim H$。其余的是$\pm\varepsilon_i \pm \varepsilon_j$（$i < j$）和$\pm\varepsilon_i + 0$，每个各出现一次。所以$\Phi$有$4 \cdot \tfrac12n(n - 1) + 2n = 2n^2$个元素，与表中一致。
:::

::: solution exr:rtsp-nilpotent-cartan
1. $K$作用于商空间$L/K$通过$y(x + K) = [y, x] + K$，该作用是良定义的，因为$[K, K] \subseteq K$。对于$y \in K$，算子$\operatorname{ad} y$在$L$上是幂零的，因为$L$是幂零的。所以$y$在$L/K$上作为幂零算子起作用。由于$L/K \neq 0$，@thm:nsol-engel-common给出一个向量$x + K \neq 0$，所有$y \in K$都将其映射到$0$。这说明$x \notin K$和$[y, x] \in K$对所有$y \in K$成立。因此$x \in N_L(K)$和$x \notin K$。
2. $L$是幂零的，且$N_L(L) = L$。所以$L$是 Cartan 子代数。由第1部分，子代数$K \neq L$不等于它的正规化子，所以它不是一个 Cartan 子代数。在海森堡代数中，令$x = ap + bq + cz$。则$[x, p] = -bz$，它只在$b = 0$时属于$\mathbb{C}p$。所以$N_L(\mathbb{C}p) = \mathbb{C}p \oplus \mathbb{C}z$，它比$\mathbb{C}p$大。
:::

::: solution exr:rtsp-sln-conjugate
1. 每个$x \in T$都是$\mathfrak{sl}_n$中的半单元素，所以它作用在$\mathbb{C}^n$上对应可对角化矩阵（@thm:ssla-preserve-jordan）。由@prop:rtsp-weight-decomposition，$\mathbb{C}^n$有由$T$的公共特征向量组成的基$v_1, \dots, v_n$。把$v_1$乘以一个数，使以这些向量为列的矩阵$P$的行列式为$1$。则对所有$x \in T$，$P^{-1}xP$是对角矩阵，迹为$0$。令$g = P^{-1}$。

2. 映射$x \mapsto gxg^{-1}$是$\mathfrak{sl}_n$的自同构。所以它把极大环面子代数$T$映到极大环面子代数，由第1部分，这个像是包含在$D$中的。由于$D$是环面的，所以$gTg^{-1} = D$且$T = g^{-1}Dg$。

3. 设$x \in K$。由@thm:ssla-abstract-jordan，$\operatorname{ad} x_s$是$\operatorname{ad} x$的可对角化部分。所以它是$\operatorname{ad} x$的多项式（@thm:minp-jordan-chevalley）。它没有常数项：对$x \neq 0$，等式$[x, x] = 0$表明$0$是$\operatorname{ad} x$的特征值，且在$x$这个特征向量上，$\operatorname{ad} x_s$的值是$0$。所以该多项式在$0$处的值是$0$。由于$[x, K] \subseteq K$，我们得到$[x_s, K] \subseteq K$。所以$x_s \in N(K) = K$，且$x_n = x - x_s \in K$。

$K$是幂零的，所以$\operatorname{ad} x$在$K$上也是幂零的。因此$\operatorname{ad} x_s$，作为$\operatorname{ad} x$的不含常数项的多项式，在$K$上是幂零的。它同时也是对角化的。所以$[x_s, K] = 0$。由@prop:rtsp-commuting-toral可知，$x_s$的张成空间$T$是一个托尔子代数。它包含于$K$，且$[T, K] = 0$成立。$T$中的每一个元素都是半单的，并且属于$K$，因此它是自身的$x_s$部分。所以$T$就是$x_s$的集合。

4. 设$\mathbb{C}^n = V_1 \oplus \dots \oplus V_r$为$T$的权重空间分解。由于$K$与$T$可交换，每个$V_i$在$K$作用下稳定。在$V_i$上，每个$x \in K$有一个特征值，即$x_s$的特征值，因为$x_n$是幂零的且与$x_s$可交换。由@cor:nsol-triangular，在每个$V_i$中选取一组基，使得$K$为上三角矩阵。这些基共同构成$\mathbb{C}^n$的一组基。设$\mathfrak{n}$为将每个$V_i$映射到自身的严格上三角矩阵的集合。因此，$x_n \in \mathfrak{n}$对$x \in K$成立，且$K = T \oplus \mathfrak{m}$与$\mathfrak{m} = K \cap \mathfrak{n}$相容。

*$\mathfrak{m} = \mathfrak{n}$.* 代数$\mathfrak{n}$是幂零的。若$\mathfrak{m} \neq \mathfrak{n}$，则由@exr:rtsp-nilpotent-cartan可知存在$y \in \mathfrak{n}$，$y \notin \mathfrak{m}$，满足$[y, \mathfrak{m}] \subseteq \mathfrak{m}$。又$[y, T] = 0$，因为$T$在每个$V_i$上按数乘作用。所以$y \in N(K) = K$且$y \in K \cap \mathfrak{n} = \mathfrak{m}$，矛盾。

*所有$V_i$的维数都是$1$。* 假设$\dim V_i \geq 2$。令$u$为对角矩阵：在$V_i$的前两个基向量处取$1, -1$，其余位置取$0$。它的迹是$0$，它与$T$可交换，且$[u, \mathfrak{n}] \subseteq \mathfrak{n}$。因此$u \in N(K) = K = T \oplus \mathfrak{n}$。但$T \oplus \mathfrak{n}$的元素在$V_i$上的对角元相等，矛盾。

所以$\mathfrak{n} = 0$，且$K = T$是托尔子代数。它是极大的：更大的托尔子代数是阿贝尔的，因此含于$N(K) = K$。由第2部分可知，$K$与$D$共轭。
:::

::: solution exr:rtsp-g2
1. 由于$\beta(h_\alpha) = -3 \neq \pm2$，我们有$\beta \neq \pm\alpha$。设$r - q = \beta(h_\alpha) = -3$为$\beta$沿$\alpha$方向的弦。因此$q \geq 3$，且$\beta + \alpha$、$\beta + 2\alpha$、$\beta + 3\alpha$都是根。函数$\gamma = 3\alpha + \beta$在$h_\beta$处的值为$3 \cdot (-1) + 2 = -1$。由@cor:rtsp-reflection-closed可知，$\gamma + \beta = 3\alpha + 2\beta$是根。根与其相反数成对出现。这给出$12$个函数。它们互不相同，因为$\alpha$与$\beta$线性无关。

2. 由$2(\beta, \alpha)/(\alpha, \alpha) = -3$和$2(\beta, \alpha)/(\beta, \beta) = -1$得$(\beta, \beta) = 3(\alpha, \alpha)$。选取单位使得$(\alpha, \alpha) = 1$成立。则有$(\beta, \beta) = 3$和$(\alpha, \beta) = -\tfrac32$。因此得$\cos\theta = -\tfrac{3}{2\sqrt3} = -\tfrac{\sqrt3}{2}$，且从$\alpha$到$\beta$的角度为$150$度。在坐标系中为$\alpha = (1, 0)$和$\beta = (-\tfrac32, \tfrac{\sqrt3}{2})$。这给出：

| 根 | 向量 | 长度的平方 | 角度 |
| --- | --- | --- | --- |
| $\alpha$ | $(1, 0)$ | $1$ | $0$ |
| $3\alpha + \beta$ | $(\tfrac32, \tfrac{\sqrt3}{2})$ | $3$ | $30$ |
| $2\alpha + \beta$ | $(\tfrac12, \tfrac{\sqrt3}{2})$ | $1$ | $60$ |
| $3\alpha + 2\beta$ | $(0, \sqrt3)$ | $3$ | $90$ |
| $\alpha + \beta$ | $(-\tfrac12, \tfrac{\sqrt3}{2})$ | $1$ | $120$ |
| $\beta$ | $(-\tfrac32, \tfrac{\sqrt3}{2})$ | $3$ | $150$ |

连同其相反向量，每隔$30$度就有一个，共$12$个向量。假设还有另一个根$\gamma$。由@thm:rtsp-dim-one，它不是其中任何一个的倍数。因此它与$12$个根中的某个$\delta$的夹角为$\theta$，且$0 < \theta \leq 15$度。于是
$$ \langle\gamma, \delta\rangle\langle\delta, \gamma\rangle = \frac{4(\gamma, \delta)^2}{(\gamma, \gamma)(\delta, \delta)} = 4\cos^2\theta . $$
左边是一个整数。右边小于$4$，且至少为$4\cos^2 15^\circ = 2 + \sqrt3 > 3.7$。这是矛盾的。所以$\Phi$恰好有$12$个元素。

3. 在$H$上，算子$\operatorname{ad} h$是$0$；在每个维数为$1$的$L_\gamma$上，它是$\gamma(h)$。因此$\dim L = 2 + 12 = 14$，其特征多项式为
$$ \begin{gathered} t^2(t^2 - a^2)(t^2 - b^2)(t^2 - (a + b)^2)(t^2 - (2a + b)^2) \\ {} \cdot (t^2 - (3a + b)^2)(t^2 - (3a + 2b)^2) . \end{gathered} $$
这道题展示了$L$应有的形式。这样的代数是否存在，是另一个事实，第九章会证明。
:::
