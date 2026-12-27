---
title: 理想之间的对应关系
---

商环$R/I$的理想来自$R$中包含$I$的理想。本节的证明重复了A3中关于群的证明，只多了一行关于乘积的内容。

## 理想的像与原像

::: proposition prop:rquo-image-preimage (像与原像)
设$\varphi : R \to S$是一个环同态。

1. 如果$J$是$S$的理想，那么$\varphi^{-1}(J)$是$R$的理想，并且包含$\ker\varphi$。
2. 如果$\varphi$是满射且$I$是$R$的理想，则$\varphi(I)$是$S$的理想。
:::

::: proof
1. 子群的原像还是子群。如果$a \in \varphi^{-1}(J)$且$r \in R$，那么$\varphi(ra) = \varphi(r)\varphi(a) \in J$，因为$J$吸收乘积，同样地$\varphi(ar) \in J$。所以$\varphi^{-1}(J)$是理想。它包含$\ker\varphi = \varphi^{-1}(\{0\})$，因为$0 \in J$。
2. 子群的像还是子群。设$s \in S$且$b \in \varphi(I)$，其中$b = \varphi(a)$，$a \in I$。由于$\varphi$是满射，存在$r$使$s = \varphi(r)$，并且$sb = \varphi(ra) \in \varphi(I)$。同样地$bs \in \varphi(I)$。
:::

::: lean prop:rquo-image-preimage
:::

第二部分需要$\varphi$是满射。包含映射$\mathbb{Z} \to \mathbb{Q}$把理想$2\mathbb{Z}$映到$2\mathbb{Z}$，而它并不是$\mathbb{Q}$的理想，因为它不包含$\tfrac12 \cdot 2 = 1$。

## 对应定理

::: theorem thm:rquo-correspondence (环的对应定理)
设$I$是$R$的理想，设$\pi : R \to R/I$为商映射。对应$J \mapsto J/I = \pi(J)$是从$R$中包含$I \subseteq J$的理想$J$到$R/I$的理想的双射。其逆映射为$K \mapsto \pi^{-1}(K)$，两个映射都保持包含关系：$J_1 \subseteq J_2$当且仅当$J_1/I \subseteq J_2/I$。
:::

::: proof
由@thm:hom-correspondence可知，$J \mapsto \pi(J)$是将包含$I$的$(R, +)$的子群映射到$(R/I, +)$的子群的双射，其逆映射为$K \mapsto \pi^{-1}(K)$，且两个映射均保持包含关系。由@prop:rquo-image-preimage知，$\pi$将理想映射到理想，因为它为满射，而$\pi^{-1}$也将理想映射到理想。因此，该双射限制为理想之间的双射。
:::

::: lean thm:rquo-correspondence
:::

::: example ex:rquo-z12 ($\mathbb{Z}/12$的理想)
由@thm:rng-ideals-of-z可知，$\mathbb{Z}$的理想是集合$d\mathbb{Z}$，满足$d \geq 0$。理想$d\mathbb{Z}$包含$12\mathbb{Z}$当且仅当$d$整除12。因此，$\mathbb{Z}/12$共有六个理想，对应每一个$d = 1, 2, 3, 4, 6, 12$。对应$d$的理想是倍数集合$(\bar d)$，其中包含$\bar d$的所有倍数，共有$12/d$个元素。例如，$(\bar 8) = \{\bar 0, \bar 4, \bar 8\} = (\bar 4)$，因为$\gcd(8, 12) = 4$。@fig:rquo-correspondence绘制了两个理想格的图示。
:::

::: figure fig:rquo-correspondence {fig=a4-rquo-correspondence width=0.95}
左图：包含$12\mathbb{Z}$的$\mathbb{Z}$的理想$d\mathbb{Z}$，每个理想用一条线连到包含它的理想。右图：$\mathbb{Z}/12$的理想$(\bar d)$，每个标出它含多少个元素。两幅图形状相同。
:::

## 商的商

::: proposition prop:rquo-third-isomorphism (环的第三同构定理)
设$I \subseteq J$是$R$的理想。则$J/I$是$R/I$的理想，并且
$$ (R/I)/(J/I) \cong R/J, \qquad (a + I) + J/I \mapsto a + J . $$
:::

::: lean prop:rquo-third-isomorphism
:::

证明是@exr:rquo-third-proof。对商映射$R \to R/J$应用@prop:rquo-universal，再用@thm:rquo-first-isomorphism。例如，$(\mathbb{Z}/12)/(\bar 4) \cong \mathbb{Z}/4$：先模12再模4，就等于模4。

该定理让我们可以分两步取商，且顺序可任意。以下是一个@sec:rquo-adjoin使用的例子。

::: example ex:rquo-two-steps (模 3 的高斯整数，再次)
令$J = (3, x^2 + 1)$代入$\mathbb{Z}[x]$。我们以两种顺序取商$\mathbb{Z}[x]/J$。

先消去$x^2 + 1$。由@ex:rquo-integer-adjoin，有$\mathbb{Z}[x]/(x^2 + 1) \cong \mathbb{Z}[i]$，其中$x \mapsto i$。在这个映射下，$J$映到由$3$和$i^2 + 1 = 0$生成的理想，也就是理想$(3)$。所以由@prop:rquo-third-isomorphism得$\mathbb{Z}[x]/J \cong \mathbb{Z}[i]/(3)$。

现在先消去$3$。将系数对3取模，将$\mathbb{Z}[x]$映射到$\mathbb{F}_3[x]$，其核是$(3)$，即所有系数都是3的倍数的多项式。在此映射下，$J$被映射到$\mathbb{F}_3[x]$中的理想$(x^2 + 1)$。因此，$\mathbb{Z}[x]/J \cong \mathbb{F}_3[x]/(x^2 + 1)$。

合起来，$\mathbb{Z}[i]/(3) \cong \mathbb{F}_3[x]/(x^2 + 1)$。@fig:rquo-gaussian-classes的九个类就是满足$a$、$b$在$\mathbb{F}_3$中且$\alpha^2 = -1$的九个类$a + b\alpha$。
:::

## 子环与理想

::: proposition prop:rquo-second-isomorphism (环的第二同构定理)
设$S$是$R$的子环，$I$是$R$的理想。则$S + I = \{s + a : s \in S, a \in I\}$是$R$的子环，集合$S \cap I$是$S$的理想，并且
$$ S/(S \cap I) \cong (S + I)/I, \qquad s + S \cap I \mapsto s + I . $$
:::

::: proof
集合$S + I$包含1，并且对差封闭。它对乘积封闭，因为
$$ (s + a)(s' + a') = ss' + (sa' + as' + aa') $$
用$ss' \in S$和$I$中的括号。设$\psi : S \to R/I$为$\psi(s) = s + I$，即限制在$S$上的商映射。它是环同态，其核为$S \cap I$，因此是$S$的一个理想。它的像为类集$s + I$，每个类$(s + a) + I$满足$a \in I$都是其中一类。所以像为$(S + I)/I$，而@thm:rquo-first-isomorphism给出了同构。
:::

::: lean prop:rquo-second-isomorphism
:::

::: example ex:rquo-second-z5 (再看一遍 $\mathbb{Z}[i]/(2 + i)$)
设$R = \mathbb{Z}[i]$、$S = \mathbb{Z}$和$I = (2 + i)$。每个$a + bi$等于$b(2 + i) + (a - 2b)$，所以$S + I = R$。

现在求$S \cap I$。它包含$5 = (2 + i)(2 - i)$。反过来，设$n$是$I$中的一个整数，记为$n = (2 + i)(c + di)$。取其绝对值的平方：$n^2 = 5(c^2 + d^2)$。所以5整除$n^2$，由于5是质数，它也整除$n$。因此$S \cap I = 5\mathbb{Z}$，且$\mathbb{Z}/5 \cong \mathbb{Z}[i]/(2 + i)$。在@fig:rquo-opening中，每个类在实轴上恰好对应一个模5的$\mathbb{Z}$类。
:::

::: check chk:rquo-correspondence
1. 列出 $\mathbb{Z}/18$ 的理想及其元素个数。
2. 哪一个理想$\mathbb{Z}$对应于理想$(\bar 6)$ of $\mathbb{Z}/20$？
3. 使用@prop:rquo-third-isomorphism来识别$(\mathbb{Z}/30)/(\bar 6)$。
4. 令$S = \mathbb{Z}$和$I = (3)$在$\mathbb{Z}[i]$中。求$S \cap I$和$S + I$。
:::
