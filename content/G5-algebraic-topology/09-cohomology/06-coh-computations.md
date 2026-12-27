---
title: 计算
---

本节计算射影空间、克莱因瓶、透镜空间以及同调自由的空間的上同调。

## 实射影空间

::: proposition prop:coh-rpn (实射影空间的上同调) {lean="none: the statement uses singular cohomology, which Mathlib does not have"}
设$n \ge 1$。整系数情形下，
$$ H^k(\mathbb{R}P^n) \cong \begin{cases} \mathbb{Z} & k = 0, \text{ or } k = n \text{ odd} , \\ \mathbb{Z}/2 & k \text{ even}, \ 0 < k \le n , \\ 0 & \text{otherwise} . \end{cases} $$ {#eq:coh-rpn}
在$\mathbb{Z}/2$中有$H^k(\mathbb{R}P^n; \mathbb{Z}/2) \cong \mathbb{Z}/2$（$0 \le k \le n$），而对$k > n$有$0$。
:::

::: proof
取@prop:cw-projective的CW结构，每个维度$0 \le k \le n$有一个胞腔。由@prop:cell-rpn，其细胞边界$d_k$在偶数$k$时为$\pm 2$，在奇数$k$时为$0$。符号不影响群，所以取它们为$+$。余边界$\delta^k$是$d_{k+1}$的转置，所以在奇数$k < n$时为$2$，在偶数$k$时以及$k = n$时为$0$。细胞上链复形是
$$ \mathbb{Z} \xrightarrow{0} \mathbb{Z} \xrightarrow{2} \mathbb{Z} \xrightarrow{0} \mathbb{Z} \xrightarrow{2} \cdots \to \mathbb{Z} , $$
最后一组在度数$n$处。在度数$0$处，核是$\mathbb{Z}$。对偶数$k$且$0 < k \le n$，核是$\mathbb{Z}$，$\delta^{k-1}$的像是$2 \mathbb{Z}$，所以$H^k \cong \mathbb{Z}/2$。对奇数$k < n$，映射$\delta^k$是单射，所以$H^k = 0$。对奇数$k = n$，核是$\mathbb{Z}$，$\delta^{n-1} = 0$的像是$0$，所以$H^n \cong \mathbb{Z}$。系数取$\mathbb{Z}/2$时，每个映射$\delta^k$都是$0$或$2 = 0$，所以每个群都是$\mathbb{Z}/2$。由@prop:coh-cellular，这些就是奇异群。
:::

万有系数定理从同调得到同样的群（@fig:coh-rpn-table）：$H_0 = \mathbb{Z}$，对奇数$k < n$有$H_k = \mathbb{Z}/2$，对奇数$n$有$H_n = \mathbb{Z}$，其余为$0$。

::: figure fig:coh-rpn-table {fig=g5-coh-rpn-table width=0.9}
(a) 中的$H^k(\mathbb{R}P^n)$组和(b)中的$H^k(\mathbb{R}P^n; \mathbb{Z}/2)$组，按$1 \le n \le 6$行和$0 \le k \le 6$列排列。在(a)中，$\mathbb{Z}/2$组位于偶数度，当$n$为奇数时，一个$\mathbb{Z}$组位于顶层。在(b)中，每个含有$k \le n$的格子包含$\mathbb{Z}/2$。
:::

## 克莱因瓶

取第6.3节的克莱因瓶$K$的Delta复形（@prop:shom-klein）。它有一个顶点$v$，三条边$a$、$b$、$c$和两个三角形，满足
$$ \partial \sigma = b - a + c , \qquad \partial \tau = a - c + b , \qquad \partial a = \partial b = \partial c = 0 . $$ {#eq:coh-klein-boundary}
$v^*$的余边界是$0$，因为每条边的起点和终点都是$v$。@eq:coh-klein-boundary的对偶给出
$$ \delta a^* = - \sigma^* + \tau^* , \qquad \delta b^* = \sigma^* + \tau^* , \qquad \delta c^* = \sigma^* - \tau^* . $$
所以 $H^0(K) \cong \mathbb{Z}$。余链 $x a^* + y b^* + z c^*$ 的上边缘是 $(-x + y + z) \sigma^* + (x + y - z) \tau^*$。当 $y + z = x$ 且 $x + y = z$ 时，它就是上循环。将两个方程相加得 $2 y = 0$，所以 $y = 0$ 且 $z = x$。上循环都是 $\varphi = a^* + c^*$ 的倍数（@fig:coh-klein）。在第 $1$ 次上没有上边缘，所以 $H^1(K) \cong \mathbb{Z}$，由 $\varphi$ 生成。在第 $2$ 次上，上边缘由 $\tau^* - \sigma^*$ 和 $\sigma^* + \tau^*$ 张成，并且包含 $\delta b^* - \delta a^* = 2 \sigma^*$。它们构成指数为 $2$ 的子群，所以 $H^2(K) \cong \mathbb{Z}/2$，由 $\sigma^*$ 的类生成。

同调群是$H_1(K) \cong \mathbb{Z} \oplus \mathbb{Z}/2$和$H_2(K) = 0$。万有系数定理给出$H^1(K) \cong \operatorname{Hom}(\mathbb{Z} \oplus \mathbb{Z}/2, \mathbb{Z}) \cong \mathbb{Z}$和$H^2(K) \cong \operatorname{Ext}(\mathbb{Z} \oplus \mathbb{Z}/2, \mathbb{Z}) \cong \mathbb{Z}/2$，结果相同。

::: figure fig:coh-klein {fig=g5-coh-klein width=0.9}
克莱因瓶可看作一个正方形，其边被粘合，沿对角线$c$剪开得到三角形$\sigma$和$\tau$。（a）余循环$\varphi = a^* + c^*$，画成一条穿过$a$和$c$一次、避开$b$的曲线。它不是上边界，因为其在循环$a$上的值为$1$。（b）余链$\sigma^*$。它是一个余循环，不是上边界，但它的两倍是上边界$\delta b^* - \delta a^*$。
:::

## 透镜空间

透镜空间$L(m, r)$有一个 CW 结构，在维度 $0, 1, 2, 3$ 中各有一个胞腔（@prop:cw-lens）。第 8.4 节计算了它的胞腔边缘算子：$d_1 = 0$、$d_2 = m$和$d_3 = 0$。所以胞腔上链复形是
$$ \mathbb{Z} \xrightarrow{0} \mathbb{Z} \xrightarrow{m} \mathbb{Z} \xrightarrow{0} \mathbb{Z} , $$
并且
$$ H^0(L(m, r)) \cong \mathbb{Z} , \quad H^1(L(m, r)) = 0 , \quad H^2(L(m, r)) \cong \mathbb{Z}/m , \quad H^3(L(m, r)) \cong \mathbb{Z} . $$ {#eq:coh-lens}
同调是$\mathbb{Z}, \mathbb{Z}/m, 0, \mathbb{Z}$，而@eq:coh-uct-z给出相同的群。对于$m = 2$，这是$\mathbb{R}P^3 = L(2, 1)$，如@eq:coh-rpn所示。这些群与$r$无关。

## 当同调是自由的时候

::: proposition prop:coh-free-case (具有自由同调的空间) {lean="none: the statement uses singular cohomology, which Mathlib does not have"}
设$X$为一个空间，使得每个$H_n(X)$都是有限秩的$b_n$。则对每个阿贝尔群$G$和每个$n$，
$$ H^n(X; G) \cong \operatorname{Hom}(H_n(X), G) \cong G^{b_n} . $$
如果$z_1, \dots, z_{b_n}$是循环，它们的类构成$H_n(X)$的一组基，那么存在上循环$\varphi_1, \dots, \varphi_{b_n}$，当$i = j$时$\varphi_j(z_i) = 1$，否则为$0$。它们的类构成$H^n(X)$的一组基。
:::

::: proof
这些群 $H_{n-1}(X)$ 都是自由群，所以由 @prop:coh-ext-cyclic 得 $\operatorname{Ext}(H_{n-1}(X), G) = 0$。于是 @thm:coh-uct 给出 $\operatorname{ev} \colon H^n(X; G) \cong \operatorname{Hom}(H_n(X), G)$。又有 $\operatorname{Hom}(\mathbb{Z}^{b_n}, G) \cong G^{b_n}$。对于 $G = \mathbb{Z}$，设 $\psi_j \colon H_n(X) \to \mathbb{Z}$ 是对偶基，当$i = j$时$\psi_j[z_i] = 1$，否则为$0$。因为 $\operatorname{ev}$ 是同构，所以存在上循环 $\varphi_j$ 使得 $\operatorname{ev}[\varphi_j] = \psi_j$，它们的类构成一组基。
:::

这个命题适用于球面，也适用于曲面 $M_g$，其中 $H^* \cong \mathbb{Z}, \mathbb{Z}^{2 g}, \mathbb{Z}$（@prop:cell-surfaces），还适用于 $\mathbb{C}P^n$，其中当 $k \le 2 n$ 为偶数时 $H^k(\mathbb{C}P^n) \cong \mathbb{Z}$，否则为 $0$（@prop:cell-cpn）。在这些例子中，上同调没有给出新的群；第 10 章则加入了它的乘积。

::: check chk:coh-computations
1. 求出所有$k$对应的$H^k(\mathbb{R}P^5)$和$H^k(\mathbb{R}P^6)$。
2. 求所有$k$对应的$H^k(L(6, 1); \mathbb{Z}/4)$。
3. 从$H_1(N_3) \cong \mathbb{Z}^2 \oplus \mathbb{Z}/2$和$H_2(N_3) = 0$出发，求非 orientable 曲面$N_3$的$H^1$和$H^2$。
:::
