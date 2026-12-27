---
title: 计算
---

本节计算第6.3节中三角复形上的上积，使用@thm:cup-properties的第3部分。

## 环面

取环面的三角复形$T$来自@prop:shom-torus：一个顶点$v$，边$a$、$b$、$c$，以及三角形$\sigma$、$\tau$属于@fig:cup-torus-delta，其中
$$ \begin{gathered} \sigma = [(0,0), (1,0), (1,1)] , \quad (d_0 \sigma, d_1 \sigma, d_2 \sigma) = (b, c, a) , \\ \tau = [(0,0), (0,1), (1,1)] , \quad (d_0 \tau, d_1 \tau, d_2 \tau) = (a, c, b) . \end{gathered} $$
所以 $\partial \sigma = \partial \tau = a + b - c$。对于一个 $2$-单纯形，前一条边是 $d_2$，后一条边是 $d_0$。$\sigma$的前边和后边分别是 $a$ 和 $b$，而 $\tau$的前边和后边分别是 $b$ 和 $a$。

::: figure fig:cup-torus-delta {fig=g5-cup-torus-delta width=0.8}
托勒斯的德尔塔复形是一个正方形，其对边被粘合，并且包含对角线 $c$。余循环 $\alpha = a^* + c^*$画成一条竖直曲线 $A'$，穿过 $a$ 和 $c$ 各一次，而避开 $b$。余循环 $\beta = b^* + c^*$ 是一条水平曲线 $B'$。在每个三角形中，实线箭头标记前边，由杯积的第一个因子读取，虚线箭头标记后边，由第二个因子读取。
:::

::: proposition prop:cup-torus (环面的环) {lean="none: the statement uses singular cohomology, which Mathlib does not have"}
设$\alpha, \beta \in H^1(T)$是对应于环路$a$和$b$的对偶基，设$\gamma \in H^2(T)$是具有$\gamma [T] = 1$的生成元，其中$[T] = [\sigma - \tau]$生成$H_2(T)$。则
$$ \alpha \smile \alpha = \beta \smile \beta = 0 , \qquad \alpha \smile \beta = \gamma = - \beta \smile \alpha . $$ {#eq:cup-torus}
:::

::: proof
余弦$a^* + c^*$在$a + b - c$处的值为$1 - 1 = 0$，因此它是一个上余循环。它在$a$处为$1$，在$b$处为$0$，因此它通过@prop:coh-free-case表示$\alpha$。同样地，$\beta = [b^* + c^*]$。由@eq:cup-cup、$(\varphi \smile \psi)(\sigma) = \varphi(a) \psi(b)$和$(\varphi \smile \psi)(\tau) = \varphi(b) \psi(a)$。利用$\varphi$、$\psi$在$\{ a^* + c^*, b^* + c^* \}$中，这得到
$$ (a^* + c^*) \smile (b^* + c^*) = \sigma^* , \qquad (b^* + c^*) \smile (a^* + c^*) = \tau^* , $$
而两个平方数的值为$0$。由于$\sigma^*(\sigma - \tau) = 1$，所以$[\sigma^*] = \gamma$。由于$\delta c^* = - \sigma^* - \tau^*$，$\tau^*$所属的类为$- \gamma$。
:::

值$(\alpha \smile \beta)[T] = 1$有图像。曲线$A'$和$B'$在三角形$\sigma$内的一个点相交，其中$\alpha$表示前边$a$，$\beta$表示后边$b$（@fig:cup-intersection）。第11章对此作了精确说明：cup积与曲线的相交是互为对偶的。

::: figure fig:cup-intersection {fig=g5-cup-intersection width=0.85}
环面上的杯积即曲线相交。（a）正方形上的曲线$A'$和$B'$，它们在一个点相交。（b）空间环面上的同样两条曲线：经线与纬线交于一点。数字$(\alpha \smile \beta)[T] = 1$计入该点。
:::

## 射影平面与克莱因瓶

在$\mathbb{Z}$上，次数为$1$的类在$\mathbb{R}P^2$和克莱因瓶上几乎不提供信息：$H^1(\mathbb{R}P^2) = 0$，而$H^1(K) \cong \mathbb{Z}$由$\varphi = a^* + c^*$生成，且在上链上$\varphi \smile \varphi = 0$。用$\mathbb{Z}/2$作系数时，类更多，其中有些类的平方不为$0$。

::: example ex:cup-rp2 (射影平面)
取$\mathbb{R}P^2$的三角复形@prop:shom-rp2，其中$\partial \sigma = b - a + c$、$\partial \tau = a - b + c$。两个三角形的前边都是$c$；后边对$\sigma$是$b$，对$\tau$是$a$。由@eq:coh-rp2-delta之后的计算，$H^1(\mathbb{R}P^2; \mathbb{Z}/2)$由$\alpha = [a^* + c^*]$生成。另外，$H^2(\mathbb{R}P^2; \mathbb{Z}/2) \cong \mathbb{Z}/2$，其中上边界为$0$和$\sigma^* + \tau^*$。于是
$$ (a^* + c^*) \smile (a^* + c^*) = 0 \cdot \sigma^* + 1 \cdot \tau^* = \tau^* , $$
因为因子在$\sigma$上分别读作$c$和$b$，在$\tau$上分别读作$c$和$a$。上链$\tau^*$不是上边界。所以$\alpha \smile \alpha \ne 0$（@fig:cup-rp2），而$H^*(\mathbb{R}P^2; \mathbb{Z}/2)$的基为$1$、$\alpha$、$\alpha^2$。
:::

::: figure fig:cup-rp2 {fig=g5-cup-rp2 width=0.85}
$\mathbb{R}P^2$上的平方$\alpha^2$。（a）三角复形，上循环$a^* + c^*$画成一条曲线。（b）把射影平面看成圆盘，圆盘边缘的对径点粘在一起。类$\alpha$与一条射影直线对偶，两条射影直线交于一点。所以模$2$有$\alpha^2 \ne 0$。
:::

::: example ex:cup-klein (克莱因瓶)
取$K$的三角复形@prop:shom-klein，其中$\partial \sigma = b - a + c$和$\partial \tau = a - c + b$。前边和后边：对$\sigma$是$c$和$b$，对$\tau$是$b$和$a$。模$2$后，每条边的上边界为$\sigma^* + \tau^*$，所以$\alpha = [a^* + c^*]$和$\beta = [b^* + c^*]$是$H^1(K; \mathbb{Z}/2)$的一组基。在$H^2(K; \mathbb{Z}/2) \cong \mathbb{Z}/2$中，类$[\sigma^*]$和$[\tau^*]$相等，并且生成它。像环面那样读取边，得到
$$ \alpha^2 = 0 , \qquad \alpha \beta = \sigma^* , \qquad \beta \alpha = \tau^* , \qquad \beta^2 = \sigma^* . $$
所以以$\alpha$、$\beta$为基，杯积$H^1 \times H^1 \to H^2$的矩阵是$\left( \begin{smallmatrix} 0 & 1 \\ 1 & 1 \end{smallmatrix} \right)$。模$2$的环面的矩阵是$\left( \begin{smallmatrix} 0 & 1 \\ 1 & 0 \end{smallmatrix} \right)$，且每个$x \in H^1(T; \mathbb{Z}/2)$都满足$x^2 = 0$，因为$(s \alpha + t \beta)^2 = 2 s t \gamma = 0$。在$K$上，类$\beta$满足$\beta^2 \ne 0$。
:::

## 楔和

设$x_0 \in X$和$y_0 \in Y$为点，使得$(X, \{ x_0 \})$和$(Y, \{ y_0 \})$是良配对。设$i_X \colon X \to X \vee Y$和$i_Y$为包含映射，设$r_X \colon X \vee Y \to X$为将$Y$映射到$x_0$的映射，$r_Y$则将$Y$映射到相同目标。

::: proposition prop:cup-wedge (楔和的环) {lean="none: the statement uses singular cohomology, which Mathlib does not have"}
对于$n \ge 1$，映射$(a, b) \mapsto r_X^* a + r_Y^* b$是同构$H^n(X; R) \oplus H^n(Y; R) \to H^n(X \vee Y; R)$，其逆映射为$(i_X^*, i_Y^*)$。对于$a \in H^p(X; R)$和$b \in H^q(Y; R)$，具有$p, q \ge 1$，
$$ r_X^* a \smile r_Y^* b = 0 . $$
所以在次数$n \ge 1$上，$X \vee Y$的环是$X$的环与$Y$的环的乘积。
:::

::: proof
包含映射给出自由链复形之间的链映射$C_\bullet(X, x_0) \oplus C_\bullet(Y, y_0) \to C_\bullet(X \vee Y, x_0)$。由@eq:exc-wedge，它在同调上是同构，所以由@cor:coh-quasi-iso，它在上同调上也是同构。对$n \ge 1$，由配对序列，配对$(Z, \text{point})$的相对群等于绝对群。所以对$n \ge 1$，$(i_X^*, i_Y^*)$是同构。现$r_X i_X$是恒等映射，$r_X i_Y$是常值映射，所以它在次数$n \ge 1$上诱导出$0$。因此$(i_X^*, i_Y^*)$把$r_X^* a + r_Y^* b$映到$(a, b)$，它就是逆映射。对乘积，$i_X^*(r_X^* a \smile r_Y^* b) = a \smile (r_Y i_X)^* b = 0$；同样，乘积$i_Y^*$的值为$0$。由于$(i_X^*, i_Y^*)$在次数$p + q$上是单射，乘积为$0$。
:::

::: proposition prop:cup-torus-not-wedge (环面不是楔和) {lean="none: the statement uses singular cohomology, which Mathlib does not have"}
环面$T^2$与$W = S^1 \vee S^1 \vee S^2$的上同调群同构，但二者不同伦等价。对任意系数环$R \ne 0$，每个两个次数$1$类的乘积在$H^*(W; R)$中为$0$，在$H^*(T^2; R)$中则不然。
:::

::: proof
由@prop:cup-wedge两次应用可知，每个次数为$1$的$W$上的类与$r_1^* x + r_2^* y$上的两个圆的$x, y$相乘。来自不同分量的类的乘积是$0$，且$x \smile x' \in H^2(S^1; R) = 0$。因此所有次数为$1$的$W$上的类的乘积都消失。在环面$\alpha \smile \beta = \gamma$上由@eq:cup-torus可知，根据@thm:cup-properties第4部分，$\alpha$、$\beta$、$\gamma$在$R$上的像也满足此性质。由于$H_1(T^2)$是自由的，@thm:coh-uct给出$H^2(T^2; R) \cong \operatorname{Hom}(H_2(T^2), R) \cong R$，而$\gamma$的像在$[T]$上的值为$1$，因此它不是$0$。若存在同伦等价$W \to T^2$，则会诱导出环的同构（@thm:cup-properties），并将$\alpha \smile \beta \ne 0$映射为两个次数为$1$的$W$上的类的乘积，该乘积是$0$。
:::

## 亏格为 g 的曲面

设$M_g$是字为$a_1 b_1 a_1^{-1} b_1^{-1} \cdots a_g b_g a_g^{-1} b_g^{-1}$（@prop:svk-surfaces）的曲面，有一个顶点、从$a_i$到$b_i$的$2 g$个环，以及一个$2$-胞腔。在$P$边形$4 g$中，从第一个角向各块$a_i b_i a_i^{-1} b_i^{-1}$相接的角引出$g - 1$条对角线。它们把$P$分成$g$个多边形$P_1, \ldots, P_g$，其中$b_i$带有块$a_i$和$P_i$。在$M_g$中，每条对角线都是顶点处的环。把所有对角线缩到该顶点，$P_i$变为环面的方形$T_i$，并得到商映射
$$ q \colon M_g \to T_1 \vee \cdots \vee T_g $$
它在环$a_i$和$b_i$上是恒等映射（@fig:cup-genus-two）。

::: figure fig:cup-genus-two {fig=g5-cup-genus-two width=0.95}
亏格为$2$的曲面$M_2$。（a）八边形，其字为$a_1 b_1 a_1^{-1} b_1^{-1} a_2 b_2 a_2^{-1} b_2^{-1}$，对角线把它切成$P_1$和$P_2$。（b）曲面上的曲线，表示类$\alpha_1, \beta_1, \alpha_2, \beta_2$，正如$A'$和$B'$在@fig:cup-torus-delta中表示$\alpha$和$\beta$。$\alpha_i$和$\beta_i$的曲线交于一点，不同柄上的曲线不相交。所以$\alpha_i \beta_i$是生成元，两个不同曲线的其他乘积为$0$。
:::

::: proposition prop:cup-surfaces (曲面的环) {lean="none: the statement uses singular cohomology, which Mathlib does not have"}
设$\alpha_1, \beta_1, \ldots, \alpha_g, \beta_g \in H^1(M_g)$是与环$a_1, b_1, \ldots, a_g, b_g$对偶的基，设$\gamma \in H^2(M_g)$是满足$\gamma [M_g] = 1$的生成元。则
$$ \alpha_i \beta_i = \gamma = - \beta_i \alpha_i , $$
其余两个基元素的乘积都是$0$。所以杯积在$H^1(M_g)$上的矩阵是分块矩阵，对角线上有$g$个块$\left( \begin{smallmatrix} 0 & 1 \\ -1 & 0 \end{smallmatrix} \right)$。
:::

::: proof
给$M_g$构造一个结构：它有$g$个胞腔$P_i$，并把对角线作为额外的边。链$P_1 + \cdots + P_g$是一个胞腔循环，因为每条对角线都位于两个$P_i$上，且符号相反，每个字母如@prop:cell-surfaces所示相互抵消。它的系数是$1$，因此它生成$H_2(M_g) \cong \mathbb{Z}$，且它是$[M_g]$。映射$q$把$P_i$映到$T_i$的一个$2$-胞腔上，所以$q_* [M_g] = [T_1] + \cdots + [T_g]$。

设$r_i$是从楔和到$T_i$的映射，它把其余环面收缩掉。设$\alpha$、$\beta$、$\gamma_T$分别是@prop:cup-torus中相应类的代表。类$q^* r_i^* \alpha$在$a_i$上为$1$，在其他回路上为$0$，所以它是$\alpha_i$。同样有$q^* r_i^* \beta = \beta_i$。另外$(q^* r_i^* \gamma_T)[M_g] = \gamma_T [T_i] = 1$，所以$q^* r_i^* \gamma_T = \gamma$。由自然性和@eq:cup-torus，有$\alpha_i \beta_i = q^* r_i^* (\alpha \beta) = \gamma$和$\alpha_i^2 = \beta_i^2 = 0$。对于$i \ne j$，由$T_i$和$T_j$各取一个类，它们的乘积在楔和上由@prop:cup-wedge可知为$0$，它在$q^*$下的像也是如此。
:::

## 用计算机计算乘积

有限Δ复形是一列单纯形及其面的列表。在每一维$n$中，单纯形编号为$0, \ldots, c_n - 1$，一个余链是一个长度为$c_n$的向量。

::: algorithm alg:cup-aw (两个余链的杯积)
1. 输入：一个Δ复形，一个$p$-余链$\varphi$，一个$q$-余链$\psi$，以及一个模数$m$，其中$m = 0$表示$\mathbb{Z}$
2. 对每个$(p + q)$-单纯形$x$，先应用$d_{p+q}$求出其前面$f = d_{p+1} \cdots d_{p+q} x$，再求出其后面$b = d_0^{\, p} x$
3. 设 $\xi(x) = \varphi(f) \, \psi(b)$，对 $m$取模
4. 返回$(p+q)$-余链$\xi$
:::

::: algorithm alg:cup-table (一阶上同调的杯积矩阵)
1. 输入：一个维数为$2$的Δ复形和一个素数$\ell$
2. 计算余边界矩阵$\delta_0$、$\delta_1$模$\ell$，以及次数为$1$的余循环$\alpha_1, \ldots, \alpha_r$，使其类构成$H^1$的一组基
3. 若$\delta_1$的余核维数为$\ne 1$，则停止；否则选取一个$2$-余链$\omega$，使其类生成$H^2$
4. 对于每一对$(i, j)$，通过@alg:cup-aw计算$\alpha_i \smile \alpha_j$，并求解模$\ell$的线性方程组得到其类$t_{i j} [\omega]$。
5. 返回矩阵 $(t_{i j})$
:::

`examples/G5/cup/cup.go`中的函数`Cup`和`Table`分别实现这两个算法，`FromFacets`构建一个有序单纯复形。

::: check chk:cup-computations
1. 用@eq:cup-torus计算$H^2(T)$中的$(\alpha + \beta) \smile (\alpha - \beta)$和$(\alpha + \beta)^2$。
2. 在系数为$\mathbb{Z}$的克莱因瓶上，证明对余链有$\varphi \smile \varphi = 0$，其中$\varphi = a^* + c^*$。
3. 设 $X = S^1 \vee S^2$。描述环 $H^*(X)$。
:::
