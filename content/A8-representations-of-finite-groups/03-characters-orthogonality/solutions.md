---
title: 答案与解法
---

## 自我检测

::: answer chk:chor-opening
1. 在类$1$、$r^2$、$\{r, r^3\}$、$\{s, sr^2\}$和$\{sr, sr^3\}$上，它分别取 $2, -2, 0, 0, 0$。旋转直角的旋转以及每次反射的迹都是 $0$。
2. 由@prop:chor-basic的第4部分，得 $\rho(g) = cI$ 和 $3c = -3$，所以 $\rho(g) = -I$。
3. 不能。每个 $g \in S_3$ 都与 $g^{-1}$ 共轭，所以 $\chi(g)$ 是实数。它的特征值是 $1$ 的立方根或 $1$ 的平方根。由单位根构成的实数和 $a + b\omega + c\bar\omega$ 满足 $b = c$，所以它等于 $a - b$。两种情况下，$\chi(g)$ 都是整数。
:::

::: answer chk:chor-constructions
1. 由@prop:chor-constructions可知为$\chi\overline{\chi} = |\chi|^2$，即$4, 0, 1$。
2. $\operatorname{sgn}^2 = 1$，平凡特征。
3. $\dim \Lambda^2 V = n(n-1)/2$，当且仅当$n \le 1$时，它等于$0$。
:::

::: answer chk:chor-orthogonality
1. $Q_8$类包括$\{1\}$、$\{-1\}$、$\{\pm i\}$、$\{\pm j\}$和$\{\pm k\}$，以及$\chi = 2, -2, 0, 0, 0$。所以$\langle \chi, \chi \rangle = \frac{1}{8}(4 + 4) = 1$。
2. $3 = \sum a_i^2$使三个$a_i$等于$1$。因此$V$是三个不可约表示的和，且两两不等价。
3. 它与$1$、$\operatorname{sgn}$及平面的内积分别为$0$、$0$和$\frac{1}{6}(8 + 0 + 2 \cdot 2) = 2$。所以它是两个平面的和。
:::

::: answer chk:chor-decompose
1. 这个字符是$3, 1, 3, 0, 1$。它与表格的内积是$1, 0, 1, 0, 0$，所以它是$1 + \chi_2$。
2. 由@thm:chor-irreducibility及其证明可知，$\langle \chi, \chi \rangle = \sum a_i^2$对整数$a_i$成立。
3. 由@cor:chor-regular，$|G| = 1 + 1 + 1 + 9 = 12$。群$A_4$是一个例子。
:::

::: answer chk:chor-basis
1. $D_4$有$5$个类，所以有$5$个不可约特征。四个平方再加一个等于$8$，仅当$1 + 1 + 1 + 1 + 4$成立，因此度数为$1, 1, 1, 1, 2$。
2. $\varphi = 0$，因为$\operatorname{Irr}(G)$是基，而$\varphi$的系数是内积。
3. $\hat{f}(\rho) = \rho(1) = I$。在$g = 1$处，公式为$1 = \frac{1}{|G|}\sum_\rho d_\rho^2$，这又是@cor:chor-regular。
:::

::: answer chk:chor-centre
1. 设$\chi(g^j) = \zeta^{kj}$和$\psi(g^j) = \zeta^{lj}$满足$\zeta = e^{2\pi i/n}$。则$e_\chi = \frac{1}{n}\sum_j \zeta^{-kj}g^j$，且它在$\psi$上的作用为$\frac{1}{n}\sum_j \zeta^{(l-k)j}$，这是$1$当$l = k$成立时，否则为$0$。
2. $\chi_3(1)^2 = 9$.
3. $\omega_{\chi_2}(z_C) = 6 \cdot 0/2 = 0$.
:::

::: answer chk:chor-virtual
1. 它是$1, -1, -2$。它与$1$的内积是$\frac{1}{6}(1 - 3 - 4) = -1 < 0$，所以它不是特征。
2. 利用$\theta = \sum a_\chi\chi$和$\psi = \sum b_\chi\chi$，得$\langle \theta, \psi \rangle = \sum a_\chi b_\chi \in \mathbb{Z}$。
3. $\chi_3^2 = 9, 1, 1, 0, 1$与表格的内积为$1, 0, 1, 1, 1$。所以$\chi_3^2 = 1 + \chi_2 + \chi_3 + \chi_3'$，且$9 = 1 + 2 + 3 + 3$。
:::

## 练习题

::: solution exr:chor-regular-character
1. 矩阵$g$在第$gx$行和第$x$列处有$1$。对角线元素是$1$当且仅当$gx = x$，即当$g = 1$。因此，迹为$|G|$在$1$处，其余位置为$0$。
2. $\langle \chi_{\mathrm{reg}}, \chi \rangle = \frac{1}{6} \cdot 6\chi(1) = \chi(1)$，即为$1, 1, 2$。所以$\chi_{\mathrm{reg}} = 1 + \operatorname{sgn} + 2\chi$。在$1$处，这是$1 + 1 + 4 = 6$，在反射时为$1 - 1 + 0 = 0$，在旋转时为$1 + 1 - 2 = 0$。
3. $\langle \chi_{\mathrm{reg}}, \chi_{\mathrm{reg}} \rangle = \frac{1}{|G|}|G|^2 = |G|$ 与 $\sum_\chi \chi(1)^2 = |G|$ 一致。
:::

::: solution exr:chor-s3-permutation
$\pi = 3, 1, 0$在大小为$1, 3, 2$的类上取值。所以$\langle \pi, \pi \rangle = \frac{1}{6}(9 + 3) = 2$和$\langle \pi, 1 \rangle = \frac{1}{6}(3 + 3) = 1$。由@thm:chor-irreducibility及其证明，$\pi$是两个不同不可约特征之和，其中一个是$1$。所以$\pi - 1 = 2, 0, -1$不可约，它是平面的特征。
:::

::: solution exr:chor-s4-exterior
1. 特征值是 $1, 1, 1$；$-1, 1, 1$；$-1, -1, 1$；$\omega, \bar\omega, 1$；和 $i, -1, -i$。两两乘积之和是 $3$，$-1 - 1 + 1 = -1$，$1 - 1 - 1 = -1$，$1 + \omega + \bar\omega = 0$，和 $-i + 1 + i = 1$。
2. $\chi^2 = 9, 1, 1, 0, 1$ 和 $\chi(g^2) = 3, 3, 3, 0, -1$，所以 $\frac{1}{2}(\chi^2 - \chi(g^2)) = 3, -1, -1, 0, 1$。
3. 它的范数是 $\frac{1}{24}(9 + 6 + 3 + 0 + 6) = 1$，所以 $\Lambda^2 V$由 @thm:chor-irreducibility不可约。这些值是 $\chi_3' = \operatorname{sgn} \cdot \chi_3$的值。
:::

::: solution exr:chor-c4-table
1. $\langle \chi_k, \chi_l \rangle = \frac{1}{4}\sum_{j=0}^{3}i^{(k-l)j}$。当$k = l$时，这是$1$。否则，设$w = i^{k-l} \ne 1$满足$w^4 = 1$，就有$1 + w + w^2 + w^3 = (w^4 - 1)/(w - 1) = 0$。
2. 矩阵$I$、$J$、$-I$、$-J$，其中$J$是旋转直角的矩阵，它们的迹为$2, 0, -2, 0$。与$\chi_k$的内积为$\frac{1}{4}(2 - 2(-1)^k)$，对于$k = 1, 3$它是$1$，对于$k = 0, 2$它是$0$。所以特征标是$\chi_1 + \chi_3$，而$J$的特征值为$i$和$-i$。
:::

::: solution exr:chor-basic-proof
1. $\langle u, v \rangle_G$是若干个埃尔米特内积的和，所以它是线性的且共轭对称，且对$v \ne 0$的$\langle v, v \rangle_G \ge (v, v) > 0$来自$g = 1$这一项。另外$\langle \rho(h)u, \rho(h)v \rangle_G = \sum_g (\rho(gh)u, \rho(gh)v) = \langle u, v \rangle_G$，因为$gh$遍历$G$。
2. 在正交基中，保持内积的矩阵其列向量是正交归一的，因此是酉矩阵。
3. 一个酉矩阵是正规矩阵，因此根据A2，@thm:spec-complex，它可以在正交基下对角化。一个特征向量$v$满足$\rho(g)v = \lambda v$，得到$\langle v, v \rangle_G = |\lambda|^2\langle v, v \rangle_G$，所以$|\lambda| = 1$。然后$\rho(g^{-1}) = \rho(g)^{-1}$是$\rho(g)$的共轭转置，因此它的迹是$\overline{\chi(g)}$。
:::

::: solution exr:chor-sym-alt-proof
1. $T(e_i \otimes e_j) = e_j \otimes e_i$，所以 $(A \otimes A)T(e_i \otimes e_j) = Ae_j \otimes Ae_i = \sum_{k, l}a_{kj}a_{li}\,e_k \otimes e_l$。$e_i \otimes e_j$的系数是 $a_{ij}a_{ji}$，且 $\sum_{i,j}a_{ij}a_{ji} = \operatorname{tr}(A^2)$。
2. $T^2 = 1$，所以$P = \frac{1}{2}(1 + T)$有$P^2 = P$。它保持$\mathrm{Sym}$不变，并将$\mathrm{Alt}$映为零。另外$T(A \otimes A) = (A \otimes A)T$，因为两者都把$u \otimes v$送到$Av \otimes Au$。
3. $A \otimes A$将$\mathrm{Sym}$和$\mathrm{Alt}$映到自身。在遵循$\mathrm{Sym} \oplus \mathrm{Alt}$的基下，$(A \otimes A)P$保持$\mathrm{Sym}$块不变，而在另一块上为$0$。所以，利用@prop:chor-constructions和第1部分的结果，在$\mathrm{Sym}$上的迹为$\operatorname{tr}((A \otimes A)P) = \frac{1}{2}(\operatorname{tr}(A)^2 + \operatorname{tr}(A^2))$。在$\mathrm{Alt}$上的迹是其余部分，即$\frac{1}{2}(\operatorname{tr}(A)^2 - \operatorname{tr}(A^2))$。取$A = \rho(g)$和$A^2 = \rho(g^2)$，得到@prop:chor-sym-alt。
:::

::: solution exr:chor-kernel
1. 若$\rho(g) = I$则$\chi(g) = \chi(1)$。反之，$\chi(g) = \chi(1)$推出$|\chi(g)| = \chi(1)$，所以$\rho(g) = cI$由@prop:chor-basic得，且$nc = n$给出$c = 1$。
2. $\ker\rho$是$g$中满足$\rho(g) = I$的元素的集合，第1部分用$\chi$描述它。
3. 在$1$处核为$S_4$，在$\operatorname{sgn}$处核为$A_4$。对于$\chi_2$，值$2$出现在$1$处和$(1\ 2)(3\ 4)$的共轭类处，所以核是$V_4 = \{1, (1\ 2)(3\ 4), (1\ 3)(2\ 4), (1\ 4)(2\ 3)\}$。对于$\chi_3$和$\chi_3'$，值$3$只出现在$1$处，所以这两个表示是忠实的。
:::

::: solution exr:chor-sum-squares-proof
1. $\mathcal{C}(G)$ 的一组基包含 $\dim \mathcal{C}(G) = r$ 个元素，即类的个数。因此是 $|\operatorname{Irr}(G)| = r$。类函数 $\chi_{\mathrm{reg}}$ 等于 $\sum_\chi \langle \chi_{\mathrm{reg}}, \chi \rangle\chi = \sum_\chi \chi(1)\chi$，因为基是正交归一的。在 $1$ 处得到 $|G| = \sum_\chi \chi(1)^2$。
2. 两者都有$5$个不可约特征标，其中一个是平凡特征标，特征标次数的平方和为$8$。四个平方和为$7$的数是$1, 1, 1, 4$。所以两个群的特征标次数都是$1, 1, 1, 1, 2$，特征标次数不能区分它们。
:::

::: solution exr:chor-dihedral-count
1. 由$sr^ks^{-1} = r^{-k}$可知，旋转分为以下共轭类：$\{1\}$、$\{r^k, r^{-k}\}$（$0 < k < n/2$），以及$\{r^{n/2}\}$（当$n$为偶数时）。还有$r^j(sr^k)r^{-j} = sr^{k-2j}$和$s(sr^k)s^{-1} = sr^{-k}$。所以，当$n$为奇数时，反射$sr^k$构成一个共轭类；当$n$为偶数时，它们按$k$的奇偶性分成两个共轭类。当$n$为奇数时，得到$1 + \frac{n-1}{2} + 1 = \frac{n+3}{2}$个共轭类；当$n$为偶数时，得到$1 + \frac{n-2}{2} + 1 + 2 = \frac{n+6}{2}$个共轭类。
2. $\rho_k$在$r^j$处的迹为$2\cos(2\pi kj/n)$，在每次反射处的迹为$0$。它的范数是$\frac{1}{2n}\sum_j 4\cos^2(2\pi kj/n) = \frac{1}{n}\sum_j (1 + \cos(4\pi kj/n)) = 1$，因为$n$不能整除$2k$。对于$0 < k < n/2$，$r$处的值$2\cos(2\pi k/n)$互不相同，所以这些特征标互不相同。
3. 当$n$为奇数时，有$\frac{n-1}{2}$个特征标$\rho_k$，所以还有$2$个特征标，它们的平方和为$2n - 4 \cdot \frac{n-1}{2} = 2$。因此它们是线性的。当$n$为偶数时，有$\frac{n-2}{2}$个特征标$\rho_k$，还有$4$个特征标，其中部分平方和为$2n - 2(n-2) = 4$，所以共有四个线性特征标。
:::

::: solution exr:chor-s3-class-sums
1. $z_2^2$是$9$个乘积$st$与反射的和。$3$中与$s = t$的乘积是$1$。其余$6$个是旋转，每个$r, r^2$出现$3$次。所以$z_2^2 = 3z_1 + 3z_3$。$6$个乘积$sr^k$是反射，每个出现两次，所以$z_2z_3 = 2z_2$。并且$z_3^2 = r^2 + 2r^3 + r^4 = 2 + r + r^2$。
2. 当$(\omega(z_1), \omega(z_2), \omega(z_3))$等于$(1, 3, 2)$、$(1, -3, 2)$和$(1, 0, -1)$时，三个乘积分别得到$9 = 3 + 6$、$6 = 6$和$4 = 2 + 2$作为第一组结果。它们分别得到$9 = 3 + 6$、$-6 = -6$和$4 = 2 + 2$作为第二组结果，以及$0 = 3 - 3$、$0 = 0$和$1 = 2 - 1$作为第三组结果。
3. $e_1 = \frac{1}{6}(z_1 + z_2 + z_3)$、$e_{\operatorname{sgn}} = \frac{1}{6}(z_1 - z_2 + z_3)$和$e_\chi = \frac{1}{3}(2z_1 - z_3)$。然后$e_\chi^2 = \frac{1}{9}(4z_1 - 4z_3 + 2z_1 + z_3) = \frac{1}{3}(2z_1 - z_3)$。
:::

::: solution exr:chor-cube-compute
这个测试`TestCube`在`examples/A8/characters/characters_test.go`中完成了这一过程。它列出$26$个向量，将两次旋转写成这些向量的置换，并用`Closure`构造出$24$种旋转。它把向量按零分量的个数分成面、棱、顶点三类，并用第一个坐标为$1$的顶点来命名每条对角线。它对对角线的作用给出$S_4$中的类和3.4节的表格。`PermChar`计算不动点的个数。在$1$的各共轭类上，有棱的180度旋转、面的180度旋转、120度旋转和90度旋转：

| 集合 | 特征 | 分解 |
|---|---|---|
| 面 | $6, 0, 2, 0, 2$ | $1 + \chi_2 + \chi_3'$ |
| 棱 | $12, 2, 0, 0, 0$ | $1 + \chi_2 + 2\chi_3 + \chi_3'$ |
| 顶点 | $8, 0, 0, 2, 0$ | $1 + \operatorname{sgn} + \chi_3 + \chi_3'$ |

每一项对平凡特征的系数都是$1$，因为旋转在每一类元素上都是传递的。维数相加：$6 = 1 + 2 + 3$，$12 = 1 + 2 + 6 + 3$和$8 = 1 + 1 + 3 + 3$。
:::

::: solution exr:chor-lean-char-one
```lean
import Mathlib

example {k G V : Type*} [Field k] [Group G] [AddCommGroup V] [Module k V]
    [FiniteDimensional k V] (ρ : Representation k G V) :
    ρ.character 1 = Module.finrank k V :=
  ρ.char_one
```
引理`Representation.char_one`就是这一命题。手算时，`rw [Representation.character, map_one, LinearMap.trace_one]`先把特征展开为$\rho(1)$的迹，再把$\rho(1)$替换为单位元，并利用单位元的迹等于维数这一点。
:::

::: solution exr:chor-orthogonality-proof
1. $\rho_U(h)p = \frac{1}{|G|}\sum_g \rho_U(hg) = p$，所以$p$将$U$映射到$U^G$。对于$u \in U^G$，$pu = \frac{1}{|G|}\sum_g u = u$。因此$p^2 = p$，且$p$是像为$U^G$的投影。投影的迹等于其像的空间维数，所以$\dim U^G = \operatorname{tr}p = \frac{1}{|G|}\sum_g \chi_U(g)$。
2. 由@thm:rgal-hom-invariants得$\operatorname{Hom}_G(V, W) = \operatorname{Hom}(V, W)^G$，由@prop:chor-constructions知$\operatorname{Hom}(V, W)$的特征是$\overline{\chi_V}\chi_W$。第1部分给出$\frac{1}{|G|}\sum_g \chi_W(g)\overline{\chi_V(g)} = \langle \chi_W, \chi_V \rangle$。
3. 若$V$和$W$不可约且不等价，则由A6得$\operatorname{Hom}_G(V, W) = 0$和@thm:ssm-schur。若$f: V \to W$是等价关系，则$\phi \mapsto f \circ \phi$把$\operatorname{End}_G(V)$映到$\operatorname{Hom}_G(V, W)$上，由A6得$\operatorname{End}_G(V) = \mathbb{C}$和@prop:ssm-schur-closed。因此维数是$1$。从而在两种情形下$\langle \chi_W, \chi_V \rangle$分别为$0$或$1$，即@thm:chor-orthogonality。
:::

::: solution exr:chor-idempotents-proof
1. 设$\rho$和$\sigma$的特征分别是$\chi$和$\psi$，$\rho$的次数为$n$。则$\chi(h)\psi(h^{-1}g) = \sum_{i, j, k}\rho(h)_{ii}\,\sigma(h^{-1})_{jk}\,\sigma(g)_{kj}$。若$\psi \ne \chi$，把证明中的关系$\frac{1}{|G|}\sum_h \rho(h)_{ii}\sigma(h^{-1})_{jk} = 0$中的$\rho$与$\sigma$互换，平均值就是$0$。若$\psi = \chi$，取$\sigma = \rho$。则$\frac{1}{|G|}\sum_h \rho(h)_{ii}\rho(h^{-1})_{jk} = \delta_{ij}\delta_{ik}/n$，平均值为$\sum_i \rho(g)_{ii}/n = \chi(g)/\chi(1)$。
2. $e_\chi e_\psi$中$g$的系数来自成对的$h \cdot h^{-1}g$：
$$ \frac{\chi(1)\psi(1)}{|G|^2}\sum_h \overline{\chi(h)}\,\overline{\psi(h^{-1}g)}. $$
由第1部分知，对$\psi \ne \chi$此式为$0$，对$\psi = \chi$此式为$\frac{\chi(1)^2}{|G|} \cdot \frac{\overline{\chi(g)}}{\chi(1)} = \frac{\chi(1)}{|G|}\overline{\chi(g)}$，即$e_\chi$中$g$的系数。
3. 由@cor:chor-regular，$\sum_\chi e_\chi$中$g$的系数为$\frac{1}{|G|}\sum_\chi \chi(1)\overline{\chi(g)} = \frac{1}{|G|}\overline{\chi_{\mathrm{reg}}(g)}$。它在$g = 1$处为$1$，在其他处为$0$，所以总和为$1$。
4. $e_\chi$的系数在各共轭类上为常数，所以$e_\chi$是中心元。
:::

::: solution exr:chor-fourier-proof
1. 因为$f$是类函数，所以$\rho(h)\hat{f}(\rho)\rho(h)^{-1} = \sum_g f(g)\rho(hgh^{-1}) = \hat{f}(\rho)$。由A6得@prop:ssm-schur-closed，故$\hat{f}(\rho) = cI$，从而$\chi(1)c = \sum_g f(g)\chi(g) = |G|\langle f, \overline{\chi} \rangle$。
2. 反演公式给出$f(g) = \frac{1}{|G|}\sum_\rho \chi_\rho(1)c_\rho\chi_\rho(g^{-1}) = \sum_\rho \langle f, \overline{\chi_\rho} \rangle\overline{\chi_\rho}(g)$。函数$\overline{\chi_\rho}$是对偶表示的特征；由于它的范数是$1$，它不可约。对偶的对偶又是$\rho$，所以$\rho \mapsto \rho^{*}$置换这些共轭类，从而和为$\sum_\chi \langle f, \chi \rangle\chi$。
3. 取$f$为反射的元素指示函数，则$\sum_g |f(g)|^2 = 3$。由第1部分得$\hat{f}(1) = 3$和$\hat{f}(\operatorname{sgn}) = -3$，而$\hat{f}(\chi) = 0$则因为$\chi$在反射处取值为$0$。每个反射都是自身的逆，且$f$是实值的，所以$f^{*} = f$。右端为$\frac{1}{6}(9 + 9 + 2 \cdot 0) = 3$。
:::

::: solution exr:chor-virtual-proof
1. 若$\theta \in R(G)$，则其系数$\langle \theta, \chi \rangle$是整数。反之，由@thm:chor-basis得$\theta = \sum_\chi \langle \theta, \chi \rangle\chi$，所以整数内积使$\theta$属于$R(G)$。
2. $\sum_\chi a_\chi^2 = 2$中整数$a_\chi$只能有两个取$\pm 1$，其余取$0$。
3. $\chi_3^2 = 9, 1, 1, 0, 1$。逐共轭类减去$1$、$\chi_2 = 2, 0, 2, -1, 0$和$\chi_3 = 3, 1, -1, 0, -1$，得到$\theta = 3, -1, -1, 0, 1$。它属于$R(S_4)$，范数为$\frac{1}{24}(9 + 6 + 3 + 0 + 6) = 1$，且$\theta(1) = 3 > 0$。所以由@prop:chor-virtual-irreducible知它不可约。它就是$\chi_3'$。
:::

::: solution exr:chor-group-determinant
1. $\rho_{\mathrm{reg}}(k)$在第$kh$行第$h$列处为$1$。所以$\sum_k x_k\rho_{\mathrm{reg}}(k)$的$(g, h)$号元素是$x_k$与$kh = g$的乘积，即$x_{gh^{-1}}$。
2. 由@cor:chor-regular和@cor:chor-determines可知，$\rho_{\mathrm{reg}}$等价于每个$\rho$的$d_\rho$个副本的直和。因此存在$P$，使$P^{-1}\rho_{\mathrm{reg}}(k)P$对所有$k$都是分块对角阵，且对角块为$\rho(k)$。于是$P^{-1}(\sum_k x_k\rho_{\mathrm{reg}}(k))P$也是分块对角阵，其对角块为$\sum_k x_k\rho(k)$，因而行列式等于各块行列式的乘积。
3. 对阿贝尔群$G$，每个$\rho$都是线性特征$\lambda$，满足$d_\rho = 1$（@thm:rgal-abelian-degree-one），且$\det(\sum_g x_g\lambda(g)) = \sum_g \lambda(g)x_g$。
4. $\Theta(S_3) = (\sum_g x_g)(\sum_g \operatorname{sgn}(g)x_g)\Phi^2$，其中$\Phi = \det(\sum_g x_g\rho(g))$对应平面，是一个次数为$2$的齐次多项式。各次数相加得$1 + 1 + 4 = 6$。由于在反射上$x_g = 0$，有$\Phi = \det(x_1I + x_r\rho(r) + x_{r^2}\rho(r)^2)$。在$\rho(r)$的特征向量基下，特征值为$\omega$和$\omega^2$，矩阵为对角矩阵，于是$\Phi = (x_1 + \omega x_r + \omega^2 x_{r^2})(x_1 + \omega^2 x_r + \omega x_{r^2})$。
:::

::: solution exr:chor-basis-fourier
1. 因为$\overline{\varphi}$在共轭类上是常数，所以$\rho(h)\rho_\varphi\rho(h)^{-1} = \sum_g \overline{\varphi(g)}\rho(hgh^{-1}) = \rho_\varphi$。由A6得@prop:ssm-schur-closed，故$\rho_\varphi = \lambda I$，从而$n\lambda = \sum_g \overline{\varphi(g)}\chi(g) = |G|\langle \chi, \varphi \rangle$。
2. 由第1部分，对每个不可约$\rho$都有$\rho_\varphi = 0$。由Maschke定理（第2章），每个表示$\sigma$都等价于若干不可约表示的直和，而$\sigma_\varphi$就是相应的$\rho_\varphi$之和，即为$0$。
3. 对于正则表示，$0 = \sum_g \overline{\varphi(g)}\,g \cdot 1 = \sum_g \overline{\varphi(g)}\,g$。元素$g$构成$\mathbb{C}[G]$的一组基，所以$\varphi = 0$。于是$\operatorname{Irr}(G)$张成的子空间在$\mathcal{C}(G)$中的正交补是$0$，而$\operatorname{Irr}(G)$张成$\mathcal{C}(G)$。再加@thm:chor-orthogonality，它就是标准正交基；共轭类的个数为$|\operatorname{Irr}(G)|$。这里没有用到A6和第11章。
:::
