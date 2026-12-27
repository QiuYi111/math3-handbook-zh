---
title: 霍普夫不变量
---

$S^3$和$S^2$的同调处在不同次数上，因此无法判断映射$S^3 \to S^2$是否零伦。霍普夫找到了一个不零伦的这样的映射，以及一个能检测它的整数。本节用杯积定义这个整数，并计算霍普夫映射$h$的该整数。

## 定义

设$n \ge 2$，设$f \colon S^{2n-1} \to S^n$是一个映射。用$f$将一个$2n$-胞腔贴到$S^n$上，并设$C_f = S^n \cup_f e^{2n}$。它是一个CW复形，在$0$、$n$、$2n$这三个维数上各有一个胞腔。它的胞腔边缘映射为$0$，因为$n \ge 2$，所以当$k = 0, n, 2n$时$H^k(C_f) \cong \mathbb{Z}$，否则$H^k(C_f) = 0$。设$a$生成$H^n(C_f)$，$b$生成$H^{2n}(C_f)$。

::: definition def:cup-hopf-invariant (霍普夫不变量) {lean="none: the definition uses singular cohomology, which Mathlib does not have"}
$f$的**霍普夫不变量**是这样的整数$H(f)$，它满足
$$ a \smile a = H(f) \, b . $$ {#eq:cup-hopf}
:::

$b$变号时$H(f)$变为$- H(f)$，所以$H(f)$只定义到差一个符号。若$f$和$f'$同伦，则$C_f$和$C_{f'}$由在$S^n$上为恒等映射的映射同伦等价[@hatcher2002，命题0.18]，所以$| H(f) | = | H(f') |$。

::: proposition prop:cup-hopf-basic (基本性质) {lean="none: the statement uses singular cohomology, which Mathlib does not have"}
设$n \ge 2$，$f \colon S^{2n-1} \to S^n$。

1. 如果$n$是奇数，则$H(f) = 0$。
2. 如果$f$零伦，则$H(f) = 0$。
:::

::: proof
1. 由@thm:cup-commutative可知，$a \smile a = (-1)^{n^2} a \smile a = - a \smile a$。因此$2 H(f) b = 0$成立，且$H^{2n}(C_f) \cong \mathbb{Z}$中没有阶为$2$的元素。
2. 由@prop:htpy-nullhomotopic-extends，$f$可延拓为映射$F \colon D^{2n} \to S^n$。在$S^n$上取恒等映射、在胞腔上取$F$，得到映射$r \colon C_f \to S^n$，它由@lem:cw-topology是连续的，并且对包含映射$i \colon S^n \to C_f$有$r i = 1$。由对$(C_f, S^n)$的长正合列，$i^*$在次数$n$上是同构，因此对$H^n(S^n)$的生成元$u$有$a = \pm r^* u$。于是$a \smile a = r^*(u \smile u) = 0$，因为$H^{2n}(S^n) = 0$。
:::

所以满足$H(f) \ne 0$的映射不零伦。对奇数$n$，这个不变量给不出信息。

## 霍普夫映射

设$S^3 = \{ (z_1, z_2) \in \mathbb{C}^2 : |z_1|^2 + |z_2|^2 = 1 \}$，并把$\mathbb{C}P^1$等同于$S^2$（@prop:cw-projective）。霍普夫映射为
$$ h \colon S^3 \to \mathbb{C}P^1 , \qquad h(z_1, z_2) = [z_1 : z_2] . $$ {#eq:cup-hopf-map}
$h$在一点上的纤维是圆圈$\{ (\lambda z_1, \lambda z_2) : |\lambda| = 1 \}$。任意两个纤维在$S^3$中都是相互缠绕的圆圈，如@fig:cup-hopf-linking所示，通过立体投影到$\mathbb{R}^3$后可得。

::: figure fig:cup-hopf-linking {fig=g5-cup-hopf-linking width=0.85}
$h \colon S^3 \to S^2$的纤维，从$S^3$上一点作球极投影画在$\mathbb{R}^3$中。每个纤维都是圆，其中穿过无穷远点的那个是竖直轴，任意两个纤维套连一次。
:::

::: theorem thm:cup-hopf-map (霍普夫映射) {lean="none: the statement uses singular cohomology, which Mathlib does not have"}
空间$C_h$是$\mathbb{C}P^2$，且$H(h) = \pm 1$。所以$h$不零伦。
:::

::: proof
由@prop:cw-projective的第2部分，$\mathbb{C}P^2$是在$\mathbb{C}P^1$上用商映射$S^3 \to \mathbb{C}P^1$粘上一个$4$-胞腔得到的，该商映射就是$h$。它的特征映射把$w \in D^4 \subseteq \mathbb{C}^2$送到$[w_1 : w_2 : \sqrt{1 - |w|^2}]$。所以$C_h = \mathbb{C}P^2$。由@thm:cup-projective，对$H^2$的生成元$\alpha$，$\alpha \smile \alpha$生成$H^4(\mathbb{C}P^2)$。所以$H(h) = \pm 1$，由@prop:cup-hopf-basic，$h$不零伦。
:::

每个映射$S^3 \to S^2$在所有群$\tilde{H}_k$上都诱导出$0$，所以同调检测不到$h$。霍普夫本人的不变量是两个点的原像的环绕数，对$h$来说它是$1$（@exr:cup-hopf1931）。

## 亚当斯定理

相同的构造使用四元数可得到一个映射$S^7 \to S^4$，其空间$C_f$是四元数射影平面；八元数则给出一个映射$S^{15} \to S^8$。两者均有霍普夫不变量$\pm 1$。对每个偶数$n$，都存在一个霍普夫不变量为$2$的映射[@hatcher2002，第4.B节]。该不变量$1$极为罕见：阿德姆斯证明，若$f \colon S^{2n-1} \to S^n$具有$H(f) = \pm 1$，则$n = 2$或$4$或$8$[@adams1960]。其证明使用了比杯积更精细的上同调运算。一个双线性且无零因子的乘积$\mathbb{R}^m \times \mathbb{R}^m \to \mathbb{R}^m$，在$m \ge 2$时，可通过霍普夫的构造给出一个霍普夫不变量为$\pm 1$的映射$S^{2m-1} \to S^m$。因此，阿德姆斯定理说明，这样的乘积仅存在于$m = 1, 2, 4, 8$情形，而对于$\mathbb{R}$、$\mathbb{C}$、$\mathbb{H}$和$\mathbb{O}$则不存在。

::: check chk:cup-hopf
1. 为什么@def:cup-hopf-invariant需要$n \ge 2$？对映射$f \colon S^1 \to S^1$，描述次数为$d$时的$C_f$。
2. 证明经过$(1, 0)$的$h$的纤维是圆$\{ (\lambda, 0) : |\lambda| = 1 \}$，并求经过$(0, 1)$的纤维。
3. 使用@prop:cup-hopf-basic证明每一个映射$S^5 \to S^3$的霍普夫不变量为$0$。
:::
