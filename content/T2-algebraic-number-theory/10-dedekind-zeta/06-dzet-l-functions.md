---
title: 分圆域与 L-函数
---

是否存在以$7$结尾的无穷多个素数？T1给出了普遍答案但未证明（@thm:cheb-dirichlet）。cyclotomic域的类数公式可以证明这一点。为此，我们将$\mathbb{Q}(\zeta_m)$的zeta函数按模$m$的每个特征分解为一个级数。

## 模 m 的特征

A5 研究了群的特征。设$G$为有限阿贝尔群，$\hat G$为所有同态$\chi \colon G \to \mathbb{C}^{\times}$构成的群。我们把取定值$1$的特征记为$1$。

::: lemma lem:dzet-characters (有限阿贝尔群的特征标)
设$G$是一个阶为$N$的有限阿贝尔群。

1. 群 $\hat G$ 的阶为 $N$。
2. 对$G$中每个$g \neq 1$，都存在$\chi \in \hat G$，使得$\chi(g) \neq 1$。
3. 对于$\chi \in \hat G$，当$\chi = 1$时，和$\sum_{g \in G}\chi(g)$是$N$；否则为$0$。对于$g \in G$，当$g = 1$时，和$\sum_{\chi \in \hat G}\chi(g)$是$N$；否则为$0$。
4. 如果$g \in G$的阶是$f$，则$\displaystyle\prod_{\chi \in \hat G}(1 - \chi(g)T) = (1 - T^f)^{N/f}$。
:::

::: proof
*第1和第2部分。* 由@thm:fab-structure，我们可以取$G = \mathbb{Z}/d_1 \times \dots \times \mathbb{Z}/d_t$。一个特征由它在$t$个标准生成元处的值决定，而它在第$i$个生成元处的值可以是任意$d_i$次单位根。这样得到$d_1 \cdots d_t = N$个特征。若$g = (g_1, \dots, g_t)$满足$g_i \not\equiv 0 \pmod{d_i}$，则特征$\chi(x) = e^{2\pi ix_i/d_i}$具有$\chi(g) \neq 1$。

*第3部分。* 若对某个$h$有$\chi(h) \neq 1$，则$\chi(h)\sum_g\chi(g) = \sum_g\chi(hg) = \sum_g\chi(g)$，所以和为$0$。若$g \neq 1$，由第2部分取$\psi$，使$\psi(g) \neq 1$。于是$\psi(g)\sum_\chi\chi(g) = \sum_\chi(\psi\chi)(g) = \sum_\chi\chi(g)$，所以这个和也是$0$。

*第4部分。* 映射$\chi \mapsto \chi(g)$是从$\hat G$到$f$次单位根群的同态。它的像是$f'$次单位根群，其中$f' \mid f$。于是对所有$\chi$都有$\chi(g^{f'}) = 1$，由第2部分得$g^{f'} = 1$，进而$f' = f$。每个值都被$N/f$个特征取到。当$\eta$取遍所有$f$次单位根时，$1 - \eta T$的乘积是$1 - T^f$。
:::

::: lean lem:dzet-characters
:::

*模$m$的特征*是指群$(\mathbb{Z}/m\mathbb{Z})^{\times}$上的特征$\chi$。我们把它延拓到所有整数：当$\gcd(a, m) = 1$时，$\chi(a)$取$a$所在类上的值；否则$\chi(a) = 0$。由第1部分，这样的特征有$\varphi(m)$个。例如，由@thm:qfld-character，$\chi_d$是模$\lvert d\rvert$的特征。

设 $m' \mid m$，设 $\psi$ 是模 $m'$ 的一个特征。则 $\chi(a) = \psi(a)$ 对于 $\gcd(a, m) = 1$ 定义了一个模 $m$ 的特征。我们说 $\chi$ 来自 $\psi$，且来自模 $m'$。由于 $(\mathbb{Z}/m\mathbb{Z})^{\times}$ 映射到 $(\mathbb{Z}/m'\mathbb{Z})^{\times}$，不同的 $\psi$ 对应不同的 $\chi$。一个特征 $\chi$ 来自 $m'$ 当且仅当对所有与 $m$ 互素的 $a \equiv 1 \pmod{m'}$ 都有 $\chi(a) = 1$。

假设$\chi$来自$m_1$和$m_2$，那么它也来自$m_0 = \gcd(m_1, m_2)$。为说明这一点，设$a \equiv 1 \pmod{m_0}$与$m$互素。存在整数$b$，满足$b \equiv 1 \pmod{m_1}$和$b \equiv a \pmod{m_2}$，并且与$m_1$和$m_2$都互素。一个与$m' = \operatorname{lcm}(m_1, m_2)$互素的类中含有与$m$互素的数，所以我们可以取与$m$互素的$b$。于是$\chi(b) = 1$，又因$a/b \equiv 1 \pmod{m_2}$而有$\chi(a) = \chi(b)$。所以存在使$\chi$由之产生的最小模数$m_\chi$，它整除所有其他模数。它就是$\chi$的*导子*。$\chi$背后的模$m_\chi$特征记为$\chi^*$，满足$\chi = \chi^*$的特征称为*本原特征*。当$\gcd(a, m) = 1$时，$\chi^*(a) = \chi(a)$。对于其他$a$，$\chi(a)$的值为$0$，但$\chi^*(a)$可能与$0$不同。对于$\chi = 1$，导子是$1$，且对所有$a$有$\chi^*(a) = 1$。

## L函数

::: definition def:dzet-l-function (狄利克雷L函数)
特征$\chi$（模$m$）的**狄利克雷 L-函数**是
$$ L(s, \chi) = \sum_{a=1}^{\infty} \frac{\chi(a)}{a^s} . $$
:::

::: lean def:dzet-l-function
:::

该级数在$\operatorname{Re} s > 1$时绝对收敛。因为对所有$a, b$都有$\chi(ab) = \chi(a)\chi(b)$，所以$\zeta(s)$的欧拉乘积的证明在这里给出
$$ L(s, \chi) = \prod_p \frac{1}{1 - \chi(p)p^{-s}} . $$ {#eq:dzet-l-euler}
对于模$1$的特征，它就是$\zeta(s)$。设$\chi \neq 1$。由@lem:dzet-characters的第3部分，$\chi(a)$在$m$个连续整数上的和为$0$。因此和$\chi(1) + \dots + \chi(N)$的绝对值至多为$m$。由@prop:dzet-half-plane取$b = 0$，该级数在$\operatorname{Re} s > 0$时收敛，且$L(s, \chi)$在那里全纯。特别地，$L(1, \chi)$是一个数。

::: theorem thm:dzet-factorization (分圆域的 zeta 函数) {lean="none: the zeta function of a cyclotomic field as a product of L-functions needs the Euler product over the prime ideals and the splitting law, which Mathlib does not have"}
设$m \geq 1$，$K = \mathbb{Q}(\zeta_m)$。则对$\operatorname{Re} s > 1$
$$ \zeta_K(s) = \prod_{\chi} L(s, \chi^*) , $$
其中$\chi$遍历模$m$的$\varphi(m)$个特征。
:::

::: proof
所有欧拉乘积都绝对收敛。因此，只需比较每个素数处的因子$p$。设$m = p^km'$与$p \nmid m'$，并设$f$为$p$对$m'$的阶。

由@prop:cyfd-splitting可知，在$K$中，$p$上有$\varphi(m')/f$个素理想，每个的残差次数为$f$。因此，$\zeta_K(s)$在$p$处的因式为$(1 - p^{-fs})^{-\varphi(m')/f}$。

在右边，$\chi^*(p) \neq 0$表示$p$不能整除$\chi$的导数。导数整除$m$，因此它也整除$m'$，即$\chi$来自一个模$m'$的特征$\psi$。然后$\chi^*(p) = \psi(p)$。因此右边的因子是$(1 - \psi(p)p^{-s})^{-1}$在所有模$m'$的$\varphi(m')$特征$\psi$上的乘积。由@lem:dzet-characters的第4部分，结合$G = (\mathbb{Z}/m'\mathbb{Z})^{\times}$，$g$中$p$与$T = p^{-s}$的类，得到$(1 - p^{-fs})^{-\varphi(m')/f}$。
:::

将$\chi$代入$\chi^*$的位置，会使公式在整除$m$的素数处为假。该定理两边在$\operatorname{Re} s > 1 - 1/\varphi(m)$上是亚纯的，因此由恒等定理可知二者在此处相等。

::: example ex:dzet-zeta-12 (四个角色代表$\mathbb{Q}(\zeta_{12})$)
这个群$(\mathbb{Z}/12\mathbb{Z})^{\times} = \{1, 5, 7, 11\}$有四个特征。它们对应的本原特征是$1$、$\chi_{-4}$、$\chi_{-3}$和$\chi_{12}$，其中一个是$\mathbb{Q}$的，另一个是每个二次子域$\mathbb{Q}(i)$、$\mathbb{Q}(\sqrt{-3})$、$\mathbb{Q}(\sqrt3)$的。因此$\zeta_K(s) = \zeta(s)L(s, \chi_{-4})L(s, \chi_{-3})L(s, \chi_{12})$。在$p = 2$处，特征$\chi_{-4}$和$\chi_{12}$是$0$，且$\chi_{-3}(2) = -1$。其余两个因子的乘积是$(1 - 2^{-s})^{-1}(1 + 2^{-s})^{-1} = (1 - 4^{-s})^{-1}$。它属于一个范数为$4$的素理想，确实如此，且$m' = 3$和$f = 2$。
:::

## 没有L函数在1处为零

::: corollary cor:dzet-nonvanishing (L函数在1处不为零)
设$\chi \neq 1$为模$m$的特征。则$L(1, \chi) \neq 0$。
:::

::: proof
在@thm:dzet-factorization中，特征$1$给出因子$\zeta(s)$，它在$s = 1$处有一阶极点。其余因子在$s = 1$处全纯。若其中一个在$s = 1$处取$0$，则这个零点会抵消极点，乘积在$s = 1$处就会全纯。但由@thm:dzet-class-number-formula，$\zeta_K$在该处有极点。所以$L(1, \chi^*) \neq 0$。由@eq:dzet-l-euler，
$$ L(s, \chi) = L(s, \chi^*)\prod_{p \mid m}(1 - \chi^*(p)p^{-s}) $$
对于$\operatorname{Re} s > 1$，且由$\operatorname{Re} s > 0$的恒等定理可知。在$s = 1$处，有限乘积中的任何因子都不是$0$，因为$\lvert\chi^*(p)p^{-1}\rvert < 1$。
:::

::: lean cor:dzet-nonvanishing
:::

::: theorem thm:dzet-dirichlet (狄利克雷关于等差数列中素数定理)
设 $m \geq 1$ 和 $\gcd(a, m) = 1$。则存在一个常数 $C$ 使得
$$ \left\lvert \sum_{p \equiv a \, (m)} \frac{1}{p^s} - \frac{1}{\varphi(m)}\log\frac{1}{s - 1} \right\rvert \leq C \qquad \text{for } 1 < s < 2 . $$
所以存在无穷多个质数 $p \equiv a \pmod m$。
:::

::: proof
设 $1 < s < 2$。在本证明中，$O(1)$是$s$的函数，且其上界与$s$无关。对于模$m$的特征$\chi$，令
$$ \ell_\chi(s) = \sum_p\sum_{k=1}^{\infty}\frac{\chi(p)^k}{k\,p^{ks}} . $$
双级数绝对收敛，且$e^{\ell_\chi(s)} = L(s, \chi)$由@eq:dzet-l-euler及对数级数得出。含有$k \geq 2$的项的绝对值总和至多为$\sum_p\sum_{k \geq 2}p^{-k} = \sum_p\frac{1}{p(p-1)} \leq 1$。所以
$$ \sum_p\frac{\chi(p)}{p^s} = \ell_\chi(s) + O(1) . $$ {#eq:dzet-log-l}

*特征$1$。*这里$L(s, 1) = \zeta(s)\prod_{p \mid m}(1 - p^{-s})$。$(s-1)\zeta(s)$在$[1, 2]$上连续且为正，在$s = 1$处的值为$1$。所以实数$\ell_1(s) = \log L(s, 1)$为$\log\frac{1}{s-1} + O(1)$。

*一个字符 $\chi \neq 1$。* 我们有 $L(1, \chi) \neq 0$由 @cor:dzet-nonvanishing得出。所以对于 $s$在某个区间 $(1, 1 + \delta)$内，数 $L(s, \chi)$位于以 $L(1, \chi)$为中心、半径为 $\frac12\lvert L(1, \chi)\rvert$的圆盘内。在这个圆盘上存在一个连续且有界的对数函数 $\lambda$。级数 $\ell_\chi$在 $s \geq s_0 > 1$上一致收敛。因此 $\ell_\chi(s) - \lambda(L(s, \chi))$是连续的，其值是 $2\pi i$的整数倍。所以它是一个常数，且 $\ell_\chi$在 $(1, 1 + \delta)$上有界。对于 $1 + \delta \leq s < 2$，我们有 $\lvert\ell_\chi(s)\rvert \leq \sum_p\sum_k p^{-k(1+\delta)}$。因此 $\ell_\chi(s) = O(1)$。

*$a$类。* 根据@lem:dzet-characters的第3部分对元素$pa^{-1}$的论述，和$\sum_\chi\chi(a)^{-1}\chi(p)$等于$\varphi(m)$对于$p \equiv a \pmod m$，且对所有其他素数而言是$0$。所以
$$ \sum_{p \equiv a \, (m)}\frac{1}{p^s} = \frac{1}{\varphi(m)}\sum_\chi\chi(a)^{-1}\sum_p\frac{\chi(p)}{p^s} = \frac{1}{\varphi(m)}\log\frac{1}{s-1} + O(1) . $$
右边对于$s \to 1$没有界。有限和是有界的。
:::

::: lean thm:dzet-dirichlet
:::

主项在每个类别 $a$ 中都相同，因此没有一个类别更优，@fig:dzet-progressions 表明了这一点，对于 $m = 20$ 也是如此。两个类别中不超过 $x$ 的素数个数之比趋于 $1$，这是一个更深的定理，由 de la Vallée Poussin [@vallee1896] 证明。

::: figure fig:dzet-progressions {fig=t2-dzet-progressions width=0.85}
小于$10000$的$1227$个质数，除了$2$和$5$之外，分布在模$20$且与$20$互质的八个类中。虚线表示平均值$1227/8$。以$7$结尾的质数属于$7$和$17$类。
:::

::: check chk:dzet-l-functions
1. 按$2$处的值列出模$5$的字符，并给出它们的导数。
2. 哪些模$15$的数来自模$3$，哪些来自模$5$？
3. 把$K = \mathbb{Q}(\zeta_8)$的$\zeta_K(s)$写成四个级数的乘积，并求它在$p = 3$处和$p = 17$处的因子。
:::
