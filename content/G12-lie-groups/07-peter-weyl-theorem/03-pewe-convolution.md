---
title: 卷积算子
---

群$G$从两侧作用于$G$上的函数。对$a \in G$，令
$$ (L_ah)(g) = h(a^{-1}g) , \qquad (R_ah)(g) = h(ga) . $$ {#eq:pewe-translations}
于是$L_aL_b = L_{ab}$且$R_aR_b = R_{ab}$，并且每个$L_a$都与每个$R_b$可交换。在$L^2(G)$上，这些映射都是酉算子，因为$\mu_G$从左右两侧看都是不变的。

::: definition def:pewe-regular (正则表示) {lean="none: this library has the action only on functions, not on the square integrable classes"}
**在$L^2(G)$上的正则表示**是$G$通过映射$R_a$的作用。左正则表示是通过映射$L_a$的作用。
:::

这些作用是连续的：对每个$h \in L^2(G)$，从$G$到$L^2(G)$的映射$a \mapsto R_ah$都是连续的。对连续的$h$，这由$h$在紧空间$G$上的一致连续性可得，甚至在最大范数下也成立。任取$h$和$\varepsilon > 0$，取连续函数$h_1$，满足$\lVert h - h_1 \rVert < \varepsilon$（@thm:rmk-cc-dense）。则$\lVert R_ah - R_bh \rVert \le 2\varepsilon + \lVert R_ah_1 - R_bh_1 \rVert$，而当$b$接近$a$时，最后一项小于$\varepsilon$。

## 卷积

::: definition def:pewe-convolution (卷积)
对$f, h \in L^2(G)$，**紧群上的卷积**为
$$ (f * h)(g) = \int_G f(x)\,h(x^{-1}g) \, dx = \int_G f(gy^{-1})\,h(y) \, dy . $$ {#eq:pewe-convolution}
:::

::: lean def:pewe-convolution
:::

第二种形式由$x = gy^{-1}$得到，且这个代换保持$\mu_G$。若$f, h \ge 0$是两个独立的随机元$g_2$和$g_1$（取值于$G$）的密度，则$f * h$是$g_2g_1$的密度。

::: proposition prop:pewe-convolution (卷积的运算规则) {lean="none: this library has the convolution, but not these rules"}
设 $f, h, k \in L^2(G)$。

1. 对每个$g$，该积分存在；函数$f * h$连续，且$\lVert f * h \rVert_\infty \le \lVert f \rVert\,\lVert h \rVert$。
2. $(f * h) * k = f * (h * k)$.
3. 对$a \in G$，有$L_a(f * h) = (L_af) * h$和$R_a(f * h) = f * (R_ah)$。
4. 取$f^*(g) = \overline{f(g^{-1})}$，则有$\langle f * h, k \rangle = \langle h, f^* * k \rangle$。
5. 设$V$和$V'$不可约。对$v, w \in V$和$v', w' \in V'$，若$V \not\cong V'$，则卷积$\varphi_{v,w} * \varphi_{v',w'}$为$0$。若$V = V'$，则为
$$ \varphi_{v,w} * \varphi_{v',w'} = \frac{\langle v', w \rangle}{d_V}\,\varphi_{v,w'} . $$ {#eq:pewe-coefficient-convolution}
:::

::: proof
1\. 函数$x \mapsto h(x^{-1}g)$与$h$有相同的范数。因此由 Cauchy–Schwarz 不等式得到该积分和该界。若$f$连续，则@eq:pewe-convolution中的第二个形式以及$f$的一致连续性表明$f * h$连续。对任意$f$，选取$L^2(G)$中的连续函数$f_n \to f$。则由该界一致地有$f_n * h \to f * h$，所以极限连续。

2\. 对于连续函数，由@thm:fub-fubini和换元$y \to xy$，等式两边在$g$处都是$f(x)\,h(x^{-1}y)\,k(y^{-1}g)$的二重积分。由第 1 部分，两边都连续依赖于$f, h, k \in L^2(G)$，而连续函数是稠密的。

3．$(f * h)(a^{-1}g) = \int f(x)\,h(x^{-1}a^{-1}g) \, dx = \int f(a^{-1}y)\,h(y^{-1}g) \, dy$与$y = ax$。第二条规则是$ga$代替$g$的定义。

4\. 我们可以取连续函数。取$g = xy$时，左边是$\overline{h(y)}\;\overline{f(x)}\,k(xy)$的二重积分。将$x$换为$x^{-1}$。于是$x$上的积分为$\int f^*(x)\,k(x^{-1}y) \, dx = (f^* * k)(y)$。

5．由于$\langle v', x^{-1}gw' \rangle = \langle xv', gw' \rangle = \overline{\langle gw', xv' \rangle}$，在$g$处的值为$\int \overline{\langle gw', xv' \rangle}\,\langle v, xw \rangle \, dx$。现在应用@thm:pewe-orthogonality。
:::

第5部分是矩阵乘法，差一个因子$1/d_V$。取$\chi_V = \sum_i \varphi_{e_i,e_i}$时，它给出
$$ \chi_V * \varphi = \varphi * \chi_V = \frac{1}{d_V}\,\varphi \quad (\varphi \in \mathcal{M}(V)) , \qquad \chi_V * \varphi = \varphi * \chi_V = 0 \quad (\varphi \in \mathcal{M}(V'), \; V' \not\cong V) . $$ {#eq:pewe-character-convolution}
所以$h \mapsto d_V \, h * \chi_V$保持$\mathcal{M}(V)$，并消去每个满足$V' \not\cong V$的$\mathcal{M}(V')$。

## 窄函数几乎等于恒等函数

若$k \ge 0$的积分是$1$，则$(k * h)(g)$是$h$值的平均。若$k$在$e$附近之外为零，则仅$g$附近的值有贡献（@fig:pewe-kernel）。

::: figure fig:pewe-kernel {fig=g12-pewe-kernel width=1.0}
圆上的卷积。左：一个积分$k \ge 0$为$1$的函数，在$e$两侧的弧段外为零，弧段长度为$30^\circ$。右：一个阶跃$h$（虚线）和连续函数$k * h$。两者仅在阶跃的跳跃点附近有差异。
:::

::: lemma lem:pewe-narrow (窄函数) {lean="none: the proof is long and is left to a later pass"}
对于$h \in C(G)$和$\varepsilon > 0$，存在一个连续的$k \ge 0$，具有$\int_G k \, dg = 1$和$k(g^{-1}) = k(g)$，使得$\lVert k * h - h \rVert_\infty \le \varepsilon$。
:::

::: proof
映射$x \mapsto L_xh$在最大范数下是连续的。因此存在$r > 0$，使得$\lVert L_xh - h \rVert_\infty \le \varepsilon$，若$d(x, e) < r$或$d(x^{-1}, e) < r$，其中$d$是$G$的度量。令$k_0(x) = \max(0, r - d(x, e))$，并令$k$为$k_0(x) + k_0(x^{-1})$除以其积分。则$k(x) = 0$，除非$\lVert L_xh - h \rVert_\infty \le \varepsilon$。所以$|(k * h)(g) - h(g)| \le \int k(x)\,|h(x^{-1}g) - h(g)| \, dx \le \varepsilon$。
:::

## 连续函数的运算符

对$k \in C(G)$，令$T_k \colon L^2(G) \to L^2(G)$为算子$T_kh = k * h$。紧算子把每个有界序列映为具有收敛子列的序列。

::: lemma lem:pewe-compact (卷积算子是紧算子) {lean="none: Mathlib has compact operators, but not the compactness of convolution operators on a compact group"}
设 $k \in C(G)$。则 $T_k$的值是连续函数，$T_kR_a = R_aT_k$对所有 $a \in G$成立，且 $T_k$是紧算子。若 $k(g^{-1}) = \overline{k(g)}$，则 $T_k$是自伴算子。
:::

::: proof
前两个命题和最后一个命题分别是@prop:pewe-convolution的第1、3、4部分。关于紧性，将$(T_kh)(g) = \int K(g, y)\,h(y) \, dy$写成含$K(g, y) = k(gy^{-1})$的形式。这个核在紧度量空间$G \times G$上连续。形如$\sum_i u_i(g)\,v_i(y)$的有限和（其中$u_i, v_i \in C(G)$）构成一个代数。它包含常数，且每个元素的共轭也在其中。它能分离点，因为$C(G)$能分离$G$中的点。因此，由Stone–Weierstrass定理（@thm:sw-complex），存在这种形式的和$K_n$，满足$\lVert K_n - K \rVert_\infty \to 0$。

以$K_n = \sum_i u_iv_i$为核的算子把$h$映到$\sum_i \big( \int v_ih \, dy \big)u_i$。它的值域是有限维的，因此是紧算子。它在算子范数下与$T_k$的距离至多为$\lVert K_n - K \rVert_\infty$。所以$T_k$是紧算子的极限，由@prop:fred-ideal可知它是紧算子。
:::

紧自伴算子的谱定理（@thm:cst-spectral）适用于$T_k$。因此，$L^2(G)$是$T_k$的核与特征值$\lambda \ne 0$对应的特征子空间的正交和，这些特征子空间的维数有限。每个特征子空间都在所有$R_a$下不变，因为$T_k$与它们可交换。

若$k$也是类函数，则其特征值已知。对$\varphi = \varphi_{v,w} \in \mathcal{M}(V)$，有$(k * \varphi)(g) = \int k(x)\,\langle xv, gw \rangle \, dx = \langle Bv, gw \rangle$，其中$B = \int \overline{k(x)}\,x|_V \, dx$。这个$B$与$G$可交换。对不可约表示$V$，它是一个标量，迹为$\int \overline{k}\,\chi_V \, dg$。所以
$$ k * \varphi = \lambda_V\,\varphi \quad (\varphi \in \mathcal{M}(V)) , \qquad \lambda_V = \frac{1}{d_V}\int_G k\,\overline{\chi_V} \, dg . $$ {#eq:pewe-eigenvalue}
维数为$d_V^2$的空间$\mathcal{M}(V)$属于特征值$\lambda_V$。

::: example ex:pewe-eigenvalues (在$SO(3)$上的特征值)
在$SO(3)$上取类函数$k = c\cos^{2m}\frac\theta2$，其中$\theta$是转动的角度，$c$使积分满足$1$。在$SU(2)$上，函数$(2\cos\frac\theta2)^{2m}$是$2m$个$V_1 = \mathbb{C}^2$张量积的特征标。其对角元为$e^{\pm i\theta/2}$的对角矩阵的特征值$e^{ij\theta}$恰好出现$\binom{2m}{m-j}$次。因此，对$l \le m$，空间$V_{2l}$出现$\binom{2m}{m-l} - \binom{2m}{m-l-1} = \frac{2l+1}{m+l+1}\binom{2m}{m-l}$次。除以$2l + 1$，再除以对应于$\int k = 1$的$l = 0$时的值。所以
$$ \lambda_{2l} = \frac{m!\,(m + 1)!}{(m - l)!\,(m + l + 1)!} \quad (l \le m) , \qquad \lambda_{2l} = 0 \quad (l > m) . $$ {#eq:pewe-lambda}
对$m = 4$，特征值为$1$、$\frac23$、$\frac27$、$\frac1{14}$和$\frac1{126}$，重数分别为$1$、$9$、$25$、$49$和$81$（@fig:pewe-eigen）。$T_k$的值域维数为$165$。当$m$更大时，函数$k$更窄，且对固定的$l$，当$m \to \infty$时$\lambda_{2l} \to 1$。
:::

::: figure fig:pewe-eigen {fig=g12-pewe-eigen width=0.95}
算子$T_k$在$L^2(SO(3))$上的特征值$\lambda_{2l}$，其中$k = c\cos^{2m}\frac\theta2$取$m = 4$（点）和$m = 20$（圆）。数字是空间$\mathcal{M}(V_{2l})$的维数$(2l + 1)^2$。
:::

::: check chk:pewe-convolution
1. 设$1$为常值函数。$1 * h$是什么？
2. 设$G$是有限集，有$N$个元素，且在$e$处取$k = N$，在其余各点处取$0$。$T_k$是什么？为什么这不与紧性矛盾？
3. 证明对所有$h \in L^2(G)$成立$\chi_V * h = h * \chi_V$。
:::
