---
title: 扩张与次数
---

在@sec:fext-examples的每个域中，一个较小的域包含在一个较大的域内，而较大的域是较小域上的向量空间。本节为这对域以及它的两端之间的域命名。

## 域扩张

::: definition def:fext-extension (域扩张)
一个域 $L$ 的**子域**是包含 $0$ 和 $1$ 的一个子集 $K$，并且在加法、负元、乘法以及非零元素的乘法逆元运算下封闭。一个**域扩张** $L/K$ 是一个域 $L$ 与一个子域 $K$ 的组合。我们把 $L/K$ 读作“$L$ 在 $K$ 上”，并称 $L$ 为 $K$ 的一个扩张。
:::

::: lean def:fext-extension
:::

斜线不是商。一个子域是具有$L$运算的域，且每一个$L$的子域都包含其素域$L$，即$\mathbb{Q}$或$\mathbb{F}_p$的一个副本（A2，@sec:fld-fields）。因此，每一个域都是其素域的扩张。

::: example ex:fext-extension-examples (扩张的例子)
1. $\mathbb{C}/\mathbb{R}$，$\mathbb{R}/\mathbb{Q}$和$\mathbb{C}/\mathbb{Q}$。
2. $\mathbb{Q}(\sqrt 2)/\mathbb{Q}$、$\mathbb{Q}(\sqrt 2, \sqrt 3)/\mathbb{Q}(\sqrt 2)$和$\mathbb{Q}(\sqrt[3]{2})/\mathbb{Q}$是@sec:fext-examples中的例子。
3. $\mathbb{F}_4/\mathbb{F}_2$，其中$\mathbb{F}_2$是$\mathbb{F}_4$的子域$\{0, 1\}$。
4. 有理函数域$K(x)$，包含$f/g$与$f, g \in K[x]$及$g \neq 0$，即$K[x]$(A4, @def:idom-field-of-fractions)的分式域，是$K$的扩张，其中常数函数嵌入于其内部。
5. 不是扩张：$\mathbb{Z} \subset \mathbb{Q}$，因为$\mathbb{Z}$不是域。
:::

有时较小的域不是较大域的子集，而是被映到较大域中。在$\mathbb{F}_2[x]/(x^2 + x + 1)$中，$\mathbb{F}_2$的元素是常量的等价类，而不是常量本身。下面的命题表明，把$K$与它的像等同起来不会损失任何信息。

::: proposition prop:fext-hom-injective (域的同态是单射)
设$K$和$L$为域。每一个环同态$\sigma \colon K \to L$都是单射，其像$\sigma(K)$是$L$的一个子域，且与$K$同构。
:::

::: proof
$\sigma$的核是$K$的理想。域只有理想$(0)$和$K$（A4，@sec:rng-ideals）。核不是$K$，因为$\sigma(1) = 1 \neq 0$。所以核是$(0)$，且$\sigma$是单射。像对加法、乘法和负元封闭。它也对逆元封闭，因为$\sigma(a)\sigma(a^{-1}) = \sigma(1) = 1$。
:::

::: lean prop:fext-hom-injective
:::

所以同态$K \to L$使$L$成为$K$的一个副本的扩张，我们把它看作$K$的扩张。A4的构造@thm:rquo-adjoin-root是主要例子：对不可约的$f \in K[x]$，域$K[x]/(f)$是$K$的扩张，在其中$f$有一个根。

## 次数

扩张$L/K$使$L$成为$K$上的向量空间：把$L$的元素相加，并把它们与$K$的元素相乘。A2把扩张的次数定义为维数$[L : K] = \dim_K L$（A2，@def:fld-extension-degree）。

::: definition def:fext-finite (有限扩张)
当$[L : K]$有限时，扩张$L/K$是**有限扩张**。否则我们写作$[L : K] = \infty$，该扩张是无限扩张。
:::

::: lean def:fext-finite
:::

“有限”指的是维度，而不是元素个数：$\mathbb{Q}(\sqrt 2)/\mathbb{Q}$是无限域的有限扩张。

::: example ex:fext-degrees (次数)
1. $[\mathbb{C} : \mathbb{R}] = 2$，基为$1$、$i$。
2. $[\mathbb{Q}(\sqrt 2) : \mathbb{Q}] = 2$、$[\mathbb{Q}(\sqrt 2, \sqrt 3) : \mathbb{Q}] = 4$和$[\mathbb{Q}(\sqrt[3]{2}) : \mathbb{Q}] = 3$，基见@sec:fext-examples。
3. $[\mathbb{F}_4 : \mathbb{F}_2] = 2$，基为$1$、$\alpha$。
4. $[\mathbb{R} : \mathbb{Q}] = \infty$。A2证明了更多：兰兰证明，$\mathbb{R}$在$\mathbb{Q}$上的每个基都是不可数的（A2，@prop:fld-r-over-q）。
5. $[K(x) : K] = \infty$，因为幂$1, x, x^2, \dots$在$K$上线性无关。
:::

::: proposition prop:fext-degree-one (次数为1)
$[L : K] = 1$当且仅当$L = K$。
:::

::: proof
若$L = K$，则$\{1\}$是基。若$[L : K] = 1$，则$\{1\}$是基，因为$1 \neq 0$且维数为1。所以$L$的每个元素都是一个$c \cdot 1 = c$，其中$c \in K$。
:::

::: lean prop:fext-degree-one
:::

A2用次数来数元素的个数：特征为$p$的有限域$F$有$p^n$个元素，其中$n = [F : \mathbb{F}_p]$（A2，@prop:fld-finite-field-size）。第5章说明，对每个素数$p$和每个$n \geq 1$，都存在一个有$p^n$个元素的域。

## 中间域

::: definition def:fext-intermediate (中间域)
设$L/K$为一个扩张。$L/K$的**中间域**是$E$，它是$L$的一个子域，且满足$K \subseteq E \subseteq L$。按包含关系排列的中间域构成$L/K$的**中间域格**。
:::

::: lean def:fext-intermediate
:::

两个端点$K$和$L$是中间域。任意一组中间域的交集仍是中间域，因为@def:fext-intermediate的每个条件在各个域中都成立。所以两个中间域$E$和$F$有一个位于二者之下的最大中间域$E \cap F$。它们还有一个位于二者之上的最小中间域，即包含$E$和$F$的所有子域的交集。@sec:fext-tower称之为复合域$EF$。这两种运算使中间域的集合成为一个格，含义与A3中关于子群的格相同（A3，@sec:cos-lattice）。

::: example ex:fext-sqrt23-lattice (五个中间域)
扩张$\mathbb{Q}(\sqrt 2, \sqrt 3)/\mathbb{Q}$至少有五个中间域：$\mathbb{Q}$、$\mathbb{Q}(\sqrt 2)$、$\mathbb{Q}(\sqrt 3)$、$\mathbb{Q}(\sqrt 6)$和$\mathbb{Q}(\sqrt 2, \sqrt 3)$（@fig:fext-sqrt2-sqrt3-lattice）。中间三个彼此不同。例如，$\sqrt 3 \notin \mathbb{Q}(\sqrt 2)$由A2得出，@ex:fld-tower-sqrt2-sqrt3，且$\sqrt 6 \notin \mathbb{Q}(\sqrt 2)$，否则$\sqrt 3 = \sqrt 6/\sqrt 2$就会在它里面。@exr:fext-sqrt6-sqrt3证明了第三对。其中每一个在$\mathbb{Q}$上的次数都是2，而@sec:fext-tower表明，除两个端点外的每个中间域次数都是2。第6章证明没有其他中间域。
:::

::: figure fig:fext-sqrt2-sqrt3-lattice {fig=a5-fext-sqrt2-sqrt3-lattice width=0.6}
$\mathbb{Q}(\sqrt 2, \sqrt 3)/\mathbb{Q}$的五个中间域构成菱形，较大的域在上方。每条边表示次数为2的包含关系，次数写在边上。中间一行的三个域交于$\mathbb{Q}$，其中任意两个都能生成整个域。
:::

并非每个中间域的格都这么小。扩张$\mathbb{R}/\mathbb{Q}$有不可数多个中间域，例如对@sec:fext-algebraic中的超越数$t$，域$\mathbb{Q}(t)$就是这样的中间域。第4章证明，在特征为0的有限扩张中，中间域只有有限多个。伽罗瓦理论计算了许多有限扩张的格，把它看作一个子群格的镜像。

::: pitfall pit:fext-quotient-slash (斜线不是商)
记号$L/K$看起来像A3的商$G/H$或A4的商$R/I$，但它只是这一对的名称。域除了$(0)$和它本身以外没有别的理想，所以“$L$除以$K$”没有意义。次数$[L : K]$是一个维数，不是商中元素的个数。
:::

::: check chk:fext-extensions
1. $\mathbb{Q}(i)$是$\mathbb{R}$的子域吗？是$\mathbb{C}$的子域吗？
2. $[\mathbb{C} : \mathbb{C}]$是什么？$[\mathbb{Q}(\sqrt 2) : \mathbb{Q}(\sqrt 2)]$是什么？
3. 举出一个次数为2的域扩张，使两个域都是有限域。
4. 为什么是$\mathbb{Q}(\sqrt 2) \cap \mathbb{Q}(\sqrt 3) = \mathbb{Q}$？
:::
