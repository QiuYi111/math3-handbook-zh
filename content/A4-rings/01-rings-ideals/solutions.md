---
title: 答案与解法
---

## 自我检测

::: answer chk:rng-rings
1. 奇整数不构成环：$1 + 1 = 2$不是奇数。以$a * b = 0$为乘法的整数也不构成环：单位元$e$会使得对每个$a$都有$a = e * a = 0$。
2. 由分配律和@prop:rng-basic-rules可得$(a - b)(a + b) = a^2 + ab - ba - b^2$。项$ab - ba$因$ab = ba$而抵消。
3. 由第3部分，$(-2)(-3) = 2 \cdot 3 = 6 = 0$。直接计算，$-2 = 4$和$-3 = 3$，以及$4 \cdot 3 = 12 = 0$。
:::

::: answer chk:rng-examples
1. $(1 + 2i)(3 - i) = 3 - i + 6i - 2i^2 = 5 + 5i$，和 $(1 + \sqrt{2})^2 = 3 + 2\sqrt{2}$。
2. $(1 + i)(1 + j) = 1 + i + j + k$和$(1 + j)(1 + i) = 1 + i + j - k$，因为$ij = k$和$ji = -k$。
3. $\{1, 2\} + \{2, 3\} = \{1, 3\}$和$\{1, 2\}\{2, 3\} = \{2\}$。两边加上$\{1, 2\}$，利用$A + A = \emptyset$：$X = \{3\} + \{1, 2\} = \{1, 2, 3\}$。
4. $A = E_{12}$ 和 $B = E_{11}$：由 @eq:rng-matrix-units、$AB = 0$ 及 $BA = E_{12} \neq 0$得。
:::

::: answer chk:rng-units
1. 单位是$1, 2, 4, 7, 8, 11, 13, 14$，其中$2^{-1} = 8$、$7^{-1} = 13$和$1, 4, 11, 14$的逆元是它们自身。零因子是$3, 5, 6, 9, 10, 12$。
2. $17 = 3 \cdot 5 + 2$和$5 = 2 \cdot 2 + 1$。所以$1 = 5 - 2 \cdot 2 = 5 - 2(17 - 3 \cdot 5) = 7 \cdot 5 - 2 \cdot 17$，且$5^{-1} = 7$。确实有$35 = 2 \cdot 17 + 1$。
3. 在$\mathbb{Z}/8$中，幂零元是$0, 2, 4, 6$，幂等元是$0, 1$。在$\mathbb{Z}/10$中，唯一的幂零元是$0$，幂等元是$0, 1, 5, 6$。
4. $(1, 1)$是单位元，因此它是单位。$(2, 1)$不是单位，因为$2$不是$\mathbb{Z}$的单位。$(2, 0)$是零因子：$(2, 0)(0, 1) = (0, 0)$。
:::

::: answer chk:rng-subrings
1. 第一个集合是子环：它包含$1$，对差封闭，并且$(a + 2bi)(c + 2di) = (ac - 4bd) + 2(ad + bc)i$。第二个集合不含$1$，因此不是子环。
2. 不是，它不包含$0$，且$I_2 + I_2$的行列式为$4$。
3. 是的，它包含$I_2$，对差封闭，且$\begin{bmatrix} a & b \\ 0 & a \end{bmatrix} \begin{bmatrix} c & d \\ 0 & c \end{bmatrix} = \begin{bmatrix} ac & ad + bc \\ 0 & ac \end{bmatrix}$。这个乘积对两个因子对称，因此该子环可交换。
4. $qi = -b + ai + dj - ck$和$iq = -b + ai - dj + ck$。它们当且仅当$c = d = 0$时一致。
:::

::: answer chk:rng-homomorphisms
1. $a \mapsto 2a$不是：它把$1$映到$2$。约化$\mathbb{Z}/6 \to \mathbb{Z}/3$是良定义的，因为$3$整除$6$，且它是一个环同态。
2. 核是常数项为$0$的多项式构成的理想，像集是$\mathbb{Z}$。
3. 不是。在$\mathbb{Z}/6$中，$6 \cdot 1 = 0$，所以$1$的像应满足$6 \cdot 1 = 0$在$\mathbb{Z}$中。
4. @ex:rng-homomorphisms的计算用$3$代替$2$仍然成立，因为在$\mathbb{Z}/5$中$3^2 = 9 = -1$。
:::

::: answer chk:rng-ideals
1. $\{0, 3, 6, 9\} = (3)$是理想。$\{0, 4, 8, 1\}$不是：它包含单位$1$，但不是整个环。
2. $6\mathbb{Z} + 15\mathbb{Z} = 3\mathbb{Z}$，$6\mathbb{Z} \cap 15\mathbb{Z} = 30\mathbb{Z}$和$(6\mathbb{Z})(15\mathbb{Z}) = 90\mathbb{Z}$。
3. 不是。多项式$2x$和$-2x + 1$在该集合中，但它们的和$1$不在其中。
4. $(1) = \mathbb{Z}/18$有$18$个元素，$(2)$有$9$个，$(3)$有$6$个，$(6)$有$3$个，$(9)$有$2$个，$(18) = 0$有$1$个。
:::

::: answer chk:rng-simple
1. $\mathbb{Z}/7$和$\mathbb{R}$是域。$\mathbb{Z}/8$有理想$(2)$，而$\mathbb{Z}[i]$有理想$(2)$。
2. 两个都不对。同态$\mathbb{R} \to \mathbb{Z}$会把$\tfrac12$映到整数$y$，且满足$2y = 1$。同态$\mathbb{Z}/5 \to \mathbb{Z}/10$会把$0 = 5 \cdot 1$映到$5 \cdot 1 = 5 \neq 0$。
3. $E_{11} \cdot E_{11} \cdot E_{11} + E_{21} E_{11} E_{12} = E_{11} + E_{22} = I_2$.
:::

## 练习题

::: solution exr:rng-z18
1. 单位是与$18$互素的数：$1, 5, 7, 11, 13, 17$。逆元是$1^{-1} = 1$、$5^{-1} = 11$、$7^{-1} = 13$和$17^{-1} = 17$，因为$55 = 3 \cdot 18 + 1$、$91 = 5 \cdot 18 + 1$和$17 = -1$。
2. 零因子是其余非零元素：$2, 4, 8, 10, 14, 16$，每个都满足$a \cdot 9 = 0$；$3, 15$，每个都满足$a \cdot 6 = 0$；以及$6, 12$，每个都满足$a \cdot 3 = 0$；还有$9$，满足$9 \cdot 2 = 0$。这样共有$11 = 18 - 1 - \varphi(18)$个零因子。
3. 幂零元是$6$的倍数：$0, 6, 12$。幂等元是$0, 1, 9, 10$，因为$81 = 4 \cdot 18 + 9$和$100 = 5 \cdot 18 + 10$。
:::

::: solution exr:rng-subring-sets
1. 是的，它包含$1$，并且对差和乘积封闭，依据是@sec:rng-examples中用有理数$a, b, c, d$给出的公式。
2. 是的，它包含$1 = 1/1$。对于$a/b$和$c/d$，当$b$和$d$为奇数时，差值$(ad - bc)/(bd)$与积$ac/(bd)$具有奇数分母$bd$。
3. 不是，它不包含常数$1$。它是一个理想，即理想$(x)$。
4. 是的，它包含$1$，并且$(f - g)'(0) = 0$和$(fg)'(0) = f'(0)g(0) + f(0)g'(0) = 0$。
5. 是的，它包含$I_2$，对差封闭，两个这样的矩阵的乘积是$\begin{bmatrix} aa' + 4bc' & 2(ab' + bd') \\ 2(ca' + dc') & 4cb' + dd' \end{bmatrix}$。
:::

::: solution exr:rng-kernel-product
每个坐标都是一个约化，它保持加法和乘法，并且$\varphi(1) = (1, 1)$。因此$\varphi$是一个环同态。核是所有被$6$和$4$整除的整数集合，即$\operatorname{lcm}(4, 6)\mathbb{Z} = 12\mathbb{Z}$。作为加法群的映射，$\varphi$将$12\mathbb{Z}$的陪集粘合在一起，所以由A3知，其像有$12$个元素。目标有$24$个元素，所以$\varphi$不是满射。例如，$(1, 0)$不在像中，因为$a \equiv 1 \pmod 6$使$a$为奇数，而$a \equiv 0 \pmod 4$使$a$为偶数。
:::

::: solution exr:rng-square-of-sum
取$A = E_{12}$和$B = E_{21}$。则$A^2 = B^2 = 0$且$AB = E_{11}$，所以$A^2 + 2AB + B^2 = 2E_{11}$。但$A + B = \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$，且$(A + B)^2 = I_2$。在任何环中，$(a + b)^2 = a^2 + ab + ba + b^2$，所以$(a + b)^2 = a^2 + 2ab + b^2$当且仅当$ab + ba = ab + ab$，即当且仅当$ba = ab$。
:::

::: solution exr:rng-nilpotents-zn
1. 若$a^m = 0$在$\mathbb{Z}/n$中，则每个$p_i$整除$a^m$，所以由欧几里得引理（@thm:euclid-lemma），它整除$a$。由于$p_i$是互不相同的素数，它们的乘积整除$a$。反之，若$p_1 \cdots p_r$整除$a$，且$e$是最大的$e_i$，则对每个$i$，$p_i^{e_i}$整除$a^e$，所以$n$整除$a^e$。
2. $0, 1, \dots, n - 1$中$p_1 \cdots p_r$的倍数有$n/(p_1 \cdots p_r)$个。对$12$、$36$和$72$，素数的乘积为$6$，倍数个数分别为$2$、$6$和$12$。
3. 第一部分给出$a^e = 0$。由于$n \geq p_i^{e_i} \geq 2^{e_i}$，每个$e_i$至多为$\log_2 n \leq n$。这就是为什么@alg:rng-classify的第5步可以检验$a^n$。
:::

::: solution exr:rng-complement-idempotent
1. $(1 - e)^2 = 1 - 2e + e^2 = 1 - 2e + e = 1 - e$，并且$e(1 - e) = e - e^2 = 0$，同样$(1 - e)e = 0$。
2. 在$\mathbb{Z}/12$中：$0 \leftrightarrow 1$和$4 \leftrightarrow 9$，因为$1 - 4 = -3 = 9$。在$\mathbb{Z}/36$中：$0 \leftrightarrow 1$和$9 \leftrightarrow 28$。在$\mathbb{Z}/72$中：$0 \leftrightarrow 1$和$9 \leftrightarrow 64$。
3. 该映射保持加法和乘法，因为由$e^2 = e$和交换律有$(ab)e = (ae)(be)$，对$1 - e$也同样成立。若$ae = 0$且$a(1 - e) = 0$，则$a = ae + a(1 - e) = 0$，所以该映射是单射。它也是满射：$(xe, y(1 - e))$是$xe + y(1 - e)$的像。所以$R \cong Re \times R(1 - e)$。对$\mathbb{Z}/12$和$e = 4$，这给出$\mathbb{Z}/12 \cong \mathbb{Z}/3 \times \mathbb{Z}/4$。
:::

::: solution exr:rng-gaussian-units
1. $N(zw) = zw\overline{zw} = z\bar z w \bar w = N(z)N(w)$，因为共轭保持乘积，且$\mathbb{C}$是可交换的。
2. 若$zw = 1$，则$N(z)N(w) = N(1) = 1$，其中$N(z)$和$N(w)$是正整数，所以$N(z) = 1$。反之，若$N(z) = 1$，则$z\bar z = 1$，其中$\bar z \in \mathbb{Z}[i]$。
3. $a^2 + b^2 = 1$，其中$a, b$为整数，可得$(a, b) = (\pm 1, 0)$或$(0, \pm 1)$。所以单位是$\pm 1$和$\pm i$。$i$的幂是$i, -1, -i, 1$，所以该群是$4$阶循环群，由$i$生成。
:::

::: solution exr:rng-finite-domain
设$a \neq 0$。若$ax = ay$，则$a(x - y) = 0$，所以$x - y = 0$，因为$R$没有零因子。因此$x \mapsto ax$是单射。从有限集到自身的单射是满射，所以对某个$b$有$ab = 1$。由于$R$是可交换的，$a$是单位。环$\mathbb{Z}$说明“有限”这一条件是必要的：它没有零因子，但$2$不是单位。
:::

::: solution exr:rng-ideals-zn
1. 若$\pi(a), \pi(b) \in I$，则$\pi(a - b) = \pi(a) - \pi(b) \in I$和$\pi(ra) = \pi(r)\pi(a) \in I$。它包含$n\mathbb{Z}$，因为$\pi(n) = 0 \in I$。
2. 由@thm:rng-ideals-of-z，对某个$d \geq 0$有$J = d\mathbb{Z}$。由于$n \in J$，$d$整除$n$，所以$d \geq 1$。那么$I = \pi(J)$是$\mathbb{Z}/n$中$d$的倍数构成的集合，即$(d)$。理想$(d)$有$n/d$个元素，所以不同的因数对应不同的理想。
3. $30$的因数是$1, 2, 3, 5, 6, 10, 15, 30$，所以共有八个理想。理想$(d)$包含于$(e)$当且仅当$e$整除$d$。由于$30 = 2 \cdot 3 \cdot 5$，这个图是$\{2, 3, 5\}$的子集构成的立方体，如@fig:rng-subset-ring左图所示。
:::

::: solution exr:rng-nilpotent-unit
1. 设 $a^m = 0$。则 $(1 + a)(1 - a + a^2 - \dots + (-1)^{m-1}a^{m-1}) = 1 + (-1)^{m-1}a^m = 1$，且逆序相乘结果相同。所以 $1 + a$是单位。将此结论应用于 $-a$，它也是幂零元，可得 $1 - a$是单位。
2. $u + a = u(1 + u^{-1}a)$。因为$R$可交换，所以$(u^{-1}a)^m = u^{-m}a^m = 0$，因此由第1部分，$1 + u^{-1}a$是单位，乘积也是单位。
3. 在$\mathbb{Z}/72$中，$6^3 = 216 = 0$，所以$7^{-1} = 1 - 6 + 36 = 31$。确实$7 \cdot 31 = 217 = 3 \cdot 72 + 1$。对矩阵，$N^2 = E_{13}$和$N^3 = 0$，所以$(I_3 + N)^{-1} = I_3 - N + N^2 = \begin{bmatrix} 1 & -1 & 1 \\ 0 & 1 & -1 \\ 0 & 0 & 1 \end{bmatrix}$。
4. $u = E_{12} + E_{21}$是单位，因为$u^2 = I_2$，而$a = -E_{12}$是幂零元。但$u + a = E_{21}$不是单位。
:::

::: solution exr:rng-matrix-ideals
设$I$是$M_n(F)$的非零双边理想，且设$A \in I$满足$A_{kl} = c \neq 0$。由@eq:rng-matrix-units，对任意$i, j$有$E_{ik} A E_{lj} = cE_{ij}$，且它属于$I$。乘以$c^{-1}I_n$可得$E_{ij} \in I$。于是$I_n = E_{11} + \dots + E_{nn} \in I$，所以$I = M_n(F)$。

设$R$是可交换环，$J$是$M_n(R)$的理想，令$I$为$J$中矩阵的$(1, 1)$位置上的所有元素构成的集合。它是$R$的理想：和以及$rI_n$的倍数仍在$J$中。对$A \in J$，$E_{1k}AE_{l1} = A_{kl}E_{11}$属于$J$，所以$A$的每个元素都属于$I$，并且$J \subseteq M_n(I)$。反之，对$c \in I$，存在$A \in J$使$A_{11} = c$，于是$E_{i1}AE_{1j} = cE_{ij} \in J$。因此每个元素都在$I$中的矩阵，作为这类项的和，属于$J$。所以$J = M_n(I)$。由于理想$M_n(I)$满足理想的判别条件，这些就是全部理想。对$R = \mathbb{Z}$，$M_2(\mathbb{Z})$的双边理想是集合$M_2(m\mathbb{Z})$，其中$m \geq 0$。
:::

::: solution exr:rng-boolean
1. $a + a = (a + a)^2 = a^2 + a^2 + a^2 + a^2 = a + a + a + a$，所以 $a + a = 0$。
2. $a + b = (a + b)^2 = a^2 + ab + ba + b^2 = a + ab + ba + b$，所以 $ab + ba = 0$。由第1部分可知 $ba = -ba$，所以 $ab = -ba = ba$。
3. 对每一个$a$，都有$a(a - 1) = a^2 - a = 0$。由于没有零因子，所以$a = 0$或$a = 1$。因此该环是$\{0, 1\}$，其中$1 + 1 = 0$，即为$\mathbb{Z}/2$。
:::

::: solution exr:rng-gaussian-to-z5
1. 一个环同态将$a + bi$映射到$a\varphi(1) + b\varphi(i) = a + bx$，因此它被$x$所固定。此外$x^2 = \varphi(i^2) = \varphi(-1) = -1$。
2. 这个映射保持加法。对于乘积，$(a + bi)(c + di) = (ac - bd) + (ad + bc)i$映射到$ac - bd + (ad + bc)x$，和$(a + bx)(c + dx) = ac + (ad + bc)x + bdx^2$。这些结果一致，因为$x^2 = -1$。它将$1$映射到$1$。
3. 在$\mathbb{Z}/5$中，$x^2 = 4$的根是$2$和$3$，因此有两个同态。在$\mathbb{Z}/3$中，平方是$0$和$1$，所以$x^2 = 2$没有根，也不存在同态。在$\mathbb{Z}/13$中，$x^2 = 12$的根是$5$和$8$，因为$25 = 26 - 1$，因此有两个。
:::

::: solution exr:rng-quaternions-division
$\overline{pq} = \bar q \bar p$两边对$p$和对$q$都是加性的，因此只需对$p, q \in \{1, i, j, k\}$验证。例如，$\overline{ij} = \bar k = -k$和$\bar j \bar i = (-j)(-i) = ji = -k$。对于$q = a + v$中的$v = bi + cj + dk$，$\bar q = a - v$，所以由@exr:rng-hamilton的第2部分得$q\bar q = a^2 - v^2 = a^2 + b^2 + c^2 + d^2$，而$\bar q q$同样成立。然后$N(pq) = pq\overline{pq} = p q \bar q \bar p = p N(q) \bar p = N(p)N(q)$，因为实数$N(q)$与$p$可交换。对于$q \neq 0$，$N(q) > 0$，和$q^{-1} = \bar q / N(q)$。因此每个非零四元数都是单位，且$\mathbb{H}$是一个除环。对于$q = 1 + i + j + k$，$N(q) = 4$和$q^{-1} = (1 - i - j - k)/4$。
:::

::: solution exr:rng-hamilton
1. 由于$i^2 = -1$，$i$的逆是$-i$，同样地，$j^{-1} = -j$和$k^{-1} = -k$。在右边用$k$乘$ijk = -1$：$ij k^2 = -k$，所以$ij = k$。在左边用$i^{-1} = -i$乘$ijk = -1$：$jk = i$。在左边用$i$乘$ij = k$：$-j = ik$。在右边用$j$乘它：$-i = kj$。在左边用$j$乘$jk = i$：$-k = ji$。最后，$ki = k(jk) = (kj)k = -ik = j$。
2. $v = bi + cj + dk$有$v^2 = -(b^2 + c^2 + d^2) + bc(ij + ji) + bd(ik + ki) + cd(jk + kj)$，且每个括号由第1部分都是$0$。因此，每个满足$b^2 + c^2 + d^2 = 1$的$v$都是$x^2 + 1$的根，且这样的根有无穷多个。在域中，次数为$2$的多项式最多有$2$个根，因为若$r$是根，则$x^2 + 1 = (x - r)(x + r)$，而域中非零元素的乘积非零。
3. 对于整数，$N(p)N(q) = N(pq)$，当$p$和$q$为整数时，$pq$具有整数系数。展开后，这就是四平方和的欧拉恒等式：$(a^2 + b^2 + c^2 + d^2)(e^2 + f^2 + g^2 + h^2)$是$pq$四个系数的平方和。
4. 把$ij = x + yi + zj$写成实系数$x, y, z$的形式。在左边乘以$i$。左边是$i^2 j = -j$。右边是$xi - y + z\,ij = (zx - y) + (x + zy)i + z^2 j$。比较$j$的系数：$z^2 = -1$，没有任何实数$z$能满足。
:::

::: solution exr:rng-wedderburn
1. 由@sec:rng-subrings可知，中心是一个子环，它是可交换的，且中心元素$a \neq 0$的逆也是中心的，因为$xa = ax$推出$a^{-1}x = xa^{-1}$。所以$Z$是一个有限域，有$q \geq 2$个元素。环$D$是$Z$上的向量空间，其标量乘法就是乘法。如果它的维数为$n$，则$|D| = q^n$。
2. $C(a)$包含$1$和$Z$，且对差、乘积以及非零元素的逆封闭，计算与第1部分相同。因此它是一个除环，也是$Z$上的向量空间，有$q^d$个元素。左乘使$D$成为$C(a)$上的向量空间，维数为$m$。所以$q^n = q^{dm}$，且$d$整除$n$。
3. 群 $D^{\times}$的中心是 $Z^{\times}$，阶为 $q - 1$。元素 $a$在群 $D^{\times}$中的中心化子是 $C(a)^{\times}$，阶为 $q^{d_a} - 1$，因此元素 $a$的共轭类有 $(q^n - 1)/(q^{d_a} - 1)$个元素（由 @prop:act-class-size可知）。一个共轭类包含多个元素当且仅当 $a \notin Z$，即当且仅当 $d_a < n$。共轭类方程（@thm:act-class-equation）即为所给公式。
4. 对于$n$的因数$d < n$，$x^n - 1 = \Phi_n(x) \cdot \prod_{e \mid n, e < n} \Phi_e(x)$，且$x^d - 1$是满足$e \mid d$的$\Phi_e$的乘积，每一个都出现在第二个因子中。所以$(x^n - 1)/(x^d - 1) = \Phi_n(x) g(x)$，其中$g$是整数多项式的乘积。在$x = q$处，$\Phi_n(q)$整除和的每一项，且$q^n - 1$，所以它整除$q - 1$。
5. 对于单位圆上的$\zeta \neq 1$，$|q - \zeta| > q - 1$，因为$1$是单位圆上离$q$最近的点。对于$n \geq 2$，$\Phi_n$的所有根$\zeta$都不等于$1$，所以$|\Phi_n(q)| = \prod |q - \zeta| > (q - 1)^{\varphi(n)} \geq q - 1$。这与第4部分矛盾，所以$n = 1$，且$D = Z$是可交换的。
:::

::: solution exr:rng-classify-compute
1. 对于每一个$n \leq 100$，该程序找出$\varphi(n)$个单位，$n - 1 - \varphi(n)$个零因子，$n/(p_1 \cdots p_r)$个幂零元和$2^r$个幂等元，其中$p_1, \dots, p_r$是$n$的不同的质因数。
2. 幂零元最多：$n = 64$，有$32$个。幂等元最多：$8 = 2^3$，对应八个具有三个质因数的数$30, 42, 60, 66, 70, 78, 84, 90$。没有$n \leq 100$有四个，因为$2 \cdot 3 \cdot 5 \cdot 7 = 210$。
3. 这样的$n$有$44$个：从$6$到$100$之间的偶数，且不是$2$的幂。证明：零因子比单位多意味着$\varphi(n) < (n - 1)/2$。如果$n = 2^k$，则$\varphi(n) = n/2$，太大了。如果$n$是偶数且有一个奇质因数$p$，则当$n \geq 6$时$\varphi(n) \leq n \cdot \tfrac12 \cdot \tfrac23 = n/3 < (n - 1)/2$。如果$n \leq 100$是奇数，它至多有两个质因数，因为$3 \cdot 5 \cdot 7 = 105$。于是$\varphi(n) \geq n \cdot \tfrac23 \cdot \tfrac45 > n/2$。

一个简短的 Go 程序：

```text
for n := 2; n <= 100; n++ {
    c := zn.New(n).Count()
    fmt.Println(n, c.Units, c.ZeroDivisors, c.Nilpotents, c.Idempotents)
}
```
:::
