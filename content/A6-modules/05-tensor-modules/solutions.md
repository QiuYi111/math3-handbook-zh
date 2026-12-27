---
title: 答案与解法
---

## 自我检测

::: answer chk:tnsm-balanced
1. 答：把$a$换成$4$会把$ab$变为$4b$，而它不一定是$3$的倍数。当$b = 1$时，同一类的代表元$a = 1$和$a = 5$在模$3$下分别给出$1$和$5 \equiv 2$。
2. 平衡映射满足$\beta(0, n) = 0$，但不满足$0 + 1 = 1 \neq 0$。映射$5mn$对每个变量都是可加的，而在$\mathbb{Z}$上这就够了（@ex:tnsm-balanced中的情形 3）。
3. 乘积$xy$对$x$和$y$都可加，并且$(xB)y = x(By)$可由矩阵乘法的结合律得到。
4. 令$g = \beta(1, 1)$，于是$\beta(a, b) = ab\, g$。那么$2g = \beta(2, 1) = \beta(0, 1) = 0$和$3g = \beta(1, 3) = \beta(1, 0) = 0$，所以$g = 3g - 2g = 0$。
:::

::: answer chk:tnsm-construction
1. 对$m = 1$和$n = n' = 0$，第二类关系是$[1, 0 + 0] - [1, 0] - [1, 0] = -[1, 0]$。所以$[1, 0] = -\bigl([1, 0 + 0] - [1, 0] - [1, 0]\bigr)$。
2. 这些关系得出$(-m) \otimes n' = -(m \otimes n')$和$m \otimes (-n) = -(m \otimes n)$。所以$(-m) \otimes (-n) = -(m \otimes (-n)) = -(-(m \otimes n)) = m \otimes n$。
3. 每个纯张量都是$a \otimes b = ab\,(1 \otimes 1)$。这里$3(1 \otimes 1) = 3 \otimes 1 = 0$和$5(1 \otimes 1) = 1 \otimes 5 = 0$，所以$1 \otimes 1 = 2 \cdot 3(1 \otimes 1) - 5(1 \otimes 1) = 0$。
4. $4 \otimes 5 \mapsto 4 \cdot 5 = 20 \equiv 2$在$\mathbb{Z}/6$中。
:::

::: answer chk:tnsm-over-z
1. $\mathbb{Z}/6 \otimes \mathbb{Z}/15 \cong \mathbb{Z}/3$，其中$2 \otimes 5 \mapsto 10 \equiv 1$，且它的阶是$3$。
2. 由@prop:tnsm-unit得$\mathbb{Q} \otimes \mathbb{Z} \cong \mathbb{Q}$。由@prop:tnsm-direct-sums和@prop:tnsm-q-torsion，有$\mathbb{Q} \otimes (\mathbb{Z} \oplus \mathbb{Z}/5) \cong \mathbb{Q} \oplus 0 = \mathbb{Q}$。
3. 取$R = \mathbb{Z}[x]$、$I = (x)$和$M = \mathbb{Z}[x]/(x - 2)$。在$2$处求值得到$M \cong \mathbb{Z}$，而$x$在$M$上以乘以$2$的方式作用。所以$IM = xM$映到$2\mathbb{Z}$，从而$M/IM \cong \mathbb{Z}/2$。同样地，$R/(I + J) = \mathbb{Z}[x]/(x, x - 2) = \mathbb{Z}[x]/(x, 2) \cong \mathbb{Z}/2$。
4. $\gcd(2, 6) = 2$和$\gcd(4, 6) = 2$，因此不变因子是$2, 2$。
:::

::: answer chk:tnsm-right-exact
1. 由@prop:tnsm-unit和@prop:tnsm-cyclic-groups，序列变为$\mathbb{Z}/3 \xrightarrow{3} \mathbb{Z}/3 \to \mathbb{Z}/3 \to 0$。在$\mathbb{Z}/3$上乘以$3$是零映射，第二个映射是同构。该序列正合，但前面加上$0 \to$后，它在第一项处失效，因为零映射不是单射。
2. 它变为$\mathbb{Z}/2 \xrightarrow{3} \mathbb{Z}/2 \to \mathbb{Z}/3 \otimes \mathbb{Z}/2 = 0 \to 0$。在$\mathbb{Z}/2$上乘以$3$是恒等映射，所以$0 \to \mathbb{Z}/2 \to \mathbb{Z}/2 \to 0 \to 0$正合。
3. $(1, 2) \otimes (3, 1) = 3\, e_1 \otimes f_1 + e_1 \otimes f_2 + 6\, e_2 \otimes f_1 + 2\, e_2 \otimes f_2$.
4. $\mathbb{Z} \otimes \mathbb{Z}/6 \oplus \mathbb{Z}/3 \otimes \mathbb{Z}/6 \cong \mathbb{Z}/6 \oplus \mathbb{Z}/3$.
:::

::: answer chk:tnsm-scalars
1. 在 $\mathbb{Q}$ 上：$0 \oplus \mathbb{Q} = \mathbb{Q}$，由 @prop:tnsm-q-torsion 给出。在 $\mathbb{F}_3$ 上：$\mathbb{Z}/\gcd(3, 6) \oplus \mathbb{F}_3 \cong \mathbb{F}_3^2$。
2. 行列式为$4 - 6 = -2$，所以当且仅当$p \neq 2$时，基变换可逆。
3. 取$a + bi \mapsto (a + 2b, a - 2b)$、$2 + i \mapsto (4, 0)$和$2 - i \mapsto (0, 4)$。它们的乘积是$(0, 0)$，并且在$\mathbb{Z}[i]/(5)$中确实有$(2 + i)(2 - i) = 5 = 0$。
:::

::: answer chk:tnsm-algebras
1. 由@thm:tnsm-algebra的第3部分，包含关系$\mathbb{Q} \to \mathbb{Q}[x]$和$\mathbb{Z}[x] \to \mathbb{Q}[x]$给出一个环同态$h$，满足$h(q \otimes p) = qp$。元素$1 \otimes x^j$是$\mathbb{Q} \otimes \mathbb{Z}[x]$在$\mathbb{Q}$上（@thm:tnsm-free）的一组基，它们映到$\mathbb{Q}[x]$的基$x^j$。因此$h$是同构，正如@ex:tnsm-polynomials最后的说明所述。
2. 行是$(2 - 1) \cdot 2 + 1 = 3$，列是$(1 - 1) \cdot 2 + 2 = 2$，所以$\kappa(E_{21} \otimes E_{12}) = E_{32}$。
3. $\psi(i \otimes 1 - 1 \otimes i) = (i, i) - (i, -i) = (0, 2i)$和$\psi(i \otimes 1 + 1 \otimes i) = (2i, 0)$。积是$(0 \cdot 2i, 2i \cdot 0) = (0, 0)$。
:::

::: answer chk:tnsm-fields
1. 这里$f = x^2 + 1$没有实根，所以它在$\mathbb{R}$上不可约，且$\mathbb{Q}(i) \otimes_{\mathbb{Q}} \mathbb{R} \cong \mathbb{R}[x]/(x^2 + 1) \cong \mathbb{C}$是一个域。
2. 若$(a + b\sqrt 3)^2 = 2$中的$a$和$b$都是有理数，则$2ab = 0$与$a^2 + 3b^2 = 2$成立，且既不满足$a = 0$也不满足$b = 0$。因此$x^2 - 2$在$\mathbb{Q}(\sqrt 3)$上不可约，由@thm:tnsm-fields知其张量积是一个域。在域中，由$e^2 = e$得$e(e - 1) = 0$，故$e = 0$或$e = 1$。
3. 当$s = -1$时，根为$\gamma_{ij} = \alpha_i - \alpha_j$，且对$m \geq 2$个$i$的每一个值都有$\gamma_{ii} = 0$。因此$0$是$h$的重根。
:::

## 练习题

::: solution exr:tnsm-cyclic-pairs
1. 由@prop:tnsm-cyclic-groups：$\mathbb{Z}/4$、$0$和$\mathbb{Z}/5$。
2. 在$\mathbb{Z}/4$中，$3 \otimes 5 \mapsto 15 \equiv 3$的阶为$4$。
3. 当$4 \mid ab$时，张量$a \otimes b$等于$0$。若$a \in \{0, 4\}$，则$b$的所有$12$个值都有效；若$a \in \{2, 6\}$，则$6$的偶数个$b$值有效；若$a$为奇数，则$4$的$3$倍有效。因此其中有$2 \cdot 12 + 2 \cdot 6 + 4 \cdot 3 = 48$个是$0$。
:::

::: solution exr:tnsm-q-qz
1. $\mathbb{Q}/\mathbb{Z}$的每个元素$c/n + \mathbb{Z}$都满足$n(c/n + \mathbb{Z}) = 0$，所以$\mathbb{Q}/\mathbb{Z}$是挠群，而由@prop:tnsm-q-torsion可得$\mathbb{Q} \otimes \mathbb{Q}/\mathbb{Z} = 0$。
2. $\mathbb{Q} \otimes (\mathbb{Z}^2 \oplus \mathbb{Z}/7) \cong \mathbb{Q}^2$。$\mathbb{Q}/\mathbb{Z}$的每个元素都是某个元素的$7$倍，所以@prop:tnsm-q-torsion的证明给出$\mathbb{Q}/\mathbb{Z} \otimes \mathbb{Z}/7 = 0$。
:::

::: solution exr:tnsm-reals
1. 由佐恩引理，$\mathbb{R}$在$\mathbb{Q}$上有一组基$(b_\lambda)$，且基是无限的，因为$\mathbb{Q}^n$是可数的。于是$\mathbb{R} = \bigoplus_\lambda \mathbb{Q} b_\lambda$，所以由@prop:tnsm-direct-sums和@prop:tnsm-unit可得$\mathbb{R} \otimes_{\mathbb{Q}} \mathbb{R} \cong \bigoplus_\lambda \mathbb{R}$，其维数为无限。
2. 由于$\sqrt 2$是无理数，我们可以选择$b_1 = 1$和$b_2 = \sqrt 2$。张量$b_\lambda \otimes b_\mu$是$\mathbb{Q}$上的一组基（@thm:tnsm-free），而$\sqrt 2 \otimes 1 = b_2 \otimes b_1$和$1 \otimes \sqrt 2 = b_1 \otimes b_2$是两个不同的基元素。标量$2$属于$\mathbb{Q}$，所以$2 \otimes 1 = 1 \otimes 2$。
:::

::: solution exr:tnsm-pure-tensor
1. 系数矩阵是 $\begin{pmatrix} 2 & 3 \\ 4 & 6 \end{pmatrix} = \begin{pmatrix} 1 \\ 2 \end{pmatrix} \begin{pmatrix} 2 & 3 \end{pmatrix}$，因此张量是 $(1, 2) \otimes (2, 3)$。
2. $x \otimes y$的系数矩阵是$xy^{\mathsf T}$，行列式为$0$。矩阵$\begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$的行列式是$-1$。
3. 矩阵$2I_2$的行列式为$4 \neq 0$，因此该张量不是纯张量。它在$(\mathbb{Z}/2)^2 \otimes (\mathbb{Z}/2)^2$中的像为$0 = 0 \otimes 0$。
:::

::: solution exr:tnsm-base-change-group
在$\mathbb{Q}$上，扭部分消失，所以维数为$2$。在$\mathbb{F}_p$上，由$\mathbb{Z}/a$得$\mathbb{Z}/\gcd(p, a)$，由$\mathbb{Z}$得$\mathbb{F}_p$。所以维数分别为：$p = 2$是$1 + 1 + 2 = 4$，$p = 3$是$0 + 1 + 2 = 3$，$p = 5$是$2$。
:::

::: solution exr:tnsm-poly-mod-n
1. 由@thm:tnsm-quotient，取$R = \mathbb{Z}$和$I = n\mathbb{Z}$，得$\mathbb{Z}/n \otimes \mathbb{Z}[x] \cong \mathbb{Z}[x]/n\mathbb{Z}[x]$；再将系数模掉，得$\mathbb{Z}[x]/n\mathbb{Z}[x] \cong (\mathbb{Z}/n)[x]$。复合映射$\bar r \otimes p \mapsto r\bar p$在纯张量上具有乘性，因此是环同构。由$a \otimes b \mapsto b \otimes a$可交换两个因子。
2. 如同@ex:tnsm-gaussian-mod-p，$A \otimes \mathbb{F}_p \cong \mathbb{F}_p[x]/(x^2 + x + 1)$。当$p = 2$时，多项式无根，因此该环是含$4$个元素的域。当$p = 3$时，$x^2 + x + 1 = (x - 1)^2$，而$x - 1$所在的类是一个非零幂零元。当$p = 7$时，$x^2 + x + 1 = (x - 2)(x - 4)$，且由$a + b\bar x \mapsto (a + 2b, a + 4b)$知该环是$\mathbb{F}_7 \times \mathbb{F}_7$。幂等元是$e = 2 + 3\bar x \mapsto (1, 0)$和$1 - e = 6 + 4\bar x \mapsto (0, 1)$。
:::

::: solution exr:tnsm-groups-two
1. 最大公因数分别为$\gcd(6, 4) = 2$、$\gcd(6, 24) = 6$、$\gcd(36, 4) = 4$和$\gcd(36, 24) = 12$。$2$的指数是$2, 2, 1, 1$，$3$的指数是$1, 1$，所以不变因子是$2, 2, 12, 12$，阶为$2 \cdot 6 \cdot 4 \cdot 12 = 576$。`examples/A6/tensor`的测试`TestExercises`检查这些数。
2. 若素数$p$整除$|A|$和$|B|$，则它整除最大的不变因子$a_s$和$b_t$，且$\mathbb{Z}/\gcd(a_s, b_t) \neq 0$是一个直和项。若阶互素，则每个$\gcd(a_i, b_j)$都是$1$。
3. $\mathbb{Z}/n \otimes \mathbb{Z}/n \cong \mathbb{Z}/n$. 对于 $A = \mathbb{Z}/2 \oplus \mathbb{Z}/2$, $A \otimes A \cong (\mathbb{Z}/2)^4$.
:::

::: solution exr:tnsm-qi-qi
1. 在$\mathbb{Q}(i)$上，$x^2 + 1 = (x - i)(x + i)$，所以由定理@thm:tnsm-fields和映射$a \otimes b \mapsto (ab, \bar a b)$可得$\mathbb{Q}(i) \otimes \mathbb{Q}(i) \cong \mathbb{Q}(i) \times \mathbb{Q}(i)$，如@ex:tnsm-sqrt2所示。又$1 \otimes 1 \mapsto (1, 1)$和$i \otimes i \mapsto (-1, 1)$，因此幂等元为$\frac12(1 \otimes 1 - i \otimes i) \mapsto (1, 0)$和$\frac12(1 \otimes 1 + i \otimes i) \mapsto (0, 1)$。
2. $\mathbb{Q}(\sqrt 2) \subseteq \mathbb{R}$，所以$x^2 + 1$在它上面不可约，且张量积是域$\mathbb{Q}(\sqrt 2)[x]/(x^2 + 1)$，其次数为$4$。@alg:tnsm-fields找出不可约多项式$h = t^4 - 2t^2 + 9$，满足$s = 1$。
3. $\mathbb{R}[x]/(x^2 + 1) \cong \mathbb{C}$，以及$\mathbb{C}[x]/((x - i)(x + i)) \cong \mathbb{C} \times \mathbb{C}$。
:::

::: solution exr:tnsm-compute
`FieldFactors`给出了以下内容，测试`TestExercises`用于检验次数。

1. 当$s = 2$时，$h = (t^4 - 2)(t^4 - 162)(t^8 + 28t^4 + 2500)$，所以$K \otimes K \cong K \times K \times F$且$[F : \mathbb{Q}] = 8$。根$\alpha_i + 2\alpha_j$说明了这一点：由$\alpha_j = \alpha_i$得$3\alpha_i$，即$t^4 - 162$的根；由$\alpha_j = -\alpha_i$得$-\alpha_i$；由$\alpha_j = \pm i\alpha_i$得$(1 \pm 2i)\alpha_i$，它们生成$x^4 - 2$的分裂域$F$。
2. 当$s = 2$时，$h = (t^4 + 1)(t^4 + 81)(t^4 - 8t^2 + 25)(t^4 + 8t^2 + 25)$，所以$K \otimes K \cong K^4$。
3. $s = 1$时，$h = t^6 + 9t^4 - 4t^3 + 27t^2 + 36t + 31$不可约，因此$\mathbb{Q}(\sqrt[3]{2}) \otimes \mathbb{Q}(\sqrt{-3})$是次数为$6$的域。$s = 1$时，$h = t^8 + 4t^6 + 2t^4 + 28t^2 + 1$不可约，因此$\mathbb{Q}(i) \otimes \mathbb{Q}(\sqrt[4]{2})$是次数为$8$的域。
4. 第3部分中的两个乘积都是域。第2部分给出四个$K$。第1部分给出两个$K$以及一个更大的域，如@ex:tnsm-cube-root所示。
:::

::: solution exr:tnsm-lean
第一个映射是`TensorProduct.lid`，其中$R = \mathbb{Z}$；第二个命题是`TensorProduct.lid_tmul`，其中$m$和$r = 3$。

```lean
open scoped TensorProduct

example (M : Type*) [AddCommGroup M] : ℤ ⊗[ℤ] M ≃ₗ[ℤ] M :=
  TensorProduct.lid ℤ M

example (M : Type*) [AddCommGroup M] (m : M) :
    TensorProduct.lid ℤ M ((3 : ℤ) ⊗ₜ m) = (3 : ℤ) • m :=
  TensorProduct.lid_tmul m 3
```
:::

::: solution exr:tnsm-quaternions
1. $\rho$是$\mathbb{R}$-线性的，且$\rho(1) = I_2$。我们计算$\rho(i)^2 = \rho(j)^2 = -I_2$、$\rho(k) = \rho(i)\rho(j) = \begin{pmatrix} 0 & -i \\ -i & 0 \end{pmatrix}$和$\rho(j)\rho(i) = \begin{pmatrix} 0 & i \\ i & 0 \end{pmatrix} = -\rho(k)$。$1, i, j, k$的乘积由$i^2 = j^2 = -1$、$k = ij = -ji$以及结合律得出，它们的像也满足同样的规则。所以$\rho(qq') = \rho(q)\rho(q')$在基元素上成立，再由双线性推广到所有元素。
2. 映射$(z, q) \mapsto z\rho(q)$是$\mathbb{R}$-双线性的，所以由@thm:tnsm-universal可得一个$\mathbb{R}$-线性的映射$h$。标量矩阵$z'I_2$与所有矩阵都可交换，所以
$$ h\bigl((z \otimes q)(z' \otimes q')\bigr) = zz'\rho(q)\rho(q') = z\rho(q)\, z'\rho(q') = h(z \otimes q)\, h(z' \otimes q') . $$
$h(ww') = h(w)h(w')$的两边都是双线性的，所以该法则对所有$w, w'$都成立。又$h(1 \otimes 1) = I_2$。
3. 对$a, b \in \mathbb{C}$，$a\rho(1) + b\rho(i) = \operatorname{diag}(a + bi, a - bi)$给出任意对角矩阵；对$c\rho(j) + d\rho(k) = \begin{pmatrix} 0 & -c - di \\ c - di & 0 \end{pmatrix}$，给出任意主对角线为零的矩阵。所以$h$是满射。两边在$\mathbb{R}$上的维数都是$2 \cdot 4 = 8$（@thm:tp-basis），所以$h$是同构。
:::

::: solution exr:tnsm-number-fields-reals
1. 由@thm:tnsm-fields，$K \otimes \mathbb{R} \cong \mathbb{R}[x]/(f)$。在$\mathbb{R}$上，$f$是$r$个一次因式和$c$个不可约二次因式的乘积，每个二次因式对应一对共轭根。这些因式互不相同，因为$f$在$\mathbb{Q}$上不可约，所以与$f'$互素。@thm:tnsm-fields的第3部分和$\mathbb{R}[x]/(q) \cong \mathbb{C}$给出$\mathbb{R}^r \times \mathbb{C}^c$。
2. $x^3 - 2$: $r = 1$, $c = 1$. $x^4 - 2$: $r = 2$, $c = 1$. $x^4 + 1$: $r = 0$, $c = 2$.
:::

::: solution exr:tnsm-whitney1938
1. 由@cor:snf-abelian-groups，$A \cong \mathbb{Z}^r \oplus A_t$和$B \cong \mathbb{Z}^s \oplus B_t$。用@prop:tnsm-direct-sums展开，并利用$\mathbb{Z}^r \otimes \mathbb{Z}^s \cong \mathbb{Z}^{rs}$、$\mathbb{Z}^r \otimes B_t \cong B_t^r$和$A_t \otimes \mathbb{Z}^s \cong A_t^s$（@thm:tnsm-free）。
2. 写$x = \sum_i a_i \otimes b_i$，并令$A'$和$B'$分别由$a_i$和$b_i$生成。对于第二个结论，令$y'$在以$A' \times B'$为基的自由群中表示$x'$。在以$A \times B$为基的自由群中，$y'$属于$K$，所以它是@eq:tnsm-relations的有限组合。这些组合只涉及$A$和$B$中的有限多个元素。令$A''$和$B''$由$A'$、$B'$以及这些元素生成。同样的生成元都属于$A'' \otimes B''$的子群$K''$，所以$y' \in K''$。
3. 设$nx = 0$，其中$n \geq 1$。按第2部分选取$x' \in A' \otimes B'$。于是$nx'$在$A \otimes B$中变为$0$，所以在某个$A'' \otimes B''$中变为$0$。在那里，$A''$和$B''$都是有限生成且无挠的，因此是自由的；由第1部分知，$A'' \otimes B''$也是自由的。所以在$nx'' = 0$下，$x'$的像$x''$是$0$，它的像$x$也是。
:::

::: solution exr:tnsm-lam1999
1. 将$\sum_i q_i \otimes y_i$写为$q_i = c_i/n$的形式，并通分。于是$q_i \otimes y_i = \frac1n \otimes c_iy_i$，和等于$\frac1n \otimes \sum_i c_i y_i$。
2. 若$ky = 0$，则$\frac1n \otimes y = \frac{k}{kn} \otimes y = \frac{1}{kn} \otimes ky = 0$，如@prop:tnsm-q-torsion所述。反之，设$N_{\mathbb{Q}}$是满足$n \geq 1$的配对$y/n$，其中：当存在某个$k \geq 1$使$k(n'y - ny') = 0$成立时，$y/n = y'/n'$；并且$y/n + y'/n' = (n'y + ny')/(nn')$。验证和分数一样，只是多了一个因子$k$。映射$(c/e, y) \mapsto cy/e$良定义，且对每个变量都是可加的，它把$(\frac1n, y)$送到$y/n$。所以$\frac1n \otimes y = 0$给出$y/n = 0/1$，即$ky = 0$，其中$k \geq 1$。
3. 由第1部分可知，$\mathbb{Q} \otimes M$中的元素是$\frac1n \otimes m$。若$(1 \otimes f)(\frac1n \otimes m) = \frac1n \otimes f(m) = 0$，则由第2部分知存在$k \geq 1$使得$k f(m) = f(km) = 0$。由于$f$是一一对应的，故$km = 0$，且由第2部分得$\frac1n \otimes m = 0$。
:::
