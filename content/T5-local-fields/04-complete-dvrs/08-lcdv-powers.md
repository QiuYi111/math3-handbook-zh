---
title: 幂的指数
---

T2 表明，模平方时，对奇$p$，$\mathbb{Q}_p^\times$有$4$个元素；对$p = 2$，有$8$个元素（@prop:padl-squares）。借助$K^\times$的结构，我们可以对每个$m$计算模$m$次幂的类数。设$\mu_m(K)$为所有满足$x^m = 1$的$x \in K$组成的群。我们使用归一化的绝对值$\lvert x \rvert_K = q^{-v_K(x)}$。

::: theorem thm:lcdv-power-index ($m$次幂的指数) {lean="none: the proof needs the structure of the units of a local field, which this library has not stated yet"}
设$K$为局部域，设$m \geq 1$为不被$K$的特征整除的整数。则
$$ [K^\times : K^{\times m}] = \frac{m \cdot \lvert \mu_m(K) \rvert}{\lvert m \rvert_K} , \qquad [U_K : U_K^m] = \frac{\lvert \mu_m(K) \rvert}{\lvert m \rvert_K} . $$ {#eq:lcdv-power-index}
这里$U_K^m$是单位的$m$次幂组成的群。若$K$的特征为$p$，且$p$整除$m$，则$K^{\times m}$的指数为无穷。
:::

::: proof
设$A$是加法写法的阿贝尔群。令$A[m]$为乘以$m$的核，$mA$为它的像。若$A[m]$和$A/mA$有限，令$h(A) = \lvert A/mA \rvert/\lvert A[m] \rvert$。对乘积有$h(A \times B) = h(A)h(B)$。我们需要三个值。

- $h(\mathbb{Z}) = m$，因为$\mathbb{Z}$无挠。
- 若$A$有限，则$h(A) = 1$，因为$\lvert mA \rvert = \lvert A \rvert/\lvert A[m] \rvert$。
- $h(\mathbb{Z}_p) = p^{v_p(m)}$，因为 $m\mathbb{Z}_p = p^{v_p(m)}\mathbb{Z}_p$。

**特征为0。** 由@thm:lcdv-units-zero可知，群$U_K$是有限群与$\mathbb{Z}_p^d$的乘积。因此$h(U_K) = p^{dv_p(m)}$，且$h(K^\times) = m\,h(U_K)$。由@prop:lcdv-over-qp可知$d = e_Kf$。所以
$$ \lvert m \rvert_K^{-1} = q^{v_K(m)} = p^{f \cdot e_Kv_p(m)} = p^{dv_p(m)} = h(U_K) . $$
这个群$K^\times[m]$是$\mu_m(K)$，包含于$U_K$。这给出了两个公式。

**特征$p$，且$p \nmid m$。** 此时$U_K$是有限群$\mu_{q - 1}$与$\mathbb{Z}_p$-模$U_K^{(1)}$的乘积。整数$m$是$\mathbb{Z}_p$中的单位，因此$u \mapsto u^m$在$U_K^{(1)}$上是双射。所以$h(U_K) = 1$且$\lvert m \rvert_K = 1$。

**特征$p$，且$p \mid m$。** 此时$K^{\times m} \subseteq K^{\times p}$。由@thm:lcdv-equal-characteristic，域$K$同构于$\mathbb{F}_q((t))$，所以@thm:lcdv-units-p适用。$U_K^{(1)}$对$p$次幂的商是无穷多个$\mathbb{Z}_p/p\mathbb{Z}_p$的副本的乘积。所以$p$次幂在$U_K^{(1)}$中的指数是无穷。由@eq:lcdv-three-parts，群$K^\times/K^{\times p}$也是无穷的。
:::

::: corollary cor:lcdv-square-classes (平方类) {lean="none: the proof needs the index of the m-th powers, which this library has not stated yet"}
设$K$为一个局部域，其剩余域中含有$q$个元素。

1. 如果$q$是奇数，则$K^\times/K^{\times 2}$有$4$个元素。它们是$1, \varepsilon, \pi, \varepsilon\pi$的类，其中$\varepsilon$是单位，且其在$k$中的类不是平方类。
2. 如果$K$是$\mathbb{Q}_2$的次数为$d$的扩张，那么$K^\times/K^{\times 2}$有$2^{d + 2}$个元素。
3. 如果$K$的特征是$2$，那么$K^\times/K^{\times 2}$是无限的。
:::

::: proof
我们有$\mu_2(K) = \{1, -1\}$，若特征不是$2$，则它有两个元素。若$q$为奇数，则$\lvert 2 \rvert_K = 1$，指数为$4$。这四个元素属于不同的类：看它们对$2$的赋值，以及单位在$k^\times$中模平方的类。若$K$包含$\mathbb{Q}_2$，则$\lvert 2 \rvert_K^{-1} = 2^d$，指数为$2 \cdot 2 \cdot 2^d$。第三部分就是定理的最后结论。
:::

::: example ex:lcdv-square-classes-two ($\mathbb{Q}_2$的八个平方类)
$\mathbb{Z}_2$中的单位是平方，当且仅当它模$8$等于$1$。所以单位有四个类：$1, 3, 5, 7$。再乘上因子$2$，得到
$$ 1, \; 5, \; 3, \; 7, \; 2, \; 10, \; 6, \; 14 . $$
@fig:lcdv-powers把单位类放在各层上。数$3$和$7$在第$1$层。数$5$在第$2$层，而$1$表示第$3$层及以上的所有单位。$5$的类很特殊，第六章说明了原因：$\mathbb{Q}_2(\sqrt5)$是$\mathbb{Q}_2$中唯一一个剩余域更大的二次扩张。
:::

::: figure fig:lcdv-powers {fig=t5-lcdv-powers width=0.95}
$\mathbb{Q}_2^\times$模平方的八个类。各列是单位部分的层，各行是赋值的奇偶性。单位$U_K^{(3)} = 1 + 8\mathbb{Z}_2$是单位的平方。
:::

::: example ex:lcdv-cube-classes ($\mathbb{Q}_3$中模立方的九个类)
该定理给出对$m = 3$和$K = \mathbb{Q}_3$的指数$3 \cdot 1 \cdot 3 = 9$，因为$\mathbb{Q}_3$除$1$外没有三次单位根。群$U_K^{(1)} = 1 + 3\mathbb{Z}_3$作为$\mathbb{Z}_3$-模由$4$生成，且$-1 = (-1)^3$。因此，单位中的立方就是模$9$同余于$\pm1$的单位。单位类的代表元是$1, 2, 4$，所有类如下：
$$ 1, 2, 4, \quad 3, 6, 12, \quad 9, 18, 36 . $$
对$K = \mathbb{Q}_3(\sqrt{-3})$，$\mu_3(K)$有三个元素，且$\lvert 3 \rvert_K = \frac19$，所以指数为$3 \cdot 3 \cdot 9 = 81$。
:::

::: corollary cor:lcdv-power-open ($m$次幂何时是开集) {lean="none: the proof needs the index of the m-th powers, which this library has not stated yet"}
设$K$为局部域，$m \geq 1$。则$K^{\times m}$在$K^\times$中是开集，当且仅当$K$的特征不整除$m$。此时它的指数有限。
:::

::: proof
若特征不整除$m$，则$K^{\times m}$由@prop:lhen-powers可知是开集。指数为有限值，由定理可知。现在设$K$的特征为$p$，因此$K \cong \mathbb{F}_q((t))$，且设$p$整除$m$。若$K^{\times m}$是开集，则它包含某个$U_K^{(n)}$。但$1 + t^l$与$l \geq n$互素于$p$不是$p$次幂，因为所有$p$次幂都是$t^p$中的级数。
:::

该定理将在两个地方出现。T6需要指数来计算范群的大小。在第11章中，$K$的特征不是$2$。那么群$K^\times/K^{\times 2}$是$\mathbb{F}_2$上的一个向量空间，维数为$2$或$d + 2$，希尔伯特符号是其上的双线性形式。

::: check chk:lcdv-powers
1. $\mathbb{Q}_5^\times$中四次幂的指数是多少？$\mathbb{Q}_2^\times$中呢？
2. 对哪些素数$p$，$\mathbb{Z}_p$的每个单位都是立方？
3. @ex:lcdv-square-classes-two中的八个类里，哪些包含$-1$、$\frac12$和$24$？
:::
