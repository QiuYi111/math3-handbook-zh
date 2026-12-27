---
title: 希尔伯特空间中的函数取值
---

第五章把一个函数切成无穷多块，并需要对所有这些块给出一个统一的界。为此，我们让函数取希尔伯特空间中的值。这里所有范数都先对函数值取：设$\mathcal{H}$是有限维复希尔伯特空间，$L^p(\mathbb{R}^n; \mathcal{H})$是使$|f(x)|$属于$L^p$的可测函数$f : \mathbb{R}^n \to \mathcal{H}$所成的空间，并赋予该范数。对于两个这样的空间之间的线性映射$B$，$|B|$表示算子范数。核的取值$K(x, y)$现在是从$\mathcal{H}_1$到$\mathcal{H}_2$的线性映射，而@eq:hcz-off-diagonal及所有条件仍保持原来的形式。

::: theorem thm:hcz-vector (希尔伯特空间中的函数取值) {lean="none: new; Mathlib has no singular integrals"}
设$\mathcal{H}_1$和$\mathcal{H}_2$是有限维复希尔伯特空间。下面的常数$C_n$仅依赖于$n$，而与这两个空间的维数无关。

1. 设$T$是从$L^2(\mathbb{R}^n; \mathcal{H}_1)$到$L^2(\mathbb{R}^n; \mathcal{H}_2)$的线性算子，满足$\lVert Tf \rVert_2 \le A \lVert f \rVert_2$，且在对角线外有核$K$，使得$K(x, y)$和$K(y, x)$满足常数为$A$的霍尔曼德条件。则对$1 < p < \infty$和$\alpha > 0$
$$ \lVert Tf \rVert_p \le C_n A \max(p, p') \lVert f \rVert_p \quad (f \in L^2 \cap L^p) , \qquad |\{|Tf| > \alpha\}| \le \frac{C_n A}{\alpha} \lVert f \rVert_1 \quad (f \in L^1 \cap L^2) . $$ {#eq:hcz-vector}
2. 设$K$将$\mathbb{R}^n \setminus \{0\}$映射到从$\mathcal{H}_1$到$\mathcal{H}_2$的线性映射，并满足@eq:hcz-size、@eq:hcz-smooth和@eq:hcz-cancel。则所有截断$T_{\varepsilon,R}$均满足@eq:hcz-vector。
:::

若把@thm:hcz-weak应用于矩阵$K$的每个元素，常数会随维数增长。因此我们重新检查证明，确认它只用到取值的范数。

::: proof
*弱界。* 可取$A = 1$。在@thm:hcz-decomposition中，设$Q_k$为$|f|$的停止立方体，设$m_k$为$f$在$Q_k$上的平均。由于$|m_k|$不超过$|f|$的平均，四个部分都可用同样的证明成立。在@thm:hcz-weak的第1部分中，我们用到了对$L^2$的界、不等式$|K(x, y) v - K(x, z) v| \le |K(x, y) - K(x, z)| \, |v|$和三角不等式。所以@eq:hcz-weak以同样的$C_n$成立。@lem:hcz-extension的证明也成立，且$T$在$L^1 + L^2$上有定义。

*插值。* 固定$L^2 \cap L^p$∩$1 < p \le \frac32$中的$f$，令$e(x) = f(x) / |f(x)|$，或在$f(x) = 0$处取$0$。对标量函数$\varphi \in L^1 + L^2$，令$S\varphi = |T(\varphi e)|$。则$S$是次线性的。由于$|\varphi e| \le |\varphi|$，它是弱型$(1, 1)$，常数为$C_n$；也是型$(2, 2)$，常数为$1$。因此按@eq:hcz-constant，由@thm:hip-marcinkiewicz得$\lVert S\varphi \rVert_p \le 6 C_n p' \lVert \varphi \rVert_p$。对$\varphi = |f|$，有$S\varphi = |Tf|$。

*对偶。* 按@thm:hcz-weak第3部分的论证，$T$在$L^2$上的伴随算子$T^{\mathsf a}$在对角线外的核为$K(y, x)^{\mathsf a}$。线性映射的范数等于其伴随算子的范数，所以上述步骤对$T^{\mathsf a}$也成立。设$p \ge 3$，并设$\varphi \ge 0$是简单函数，在有限测度集外取$0$。当$e = Tf / |Tf|$时，或在$Tf = 0$时取$0$，
$$ \int |Tf| \, \varphi \, dx = \int \langle Tf, \varphi e \rangle \, dx = \int \langle f, T^{\mathsf a}(\varphi e) \rangle \, dx \le 6 C_n \, p \, \lVert f \rVert_p \lVert \varphi \rVert_{p'} . $$
若$h$是复值简单函数，则取$\varphi = |h|$。因此@lem:hip-converse给出了$|Tf|$的界。当$\frac32 < p < 3$时，在$\frac43$和$4$之间插值，同样使用$S$。

*第2部分。* @lem:hcz-truncated的证明和界@eq:hcz-l2只用到三角不等式，所以对算子范数也成立。在标准正交基下，普朗歇尔定理对每个分量成立，对各分量求和便得$\lVert T_{\varepsilon,R} f \rVert_2 \le C_n A \lVert f \rVert_2$。截断核及其反射满足常数$C_n A$的霍尔曼德条件。现在应用第1部分。
:::

::: example ex:hcz-many-functions (多个函数同时出现)
设$T$是@thm:hcz-weak中的算子，并满足霍尔曼德的两个条件。设$\mathcal{H}_1 = \mathcal{H}_2 = \mathbb{C}^N$，并让$T$作用于$(f_1, \dots, f_N)$的每个分量。核是$K(x, y)$与单位矩阵的乘积，其范数为$|K(x, y)|$，而在$L^2$上的范数与单个分量时相同。所以
$$ \Big\lVert \Big( \sum_{j=1}^N |T f_j|^2 \Big)^{1/2} \Big\rVert_p \le C_n A \max(p, p') \, \Big\lVert \Big( \sum_{j=1}^N |f_j|^2 \Big)^{1/2} \Big\rVert_p $$ {#eq:hcz-sequence}
对所有$N$，存在一个常数。由单调收敛定理，该结论也适用于无穷序列。
:::

## 端点情形

在$p = 1$和$p = \infty$处，$L^p$上的界不成立。$1_{[0,1]}$的希尔伯特变换是$\frac1\pi \log \big| \frac{x}{x - 1} \big|$（@exr:plch-hilbert-interval）。它在$\infty$处不可积，在$0$和$1$附近无界。对于我们的第一个问题，这些界也不成立。

::: example ex:hcz-endpoints ($p = 1$和$p = \infty$时没有界)
在平面上，设$\chi$是紧支集光滑函数，且在单位圆盘上$\chi = 1$。对$0 < \varepsilon < 1$，令
$$ u_\varepsilon(x) = \chi(x) \log (\varepsilon^2 + |x|^2) , \qquad v_\varepsilon(x) = x_1 x_2 \, u_\varepsilon(x) . $$
在单位圆盘外，$u_\varepsilon$及其导数的界与$\varepsilon$无关。在圆盘$\Delta u_\varepsilon = \frac{4 \varepsilon^2}{(|x|^2 + \varepsilon^2)^2}$上，积分至多为$4\pi$，且$\partial_1 \partial_2 u_\varepsilon = -\frac{4 x_1 x_2}{(|x|^2 + \varepsilon^2)^2}$。其绝对值的积分是$8 \int_0^1 \frac{r^3}{(r^2 + \varepsilon^2)^2} dr \ge 8 \log \frac1\varepsilon - C$。因此@eq:hcz-question对$p = 1$不成立。此外
$$ \Delta v_\varepsilon = \frac{8 x_1 x_2}{|x|^2 + \varepsilon^2} + \frac{4 \varepsilon^2 x_1 x_2}{(|x|^2 + \varepsilon^2)^2} , \qquad \partial_1 \partial_2 v_\varepsilon(0) = 2 \log \varepsilon . $$ {#eq:hcz-endpoint}
在圆盘上，$|\Delta v_\varepsilon| \le \frac92$，因为$2 |x_1 x_2| \le |x|^2$。所以@eq:hcz-question对$p = \infty$也不成立。
:::

@fig:hcz-type总结了哪些结论仍然成立。在$p = 1$处，弱界仍然成立。要得到强界，必须把终端的空间变小或变大。第七章表明，$T$把$L^\infty$映到有界平均振荡函数空间$\mathrm{BMO}$。第八章表明，它把$L^1$的子空间——哈代空间$H^1$——映到$L^1$。

::: figure fig:hcz-type {fig=n13-hcz-type width=0.72}
Calderón-Zygmund 算子在对角线上的类型图 $q = p$。在 $\frac1p = \frac12$（黑点）处，该界限是一个假设；在 $0 < \frac1p < 1$（粗线）处，它是一个定理。在空心点处，该结论对希尔伯特变换不成立；标签标出那里成立的情况。
:::

对于卷积，@eq:hcz-cancel给出了 $L^2$ 上的界。对于其他核，有一个判别准则。

::: remark rem:hcz-t1 (T1 定理)
设$T$是从$\mathcal{S}(\mathbb{R}^n)$到$\mathcal{S}'(\mathbb{R}^n)$的连续线性映射。设$K$为 Calderón-Zygmund 核，满足：对所有$\varphi$，当$\psi \in C_c^\infty(\mathbb{R}^n)$的支集互不相交时，有$\langle T\varphi, \psi \rangle = \iint K(x, y) \varphi(y) \psi(x) \, dy \, dx$。**T1定理**指出，$T$可以延拓为$L^2(\mathbb{R}^n)$上的有界算子，当且仅当以下三件事成立[@davidjourne1984]。经仔细定义后，函数$T1$和$T'1$属于$\mathrm{BMO}$。另外，对所有$\varphi$和$\psi$，只要它们是半径为$r$的同一个球上高度为$1$的光滑鼓包函数，就有$|\langle T\varphi, \psi \rangle| \le C r^n$，且$C$对所有球相同。因此，只需在函数$1$上和鼓包函数上检验$T$即可。我们不使用这个定理。
:::

::: check chk:hcz-vector
1. 设$\mathcal{H}_1 = \mathbb{C}$，$\mathcal{H}_2 = \mathbb{C}^n$，并设$T f = (R_1 f, \dots, R_n f)$。$T$在$L^2$上的范数是多少？@thm:hcz-vector给出的界是什么？
2. 对$N$个函数，三角不等式在@eq:hcz-sequence中会给出哪个常数？
3. 检查 $\partial_1 \partial_2 v_\varepsilon(0) = 2 \log \varepsilon$。
:::
