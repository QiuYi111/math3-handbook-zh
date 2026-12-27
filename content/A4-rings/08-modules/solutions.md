---
title: 答案与解法
---

## 自我检测

::: answer chk:modh-modules
1. $\mathbb{Z}$不是$\mathbb{Q}$上的模：乘积$\tfrac12 \cdot 1 = \tfrac12$不在$\mathbb{Z}$中。$\mathbb{Q}$是$\mathbb{Z}$上的模，因为每个阿贝尔群都是（@prop:modh-abelian-z）。
2. $4 \cdot 5 = 20 = 2$和$(-2) \cdot 3 = -6 = 0$在$\mathbb{Z}/6$中。
3. $T(1, 2) = (2, 0)$ 和 $T^2(1, 2) = T(2, 0) = (0, 0)$。所以 $(x^2 + 3x + 1) \cdot (1, 2) = (0, 0) + (6, 0) + (1, 2) = (7, 2)$。
4. $n \mapsto n + 1$不是同态，因为它把$0$送到$1$。$n \mapsto 3n$是同态。
:::

::: answer chk:modh-submodules
1. 第一个集合是子模：若$a + b$与$c + d$都是偶数，则$r(a + b) + (c + d)$也是偶数。第二个集合不是：$(1, 0)$与$(0, 1)$都在其中，但它们的和$(1, 1)$不在其中。
2. 子模是$T$-不变子空间。一个不变直线由一个特征向量张成，而$\operatorname{diag}(1, 2)$的特征向量是$e_1$和$e_2$的非零倍数。因此，子模是$0$、$\mathbb{R}e_1$、$\mathbb{R}e_2$和$\mathbb{R}^2$。
3. $\varphi(5, 7) = 15 - 7 = 8 = 2$在$\mathbb{Z}/6$中，且$\varphi(0, j) = -j$。所以$(5, 7)$属于$(0, 4)$类。
:::

::: answer chk:modh-homomorphisms
1. 有$\gcd(12, 18) = 6$，由@prop:modh-hom-cyclic。它们在$1$处的值是$18/6 = 3$的倍数：$0, 3, 6, 9, 12, 15$。
2. $6x = 0$在$\mathbb{Z}/9$中当且仅当$3 \mid x$，因此核是$\{0, 3, 6\}$。像集是$\{0, 6, 3\}$，相同的集合。余核是$(\mathbb{Z}/9)/\{0, 3, 6\} \cong \mathbb{Z}/3$。
3. $x \mapsto 2x$是一个同态：它在$1$处的值是$2$，且$3 \cdot 2 = 6 = 0$在$\mathbb{Z}/6$中成立。映射$x \mapsto x$没有良好定义：$3 = 0$在$\mathbb{Z}/3$中成立，但在$\mathbb{Z}/6$中$3 \neq 0$不成立。
:::

::: answer chk:modh-direct-sums
1. $\mathbb{Z}/10 = \{0, 5\} \oplus \{0, 2, 4, 6, 8\}$。两者在$0$处相遇，和共有$2 \cdot 5 = 10$个元素。
2. 是的，子模$D = \mathbb{Z}(1, 1)$有补模$K = \mathbb{Z}(1, 0)$：$D \cap K = 0$，且$D + K$包含$(1, 0)$和$(1, 1) - (1, 0) = (0, 1)$。
3. 不对。在$\mathbb{Z}/4$中，元素$1$的阶是$4$。在$\mathbb{Z}/2 \oplus \mathbb{Z}/2$中，每一个元素$y$都有$2y = 0$。
:::

::: answer chk:modh-free
1. 向量$(1, 1)$和$(1, -1)$构成一组基。每个$(a, b)$中，当$a + b$为偶数时，是$s(1, 1) + t(1, -1)$与$s = (a + b)/2$的乘积，其中$t = (a - b)/2$为整数，且仅以这种方式成立。
2. 第一个矩阵的行列式是$4 - 3 = 1$，因此它是$\mathbb{Z}^2$（@prop:modh-free-matrices）的一个自同构。第二个矩阵的行列式是$2$，它不是$\mathbb{Z}$中的单位元，因此它不是：$(1, 0)$不在它的像中。
3. $\mathbb{Z}[x]$是自由的，其基为$1, x, x^2, \dots$。$\mathbb{Z}[\tfrac12]$不是自由的，由@prop:modh-q-not-free的证明可知：其中任意两个元素总是相关的，且对$q \neq 0$在其中，$q/2$属于它但不属于$\mathbb{Z}q$（@exr:modh-q-not-free）。
:::

::: answer chk:modh-exact
1. 精确地：$f$在$3 \cdot 3 = 0$中定义良好，因为在$\mathbb{Z}/9$中；它是单射的，因为在$3x = 0$中，仅当$\mathbb{Z}/9$中的元素满足$x = 0$在$\mathbb{Z}/3$中时成立。映射$g$是满射的，且$\ker g = \{0, 3, 6\} = \operatorname{im} f$。它不分解：$\mathbb{Z}/9$中有一个阶为$9$的元素，而$\mathbb{Z}/3 \oplus \mathbb{Z}/3$中没有这样的元素。
2. 精确地：$\operatorname{im} f = \{0, 3\} = \ker g$，$f$是单射，$g$是满射。它分裂：$s(x) = 4x$是同态$\mathbb{Z}/3 \to \mathbb{Z}/6$，因为$3 \cdot 4 = 12 = 0$在$\mathbb{Z}/6$中，且$g(s(1)) = 4 = 1$在$\mathbb{Z}/3$中。
3. $s(t) = (t, 0, 0)$有$\varphi(s(t)) = t$。核的基是$(1, -1, 0)$和$(0, 1, -1)$：若$a + b + c = 0$，则$(a, b, c) = a(1, -1, 0) + (a + b)(0, 1, -1)$，且这两个向量是线性无关的。
:::

::: answer chk:modh-torsion
1. 一个元素$(x, a, b)$是挠元当且仅当$a = b = 0$。因此，挠子模是$\mathbb{Z}/6 \oplus 0 \oplus 0$。
2. 一个整数恰好杀死$\mathbb{Z}/4 \oplus \mathbb{Z}/6$当且仅当它是$4$和$6$的倍数。因此，消去子是$12\mathbb{Z}$。
3. $T(1, 0) = (0, 0)$，所以 $x \in \operatorname{Ann}((1, 0))$，且没有非零常数能消去 $(1, 0)$。因此 $\operatorname{Ann}((1, 0)) = (x)$。对于 $(0, 1)$：$T(0, 1) = (1, 0)$ 且 $T^2(0, 1) = 0$。一个多项式 $c_0 + c_1 x + \dots$ 能消去 $(0, 1)$ 当且仅当 $c_0 (0, 1) + c_1 (1, 0) = 0$，即 $c_0 = c_1 = 0$。所以 $\operatorname{Ann}((0, 1)) = (x^2)$。
:::

::: answer chk:modh-presentations
1. 具有列向量$(4, 0, 0)$和$(0, 6, 0)$的$3 \times 2$矩阵：三个生成元，带有$4e_1 = 0$和$6e_2 = 0$，在$e_3$上无关系。
2. $\det A = 16 - 36 = -20$，所以该模有 $20$ 个元素。
3. 唯一的一行是 $(4 \ \ 6)$。第3步和第4步将其变为 $(6 \ \ 4)$，然后变为 $(4 \ \ 2)$，再变为 $(2 \ \ 0)$。主元是 $2$，模是 $\mathbb{Z}/(4\mathbb{Z} + 6\mathbb{Z}) = \mathbb{Z}/2$。
:::

## 练习题

::: solution exr:modh-modules-or-not
1. 是的，$\mathbb{R}$是定义在子域$\mathbb{Q}$上的向量空间，如同@ex:modh-examples的第4部分所述。
2. 不对。乘积$\tfrac12 \cdot 1$不在$\mathbb{Z}$中。
3. 是的，这个乘积是良定义的：如果$a \equiv a'$模$4$，那么$ab \equiv a'b$模$2$；如果$b \equiv b'$模$2$，那么$ab \equiv ab'$模$2$。公理成立，因为它们在$\mathbb{Z}$中成立。这是由环同态$\mathbb{Z}/4 \to \mathbb{Z}/2$给出的模。
4. 不对。乘积未定义：$0 = 2$在$\mathbb{Z}/2$中，但$0 \cdot 1 = 0$和$2 \cdot 1 = 2$在$\mathbb{Z}/4$方面不同。
:::

::: solution exr:modh-submodules-z12
1. 由@ex:modh-correspondence可知，共有六个，每一个对应一个$d$的因数$12$：由$d$生成的子群$d\mathbb{Z}/12\mathbb{Z}$，各有$12/d$个元素。它们是$\{0\}$、$\{0, 6\}$、$\{0, 4, 8\}$、$\{0, 3, 6, 9\}$、$\{0, 2, 4, 6, 8, 10\}$和$\mathbb{Z}/12$。由$d$生成的子群包含于由$d'$生成的子群，当且仅当$d' \mid d$，因此该图是$12$的因数的格，倒置而成。
2. 同样的六个。乘以$r + 12\mathbb{Z}$的结果等于乘以整数$r$的结果，因此一个子群在$\mathbb{Z}/12$的标量作用下封闭，当且仅当它在$\mathbb{Z}$的标量作用下封闭。
3. 六个都是循环群：每个群都由$d$生成。
:::

::: solution exr:modh-is-hom
1. 是的：$2(a + a') - (b + b') = (2a - b) + (2a' - b')$和$2(ra) - rb = r(2a - b)$。
2. 不对：$2 \cdot 1 = 2$对应$4$，但$2 \cdot 1^2 = 2$。
3. 是的：它定义良好，因为$3 \mid 6$，且保持和与倍数。
4. 映射 $v \mapsto -v$ 是同态，因为 $T(-v) = -Tv$。投影 $P(a, b) = (a, 0)$ 不是：$PT(1, 0) = P(0, 1) = (0, 0)$，但 $TP(1, 0) = T(1, 0) = (0, 1)$。所以 $P(x \cdot v) \neq x \cdot P(v)$ 对于 $v = (1, 0)$。
:::

::: solution exr:modh-presentation-z2-z
1. $\mathbb{Z}/2 \oplus \mathbb{Z}$：列$\binom{2}{0}$。$\mathbb{Z}/4 \oplus \mathbb{Z}/6$：矩阵$\operatorname{diag}(4, 6)$。$\mathbb{Z}^3$：长度为$3$的零列，它表示一个不说明任何信息的生成关系。
2. 行列式是 $4 - 6 = -2$，所以该模有两个元素，由 @prop:modh-quotient-order可知。它等于 $\mathbb{Z}/2$，这是唯一的两个元素的群。
:::

::: solution exr:modh-hom-zm-zn
1. $\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Z}/12, \mathbb{Z}/18) \cong \mathbb{Z}/6$，在$1$处取值为$0, 3, 6, 9, 12, 15$，由@prop:modh-hom-cyclic得出。$\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Z}/5, \mathbb{Z}/7) = 0$，因为$\gcd(5, 7) = 1$：在$1$处的唯一取值是$0$。
2. 第一个陈述是@prop:modh-hom-from-r带$R = \mathbb{Z}$。第二个陈述中，同态$\varphi: \mathbb{Z}/n \to \mathbb{Z}$在$\mathbb{Z}$中有$n\varphi(1) = \varphi(n \cdot 1) = \varphi(0) = 0$，所以$\varphi(1) = 0$和$\varphi = 0$。
3. 设$\varphi: \mathbb{Q} \to \mathbb{Z}$是一个同态，且$q \in \mathbb{Q}$。对每一个$n \geq 1$，$\varphi(q) = \varphi(n \cdot \tfrac{q}{n}) = n\varphi(\tfrac{q}{n})$，因此$n$整除$\varphi(q)$。能被每一个$n \geq 1$整除的唯一整数是$0$。
:::

::: solution exr:modh-ideal-free
1. 对于$a, b \in I$，$b \cdot a - a \cdot b = 0$。如果$a$和$b$不是$0$，则这是一个非零系数的关系。如果其中一个是$0$，比如$a$，那么$1 \cdot a = 0$就是一个。
2. 若$I$是自由的，则由第1部分可知，基至多含一个元素，且非空，因为$I \neq 0$。所以对基元素$a$有$I = Ra$，且$I$是主理想的。反之，若$I = Ra$包含$a \neq 0$，则$ra = 0$给出$r = 0$，因为$R$是整环。所以$\{a\}$是基。
3. 由第2部分可知，只需证明$(2, x)$不是主理想。若$(2, x) = (f)$，则$f$整除$2$，所以$f = \pm 1$或$\pm 2$。但$\pm 2$不能整除$x$，且$1 \notin (2, x)$，因为每个元素$2g + xh$的常数项均为偶数。
:::

::: solution exr:modh-q-not-free
1. 假设 $\mathbb{Q} = \mathbb{Z}q_1 + \dots + \mathbb{Z}q_k$成立且 $q_i = a_i / b_i$成立。设 $b = b_1 \cdots b_k$。则 $\mathbb{Q}$中的每一个元素都是 $1/b$的整数倍。但 $1/(2b)$不是，因为 $1/(2b) = n/b$推出 $n = 1/2$。
2. $\mathbb{Z}[\tfrac12]$是$\mathbb{Q}$的一个子模，且$\mathbb{Q}$是无挠的：$nq = 0$与$n \neq 0$得到$q = 0$。其中任意两个元素都是相关的，如同在@prop:modh-q-not-free的证明中所示，因此一组基将是一个单元素$q = a/2^k \neq 0$。但$q/2 = a/2^{k+1}$位于$\mathbb{Z}[\tfrac12]$中而不位于$\mathbb{Z}q$中。
:::

::: solution exr:modh-torsion-quotient
写出$f_1 = (1, 2)$和$f_2 = (0, 1)$。它们构成$\mathbb{Z}^2$的一个基，因为$(a, b) = af_1 + (b - 2a)f_2$，且$(2, 4) = 2f_1$。

1. $2(1, 2) = (2, 4)$位于$\mathbb{Z}(2, 4)$之中，因此$f_1$类被$2$消灭。它不是$0$，因为$(1, 2)$不是$(2, 4)$的整数倍。
2. 设 $n(a, b) \in \mathbb{Z}(2, 4)$ 与 $n \neq 0$。在基 $f_1, f_2$ 下，右边无 $f_2$ 部分，因此 $n(b - 2a) = 0$，且 $b = 2a$。所以扭类是 $af_1$ 的类，即 $0$ 和 $f_1$ 的类。然后 $M_{\mathrm{tors}} \cong \mathbb{Z}/2$，且 $M/M_{\mathrm{tors}} = \mathbb{Z}^2 / \mathbb{Z}f_1 \cong \mathbb{Z}$，由 $(a, b) \mapsto b - 2a$ 得出。
3. $\mathbb{Z}^2$的自同构$(a, b) \mapsto (a, b - 2a)$把$f_1$映到$e_1$，把$(2, 4)$映到$(2, 0)$。因此$M \cong \mathbb{Z}^2/\mathbb{Z}(2, 0) \cong \mathbb{Z}/2 \oplus \mathbb{Z}$。
:::

::: solution exr:modh-invariant-subspaces
1. 一个子模$W$在$V_T$中，对和与常数封闭，因此是一个子空间。它对$x$封闭，所以$T(W) \subseteq W$。反之，一个不变子空间对每个幂$T^i$封闭，因而对每个$f(T) = \sum c_i T^i$也封闭。
2. 对于$\operatorname{diag}(1, 2)$：$0$，$\mathbb{R}e_1$，$\mathbb{R}e_2$和$\mathbb{R}^2$，如同@chk:modh-submodules所示。对于$T(a, b) = (b, 0)$：不变直线由一个特征向量张成。由$(b, 0) = \lambda(a, b)$得到$\lambda b = 0$和$b = \lambda a$，因此$b = 0$。子模是$0$，$\mathbb{R}e_1$和$\mathbb{R}^2$。
3. 对于$v \neq 0$，向量$v$和$Tv$是线性无关的，因为$Tv$是$v$绕直角旋转得到的。所以$\mathbb{R}[x]v \supseteq \mathbb{R}v + \mathbb{R}Tv = \mathbb{R}^2$，且$v$生成。$v$的消去子包含$x^2 + 1$。不存在次数不超过$1$的非零多项式能消去$v$，因为$c_0 v + c_1 Tv = 0$迫使$c_0 = c_1 = 0$。所以$\operatorname{Ann}(v) = (x^2 + 1)$：它对其中首一的最低次多项式$g$是$(g)$，且$g = x^2 + 1$。由@prop:modh-cyclic得$V_T \cong \mathbb{R}[x]/(x^2 + 1)$。
:::

::: solution exr:modh-cokernel
对于$A$：$A(u, v) = (u + 2v)(2, 1)$。核是$\mathbb{Z}(2, -1)$，像就是$\mathbb{Z}(2, 1)$。从$\mathbb{Z}^2$到$\mathbb{Z}$的映射$\psi(a, b) = a - 2b$的核是$\mathbb{Z}(2, 1)$，因此余核是$\cong \mathbb{Z}$。

对于$B$：核是$0$，像空间是$2\mathbb{Z} \oplus 4\mathbb{Z}$，余核是$\mathbb{Z}/2 \oplus \mathbb{Z}/4$。
:::

::: solution exr:modh-isomorphism-proof
1. 设 $K = \ker\varphi$。若 $m + K = m' + K$，则 $m - m' \in K$，因此 $\varphi(m) = \varphi(m')$，且 $\bar\varphi$有定义。它是同态：$\bar\varphi(r(m + K) + (m' + K)) = \varphi(rm + m') = r\varphi(m) + \varphi(m')$。若 $\bar\varphi(m + K) = 0$，则 $m \in K$，且 $m + K$是 $M/K$的零元。所以 $\bar\varphi$是单射。它的像为 $\operatorname{im}\varphi$。
2. 由$A = 4\mathbb{Z}$和$B = 6\mathbb{Z}$得：$A + B = 2\mathbb{Z}$与$A \cap B = 12\mathbb{Z}$。所以$(4\mathbb{Z} + 6\mathbb{Z})/6\mathbb{Z} \cong 4\mathbb{Z}/12\mathbb{Z}$，它是阶为$3$的循环群，由$4$生成。
3. 设$p: M \to N$是$p(n) = n$在$N$（@prop:modh-summand）上的同态。它在$L$上的限制是保持$N$的同态$L \to N$，因此$N$是$L$的直和因子。反之不成立：$N = L = 2\mathbb{Z}$是$L$的直和因子，但不是$M = \mathbb{Z}$（@ex:modh-not-summand）的直和因子。
:::

::: solution exr:modh-rank-proof
1. 设$\varphi: R^m \to R^n$是满射，$\mathfrak{m}$是极大理想，且$k = R/\mathfrak{m}$。如同证明@thm:modh-rank一样，$\varphi$诱导了一个$k$-线性映射$k^m \cong R^m/\mathfrak{m}R^m \to R^n/\mathfrak{m}R^n \cong k^n$。该映射是满射，因为$\varphi$是满射。一个映射到$k^n$的满射线性映射的秩为$n$，其秩至多为$m$。因此$m \geq n$。
2. 如果秩为$n$的自由模由$m$个元素张成，那么@prop:modh-quotient-of-free给出一个映射$R^m \to R^n$，它是满射的。所以$m \geq n$。
3. 证明需要一个极大理想，而零环没有：它的唯一理想是整个环。在零环上，每一个模都是$0$，因此$R^m \cong R^n$对所有$m$和$n$成立。
:::

::: solution exr:modh-splitting-lemma
放入 $k(m) = (r(m), g(m))$。它是一个同态 $M \to N \oplus P$。

它是单射的。如果$r(m) = 0$和$g(m) = 0$，则$m = f(n)$对某个$n$成立，由在$M$处的精确性可知。则$n = rf(n) = r(m) = 0$，所以$m = 0$。

它是满射的。给定$(n, p)$，选取$m_0$使得$g(m_0) = p$，并设$m = m_0 + f(n - r(m_0))$。然后$g(m) = p$，因为$gf = 0$，且$r(m) = r(m_0) + n - r(m_0) = n$。

设 $h = k^{-1}$。由于 $k(f(n)) = (rf(n), gf(n)) = (n, 0)$，得 $h(n, 0) = f(n)$。矩阵 $k(h(n, p)) = (n, p)$的第二项是 $g(h(n, p))$，因此 $g(h(n, p)) = p$。
:::

::: solution exr:modh-not-finitely-generated
1. 假设 $I = (f_1, \dots, f_k)$。$f_i$仅使用有限个变量，设为其中的 $x_1, \dots, x_N$。则 $x_{N+1} = \sum_i g_i f_i$对某个 $g_i \in R$成立。应用环同态 $R \to R$，它将 $x_1, \dots, x_N$映射到 $0$，并保持其他变量不变。每个 $f_i$属于 $I$，因此其常数项为 $0$，且被映射为 $0$。左边 $x_{N+1}$保持不变。所以 $x_{N+1} = 0$，这与事实相矛盾。
2. 模块$R$由$1$生成，其子模块$I$不是有限生成的。
3. $R \to R/I$、$r \mapsto r(1 + I)$的核是$I$。这个生成元的一个表示矩阵会有有限列张成$I$，而这与第1部分的规定相矛盾。
:::

::: solution exr:modh-noether
一个解说明了@noether1927中同构定理出现的部分，并列出其中的假设条件。该列表包含一个模、作用于该模的一组算子、算子映射到自身的子模，以及保持和与算子的映射。然后将这些条件与@thm:modh-isomorphism-theorems中的假设并列，指出论文不需要的假设，例如标量环的可交换性。用我们的说法，第一个定理表述如下：若$\varphi$是$M$到$N$的满同态，则$N$与$M$模去被$\varphi$映射到$0$的元素构成的子模同构。本题的重点在于，论文仅对模证明了这些定理，之后便将其用于理想的情形。
:::

::: solution exr:modh-projective
1. 这是@prop:modh-free-splits。
2. 设$P$是投射的。由@prop:modh-quotient-of-free可知，存在一个满射映射$\pi: F \to P$，且$F$是自由的。序列$0 \to \ker\pi \to F \to P \to 0$分裂，因此$F \cong \ker\pi \oplus P$由@thm:modh-split得出，且$P$是$F$的直和因子。反之，设$F = P \oplus Q$是自由的，且$0 \to N \to M \xrightarrow{g} P \to 0$是精确的。由第1部分可知，映射$g'(m, q) = (g(m), q)$从$M \oplus Q$到$P \oplus Q = F$可分裂：存在$s'$使得$g's' = \mathrm{id}$成立。记$s'(p, 0) = (m, q)$。则$(g(m), q) = (p, 0)$，所以$s(p) = m$定义了一个同态$s: P \to M$，且$gs = \mathrm{id}_P$成立。
3. 在$\mathbb{Z}$上，序列$0 \to \mathbb{Z} \xrightarrow{n} \mathbb{Z} \to \mathbb{Z}/n \to 0$不分裂（@ex:modh-split），所以$\mathbb{Z}/n$不是投射模。在$\mathbb{Z}/n$上，模$\mathbb{Z}/n$是自由模，基为$1$，因此它是投射模。在$\mathbb{Z}/6 = \{0, 3\} \oplus \{0, 2, 4\}$（@ex:modh-z6）中，两部分都是$\mathbb{Z}/6$-子模。所以$\{0, 2, 4\}$是自由$\mathbb{Z}/6$-模$\mathbb{Z}/6$的直和因子，由第2部分可知它是投射模。根据@ex:modh-free的第4部分，它不是自由模。
:::

::: solution exr:modh-zmodule-compute
1. `Order`返回$20$对应第一个矩阵，因为它的行列式是$-20$。第二个矩阵的秩是$1$：它的第二行是$\tfrac32$倍的第一行，因此阶梯形矩阵的第二行没有主元，模是无穷大。第三个矩阵的行列式是$-3$，其阶数是$3$。
2. 阶梯形为 $H = \begin{pmatrix} 2 & 0 \\ -2 & 10 \end{pmatrix}$，因此 `Elements`列出了 $20$个向量 $(v_1, v_2)$，具有 $0 \leq v_1 \leq 1$和 $0 \leq v_2 \leq 9$。$e_1$类的阶为 $10$。一个倍数 $te_1$仅当 $t = 2s$为偶数时才属于张成空间。于是 $(2s, 0) - s(2, -2) = (0, 2s)$必须属于 $\mathbb{Z}(0, 10)$，所以 $5 \mid s$。因此没有元素的阶为 $20$，该模不是循环的。第九章表明它是 $\mathbb{Z}/2 \oplus \mathbb{Z}/10$。
3. 用$10^5$个矩阵对每个$N$进行运算，得到以下比例。当$N = 5$时：$0.0408$的模是$0$，另有$0.0559$个是无穷模。当$N = 20$时：$0.0029$和$0.0059$。当$N = 100$时：$0.0001$和$0.0005$。随着$N$增大，两个比例都迅速下降，因为行列式的取值越来越多。因此，随机整数矩阵几乎总能给出含有多个元素的有限模。
:::
