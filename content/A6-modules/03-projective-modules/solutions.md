---
title: 答案与解法
---

## 自我检测

::: answer chk:proj-free
1. 提升是一个同态$g: \mathbb{Z} \to \mathbb{Z}$，满足$g(1) \equiv 5 \pmod 6$。因此，提升就是乘以$5 + 6t$，对每个$t \in \mathbb{Z}$各有一个。
2. 取生成元$e_1$、$e_2$和关系$4e_1 = 0$。序列$\mathbb{Z} \xrightarrow{A} \mathbb{Z}^2 \to \mathbb{Z}/4 \oplus \mathbb{Z} \to 0$与$A = \begin{pmatrix} 4 \\ 0 \end{pmatrix}$一起是正合的。
3. $ae_2$是$a$的第二列，而每一列都是某个矩阵的第二列，所以这个映射是满射。它的核是第二列为$0$的所有矩阵的集合，即$Se_{11}$。
:::

::: answer chk:proj-lifting
1. $\mathbb{Z} \to \mathbb{Z}/3$的截面$s$应满足$3s(1) = s(0) = 0$，所以$s(1) = 0$，进而$p(s(1)) = 0 \neq 1$。因此$0 \to \mathbb{Z} \xrightarrow{3} \mathbb{Z} \to \mathbb{Z}/3 \to 0$不分裂，由形式2可知$\mathbb{Z}/3$不是投射模。
2. $Q$是自由模的直和项，因此由形式3可知它是投射模。
3. 一个$k$-模是向量空间，因此它有基且是自由的。自由模是投射的。
:::

::: answer chk:proj-examples
1. 幂等元是$0$、$1$、$5$和$6$，因为$25 \equiv 5$且$36 \equiv 6 \pmod{10}$。令$R = \mathbb{Z}/10$，则$R = 5R \oplus 6R$，其中$5R = \{0, 5\} \cong \mathbb{Z}/2$，$6R = \{0, 2, 4, 6, 8\} \cong \mathbb{Z}/5$。自由$R$-模有$10^n$个元素，所以两个直和项都不是自由模。
2. 每个$Se_{jj}$都同构于列空间$k^3$，所以直和的维数为$6$。自由$S$-模的维数必是$9$的倍数，所以它不是自由模。
3. 第$\mathbb{Q}$项由$1$生成，$\mathbb{Q}[x]$是主理想整环，因此如果$\mathbb{Q}$是投射模，则由@thm:proj-pid-free可知它必为自由模。非零自由$\mathbb{Q}[x]$-模对$\mathbb{Q}$的维数是无限的，而$\mathbb{Q}$的维数是$1$。
:::

::: answer chk:proj-ideal
1. 由@eq:proj-ideal：$4$和$6$在$I$（$b = 0$）中，$3 + \sqrt{-5}$在$I$中，而$1 + 2\sqrt{-5}$不在，因为$1 \not\equiv 2 \pmod 2$。
2. $\varphi(2) = (-2, 1 - \sqrt{-5})$，$\varphi(1 + \sqrt{-5}) = \bigl(-1 - \sqrt{-5}, \tfrac{(1 - \sqrt{-5})(1 + \sqrt{-5})}{2}\bigr) = (-1 - \sqrt{-5}, 3)$。它们正是@eq:proj-ideal-idempotent的两列。
3. $(r, s) = (-1 - \sqrt{-5}, 2)$，因为 $2(-1 - \sqrt{-5}) + (1 + \sqrt{-5}) \cdot 2 = 0$。
:::

::: answer chk:proj-idempotents
1. $e^2 = \begin{pmatrix} 4 - 2 & -4 + 2 \\ 2 - 1 & -2 + 1 \end{pmatrix} = e$，且$\operatorname{tr} e = 1$。在列向量上，像是$(2, 1)$张成的直线，核是$(1, 1)$张成的直线。
2. 不能。共轭保持秩，单位矩阵的秩为$2$，而在$M_2(\mathbb{Q})$中，迹为$1$的幂等元由@prop:proj-trace-rank可知其秩为$1$。
3. $ue = (3u_1, u_2)$，所以像是$3R \oplus R$，有$2 \cdot 6 = 12$个元素。它是投射模，但不是自由模，因为自由$R$-模有$6^n$个元素。
:::

::: answer chk:proj-stably-free
1. 是：$2 \cdot (-1) + 3 \cdot 1 = 1$。由@exr:proj-length-two可知，核的基是$(-3, 2)$。
2. 由@prop:proj-sphere，$K \oplus R \cong R^3$，所以$R \oplus R \oplus K \cong R \oplus R^3 = R^4$。
3. 不能。若$3R \oplus R^m \cong R^n$，数元素得$2 \cdot 6^m = 6^n$，这是不可能的，因为左边是$2^{m + 1}3^m$。
:::

::: answer chk:proj-resolutions
1. $0 \to \mathbb{Z}^2 \xrightarrow{D} \mathbb{Z}^2 \to \mathbb{Z}/4 \oplus \mathbb{Z}/6 \to 0$，其中$D = \operatorname{diag}(4, 6)$。
2. $d_1(y, -x) = xy - yx = 0$。因为$d_2(r) = (-yr, xr)$，元素$r = -1$给出$(y, -x)$。
3. 这个序列是正合的，但它不是自由分解，因为$kx$在$k$上的维数是$1$，而自由$R$-模的维数是偶数。
:::

## 习题

::: solution exr:proj-z2-z4
1. $p(n) = 0$当且仅当$n$是偶数，所以$\ker p = \{0, 2\}$。映射$\mathbb{Z}/2 \to 2R$，$1 \mapsto 2$，是双射，而且是$R$-线性的，因为在$R$中有$r \cdot 2 = 2(r \bmod 2)$。
2. 设$s$是一个同态，且$x = s(1)$。则$2x = s(2 \cdot 1) = s(0) = 0$，所以$x \in \{0, 2\}$，且$p(x) = 0 \neq 1$。
3. 由2，序列$0 \to 2R \to R \xrightarrow{p} \mathbb{Z}/2 \to 0$不分裂，所以由@thm:proj-equivalent的形式2可知$\mathbb{Z}/2$不是投射模。由1，它同构于$R$的子模$2R$。
:::

::: solution exr:proj-z2-z6
1. 令$s(n \bmod 2) = 3n \bmod 6$。它是良定义的，因为在$R$中$3 \cdot 2 = 0$；它是$R$-线性的，且$p(3) = 1$。所以约化映射分裂，$\mathbb{Z}/2$是$R$的直和项，因此它是投射模。在@prop:proj-crt-summands的记号中，$s$就是同构$\mathbb{Z}/2 \cong 3R$。
2. $9^2 = 81 = 6 \cdot 12 + 9$，所以$9$是幂等元。模$9R = \{0, 9, 6, 3\}$是阶为$4$的循环模，映射$R \to 9R$，$r \mapsto 9r$，其核为$\{0, 4, 8\} = 4R$，所以$9R \cong R/4R \cong \mathbb{Z}/4$。由@eq:proj-ring-split，它是$R$的直和项，所以$\mathbb{Z}/4$是$\mathbb{Z}/12$上的投射模。
3. 不能。如同@exr:proj-z2-z4，约化映射$R \to \mathbb{Z}/2$的截面$s$满足$2s(1) = 0$，所以$s(1) \in \{0, 6\}$，是偶数。因此这个序列不分裂。
:::

::: solution exr:proj-zn-not-projective
1. $\mathbb{Z} \to \mathbb{Z}/n$的截面$s$满足在$\mathbb{Z}$中$ns(1) = s(0) = 0$，所以$s(1) = 0$，进而$p(s(1)) = 0 \neq 1$。这个序列不分裂。
2. $\mathbb{Z}/n$由$1$生成。若其是投射的，则由@thm:proj-pid-free可知它是自由的，因而同构于$\mathbb{Z}^r$。但$\mathbb{Z}/n$是有限且非零的，而$\mathbb{Z}^r$是$0$或无限的。
3. 对于$f: \mathbb{Z}/n \to \mathbb{Z}$，$nf(1) = f(0) = 0$，所以$f = 0$。恒等映射的一个提升$g$会满足$pg = \mathrm{id}$，但$g = 0$且$\mathrm{id} \neq 0$。
:::

::: solution exr:proj-trace-rank
1. $e^2$的行是$(1, 0, 2)e = (1, 0, 2)$、$(0, 1, 3)e = (0, 1, 3)$和$0$。所以$e^2 = e$、$\operatorname{tr} e = 2$和$e$的秩是$2$，正如@prop:proj-trace-rank所预测的。
2. 第$(1, 0, 0)$、$(0, 1, 0)$、$(2, 3, 0)$列张成平面$v_3 = 0$，即像空间。核由$v_1 + 2v_3 = 0$和$v_2 + 3v_3 = 0$给出，因此是过原点且由$(-2, -3, 1)$张成的直线。
3. 设矩阵$g$的列向量为$(1, 0, 0)$、$(0, 1, 0)$和$(-2, -3, 1)$，它们构成像空间的一组基，后接核空间的一组基。其行列式为$1$，而矩阵$eg$的列向量为$(1, 0, 0)$、$(0, 1, 0)$和$0$，即为$g \operatorname{diag}(1, 1, 0)$。
4. 化简结果为 $\begin{pmatrix} 1 & 0 & 0 \\ 0 & 1 & 1 \\ 0 & 0 & 0 \end{pmatrix}$。将 $e^2 = e$ 对 $2$ 取模可得其幂等性。它的迹在 $\mathbb{F}_2$ 中为 $2 = 0$，秩为 $2$。
:::

::: solution exr:proj-sum-projective
1. 由@prop:proj-crt-summands，$3R \oplus 4R = R$，它是秩为$1$的自由模。
2. 由@prop:proj-direct-sum可知，它需要$\mathbb{Z}/2$才是投射的，但由@exr:proj-zn-not-projective可知它并非如此。
3. 由@prop:proj-columns，$S \cong V^2 = V \oplus V$。
:::

::: solution exr:proj-rank-one-q
1. 如果$e$是秩为$1$的幂等矩阵，则$\operatorname{tr} e = 1$由@prop:proj-trace-rank得，所以$d = 1 - a$，且$\det e = 0$，因为秩小于$2$。因此$a(1 - a) - bc = 0$。反之，若$d = 1 - a$且$a(1 - a) = bc$，则$\operatorname{tr} e = 1$且$\det e = 0$，而提示中的恒等式说明$e^2 - e = 0$。由于$\det e = 0$且$e \neq 0$，其秩为$1$。
2. 由$a = 0$：$d = 1$和$bc = 0$。因此幂等元是：$b \in \mathbb{Q}$中$\begin{pmatrix} 0 & b \\ 0 & 1 \end{pmatrix}$，以及$c \in \mathbb{Q}$中$\begin{pmatrix} 0 & 0 \\ c & 1 \end{pmatrix}$。
3. 它们秩相同，因此通过@prop:proj-trace-rank相互共轭。对于$f = \begin{pmatrix} 0 & 1 \\ 0 & 1 \end{pmatrix}$，像空间由$(1, 1)$张成，核由$(1, 0)$张成。由$g = \begin{pmatrix} 1 & 1 \\ 1 & 0 \end{pmatrix}$可知，$fg$的列向量为$(1, 1)$和$0$，所以$fg = g\operatorname{diag}(1, 0)$。
:::

::: solution exr:proj-q-not-projective
假设$F = i(\mathbb{Q}) \oplus Q'$，其中$F$是以$(b_j)$为基的自由模，且$i$是单射。则$i(1) = \sum c_j b_j \neq 0$，因此有某个$c_j \in \mathbb{Z}$不等于$0$。对每个$t$，$i(1) = 2^t i(2^{-t})$，且$i(2^{-t})$的坐标都是整数，所以对每个$t$，$2^t$都整除$c_j$。这对$c_j \neq 0$是不可能的。因此$\mathbb{Q}$不是自由模的直和项，由@thm:proj-equivalent可知它不是投射模。
:::

::: solution exr:proj-triangular
1. $e_{11}$和$e_{22}$是幂等元，且满足$e_{11} + e_{22} = 1$，因此@eq:proj-ring-split与$e = e_{11}$相乘得到$R = Re_{11} \oplus Re_{22}$。乘积$ae_{jj}$保持矩阵$a$的第$j$列。上三角矩阵的第$1$列仅包含元素$(1, 1)$，所以$Re_{11}$是维度为$1$的矩阵集合$\begin{pmatrix} x & 0 \\ 0 & 0 \end{pmatrix}$，而$Re_{22}$是维度为$2$的$\begin{pmatrix} 0 & y \\ 0 & z \end{pmatrix}$集合。
2. $R$具有维度$3$，因此自由模的维度是$3$的倍数。既非$1$也非$2$。各个直和项的维度不同，所以它们不相等。
3. 设 $q\begin{pmatrix} 0 & y \\ 0 & z \end{pmatrix} = z$。由于 $\begin{pmatrix} a & b \\ 0 & d \end{pmatrix}\begin{pmatrix} 0 & y \\ 0 & z \end{pmatrix} = \begin{pmatrix} 0 & ay + bz \\ 0 & dz \end{pmatrix}$，映射 $q$ 是 $R$-线性的，并且是满射。假设 $s$ 是一个截面。那么 $v = s(1)$ 具有 $q(v) = 1$，所以 $v = \begin{pmatrix} 0 & y \\ 0 & 1 \end{pmatrix}$ 对某个 $y$ 成立。矩阵 $e_{12} = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}$ 具有 $d = 0$，因此它在 $S_2$ 上的作用为 $0$，且 $e_{12}v = s(e_{12} \cdot 1) = 0$。但 $e_{12}v = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix} \neq 0$。所以 $q$ 没有截面，且 $S_2$ 不是投射模。
:::

::: solution exr:proj-length-two
1. $(a_1\ a_2)(-a_2, a_1) = 0$。设$a_1u + a_2v = 0$和$t = b_1v - b_2u$。则$ta_1 = a_1b_1v - b_2a_1u = a_1b_1v + a_2b_2v = v$，且$-ta_2 = -b_1a_2v + a_2b_2u = a_1b_1u + a_2b_2u = u$。所以$(u, v) = t(-a_2, a_1)$。若$t(-a_2, a_1) = 0$，则$t = t(a_1b_1 + a_2b_2) = 0$。所以$(-a_2, a_1)$是一组基。
2. 它的行列式是 $a_1b_1 + a_2b_2 = 1$，是一个单位元，因此它是可逆的。
3. $(1 + x) \cdot 1 + x \cdot (-1) = 1$，所以 $b = (1, -1)$。核的基是 $(-x, 1 + x)$，行是 $\begin{pmatrix} 1 + x & x \\ 1 & 1 \end{pmatrix}$的第一行，行列式为 $1$。
:::

::: solution exr:proj-resolve-z4
1. 在$\mathbb{Z}/4$上乘以$2$，其核为$\{0, 2\}$，像为$\{0, 2\}$，而约化$R \to \mathbb{Z}/2$的核也是$\{0, 2\}$。所以该序列在每处都正合。
2. 假设$0 \to R^{n_t} \to \cdots \to R^{n_0} \to \mathbb{Z}/2 \to 0$正合。各阶分别为$4^{n_i}$和$2$，而@lem:exsq-alternating-product说明它们的交错积为$1$。它的形式为$2^{\pm 1} \cdot 4^c = 2^{2c \pm 1}$，其中$c \in \mathbb{Z}$，它永远不等于$1$，因为$2c \pm 1$是奇数。
:::

::: solution exr:proj-compute-ideal
1. 若$v = c + d\sqrt{-5}$，则$3u + (1 + \sqrt{-5})v$满足：对$u = u_1 + u_2\sqrt{-5}$，有$a - b = 3(u_1 - u_2) - 6d$，所以$a \equiv b \pmod 3$。反之，$a + b\sqrt{-5} = b(1 + \sqrt{-5}) + (a - b)$，其中$3 \mid a - b$。
2. 对于$x = 3u + (1 + \sqrt{-5})v$，$\tfrac{-1 + \sqrt{-5}}{3}x = (-1 + \sqrt{-5})u - 2v \in R$，由于$(1 + \sqrt{-5})(-1 + \sqrt{-5}) = -6$。那么$\psi\varphi(x) = 3x + (1 + \sqrt{-5})\tfrac{-1 + \sqrt{-5}}{3}x = 3x - 2x = x$。
3. 列是$\varphi(3) = (3, -1 + \sqrt{-5})$和$\varphi(1 + \sqrt{-5}) = (1 + \sqrt{-5}, -2)$，所以$e = \begin{pmatrix} 3 & 1 + \sqrt{-5} \\ -1 + \sqrt{-5} & -2 \end{pmatrix}$。矩阵$e^2$的元素是$9 - 6 = 3$、$(3 - 2)(1 + \sqrt{-5})$、$(3 - 2)(-1 + \sqrt{-5})$和$-6 + 4 = -2$，所以$e^2 = e$，且$\operatorname{tr} e = 1$。`TestIdealThree`验证了这些内容，并确定秩为$1$。
4. $e = 1 - e_I$，其中$e_I$是@eq:proj-ideal-idempotent的矩阵。因此$e$的像，即$\varphi(Q) \cong Q$，是$1 - e_I$的像，也就是映射$\psi$（从@eq:proj-psi-phi出发）的核，由@thm:proj-ideal-not-free同构于$I$。所以由@exr:proj-ideal-three的手算可知$Q \cong I$。
:::

::: solution exr:proj-lean-projective
两个自由模的乘积是自由模，Mathlib 将此作为实例。实例 `Module.Projective.of_free` 使其成为投射模，而 `infer_instance` 找到链。

```lean
example : Module.Projective ℤ (ℤ × ℤ) := by
  infer_instance
```
:::

::: solution exr:proj-dual-basis
假设$P$是投射模。选取一个具有基$(b_j)_{j \in J}$的自由模$F$，并有一个满射映射$\psi: F \to P$，令$\varphi$为一个截面，该截面由形式2的@thm:proj-equivalent保证存在。令$x_j = \psi(b_j)$，并设$f_j(x)$为$\varphi(x)$的坐标$j$。每个$f_j$都是一个同态，仅有限多个$\varphi(x)$的坐标非零，且$x = \psi\varphi(x) = \psi\bigl(\sum f_j(x)b_j\bigr) = \sum f_j(x)x_j$。

反之，设$\psi: R^{(J)} \to P$将$b_j$映射到$x_j$，且设$\varphi(x) = \sum f_j(x)b_j$。则$\varphi$是同态，且$\psi\varphi(x) = x$，所以$P$是自由模的直和项，因而它是投射模。

对于$I$，@eq:proj-psi-phi给出$x_1 = 2$、$x_2 = 1 + \sqrt{-5}$、$f_1(x) = -x$和$f_2(x) = \tfrac{1 - \sqrt{-5}}{2}x$，而$-2x + 3x = x$确实成立。
:::

::: solution exr:proj-ideal-three
1. 一个生成元$\alpha$会整除$3$和$1 + \sqrt{-5}$，所以它的范数会整除$N(3) = 9$和$N(1 + \sqrt{-5}) = 6$，从而整除$3$。没有元素的范数为$a^2 + 5b^2 = 3$，而范数为$1$的元素是$\pm 1$，由@exr:proj-compute-ideal可知它不在$Q$中，因为$1 \not\equiv 0 \pmod 3$。
2. 设$\lambda = \tfrac{1 + \sqrt{-5}}{2}$。则$\lambda \cdot 2 = 1 + \sqrt{-5}$和$\lambda(1 + \sqrt{-5}) = \tfrac{-4 + 2\sqrt{-5}}{2} = -2 + \sqrt{-5}$，且二者都在$Q$中。所以$\lambda I = (1 + \sqrt{-5}, -2 + \sqrt{-5})$包含$Q$中的$(1 + \sqrt{-5}) - (-2 + \sqrt{-5}) = 3$，因此$\lambda I = Q$。在域$\mathbb{Q}(\sqrt{-5})$中乘以$\lambda \neq 0$是单射，且是$R$-线性的，所以$I \cong Q$。
3. $Q \cong I$是投射的，但不是自由的，由@thm:proj-ideal-not-free可知。
:::

::: solution exr:proj-not-projective-m
1. $R^n/\mathfrak{m}R^n = (R/\mathfrak{m})^n = k^n$。理想$\mathfrak{m}$在$k$上由单项式$x^iy^j$（满足$i + j \geq 1$）张成，而$\mathfrak{m}^2 = (x^2, xy, y^2)$由满足$i + j \geq 2$的那些单项式张成。所以$x$和$y$的像是$\mathfrak{m}/\mathfrak{m}^2$的一组基。
2. $\mathfrak{m}(M \oplus N) = \mathfrak{m}M \oplus \mathfrak{m}N$，且商映射在每一组成部分中均成立。
3. 由@thm:proj-koszul，$0 \to R \xrightarrow{d_2} R^2 \xrightarrow{d_1} \mathfrak{m} \to 0$正合，因为$d_1$满射到$\ker \varepsilon = \mathfrak{m}$。如果$\mathfrak{m}$是投射模，则由形式2，该序列会分裂，所以$R^2 \cong \mathfrak{m} \oplus R$。由第1点和第2点，约化后的维数会给出$2 = 2 + 1$。所以$\mathfrak{m}$不是投射模。
:::

::: solution exr:proj-conjugate
1. 设$\alpha: R^n e \to R^n f$和$\beta: R^n(1 - e) \to R^n(1 - f)$是同构，且设$\theta(u) = \alpha(ue) + \beta(u(1 - e))$。由@thm:proj-idempotent的第2条，$R^n = R^n e \oplus R^n(1 - e) = R^n f \oplus R^n(1 - f)$，因此$\theta$是双射。它是左模$R^n$的自同态，所以$\theta(u) = ug$，其中$g \in M_n(R)$（@thm:lmod-end-free），$\theta^{-1}(u) = uh$同理。于是对所有$u$，$ugh = uhg = u$，所以$gh = hg = 1$。
2. $ueg = \theta(ue) = \alpha(ue)$在$R^n f$中，所以$uegf = ueg$。而$u(1 - e)g = \beta(u(1 - e))$在$R^n(1 - f)$中，所以$u(1 - e)gf = 0$。相加得，$ugf = ueg$对所有$u$成立，所以$gf = eg$和$f = g^{-1}eg$。
3. 在域上，秩为$r$的幂等元$e$和$f$，其像的维数为$r$，补空间的维数为$n - r$；而维数相同的向量空间同构。所以由第2条，$e$和$f$在相似意义下共轭。共轭矩阵有相同的秩。
:::

::: solution exr:proj-kaplansky
1. 设$M \neq 0$，取生成元$m_1, \dots, m_n$，使$n \geq 1$尽可能小。由于$m_1 \in \mathfrak{m}M$，且$M$的每个元素都是$m_i$的线性组合，所以$m_1 = r_1m_1 + \cdots + r_nm_n$，其中所有$r_i \in \mathfrak{m}$。若$1 - r_1$不是单位，它就会属于$\mathfrak{m}$，$1 = r_1 + (1 - r_1)$也会如此。所以$1 - r_1$是单位，$m_1 = (1 - r_1)^{-1}(r_2m_2 + \cdots + r_nm_n)$。于是$m_2, \dots, m_n$生成$M$，与$n$的选取矛盾。
2. 设$N = Rx_1 + \cdots + Rx_n$。由于$x_i$的像是$P/\mathfrak{m}P$的生成元集，故$P = N + \mathfrak{m}P$。所以$M = P/N$是有限生成的，且$M = \mathfrak{m}M$；由第1条，$M = 0$。
3. 由第2条，$p$是满射，所以由@thm:proj-equivalent的第2种形式，它可分裂，且$R^n \cong P \oplus K$，其中$K = \ker p$。于是$K$是有限生成的，因为它是$R^n$的商模。模$\mathfrak{m}$约化后得$k^n \cong P/\mathfrak{m}P \oplus K/\mathfrak{m}K$，所以$n = n + \dim_k K/\mathfrak{m}K$。于是$K = \mathfrak{m}K$，由第1条$K = 0$，且$p$是同构。
4. 在$\mathbb{Z}/4$中，非单位元是$0$和$2$，它们构成理想$2\mathbb{Z}/4$。在$k[x]/(x^2)$中，$a + bx$中满足$a \neq 0$的部分，其逆元为$a^{-1} - a^{-2}bx$，所以非单位元是形如$bx$的元素，它们构成理想$kx$。$\mathbb{Z}/2$由一个元素生成，所以若它在$\mathbb{Z}/4$上是投射的，它就应当是自由的，有$4^n$个元素。它有$2$个元素。
:::

::: solution exr:proj-unimodular-completion
1. 作用在列上。$gv$的第一个坐标为$a_1v_1 + \cdots + a_nv_n$，所以$\ker a = \{v : gv \in Re_2 \oplus \cdots \oplus Re_n\} = g^{-1}(Re_2 \oplus \cdots \oplus Re_n)$。由于$g^{-1}$是同构，$\ker a$是自由模，基为$g^{-1}e_2, \dots, g^{-1}e_n$。
2. 由1可知，@prop:proj-sphere的子模$K$将是自由模，但事实并非如此。
3. 沿最后一行展开：行列式为$a_1b_1 - a_2(-b_2) = a_1b_1 + a_2b_2 = 1$。
4. 设$a \cdot b = 1$。则由@eq:proj-unimodular得$R^n = \ker a \oplus Rb$。所以$\ker a$是有限生成且投射的；由@thm:proj-quillen-suslin，它是自由模，秩为$n - 1$，因为交换环具有不变基数性质（@cor:lmod-ibn-commutative）。设$v_2, \dots, v_n$为基，设$h$的列为$b, v_2, \dots, v_n$。它们构成$R^n$的基，所以$h$可逆，且$ah = (1, 0, \dots, 0)$。所以$a$是$h^{-1}$的第一行。
:::
