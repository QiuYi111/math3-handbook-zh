---
title: 环面之间的映射
---

如果映射$f : \mathbb{C}/\Lambda \to \mathbb{C}/\Lambda'$由整函数$F$诱导，即对所有$z$有$f(z + \Lambda) = F(z) + \Lambda'$，就称它为*全纯的*。局部全纯映射可提升到这样的$F$，但我们以此作为定义。

::: theorem thm:ctor-maps (环面之间的映射)
设$f : \mathbb{C}/\Lambda \to \mathbb{C}/\Lambda'$全纯，且$f(0) = 0$。则存在唯一的$\alpha \in \mathbb{C}$，使得$\alpha\Lambda \subseteq \Lambda'$，模$\Lambda'$有$f(z) = \alpha z$。反之，每个这样的$\alpha$都给出一个全纯映射。若$\alpha \neq 0$，则$f$是满同态，其核$\alpha^{-1}\Lambda'/\Lambda$的阶为$[\Lambda' : \alpha\Lambda]$。
:::

::: proof
设$F$诱导$f$。对$\omega \in \Lambda$，函数$z \mapsto F(z + \omega) - F(z)$连续且取值于离散集$\Lambda'$，因此为常数。故$F'(z + \omega) = F'(z)$。所以$F'$对$\Lambda$是椭圆函数且无极点，由@thm:ell-liouville-constant知它为常数。因此$F(z) = \alpha z + \beta$，再由$f(0) = 0$得$\beta \in \Lambda'$。于是对每个$\omega \in \Lambda$有$\alpha\omega = F(\omega) - F(0) \in \Lambda'$。若$\alpha$和$\alpha'$给出相同的$f$，则对所有$z$有$(\alpha - \alpha')z \in \Lambda'$，故$\alpha = \alpha'$。反之显然。

若$\alpha \neq 0$，则$f$是加性且满射的，其核为$\alpha^{-1}\Lambda'/\Lambda$。乘以$\alpha$将核映满$\Lambda'/\alpha\Lambda$是有限的，因为$\alpha\Lambda$在$\Lambda'$.
:::

比较基本平行四边形的面积，得$[\Lambda' : \alpha\Lambda] = |\alpha|^2 A(\Lambda)/A(\Lambda')$，其中$A(\Lambda)$是$\Lambda$的基本平行四边形的面积。经过$\Phi$，每个$f$都变成映射$E_\Lambda \to E_{\Lambda'}$，满足$O \mapsto O$。这样的映射由有理函数给出，第 9 章把这些映射称为同源[@silverman2009，定理 VI.4.1]。我们不证明这部分。当$\alpha\Lambda = \Lambda'$时，该映射是同构，我们又回到@prop:ctor-homothetic-iso。

## 乘以 n

对于$\alpha = n$，该定理给出$[n]$，核为$E[n]$，阶为$n^2$，如@thm:ctor-torsion所示。

::: proposition prop:ctor-multiplication-n (乘以 n)
对$n \geq 1$，存在一个次数为$n^2$的有理函数$R_n$，满足$\wp(nz) = R_n(\wp(z))$。对于短 Weierstrass 方程$y^2 = x^3 + ax + b$，用它表示的格子形式$X = x$为$R_n = \phi_n/\psi_n^2$。
:::

::: proof
函数$\wp(nz)$在$\Lambda$上是椭圆函数，且是偶函数。由@thm:ell-rational-in-wp可知它是$R_1(\wp) + \wp'R_2(\wp)$；对$z$和$-z$取平均可消去奇部，因此$\wp(nz) = R_n(\wp(z))$。将$R_n = A/B$化为最简分式，分子、分母的次数分别为$a$和$b$。对每个$c$，函数$\wp - c$有两个零点（计重数）。因此$R_n(\wp)$在$B(\wp)$的零点处有$2b$个极点；当$a > b$时，在$0$处还有一个阶数为$2(a - b)$的极点。总共它有$2\max(a, b)$个极点。另一方面，$\wp(nz)$在$\tfrac1n\Lambda/\Lambda$的$n^2$个点处各有一个二阶极点。因此$\max(a, b) = n^2$。对于短 Weierstrass 形式，@prop:tors-division-recursion的第 3 部分在使$P, nP \neq O$成立的$P$组成的稠密集上给出$x(nP) = \phi_n/\psi_n^2$，因此这两个有理函数相等。第 3 章证明了该结论在$n = 2$时成立，并引用它作为一般情形的结论。
:::

## 额外映射

假设$\alpha \notin \mathbb{Z}$满足$\alpha\Lambda \subseteq \Lambda$。缩放不会改变这类$\alpha$的集合，因此设$\Lambda = \mathbb{Z} + \mathbb{Z}\tau$。将$\alpha = a + b\tau$和$\alpha\tau = c + d\tau$用整数$a, b, c, d$表示。于是
$$ \alpha\begin{pmatrix}1\\ \tau\end{pmatrix} = \begin{pmatrix}a & b\\ c & d\end{pmatrix}\begin{pmatrix}1\\ \tau\end{pmatrix} , $$
所以$\alpha$是整数矩阵的特征值，也是$T^2 - (a + d)T + (ad - bc)$的根。由于$\alpha \notin \mathbb{Z}$，有$b \neq 0$，因此$\tau = (\alpha - a)/b$；又因为$\tau \notin \mathbb{R}$，所以$\alpha \notin \mathbb{R}$。于是$\alpha$是虚二次整数，且$\tau$属于$\mathbb{Q}(\alpha)$。因此对大多数格子来说，整数是唯一可能的这类$\alpha$。

有两种格子具有这样的额外映射。

1. $y^2 = x^3 - x$的方格子$\Lambda = \varpi(\mathbb{Z} + \mathbb{Z}i)$满足$i\Lambda = \Lambda$。由@eq:ell-scaling得$\wp(iz) = -\wp(z)$和$\wp'(iz) = i\wp'(z)$。取$X = x$和$Y = 2y$，这就是曲线$(x, y) \mapsto (-x, iy)$的自同构。
2. 六边形格子$\mathbb{Z} + \mathbb{Z}\rho$（其中$\rho = e^{2\pi i/3}$）满足$\rho\Lambda = \Lambda$。它的曲线有$g_2 = 0$，因此是某个$y^2 = x^3 + b$；由$\wp(\rho z) = \rho\wp(z)$和$\wp'(\rho z) = \wp'(z)$得$(x, y) \mapsto (\rho x, y)$。

这些映射不一定是同构。在方格子上，$\alpha = 1 + i$的核为$(1 + i)^{-1}\Lambda/\Lambda$，阶为$|1 + i|^2 = 2$。它的非零元是$\varpi(1 + i)/2$，所以核是$\{O, (0, 0)\}$。在两个格子之间，由于$\Lambda = (1 - i)u\Lambda \subseteq u\Lambda$，$\alpha = 1$把$\mathbb{C}/\Lambda$满射到$\mathbb{C}/u\Lambda$上，且$u = (1 + i)/2$是@fig:ctor-homothety。这是从$y^2 = x^3 - x$满射到$y^2 = x^3 + 4x$的 2 次映射，核同样是$\{O, (0, 0)\}$。格子具有额外映射的曲线具有复乘，这是第 10 章的主题。

::: check chk:ctor-maps
1. 当$\Lambda = \mathbb{Z} + \mathbb{Z}i$时，哪些$\alpha$给出同构的全纯映射$\mathbb{C}/\Lambda \to \mathbb{C}/\Lambda$？
2. $R_2$的次数是多少？当$y^2 = x^3 + ax + b$时，$R_2$是什么？
3. 当$\Lambda = \mathbb{Z} + \mathbb{Z}\sqrt2\,i$时，哪些$\alpha$满足$\alpha\Lambda \subseteq \Lambda$？
:::
