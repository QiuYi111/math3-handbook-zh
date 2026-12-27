---
title: 答案与解法
---

## 自我检测

::: answer chk:bpq-opening
1. 阶$30 = 2 \cdot 3 \cdot 5$和$42 = 2 \cdot 3 \cdot 7$。下一个是$60$。
2. 在$g = (1\ 2)(3\ 4)$的类上，特征$1, \operatorname{sgn}, \chi_2, \chi_3, \chi_3'$取值为$1, 1, 2, -1, -1$。所以$\sum_\chi \chi(1)\chi(g) = 1 + 1 + 4 - 3 - 3 = 0$。满足$3 \nmid \chi(1)$的特征是$1$、$\operatorname{sgn}$和$\chi_2$，且这三个特征都满足$|\chi(g)| = \chi(1)$。
3. 由A3，@prop:act-p-group-center，$Z(G) \ne 1$。若$Z(G) \ne G$，则它是除$1$和$G$外的正规子群。若$Z(G) = G$，则$G$是阿贝尔群，且阶为$p$的子群是正规的，它不是$1$或$G$，因为$a \ge 2$。
:::

::: answer chk:bpq-integers
1. 设 $x = \sqrt 2 + i$。则 $(x - \sqrt 2)^2 = -1$，因此 $x^2 + 3 = 2\sqrt 2\,x$。平方得 $x^4 + 6x^2 + 9 = 8x^2$，所以 $x^4 - 2x^2 + 9 = 0$。
2. 是：$\frac{3 + \sqrt 5}{2}$是$x^2 - 3x + 1$的根。不是：$\frac{1 + \sqrt 3}{2}$的最小多项式是$x^2 - x - \frac12$，它的系数不是整数，所以根据@prop:bpq-rational第1部分，它不是根。
3. 于是$\chi(g) = \frac32$由@prop:bpq-character-values是有理代数整数，因此由@prop:bpq-rational可知它是整数。但$\frac32$不是整数。
:::

::: answer chk:bpq-degrees
1. $\omega_{\chi_4} = 1, 0, 5, -3, -3$，因为$15 \cdot 0/4 = 0$、$20 \cdot 1/4 = 5$和$12 \cdot (-1)/4 = -3$。
2. 度数$3$是可能的：$3 \mid 12$且$9 < 12$，并且$A_4$有这样的度数。度数$4$不可能，因为$4^2 > 12$与@cor:chor-sum-squares矛盾。
3. 由@cor:bpq-center-degree知每个度数整除$4$。每个$z \in Z(G)$由@cor:rgal-center-scalar是绝对值为$1$的标量，所以$|\chi(z)| = \chi(1)$和$1 = \langle \chi, \chi \rangle \ge |Z(G)|\chi(1)^2/|G|$。于是$\chi(1)^2 \le 4$，度数为$1$或$2$。
:::

::: answer chk:bpq-class-lemma
1. 共轭是$(1 + i)/2$和$(1 - i)/2$，它们的多项式是$x^2 - x + \frac12$。如果$\alpha$是代数整数，那么由@thm:bpq-ring，$\alpha^8 = (i/2)^4 = \frac1{16}$也是。这与@prop:bpq-rational矛盾。所以$\alpha$不是代数整数。
2. 在大小为$3$的$(1\ 2)(3\ 4)$类上，度数为$2$的特征满足$2$。在大小为$8$的$(1\ 2\ 3)$类上，度数为$3$的两个特征满足$0$。
3. 否。因为$\gcd(12, 5) = 1$，由@thm:bpq-class-lemma得$\chi(g) = 0$或$|\chi(g)| = 5$。
:::

::: answer chk:bpq-milestone
1. 它覆盖$72 = 2^3 \cdot 3^2$、$100 = 2^2 \cdot 5^2$和$200 = 2^3 \cdot 5^2$。它不覆盖$120 = 2^3 \cdot 3 \cdot 5$或$360 = 2^3 \cdot 3^2 \cdot 5$，而$A_6$的阶为$360$，且是单群。
2. 大小$3$和$8 = 2^3$是素数幂。大小为$3$的类和$1$构成$V_4$。大小为$8$的类包含$3$-循环，它们生成$A_4$。
3. 对$g \in Z(Q)$，整个$Q$中心化$g$，所以$|C|$整除$[G : Q] = p^a$。对任意阶为$q$的元素，其类的大小可能被$q$整除，这时它不必是素数幂。
:::

::: answer chk:bpq-frobenius
1. $D_5$作用在五边形的五个顶点上。一个反射固定一个顶点，除$1$外的旋转不固定任何顶点。所以除$1$外没有元素固定两个点，因此$D_5$是以$H$（一个顶点的稳定子$\langle s \rangle$）为补的弗罗贝尼乌斯群。核是旋转群$C_5$。
2. 否。取$H = S_3$为$4$和$g = (3\ 4) \notin H$的稳定子，则群$gHg^{-1}$是$3$的稳定子，而$(1\ 2)$同时属于两者。
3. 在$1$、$(1\ 2)(3\ 4)$、$(1\ 2\ 3)$、$(1\ 3\ 2)$的类上，$\theta_\psi = 1, 1, \omega, \omega^2$。它是核为$V_4$的线性特征。
:::

## 练习题

::: solution exr:bpq-golden
数$\varphi = (1 + \sqrt 5)/2$是方程$x^2 - x - 1$的根。数$\frac12$是有理数但不是整数，因此由@prop:bpq-rational它不是代数整数。对$\beta = (1 + \sqrt 5)/4$，得到$(4\beta - 1)^2 = 5$，所以$\beta$是方程$x^2 - \frac12x - \frac14$的根。这个多项式在$\mathbb{Q}$上不可约，因为$\beta$是无理数，因此它是$\beta$的最小多项式。它没有整数系数，所以由@prop:bpq-rational的第1部分，$\beta$不是代数整数。
:::

::: solution exr:bpq-order-15
由@thm:bpq-degree-divides，每个度数整除$15$；由@cor:chor-sum-squares，它的平方至多为$15$。所以度数是$1$和$3$。设$\ell$是线性特征的个数，$k$是度数为$3$的特征个数。则$15 = \ell + 9k$。由@prop:rgal-linear-abelianization，$\ell$是阿贝尔群$G/G'$的线性特征个数，由@thm:rgal-abelian-degree-one知它为$[G : G']$。所以$\ell$整除$15$。这里$k = 1$给出$\ell = 6$，它不能整除$15$。所以$k = 0$、$\ell = 15$，且$G' = 1$。
:::

::: solution exr:bpq-order-8
由$p = 2$，@cor:bpq-order-p2给出$p^2 = 4$个一维特征和$p - 1 = 1$个度为$p = 2$的特征。所以度数为$1, 1, 1, 1, 2$，且$4 \cdot 1 + 4 = 8$。第4章$D_4$和$Q_8$的表包含这些度数。
:::

::: solution exr:bpq-determinant
设$m$为$m_i$和$A = (a_{ij})$的列向量。则$(\alpha I - A)m = 0$。由于$1 \in M$是$m_i$的整数系数线性组合，有$m_i \ne 0$使$m \ne 0$。核中含有非零向量的方阵行列式为$0$，所以$\det(\alpha I - A) = 0$。用莱布尼茨公式展开$f(x) = \det(xI - A)$。每一项都是$x\delta_{ij} - a_{ij}$的乘积，所以$f \in \mathbb{Z}[x]$。只有对角元素的乘积次数为$r$，所以$f$是次数为$r$的首一多项式。因此$\alpha$是首一多项式$f$的根。
:::

::: solution exr:bpq-rational-root
设$\alpha = a/b$满足$\gcd(a, b) = 1$和$b \ge 1$，并是$x^n + c_{n-1}x^{n-1} + \dots + c_0$的根，其中$c_i \in \mathbb{Z}$。乘以$b^n$：
$$ a^n = -b\bigl(c_{n-1}a^{n-1} + c_{n-2}a^{n-2}b + \dots + c_0b^{n-1}\bigr) . $$
所以 $b \mid a^n$。如果素数 $r$整除 $b$，则 $r \mid a^n$且 $r \mid a$，与 $\gcd(a, b) = 1$矛盾。所以 $b = 1$，且 $\alpha = a$是整数。
:::

::: solution exr:bpq-order-p3
由A3，@prop:act-p-group-center、$Z(G) \ne 1$、$Z(G) \ne G$。假设$|Z(G)| = p^2$。则$G/Z(G)$的阶为$p$，且由某个$xZ(G)$生成。$G$的每个元素都是$x^iz$，其中$z \in Z(G)$，且两个这样的元素可交换。所以$G$是阿贝尔群，这是错的。因此$|Z(G)| = p$，$[G : Z(G)] = p^2$。

每个$z \in Z(G)$由@cor:rgal-center-scalar作为标量$c$作用，且由$z$，所以$|c| = 1$。于是$|\chi(z)| = \chi(1)$，并且
$$ 1 = \langle \chi, \chi \rangle \ge \frac{1}{|G|}\sum_{z \in Z(G)} |\chi(z)|^2 = \frac{|Z(G)|\,\chi(1)^2}{|G|} . $$
所以 $\chi(1)^2 \le [G : Z(G)] = p^2$。由 @cor:bpq-center-degree可知，$\chi(1)$整除 $p^2$，因此 $\chi(1) \in \{1, p\}$。
:::

::: solution exr:bpq-mobius
设$\gcd(a, b) = 1$，并设$\varepsilon$和$\eta$是原始的$a$次和$b$次单位根。若$(\varepsilon\eta)^k = 1$，则$\varepsilon^k = \eta^{-k}$同时是$a$次和$b$次单位根，所以它的阶整除$\gcd(a, b) = 1$。因此$a \mid k$且$b \mid k$，从而$\varepsilon\eta$是原始的$ab$次单位根。同样的论证表明$\varepsilon\eta = \varepsilon'\eta'$推出$\varepsilon = \varepsilon'$和$\eta = \eta'$。设$\omega$是原始的$ab$次单位根，选取$u, v$使$ua + vb = 1$。则$\omega = \omega^{vb}\omega^{ua}$。这里$\omega^b$的阶为$a$，且$v$与$a$互素，所以$\omega^{vb}$是原始的$a$次单位根。同样，$\omega^{ua}$是原始的$b$次单位根。因此$(\varepsilon, \eta) \mapsto \varepsilon\eta$是双射，且$r_{ab}(1) = r_a(1)r_b(1)$。

所有$m$次单位根的和为$1$（当$m = 1$时）和$0$（当$m > 1$时）。原始的$p^e$次单位根是$p^e$次单位根中不是$p^{e-1}$次单位根的那些。因此$r_p(1) = 0 - 1 = -1$，而当$e \ge 2$时$r_{p^e}(1) = 0 - 0 = 0$。现在把$n$写成素数幂的乘积，并用第一部分。
:::

::: solution exr:bpq-pq
由@thm:bpq-degree-divides，每个度数整除$pq$，且它的平方至多为$pq < q^2$。所以度数是$1$和$p$。设$\ell$是线性特征的个数，$k$是度数为$p$的特征个数。则$pq = \ell + kp^2$，且$\ell = [G : G']$整除$pq$，理由同@exr:bpq-order-15。由于$\ell = p(q - kp)$，得$p \mid \ell$，所以$\ell = p$或$\ell = pq$。如果$\ell = p$，则$q - kp = 1$和$p \mid q - 1$，但这是不可能的。因此$\ell = pq$，$G' = 1$。由A3中的柯西定理，$G$有阶为$p$的元素$x$和阶为$q$的元素$y$。它们可交换，所以$xy$的阶为$pq$，从而$G$是循环群。
:::

::: solution exr:bpq-half-sums
若$\eta = \varepsilon$，则平均值为$\varepsilon$。若$\eta = -\varepsilon$，则为$0$。两者均为代数整数。

反过来，设$\xi = \varepsilon\eta^{-1}$和$\beta = (1 + \xi)/2$，使得$(\varepsilon + \eta)/2 = \eta\beta$。如果$\eta\beta$是代数整数，那么由@thm:bpq-ring，$\beta = \eta^{-1}(\eta\beta)$也是。数$\beta$是$n$次根$1$和$\xi$的平均，其共轭为$\beta_j = (1 + \xi^j)/2$。因为$\xi = 2\beta - 1$，
$$ \beta_j = \frac{1 + (2\beta - 1)^j}{2} = \frac{1 + (-1)^j}{2} + \sum_{i=1}^j \binom{j}{i}2^{i-1}(-1)^{j-i}\beta^i . $$
第一项是 $0$ 或 $1$，所以 $\beta_j \in \mathbb{Z}[\beta]$。$\mathbb{Z}[\beta]$ 的每一项都是代数整数，由 @thm:bpq-ring 得出。由 @lem:bpq-average，得 $\beta = 0$ 或 $|\beta| = 1$。若 $\beta = 0$，则 $\xi = -1$。若 $|1 + \xi| = 2$，则 $\xi = 1$。因此 $\eta = \pm\varepsilon$。
:::

::: solution exr:bpq-frobenius-count
设$h \in H$和$x \in N$都不同于$1$，且$hx = xh$。则$h = xhx^{-1} \in H \cap xHx^{-1}$。由$N \cap H = 1$，有$x \notin H$，所以$H \cap xHx^{-1} = 1$，这是错的。由@thm:bpq-frobenius-kernel，$N$是正规的，所以$H$通过共轭作用在$N \setminus \{1\}$上。每个点的稳定子是$1$，所以每个轨道有$|H|$个元素，从而$|H|$整除$|N| - 1$。对$S_3$、$A_4$和$F_{20}$，数对$(|H|, |N| - 1)$分别为$(2, 2)$、$(3, 3)$和$(4, 4)$。
:::

::: solution exr:bpq-compute
`examples/A8/algint/algint_test.go`中的测试`TestS5`和`TestGL2F3`用`Central`和`ClassLemma`做这件事。对$S_5$，在类型$1^5$、$2\,1^3$、$3\,1^2$、$2^2\,1$、$4\,1$、$3\,2$和$5$的类（大小为$1, 10, 20, 15, 30, 20, 24$）上，$\omega$中度数为$1, 1, 4, 4, 5, 5, 6$的各行是
$$ \begin{gathered} 1, 10, 20, 15, 30, 20, 24; \quad 1, -10, 20, 15, -30, -20, 24; \\ 1, 5, 5, 0, 0, -5, -6; \quad 1, -5, 5, 0, 0, 5, -6; \quad 1, 2, -4, 3, -6, 4, 0; \\ 1, -2, -4, 3, 6, -4, 0; \quad 1, 0, 0, -5, 0, 0, 4 . \end{gathered} $$
所有数都是整数。表中的四个格是：类 $2^2\,1$ 中大小为 $15$ 的度 $4$ 出现两次，类 $5$ 中大小为 $24$ 的度 $5$ 出现两次，每格的值都是 $0$。最后一行给出 $\omega = 24 \cdot 1/6 = 4$ 在 $5$-循环上的值。

对于$\mathrm{GL}_2(\mathbb{F}_3)$，元素阶为$1, 2, 4, 3, 6, 2, 8, 8$、大小为$1, 1, 6, 8, 8, 12, 6, 6$的类，度数为$2$的忠实特征给出$\omega = 1, -1, 0, -4, 4, 0, \pm 3i\sqrt 2, \mp 3i\sqrt 2$，其余值都是整数。四个格是两个度数为$3$的特征在大小为$8$的两个类上的值，每格为$0$。
:::

::: solution exr:bpq-lean
```lean
import Mathlib.RepresentationTheory.Character

example {k G V : Type*} [Field k] [Group G] [Finite G] [AddCommGroup V] [Module k V]
    [FiniteDimensional k V] (ρ : Representation k G V) (g h : G) :
    IsIntegral ℤ (ρ.character g * ρ.character h + ρ.character (g * h)) :=
  ((ρ.isIntegral_character g).mul (ρ.isIntegral_character h)).add
    (ρ.isIntegral_character (g * h))
```
引理`Representation.isIntegral_character`说明，对于任意域$k$和任意有限群，每个值在$\mathbb{Z}$上都是整的。而`IsIntegral.mul`和`IsIntegral.add`说明，整元素集合对乘法和加法封闭。
:::

::: solution exr:bpq-kronecker
设$s$为与$n$互素的$j$的个数，并设$\alpha_j = c(\zeta^j)$。对于$m \ge 1$，数$\alpha^m = c(\zeta)^m$关于多项式$c(x)^m$的伴随数为$\alpha_j^m$。与@lem:bpq-average的证明相同，由@lem:bpq-galois-average可知，多项式$P_m(x) = \prod_j (x - \alpha_j^m)$具有有理系数。由@thm:bpq-ring可知它们是代数整数，所以都是整数。$x^{s-k}$的系数是$\binom{s}{k}$个绝对值不超过$1$的数的乘积之和，所以其绝对值不超过$\binom{s}{k}$。因此只有有限多个多项式$P_m$出现，它们的根构成有限集$R$。每个$\alpha^m$都属于$R$，所以对某个$m < m'$，有$\alpha^m = \alpha^{m'}$。由于$\alpha \ne 0$，$\alpha^{m' - m} = 1$。
:::

::: solution exr:bpq-class-center
设$\rho$的特征是$\chi$。由@thm:bpq-class-lemma，$|\chi(g)| = \chi(1)$，所以由@prop:chor-basic第4部分得$\rho(g) = cI$。对每个$h \in G$，$\rho(ghg^{-1}h^{-1}) = cI\rho(h)c^{-1}I\rho(h)^{-1} = I$。因此$ghg^{-1}h^{-1} \in K$，且$gK$与每个$hK$可交换。

设$G$是单群且非阿贝尔，并设$\chi \ne 1$。那么$K$是正规子群且不是$G$，所以$K = 1$。若$\chi(g) \ne 0$，则$g$属于$Z(G)$，而它是正规子群且不是$G$，所以$g = 1$。在$A_5$中，@fig:bpq-a5-check的五个格的值都是$0$，这与上述结论一致。
:::

::: solution exr:bpq-minimal-normal
由@thm:bpq-burnside，$G$可解；再由A3、@thm:solv-closure，$N$也可解。用$x \in G$作共轭，把$N$映到$N$，并把换位子映到换位子，所以把$N'$映到$N'$，且$N'$是$G$的正规子群。因为$N \ne 1$可解，所以$N' \ne N$。由极小性，$N' = 1$，所以$N$是阿贝尔群。

设$r \in \{p, q\}$整除$|N|$。$N$中阶为$r$的幂的元素构成子群，因为$N$是阿贝尔群。用$G$作共轭会把它映到自身，而由柯西定理它不等于$1$。所以它就是$N$，且$N$是$r$-群。同样地，满足$x^r = 1$的元素$x \in N$构成$G$的正规子群，且不等于$1$，所以这些元素就是$N$，因此每个不是$1$的元素的阶都是$r$。
:::

::: solution exr:bpq-frobenius-abelian
因为$H$是阿贝尔群，每个$\psi \in \operatorname{Irr}(H)$都是线性的（@thm:rgal-abelian-degree-one），所以$\theta_\psi(1) = 1$。对$\psi, \psi'$，$\theta_\psi\theta_{\psi'}$和$\theta_{\psi\psi'}$都是$N$上的$1$，且在$h \in H$的每个共轭（$h \ne 1$）处取值为$\psi(h)\psi'(h)$。每个元素都属于$N$或$H$的某个共轭，所以这两个函数一致。$\theta_\psi$在$H$上的限制是$\psi$，所以$\psi \mapsto \theta_\psi$是单射。由于$G = NH$和$N \cap H = 1$，从$H$到$G/N$的映射$h \mapsto hN$是满射，其核为$1$，所以$G/N \cong H$。对$F_{20}$和$\psi_k(x \mapsto 2x) = i^k$，在$1$、$x + 1$、$4x$、$2x$和$3x$这些类上，
$$ \theta_{\psi_k} = 1, 1, (-1)^k, i^k, (-i)^k \qquad (k = 0, 1, 2, 3), $$
第5章的四个线性特征。
:::

::: solution exr:bpq-tate
设$\rho_m(g_1, \dots, g_m) = \rho(g_1) \otimes \dots \otimes \rho(g_m)$。其特征为$\chi(g_1)\cdots\chi(g_m)$，由@prop:ctab-direct-product以及对$m$的归纳知其不可约。由@cor:rgal-center-scalar，每个$z \in Z$都作用为$\lambda(z)I$，其中$\lambda(zz') = \lambda(z)\lambda(z')$。对于子群$D$中满足$z_1 \cdots z_m = 1$的$(z_1, \dots, z_m)$，
$$ \rho_m(z_1, \dots, z_m) = \lambda(z_1)\cdots\lambda(z_m)I = \lambda(z_1 \cdots z_m)I = I . $$
子群$D$是中心子群，所以是正规子群，且$\rho_m$定义了$G^m/D$的一个表示，其像与原表示相同。该表示不可约，因为它有相同的不变子空间。其度为$d^m$，且$|G^m/D| = |G|^m/|Z|^{m-1} = [G : Z]^m|Z|$。由@thm:bpq-degree-divides，$d^m$整除$[G : Z]^m|Z|$。

设$t = [G : Z]$，并把$t/d = u/v$写成最简分数。那么对每个$m$，$[G : Z]^m|Z|/d^m = (u/v)^m|Z|$都是整数，所以对每个$m$，$v^m$整除$|Z|$。因此$v = 1$，且$d$整除$t$。
:::

::: solution exr:bpq-matsuyama
1. 真子群的阶为$p^{a'}q^{b'} < |G|$，所以是可解群。若$1 \ne N \ne G$是正规子群，则$N$和$G/N$同样可解，由A3、@thm:solv-closure，$G$也可解。所以$G$是单群，且$G \ne 1$。阿贝尔群是可解群，所以$G$不是阿贝尔群。若$a = 0$，则由A3、@prop:act-p-group-center知$Z(G) \ne 1$，于是$Z(G) = G$且$G$是阿贝尔群，这是错的。所以$a \ge 1$，同理$b \ge 1$。
2. 由拉格朗日定理，$P \cap Q = 1$。若$xy = x'y'$，其中$x, x' \in P$且$y, y' \in Q$，则$x'^{-1}x = y'y^{-1} \in P \cap Q$，所以$x = x'$且$y = y'$。因此$PQ$有$|P||Q| = |G|$个元素。
3. 因为$Q \le C_G(g)$，所以$|C| = [G : C_G(g)]$整除$p^a$。若$|C| = 1$，则$Z(G) \ne 1$，于是$Z(G) = G$，这是错的。所以$|C| = p^k$，其中$k \ge 1$。由第2部分，每个$y \in G$都可写成$xq$，其中$x \in P$且$q \in Q$，并且$ygy^{-1} = xqgq^{-1}x^{-1} = xgx^{-1}$。所以$C = \{xgx^{-1} : x \in P\}$。
4. 由$C$生成的子群是正规子群，且不等于$1$，所以它就是$G$。由第3部分，它的生成元为$xgx^{-1}$，其中$x \in P$。因为$|C| > 1$，所以$C_G(g) \ne G$，于是由第1部分知它可解，并且包含$Q$。
:::
