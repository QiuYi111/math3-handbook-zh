---
title: 特征
---

A2把域的特征定义为满足$m \cdot 1 = 0$的最小正整数$m$，若不存在这样的$m$，则取$0$（@def:fld-characteristic）。A2证明了该数要么是$0$，要么是素数（@prop:fld-char-prime）。同样的定义适用于每个环。本节通过从$\mathbb{Z}$出发的同态来考察它，并说明整环在这方面与域类似。

## 从 Z 出发的同态

设$R$为一个环。由@prop:rng-from-z可知，恰有一个环同态$\chi : \mathbb{Z} \to R$，它把$m$映为$m \cdot 1$。它的核是$\mathbb{Z}$的一个理想，因此由@thm:rng-ideals-of-z可知，它对恰一个整数$n \geq 0$等于$n\mathbb{Z}$。当$n > 0$时，$n$是满足$n \cdot 1 = 0$的最小正整数。当$n = 0$时，$1$的任意正倍数都不等于$0$。所以$n$是$R$的特征，我们记作$n = \operatorname{char} R$：
$$ \ker(\chi : \mathbb{Z} \to R) = (\operatorname{char} R) . $$
根据第一个同构定理（@thm:rquo-first-isomorphism），$\chi$的像是一个同构于$\mathbb{Z}/n$的$R$的子环。对于$n = 0$而言，这相当于$\mathbb{Z}$的一个副本。每一个$R$的子环都包含$1$，因而也包含所有倍数$m \cdot 1$。所以$\chi$的像是$R$的最小子环。

若$\operatorname{char} R = n$，则$n \cdot a = 0$对$R$中的每一个$a$成立，因为$n \cdot a = (n \cdot 1)a = 0 \cdot a = 0$。

::: example ex:idom-characteristics (特征)
1. $\operatorname{char} \mathbb{Z}/n = n$对于$n \geq 2$，且$\mathbb{Z}$的像为整个环。
2. $\operatorname{char} \mathbb{Z} = \operatorname{char} \mathbb{Q} = \operatorname{char} \mathbb{R} = \operatorname{char} \mathbb{C} = 0$，和 $\operatorname{char} \mathbb{Z}[\sqrt d] = 0$。
3. $\operatorname{char} \mathbb{F}_p[x] = p$，尽管 $\mathbb{F}_p[x]$是无限的。$\mathbb{Z}$的像是一组常数多项式。
4. $\operatorname{char} \mathbb{F}_9 = 3$，因为$3 \cdot 1 = 0$在$\mathbb{F}_3$中，且$\mathbb{F}_9 = \mathbb{F}_3[x]/(x^2 + 1)$包含$\mathbb{F}_3$。
5. 零环的特征是$1$。
6. $\operatorname{char} M_n(\mathbb{Z}/6) = 6$，和 $\operatorname{char}(\mathbb{Z} \times \mathbb{Z}/2) = 0$。
:::

@fig:idom-characteristic展示了三个环中$1$的倍数。在$\mathbb{Z}/6$中，它们经过六步回到$0$；在$\mathbb{F}_7$中，经过七步回到原处；在$\mathbb{Q}$中，它们永不回到原处。

::: figure fig:idom-characteristic {fig=a4-idom-characteristic width=0.9}
倍数$m \cdot 1$，其中$m = 0, 1, 2, \dots$，每个箭头前进一步，即$+1$。左图：在$\mathbb{Z}/6$中，它们经过六步回到原处。两个空心点是$2 \cdot 1$和$3 \cdot 1$，其乘积为$6 \cdot 1 = 0$。中图：在$\mathbb{F}_7$中，它们经过七步回到原处。右图：在$\mathbb{Q}$中，它们永不回到原处。
:::

## 整环的特征

@fig:idom-characteristic的左图说明了为什么$6$不能是整环的特征。元素$2 \cdot 1$和$3 \cdot 1$都不是零，但它们的乘积是$6 \cdot 1 = 0$。

::: theorem thm:idom-characteristic (整环的特征)
整环的特征是$0$或素数。
:::

::: proof
设$R$为一个整环，且$n = \operatorname{char} R > 0$。则$n \neq 1$，因为在$R$中$1 \neq 0$。设$n = ab$，其中$1 \leq a, b \leq n$为整数。则$(a \cdot 1)(b \cdot 1) = (ab) \cdot 1 = 0$，所以$a \cdot 1 = 0$或$b \cdot 1 = 0$。由$n$的选取可知，这给出$a = n$或$b = n$。所以$n$除了$1$和$n$外没有其他因数，因此$n$是素数。
:::

::: lean thm:idom-characteristic
:::

第二个证明用到$\chi$的像。它是整环$R$的一个子环，所以也是整环，且同构于$\mathbb{Z}/n$。由@thm:rquo-prime-maximal可知，$(n)$是$\mathbb{Z}$的素理想，所以$n = 0$或$n$是素数。A2中关于域的证明就是第一个证明。它只用逆元来说明域没有零因子。

该定理对含零因子的环不成立，正如$\mathbb{Z}/6$所示。其逆命题也不成立：$\mathbb{Z}/5 \times \mathbb{Z}/5$具有素数特征$5$，但$(1, 0)(0, 1) = (0, 0)$。

::: pitfall pit:idom-char-not-size (特征不是元素个数)
特征为$p$的整环不必是有限的，$\mathbb{F}_p[x]$就是一个例子。有限环却必有正特征：从无限环$\mathbb{Z}$到有限环的映射$\chi$不可能是单射。
:::

## 素子域

设$R$是一个特征为$p > 0$的整环。$\chi$的像位于$R$内，是$\mathbb{Z}/p = \mathbb{F}_p$的一个副本，并且是一个域。所以每个特征为$p$的整环都包含域$\mathbb{F}_p$。$R$中每个元素$a$都满足$p \cdot a = 0$，且$R$是$\mathbb{F}_p$上的向量空间，标量乘法是乘积$(m \cdot 1)a$。A2正是这样计算有限域的元素个数（@prop:fld-finite-field-size）。

::: corollary cor:idom-finite-domain-size (有限整环的大小)
有限整环$R$是特征为$p$的域，其中$p$为素数，且$\lvert R \rvert = p^k$为某个$k \geq 1$。
:::

::: proof
由@thm:idom-finite-domain-field可知，$R$是域。由@pit:idom-char-not-size可知，它的特征为正，因此由@thm:idom-characteristic可知，它是素数$p$。作为$\mathbb{F}_p$上维数为$k$的向量空间，$R$有$p^k$个元素。
:::

::: lean cor:idom-finite-domain-size
:::

所以不存在元素个数为$6$或$10$的整环。对于域$F$，A2把$F$的最小子域称为素域（@def:fld-prime-field）。在特征$p$时，它是$\mathbb{F}_p$；在特征$0$时，它是$\mathbb{Q}$。特征为$0$的整环$R$包含$\mathbb{Z}$的一个副本，但不一定包含$\mathbb{Q}$：$\mathbb{Z}$就是一个例子。@sec:idom-universal表明，这类$R$的分式域包含$\mathbb{Q}$。

::: check chk:idom-characteristic
1. 求$\mathbb{Z}/3 \times \mathbb{Z}/3$、$\mathbb{Z}/2 \times \mathbb{Z}/3$和$\mathbb{Z}[i]/(3)$的特征。
2. 设$R$是一个特征为$10$的环。$R$是整环吗？在$R$中，$a$的$25 \cdot a$是什么？
3. 存在有$15$个元素的整环吗？有$49$个元素的呢？
:::
