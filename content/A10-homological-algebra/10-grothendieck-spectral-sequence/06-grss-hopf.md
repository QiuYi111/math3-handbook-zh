---
title: 霍普夫公式
---

## 一个呈现的两个同调群

每个群$G$都是自由群$F$的商群$F/R$。一阶同调群是$F/R[F, F]$，由@prop:grco-h1-homology可知。二阶同调群也有一个用$F$和$R$表示的公式。设$[F, R]$是由所有交换子$[x, r]$生成的子群，其中$x \in F$，$r \in R$。它是正规子群，并且包含在$R \cap [F, F]$中。

::: theorem thm:grss-hopf (霍普夫公式) {lean="none: the proof needs Hopf's formula for the second homology of a group, which Mathlib does not have"}
设$G = F/R$，其中$F$是自由群，$R$是正规子群。则
$$ H_2(G, \mathbb{Z}) \cong (R \cap [F, F]) / [F, R] . $$ {#eq:grss-hopf}
:::

::: proof
我们对$R \subseteq F$取平凡模$\mathbb{Z}$，使用五项式@eq:grss-left-five：
$$ H_2(F, \mathbb{Z}) \to H_2(G, \mathbb{Z}) \to H_1(R, \mathbb{Z})_G \to H_1(F, \mathbb{Z}) \to H_1(G, \mathbb{Z}) \to 0 . $$ {#eq:grss-hopf-five}
由@thm:grco-free，群$H_2(F, \mathbb{Z})$为$0$。接下来，$H_1(R, \mathbb{Z}) = R/[R, R]$，而$G$通过共轭作用，如@prop:grss-action-rows所示。取余不变量时，我们除以所有$xrx^{-1}r^{-1}$，得到$H_1(R, \mathbb{Z})_G = R/[F, R]$。到$H_1(F, \mathbb{Z}) = F/[F, F]$的映射是边态射，由$R \subseteq F$诱导。它的核是$(R \cap [F, F])/[F, R]$，由正合性，这等于$H_2(G, \mathbb{Z})$。
:::

@eq:grss-hopf就是**霍普夫公式**[@hopf1942a]。图@fig:grss-hopf画出了这些子群。该公式说明，$H_2(G, \mathbb{Z})$衡量的是$G$中由交换子乘积构成的关系，除去每个群都有的那些关系：交换子$[x, r]$与关系$r$的乘积总是一个关系。右边看起来依赖于$F$和$R$，但左边表明它并不依赖它们。当$G$为有限群时，这个群就是$G$的*舒尔乘子*。

::: figure fig:grss-hopf {fig=a10-grss-hopf width=0.95}
霍普夫公式中的子群。一条线把一个群与它上方的一个更大的群连接起来。彩色的线表示商群$H_2(G, \mathbb{Z})$，$R[F, F]$上方的线表示$H_1(G, \mathbb{Z})$。
:::

## 两个可交换的元素

::: example ex:grss-hopf-product (两个循环群)
设$G = C_m \times C_n$，设$F$由$x$和$y$自由生成，并设$R$是由$x^m$、$y^n$和$z = [x, y]$生成的正规子群。令$d = \gcd(m, n)$。我们证明$H_2(G, \mathbb{Z}) \cong \mathbb{Z}/d$。

*至多为$d$。* 设$E = F/[F, R]$。$R$在$E$中的像是中心元。因此它由$x^m$、$y^n$和$z$的像生成。$E$关于中心子群$\langle z \rangle$的商群由$x$和$y$生成，且它们在该商群中可交换。所以$[E, E] = \langle z \rangle$，且$(R \cap [F, F])/[F, R] = \langle z \rangle$是循环群。由于$z$在$E$中是中心元，我们有$[x^k, y] = z^k$。但$x^m$是中心元，所以$z^m = [x^m, y] = 1$。同理$z^n = [x, y^n] = 1$。因此$z$的阶整除$d$。

*至少为$d$。* 设$U$是$\mathbb{Z}/d$上对角线上全为$1$的上三角$3 \times 3$矩阵群。设$e_{ij}$是在$(i, j)$处只有一个$1$的矩阵。把$x$送到$X = 1 + e_{12}$，把$y$送到$Y = 1 + e_{23}$。则$X^m = 1 + me_{12} = 1$和$Y^n = 1$，而$[X, Y] = 1 + e_{13}$是阶为$d$的中心元。所以$R$映到$U$的中心，$[F, R]$映到$1$。我们得到一个同态$E \to U$，它把$z$映到阶为$d$的元素。
:::

所以，如果$\gcd(m, n) > 1$，阶分别为$m$和$n$的两个可交换元素可以提升到一个中心扩张中，在那里它们不再可交换，而它们的交换子可以具有整除$\gcd(m, n)$的任意阶。这正是$H_2$中的一个类所记录的内容。第五章的 Künneth 定理给出的组合同样是$\mathbb{Z}/m \otimes \mathbb{Z}/n$。

::: check chk:grss-hopf
1. 在@eq:grss-hopf中取$F = G$和$R = 1$，其中$G$是自由群。这说明了什么？
2. 设$G$由一个含一个关系$r$的呈现给出，并假设$r \notin [F, F]$。证明$H_2(G, \mathbb{Z}) = 0$。利用$F/[F, F]$是无挠群这一事实。
3. 求 $H_2(C_4 \times C_6, \mathbb{Z})$ 和 $H_2(\mathbb{Z}^2, \mathbb{Z})$。
:::
