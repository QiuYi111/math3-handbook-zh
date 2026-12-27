---
title: 答案与解法
---

## 自我检测

::: answer chk:smo-opening
1. $f(1 + \varepsilon) = (1 + 4\varepsilon) + (1 + \varepsilon) = 2 + 5\varepsilon$。所以$f'(1) = 5$在$\mathbb{Z}/6$中。
2. 对所有$u$，因为$(a + u\varepsilon)^p = a^p + pa^{p - 1}u\varepsilon = a^p$。
3. $xy$的导数是$y$和$x$。在$(0, 0)$处，每个向量都是切向量。在$(1, 0)$处，条件为$v = 0$，因此切向量是$(u, 0)$。
4. 不对。$x^5 - x$的导数是$5x^4 - 1 = -1$。导数属于多项式，不属于$\mathbb{F}_5$上的函数。
:::

::: answer chk:smo-kaehler
1. 对于$B = A/I$，所有$db$都是$0$，因为每一个$b$都来自$A$。对于$B = A[x]/(x^2 - x)$，这种关系是$(2x - 1)\,dx = 0$。由于$(2x - 1)^2 = 4(x^2 - x) + 1 = 1$，该因数是一个单位。所以$\Omega_{B/A} = 0$在两种情况下均成立。
2. 取 $\omega = x\,dy = -y\,dx$。然后取 $x\omega = -xy\,dx = 0$ 和 $y\omega = xy\,dy = 0$。若 $\omega = 0$，则存在 $c \in B$ 使得 $(0, x) = c\,(y, x)$成立。由 $cy = 0$ 得到 $c \in (x)$，由 $cx = x$ 得到 $c - 1 \in (y)$。于是得到 $1 \in (x, y)$，这为假。
3. 乘积法则给出 $d(b^p) = pb^{p - 1}\,db = 0$。
4. $\delta(x^2) = y^2 - x^2 = (y - x)(y + x) \equiv 2x\,(y - x)$，因为$y + x = 2x + (y - x)$。所以$d(x^2) = 2x\,dx$。
:::

::: answer chk:smo-sequences
1. 用$C = \mathbb{Z}[x, y]$即可得到$0 \to C\,dx \to C\,dx \oplus C\,dy \to C\,dy \to 0$。它精确且可分解。
2. 这里 $J/J^2 = k \cdot x$、$C \otimes_B \Omega_{B/A} = k\,dx$ 和 $\Omega_{k/k} = 0$。映射 $\beta$ 将 $x$ 映到 $dx$，且是同构。映射 $s$ 是包含映射 $k \to k[x]/(x^2)$。
3. 环同态$\mathbb{F}_p \to \mathbb{Z}/p^2$把$p = 0$映到$p \neq 0$，所以不存在。映射$\beta$从$(p)/(p^2) \cong \mathbb{F}_p$到$\mathbb{F}_p \otimes \Omega_{\mathbb{Z}/\mathbb{Z}} = 0$。它不是单射，正如定理所说。
4. 我们有$\Omega_{B/k} = B\,dx/(nx^{n - 1}dx)$。若$n = 1$，它是$0$，而这在$B = k$上不是秩为$1$的自由模。若$n \ge 2$，我们有$x^{n - 1} \neq 0$。所以$\Omega_{B/k}$是秩为$1$的自由模，当且仅当$n = 0$在$k$中。所有情况下答案都是：整除$n$的特征。
:::

::: answer chk:smo-fields
1. 基是$dx$，$y^2 = x^3 - x$给出$dy = \frac{3x^2 - 1}{2y}\,dx$。
2. 对于$\mathbb{F}_p$，它是$2$，基为$ds$、$dt$。对于$\mathbb{F}_p(s)$，它是$1$，基为$dt$。对于$\mathbb{F}_p(s^p, t^p)$，它是$2$：由@eq:smo-first，我们把$\Omega_{K/\mathbb{F}_p}$分别除以$d(s^p) = 0$和$d(t^p) = 0$。
3. 它使用$g'(\theta) \neq 0$。对于不可分的$\theta$，这是$0$，于是$L$上的导子可能无法延拓，也可能不止一个延拓。
:::

::: answer chk:smo-sheaf
1. 两种情况下都是$0$。对于开浸入，对角线是同构，其理想是$0$。对于闭浸入，对于$B'$的商$B$，我们有$\Omega_{B/B'} = 0$。
2. 我们有 $\theta(dt) = (-x_1/x_0^2, 1/x_0) = x_0^{-2}(-x_1, x_0)$。所以在 $\Omega_{P/A} \cong \mathcal{O}(-2)$下，映射 $\theta$是 $h \mapsto (-x_1h, x_0h)$。同一公式在 $U_1$上成立，因为 $\theta(ds) = -x_1^{-2}(-x_1, x_0)$。
3. 投影 $p : X \to Y$ 得到 $p^\ast\Omega_{Y/S} \to \Omega_{X/S}$。余核是 $\Omega_{X/Y} \cong q^\ast\Omega_{Z/S}$，由 @prop:smo-sheaf-rules 的第1和第3部分可知。
4. 它是$k$上的向量空间$(x, y)/(x, y)^2$，维数为$2$，基为$x$、$y$。
:::

::: answer chk:smo-smooth
1. 恰好对于那些其中$2$是单位的环$A$成立。如果$2$是单位，那么导数$2x$是$B$中的单位，因为$(2x)^2 = 8$。如果$2$不是单位，那么对$A$的某个素理想$\mathfrak{p}$，有$2 \in \mathfrak{p}$。在$\mathfrak{p}$上的纤维是$\operatorname{Spec}\kappa[x]/(x^2)$，其中$\kappa$的特征是$2$。它的维数是$0$，而$\Omega$的秩是$1$。所以它在$\kappa$上不是光滑的（@thm:smo-regular）。三个环中只有$\mathbb{Z}[1/2]$可行。
2. 过$\operatorname{Spec} A$取$A[x, y]/(xy - 1)$与$n = 2$及$r = 1$。导数$\partial/\partial y = x$是一个单位。相对维度是$1$。
3. exactly 在何处 $x \neq 0$。我们有 $B = k[x][y]/(xy)$ 和 $\Omega_{B/k[x]} = B\,dy/(x\,dy)$。对于 $x \neq 0$，投影是一个开嵌入。对于 $x = 0$，$\Omega$ 的纤维具有维度 $1$。假设投影在闭点处是光滑的，且满足 $x = 0$。在该点附近，节点由 $n - 1$ 个方程在 $n$ 个变量上给出，定义在 $k[x]$ 上。由 @thm:kpit-height，其局部环至少具有维度 $(n + 1) - (n - 1) = 2$。但节点的维度是 $1$。光滑点构成一个开集，因此不存在满足 $x = 0$ 的点。
4. 是的。取$S = \mathbb{A}^1_k$，$X = \mathbb{A}^d \times \mathbb{G}_m$带投影到$\mathbb{G}_m \subset S$，并令$S'$为原点。空概形对每个$d$都是相对维数为$d$的光滑概形，因为没有点需要检验。
:::

::: answer chk:smo-regular
1. 都不是。令 $\mathfrak{n} = (2, x - 1)$ 属于 $\mathbb{Z}[x]$。则 $x^2 - 5 = (x - 1)^2 + 2(x - 1) - 4 \in \mathfrak{n}^2$。环 $\mathbb{Z}[x]_{\mathfrak{n}}$ 是正则的，所以由 @cor:rlr-hypersurface 知商环不正则。过 $2$ 的纤维是 $\operatorname{Spec}\mathbb{F}_2[x]/(x - 1)^2$。它不约化，所以由 @thm:smo-regular 的第2部分，它不是 $\mathbb{F}_2$ 上的光滑的。
2. 所有局部环都是正则环，所以它们都是整环（@thm:rlr-domain）。一个幂零的函数在每个局部环中都是$0$，所以$X$是约化概形。如果两个不可约分支在$x$处相交，那么$\mathcal{O}_{X,x}$有两个极小素理想。这在整环中是不可能的。诺特概形$X$只有有限多个不可约分支，而这里它们是互不相交的闭集。所以连通的$X$恰好只有一个分支，且$X$是整概形（@prop:schm-integral）。
3. 对特征 $2$ 下的 $f = y^2 - x^3 - tx$，导数为 $\partial f/\partial y = 0$ 和 $\partial f/\partial x = x^2 + t$。它们在 $x^2 = t$ 时都为零。这时 $y^2 = x(x^2 + t) = 0$，所以 $y = 0$。这是一个闭点 $z$，其极大理想为 $\mathfrak{m} = (x^2 + t, y)$，剩余域为 $k(\sqrt{t})$。在平面的局部环中，$x$ 是单位，而 $f = y^2 - x(x^2 + t)$ 不在 $\mathfrak{m}^2$ 中。所以曲线在 $z$ 处是正则的（@cor:rlr-hypersurface）。
4. 剩余域$\kappa = k(t^{1/p})$不是$k$上的可分扩域。所以$\Omega_{\kappa/k}$的维数是$1$，且$\operatorname{trdeg}_k\kappa = 0$。
:::

::: answer chk:smo-etale
1. 导数是 $3(x^2 - 1)$。所以它在 $x = 1$ 和 $x = -1$ 之外是 étale 的。这些点的像分别是 $-2$ 和 $2$。
2. 第一个是 étale 的，因为它的导数是 $-1$。第二个的导数是 $0$，且 $x^p - 1 = (x - 1)^p$。它不是 étale 的。
3. 模 $x^2 - x + 5$ 时，有 $(2x - 1)^2 = 4(x^2 - x) + 1 = -19$。所以导数 $2x - 1$ 是单位，当且仅当 $p \neq 19$。
4. 在 $xy = 1$ 上取 $x$，因为 $dy = -x^{-2}\,dx$。在不含原点的平面上取 $x$ 和 $y$：映入 $\mathbb{A}^2_k$ 的映射是开浸入。
:::

::: answer chk:smo-lifting
1. 模 $3$ 有 $4$ 个解，即 $(0, \pm 1)$ 和 $(\pm 1, 0)$。从 $3$ 到 $9$、从 $9$ 到 $27$ 的每一步都把解的个数乘以 $3$。所以得到 $36$。
2. 不是。模 $8$ 的平方是 $0$、$1$ 和 $4$。导数 $2x$ 模 $2$ 为 $0$。所以 $\operatorname{Spec}\mathbb{Z}_2[x]/(x^2 - 5)$ 在闭纤维的那个点上不是 $\mathbb{Z}_2$ 上的光滑的。
3. 设$X$是$S$的开子概形。提升是指把给定映射$T \to S$经$X$分解出来。$T$的点就是$T_0$的点，并且都映入$X$。所以分解只有一种，而开浸入是 étale 的。
4. 设$R = k[t]/(t^3)$，$I = (t^2)$；并令$T_0$通过$x \mapsto t$、$y \mapsto t$映到节点。这是允许的，因为$t^2 = 0$在$R/I$中成立。提升把$x$送到$t + at^2$，把$y$送到$t + bt^2$，且$a, b \in k$。乘积 $t^2 \neq 0$ 在 $R$ 中。所以不存在提升。因为$T$只有一个点，所以在这个点附近也没有提升。
:::

::: answer chk:smo-canonical
1. 设$e_1, e_2$是$\mathcal{E}$在某个开集上的一组基，$l$是$\mathcal{L}$在这个开集上的一组基。把$(e_1 \otimes l) \wedge (e_2 \otimes l)$映到$(e_1 \wedge e_2) \otimes (l \otimes l)$。如果$l$变成$ul$，两边同乘$u^2$。如果$e_i$按矩阵变换，两边同乘该矩阵的行列式。所以这些映射可以粘合。
2. 我们有$\omega_Y \cong \mathcal{O}(d - 5)|_Y$，这对$d = 5$是平凡的。对其他$d$则不平凡。要看出这一点，设$m = d - 5 \neq 0$，并假设$\mathcal{O}(m)|_Y \cong \mathcal{O}_Y$。可以取$k$为代数闭域，且$m > 0$，因为其对偶也平凡。截面$x_i^m$成为$Y$上的函数。在每个连通分支$Y'$上，它们是常数$c_i$（@prop:vlc-constants）。所以在$Y'$上有$c_ix_j^m = c_jx_i^m$，但不是所有$c_i$都为$0$。因此$Y'$是有限的。但它的维数是$3$。
3. 在$n = 2$和$d = 1$时，该推论给出$\mathcal{O}(-2)|_Y$。这条直线同构于$\mathbb{P}^1_k$，并且$\omega_{\mathbb{P}^1_k} \cong \mathcal{O}(-2)$。
4. 导数为 $3x_i^2$。在 $\mathbb{F}_2$ 和 $\mathbb{F}_5$ 上它们没有公共零点，曲线是光滑的。在 $\mathbb{F}_3$ 上该形式为 $(x_0 + x_1 + x_2)^3$，曲线不光滑。
:::

::: answer chk:smo-link-g4
1. 是的，因为导数$(2x, 2y)$在该处为$(2, 2i) \neq 0$。其值为$1 + i^2 = 0$。该纤维是$x^2 + y^2 = (x + iy)(x - iy) = 0$。这是两条直线的并，而该点在其中一条上。
2. 不是。导数$3x^2$在$0$处的值为$0$。在这一点上，$\Omega$的纤维的维数是$1$。实点上的同胚对此说明不了什么。
:::

::: answer chk:smo-computing
1. $y^2 - x^3 - 1$的导数是$2y$和$-3x^2$。当$p \ge 5$时，公共零点满足$x = y = 0$，而这个点不在曲线上。当$p = 2$时，点$(0, 1)$是奇点。当$p = 3$时，点$(-1, 0)$是奇点。所以坏素数是$2$和$3$。
2. 这里 $e = 1$，且 $\partial g/\partial y = 1$。所以 $R_1 = 1$ 和 $N = 1$，没有坏素数。
3. 在仿射平面上，只有在 $p = 2$ 时曲线上才可能有 $2x = 2y = 0$ 成立，此时方程是 $(x + y + 1)^2 = 0$。所以 $2$ 是唯一的坏素数。对闭包 $x^2 + y^2 = z^2$，当 $p$ 为奇数时，导数 $2x$、$2y$、$-2z$ 没有公共零点。所以答案仍然是 $2$。
4. 我们得到$16Y^2 = 16X^3 - X$。在$\mathbb{F}_2$上这是直线$X = 0$，它是光滑的。射影闭包是$16Y^2Z = 16X^3 - XZ^2$，在$\mathbb{F}_2$上它是$XZ^2 = 0$。它有奇点：直线$Z = 0$出现了两次。所以仿射部分可能掩盖一个坏素数。最后一个问题是关于射影曲线的各种三次方程。要回答“否”，你需要为每个方程算出一个数，它包含所有坏素数，并在坐标变换下按可控的方式变化。对三次方程来说，判别式具有这一性质。椭圆曲线理论由此说明答案是“否”。这里不做证明。
:::

## 练习题

::: solution exr:smo-seven
由@eq:smo-dual，$(a + \varepsilon)^7 = a^7 + 7a^6\varepsilon = a^7$，并由费马定理得$a^7 = a$。所以$x^7$在每个$a$处的值是$a$，导数是$0$。对$x^7 - x$，我们得到$a - (a + \varepsilon) = 6\varepsilon$，所以其值为$0$，导数为$-1$。

映射 $x \mapsto f(x)$ 是 $\operatorname{Spec}\mathbb{F}_7[t][x]/(f(x) - t) \to \operatorname{Spec}\mathbb{F}_7[t]$。当 $f = x^7$ 时，关系式是 $0 \cdot dx = 0$。所以 $\Omega$ 是秩为 $1$ 的自由模，映射在任何点都不是 étale 的。当 $f = x^7 - x$ 时，导数是单位 $-1$，映射在每个点都是 étale 的。
:::

::: solution exr:smo-double-point
由@prop:smo-jacobian，$\Omega_{B/k} = B\,dx/(2x\,dx)$。在特征$2$时，该关系为$0$，因此$\Omega_{B/k} = B\,dx$是关于$k$的秩为$1$、维数为$2$的自由模。在特征$3$时，数$2$是单位，因此$x\,dx = 0$。该模为$k\,dx$，维数为$1$。在特征不同于$2$的每种情形下，结论相同。有限秩的自由$B$-模在$k$上的维数为偶数，因此$\Omega_{B/k}$仅在特征$2$时为自由模。
:::

::: solution exr:smo-nodal-five
设$g = y^2 - x^3 - x^2$。导数为$2y$和$-3x^2 - 2x = -x(3x + 2)$。由@thm:smo-regular，$X$恰好在$X$上的公共零点处不光滑。这些公共零点满足$y = 0$和$x = 0$或$3x = -2 = 3$，所以$x = 1$。在$(1, 0)$处有$g = -2 \neq 0$。所以唯一的不光滑点是$(0, 0)$。

在$(0, 0)$处，所有向量$(u, v)$都是切向量。在$(-1, 0)$处，我们有$\partial g/\partial x = -3 + 2 = -1$，因此条件是$u = 0$。切向量是$(0, v)$。
:::

::: solution exr:smo-cubic-quintic
1. 在@cor:smo-hypersurface中取$n = 2$可得$\mathcal{O}(d - 3)|_Y$。对三次曲线这是$\mathcal{O}_Y$，对五次曲线这是$\mathcal{O}(2)|_Y$。
2. 导数为 $5x_i^4$。当 $p \neq 5$ 时，它们在 $\mathbb{P}^2$ 中没有公共零点，所以曲线在 $\mathbb{F}_p$ 上是光滑的。当 $p = 5$ 时，该形式为 $(x_0 + x_1 + x_2)^5$。曲线不约化，所以不光滑（@thm:smo-regular）。答案是：所有 $p \neq 5$。
:::

::: solution exr:smo-quadratic-rings
1. 我们有 $B = \mathbb{Z}[x]/(x^2 - d)$，所以 $\Omega_{B/\mathbb{Z}} \cong B/(2\sqrt{d})$。这个理想中的元素形如 $2\sqrt{d}(a + b\sqrt{d}) = 2db + 2a\sqrt{d}$。所以作为群，$\Omega_{B/\mathbb{Z}} \cong \mathbb{Z}/2d \oplus \mathbb{Z}/2$，共有 $4\lvert d\rvert$ 个元素。有限阿贝尔群的长度是其阶数所含素因子的个数。所以这里就是 $4d$ 所含素因子的个数，计重数。对 $d = -1$，这个数是 @ex:smo-gaussian。
2. 对不整除 $2d$ 的素数 $p$，导数 $2\sqrt{d}$ 是单位，因为它的平方是 $4d$。所以映射在这些素数处是 étale 的。如果 $p \mid 2d$，那么 $\Omega_{B/\mathbb{Z}} \otimes \mathbb{F}_p \neq 0$。所以映射在 $p$ 上的某个点处分歧。
3. 数$\varphi = \frac{1 + \sqrt{5}}{2}$是$x^2 - x - 1$的根，其导数为$2\varphi - 1 = \sqrt{5}$。因此$\Omega \cong \mathbb{Z}[\varphi]/(\sqrt{5})$有$5$个元素，长度为$1$。该态射在素数$5$之外是étale的。对于$\mathbb{Z}[\sqrt{5}]$，有$20$个元素，长度为$3$，且素数$2$也发生分岔。在取倒数$2$后，两个环相等。较大的环在$2$上是正则的，因为它在$\mathbb{Z}$处是étale的，而较小的环则不是，由@chk:smo-regular中的问题1可知。
:::

::: solution exr:smo-conic-three
$F = x^2 + y^2 - 3z^2$的导数是$2x$、$2y$和$-6z$。光滑态射的纤维是光滑的（@prop:smo-permanence）。反之，设在一个坐标图中，方程的导数在某点不等于$0$。那么由@lem:smo-minor可知，该态射在该点是光滑的。

于是我们来看坐标图。在坐标图$z = 1$中，导数是$2x$和$2y$。当$p \ge 5$时，在特征$0$下，它们只在原点处为零，并且在该处$-3 \neq 0$。当$p = 3$时，它们在原点处为零，而该点在这条圆锥曲线上。在坐标图$x = 1$中，方程是$1 + y^2 - 3z^2 = 0$，导数是$2y$和$-6z$。当$p = 3$时，二者在$y = 0$时都为零，但此时$1 = 0$。当$p \ge 5$时，二者只在$y = z = 0$处为零，并且$1 \neq 0$。坐标图$y = 1$的情形相同。

当$p = 2$时，方程是$(x + y + z)^2 = 0$。纤维在任何点处都不约化，所以它处处都不光滑。因此，$2$和$3$是$X$及其仿射部分的不良素数。$X \to \operatorname{Spec}\mathbb{Z}$不光滑的点是：纤维在$2$上方的所有点，以及$3$上方的点$(0 : 0 : 1)$。
:::

::: solution exr:smo-etale-field
如练习中所示的不相交并集由@ex:smo-etale可知是平展的，并且是有限型的。

设$X$在$k$上是有限型的平展（étale）态射。由@prop:smo-unramified可知，每个局部环$\mathcal{O}_{X,x}$都是一个域，即$\kappa(x)$，并且它是$k$上的有限可分扩张。设$U = \operatorname{Spec} B$为一个仿射开集。环$B$是诺特环，且每个素理想都是极大理想，因为所有局部环都是域。所以$B$是Artin环。由@thm:nart-structure可知，它是其局部环$B_i = \kappa(x_i)$的有限乘积。因此$U$是一个有限离散空间。由于$X$是有限多个这样的$U$之并，它也是一个有限离散空间。因此，它是其点$\operatorname{Spec}\kappa(x)$的不交并。
:::

::: hint exr:smo-composition
首先让$f$和$g$在$Y$上的仿射开集相等。然后将两个表示合并为一个。雅可比矩阵有一个零块。
:::

::: solution exr:smo-composition
*公共仿射开集。* 设$y = f(x)$。在$Y$中存在一个仿射开集$\operatorname{Spec} B \ni y$，使得$B$在环$A$上是标准光滑的，其中$\operatorname{Spec} A \subseteq S$。存在一个仿射开集$\operatorname{Spec} B' \ni y$，以及它上面的一个仿射开集$\operatorname{Spec} C' \ni x$，使得$C'$在环$B'$上是标准光滑的。由@prop:schm-basis的第3部分可知，交集中存在一个开集$W \ni y$，它在两边都是基本开集。因此$W = \operatorname{Spec} B_b = \operatorname{Spec} B'_{b'}$，其中$b \in B$和$b' \in B'$。由@lem:smo-minor可知，环$B_b$在$A$上是标准光滑的。基变换$C = C'_{b'}$在$B'_{b'} = B_b$上是标准光滑的，并且$x \in \operatorname{Spec} C$。因此我们可以写成$B$，对$B_b$。

*一个表示。* 设$B = A[x_1, \dots, x_n]/(f_1, \dots, f_r)$，且设$C = B[y_1, \dots, y_m]/(g_1, \dots, g_q)$。把$g_i$的系数提升为$A[x_1, \dots, x_n]$中的多项式。这样得到$G_i \in A[x_1, \dots, x_n, y_1, \dots, y_m]$。
$$ C = A[x_1, \dots, x_n, y_1, \dots, y_m]/(f_1, \dots, f_r, G_1, \dots, G_q) . $$
取对应于变量$x_1, \dots, x_r, y_1, \dots, y_q$的子式。$f_i$中不含$y_j$，所以矩阵是
$$ \begin{pmatrix} \partial f_i/\partial x_j & 0 \\ \partial G_i/\partial x_j & \partial G_i/\partial y_j \end{pmatrix} . $$
它的行列式是两个给定余子式的乘积，因此属于$C$中的单位。故$C$在$A$上是标准光滑的。相对维数为$(n + m) - (r + q) = (n - r) + (m - q)$。
:::

::: solution exr:smo-product-map
源是$\operatorname{Spec} k[t][x, y]/(xy - t)$，它在$\operatorname{Spec} k[t]$上，导数为$y$和$x$。在原点之外，其中一个导数不等于$0$。因此，$m$在该处光滑，相对维数为$2 - 1 = 1$（@lem:smo-minor）。在原点处，$\Omega$的纤维维数为$2$。如果$m$在原点处光滑，那么$\Omega$在原点附近是自由模，秩为$2$。但是原点的每个邻域内还有其他点，而在这些点上秩为$1$。所以$m$在原点处不光滑。

对于$x^2y$，导数是$2xy$和$x^2$。若在某点处$x \neq 0$，则该态射在该处光滑，相对维数为$1$。若$x = 0$，则两个导数都是$0$，并且$\Omega$的秩为$2$。这样的点的每个邻域内都有满足$x \neq 0$的点，而在这些点上秩为$1$。和前面一样，该态射在这些点处不光滑。因此，无论特征如何，它恰好只在$D(x)$上光滑。
:::

::: solution exr:smo-products
1. 投影给出从$p^\ast\Omega_{X/S}$和$q^\ast\Omega_{Y/S}$到$\Omega_{X \times_S Y/S}$的态射（@prop:smo-sheaf-rules），所以它们给出一个从这两个对象之和出发的态射。只需证明它在覆盖乘积的仿射开集$\operatorname{Spec} B \times_{\operatorname{Spec} A}\operatorname{Spec} C$上是同构。设$B = A[x_i]/(f_j)$和$C = A[y_l]/(g_m)$，其中变量和方程可以任意选取。那么$B \otimes_A C = A[x_i, y_l]/(f_j, g_m)$。由@prop:smo-jacobian可知，其微分模的生成元是$dx_i$、$dy_l$，关系是$df_j = 0$、$dg_m = 0$。第一组关系只涉及$dx_i$，第二组只涉及$dy_l$。所以该模是$\Omega_{B/A} \otimes_A C$与$B \otimes_A \Omega_{C/A}$的和。
2. 乘积在$k$上光滑，相对维数为$a + b$（@prop:smo-permanence）。将@lem:smo-det应用于第1部分中的和。行列式的拉回等于拉回的行列式，因为基拉回后仍是基。由此得到$\omega_{X \times Y} \cong p^\ast\omega_X \otimes q^\ast\omega_Y$。对$\mathbb{P}^1_k \times \mathbb{P}^1_k$，我们得到$p^\ast\mathcal{O}(-2) \otimes q^\ast\mathcal{O}(-2)$。
:::

::: solution exr:smo-lean
`Ω[S⁄R]`是Mathlib中`KaehlerDifferential R S`的名称。变量的微分构成的基是`KaehlerDifferential.mvPolynomialBasis`。

```lean
import Mathlib.RingTheory.Kaehler.Polynomial

open KaehlerDifferential in
example (R I : Type*) [CommRing R] :
    Module.Free (MvPolynomial I R) (Ω[MvPolynomial I R⁄R]) :=
  Module.Free.of_basis (KaehlerDifferential.mvPolynomialBasis R I)
```

纸面上：从$B = R[x_i : i \in I]$到模$M$的$R$-导子$D$由元素$D(x_i)$给出，并且每个元素$m_i \in M$的选择都会出现，其中$D(f) = \sum_i (\partial f/\partial x_i)\,m_i$。所以以$dx_i$为基的自由模具有$\Omega_{B/R}$的泛性质。这是@prop:smo-jacobian在没有方程时的情形，并且$I$可以是无限的。
:::

::: solution exr:smo-fifty
1. 该程序（或第2部分中的数字）给出不良素数。例如，$a = -1$、$b = 0$给出$37$，而$a = 2$、$b = 3$给出$5, 7, 29$。素数$3$是当$a = 0$时$10$曲线的不良素数，且对其他曲线都不是。恰好有$18$条曲线只有一个不良素数。最大的不良素数是$36899$，出现在$a = -1$和$b = 9$中。

2. $g = y^2 + y - x^3 - ax - b$对$y$的导数是$2y + 1$。当$p = 2$时它等于$1$，所以$2$永远不是坏的。数$64a^3 + 27(4b + 1)^2$是奇数，因此该结论对$p = 2$成立。设$p$是奇数，并令$c = 4b + 1$。奇点满足$y = -1/2$和$4g = (2y + 1)^2 - (4x^3 + 4ax + c)$。因此$x$是$h = 4x^3 + 4ax + c$及其导数$3x^2 + a = h'/4$的公共根。反之，每个公共根都给出一个奇点。所以$p$是坏的，当且仅当$h$在$\overline{\mathbb{F}}_p$上有一个重根。这意味着$h/4 = x^3 + ax + c/4$的判别式为$0$。由 A5@prop:cgal-cubic-formula可知，它等于$-4a^3 - 27(c/4)^2 = -(64a^3 + 27c^2)/16$。这个公式是系数为整数的恒等式，因此在每个特征下都成立。
:::

::: hint exr:smo-open-diagonal
在第1部分中，证明对角线的理想是有限型的，并使用中山引理。在第2部分中，找出带提升的$J = J^2$。
:::

::: solution exr:smo-open-diagonal
*注记。* 设$i : Z \to O$是闭浸入，其理想$\mathcal{I}$是有限型的，并且在$i(Z)$的每一点附近都有$\mathcal{I} = \mathcal{I}^2$。那么$i$是开浸入。事实上，设$z \in i(Z)$。$\mathcal{I}$在$z$处的纤维是$\mathcal{I}_z/\mathfrak{m}_z\mathcal{I}_z$，且$\mathcal{I}_z = \mathcal{I}_z^2 \subseteq \mathfrak{m}_z\mathcal{I}_z$。所以该纤维是$0$。由@prop:qcoh-nakayama可知，在$z$的一个开邻域$V$上有$\mathcal{I} = 0$。因此$V \subseteq i(Z)$，并且$i$在$V$上是同构。于是$i(Z)$是开集，且$i$在这个开子概形上是同构。

1. 设$\Delta$是到$X \times_S X$的开子概形$O$中的闭浸入，其理想为$\mathcal{I}$。集合$\Delta(X)$被集合$\operatorname{Spec} B \otimes_A B$覆盖，其中$B$在$A$上由有限多个元素$b_1, \dots, b_n$生成。在这些集合上，理想$I$由所有$\delta(b)$生成，如同@prop:smo-diagonal的证明中那样。$\delta(bb')$的公式表明，$\delta(b_1), \dots, \delta(b_n)$已经足够。因此$\mathcal{I}$在$\Delta(X)$附近是有限型的。如果$f$是非分歧的，那么$\mathcal{I}/\mathcal{I}^2 = \Omega_{X/S} = 0$，也就是说，在这些集合上有$I = I^2$。由注记可知，$\Delta$是开浸入。反之，如果$\Delta$是开浸入，我们可以取$O = \Delta(X)$和$\mathcal{I} = 0$。所以$\Omega_{X/S} = 0$。
2. 设$\operatorname{Spec} B \subseteq X$是仿射开集，设$\operatorname{Spec} B/J$是它在$Y$中的原像。平展（étale）态射是局部有限表示的，所以$J$是有限生成的（@prop:mph-presentation）。考虑测试方块，其中$T_0 = \operatorname{Spec} B/J$、$T = \operatorname{Spec} B/J^2$，映射为恒等映射$T_0 \to \operatorname{Spec} B/J$和包含映射$T \to \operatorname{Spec} B$。由@thm:smo-lifting可知，存在$X$上的提升$T \to Y$。它是$B$-代数同态$B/J \to B/J^2$。所以$J$在$B/J^2$上的作用是$0$，且$J = J^2$。由注记可知，$i$是开浸入。
:::

::: solution exr:smo-etale-maps
有限呈现。我们可以取$S = \operatorname{Spec} A$、$Y = \operatorname{Spec} B$和$X = \operatorname{Spec} C$。设$b_1, \dots, b_m$在$A$上生成$B$，$c_1, \dots, c_n$在$A$上生成$C$。满射$A[y_1, \dots, y_m, x_1, \dots, x_n] \to C$由$y_i \mapsto h^\flat(b_i)$和$x_j \mapsto c_j$给出，其核是有限生成的（@prop:mph-presentation）。生成元的像生成$B[x_1, \dots, x_n] \to C$的核。因此$h$是局部有限呈现的。

提升。设给定一个关于$h$的检验方块：$u : T_0 \to X$和$v : T \to Y$满足$v|_{T_0} = h \circ u$。我们把$v$与$Y \to S$复合。由于$X$在$S$上是平展的，存在唯一的$S$-态射$w : T \to X$满足$w|_{T_0} = u$。我们必须证明$h \circ w = v$。两者都是$S$-态射$T \to Y$，且在$T_0$上的限制都是$h \circ u$。由于$Y$在$S$上是无分歧的，二者相等。所以$w$是$h$的提升。另一个$h$的提升也是$S$上的提升，因此它等于$w$。由@thm:smo-lifting的第3部分可知，$h$是平展的。

从$Y$我们只用到它在$S$上是无分歧的。
:::

::: solution exr:smo-not-reduced
设 $\theta = t^{1/p}$ 和 $K = k(\theta)$。多项式 $u^p - t$ 在 $k$（A5，@ex:sepn-xp-t）上不可约，因此 $k[u]/(u^p - t) = K$。

1. 在$U$上取$u = x/y$，则$U = \operatorname{Spec} k[u, y, 1/y]/(u^p - t) = \operatorname{Spec} K[y, 1/y]$。这是主理想整环的一个局部化。一般点处的局部环是域$K(y)$。在其他点处，局部环是环$K[y]_{(h)}$，其中$h \neq y$是首一不可约多项式，它是一个离散赋值环。因此$U$是维数为$1$的正则环。在原点处，令$\mathfrak{m} = (x, y)$为平面局部环中的极大理想。方程$x^p - ty^p$属于$\mathfrak{m}^p \subseteq \mathfrak{m}^2$，且不等于$0$。所以$X$在该点处不正则（@cor:rlr-hypersurface）。
2. 我们有$U \times_k \operatorname{Spec} k' = \operatorname{Spec} k'[u, y, 1/y]/((u - \theta)^p)$。函数$u - \theta$是幂零的，且不为$0$。因此该概形不是约化的。$x^p - ty^p$的两个偏导数都是$0$。所以$\Omega_{X/k}$是秩为$2$的自由模。但$X$是平面上的一条曲线，维数为$1$。由@thm:smo-regular可知，$X$在$k$上的任何一点处都不光滑。
3. 在局部坐标卡$z = 1$中，环是$k[x, y]/(x^p + sy^p + t)$。它是下列环的一个局部化
$$ \mathbb{F}_p[s, t, x, y]/(t + x^p + sy^p) \cong \mathbb{F}_p[s, x, y] , $$
因为我们只对$\mathbb{F}_p[s, t]$中不为$0$的元素取逆。多项式环是正则的（@prop:rlr-polynomial），其局部化也是正则的。在坐标卡$y = 1$中，我们用同样的方法从$x^p + s + tz^p = 0$中解出$s$。不在两个坐标卡中的点满足$y = z = 0$，所以$x^p = 0$，这样的点不存在。因此该曲线是正则的。在每个坐标卡中，两个偏导数都是$0$，所以$\Omega$的秩为$2$。维数是$1$，且该曲线在$k$上的任何一点处都不光滑。
:::

::: hint exr:smo-section
在仿射集上，该截面是一个同态$B \to A$。对$A \to B \to A$来说，@eq:smo-second说的是什么？
:::

::: solution exr:smo-section
选取仿射开集$\operatorname{Spec} B \ni x$（在$X$中）和$\operatorname{Spec} A \ni s$（在$S$中），使得$B$在$A$上是标准光滑的。集合$\sigma^{-1}(\operatorname{Spec} B) \cap \operatorname{Spec} A$是$s$的一个开邻域，因此它包含某个满足$a \in A$的$D(a) \ni s$。把$A$换成$A_a$，把$B$换成$B_a$。现在$\sigma$把$\operatorname{Spec} A$映入$\operatorname{Spec} B$。若$\sigma(s') \in \operatorname{Spec} B$，则$s'$是它在$\operatorname{Spec} A$中的像。因此$\sigma(S) \cap \operatorname{Spec} B$是映射$\sigma^\flat : B \to A$的像，作为闭子概形。令$J$为其核。对于$B = A[x_1, \dots, x_n]/(f_1, \dots, f_r)$和$a_i = \sigma^\flat(x_i)$，它由$x_1 - a_1, \dots, x_n - a_n$生成。

对$A \to B \to B/J = A$，我们使用@eq:smo-second。结构映射$A \to B \to B/J^2$是$B/J^2 \to A$的一个截面。所以$\beta$是单射，且其像是直和因子。由于$\Omega_{A/A} = 0$，映射
$$ \beta : J/J^2 \to A \otimes_B \Omega_{B/A}, \qquad g \mapsto 1 \otimes dg , $$
是同构。与$\kappa(s) = \kappa(x)$作张量积。我们得到向量空间之间的同构$J \otimes_B \kappa(x) \to \Omega_{X/S} \otimes \kappa(x)$，其维数为$d$。选取$g_1, \dots, g_d \in J$，使其类构成$J \otimes_B \kappa(x)$的基。由@prop:qcoh-nakayama可知，它们在$x$附近生成$J$。它们的微分构成$\Omega_{X/S} \otimes \kappa(x)$的基，所以由@thm:smo-etale-local可知，它们是在$x$附近的平展坐标。取一个开集作为$U$，使两者都在该开集上成立。
:::

::: solution exr:smo-dense
1. 由@def:smo-smooth可知，这个集合是开集。设$V \subseteq X$是一个非空开集，并设$\operatorname{Spec} B \subseteq V$是非空的仿射开集。设$\eta$是$B$的极小素理想。局部环$B_\eta$只有一个素理想，并且是约化的，所以它的极大理想是$0$。因此$\mathcal{O}_{X,\eta}$是一个域，且$X$在$\eta$处是正则的。由于$k$是完美域，所以$X$在$\eta$处是光滑的（@thm:smo-regular）。因此$V$包含一个光滑点。
2. 取$\operatorname{Spec} k[x, y]/(x^p - t)$，并令$k = \mathbb{F}_p(t)$。这是域$K = k(t^{1/p})$上的$\operatorname{Spec} K[y]$，因此它是约化的，甚至是正则的，维数为$1$。$x^p - t$的两个偏导数都是$0$，所以$\Omega$在每一点的秩为$2$。由@thm:smo-regular可知，该概形在$k$上的任何一点处都不光滑。
:::

::: hint exr:smo-minkowski
在第1部分中，$\mathbb{Z}[x_1, \dots, x_n]$的局部环维数为$n + 1$，其极大理想由$p$和$n$个方程生成。在第3部分中，考察$K$的判别式。
:::

::: solution exr:smo-minkowski
1. 闭点在有限态射下的像仍是闭点（@prop:mph-finite-closed），所以$x$位于素理想$p$之上。由@def:smo-smooth可得$\mathcal{O}_{X,x} = R/(f_1, \dots, f_n)$，其中$R$是$P = \mathbb{Z}[x_1, \dots, x_n]$在极大理想$\mathfrak{n}$处的局部环，且$p \in \mathfrak{n}$。环$R$是正则的（@prop:rlr-polynomial）。理想$\mathfrak{n}/(p)$在$\mathbb{F}_p[x_1, \dots, x_n]$中的高度为$n$（@prop:rlr-polynomial-local），而$(0) \subset (p)$又增加了一步。所以$\dim R \ge n + 1$。

   由@prop:smo-unramified可知，$\mathcal{O}_{X,x}$的极大理想由$p$生成。所以$R$的极大理想由$n + 1$个元素$p, f_1, \dots, f_n$生成。故$\dim R = n + 1$，且这些元素构成正则参数系。由@prop:rlr-quotient可知，$\mathcal{O}_{X,x}$是维数为$1$的正则环。所以它是离散赋值环（@prop:rlr-dimension-one），其极大理想为$(p)$。
2. 由于$f$是有限的，所以$X = \operatorname{Spec} B$，其中$B$是有限生成的$\mathbb{Z}$-模。$B$的每个局部环都是某个闭点处局部环的局部化。因此所有局部环都是整环。由于$X$是连通的、诺特的和非空的，所以它是整的，如同@chk:smo-regular中第2题所述。因此$B$是整环。由第1部分可知，闭点下方的每个素理想$p$在$B$中都不是$0$。若某素理想$q$在$B$中是$0$，则所有点都位于$q$之上，而这是矛盾的。所以$\mathbb{Z} \subseteq B$，且$B$的分式域$K$是$\mathbb{Q}$的有限扩张。$B$在极大理想处的局部环都是整闭的，所以$B$是整闭的（@prop:intx-normal-local）。它还是$\mathbb{Z}$上的整扩张。所以$B = \mathcal{O}_K$。由第1部分可知，没有素理想$p$在$K$中分歧：$p$上方$\mathcal{O}_K$的极大理想在$p\,\mathcal{O}_K$中出现的指数为$1$。
3. 这是数论部分的内容。Minkowski定理说，数域$K \neq \mathbb{Q}$的判别式$d_K$满足$\lvert d_K\rvert > 1$[@minkowski1891]（T2，@thm:geon-ramified-prime）。由Dedekind定理可知，$d_K$的每个素因子在$K$中都分歧（T2，@thm:ramk-discriminant）。所以$K = \mathbb{Q}$且$B = \mathbb{Z}$，并且$f$是同构。
:::
