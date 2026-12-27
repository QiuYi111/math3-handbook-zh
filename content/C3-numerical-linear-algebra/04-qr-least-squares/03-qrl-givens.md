---
title: Givens 旋转
---

反射能一次把一整列变为零。有时只需消去一个元素，因为其余元素已经为零。这时在由两个坐标张成的平面内旋转即可，所需代价与列长无关。

## 旋转

::: definition def:qrl-givens (Givens 旋转)
设 $1 \le i < k \le m$，设 $c$ 和 $s$ 为实数，且满足 $c^{2} + s^{2} = 1$。**Givens 旋转** $G(i, k)$ 是阶数为 $m$ 的单位矩阵，其第 $i$ 行和第 $k$ 列的元素被替换为
$$ \begin{pmatrix} g_{ii} & g_{ik} \\ g_{ki} & g_{kk} \end{pmatrix} = \begin{pmatrix} c & s \\ -s & c \end{pmatrix} . $$
:::

乘积$G(i, k) A$只改变矩阵$A$的第$i$行和第$k$行。第$i$行变为$c$倍的第$i$行加$s$倍的第$k$行，第$k$行变为$-s$倍的第$i$行加$c$倍的第$k$行。每列需要$6$次浮点运算。该矩阵是正交的，因为第$i$行和第$k$行正交归一，其余行取自$I$。对于一对数$(a, b) \ne (0, 0)$，选择
$$ r = \pm \sqrt{a^{2} + b^{2}} , \qquad c = \frac{a}{r} , \qquad s = \frac{b}{r} $$ {#eq:qrl-givens-cs}
给出$\begin{pmatrix} c & s \\ -s & c \end{pmatrix} \begin{pmatrix} a \\ b \end{pmatrix} = \begin{pmatrix} r \\ 0 \end{pmatrix}$，因为$c a + s b = (a^{2} + b^{2})/r = r$和$-s a + c b = (-b a + a b)/r = 0$。代入$(a, b) = (3, 4)$，可得$c = \tfrac35$、$s = \tfrac45$和$r = 5$。

一个旋转和一个反射都能把$(3, 4)$变成$(5, 0)$，但它们是不同的映射。反射$\begin{pmatrix} 0.6 & 0.8 \\ 0.8 & -0.6 \end{pmatrix}$的镜面与$(-1, 2)$正交，其行列式为$-1$，会反转平面的定向。旋转的行列式为$c^{2} + s^{2} = 1$，保持定向。

## 计算 c 和 s 时避免溢出

公式@eq:qrl-givens-cs对$a$和$b$求平方。在双精度下，当$\lvert a \rvert > 1.3 \cdot 10^{154}$时$a^{2}$会溢出，当$\lvert a \rvert < 1.5 \cdot 10^{-162}$时会下溢为0，即使$r$是正规数。解决办法是先除以较大的数。

::: algorithm alg:qrl-givens (一个不会溢出的吉文斯旋转)
1. 如果 $b = 0$：返回 $c = 1$，$s = 0$，$r = a$
2. 如果 $\lvert b \rvert > \lvert a \rvert$：
3. | $t \leftarrow a/b$, $\tau \leftarrow \operatorname{sign}(b) \sqrt{1 + t^{2}}$, $s \leftarrow 1/\tau$, $c \leftarrow t/\tau$, $r \leftarrow b \tau$
4. 否则：
5. | $t \leftarrow b/a$, $\tau \leftarrow \operatorname{sign}(a) \sqrt{1 + t^{2}}$, $c \leftarrow 1/\tau$, $s \leftarrow t/\tau$, $r \leftarrow a \tau$
:::

::: proposition prop:qrl-givens-safe (旋转是安全的)
在精确运算中，@alg:qrl-givens返回$c$、$s$和$r$，满足$c^{2} + s^{2} = 1$和$\begin{pmatrix} c & s \\ -s & c \end{pmatrix} \begin{pmatrix} a \\ b \end{pmatrix} = \begin{pmatrix} r \\ 0 \end{pmatrix}$，并且$\lvert r \rvert = \sqrt{a^{2} + b^{2}}$。每个中间量的绝对值不超过2或不超过$\lvert r \rvert$。因此，在浮点运算中，只要$r$不溢出，就不会有中间结果溢出。
:::

::: proof
考虑$\lvert b \rvert > \lvert a \rvert$的情形；另一种情形只需互换$a$和$b$，而$b = 0$的情形是直接的。于是$\lvert t \rvert < 1$，所以$1 \le \lvert \tau \rvert < \sqrt{2}$，$s = 1/\tau$和$c = t/\tau$的大小都不超过1，并且$c^{2} + s^{2} = (t^{2} + 1)/\tau^{2} = 1$。接着，$r = b \tau$满足$r^{2} = b^{2} (1 + a^{2}/b^{2}) = a^{2} + b^{2}$。最后$c a + s b = (t a + b)/\tau = (a^{2}/b + b)/\tau = b \tau^{2}/\tau = r$，并且$-s a + c b = (-a + t b)/\tau = 0$。中间量$t$、$1 + t^{2}$、$\tau$、$s$和$c$的绝对值都不超过2，并且$r$。
:::

当$\lvert a \rvert \ll \lvert b \rvert$时，商$t$会下溢。这没有危害：$c$此时非常小，其绝对误差小于最小正规数。函数`Givens`按此算法执行。对于$(3, 4)$，检验`TestGivens`在双精度下得到$c = 0.6$、$s = 0.8$和$r = 5$。对于$(3 \cdot 10^{200}, 4 \cdot 10^{200})$，公式@eq:qrl-givens-cs给出$r = +\infty$，而`Givens`返回$r = 4.9999999999999995 \cdot 10^{200}$，比$5 \cdot 10^{200}$小一个末位单位。对于$(3 \cdot 10^{-200}, 4 \cdot 10^{-200})$，该公式给出$r = 0$，因为两个平方都下溢，而`Givens`返回$5 \cdot 10^{-200}$。

## 用旋转实现QR分解

在主项意义下，旋转在$3 m n^{2} - n^{3}$次浮点运算内把满$m \times n$矩阵化为三角形，比Householder QR多一半。当对角线以下大部分元素已经为零时，比如Hessenberg矩阵（第7章的QR算法正是在这种形式上工作），旋转就值得使用。

用旋转$k$对$n$阶上Hessenberg矩阵$H$做分解时，旋转作用于第$k$行和第$k + 1$行，使元素$(k + 1, k)$变为零：
$$ G_{n - 1} \cdots G_2 G_1 H = R , \qquad H = G_1^{\mathsf T} G_2^{\mathsf T} \cdots G_{n - 1}^{\mathsf T} R = Q R . $$ {#eq:qrl-hessenberg-qr}
旋转$k$花费$6 (n - k + 1)$次浮点运算，因此主项意义下分解花费$3 n^{2}$次浮点运算，而满矩阵的Householder QR花费$\tfrac43 n^{3}$次。函数`HessenbergQR`返回$R$和各对$(c_k, s_k)$。测试`TestHessenbergQR`用7次旋转分解一个8阶随机Hessenberg矩阵，得到$\lVert H - Q R \rVert_F / \lVert H \rVert_F = 1.7 \cdot 10^{-16}$。

乘积$R Q = R G_1^{\mathsf T} \cdots G_{n - 1}^{\mathsf T}$仍是上Hessenberg矩阵。右边的旋转$G_k^{\mathsf T}$作用于第$k$列和第$k + 1$列，因此只能在位置$(k + 1, k)$产生非零元。这就是第7章QR算法的一步，在Hessenberg矩阵上需$O(n^{2})$次浮点运算。

::: check chk:qrl-givens
1. 用@alg:qrl-givens求$(a, b) = (-1, 1)$对应的$c$、$s$和$r$。
2. 为什么无论行数是多少，每列的$G(i, k) A$都需要$6$次浮点运算？
3. 一个反射和一个旋转都能把$(3, 4)$变成$(5, 0)$。它们的行列式各是多少？
:::
