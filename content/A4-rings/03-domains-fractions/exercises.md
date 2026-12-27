---
title: 练习
---

::: exercise exr:idom-is-domain {level=1}
哪些环是整环？为每个答案给出理由。

1. $\mathbb{Z}/15$和$\mathbb{Z}/13$。
2. $(\mathbb{Z}/4)[x]$.
3. $\mathbb{Q} \times \mathbb{Q}$.
4. 由满足$a, b \in \mathbb{Z}$的复数$a + 2bi$组成的集合。
5. 实数对角$2 \times 2$矩阵组成的环。
:::

::: exercise exr:idom-char-product {level=1}
1. 求$\mathbb{Z}/4 \times \mathbb{Z}/6$、$\mathbb{Z}/5 \times \mathbb{Z}/5$和$\mathbb{Z} \times \mathbb{Z}/2$的特征。
2. 设$R$和$S$为特征分别为$m$和$n$的环。证明$\operatorname{char}(R \times S) = \operatorname{lcm}(m, n)$。
3. 1~3号环中，哪些是整环？
:::

::: exercise exr:idom-units-sqrt-minus-two {level=1}
在$\mathbb{Z}[\sqrt{-2}]$中：

1. 求单位。
2. 找出所有范数为$2$、$3$和$6$的元素；
3. 证明 $2 + \sqrt{-2} = \sqrt{-2}\,(1 - \sqrt{-2})$，并将因子分解 $6 = 2 \cdot 3$ 和 $6 = (2 + \sqrt{-2})(2 - \sqrt{-2})$ 与 $\mathbb{Z}[\sqrt{-5}]$ 中的 $6$ 的因子分解进行比较。
:::

::: exercise exr:idom-norm-mult {level=2}
1. 通过展开等式的左右两边，证明恒等式$(a^2 - db^2)(c^2 - de^2) = (ac + dbe)^2 - d(ae + bc)^2$。
2. 取 $d = -1$。利用 $5 = 1^2 + 2^2$ 和 $13 = 2^2 + 3^2$，将 $65$ 以两种方式表示为两个平方数的和。（提示：使用 $(1 + 2i)(2 + 3i)$ 和 $(1 + 2i)(2 - 3i)$。）
3. 取 $d = 2$。使用 $7 = 3^2 - 2 \cdot 1^2$ 求出整数 $u$ 和 $v$，满足 $49 = u^2 - 2v^2$ 和 $v \neq 0$。
:::

::: exercise exr:idom-sqrt3-units {level=2}
1. 证明$2 + \sqrt 3$是$\mathbb{Z}[\sqrt 3]$的一个单位，并推导出$\mathbb{Z}[\sqrt 3]$有无穷多个单位。
2. 证明$\mathbb{Z}[\sqrt 3]$中的任意元素的范数都不等于$-1$。（提示：模$3$讨论。）
3. 用@prop:idom-sqrt2-units的方法证明：$\mathbb{Z}[\sqrt 3]$的单位是满足$n \in \mathbb{Z}$的$\pm(2 + \sqrt 3)^n$。
:::

::: exercise exr:idom-finite-char {level=2}
设$R$是一个含$n$个元素的有限环。

1. 证明$\operatorname{char} R$是正数，且整除$n$。（提示：考察$1$在加法群$(R, +)$中的阶。）
2. 设$R$为特征为$p$的整环。对加法群$(R, +)$使用柯西定理（@thm:act-cauchy），证明$n$是$p$的幂，无需借助 A2 中的向量空间。
3. 找出一个有 $12$ 个元素且特征为 $6$ 的环。
:::

::: exercise exr:idom-frac-gaussian {level=2}
1. 证明$\mathbb{Q}(i)$是$\mathbb{C}$的一个子域，并且$\mathbb{Q}(i)$中的每一个元素都是两个高斯整数的商。由此推得$\Phi : \operatorname{Frac} \mathbb{Z}[i] \to \mathbb{Q}(i)$与@thm:idom-universal之间是同构。
2. 将$\dfrac{3 + 4i}{1 - 2i}$和$\dfrac{2 + i}{1 + i}$写成$r + si$的形式。$1 - 2i$在$\mathbb{Z}[i]$中能否整除$3 + 4i$？$1 + i$能否整除$2 + i$？
:::

::: exercise exr:idom-frac-x2 {level=2}
设$F$为一个域，设$R = F[x^2]$为$F[x]$中仅含$x$的偶次幂的多项式集合。

1. 证明$R$是$F[x]$的子环，因此是一个整环。
2. 由@cor:idom-smallest-field，$\operatorname{Frac} R$是$F(x)$中所有商$f/g$（其中$f, g \in R$）所成集合$L$的一个复制品。证明$x \notin L$。
3. 设 $\operatorname{char} F \neq 2$。证明 $L$是 $F(x)$中满足 $h(-x) = h(x)$的 $h$的集合。（提示：将 $h = f/g$的分子和分母同时乘以 $g(-x)$。）
:::

::: exercise exr:idom-zp-ideals {level=2}
设$p$为一个质数。

1. 证明$\mathbb{Z}_{(p)}$的每个非零理想都形如$p^k\mathbb{Z}_{(p)}$，且其中的$k \geq 0$唯一。（提示：在理想中取一个$k$在@eq:idom-zp-form中取值最小的元素。）
2. 推得$\mathbb{Z}_{(p)}$中的每一个理想都是主理想，且所有理想构成一个链。
3. 证明$\mathbb{Z}_{(p)}/p\mathbb{Z}_{(p)}$是一个有$p$个元素的域。
:::

::: exercise exr:idom-universal-localization {level=3}
设$R$为整环，设$S$为满足$0 \notin S$的乘法集。设$\varphi : R \to T$为到交换环$T$的环同态，使得对$S$中的每个$s$，$\varphi(s)$都是$T$的单位。

1. 证明存在唯一的环同态$\Phi : S^{-1}R \to T$，使得对所有$R$中的$a$都有$\Phi(a/1) = \varphi(a)$，并且$\Phi(a/s) = \varphi(a)\varphi(s)^{-1}$。
2. 说明为何当$S = R \setminus \{0\}$时，@thm:idom-universal就是这种情况。
3. 求从$\mathbb{Z}[\tfrac12]$到$\mathbb{Z}/5$的环同态，并证明不存在从$\mathbb{Z}[\tfrac12]$到$\mathbb{Z}/4$的环同态。
:::

::: exercise exr:idom-frobenius-onto {level=3}
设$p$为一个质数。

1. 设$F$为特征为$p$的有限域。证明$F$中的每一个元素在$F$中都有且仅有一个$p$次方根。在$\mathbb{F}_9$中@ex:idom-frobenius-f9，求$\alpha$的立方根。
2. 证明$x$不是$\mathbb{F}_p(x)$中的$p$次方。（提示：比较$f^p = xg^p$中两边的次数。）
3. 推导出无限域$\mathbb{F}_p(x)$的弗罗贝尼乌斯映射是一一对应但不是满射。
:::

::: exercise exr:idom-finite-ideals {level=3}
设$R$是只有有限多个理想的整环。

1. 对$R$中的$a \neq 0$，证明存在$n \geq 1$，使得$(a^n) = (a^{n+1})$。
2. 推得$a$是单位，因此$R$是一个域。
3. 给出一个只有有限多个理想的环的例子，它不是域。
:::

::: exercise exr:idom-subrings-q {level=3}
设$A$是$\mathbb{Q}$的一个子环。注意$A$包含$\mathbb{Z}$，因为它包含$1$。

1. 设$a/b \in A$为最简分数。证明$1/b \in A$。（提示：使用贝祖定理，@thm:bezout。）
2. 设$P$是满足$1/p \in A$的素数$p$所组成的集合，设$S$是$P$中素数的乘积所组成的集合，其中$1$表示空积。证明$S$是乘法集，并且$A = S^{-1}\mathbb{Z}$。
3. 推导可知，$\mathbb{Q}$的子环与素理想集合之间存在一一对应关系。哪个集合对应$\mathbb{Z}$？哪个对应$\mathbb{Q}$？哪个对应$\mathbb{Z}_{(3)}$？
:::

::: exercise exr:idom-gauss-fermat {level=4 source=gauss1801}
高斯在1801年的《算术研究》中，利用二项式定理给出了费马定理的一个证明。

1. 设$a_1, \dots, a_k$是特征为$p$的交换环中的元素。证明$(a_1 + \dots + a_k)^p = a_1^p + \dots + a_k^p$。
2. 推导：对每个整数$a \geq 0$，$a^p \equiv a \pmod p$，方法是把$a = 1 + 1 + \dots + 1$写出来。
3. 高斯改用多项式系数：直接证明，除非有一个$e_j$等于$p$，否则$p$整除$(a_1 + \dots + a_k)^p$中$a_1^{e_1} \cdots a_k^{e_k}$这一项的系数$p!/(e_1! \cdots e_k!)$。
4. 统计长度为$p$、字母表包含$a$个字母且并非全部由同一字母构成的字符串，并按循环移位进行分组。由此再次推导出$a^p \equiv a \pmod p$。
:::

::: exercise exr:idom-pell {level=4 source=lenstra2002}
设$d > 1$是一个不是完全平方数的整数。

1. 证明$x^2 - dy^2 = 1$的整数解恰好是$\mathbb{Z}[\sqrt d]$中范数为$1$的元素$x + y\sqrt d$，并且这些解在$\mathbb{Z}[\sqrt d]^{\times}$中构成指数为$1$或$2$的子群。
2. 接受存在一个单位$u \neq \pm 1$（数论卷已证明这一点）。证明存在一个最小单位$\varepsilon > 1$，并且所有单位都是形如$\pm \varepsilon^n$的数，其中$n \in \mathbb{Z}$。
3. 对于$d = 7$，通过在$b = 1, 2, 3, \dots$中搜索来找出$\varepsilon$，并证明没有单位的范数为$-1$。
4. 对于$d = 61$，接受$\varepsilon = 29718 + 3805\sqrt{61}$。验证$N(\varepsilon) = -1$，并在正整数中求$x^2 - 61y^2 = 1$的最小解。
:::

::: exercise exr:idom-units-compute {level=2 compute=true}
使用`quadint`包中的@alg:idom-factor-norm。

1. 对于$d = 2, 3, 5, 6, 7, 13$，列出$\mathbb{Z}[\sqrt d]$的单位与$\lvert b \rvert \leq 10^5$。找出最小单位$\varepsilon > 1$，并验证列表中的每一个单位都是$\pm \varepsilon^n$。
2. 在这些$d$中，哪些存在范数为$-1$的单位？
3. 对于$d = -5$，列出$6$、$9$、$14$和$21$的因式分解。其中哪些有多种因式分解？
:::

## 谈谈它

- 消去律在$\mathbb{Z}$中太自然了，人们很容易忘记它是一个定理。和朋友讨论：你在学校代数中哪里用过消去律？下面这些步骤中，哪些在模$6$下不成立？
- 证明有限整环是域时，并没有给出求逆元的方法。谈谈在$a^{-1}$中实际怎么求逆元：在$\mathbb{Z}/p$中怎么求，在$\mathbb{F}_9$中又怎么求？
- 向朋友解释：有理数、有理函数以及$\mathbb{Q}(i)$都是一同一种构造的三种情形，而这种构造对$\mathbb{Z}/6$不成立。
- 一个小项目：对每个$d$从$-10$到$-1$，找出范数不超过$30$的$\mathbb{Z}[\sqrt d]$的元素，并寻找具有两种不同因式分解的数。
