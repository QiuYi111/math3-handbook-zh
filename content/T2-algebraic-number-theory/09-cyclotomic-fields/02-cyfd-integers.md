---
title: 分圆域的整数环
---

库默尔在$\mathbb{Z}[\zeta_n]$中计算，因为它的元素容易写出。先验地看，$\mathbb{Q}(\zeta_n)$的整数环可能更大。对于二次域，当$d \equiv 1 \pmod 4$时，环$\mathbb{Z}[\sqrt d]$太小；第2章还见过一个没有幂基的三次域。对素数$n = p$，我们在@ex:nrmd-cyclotomic中证明了等式成立。现在我们对所有$n$证明它，正如第1、2、4章所承诺的那样。

## 有哪些域

域$\mathbb{Q}(\zeta_n)$在$\mathbb{Q}$（A5，@thm:cycl-irreducible）上的次数是$\varphi(n)$。当$n = 1$和$n = 2$时，它是$\mathbb{Q}$。若$n = 2s$，其中$s$为奇数，则$-\zeta_s$的阶为$2s$，所以$\mathbb{Q}(\zeta_{2s}) = \mathbb{Q}(\zeta_s)$，从而也有$\mathbb{Z}[\zeta_{2s}] = \mathbb{Z}[\zeta_s]$。因此，可以略去满足$n \equiv 2 \pmod 4$的数。其余的$n$给出不同的域，因为由@ex:nfld-cyclotomic-w知：$\mathbb{Q}(\zeta_n)$中单位根的个数，当$n$为偶数时为$n$，当$n$为奇数时为$2n$。

## 素数幂

设$q = p^k$为素数的幂，且$q > 2$，并设$m = \varphi(q) = p^{k-1}(p - 1)$。$\zeta_q$的最小多项式是
$$ \Phi_q(x) = \Phi_p\bigl(x^{q/p}\bigr) = 1 + x^{q/p} + x^{2q/p} + \dots + x^{(p-1)q/p} . $$

::: lemma lem:cyfd-lambda ($p$上的素数理想)
设$\lambda = 1 - \zeta_q$。则$\operatorname{N}(\lambda) = p$，且在$\mathbb{Q}(\zeta_q)$的整数环中$(p) = (\lambda)^m$。因此$p$完全分歧，且$(\lambda)$是$p$上唯一的素理想。其剩余域为$\mathbb{F}_p$。
:::

::: proof
$\lambda$的范数是其共轭$1 - \zeta_q^a$与$1 \leq a < q$且$p \nmid a$的乘积。这个乘积等于$\Phi_q(1) = p$。对于这样的$a$，选取$b \geq 1$满足$ab \equiv 1 \pmod q$。于是
$$ \frac{1 - \zeta_q^a}{1 - \zeta_q} = 1 + \zeta_q + \dots + \zeta_q^{a-1} , \qquad \frac{1 - \zeta_q}{1 - \zeta_q^a} = \frac{1 - \zeta_q^{ab}}{1 - \zeta_q^a} = 1 + \zeta_q^a + \dots + \zeta_q^{a(b-1)} . $$ {#eq:cyfd-ratio}
所以商及其逆都是整数，且商是单位。因此$p$是$\lambda^m$乘以一个单位，且$(p) = (\lambda)^m$。次数是$m$，所以$\sum e_i f_i = m$（@thm:ramk-fundamental）只允许一个素理想满足$e = m$且$f = 1$。
:::

::: lean lem:cyfd-lambda
:::

::: proposition prop:cyfd-prime-power (素数幂的整数环)
$\mathbb{Q}(\zeta_q)$的整数环是$\mathbb{Z}[\zeta_q]$，判别式是$\pm$的$p$次幂。
:::

::: proof
首先我们考察$1, \zeta_q, \dots, \zeta_q^{m-1}$的判别式$D$。由@prop:nrmd-power-basis可知，它等于$\pm\operatorname{N}(\Phi_q'(\zeta_q))$。我们对$x^q - 1 = \Phi_q(x)h(x)$求导，其中$h(x) = x^{q/p} - 1$，并代入$x = \zeta_q$。这得到$q\zeta_q^{q-1} = \Phi_q'(\zeta_q)h(\zeta_q)$。三个因子都是整数，因此$\operatorname{N}(\Phi_q'(\zeta_q))$整除$\operatorname{N}(q) = q^m$。所以$D$是$\pm$的$p$次幂。由@thm:nrmd-index可知，$\mathbb{Z}[\zeta_q]$在整数环中的指数的平方整除$D$，因此该指数是$p$的幂。

现在我们证明$p$不整除指数。环$\mathbb{Z}[\zeta_q]$也是$\mathbb{Z}[\zeta_q - 1]$，$\zeta_q - 1$的最小多项式是$g(x) = \Phi_q(x + 1)$。模$p$有$\Phi_q(x) \cdot (x - 1)^{q/p} = (x - 1)^q$，因此$\Phi_q(x) \equiv (x - 1)^m$且$g(x) \equiv x^m$。常数项是$g(0) = \Phi_q(1) = p$。所以$g$是关于$p$的艾森斯坦多项式，由@lem:nrmd-eisenstein可知$p$不整除指数。指数是$1$。
:::

::: lean prop:cyfd-prime-power
:::

## 一般情形

从素数幂推广到所有$n$的过程，使用了两个判别式互素的域的复合。

::: theorem thm:cyfd-integers (分圆域的整数环)
对于每一个$n \geq 1$，$\mathbb{Q}(\zeta_n)$的整数环是$\mathbb{Z}[\zeta_n]$，而$1, \zeta_n, \dots, \zeta_n^{\varphi(n)-1}$构成一个整数基。只有整除$n$的素数才能整除判别式。
:::

::: proof
我们对整除$n$的素数个数进行归纳。当$n = 1$和$n = 2$时，该环是$\mathbb{Z}$。对于素数幂$n > 2$，该命题为@prop:cyfd-prime-power。现在设$n = qs$，其中$q = p^k > 1$是素数幂，$p \nmid s$且$s > 1$。设$K = \mathbb{Q}(\zeta_q)$和$L = \mathbb{Q}(\zeta_s)$。

由A5，@prop:cycl-compositum复合域$KL$为$\mathbb{Q}(\zeta_n)$。其次数为$\varphi(n) = \varphi(q)\varphi(s)$，是各次数的乘积。$K$的判别式等于$\pm$乘以$p$或$1$的幂，且由归纳法可知，$L$的判别式只有$s$的素因子。因此两个判别式互素。由@thm:nrmd-composite知，乘积$\zeta_q^i\zeta_s^j$构成$\mathbb{Q}(\zeta_n)$的一个整数基，其判别式为$d_K^{\varphi(s)}d_L^{\varphi(q)}$。该判别式的素因子整除$n$。每个乘积$\zeta_q^i\zeta_s^j$均为$\zeta_n$的幂，因此整数环包含于$\mathbb{Z}[\zeta_n]$。另一包含关系显然成立，因为$\zeta_n$是整数。幂$\zeta_n^i$（其中$i < \varphi(n)$）生成群$\mathbb{Z}[\zeta_n]$，因为$\Phi_n$是首一多项式，且它们线性无关。
:::

::: lean thm:cyfd-integers
:::

所以$\mathbb{Q}(\zeta_n)$对每一个$n$都有幂积分基。证明还给出了判别式的公式。

::: proposition prop:cyfd-discriminant (分圆域的判别式)
对于$n \geq 3$，$\mathbb{Q}(\zeta_n)$的判别式为
$$ d = (-1)^{\varphi(n)/2} \, \frac{n^{\varphi(n)}}{\prod_{p \mid n} p^{\varphi(n)/(p-1)}} , $$ {#eq:cyfd-discriminant}
其中乘积遍历整除$n$的素数。
:::

::: lean prop:cyfd-discriminant
:::

@exr:cyfd-discriminant要求证明。关于符号，注意$\mathbb{Q}(\zeta_n)$在$n \geq 3$时没有实嵌入，因此$r_2 = \varphi(n)/2$，而@prop:nrmd-sign给出了符号。对于$n = 1$和$n = 2$，判别式为$1$。

::: example ex:cyfd-discriminants (小分圆域)
| $n$ | $\varphi(n)$ | 公式 | 判别式 |
|---|---|---|---|
| $5$ | $4$ | $5^4/5$ | $125$ |
| $7$ | $6$ | $-7^6/7$ | $-16807$ |
| $8$ | $4$ | $8^4/2^4$ | $256$ |
| $9$ | $6$ | $-9^6/3^3$ | $-19683$ |
| $12$ | $4$ | $12^4/(2^4 \cdot 3^2)$ | $144$ |

对于$n = 12$，该域是$\mathbb{Q}(i)$与$\mathbb{Q}(\sqrt{-3})$的复合域。判别式为$-4$和$-3$，以及$(-4)^2(-3)^2 = 144$。对于$n = 6$，公式给出$-6^2/(2^2 \cdot 3) = -3$。这是$\mathbb{Q}(\zeta_3)$的判别式，正如所预期的那样。
:::

::: corollary cor:cyfd-ramified (分歧素数)
设$n \not\equiv 2 \pmod 4$。素数$p$在$\mathbb{Q}(\zeta_n)$中分歧，当且仅当$p$整除$n$。
:::

::: proof
若$p \nmid n$，则$p$由@thm:ramk-cyclotomic无挠。设$p \mid n$，且设$q$为整除$n$的$p$的最大幂。由假设$q > 2$，故$\varphi(q) > 1$。素数$p$在$\mathbb{Q}(\zeta_q)$中完全挠，因此由@eq:ramk-tower-ef知其在$\mathbb{Q}(\zeta_n)$中挠。
:::

::: lean cor:cyfd-ramified
:::

本章其余部分，有时使用不同于$1, \zeta, \dots, \zeta^{p-2}$的整数基更好。对于$\zeta = \zeta_p$，当$p$为奇数时，$\zeta$的$p$次幂之间唯一的关系是$1 + \zeta + \dots + \zeta^{p-1} = 0$，差一个因子。

::: lemma lem:cyfd-basis (任意$p - 1$个幂) {lean="none: the proof that any p minus 1 of the powers of a root of unity form a basis needs a determinant computation that Mathlib does not have"}
任意$p - 1$个数$1, \zeta, \dots, \zeta^{p-1}$构成$\mathbb{Q}(\zeta_p)$的一个整数基。若$\sum_{i=0}^{p-1} a_i\zeta^i$是在$\mathbb{Z}[\zeta]$中能被$p$整除的和，其中$a_i$是整数，且某个$a_i$等于$0$，则$p$整除所有$a_i$。
:::

::: proof
缺失的幂是其他幂之和的相反数。因此，所选的$p - 1$个数生成$\mathbb{Z}[\zeta]$，该群是秩为$p - 1$的自由群。所以它们构成一组基。一个元素能被$p$整除，当且仅当它在整数基中的所有坐标都能被$p$整除。我们使用去掉系数$a_i$为$0$的那个幂后的基。
:::

::: check chk:cyfd-integers
1. 求$\mathbb{Q}(\zeta_{16})$与$\mathbb{Q}(\zeta_{20})$的判别式。
2. $\frac{1 + \sqrt5}{2}$是否在$\mathbb{Z}[\zeta_5]$中？将其表示为$\zeta_5$的幂的和。
3. 在$\mathbb{Z}[\zeta_5]$中，数$1 + \zeta + \zeta^2 + \zeta^3 + \zeta^4$能被$5$整除，但它的系数不能被整除。这为何不违反@lem:cyfd-basis？
:::
