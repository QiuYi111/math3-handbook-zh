---
title: 迹
---

N7 把正迹类算子的迹定义为其特征值之和。对于每个$A \in \mathcal{S}_1$，它是迹为对角元之和。

::: proposition prop:trid-trace (迹)
设$A \in \mathcal{S}_1$，并设$(u_k)$是$\mathcal{H}$的一个标准正交基。则$\sum_k \langle u_k, A u_k \rangle$绝对收敛，其值$\operatorname{tr} A$与基无关。迹是线性的，$|\operatorname{tr} A| \le \lVert A \rVert_{\mathcal{S}_1}$，且对每个有界$B$有$\operatorname{tr}(AB) = \operatorname{tr}(BA)$。
:::

::: proof
设$Ax = \sum_n s_n \langle a_n, x \rangle b_n$，其中$\sum_n s_n < \infty$且$\lVert a_n \rVert, \lVert b_n \rVert \le 1$。由$k$中的 Cauchy-Schwarz 不等式和 Parseval 等式（@thm:hilb-parseval）得$\sum_k \sum_n s_n |\langle a_n, u_k \rangle| \, |\langle u_k, b_n \rangle| \le \sum_n s_n < \infty$。所以二重求和可以按任意顺序进行，且
$$ \sum_k \langle u_k, A u_k \rangle = \sum_n s_n \sum_k \langle a_n, u_k \rangle \langle u_k, b_n \rangle = \sum_n s_n \langle a_n, b_n \rangle , $$ {#eq:trid-trace-pairs}
$(u_k)$的选取无关。施密特展开$Ax = \sum_n s_n \langle e_n, x \rangle \tilde e_n$具有这种形式，所以$|\operatorname{tr} A| \le \sum_n s_n$。线性性显然成立。另外还有$BAx = \sum_n s_n \langle e_n, x \rangle B \tilde e_n$和$ABx = \sum_n s_n \langle B^* e_n, x \rangle \tilde e_n$。除以$\lVert B \rVert$后，二者都具有上述形式，于是@eq:trid-trace-pairs对两个迹都给出$\sum_n s_n \langle e_n, B \tilde e_n \rangle$。
:::

对正的$A$，特征基给出 N7 中的迹；对$T \in \mathcal{S}_2$，有$\operatorname{tr} T^* T = \sum_k \lVert T u_k \rVert^2 = \lVert T \rVert_{\mathcal{S}_2}^2$。

::: proposition prop:trid-trace-holder (迹的 Hölder 不等式)
设$1 < p < \infty$，$\frac1p + \frac1q = 1$。若$A \in \mathcal{S}_p$且$B \in \mathcal{S}_q$，则$|\operatorname{tr}(AB)| \le \lVert A \rVert_{\mathcal{S}_p} \lVert B \rVert_{\mathcal{S}_q}$。对$A \in \mathcal{S}_1$和有界$B$也有同样的结论，只需用$\lVert B \rVert$代替$\lVert B \rVert_{\mathcal{S}_q}$。
:::

这由@thm:trid-holder结合$r = 1$、@thm:trid-ideal和$|\operatorname{tr}(AB)| \le \lVert AB \rVert_{\mathcal{S}_1}$得出。@exr:trid-trace-holder避免了霍恩不等式。

::: theorem thm:trid-duality (对偶性)
对于$B$设$\ell_B(A) = \operatorname{tr}(AB)$。
1. 设 $1 < p < \infty$ 和 $\frac1p + \frac1q = 1$。则 $B \mapsto \ell_B$ 是 $\mathcal{S}_q$ 到 $\mathcal{S}_p$ 的对偶空间的等距同构。
2. $B \mapsto \ell_B$是$B(\mathcal{H})$到$\mathcal{S}_1$对偶空间的一个等距同构。
3. $B \mapsto \ell_B$是$\mathcal{S}_1$到$\mathcal{S}_\infty$对偶空间的一个等距同构。
:::

::: proof
对于$x, y \in \mathcal{H}$，设$\theta_{x, y} z = \langle x, z \rangle y$，为秩一矩阵，其奇异值为$\lVert x \rVert \lVert y \rVert$。则$\operatorname{tr}(\theta_{x, y} B) = \langle x, B y \rangle$由@eq:trid-trace-pairs得出。记$X$为$\mathcal{S}_p$，$\mathcal{S}_1$或$\mathcal{S}_\infty$，并记$Y$为$\mathcal{S}_q$，$B(\mathcal{H})$或$\mathcal{S}_1$。

*第一步，$\lVert \ell_B \rVert \le \lVert B \rVert_Y$。* 这是第1部分和第2部分中的@prop:trid-trace-holder。在第3部分中，$|\operatorname{tr}(AB)| = |\operatorname{tr}(BA)| \le \lVert B \rVert_{\mathcal{S}_1} \lVert A \rVert$由同一命题推出。

*第二步，每个泛函都是某个$\ell_B$。* 设$\ell \in X^*$，并设$\beta(x, y) = \ell(\theta_{x, y})$。则$|\beta(x, y)| \le \lVert \ell \rVert \lVert x \rVert \lVert y \rVert$，且$\beta$关于$y$是线性的，关于$x$是共轭线性的。对固定的$y$，@thm:hilb-riesz-frechet给出向量$By$，满足$\beta(x, y) = \langle x, B y \rangle$，且$B$是线性有界的。因此，对每个有限秩的$A$，都有$\ell(A) = \operatorname{tr}(AB)$。

*第3步，$\lVert B \rVert_Y \le \lVert \ell \rVert$。* 设$(x_n)$和$(y_n)$，$n \le N$，是正交归一系，并设$A = \sum_{n \le N} c_n \theta_{y_n, x_n}$，其奇异值为$|c_n|$。则$\ell(A) = \sum_n c_n \langle y_n, B x_n \rangle$，所以
$$ \Big| \sum_{n \le N} c_n \langle y_n, B x_n \rangle \Big| \le \lVert \ell \rVert \, \lVert c \rVert_{X} , $$ {#eq:trid-duality-test}
用$\ell^p$、$\ell^1$或$\ell^\infty$范数衡量$c$。在第二部分，$N = 1$给出$\lVert B \rVert \le \lVert \ell \rVert$。在第一部分和第三部分，先假设$B$不是紧算子。则$B^* B$也不是紧算子，且对某个$\varepsilon > 0$，其对应于$[\varepsilon^2, \infty)$的谱子空间具有无限维。在其内部选取单位向量$x_n$，每个都与前面的$x_m$和$B^* B x_m$正交，并令$y_n = Bx_n / \lVert Bx_n \rVert$。则$(y_n)$是正交归一的，且$\langle y_n, B x_n \rangle = \lVert B x_n \rVert \ge \varepsilon$，而@eq:trid-duality-test与$c_n = 1$在大$N$时不成立。因此$B$是紧算子。利用其施密特对$x_n = e_n$和$y_n = \tilde e_n$，@eq:trid-duality-test变为$\sum_{n \le N} c_n s_n(B) \le \lVert \ell \rVert \lVert c \rVert_X$。第一部分中的选择$c_n = s_n^{q - 1}$，以及第三部分中的选择$c_n = 1$，得到$(\sum_{n \le N} s_n^q)^{1/q} \le \lVert \ell \rVert$和$\sum_{n \le N} s_n \le \lVert \ell \rVert$。因此$B \in Y$结合$\lVert B \rVert_Y \le \lVert \ell \rVert$，且$\ell_B$在$X$上由步骤1定义并连续。有限秩算子在$X$中稠密：施密特展开截断至$N$项后，与$A$的差是一个奇异值为$s_{N+1}, s_{N+2}, \ldots$的算子。连续泛函$\ell$和$\ell_B$在这些算子上一致，故$\ell = \ell_B$。
:::

对于对角算子，对偶性是$(\ell^p)^* = \ell^q$。

::: theorem thm:trid-lidskii (利茨基定理)
设$A \in \mathcal{S}_1$，设$\lambda_n$为其非零特征值，每个特征值按其代数重数列出。则$\sum_n |\lambda_n| < \infty$和$\operatorname{tr} A = \sum_n \lambda_n$。
:::

*正规情形$A$的证明。* 算子$A_1 = \frac12 (A + A^*)$和$A_2 = \frac{1}{2i} (A - A^*)$是紧的且自伴，$A_1 A_2 = A_2 A_1$是因为$A^* A = A A^*$。由@thm:cst-spectral，$\mathcal{H}$是$\ker A_1$与$A_1$对应于$\mu \ne 0$的特征子空间的正交直和，每个特征子空间都是有限维的。由于$A_2$与$A_1$可交换，$A_2$把每个这样的空间映入自身。在有限维特征子空间上，$A_2$是以正交归一特征基为基的埃尔米特矩阵。在$\ker A_1$上，对$A_2$的限制应用@thm:cst-spectral，再加上其核的正交归一基。合起来得到正交归一基$(e_n)$，满足$A e_n = \lambda_n e_n$和$A^* e_n = \overline{\lambda_n} e_n$。在此基下$A$是对角的，因此代数重数与几何重数一致。于是$A^* A e_n = |\lambda_n|^2 e_n$，故$|A| e_n = |\lambda_n| e_n$，而按递减顺序排列的数$|\lambda_n| \ne 0$就是$s_n(A)$。因此$\sum_n |\lambda_n| = \lVert A \rVert_{\mathcal{S}_1} < \infty$，在基$(e_n)$下的迹为$\sum_n \langle e_n, A e_n \rangle = \sum_n \lambda_n$。自伴的$A$是$A_2 = 0$的情形。对一般的$A$，不存在特征向量基，利茨基的证明使用整函数$\det(I + zA)$（@simon2005，第3章）。

::: example ex:trid-mercer (积分算子的迹)
设$k$是$[0, 1]^2$上的 Mercer 核。由@thm:cst-mercer，$T_k \in \mathcal{S}_1$，其中$\operatorname{tr} T_k = \int_0^1 k(x, x) \, dx$是特征基下的迹。对$k(x, y) = \min(x, y)$，该算子是$J J^*$，因为$J J^* g(x) = \int_0^x \int_s^1 g(y) \, dy \, ds = \int_0^1 \min(x, y) g(y) \, dy$。其迹$\int_0^1 x \, dx = \frac12$是$\lVert J^* \rVert_{HS}^2 = \lVert J \rVert_{HS}^2$，如@ex:trid-volterra中所示。
:::

::: check chk:trid-trace
1. 设$A$在$\mathbb{C}^2$的一组基下的矩阵为$\begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}$。比较$\operatorname{tr} A$与$\lVert A \rVert_{\mathcal{S}_1}$。
2. 求核$k(x, y) = e^{x + y}$在$[0, 1]^2$上的$\operatorname{tr} T_k$。
:::
